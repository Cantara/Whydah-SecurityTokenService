---
name: sts-hk2-grizzly-jersey-bootstrap
description: Explains how ServiceStarter wires Grizzly's HttpServer to Jersey's ResourceConfig, how ServiceLocatorInitializationFilter captures the HK2 ServiceLocator into the static HK2ServiceLocator utility, and the two different ways a class becomes reachable (explicit .register() vs package scan). Use this when the server won't start, when a new Filter/ExceptionMapper/Provider never fires, or when a new Resource class returns 404 as if it doesn't exist — not for choosing what to @Inject or how AppBinder's bindings work.
---

# STS server bootstrap: Grizzly + Jersey + HK2 wiring

## The startup sequence (`ServiceStarter.startServer()`)

`src/main/java/net/whydah/sts/ServiceStarter.java`, called from `main()`:

1. `AppConfig` is read for `service.port` (default `9990` if missing/unparsable).
2. `new AppBinder(appMode)` is created — this is an HK2 `AbstractBinder`, not started yet,
   just constructed. (Its own DI bindings are `whydah-sts-development`'s territory, not this
   skill's — this skill is only about how it gets *into* the server.)
3. A Jersey `ResourceConfig` is built with:
   - `.packages("net.whydah")` — classpath scan, see "Two ways in" below.
   - `MoxyXmlFeature`, `FreemarkerMvcFeature` (+ its `TEMPLATE_BASE_PATH` property), and
     `ServletProperties.FILTER_FORWARD_ON_404 = true`.
   - `.register(ServiceLocatorInitializationFilter.class)` — registered **by class**, not
     instance, so HK2 instantiates it per-request and can inject into it.
   - A handful of resources registered **by instance**: `new Target365DLRResource()`,
     `new UserTokenResource()`, `new ApplicationResource()`, `new HealthResource()`,
     `new ThreatResource()`.
   - `.register(appBinder)` last — this is what actually activates `AppBinder`'s bindings in
     the HK2 locator for this `ResourceConfig`.
4. `GrizzlyHttpServerFactory.createHttpServer(URI, config, /* start= */ false)` builds the
   server but does **not** start it yet (`start=false`).
5. Before `httpServer.start()`, each `NetworkListener`'s transport is swapped for a
   hand-built `TCPNIOTransport` (`WorkerThreadIOStrategy`, `tcpNoDelay=true`, a
   `Grizzly-selector` pool sized to `availableProcessors()`, a `Grizzly-worker` pool of
   50–300 threads). This happens on the `HttpServer` object returned by the factory, so if
   you ever swap `GrizzlyHttpServerFactory.createHttpServer` for a different construction
   path, you must reapply this loop or you silently lose the tuned thread pools.
6. `httpServer.start()`, then `AuthenticatedUserTokenRepository.initializeDistributedMap()`
   and `LoggingDLRHandler.initializeMonitor(...)` — Hazelcast wiring happens *after* the HTTP
   port is already listening.
7. Startup/shutdown both fire `SlackNotificationFacade` notifications
   (`notifyStartupSuccess`/`notifyStartupFailure`/`notifyShutdown`); a failure in `main()`
   calls `SlackNotificationFacade.notifyStartupFailure(e, IMPLEMENTATION_VERSION)` then
   `System.exit(1)` — so a startup crash is reported externally before the process dies.

The `boolean false` in `GrizzlyHttpServerFactory.createHttpServer(URI.create(baseUri), config, false)`
is easy to miss when scanning the file — if the server appears to double-start or you're
investigating why nothing is listening between construction and `start()`, that argument is
the reason, not a bug.

## Two ways a class actually gets wired in — this is the "my new X isn't picked up" checklist

The `ResourceConfig` mixes **explicit `.register()`** with **`.packages("net.whydah")`
classpath scanning**. Both are real and both are in use today:

- Explicitly registered as instances: `Target365DLRResource`, `UserTokenResource`,
  `ApplicationResource`, `HealthResource`, `ThreatResource`, plus `appBinder`.
- Explicitly registered as a class: `ServiceLocatorInitializationFilter`.
- **Not** explicitly registered anywhere in `ServiceStarter`, yet live in production:
  `StaticFilesResource` (`@Path("/files")`, in `net.whydah.sts.file`) and
  `NotFoundExceptionMapper` (`@Provider`, in `net.whydah.sts.errorhandling`). Both are picked
  up purely by `.packages("net.whydah")` because they carry the right JAX-RS annotation
  (`@Path` for a resource, `@Provider` for a filter/mapper/exception-mapper) and sit
  somewhere under the `net.whydah` package tree.

So when a new `@Path` resource or a new `@Provider` (filter, `ExceptionMapper`, etc.)
"isn't being picked up":

1. **Is it under `net.whydah`?** The scan root is literally the string `"net.whydah"` in
   `ServiceStarter.startServer()` — a class outside that package tree (e.g. a shaded library
   class) will never be found by the scan, no matter how correctly annotated.
2. **Does it have the annotation the scan looks for?** `@Path` for resources, `@Provider`
   for everything else (filters, mappers, feature providers). A plain class with JAX-RS
   method annotations but no `@Path`/`@Provider` on the class itself won't be registered by
   scanning.
3. **If it needs `@Inject`-time access to the HK2 `ServiceLocator` (like
   `ServiceLocatorInitializationFilter` does), does it actually need per-request
   instantiation?** Scan-discovered and class-registered providers are instantiated by HK2
   per request, so `@jakarta.inject.Inject private ServiceLocator serviceLocator;` works.
   An instance you construct yourself with `new Foo()` and pass to `.register(new Foo())`
   is **not** managed by HK2 — `@Inject` fields on it are never populated. This is exactly
   why `ServiceLocatorInitializationFilter` is registered by class
   (`.register(ServiceLocatorInitializationFilter.class)`) while the resources sitting next
   to it in the same `ResourceConfig` chain are registered by instance (`new
   UserTokenResource()`): the filter *needs* HK2 to construct it so the `@Inject` fires;
   the resources don't use `@Inject` for anything that requires per-request construction.
4. If you want a new registration point to behave like `ServiceLocatorInitializationFilter`
   (something that needs the `ServiceLocator`, a request-scoped value, or any other
   HK2-injected field), register it **by class**, not by `new`-ing an instance yourself.
   If it doesn't need injection, either approach works and matching the existing resources'
   style (explicit instance registration) is more consistent with the rest of this file.
5. Remember `FILTER_FORWARD_ON_404 = true` is set — a genuinely-missing resource path falls
   through to `NotFoundExceptionMapper`, not a raw 404 with no body. If you're debugging "my
   new resource 404s", check whether you're seeing that mapper's JSON body (meaning Jersey
   never matched a `@Path`) versus some other failure.

## `ServiceLocatorInitializationFilter` → `HK2ServiceLocator`: a lazy, request-triggered handoff

`src/main/java/net/whydah/sts/config/ServiceLocatorInitializationFilter.java` is a
`@Provider` `ContainerRequestFilter` with `@jakarta.inject.Inject private ServiceLocator
serviceLocator;`. There is **no startup-time hook** that captures the locator — it is only
captured the first time any HTTP request reaches this filter, inside a
`synchronized (ServiceLocatorInitializationFilter.class)` double-checked block, guarded by a
static `initialized` flag:

```java
if (!initialized && serviceLocator != null) {
    synchronized (ServiceLocatorInitializationFilter.class) {
        if (!initialized) {
            HK2ServiceLocator.initialize(serviceLocator);
            initialized = true;
        }
    }
}
```

`HK2ServiceLocator` (`src/main/java/net/whydah/sts/util/HK2ServiceLocator.java`) is the
actual holder: a static `ServiceLocator` field, `initialize()` (warns and no-ops on a second
call — it does not support re-initialization or being swapped out), `getService(Class)` for
pulling an HK2-managed bean from a static context, and `isInitialized()`.

**Consequence worth knowing before you rely on this:** nothing today calls
`HK2ServiceLocator.getService(...)` anywhere in the codebase — it's wired end-to-end
(filter → static holder) but currently has zero consumers. If you're adding the first one:
- It will return `null` (and log an error) for any lookup made before the *first* HTTP
  request has completed the filter chain — including anything that runs during
  `ServiceStarter.startServer()` itself, before `httpServer.start()`. Don't call it from
  startup code; only from code that runs after the server is already serving.
- In the test suite (`ServiceStarterTest`), that means `@BeforeAll` (which only calls
  `startServer()`) is too early — the locator isn't captured until the first test's HTTP
  request hits the filter chain.
- It's a process-wide static singleton guarded by a class-level monitor — fine for the
  single-`ResourceConfig` setup this app actually runs, but don't assume it supports more
  than one `HttpServer`/locator per JVM.

## Adding a new Filter or Resource registration point — concrete recipe

- **New JAX-RS resource that should just work via scanning:** put it under `net.whydah.*`,
  annotate the class with `@Path(...)`, give it whatever constructor HK2/Jersey can satisfy
  (no-arg is simplest — this is exactly what `StaticFilesResource` does). No change to
  `ServiceStarter` needed.
- **New resource you want explicitly visible in `ServiceStarter` (matches the existing
  style for the "important" resources):** add `@Path(...)` to the class and add
  `.register(new YourResource())` to the chain in `startServer()`, alongside
  `UserTokenResource`/`ApplicationResource`/etc.
- **New filter/provider that needs HK2-injected fields (`ServiceLocator`, request-scoped
  JAX-RS context, etc.):** annotate with `@Provider`, implement the relevant JAX-RS
  interface (`ContainerRequestFilter`/`ContainerResponseFilter`/`ExceptionMapper<T>`/...),
  and either let `.packages("net.whydah")` find it (like `NotFoundExceptionMapper` does) or
  add `.register(YourFilter.class)` explicitly (like `ServiceLocatorInitializationFilter`)
  — **register the class, never a pre-built instance**, or the injection silently never
  happens and the field stays `null` with no error.
- Either way, confirm it's live by checking the server log line `Creating HTTP server at:
  {baseUri}` comes up without exception, and by hitting the new path — `ServiceStarterTest`
  is the existing pattern for an integration test that boots the real server
  (`serviceStarter.startServer()` in `@BeforeAll`, real HTTP calls against
  `localhost:{serviceStarter.getPort()}`, `serviceStarter.stop()` in `@AfterAll`).
