---
name: sts-maven-shade-appassembler-packaging
description: Explains how maven-shade-plugin's per-artifact filters strip bundled SLF4J classes from valuereporter-agent and hazelcast-all before the ServicesResourceTransformer/ComponentsXmlResourceTransformer merges run, and how appassembler-maven-plugin's single `jsw` daemon generates the Windows service wrapper that assembly.xml later packages into the release zip. Use this when the shaded jar is missing or duplicating classes (especially SLF4J bindings), when a new dependency needs its own shade filter, or when changing the Windows service/JSW wrapper (service name, JVM heap, PermSize flags, which properties file it loads) — not for release-cycle git/version hygiene.
---

# STS packaging: maven-shade-plugin filters + appassembler JSW service

All of this lives in `pom.xml`'s `<build><plugins>` block.

## maven-shade-plugin (`pom.xml` ~L369-410)

Bound to the `package` phase, goal `shade`. Three `<filter>` blocks:

1. `*:*` — strips `META-INF/*.SF`, `*.DSA`, `*.RSA` from every dependency (standard
   jarsigner-signature cleanup so the shaded jar isn't full of now-invalid signature files).
2. `org.valuereporter:valuereporter-agent` — excludes `org/slf4j/**` and
   `META-INF/maven/org.slf4j/**`.
3. `com.hazelcast:hazelcast-all` — same two excludes.

Why per-artifact instead of a dependency `<exclusion>`: `valuereporter-agent` and
`hazelcast-all` both bundle their own copies of SLF4J classes inside their jars. The project
declares its own SLF4J stack explicitly (`slf4j-api`, `jcl-over-slf4j`, `jul-to-slf4j`,
`log4j-over-slf4j`, all pinned to `${slf4j.version}` = 2.0.17, plus `logback-classic`
1.5.25). Without the filter, shade would copy both copies into the single jar — whichever
one lands last on the classpath wins, nondeterministically, and you can end up with a
mismatched SLF4J API/binding pair at runtime. If a *new* dependency starts causing
duplicate-class warnings during shade or SLF4J binding weirdness at startup, the fix is the
same pattern: add a `<filter>` keyed to that dependency's `groupId:artifactId` excluding
`org/slf4j/**` and `META-INF/maven/org.slf4j/**` — don't just let shade overwrite silently.

Two `<transformer>`s:
- `ServicesResourceTransformer` — merges `META-INF/services/*` entries from all jars instead
  of letting one dependency's file clobber another's. Matters for anything resolved via
  `ServiceLoader` (SLF4J provider binding, Jersey's own SPI discovery, etc.) once everything
  is flattened into one jar.
- `ComponentsXmlResourceTransformer` — merges Plexus `META-INF/plexus/components.xml` files.
  Legacy-looking for a Jersey/Grizzly service, but harmless to keep; only matters if some
  dependency turns out to carry a Plexus `components.xml`.

`dependency-reduced-pom.xml` is shade's generated-pom byproduct on every run; it's already in
`.gitignore` — if you see it untracked and dirty, that's expected, don't add it to the commit.

## appassembler-maven-plugin (`pom.xml` ~L411-482)

Version `2.1.0`, execution id `generate-jsw-scripts`, goal `generate-daemons`, also bound to
`package`. One `<daemon>`:

- `id` = `${project.name}` → literally `SecurityTokenService` (the POM `<name>`, not the
  artifactId — same string, so easy to miss that it's the `<name>` property being resolved).
- `mainClass` = `net.whydah.sts.ServiceStarter` — **must stay in sync** with
  `maven-jar-plugin`'s `Main-Class` manifest entry (`pom.xml` ~L360, same class). If
  `ServiceStarter` is ever renamed or moved, both places need the update or `java -jar` and
  the generated Windows service will launch different things (or one will fail to launch at
  all).
- `platforms` = `jsw` only, and the `generatorConfiguration` only `<include>`s
  `windows-x86-64`. This build only ever produces a **Windows** service wrapper — JSW
  supports other platforms, but this pom doesn't ask for them.
- `configuration.directory.in.classpath.first=config_override` and
  `set.default.REPO_DIR=lib` — the generated wrapper's classpath puts a `config_override/`
  directory ahead of `lib/*.jar`, so dropping a properties file (or `logback.xml`) into
  `config_override/` on the deployed box overrides the one baked into the jar, with no
  rebuild.
- `wrapper.logfile=logs/wrapper.log`; `wrapper.console.title` /
  `wrapper.ntservice.name` / `wrapper.ntservice.displayname` are all set to `${service.name}`
  (POM property, `Whydah-SecurityTokenService`) — that's the name that shows up in the
  Windows Services control panel. Change `service.name` in `<properties>` to rename the
  installed service.
- `jvmSettings`: `initialMemorySize` 32M, `maxMemorySize` 512M, plus
  `-XX:PermSize=32m -XX:MaxPermSize=32m`. The project targets Java 21
  (`maven.compiler.release` 21); PermSize/MaxPermSize are pre-Java 8 flags and are silently
  ignored by the JVM now — they're dead config left over from an older Java version, not
  something actually controlling memory today. Don't go looking for a PermGen effect.
- `-DIAM_MODE=PROD -DIAM_CONFIG=config_override/securitytokenservice.PROD.properties` are
  hardcoded into this one daemon. There's no profile/per-environment daemon — adding a new
  deploy environment means either overriding `IAM_CONFIG` at the OS/service level after
  install, or adding a second `<daemon>` block.

## How the generated output reaches the release zip

`appassembler`'s `<target>` is `${project.build.directory}` (i.e. `target/` itself); JSW's
own convention then writes the actual wrapper tree to `target/jsw/${project.name}/`
(`target/jsw/SecurityTokenService/`). `maven-assembly-plugin`'s `assemble-zip` execution
(also `package` phase) then runs `src/main/assembly/assembly.xml`, which:

- copies `target/jsw/SecurityTokenService/*` to the zip root (the actual wrapper binaries,
  generated jar reference, and `.conf`),
- copies `src/main/assembly/config_override` to `config_override/` in the zip,
- copies `dist/config` and `src/main/resources/*.properties` to `config_examples/`.

**Gotcha verified in this checkout:** `src/main/assembly/config_override/` does not exist in
the repo at all (no such directory under `src/main/assembly/`). Both the assembly fileSet
above and the JSW `configuration.directory.in.classpath.first=config_override` property
depend on that directory existing at release-build time. If you're debugging a release zip
that's missing `config_override/` or a wrapper that can't find its overrides, this is why —
confirm the directory is actually present (e.g. created by CI/release tooling, or by hand)
before assuming the pom wiring is broken.

## Don't follow the dead Windows-service path

There is a second, unrelated assembly descriptor, `src/main/assembly/winservice.xml` (id
`winservice`), plus a `src/main/service/` tree (`wrapper.exe`, `wrapper.dll`, `wget.exe`,
`conf/wrapper.conf`). Neither is reachable from a normal build:

- `winservice.xml` is never referenced by any `<descriptor>` in `pom.xml` — only
  `assembly.xml` is (`maven-assembly-plugin`'s `<configuration><descriptors>`). Searching the
  whole pom for `winservice` turns up nothing.
- `winservice.xml`'s own `<fileSet>` points at `src/serviceStarter/service`, which doesn't
  exist either — the real directory is `src/main/service`.
- `src/main/service/conf/wrapper.conf` still hardcodes the old main class
  `net.whydah.iam.service.Main` and jar name `SecurityTokenService-1.0-SNAPSHOT.jar`, neither
  of which matches today's `net.whydah.sts.ServiceStarter` / current versioning.

So if someone asks to "change the Windows service wrapper," the live mechanism is the
`appassembler-maven-plugin` daemon config above, not `winservice.xml` or `src/main/service` —
those two are orphaned leftovers from an earlier packaging approach.
