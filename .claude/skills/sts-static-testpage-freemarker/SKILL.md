---
name: sts-static-testpage-freemarker
description: Covers the self-contained file/templating subsystem under src/main/java/net/whydah/sts/file (StaticFilesResource, FreemarkerProcessor) and the built-in manual test UI it serves, which is only reachable when the "testpage" config property is "enabled". Use this when touching /files/js or /files/css serving, adding assets under src/main/resources/webfiles, editing templates/testpage.html.ftl or templates/usertoken.ftl, debugging why the root "/" endpoint shows the wrong page in some environments, or reviewing whether testpage can ever be turned on outside TEST/DEV.
---

# STS static testpage + Freemarker subsystem

This covers one small, easy-to-miss corner of STS: `src/main/java/net/whydah/sts/file/`
(`StaticFilesResource.java`, `FreemarkerProcessor.java`) plus the two templates and
static assets it serves. It has essentially no dedicated tests —
`src/test/java/net/whydah/sts/config/FreemarkerProcessorTest.java` is an empty stub
class with zero `@Test` methods — so changes here are not caught by CI unless they
happen to break `UserTokenTest`, which exercises `FreemarkerProcessor` only
incidentally (see below).

## The `testpage` gate — this is a prod-safety switch, not a feature flag

The entire manual test UI lives behind one config property, read in
`ApplicationResource.info()` (the `GET /` handler, `src/main/java/net/whydah/sts/application/ApplicationResource.java` line ~76):

```java
if ("enabled".equals(appConfig.getProperty("testpage"))) {
    // ... renders Viewable("/testpage.html.ftl", model), with a dummy
    // ApplicationCredentialHelper.getDummyApplicationCredential() and a
    // hardcoded whydah_user/whydah_password test UserCredential baked into the page
} else {
    // static "Any misuse will be prosecuted." prod welcome text, inline in Java
}
```

Property values, per environment file in `src/main/resources/`:
- `securitytokenservice.PROD.properties` → `testpage=disabled`
- `securitytokenservice.DEV.properties` → `testpage=disabled`
- `securitytokenservice.TEST.properties`, `securitytokenservice.TEST_LOCALHOST.properties` → `testpage=enabled`
- Root-level `securitytokenservice.TEST.properties` and `securitytokenservice.DEV.properties` (outside `src/`, used for local/dev runs) both set `testpage=enabled`

**If you ever see `testpage=enabled` land in a PROD-bound properties file, that's a
real finding** — it publishes a page containing live-looking application and user
credentials (even if "dummy", they authenticate against the real STS) to anyone who
hits `/tokenservice/`. The property is also read a second time, unrelated to
rendering, in `AsyncHealthService` (`appConfig.getProperty("testpage")` →
`isExtendedInfoEnabled`), so flipping it also changes how much detail the health
endpoint exposes — check both call sites when reasoning about the blast radius of
this flag.

Also note the startup log line in `ServiceStarter.startServer()`:
```java
log.info("  Test Page:    http://localhost:{}{}/{}", webappPort, CONTEXTPATH, appConfig.getProperty("testpage"));
```
This does **not** print a working URL — it interpolates the literal string
`enabled`/`disabled` as a path segment (e.g. `.../tokenservice/enabled`). Don't
trust this log line when looking for the actual test page; the real URL is just
`CONTEXTPATH` root (`/tokenservice/`).

## `StaticFilesResource` — how `/files/js` and `/files/css` actually get wired up

`StaticFilesResource` (`@Path("/files")`) is **never explicitly registered** anywhere.
It's picked up the same way every other JAX-RS resource in this app is: via
`ResourceConfig().packages("net.whydah")` classpath scanning in
`ServiceStarter.startServer()`. There's no manual `.register(StaticFilesResource.class)`
to search for — if this resource stops being discovered, look for something that
breaks package scanning (e.g. a shading/relocation change in the build), not a
missing registration line.

It exposes exactly two endpoints:
- `GET /files/js/{filename}` → `application/x-javascript`
- `GET /files/css/{filename}` → `text/css`

Both delegate to the inner `StaticResouceStreamingOutput` (note the typo in the class
name — "Resouce" not "Resource", so don't `grep` for the correct spelling and
conclude it's missing) which does `getClass().getResourceAsStream(WEBFILES_PATH + "/js/" + filename)`
with `WEBFILES_PATH = "/webfiles"`. That resolves against the classpath root, i.e.
`src/main/resources/webfiles/{js,css}/...`. Today that directory holds exactly:
`css/style.css`, `js/jquery.js`, `js/logontest.js`, `html/prodwelcome.html`
(the last one is unused dead weight — `prodwelcome.html` is not referenced by any
`Viewable` or resource; the prod branch in `ApplicationResource.info()` builds its
HTML inline instead).

**Gotchas if you add a new static file:**
- There is no path-traversal guard on `{filename}` — it's handed straight into
  `getResourceAsStream`. This is low risk only because classpath resource lookups
  can't easily escape the JAR/classes root, but it's worth knowing before you widen
  this resource to read from the filesystem instead of the classpath.
- A missing file doesn't 404 — `write()` checks `classpathStream != null` and simply
  writes nothing if the resource isn't found, returning `200 OK` with an empty body.
  If a new asset "isn't showing up" in the test page, check for a silent empty
  response before assuming a wiring problem.
- There's no extension-to-content-type dispatch; `{filename}` under `/js/` is always
  served as `application/x-javascript` regardless of what you actually put there, and
  likewise everything under `/css/` is always `text/css`.

## `FreemarkerProcessor` vs. the `Viewable`/MVC Freemarker used for the test page

Don't confuse these — there are **two independent Freemarker usages** in STS:

1. **`FreemarkerProcessor.toXml(UserToken)`** (the file you're reading) builds its
   own private `freemarker.template.Configuration`, loading templates from
   `/templates` via `ClassTemplateLoader` (`src/main/resources/templates/usertoken.ftl`).
   It is used to render a `UserToken` to XML. The `DEFCON` field is handled with a
   post-process string `.replace(...)` hack rather than through Freemarker's own
   model, because `usertoken.ftl` references a bare, unqualified `${DEFCON!?xml}`
   inside `<DEFCON></DEFCON>` — **not** `${it.defcon!?xml}` — and `toXml()`'s `model`
   map only ever puts in `"it"`, never a top-level `DEFCON` key:
   ```java
   String replacement = "<DEFCON>" + userToken.getDefcon() + "</DEFCON>";
   return writer.toString()
       .replace("<DEFCON></DEFCON>", replacement)
       .replace("<DEFCON>${it.defcon!?xml}</DEFCON>", replacement);
   ```
   Because `DEFCON` is unqualified and missing from the model, `DEFCON!` resolves to
   the empty string and `?xml` leaves it empty, so the template always renders
   `<DEFCON></DEFCON>` — that's the branch the first `.replace()` actually hits. The
   **second** `.replace()`, targeting the literal text `<DEFCON>${it.defcon!?xml}</DEFCON>`,
   does not match anything `usertoken.ftl` produces today (the template never says
   `it.defcon`) — it looks like leftover/defensive code from an earlier version of the
   template, not a path that's live now. If you ever edit `usertoken.ftl`, don't
   assume that second `.replace()` is doing anything; either confirm what unresolved-
   expression string the template now actually emits and update both patterns to
   match, or fix this properly by adding `DEFCON` to the `model` map in `toXml()` and
   removing the post-processing entirely.
2. **Jersey's `FreemarkerMvcFeature`**, registered separately in
   `ServiceStarter.startServer()` (`.register(FreemarkerMvcFeature.class)` with
   `TEMPLATE_BASE_PATH = "templates"`), is what actually renders
   `testpage.html.ftl` when `ApplicationResource.info()` returns
   `new Viewable("/testpage.html.ftl", model)`. This is a completely separate
   Freemarker `Configuration` instance managed by Jersey, sharing only the same
   `templates/` classpath folder — it does not go through `FreemarkerProcessor` at all.

**Coverage reality check:** `FreemarkerProcessorTest` (empty stub, no `@Test`s) gives
zero direct coverage of `FreemarkerProcessor`. The only real exercise of
`toXml(UserToken)` is incidental, inside `UserTokenTest` (e.g.
`testUserTokenFreemarker`, and the `@Disabled testCreateUserTokenWithRolesFreemarkerCopy`
round-trip test). There is no test at all for the MVC-rendered `testpage.html.ftl`
path, or for `StaticFilesResource`.

## What the manual test page actually drives, if you need to use or extend it

`testpage.html.ftl` loads `files/js/jquery.js` and `files/js/logontest.js` (relative
URLs, resolved against `/tokenservice/`) and renders 3 forms wired by
`logontest.js`:
1. POST to `logon` with `applicationcredential` → gets back an app token XML, and
   rewrites the next two forms' `action` to `user/{apptokenid}/usertoken` and
   `user/{apptokenid}/get_usertoken_by_usertokenid`.
2. POST `apptoken` + `usercredential` to authenticate a user.
3. POST `apptoken` + `usertokenid` to fetch an existing user token.

If you add a new manual-test step, follow the existing pattern: add the form to
`testpage.html.ftl`, wire its submit handler in `logontest.js` (same file, loaded via
`StaticFilesResource`), and remember the whole page is unreachable unless `testpage=enabled`
in the active properties file — a very common "works on my TEST box, 404s/shows the
prod page everywhere else" trap for anyone unfamiliar with this gate.
