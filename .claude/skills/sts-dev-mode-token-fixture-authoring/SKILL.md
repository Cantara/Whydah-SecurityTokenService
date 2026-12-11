---
name: sts-dev-mode-token-fixture-authoring
description: Explains how `DummyUserAuthenticator.loadFromFile` resolves `t_<username>.token` persona fixtures for DEV-mode logins — the unescaped filename construction, the XPath username extraction with its silent-empty-string failure mode, and the gap between this per-username lookup and `DevModeHelper`'s single-canned-response short-circuit in the REST layer. Use when authoring a new `t_<username>.token` test persona, debugging why a DEV-mode login doesn't return the custom token you created, or writing an integration test that needs a stubbed `UserToken` for a specific username.
---

# STS DEV-mode token fixture authoring

Covers `DummyUserAuthenticator` (`src/main/java/net/whydah/sts/user/authentication/DummyUserAuthenticator.java`)
— the class that actually reads `t_<username>.token` files. Despite how the README and
`CLAUDE.md` describe this ("DEV mode: `t_<username>.token` files for test tokens"), it is
**not** `DevModeHelper` (`src/main/java/net/whydah/sts/config/DevModeHelper.java`) that does
this lookup — `DevModeHelper` just renders two static Freemarker views
(`return_DEV_MODE_ExampleUserToken`, `return_DEV_MODE_ExampleApplicationToken`) with no file
I/O and no per-username behavior at all. Don't conflate the two when tracing a DEV-mode bug.

## The actual lookup mechanism

```java
// DummyUserAuthenticator.java
public UserToken logonUser(String applicationTokenId, String appTokenXml,
                            String userCredentialXml, long usertookenLifespan) {
    if (ApplicationMode.getApplicationMode().equalsIgnoreCase(ApplicationMode.DEV)) {
        UserToken ut = null;
        try {
            String xml = loadFromFile(parseUsernameFromUserCredential(userCredentialXml));
            ut = UserTokenMapper.fromUserTokenXml(xml);
        } catch (Exception ioe) {
            log.info("Could not load dummy sts for username. " + ioe);
        }
        return ut;
    }
    throw new IllegalStateException();
}

private static String loadFromFile(String dummytokenuser) throws IOException {
    try (BufferedReader br = new BufferedReader(new FileReader("t_" + dummytokenuser + ".token"))) {
        ...
    }
}
```

`parseUsernameFromUserCredential` XPath-evaluates `/usercredential/params/username` out of
the `usercredential` XML you pass in, then `.trim()`s it. Two things to know before you author
a fixture:

- **No escaping, no sanitization.** The username is concatenated straight into the filename.
  It works for email-shaped usernames (`test@hotmail.com` → `t_test@hotmail.com.token`)
  because `@` and `.` are ordinary filename characters on Linux — there's no "escape the `@`"
  step to replicate. But there's also no path-traversal guard: a username containing `/`
  resolves relative to the process's working directory, same as any other `FileReader` call.
  Keep personas to the email/plain-identifier shapes already in use.
- **Parse failure is silent, not an error.** If the XPath can't find
  `/usercredential/params/username` (bad XML, wrong element name, etc.), `parseUsernameFromUserCredential`
  catches the exception, calls `e.printStackTrace()`, and returns `""` — so `loadFromFile` tries
  to open `t_.token` instead of failing loudly. If your fixture never loads, check that your
  credential XML actually matches the expected shape before assuming the `.token` file itself
  is wrong.
- **Missing/unreadable file is also silent.** `loadFromFile`'s `IOException` (and any
  `UserTokenMapper.fromUserTokenXml` parse exception) is swallowed by `logonUser`'s
  `catch (Exception ioe)`, logged at `log.info(...)` (easy to miss), and the method just returns
  `null`. There is no distinct "file not found" vs. "malformed token XML" signal — both look
  identical to the caller.

## Where the file actually has to live

The one real example, `t_test@hotmail.com.token`, sits at the **repo root**, and the one test
that exercises this path, `UserAuthenticatorTest`
(`src/test/java/net/whydah/sts/user/UserAuthenticatorTest.java`), runs under Maven Surefire,
whose default working directory is the module basedir — i.e. the same repo root. So new
persona files belong next to `t_test@hotmail.com.token` at the project root, not under
`src/main/resources` or `src/test/resources`. `.gitignore` has no `*.token` rule, so these
files are meant to be committed (as `t_test@hotmail.com.token` already is).

## The REST layer does NOT reach this code — important gap

The README and the existing `whydah-sts-development` skill describe DEV mode as if hitting
`POST /{applicationtokenid}/usertoken` with a different username returns a different stubbed
token. In the current code, that's not what happens for that endpoint. In
`UserTokenResource.getUserToken` and `UserTokenResource.getUserTokenAndStoreUserTicket`
(`src/main/java/net/whydah/sts/user/UserTokenResource.java`, ~lines 204 and 294), DEV mode is
checked **before** `userAuthenticator.logonUser(...)` is ever called:

```java
if (ApplicationMode.getApplicationMode().equals(ApplicationMode.DEV)) {
    return DevModeHelper.return_DEV_MODE_ExampleUserToken(1);
}
...
UserToken userToken = userAuthenticator.logonUser(applicationtokenid, appTokenXml, userCredentialXml);
```

So in DEV mode, both of those endpoints return the one static canned example token
(`templates/dev_usertoken.1.ftl`) regardless of the `usercredential` you POST — the
`t_<username>.token` lookup in `DummyUserAuthenticator.logonUser` is **unreachable** from
those two HTTP paths. The same `DevModeHelper.return_DEV_MODE_ExampleUserToken(1)` early-return
pattern repeats at every other DEV-mode branch in `UserTokenResource` (PIN login, FB/third-party
login, refresh, etc. — grep the file for `DevModeHelper` to see all of them).

The per-username `.token` lookup is only actually exercised by:
- Code that calls `UserAuthenticator.logonUser(...)` directly, bypassing the REST resource —
  this is exactly what `UserAuthenticatorTest` does (see below), and the pattern to copy for a
  new persona-fixture test.
- `ApplicationResource.updateWithTags()` (`src/main/java/net/whydah/sts/application/ApplicationResource.java`,
  ~line 585), which calls `userAuthenticator.logonUser(...)` with a username taken from the
  `whydah.adminuser.username` config property — with no DEV-mode early-return guarding it. That
  property isn't set in `securitytokenservice.DEV.properties` today, so this path isn't a
  reliable way to exercise a fixture either; don't rely on it without first setting that
  property.

If you need a *live HTTP* DEV-mode login that varies by username, that behavior doesn't exist
yet in `UserTokenResource` — you'd have to remove or reorder the early `DevModeHelper` return,
which is a behavior change, not a fixture-authoring one.

## How to author and exercise a new persona fixture

1. **Write the XML.** Use `t_test@hotmail.com.token` as the template — it's the only known-good
   example `UserTokenMapper.fromUserTokenXml` successfully parses in this repo. Keep the same
   top-level shape: `<usertoken id="...">` with `<uid>`, `<timestamp>`, `<lifespan>`, `<issuer>`,
   `<securitylevel>`, `<username>`, `<firstname>`, `<lastname>`, `<email>`, `<personRef>`,
   `<lastSeen>`, one or more `<application ID="...">` blocks (each with `<applicationName>`,
   `<organizationName>`, `<role name="..." value="..."/>`), and a closing `<hash type="MD5">`.
2. **Name it** `t_<username>.token` where `<username>` is exactly the text that will appear in
   `/usercredential/params/username` of the credential XML you log on with — not the `<uid>` or
   `<email>` inside the token body. Drop it at the repo root.
3. **Write a test modeled on `UserAuthenticatorTest`**, not a REST-layer test (per the gap
   above):
   ```java
   Map<String, String> envs = new HashMap<>();
   envs.put(ApplicationMode.IAM_MODE_KEY, ApplicationMode.DEV);
   EnvHelper.setEnv(envs);               // src/test/java/net/whydah/sts/user/EnvHelper.java
   UserAuthenticator ua = new DummyUserAuthenticator();
   UserToken ut = ua.logonUser(applicationTokenId, appTokenXml, userCredentialXmlForYourPersona);
   assertTrue(ut != null);
   ```
   `EnvHelper.setEnv` reflectively mutates the process environment (with a `System.setProperty`
   fallback if the reflection trick fails under a stricter JDK/module setup) so
   `ApplicationMode.getApplicationMode()` reads back `DEV` for the duration of the test.
4. **If `ut` comes back `null`,** check in this order: (a) does your credential XML's
   `/usercredential/params/username` exactly match the fixture filename's `<username>` segment
   (including case), (b) is the fixture actually at the repo root / Surefire's working
   directory, (c) does the fixture XML parse cleanly under `UserTokenMapper.fromUserTokenXml`
   (an unescaped `&` or mismatched element will fail silently per the swallowed-exception
   behavior above).
