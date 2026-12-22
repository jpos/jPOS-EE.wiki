### jPOS-EE 3.0.3-SNAPSHOT

- Upgrade the SDKMAN toolchain to Java 27 (`27.0.0.0-amzn`) and Gradle 9.8.2, and update the Gradle wrapper to 9.8.2. [cebec3f56](https://github.com/jpos/jPOS-EE/commit/cebec3f56d953c9f2e1c80d7005385ee6ce2f88f) [f3a89a5a2](https://github.com/jpos/jPOS-EE/commit/f3a89a5a21a336f31fafaf12026bfdd92ae64e96)
- Harden ReplicatedSpace deserialization with a configurable allowlist and resource limits, require shared-keystore encryption in the shipped UDP stack, and fix JGroups 5 startup compatibility; deprecate ReplicatedSpace and ReplicatedSpaceAdaptor for removal in the next release. The new wire format is incompatible with 3.0.2 nodes, so clusters must be upgraded together and provisioned with a shared keystore [PR408](https://github.com/jpos/jPOS-EE/pull/408)
- Upgrade Jackson to 2.23.0, Commons Lang to 3.22.0, Logback to 1.6.8, Netty to 4.2.21.Final, PostgreSQL JDBC to 42.7.15, Jetty to 12.1.15, and Kafka to 4.3.2; align the forced Commons Lang and Kafka test-utils versions. [PR412](https://github.com/jpos/jPOS-EE/pull/412)
- Upgrade Jackson to 2.23.1, Netty to 4.2.22.Final, Jetty to 12.1.16, JAXB API to 4.0.6, and HttpClient to 5.6.6. [PR413](https://github.com/jpos/jPOS-EE/pull/413)
- Upgrade Hibernate runtime to 6.6.59.Final, Guava to 33.8.0-jre, Agroal to 3.3, AWS Payment Cryptography SDK to 2.61.0, and Kafka and its test-utils to 4.4.0. [PR414](https://github.com/jpos/jPOS-EE/pull/414)
- Improve BOM generation and downstream dependency coverage for Agroal, JAXB and Bouncy Castle, with published-metadata and versionless-consumer validation. [PR415](https://github.com/jpos/jPOS-EE/pull/415)
- Add `HttpQuery` settings for retries, redirects, connection pool limits and request deadlines without changing existing defaults. [PR418](https://github.com/jpos/jPOS-EE/pull/418)

### jPOS-EE 3.0.2 -- released 2026-09-30

- Bump Agroal from 2.7.1 to 2.8.1, validate Agroal explicitly through PostgreSQL-backed `seqno` and MiniGL tests, default MiniGL tests to PostgreSQL, and fix Postgres quoting for `txn."postDate"` in MiniGL [PR362](https://github.com/jpos/jPOS-EE/pull/362)
- Upgrade Guava from 33.5.0-jre to 33.6.0-jre and AWS Payment Cryptography SDK from 2.42.33 to 2.42.35; align `modules/eeresttest` with the version-catalog Guava dependency [PR360](https://github.com/jpos/jPOS-EE/pull/360)
- Bump AWS Payment Cryptography SDK to 2.42.33 and Ehcache to 3.12.0 [PR357](https://github.com/jpos/jPOS-EE/pull/357)
- Bump `hibernate-core` and `hibernate-tools-orm` to 6.6.47.Final [PR355](https://github.com/jpos/jPOS-EE/pull/355)
- Bump low-risk dependencies: `jackson-databind` 2.21.2, `jetty` 12.1.8, `rest-assured` 5.5.7, `junit-jupiter` 5.11.4, `junit-platform-launcher` 1.11.4 [PR354](https://github.com/jpos/jPOS-EE/pull/354)
- Upgrade Netty to 4.2.12.Final [PR353](https://github.com/jpos/jPOS-EE/pull/353)
- Bump hibernate 6.6.17→6.6.18, agroal 2.3→2.7.1 [PR352](https://github.com/jpos/jPOS-EE/pull/352)
- Upgrade to Java 26 and Gradle 9.4.1 [PR350](https://github.com/jpos/jPOS-EE/pull/350)
- BinLog improvements: bounded FileLock acquisition (5s timeout), single-read record fetch, condition-based `hasNext()` wait replacing busy-loop [PR349](https://github.com/jpos/jPOS-EE/pull/349)
- Bump logback to 1.5.28 [PR345](https://github.com/jpos/jPOS-EE/pull/345)
- Harden QRest `SendResponse` request release handling and add tests for already-released or missing HTTP requests [PR369](https://github.com/jpos/jPOS-EE/pull/369)
- Upgrade Jackson to 2.21.3, JDBC drivers, Agroal, HttpClient, JGroups, AWS SDK payment cryptography modules, and Gradle dependency plugins [PR370](https://github.com/jpos/jPOS-EE/pull/370)
- Emit structured QRest access audit events with session-scoped trace IDs [fbf9f343e](https://github.com/jpos/jPOS-EE/commit/fbf9f343e655595e71bddeaf4a95103ded1c4f05)
- Add QRest HTTP server Micrometer metrics [26a53abc5](https://github.com/jpos/jPOS-EE/commit/26a53abc566c37f75b2316737bb130aed196de3f)
- Add QRest WebSocket Micrometer metrics for connections, frames, sizes, errors, and queued messages [cdae993f5](https://github.com/jpos/jPOS-EE/commit/cdae993f52d98a875aa791789229a1875e09d722)
- Upgrade Groovy to 4.0.32 to support Java 26 classfiles during runtime Groovy compilation [PR374](https://github.com/jpos/jPOS-EE/pull/374)
- Include Flyway command and database identifier in db-flyway log output for multi-tenant deployments [126676cd1](https://github.com/jpos/jPOS-EE/commit/126676cd1f85bdea4f9df31210e5035108f893f6)
- Upgrade Gradle wrapper, SLF4J, Netty, Hibernate 6.6.x, Agroal, Jetty, Kafka, AWS SDK, RestAssured, and JUnit [PR376](https://github.com/jpos/jPOS-EE/pull/376)
- Fix TagsType null snapshots to avoid spurious Hibernate dirty detection on null tags [PR377](https://github.com/jpos/jPOS-EE/pull/377)
- Add CryptoService AAD support with AES-GCM authenticated encryption [360322084](https://github.com/jpos/jPOS-EE/commit/360322084135973c6ed0d5c071126b90b9226ca8)
- Upgrade Logback to 1.5.34, Jackson to 2.22.0, Netty to 4.2.15.Final, Jetty to 12.1.10, and AWS SDK to 2.46.4 [PR381](https://github.com/jpos/jPOS-EE/pull/381)
- Add Micrometer metrics instrumentation to the SAF module [PR382](https://github.com/jpos/jPOS-EE/pull/382)
- Upgrade Hibernate to 6.6.53.Final, Hibernate Tools to 6.6.52.Final, Agroal to 3.2, and AWS SDK to 2.46.10 [PR383](https://github.com/jpos/jPOS-EE/pull/383)
- Allow Flyway CLI and QBean migrations to target DB config modifiers and custom history tables [PR384](https://github.com/jpos/jPOS-EE/pull/384)
- Upgrade Logback to 1.5.37, Agroal to 3.2.1, Kafka to 4.3.1, JGroups to 5.5.6.Final, AWS SDK to 2.46.17, and Gradlex extra-java-module-info to 1.14.2 [PR386](https://github.com/jpos/jPOS-EE/pull/386)
- Harden QRest WebSocket upgrades with same-origin Origin checks and configurable allowlists [PR389](https://github.com/jpos/jPOS-EE/pull/389)
- Upgrade Netty to 4.2.16.Final, Jackson databind to 2.22.1, and Logback Classic to 1.5.38 [b27f6d088](https://github.com/jpos/jPOS-EE/commit/b27f6d088467f02412a8682e897d7698f34bdeaf)
- Upgrade Logback, Agroal, JGroups, Kafka, AWS SDK, REST Assured, JUnit, and Gradle [PR390](https://github.com/jpos/jPOS-EE/pull/390)
- Resolve QRest access-log client IP from `X-Forwarded-For` behind configured trusted proxies [PR392](https://github.com/jpos/jPOS-EE/pull/392)
- Add `Duration` transaction-timeout overloads to DB execution helpers [PR393](https://github.com/jpos/jPOS-EE/pull/393)
- Harden QRest Context logging by suppressing HTTP/WebSocket transport values and adding safe `DebugHttpContext` diagnostics [PR394](https://github.com/jpos/jPOS-EE/pull/394)
- Harden QRest request logging by masking credential and cookie headers [PR396](https://github.com/jpos/jPOS-EE/pull/396)
- Register QRest `qrest-access` and Client Simulator `clientsim-results` log kinds in the `telemetry` family, and AWS Payment Cryptography `apc-operation` in the `security` family. Rename emitted kinds `saf-warning` to `warn`, CryptoService key registration `security` to `set-key`, and Client Simulator `results` to `clientsim-results`; XML element names and JSONL `kind` values change accordingly. Requires jPOS 3.0.2-SNAPSHOT with the Kind registry (jPOS PR760 or later) [PR398](https://github.com/jpos/jPOS-EE/pull/398)
- Upgrade Gradle wrapper and SDKMAN pin to 9.7.1 [PR399](https://github.com/jpos/jPOS-EE/pull/399)
- Upgrade SLF4J to 2.0.19, Logback to 1.6.3, Jackson to 2.22.2, Netty to 4.2.17.Final, FreeMarker to 2.3.35, Guava to 33.7.1-jre, Hibernate ORM/tools to 6.6.56.Final, H2 to 2.5.250, HttpClient to 5.6.4, JGroups to 5.5.7.Final, Jetty to 12.1.13, Groovy to 4.0.33, AWS SDK to 2.54.13, and JUnit to 6.1.3; update forced Commons Codec/Compress versions to 1.22.1/1.28.0 [PR400](https://github.com/jpos/jPOS-EE/pull/400)
- Preserve the explicit `HTTP_TRUST_ALL_CERTS=true` mode with the newer HttpClient by selecting client-side hostname verification with the existing no-op verifier; normal TLS verification is unchanged [PR400](https://github.com/jpos/jPOS-EE/pull/400)

- Fix QRest pooled HTTP request leaks when queued requests expire or never reach `SendResponse`: detach the body into an independent GC-managed heap snapshot before asynchronous processing and release the original Netty request at ingress. Detached requests remain readable after disconnect; this adds one body copy bounded by `maxContentLength` [PR402](https://github.com/jpos/jPOS-EE/pull/402)
- Harden QRest `SendResponse` cleanup across response construction, header processing, and sending; release unsent response buffers and preserve request cleanup even if response release fails [PR402](https://github.com/jpos/jPOS-EE/pull/402)
- Track QRest access state per request and complete logging/metrics once on write completion, disconnect, handler removal, or response timeout; failed writes are no longer recorded as successful responses. Add Context-specific route tagging [PR402](https://github.com/jpos/jPOS-EE/pull/402)
- Add QRest `request-timeout` in seconds, defaulting to `timeout` (300 seconds by default; zero disables the per-request deadline). Unanswered requests close the connection without a synthetic response; the 60-second Space lease is unchanged, and neither disconnect nor response timeout cancels transaction processing [PR402](https://github.com/jpos/jPOS-EE/pull/402)
- Return the fixed HTTP 500 body `Internal Server Error` from QRest's exception handler instead of exposing exception messages to clients; handle exceptions with null messages safely [PR402](https://github.com/jpos/jPOS-EE/pull/402)


- Honor `X-Forwarded-Proto` and optional `X-Forwarded-Host` for QRest WebSocket same-origin checks only when the socket peer matches `trusted-proxy-cidrs`, supporting TLS-terminating proxies without an explicit origin allowlist. Untrusted peers cannot influence the comparison through forwarded headers; missing headers retain the corresponding local scheme/Host defaults. Malformed, repeated, or comma-separated values do not qualify for automatic same-origin acceptance; explicit allowlist behavior is unchanged. Trusted proxies must sanitize forwarded headers and validate the public host; the CIDR setting now grants origin-metadata trust as well as access-log attribution [PR404](https://github.com/jpos/jPOS-EE/pull/404)

- Fix unintended commits after failed DB transaction helpers: roll back unfinished transactions before closing, including action/commit failures and direct `DB.close()` with pending work. Preserve the original failure and attach cleanup failures as suppressed exceptions; successful explicit commits remain unchanged. Add PostgreSQL/Agroal and cleanup regression coverage [PR406](https://github.com/jpos/jPOS-EE/pull/406) (fixes [#405](https://github.com/jpos/jPOS-EE/issues/405))

- Upgrade Netty to 4.2.18.Final, Jackson to 2.22.3, H2 to 2.5.252, Hibernate ORM/integrations and Tools to 6.6.58.Final, Logback to 1.6.4, SLF4J to 2.0.20, AWS Payment Cryptography SDK to 2.55.6, and Mockito to 5.24.0 [PR407](https://github.com/jpos/jPOS-EE/pull/407)


### jPOS-EE 3.0.1 -- released 2026-03-11

- Use TxnIdGenerator instead of native sequencers [PR330](https://github.com/jpos/jPOS-EE/pull/330)
- Bump up netty version to 4.2.2 [PR331](https://github.com/jpos/jPOS-EE/pull/331)
- SysConfigCryptoServiceKeyStoreProvider moved to cryptoservice-sysconfig module [0dfeadb9](https://github.com/jpos/jPOS-EE/commit/0dfeadb90)
- Support file-based JSON schema loading in ValidateParams [PR340](https://github.com/jpos/jPOS-EE/pull/340) 
- add optional 'init' method to CryptoServiceKeyStoreProvider [67bcd9dd](https://github.com/jpos/jPOS-EE/commit/67bcd9dd5)
- new module 'kafkaservice' [73b05ef9](https://github.com/jpos/jPOS-EE/commit/73b05ef90)
- QRest add WebSockets support [6fd15911](https://github.com/jpos/jPOS-EE/commit/6fd159110)
- QRest add ExtractFormParams participant [3a1008dd](https://github.com/jpos/jPOS-EE/commit/3a1008dd6)
- Add ParamBinder: declarative HTTP parameter binding for QRest participants [2c8e2603](https://github.com/jpos/jPOS-EE/commit/2c8e2603b8d8380a22aa28dce76a70f3bbe94704)
-  Implemented enabled handling for QRest routes [6c86daaa](https://github.com/jpos/jPOS-EE/commit/6c86daaaf)


### jPOS-EE 3.0.0 -- released 2025-01-15

- BinLog gets 'queue' feature [14a84ca9](https://github.com/jpos/jPOS-EE/commit/14a84ca99)
- Add SysConfigManager.getBigDecimal [48de2cdd](https://github.com/jpos/jPOS-EE/commit/48de2cddd)
- Upgraded dependencies to address assorted minor CVEs [PR303](https://github.com/jpos/jPOS-EE/pull/303)
- SysLog now users TxnIdGenerator [PR328](https://github.com/jpos/jPOS-EE/pull/328)
- Add qrest-crud module [ece4329d](https://github.com/jpos/jPOS-EE/commit/ece4329d2)

### jPOS-EE 2.2.11-SNAPSHOT
- Upgrade Groovy to 3.0.25 [ccd9db50](https://github.com/jpos/jPOS-EE/commit/ccd9db50253ab1b73a71c67621a4975787c2578b)
- Add CryptoService REKEYALL CLI command [fa5b2ef7](https://github.com/jpos/jPOS-EE/commit/fa5b2ef72)

### jPOS-EE 2.2.10 - released 2025-04-09

- Http/query: support DELETE and PATCH [PR294](https://github.com/jpos/jPOS-EE/pull/294)
- Add SysConfigManager.getBigDecimal [48de2cdd](https://github.com/jpos/jPOS-EE/commit/48de2cddd)
- QRest: add support for response headers [PR302](https://github.com/jpos/jPOS-EE/pull/302)
- Add RUNJOB CLI command [ef1dc0af](https://github.com/jpos/jPOS-EE/commit/ef1dc0afd)
- TxnId graduated to jPOS [f9e03abe](https://github.com/jpos/jPOS-EE/commit/f9e03abee)
- dbsupport: add TxnIdGenerator [d1700540](https://github.com/jpos/jPOS-EE/commit/d17005402)


### jPOS-EE 2.2.9 -- released 2023-12-23

- Security related dependency updates [PR240](https://github.com/jpos/jPOS-EE/pull/240)

    jettyVersion = '9.4.44.v20210927'
    guavaVersion = '31.0.1-jre'
    jacksonVersion = '2.10.5.1'
    nettyVersion = '4.1.73.Final'
    httpAsyncClientVersion = '4.1.5'
    mysqlJDBCVersion = '8.0.28'

- Q2Info handles /q2/mux/{muxname}/connected returning HTTP 503 if not connected [PR242](https://github.com/jpos/jPOS-EE/pull/242)
- New QRest ExtractFormParams participant [1dcea264](https://github.com/jpos/jPOS-EE/commit/1dcea264)
- Support for Environment to flyway service [PR245](https://github.com/jpos/jPOS-EE/pull/245)
- Use try with resource in Ping [eb7a5984](https://github.com/jpos/jPOS-EE/commit/eb7a5984)
- Use try with resource to close FileReader [PR255](https://github.com/jpos/jPOS-EE/pull/255)
- CaptureDate - trim millis [PR167](https://github.com/jpos/jcard/pull/167)
- QRest: Add participant to extract file from POST [PR259](https://github.com/jpos/jPOS-EE/pull/259)
- QRest: Add ability to configure max header size [PR261](https://github.com/jpos/jPOS-EE/pull/261)
- Add sysconfig Environment Provider [PR262](https://github.com/jpos/jPOS-EE/pull/262)
- Floor GLTransaction.postDate [357b836b](https://github.com/jpos/jPOS-EE/commit/357b836b)
- Upgrade Hibernate to 5.6.11-Final [d656a18b](https://github.com/jpos/jPOS-EE/commit/d656a18b)
- Add jPOS-EE bom module [784e34a1](https://github.com/jpos/jPOS-EE/commit/784e34a1)
- EEUser set defaults to avoid certain bugs when an eeuser boolean column is null [PR263](https://github.com/jpos/jPOS-EE/pull/263)
- OriginalDataElementsWrapper: support long STAN [PR264](https://github.com/jpos/jPOS-EE/pull/264)
- Add QRest CORS support [PR269](https://github.com/jpos/jPOS-EE/pull/269)
- Add support for '.' on qrest path parameter [PR271](https://github.com/jpos/jPOS-EE/pull/271)
- TestRunner Wait for all session workers to finish [PR275](https://github.com/jpos/jPOS-EE/pull/275)
- TagsConverter: correctly handle null values [PR277](https://github.com/jpos/jPOS-EE/pull/277)
- Upgrade Jetty to 9.4.50 [e387d16a](https://github.com/jpos/jPOS-EE/commit/e387d16a)
- Upgrade jPOS to 2.1.9 series [PR278](https://github.com/jpos/jPOS-EE/pull/278)
- DBManager Refactor in createCriteriaQuery to avoid npe and duplicate results [PR281](https://github.com/jpos/jPOS-EE/pull/281)
- SysConfig disable caching [87012c30](https://github.com/jpos/jPOS-EE/commit/87012c307e8218b49bb31ea52e9f4773fe54436c)
- Refactor Additional Amounts [PR285](https://github.com/jpos/jPOS-EE/pull/285)
- Upgrade Groovy to 3.0.20 [PR293](https://github.com/jpos/jPOS-EE/pull/293)
- Upgrade Jetty to 9.4.53.v20231009 [PR295](https://github.com/jpos/jPOS-EE/pull/295/files)
- Upgrade reference to JLine in Groovy module [PR297](https://github.com/jpos/jPOS-EE/pull/297)

### jPOS-EE 2.2.8 released 2022-02-02 

* Upgrade Hibernate to 5.5.0.Final [61949713](https://github.com/jpos/jPOS-EE/commit/61949713)
* Upgrade Gradle to 6.8.2 and `maven-publish` plugin [35b02548](https://github.com/jpos/jPOS-EE/commit/35b02548)
* Disable DB.createSchema by default [PR217](https://github.com/jpos/jPOS-EE/pull/217)
* GLSession.getMinBalance, getMaxBalance [PR218](https://github.com/jpos/jPOS-EE/pull/218)
* Upgrade Hibernate to 5.5.4.Final [0756f3a1](https://github.com/jpos/jPOS-EE/commit/0756f3a1)
* Status: Use source column to relate syslog events [PR221](https://github.com/jpos/jPOS-EE/pull/221)
* Add getAffectedLayers helper [PR224](https://github.com/jpos/jPOS-EE/pull/224)
* Upgrade Jodatime to 2.10.12 [c0fbf7f5](https://github.com/jpos/jPOS-EE/commit/c0fbf7f5)
* Status: Use source column to relate syslog events [PR221](https://github.com/jpos/jPOS-EE/pull/221)
* Upgrade Netty to 4.1.69.Final [c6ca9040](https://github.com/jpos/jPOS-EE/commit/c6ca9040)
* Avoid NPE on createBalanceCache [PR232](https://github.com/jpos/jPOS-EE/pull/232)
* Add TxnId.create Instant support [7cf42e47](https://github.com/jpos/jPOS-EE/commit/7cf42e47)
* New 'cmf' module [PR234](https://github.com/jpos/jPOS-EE/pull/234)
* Bump JDOM to 2.0.6.1 - fixes CVE-2021-33813 [78c4fd6c](https://github.com/jpos/jPOS/commit/78c4fd6cb)
* Upgrade Logback to 1.2.8 [fadf47ba](https://github.com/jpos/jPOS-EE/commit/fadf47ba)
* Upgrade ElasticSearch to 7.16.1 [PR235](https://github.com/jpos/jPOS-EE/pull/235)
* QRest Router - put METHOD in Context [2da98129](https://github.com/jpos/jPOS-EE/commit/2da98129)
* QuartJobs autoconfigure [619ba38a](https://github.com/jpos/jPOS-EE/commit/619ba38a206adda0767b6de205d43f091c11c671)
* Avoid NPE in BLException.getDetailedMessage [PR236](https://github.com/jpos/jPOS-EE/pull/236)
* upgrade postgres driver to 42.2.13 (CVE-2020-13692) [PR237](https://github.com/jpos/jPOS-EE/pull/237)
* BinLog FD leak [PR247](https://github.com/jpos/jPOS-EE/pull/247)

### jPOS-EE 2.2.7 released 2021-06-04

* Run tests against all recent Java versions and migrate tests to junit5 [PR108](https://github.com/jpos/jPOS-EE/pull/108)
* Add QRest Static and Dynamic content participants [80090d50](https://github.com/jpos/jPOS-EE/commit/80090d50)
* QRest SendResponse Release request ByteBuf [6322db90](https://github.com/jpos/jPOS-EE/commit/6322db90)
* Upgrade Jackson to 2.10.0.pr1 [e0b48543](https://github.com/jpos/jPOS-EE/commit/e0b48543)
* Add CryptoServiceKeyStoreProvider[f5a9f74a](https://github.com/jpos/jPOS-EE/commit/f5a9f74a)
* Add DB.getDialect() method [ce5a893f](https://github.com/jpos/jPOS-EE/commit/ce5a893f)
* Add miniGL native getBalance calculation [2851fbe9](https://github.com/jpos/jPOS-EE/commit/2851fbe9b11)
* Add flyWay module [2bee08b6](https://github.com/jpos/jPOS-EE/commit/2bee08b6)
* Add Groovy group selector [PR111](https://github.com/jpos/jPOS-EE/pull/111)
* Upgrade Netty to 4.2.42.Final (fixes CVE-2019-16869) [e8f6a7ee](https://github.com/jpos/jPOS-EE/commit/e8f6a7ee)
* New PASSWD cli command, to change an eeuser's password [PR113](https://github.com/jpos/jPOS-EE/pull/113)
* Updated dependencies [PR114](https://github.com/jpos/jPOS-EE/pull/114)
* GroovyParticipant: Support [] syntax with generic objects for accessing Context entries in scripts [PR116](https://github.com/jpos/jPOS-EE/pull/116)
* HttpQuery added BasicAuthentication support [3a148238](https://github.com/jpos/jPOS-EE/commit/3a148238)
* Fix gradle deprecation warnings on Gradle 6. [PR122](https://github.com/jpos/jPOS-EE/pull/122)
* GroovyParticipant: default NO_JOIN [PR127](https://github.com/jpos/jPOS-EE/pull/127)
* New method to get the JChannel initiated by ReplicatedSpace [PR129](https://github.com/jpos/jPOS-EE/pull/129)
* MiniGL acct.children now lazy=true instead of lazy=extra [3de6c1d8](https://github.com/jpos/jPOS-EE/commit/3de6c1d8ae83dac7e43edf55940fa2f2340213a0)
* `GLSession.addAccount` now defaults to 'fast' [b0b86ef1](https://github.com/jpos/jPOS-EE/commit/b0b86ef1)
* ProtectDebugInfo: Make wipe and protect iso paths [PR136](https://github.com/jpos/jPOS-EE/pull/136)
* Add a new UserType to map jsonb columns [PR137](https://github.com/jpos/jPOS-EE/pull/137)
* GroovyParticipant now provides metamethod equivalents of Caller.info [PR138](https://github.com/jpos/jPOS-EE/pull/138)
* Moved DateUtil from jposee-syslog to jpos core [PR141](https://github.com/jpos/jPOS-EE/pull/141)
* Honor hibernate.cfg.xml when provided [issue-135](https://github.com/jpos/jPOS-EE/issues/135)
* Heartbeat method getDetail made protected so that derived classes can [PR142](https://github.com/jpos/jPOS-EE/pull/142)
* Upgrade Postgresql JDBC driver to 4.2.11 [72eda464](https://github.com/jpos/jPOS-EE/commit/72eda464)
* Remove useless max-random-operations feature from CryptoService [PR147](https://github.com/jpos/jPOS-EE/pull/147)
* Upgrade Quartz to 3.2.2 (CVE-2019-13990) [91ea675c](https://github.com/jpos/jPOS-EE/commit/91ea675c)
* add TxnId.toFile [525323bf](https://github.com/jpos/jPOS-EE/commit/525323bf)
* MiniGL adds on-delete="cascade" to BalanceCache, Checkpoint and AccountLock [ea27be24](https://github.com/jpos/jPOS-EE/commit/ea27be24)
* Add DBFilter functional interface [PR154](https://github.com/jpos/jPOS-EE/pull/154)
* Adding redirect-strategy to HttpQuery [PR156](https://github.com/jpos/jPOS-EE/pull/156)
* Added versions of createReverse able to preserve tags of entries [PR159](https://github.com/jpos/jPOS-EE/pull/159)
* Refactor binlog to use AsynchronousFileChannel API [PR160](https://github.com/jpos/jPOS-EE/pull/160)
* Close participant db.close should be in a finally block [Issue-157](https://github.com/jpos/jPOS-EE/issues/157)
* Added elastic search log integration [PR164](https://github.com/jpos/jPOS-EE/pull/164)
* ProtectDebugInfo: allow wiping of TLVList items. [PR165](https://github.com/jpos/jPOS-EE/pull/165)
* GroovyParticipant and GroovyRequestListener accept classpath config [PR166](https://github.com/jpos/jPOS-EE/pull/166)
* GLSession add abiity to force dialect [070ef06f](https://github.com/jpos/jPOS-EE/commit/070ef06fd2f91ba71d88145d3cfe26dc574fcbb2)
* Gives HttpQuery subclasses ability to customize HTTP client [PR182](https://github.com/jpos/jPOS-EE/pull/182)
* minigl: Allow using embedded postgres in unit tests [PR180](https://github.com/jpos/jPOS-EE/pull/180)
* Upgrade Hibernate to 5.4.22.Final [6c2b4e14](https://github.com/jpos/jPOS-EE/commit/6c2b4e14)
* Optionally bypass certificate validation [PR189](https://github.com/jpos/jPOS-EE/pull/189)
* Sort out compatibility issues with Microsoft SQL Server regarding max field lengths. [PR191](https://github.com/jpos/jPOS-EE/pull/191)
* Add github workflow. [PR195](https://github.com/jpos/jPOS-EE/pull/195)
* Reuse balance cache in createBalanceCache's getBalance [PR202](https://github.com/jpos/jPOS-EE/pull/202)
* Status: use the 'Environment' class to get the Monitor properties [PR203](https://github.com/jpos/jPOS-EE/pull/203)
* Added SeqNoMgr.get methods [d957b09e](https://github.com/jpos/jPOS-EE/commit/d957b09eedb5bc4593826f3fc29c152941f68942)
* QRest.SendResponse - add ability to override mapper [fc415a64](https://github.com/jpos/jPOS-EE/commit/fc415a64)
* SysLog.detail and trace, use 'string' instead of 'text' [3d867058](https://github.com/jpos/jPOS-EE/commit/3d867058a59b0baefa072b89114245a6ef9cbe03)
* Jetty: externalize keystore password configuration. [PR207](https://github.com/jpos/jPOS-EE/pull/207)
* HttpQuery: handle response 204 (no content) [PR209][https://github.com/jpos/jPOS-EE/pull/209)
* Status: add method overloads that accept the status group name as argument [PR210](https://github.com/jpos/jPOS-EE/pull/210)
* HttpQuery: add hability to configure HTTP version [PR213](https://github.com/jpos/jPOS-EE/pull/213)
* MiniGL GLTransaction simplify method  [PR214](https://github.com/jpos/jPOS-EE/pull/214)
* GLSession addJournal() [PR215](https://github.com/jpos/jPOS-EE/pull/215)

### jPOS-EE 2.2.6 released 2019-06-16

* Larger detail in GLTransaction and GLEntry [2d128b20](https://github.com/jpos/jPOS-EE/commit/2d128b20)
* Upgrade to Vaadin 8.5.2 [dc2ad625](https://github.com/jpos/jPOS-EE/commit/dc2ad625)
* Fix on ConsumersView to set roles when creating new consumer [PR88](https://github.com/jpos/jPOS-EE/pull/88)
* Upgrade to Vaadin Gradle Plugin 1.4.1 [dca42911](https://github.com/jpos/jPOS-EE/commit/dca429117ff646e77b04dbf45d0fc589084510e5)
* Upgrade to Hibernate 5.3.7.Final [4c76fc73](https://github.com/jpos/jPOS-EE/commit/4c76fc73)
* Use Consumer.hash insteaed of Consumer.secureData to store secret [fe90fc92](https://github.com/jpos/jPOS-EE/commit/fe90fc92)
* Multi-tenant support - realm roles [PR89](https://github.com/jpos/jPOS-EE/pull/89) - **WARNING:** requires database migration.
* **Security**: Removed Vaadin7 dependencies [079a8d4](https://github.com/jpos/jPOS-EE/commit/079a8d429b983ae7fee6019c501b98e01ae11861) related to [CWE-502](https://cwe.mitre.org/data/definitions/502.html) - Deserialization of Untrusted Data
* QRest's ValidateParams now accepts type of param [PR90](https://github.com/jpos/jPOS-EE/pull/90)
* Upgrade Jackson to 2.9.8 [db8ef91c](https://github.com/jpos/jPOS-EE/commit/db8ef91c)
* Util.floor and Util.ceil with precision param [PR91](https://github.com/jpos/jPOS-EE/pull/91)
* Fixed issue with Hibernate key-many-to-one schema generation [466d074a](https://github.com/jpos/jPOS-EE/commit/466d074a)
* Avoid reusing SecureRandom in CryptoService [#92)(https://github.com/jpos/jPOS-EE/issues/92)
* New 'seqno' module [f7a9d9d3](https://github.com/jpos/jPOS-EE/commit/f7a9d9d3)
* minigl: add Util.nextFloor(Date, int) [PR93](https://github.com/jpos/jPOS-EE/pull/93)
* Add route support at qrest's server level [405dae71](https://github.com/jpos/jPOS-EE/commit/405dae71)
* Upgrade to JGropups 4.0.16.Final [52842f45](https://github.com/jpos/jPOS-EE/commit/52842f45)
* Added QI MarkdownView [1a8b27d7](https://github.com/jpos/jPOS-EE/commit/1a8b27d7b60a4d634ca14d341b23276d0f0766e3)
* Upgrade Hibernate to 5.3.8.Final [04a59bfa](https://github.com/jpos/jPOS-EE/commit/04a59bfa)
* [b905666f](https://github.com/jpos/jPOS-EE/commit/b905666ff)
* Improved ProtectDebugInfo performance and error checking [b905666f](https://github.com/jpos/jPOS-EE/commit/b905666ff)
* Upgrade MySQL JDBC driver to 8.0.15 [ef59f9b9](https://github.com/jpos/jPOS-EE/commit/ef59f9b990)
* Upgrade logback to 1.2.3 [274d5d28](https://github.com/jpos/jPOS-EE/commit/274d5d284)
* Upgrade Hibernate to 5.4.1.Final, c3p0 to 0.9.5.3 [df59ec4d](https://github.com/jpos/jPOS-EE/commit/df59ec4d411623a0fe4252e487a1ffbd949be8bc)
* Upgrade Jetty to 9.4.15.v20190215 [938ee4fc](https://github.com/jpos/jPOS-EE/commit/938ee4fcd4)
* Upgrade Json Schema Validator and Guava [88169042](https://github.com/jpos/jPOS-EE/commit/88169042e84)
* Add helper `DBManager.byId` method [PR96](https://github.com/jpos/jPOS-EE/pull/96)
* Upgrade Gradle to 5.3 [de9cdabc](https://github.com/jpos/jPOS-EE/commit/de9cdabc)
* Upgrade JodaTime to 2.10.2 [a41bc308](https://github.com/jpos/jPOS-EE/commit/a41bc308e317)
* Rewriting GLSession#getRecentCheckpoint in HQL to avoid hibernate issues with HBMs and composite-id [19af409b](https://github.com/jpos/jPOS-EE/commit/19af409b) 
* Groovy classes now honor ${} syntax for the src attribute [PR168](https://github.com/jpos/jPOS-EE/pull/168)
* Allow LoginView to be extended to implement custom Login behaviour (https://github.com/jpos/jPOS-EE/pull/172)

### jPOS-EE 2.2.5 - released 2018-09-19

* SAFMonitor moved into its own `saf-monitor` module [9aab10d](https://github.com/jpos/jPOS-EE/commit/9aab10d)
* New ManagerSupport class, with basic DB operations. SysConfigManager signature change on getAll method. [3ac9d32b](https://github.com/jpos/jPOS-EE/commit/3ac9d32bef6b7037d77633c3a80ba9c945a94cdb)
* ReplicatedSpace handle expirable space listeners [92b5d371](https://github.com/jpos/jPOS-EE/commit/92b5d371)
* Upgrade JGroups to 4.0.4.Final [58a2a041](https://github.com/jpos/jPOS-EE/commit/58a2a0412ec7939ffc15a00ad1bcbb67d27a1f27)
* GroovyParticipant huge performance improvements [f56a1f62](https://github.com/jpos/jPOS-EE/commit/f56a1f62)
* TagsConverter properly deal with empty tags [66ff3d2f](https://github.com/jpos/jPOS-EE/commit/66ff3d2f)
* Upgraded Jetty to 9.4.5.v20170502, Vaadin to 8.1.5 [da7f4e42](https://github.com/jpos/jPOS-EE/commit/da7f4e42)
* Upgraded Gradle Vaadin Plugin to 1.2.4 [99e9838e](https://github.com/jpos/jPOS-EE/commit/99e9838e)
* CREATESCHEMA now supports config modifier [78c36bff](https://github.com/jpos/jPOS-EE/commit/78c36bff)
* Added support for multiple session factories in DBInstantiator [PR54](https://github.com/jpos/jPOS-EE/pull/54)
* Added cryptoservice module [f375b1b2](https://github.com/jpos/jPOS-EE/commit/f375b1b2)
* Added TxnId helper [79701edc](https://github.com/jpos/jPOS-EE/commit/79701edc)
* Improved handling of headers in client simulator [536221cb](https://github.com/jpos/jPOS-EE/commit/536221cb)
* Upgrade Vaadin to 8.2.0 [4948141f](https://github.com/jpos/jPOS-EE/commit/4948141f)
* Avoid reusing Quartz default scheduler - issue #67 [9fb8ed99](https://github.com/jpos/jPOS-EE/commit/9fb8ed9979c23f058d917af187b422a1a2ca39fc)
* ProtectDebugInfo now supports wipe-ISOMsg properties [8f994273](https://github.com/jpos/jPOS-EE/commit/8f99427303dfbb1f1ee5eaff1e5486ff0914e73a)
* Fixed typo in `DBInstantiator.config-modifier` [6b1fe264](https://github.com/jpos/jPOS-EE/commit/6b1fe264)
* Upgrade Gradle to 4.6 [2d07beb9](https://github.com/jpos/jPOS-EE/commit/2d07beb9)
* Use independent semaphores per config modifier in DB object [47e734f0](https://github.com/jpos/jPOS-EE/commit/47e734f0)
* Upgrade Jackson to 2.9.4 [225eb349](https://github.com/jpos/jPOS-EE/commit/225eb349)
* Added QRest module [04ee96f5](https://github.com/jpos/jPOS-EE/commit/04ee96f5)
* Upgrade Hibernate to 5.2.17.Final [2b40033a](https://github.com/jpos/jPOS-EE/commit/2b40033a)
* added CryptoService lock/unlock [a36f269b](https://github.com/jpos/jPOS-EE/commit/a36f269b1b10e9f88267fed9a571be045c499c6e)
* added CryptoServer module [bb1d58b7](https://github.com/jpos/jPOS-EE/commit/bb1d58b7)
* Performance issue in minigl module getBalance() [issue #76](https://github.com/jpos/jPOS-EE/issues/76)
* ManagerSupport renamed to DBManager with enhanced features [issue #77](https://github.com/jpos/jPOS-EE/issues/77)
* Get accountdetail options [PR78](https://github.com/jpos/jPOS-EE/pull/78)
* CryptoService now uses unlock Supplier<String> [facdf52b](https://github.com/jpos/jPOS-EE/commit/facdf52b)
* Import now post transaction (honouring transaction rules) [232f82588f65...f0f4ff680f9c](https://github.com/jpos/jPOS-EE/compare/232f82588f65...f0f4ff680f9c)
* Added miniGL CHKCACHE [99baa2f3](https://github.com/jpos/jPOS-EE/commit/99baa2f3)
* Upgrade JodaTime to 2.10 [c9b777d1](https://github.com/jpos/jPOS-EE/commit/c9b777d1)
* Quartz Implement TriggerListener [PR82](https://github.com/jpos/jPOS-EE/pull/82)
* QRestServer accepts 'content' property [5b3f7180](https://github.com/jpos/jPOS-EE/commit/5b3f7180)
* Modify DBAction and DB.exec to use type inference [PR88](https://github.com/jpos/jPOS-EE/pull/84)
* Added QRest ValidateParam and ResultCode [90a8a457](https://github.com/jpos/jPOS-EE/commit/90a8a457)
* Added iso over http support [PR86](https://github.com/jpos/jPOS-EE/pull/86)

### jPOS-EE 2.2.4 -- released 2017-05-27
* Use jPOS 2.1.0
* Upgrade Hibernate to 5.2.6.Final [bae14b7](https://github.com/jpos/jPOS-EE/commit/bae14b7)
* Upgrade Vaadin to 7.7.6, Jetty to 9.2.19 [ffc5332](https://github.com/jpos/jPOS-EE/commit/ffc5332)
* Added contributed `DBInstantiator` [PR43](https://github.com/jpos/jPOS-EE/pull/43)
* Adding module db-mssql for Microsoft SQL Server [PR46](https://github.com/jpos/jPOS-EE/pull/46)
* ClientSimulator adds ability to ignore response [88e820a](https://github.com/jpos/jPOS-EE/commit/88e820a)

### jPOS-EE 2.2.3 -- released 

* remove stdout output from `DB.createSchema` [PR42](https://github.com/jpos/jPOS-EE/pull/42)
* Added ADDUSER, RMUSER, ADDROLE, RMROLE, ADDSYSCONFIG, RMSYSCONFIG commands [19cd00f](https://github.com/jpos/jPOS-EE/commit/19cd00f)
* Upgrade jPOS to 2.0.10
* Added 'binlog' module [ab87c69](https://github.com/jpos/jPOS-EE/commit/ab87c69)

### jPOS-EE 2.2.2 -- released 2016-08-23 (tagged v_2_2_2)[https://github.com/jpos/jPOS-EE/releases/tag/v2_2_2]

* Upgrade to Hibernate 5.2.1.Final [1d24378a](https://github.com/jpos/jPOS-EE/commit/1d24378a9d1b5dac21a94046b0836b87e3ab1973)
* Temporarily disable automatic constraint creation in Account.hbm.xml [ca814302](https://github.com/jpos/jPOS-EE/commit/ca8143025f0aa58c75b6c9f84c3e994b9c06405e)
* Hibernate `current_session_context_class` now defaults to `managed`, max c3p0 sessions 100 [aae0f19](https://github.com/jpos/jPOS-EE/commit/aae0f19)
* miniGL: Added addTag method to GLTransaction and GLEntry [8f842a4](https://github.com/jpos/jPOS-EE/commit/8f842a4)
* miniGL: Added hasTag [db5aee2](https://github.com/jpos/jPOS-EE/commit/db5aee2)
* Use JPA annotations in sysconfig [23e2a18](https://github.com/jpos/jPOS-EE/commit/23e2a18)
* Add `boolean running()` method to QuartzJobSupport
* Started work on QI (Q2 user interface) [bf52f2](https://github.com/jpos/jPOS-EE/commit/bf52f2)
* MiniGL reduce use of instanceof in Account class [263c272](https://github.com/jpos/jPOS-EE/commit/263c272)
# Upgrade to Vaadin 7.7.5 [79fe611](https://github.com/jpos/jPOS-EE/commit/79fe611)

### jPOS-EE 2.2.1 -- released 2016-07-21

* Upgrade to Hibernate 5.1.1.Final [7a68ba3](https://github.com/jpos/jPOS-EE/commit/7a68ba3)
* Use commons-lang on a per-module basis instead of core [ea109f3](https://github.com/jpos/jPOS-EE/commit/ea109f3)
* Validate not null in TagsType replace [PR37](https://github.com/jpos/jPOS-EE/pull/37)
* GLTransaction extends Cloneable [PR38](https://github.com/jpos/jPOS-EE/pull/38)
* UserManager now updates passwordChanged and forcePasswordChange fields [f7f309](https://github.com/jpos/jPOS-EE/commit/f7f3097ae4a21c0816bda32ab2d03210c6a906b0)
* Added `groovy` module [5d1d1d8](https://github.com/jpos/jPOS-EE/commit/5d1d1d8)
* Added experimental GroovyParticipant [c597f0e](https://github.com/jpos/jPOS-EE/commit/c597f0e)
* Updated dependencies (slf4j, logback, jetty, servlet-api, websocket, jetty, jackson) [50e4e55](https://github.com/jpos/jPOS-EE/commit/50e4e55)
* Fixed race condition in MiniGL createBalanceCache [11d56e4c](https://github.com/jpos/jPOS-EE/commit/11d56e4c7190c672fb0aff2a2c8fe59771f6dd23) - follow-up fix in [758ce05](https://github.com/jpos/jPOS-EE/commit/758ce05).

### jPOS-EE 2.2.0 -- released 2016-04-20

Starting with this version, we move to [Semantic Versioning](http://semver.org/).
Stable releases will be available from now on in the [jPOS Maven Repo](http://jpos.org/maven).

### jPOS-EE 2.1.1-SNAPSHOT

* Login/Password properties in User (no longer in eeuser_props) [34f6f43](https://github.com/jpos/jPOS-EE/commit/34f6f43a91699b93f73b37401eba306e7922b3a6) - warning, requires `ALTER TABLE`
* Upgrade Hibernate to 5.0.5.Final [c755bf8](https://github.com/jpos/jPOS-EE/commit/c755bf8)
* Upgrade to jdom2 [e83bfab](https://github.com/jpos/jPOS-EE/commit/e83bfab)
* DB now supports multiple configs [631ba70](https://github.com/jpos/jPOS-EE/commit/631ba70)

### jPOS-EE 2.1.0-SNAPSHOT
* Upgrade to Hibernate 5.0.2 (e64f52e...4787f7c)[https://github.com/jpos/jPOS-EE/compare/e64f52eda7b2...4787f7c3e41d]
* Upgrade Gradle to 2.8
* dbsupport: Add CREATESSCHEMA CLI command [9f3a814](https://github.com/jpos/jPOS-EE/commit/9f3a814)
* dbsupport: Added Tags usertype and converter [bb762a5](https://github.com/jpos/jPOS-EE/commit/bb762a5)
* Upgrade Jetty version to 9.2.14.v20151106 [1289e24](https://github.com/jpos/jPOS-EE/commit/1289e24)
* Added DB.unwrap to dbsupport [7e6bc6f](https://github.com/jpos/jPOS-EE/commit/7e6bc6f)
* Added ObjectNodeConverter & JsonType to allow JSON persistency [PR33](https://github.com/jpos/jPOS-EE/pull/33)
* Added DebugDB participant [410e75b](https://github.com/jpos/jPOS-EE/commit/410e75b)

### jPOS-EE 2.0.9-SNAPSHOT
* Move baseline to Java 1.8 [bb6d006](https://github.com/jpos/jPOS-EE/commit/bb6d006)
* UserManager defaults to `VERSION.ONE (PBKDF2WithHmacSHA256)` hash; please note this requires an `ALTER TABLE eeuser` as the `password` column is now called `passwordHash` [d943fc9](https://github.com/jpos/jPOS-EE/commit/d943fc9)
* Update Jodatime to 2.8 [565c729a](https://github.com/jpos/jPOS-EE/commit/565c729adda44f5b8ed131e8f22cd00d9e6be302)
* Migrated rspace module from old jPOS-EE repo [eeabc135](https://github.com/jpos/jPOS-EE/commit/eeabc1354ec5864e0f1a405966aaa852e0f0b4e2)
* Upgrade to Hibernate 4.3.10.Final [f6d127e6](https://github.com/jpos/jPOS-EE/commit/f6d127e604c778260d863611362b8570daa1808f)
* Add `testbed` module [b5177f6](https://github.com/jpos/jPOS-EE/commit/b5177f6)
* Add DB.exec and DB.execWithTransaction [a5a60d5](https://github.com/jpos/jPOS-EE/commit/a5a60d5)
* Add testbed module [aa282d8](https://github.com/jpos/jPOS-EE/commit/aa282d8)
* Add BeanDiff [b5d8a92](https://github.com/jpos/jPOS-EE/commit/b5d8a92)
* Add eerest module [8f04653](https://github.com/jpos/jPOS-EE/commit/8f04653)
* Upgrade logback to 1.1.3 [469702c](https://github.com/jpos/jPOS-EE/commit/469702c)
* Upgrade mysql-connector-java to 5.1.36 [980fa1e](https://github.com/jpos/jPOS-EE/commit/980fa1e)
* User and Consumer, added start and end date [681af75](https://github.com/jpos/jPOS-EE/commit/681af75)
* Add FSDMsgX module [5a1ab03f](https://github.com/jpos/jPOS-EE/commit/5a1ab03f0007884366d8b501a9ff9b3b88d34460)
* Add eager fetch profile to Revision.hbm [PR-28](https://github.com/jpos/jPOS-EE/pull/28)
* Add miniGL.GLEntry tag related helper methods [efb7dd6](https://github.com/jpos/jPOS-EE/commit/efb7dd6)
* Minor changes in BeanDiff (removed some warnings) [3a1b404](https://github.com/jpos/jPOS/commit/3a1b404)
* Add `org.jpos.rest.RestAction` [3812991](https://github.com/jpos/jPOS-EE/commit/3812991)
* TestRunner Use the header in the response instead of a null [PR-31](https://github.com/jpos/jPOS-EE/pull/31)
* Upgrade Hibernate to 4.3.11.Final [62f4215a](https://github.com/jpos/jPOS-EE/commit/62f4215af566e11b34abe06c40d9631ee0c0b928)
* add createReverse(withTags, withoutTags) variant [579e1c2](https://github.com/jpos/jPOS-EE/commit/579e1c2)
* Upgrade sshd-core to 0.14.0 [28aeb17](https://github.com/jpos/jPOS-EE/commit/28aeb17)
* SSHD non interactive commands [7c60899](https://github.com/jpos/jPOS-EE/commit/7c60899)

### jPOS-EE 2.0.8 -- released 2015-02-28
