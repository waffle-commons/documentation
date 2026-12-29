# Changelog — waffle-commons/documentation

All notable changes to this repository are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Released in lockstep with the Waffle Commons umbrella tag.

> This repository carries no PHP package — it is the canonical Diátaxis documentation tree,
> tagged alongside the framework so every release has a matching documentation snapshot.
> Entries begin at `0.1.0-beta6`, when this changelog was introduced; earlier tags
> (`0.1.0-alpha5` → `0.1.0-beta5`) exist but were not accompanied by release notes here.

## [Unreleased]

### Added
- `how-to/upgrade-to-1.0.md`, "How to Upgrade from the Beta Series to 1.0" (DOC-01). It covers the requirements that
  move (PHP `^8.5.14`, Predis 3, the auth and OTel library floors), the two compiled artefacts to
  rebuild, the contract signatures an implementer or a caller follows, and what the boot now checks: the key-material
  rule, the bounded settings, the container lock and the DIAG-02 compliance scan. Then come the behaviour that
  changed, what the beta8 skeleton adds to an application's own code, the deprecations to replace, and the move to
  `1.0.0-RC1` and `1.0.0`. The README links it.
- `reference/index.md` is now the map of the documentation: one row per component, with its tutorials, how-to guides,
  reference pages and explanations. The umbrella's `wfl docs:coverage` checks that map, and that every public type is
  named in a reference page, that every name, constructor argument and signature on a page exists in the code with the
  same types and defaults, that the `wfl` and `bin/waffle` commands match, and that every link leads somewhere.
- `reference/wfl.md` lists every command of the CLI; it left out most of them.

### Changed
- What `wfl docs:coverage` found on its first run is corrected:
  - 59 public types had no mention in a reference page: among them auth's exceptions and login states
    (`reference/auth.md`), the ten makers (`reference/console.md`), the CSRF and HTTP-client exception interfaces
    (`reference/contracts.md`), and `AtomicFile`, `PhpLint` and `KeyMaterial`'s neighbours (`reference/utils.md`).
  - Signatures that had moved: `$peerIp` in the auth bridge, `$maxTimeMs` in the MongoDB driver, `$maxSeries` in
    `ApcuMetricStore`, whose writes `reference/telemetry.md` still called non-atomic, and the last argument of every
    `Assert` method.
  - `reference/routing.md`, `how-to/routing.md`, `reference/contracts.md` and `reference/data.md` named types and
    members that no longer exist.
  - `reference/security.md` says what each of the ten security levels checks. The index said that every enum lives in
    an `Enum` namespace and that there are nine makers: such a namespace holds only enums, and the makers are ten.
- Six pages that still carried an older stamp are read against the beta8 code and corrected:
  - `reference/connection-pool.md`, `how-to/configure-connection-pooling.md` and
    `explanation/connection-pooling.md`: a write request commits when its controller returns any response, a `4xx` or a
    `5xx` included, and only an exception rolls back (the pages said `2xx`); each worker has its own pool, so the
    database must accept W × `maxConnections` connections; the size is configurable; two examples did not run.
  - `reference/telemetry-otel.md`: `OtelTracer::reset()`, what `end()` does when called again, and what is required.
  - `explanation/architecture.md`: the 25 components (it listed 21), what the guard enforces, the middleware order.
  - `explanation/performance.md`: where a proxied body is held, and which claims are measured. Its figures are unchanged.
- The tutorials, followed on the beta8 tree: `tutorials/quick-start.md` and `tutorials/first-async-and-telemetry.md`
  from end to end, `tutorials/first-secured-crud-endpoint.md` except its two database steps, whose footer keeps its
  older version until they are. The commands, the code and the answers are those of today, a refused token's 401
  included, and no page promises a duration.
- `reference/data.md` and `how-to/upgrade-to-1.0.md`: how `SQLRepository::save()` writes a record that has an identity
  on MySQL and MariaDB, and that a mapper's `toRow()` returns every column the table requires.
- The changes of late December, each page checked against the source:
  - `reference/cache.md`, `reference/pipeline.md` and `reference/core.md`: the framework's own exceptions for a cache or
    a readiness probe that cannot be built, and for a controller that cannot run.
  - `explanation/performance.md`: php-fpm's throughput holds for a database connection opened by every request.
  - `reference/webauthn.md` (the longest assertion body read) and `reference/http.md` (lowering the JSON limits).
  - `how-to/events.md` and `reference/event-dispatcher.md`: a listener implements `EventListenerInterface` (the
    examples did not, so discovery would have ignored them), lives as long as its worker, and is reset by the container.
  - `how-to/register-and-verify-passkeys.md` and `reference/configuration-keys.md`: the `array` cache lasts one
    request, and passkeys then keep a `file` cache of their own. `reference/telemetry.md`: `MeteredCache` passes the
    end of the request on.
  - `reference/runtime.md`, `reference/http.md`, `tutorials/quick-start.md` and `how-to/upgrade-to-1.0.md`: the runtime
    answers a malformed request 400 and any other failure 500, and reports what it contains to its logger, which every
    `public/index.php` example now passes.
  - The routing and AOT pages: the router reads its routes from the code at every worker boot and uses no cache;
    `route:compile` is an export that no framework code loads, although the pages said `WAFFLE_AOT=1` used it.
  - `reference/queue.md` and `how-to/run-background-jobs.md`: a `QueueException` for a failed command has no previous
    exception, and the queue commands print the control characters of a reason as C escapes; so does every command
    (`reference/console.md`).
  - `reference/auth.md`, `reference/webauthn.md` and `how-to/authentication.md`: an RS256 key is an RSA key of 2048
    bits or more, a key provider that is down is asked again once every 10 seconds, a weak Basic hash is reported to
    the logger, and what a passkey login does with an unknown credential. `WebAuthnCeremony::finishRegistration()` and
    auth's `Base64Url` are deprecated; the upgrade guide names their replacements.
  - `how-to/rate-limit-requests.md` (new step 4), `reference/configuration-keys.md`, `how-to/run-on-kubernetes.md` and
    the upgrade guide: the template apps' pre-authentication bucket counts refused credentials only, 10 a minute, and
    each instance has its own `/readyz` bucket (`probes.instance`). `reference/security.md`, `reference/pipeline.md`,
    `reference/telemetry.md`, `reference/auth.md` and the metrics how-to: a denial log names the client and the TCP
    peer, and a refused bearer token is logged and counted. `reference/security.md` and `tutorials/quick-start.md` give
    `SecurityMiddleware` its real arguments: a `SecureContainer`, which holds the subject resolver.
  - `reference/http.md`, `reference/utils.md` (`RequestBodyError`, `LoggedRequestTarget`), `reference/core.md`,
    `reference/testing.md`, `how-to/serialize-dtos.md` and the upgrade guide: a posted JSON body is decoded up to 1 MiB
    and 64 levels, and one past that, or malformed, answers 413 or 400.
  - The defaults decided on 5 December are now in the code, and the pages follow: `reference/pipeline.md` and
    `tutorials/quick-start.md` (`TrustedHostMiddleware` refuses an empty list unless told otherwise),
    `reference/serializer.md` and `how-to/serialize-dtos.md` (`requireWriteProtected` is true by default),
    `reference/telemetry.md`, the metrics how-to, the observability explanation and the first-async tutorial (a
    refused scrape goes on to the application), `reference/security.md` and the rate-limit how-to (complete problem
    documents), `reference/error-handler.md` (now stamped `0.1.0-beta8`: also the `WWW-Authenticate` challenge and
    what a log entry records), `how-to/error-handling.md`, `how-to/validate-input.md` and the CRUD tutorial (RFC 9110
    titles), `reference/http.md` and `reference/utils.md` (`NumericHost`, reason phrases),
    `reference/routing.md` (`Router::$routes` is read-only), `reference/console.md` (exit 1 on findings, what each
    maker writes) and the upgrade guide.
  - Every example that throws a validation failure uses utils' `ValidationException`; four still threw waffle's
    deprecated copy. The controllers in the examples carry the class-level `#[Route]` without which the application
    refuses to start. The fan-out example of `how-to/defer-post-response-work.md` logs the cause instead of returning it.
  - `how-to/register-and-verify-passkeys.md`, `reference/configuration-keys.md` and the upgrade guide: who may
    register a passkey in the skeleton (`waffle.auth.webauthn.registration`), and what its two Compose files publish.
  - `reference/runtime.md`, `reference/wfl.md` and `how-to/upgrade-to-1.0.md`: `composer igor` and `wfl igor` run the
    pinned igor-php release through `scripts/igor-pinned.sh`, and `composer mago` the pinned Mago release through
    `scripts/mago-pinned.sh`.
  - The pages that say what they require name PHP 8.5.14, the oldest release beta8 installs on.
  - `how-to/run-on-kubernetes.md` and the upgrade guide: the database timeouts cover a server that is down, slow or
    unreachable, not one that is frozen while its machine still acknowledges packets; the page gives the effect,
    measured on a production image, and the remedy.
  - `how-to/upgrade-to-1.0.md` (section 6): the skeleton's request counter shows the status the client received.
    `how-to/secure-a-controller.md` and `reference/pipeline.md` give the template apps' middleware order as it is.
  - `reference/event-dispatcher.md`: a listener's priority orders the listeners of one event type, and one registered
    on an interface never runs before one registered on the event's class.
  - `how-to/make-outbound-calls-resilient.md` (new step 4: the five values that decide what an upstream's outage costs
    your own pages), `reference/data.md`, `reference/contracts.md`, `reference/http-client.md`,
    `reference/configuration-keys.md` and the upgrade guide: a circuit also opens on a run of failures.
  - The compiled container and `route:compile` are deprecated, so the AOT pages are rewritten around what stays, the
    compiled normalizers: `explanation/aot-compilation.md` (why), `how-to/enable-aot.md` (compile, check the log, leave
    the compiled container) and `reference/aot.md` (one section for all that `1.0.0-RC1` removes). The upgrade guide
    no longer asks for a rebuilt container, and no page promises a faster cold start.
  - `how-to/run-on-kubernetes.md`, `reference/configuration-keys.md`, `reference/pipeline.md`, `reference/data.md` and
    the upgrade guide: the template apps no longer require the database in `/readyz`, since a database that every
    instance shares took them all out of the load balancer at once.
  - `reference/routing.md`, `how-to/routing.md` and the upgrade guide: a method that carries `#[Route]` in a class that
    does not stops the boot (`MissingClassRouteException`).
  - `reference/configuration-keys.md`, `how-to/rate-limit-requests.md` and the upgrade guide: the skeleton refuses a
    Redis address that names a database.
  - `reference/log.md` (what a record keeps when a value cannot be encoded), `reference/http-client.md` (what the
    client span records of its target), `reference/utils.md` and `reference/webauthn.md` (one base64url spelling).
- `reference/configuration-keys.md`: `waffle.paths.root` is the preferred way to name the application root, and
  the `APP_ROOT` constant stays its fallback throughout 1.x (the EcoShield gateway's GW-16, decided 2026-12-05);
  container discovery reads `waffle.paths.controllers` and `waffle.paths.services` under that root.
- The beta8 behaviour changes are documented as they landed, each page stamped `0.1.0-beta8` and checked against
  the source: `reference/cache.md` (one JSON value codec, a TTL of zero or less deletes, the DSN-safe factory,
  `RedisCache::compute()` needs `EVAL`); `reference/telemetry.md` and `reference/pipeline.md` (the bearer
  token's key-material rule, `MIN_TOKEN_BYTES`, and its `InvalidMetricsTokenException` / `InvalidProbeTokenException`, proxied scrapers use
  the token, `TrustedHostMiddleware`'s `allowEmpty` and `UntrustedHostException`, the security-header floor, the
  readiness deadline), with the telemetry how-to, the Kubernetes how-to and the first-async tutorial (§7);
  `reference/async.md` and its how-to and explanation (one budget per request across drain rounds, what the Fiber
  does not isolate); `reference/routing.md`, `reference/aot.md` and `how-to/enable-aot.md` (exact paths, duplicate
  routes stop the boot, trie format 2, the write-protected compiled container and `waffle.paths.compiled_container`);
  `reference/console.md` (usage errors exit 64); `reference/security.md`, the CSRF explanation and the rate-limit
  how-to (the length-prefixed MAC input, IPv6 prefix keys, refusal logging); `reference/serializer.md`
  (`requireWriteProtected`); `reference/http-client.md` and the resilience how-to (the SSRF guard on by default,
  `withProxy()`, the counted statuses, `withCircuitGroup()`, numeric IPv4 shorthands refused, the retry budget
  cap); `reference/http.md` (the body-error attribute, the upload factory's `$baseDir`); `reference/runtime.md`,
  `reference/event-dispatcher.md` and `how-to/events.md`, `reference/auth.md` and `reference/webauthn.md`.
- Probes and metrics access, second pass: the template apps grant `/waffle-metrics` and the detailed `/readyz` report
  to nobody by default (`waffle.telemetry.metrics.token` / `METRICS_TOKEN` under the key-material rule, or an exact
  `allowed_ips` address), and mount the `/readyz` rate-limit bucket directly ahead of `ProbeMiddleware`; the
  middlewares apply the same rule themselves. `reference/pipeline.md`, `reference/telemetry.md`,
  `how-to/run-on-kubernetes.md`, `how-to/enable-telemetry-and-metrics.md`, the observability explanation and the
  first-async tutorial (§5–§7) follow.
- `reference/utils.md`, stamped `0.1.0-beta8`, documents the shared helpers: `Security\KeyMaterial` (`decode()`,
  `isStrong()`, `rule()`, hex read before base64, the all-digit key case), `Codec\Base64Url`, `Http\DefaultPort`,
  `Error\ErrorCapture` and `CapturedError`, and `Assert::parseCidr()` / `packedInCidr()`; `reference/http.md` records
  that `TrustedProxyClientIpResolver` parses its list through them (decimal-digit prefixes only, `/08` = `/8`).
- `reference/queue.md`, stamped `0.1.0-beta8`, documents the signed envelopes: `EnvelopeCodec`'s `signingKey` under the
  key-material rule (`MIN_SIGNING_KEY_BYTES`), the `mac` field and what it covers, the `tampered` reason (logged at
  `error`), what a key change sets aside and what a signature does not cover; and the dependency on
  `waffle-commons/utils`.
- The key-material rule in auth and security: `reference/auth.md` (stamped `0.1.0-beta8`) lists the constructors that
  apply it (`StaticKeyResolver`, `AuthBridgeSigner` / `AuthBridgeVerifier`, `ApiKeyAuthenticator`,
  `OauthTransactionCodec`, the `WebAuthnCeremony` decoy secret), the all-digit API key that reads as hex, and the Basic
  hash cost caps (bcrypt 4–14, SHA-crypt rounds 1–1,000,000, Argon2 m ≤ 262,144 KiB, t ≤ 8, p ≤ 16);
  `reference/security.md` and the CSRF explanation follow for `CsrfTokenManager`. `how-to/authentication.md` derives
  one key per purpose and gains §7, bridge interop (the HKDF labels, the per-purpose overrides,
  `legacy_raw_assertion_key`); the bridge explanation explains both.
- WebAuthn: `reference/webauthn.md` documents the sign-count contract of
  `CredentialRepositoryInterface::updateSignCount()` (monotonic, `0` over `0` the one exception), the construction
  warning without `SignCountCompareAndSetInterface`, and `WebAuthnCeremony`'s full constructor
  (`$registrations`, `$decoySecret`), `completeRegistration()` and `WebAuthnRegistrationStoreInterface`; the passkeys
  how-to replays registrations by ceremony id and gains §6, the skeleton demo (`register-start` returns `ceremony_id`,
  `register-finish` reads `X-Wfl-Webauthn-Registration`, login keeps `X-Wfl-Webauthn-Ceremony`, a Redis cache for
  passkeys outside `dev` and `test`, `waffle.auth.webauthn.enabled`); the explanation follows.
- `reference/configuration-keys.md`, stamped `0.1.0-beta8`, follows the skeleton's `config/app.yaml`: the telemetry
  access keys (`waffle.telemetry.metrics.*`), `waffle.security.cookie.secure` (required `true` outside `dev` and
  `test`), the `pre_auth` and `probes` buckets, `redis_prefix` and `ipv6_prefix_length`, the per-purpose bridge key
  overrides and `waffle.auth.legacy_raw_assertion_key`, `waffle.auth.webauthn.enabled` / `user_verification` /
  `redis_prefix`, `waffle.paths.root` and `waffle.paths.compiled_container`, the database `statement_timeout_ms`,
  `keepalives_*` and `tcp_user_timeout_ms`, and the key-material rule on every secret.
- The quick-start kernel sketch builds `TrustedHostMiddleware` with `allowEmpty` true only in `dev` and `test`.
- The 0.1.0-beta8 contracts wave, each page checked against the source. `reference/contracts.md` (stamped
  `0.1.0-beta8`) documents the container contract (`get(): object`, `set(object|string)`, `LockableContainerInterface`,
  the `@internal` `CompilableContainerInterface` and `CompiledContainerInterface`, the exception hierarchy),
  `StampedeProtectionInterface::compute()` as an optional capability that takes no lock, the `RetryPolicy` and
  `CircuitBreakerPolicy` ceilings, the CSRF `$binding` (`auth:<subject>` or `anon:<session id>`), the `?object` voter
  subject and resolver result, `object getInvalidValue()`, the controller-result and argument unions, the `@internal`
  console symbols, and the removals (`EventDispatcher\ListenerProviderInterface`, the `System` namespace,
  `ConnectionInterface::kind()` / `id()`, `ExitCode::isSuccess()` / `isFailure()`).
- Container and AOT: `reference/container.md` documents `get(): object`, `set(object|string)`, `lock()` and
  `classDefinitions()`, with an upgrade note on the compliance scan a `dev` boot now runs (`ComplianceException` and
  its fixes). `reference/aot.md`, `how-to/enable-aot.md` and the AOT explanation: the compiled container declares
  `get(string $id): object`, `container:compile` reads `CompilableContainerInterface::classDefinitions()` and refuses
  any other container, and both artefacts are regenerated after every framework upgrade (a beta7 artefact is a fatal
  error to load, not a fallback).
- Outbound resilience: `reference/http-client.md`, the resilience how-to and `reference/configuration-keys.md` give the
  retry budget ceiling as `RetryPolicy::MAX_BUDGET_MS` (120 000 ms), the range of every
  `waffle.http_client.resilience.*` and `breaker.*` key and the order base delay ≤ cap ≤ budget; a value out of range
  fails the boot.
- Cache and telemetry: `reference/cache.md` gives `compute()`'s exact signature (neither adapter locks);
  `reference/telemetry.md`, the telemetry how-to, the observability explanation and the first-async tutorial name
  `PoolStatsInterface::idleConnections()`, state that no shipped pool implements it (the pool gauges read zero), drop
  the `Histogram` metric type, which does not exist, and describe `observe()` as a summary.
- Routing, runtime and console: `reference/routing.md`, `how-to/routing.md` and `reference/pipeline.md` document the
  `ATTR_ARGUMENTS`, `ATTR_PATH` and `ATTR_NAME` request attributes, the composed route name, the class-level `#[Route]`
  and `MatchedRoute`'s string maps; `reference/runtime.md` the worker loop's failure rules and its optional logger;
  `reference/console.md` the `help` built-in, exit 64 for an unknown command, `withArgumentNames()` and the
  `container:compile` changes; `reference/async.md` and its how-to the single drain budget and its round limit;
  `reference/config.md` the concrete `YamlParser`; `reference/core.md` the `BaseController` row.
- Data and queue: `reference/data.md` documents `save()` as an upsert (the conflict target per backend) and the `null`
  operand (`IS NULL` / `IS NOT NULL`, with `eq()` / `neq()` only); the connection-pool pages: the pool extends
  `ResettableInterface` and a lease no longer exposes `kind()` or `id()`; `how-to/database-migrations.md`: one
  migration Job per deploy, no init container. `reference/queue.md`, `reference/testing.md` and the two queue how-tos:
  `DEFAULT_QUEUE` is `final`, `acknowledge()` and `release()` return `bool` (`false` when another worker settled the
  delivery first), `UnknownDeliveryException` means a missing receipt, and `InvalidQueueNameException` is listed.
- Auth and security: `reference/auth.md` drops `OAUTH_TRANSACTION_COOKIE` (the OAuth transaction codec returns a cookie
  value the application names) and lists the `*_KEY_INFO` labels, `WEBAUTHN_CEREMONY_HEADER`,
  `AuthenticationChallengeExceptionInterface` and `TokenSetInterface::isExpired(int $now)`. The WebAuthn pages place
  the challenge store, the registration store and the sign-count compare-and-set in `Contracts\Auth\WebAuthn` and
  name the skipped Level 3 backup-eligibility check. `reference/security.md`, the voter pages and the secured-CRUD
  tutorial: `decide()` takes `?object $subject` and `resolve()` returns `?object`. The CSRF explanation binds tokens to
  `auth:<subject>` or `anon:<session id>`. `reference/utils.md` and `how-to/validate-input.md`: `AssertValidator`
  reports the first violation.
- `README.md` introduces `0.1.0-beta8`, the API freeze: what the freeze promises (`contracts/BC-POLICY.md`), the
  spike verdicts, what upgrading from beta7 changes, and the skeleton image (FrankenPHP 1.14.3 on PHP 8.5.14). The
  navigation drops `#[Argument]` and the pool gauges, and points to the measured Beta-7 numbers.
- `how-to/enable-telemetry-and-metrics.md` step 3: `TracingMiddleware` records the status it sees, so the error
  handler goes again right after it, or every application exception is counted as a 500.
- `reference/connection-pool.md`: a connection left inside a transaction (its rollback failed) is never dispensed
  again, inside the ping freshness window or not.
- `reference/runtime.md`: under FrankenPHP the runtime hands the response to the client with
  `frankenphp_finish_request()` before `terminate()`, so deferred tasks no longer delay it.
- `reference/core.md`, `reference/configuration-keys.md` and `reference/aot.md`: the kernel takes its environment
  from `waffle.env`, then the `APP_ENV` process variable, then `prod` (GW-KERNEL-ENV), and only the compiled
  container's write protection depends on it. `core.md` no longer says `boot()` sets the `$booted` guard:
  `configure()` does.
- `reference/http-client.md`, `reference/contracts.md` and the resilience how-to: a circuit's name is its origin,
  followed by a space and its group with `withCircuitGroup()`, in the metric labels, the `CircuitStateChanged`
  event and the `CircuitOpenException` message; each group is a circuit of its own, so the groups must stay a
  small, fixed set (GW-12).
- The passkey pages (`reference/webauthn.md`, `how-to/register-and-verify-passkeys.md`,
  `explanation/webauthn-passkeys.md`) and the upgrade guide state that `WebAuthnLibAdapter` refuses a ceremony
  in a cross-origin iframe, at registration and at login (SPK-03).

### Deprecated
- The pages mark the beta8 deprecations, all removed in `1.0.0-RC1`: telemetry `Support\Coerce`, config
  `Trait\ParserTrait`, async `InvalidBudgetException::budget()`, routing `RequestTrait`, `Router::$directory` /
  `$files` and `RouteDiscoverer::discover()`'s container parameter, http-client `Client::CONNECT_TIMEOUT_MS` /
  `TIMEOUT_MS`, runtime `ProcessAuditRunner::openProcess()`.
- The contracts wave's deprecations, all removed in `1.0.0-RC1`: `#[Route]`'s `arguments:`, `#[Argument]` and
  `RouterInterface::boot()`; `BaseControllerInterface`; `RetryingClient::MAX_BUDGET_MS`; `Cache\Constant::DEFAULT_TTL`;
  `Contracts\Http\ServerRequestFactoryInterface`; the CSRF manager's `refresh()`, `revoke()` and `hasValid()`;
  `ArgvInput::bindArgumentNames()`; auth's own `WebAuthnChallengeStoreInterface`; the unused `Constant` members
  (listed in `reference/contracts.md`); and the reactive broadcast surface, which is not part of 1.0.

### Removed
- The reactive broadcast pages: `reference/broadcast.md`, `how-to/broadcast-state-changes.md` and
  `explanation/reactive-broadcast.md`. The index, the README, `reference/async.md` and the architecture explanation
  now describe the surface as deprecated, and no page links to the removed ones.

### Fixed
- `reference/openapi.md`, the OpenAPI how-to and the upgrade guide: `ApiDocsMiddleware`'s constructor lists
  `$generator` and `$enabled` (default false), and every example passes `enabled: $debug`, as the skeleton does.

## [0.1.0-beta7] — 2026-11

**Theme: the production surface (NET, OPS, DXP-01, the four new components and the carry-overs) documented as it landed.**

### Added
- `reference/utils.md` documents the two beta7 additions to utils, its stamp moving to Beta-7: `DtoShapeReader`
  (`read()`, `readGraph()`, what counts as an input or an output, the supported field types and defaults), the
  shape value objects (`DtoShape`, `InputField`, `OutputField`, `FieldType` and its named constructors, `TypeKind`)
  and `UnsupportedDtoShapeException`, then the PSR-20 `SystemClock`, every signature checked against the source.
  `reference/queue.md` adds `MailerExceptionInterface` (the `@throws` of `MailerInterface::send()`) and
  `reference/cache.md` the `CacheFactory::REDIS_TIMEOUT` constant.
- The four new components each get a reference page and a how-to guide, every signature checked against the source:
  `reference/queue.md` (the queue and mailer contracts, the Redis Streams driver, its keys, the `queue:work` options,
  retries and exit codes) with `how-to/run-background-jobs.md`; `reference/serializer.md` (`DtoSerializerInterface`,
  `#[ListOf]`, the compiled and interpreted normalizers, `serializer:compile`, `ContentNegotiationMiddleware`, the
  errors and their statuses) with `how-to/serialize-dtos.md`; `reference/openapi.md` (`openapi:generate`, what each
  route and DTO becomes, the `#[OA\*]` attributes, the debug-only `/_docs`) with
  `how-to/generate-an-openapi-document.md`; `reference/testing.md` (`WaffleTestCase`, `KernelClient`, `TestResponse`,
  the doubles and the exceptions) with `how-to/test-through-the-kernel.md`. `reference/index.md` lists them (its
  title moves to Beta-7) and the README links the guides.
- `reference/telemetry.md` documents the dev profiler headers (DXP-01): `ProfilerHeadersMiddleware`, `QueryCountingTracer`,
  what each header measures and what `X-Waffle-Queries` cannot see; its worker-safety note names the one resettable class.
- The pool's ping freshness window (CARRY-01): `reference/connection-pool.md` and `reference/data.md` document
  `PDOConnectionPool`'s `pingFreshnessMs` and its trade-off, `explanation/connection-pooling.md` explains why only
  a proof of life (a connection or an answered probe) opens the window, `how-to/configure-connection-pooling.md`
  gains section 6 (`DB_PING_FRESHNESS_MS`), and `how-to/configuration.md` and `reference/configuration-keys.md`
  list `waffle.database.ping_freshness_ms`. `reference/data.md` says `ConnectionPoolHealthCheck` now asks the
  leased connection `isAlive()`.
- Three how-to guides: `how-to/rate-limit-requests.md` (NET-01), `how-to/make-outbound-calls-resilient.md`
  (NET-02/03) and `how-to/run-on-kubernetes.md` (probes, draining, migrations as a Job — OPS-01/02/03).
- `reference/configuration-keys.md`: every `waffle.*` key the skeleton declares, with its type, template
  value, default and reader. It flags `waffle.debug`, `waffle.log.channel` and `waffle.log.stream` as
  declared but read by nothing, and the `waffle.paths.event_listeners` default as pointing at a directory
  the skeleton does not have.
- Reference sections for the NET/OPS surface: `contracts.md` (rate limiting, outbound resilience, health
  checks, `ClientIpResolverInterface`), `security.md` (`RateLimitMiddleware`, `RateLimiter`,
  `StorageFailureMode`), `http.md` (`TrustedProxyClientIpResolver`), `pipeline.md` (`ProbeMiddleware`,
  `ReadinessProbe`), `data.md` (the Redis state storages, `ConnectionPoolHealthCheck`) and `cache.md`
  (`CacheHealthCheck`); a Beta-7 section in `reference/index.md`.

### Changed
- `APP_SECRET` is the application's root secret, and the CSRF key derives from it unless `WAFFLE_CSRF_SECRET` is
  set (HKDF-SHA256, context `waffle-commons/csrf/v1`, in the skeleton's and the workspace's `SecretFactory`).
  `reference/configuration-keys.md` gains the `waffle.secret` row, and its CSRF and auth rows name their new reader;
  `reference/security.md`, `how-to/secure-a-controller.md`, `how-to/run-on-kubernetes.md` (the same `APP_SECRET`
  on every replica) and `explanation/security-csrf-double-submit.md` (why a shared root, and how to rotate) say
  which secrets production needs; `reference/wfl.md` says that `wfl csrf-init` signs with the derived key too.
- The router no longer needs Redis to boot: `reference/configuration-keys.md` and `reference/aot.md` say that an
  unreachable cache backend is a miss at `Router::boot()`, so a worker that starts during a Redis outage discovers
  its routes and serves `/healthz` while `/readyz` reports the cache down. The page said the opposite.
- `tutorials/quick-start.md` and `tutorials/first-secured-crud-endpoint.md` name the version in their
  `composer create-project` command (`waffle-commons/skeleton:0.1.0-beta6`, the release they were written for):
  without one, Composer looks for a stable release and finds none, since every Waffle release is a beta.
- `explanation/performance.md`: *Measured numbers* now gives the Beta-7 series (FrankenPHP 1.13.2, four engines,
  Engine D doing Waffle's per-request work in Symfony): JSON at parity, database-backed requests 0.3–0.4 ms slower
  than Symfony doing the same work, php-fpm's memory growing 12.5× faster per concurrent request (crossover near
  14, 2.81× at 128), the two-hour soaks. The pool result stays as a Beta-6 measurement without its throughput
  figure, and the unmeasured "sub-millisecond" claims are gone.
- `how-to/run-on-kubernetes.md`: the readiness probe sets `timeoutSeconds: 3`, longer than each check's own
  timeout (RFC-023 §3.2): a database connection gives up after `waffle.database.connect_timeout` (2 s), a Redis
  read on the skeleton's phpredis pools after 1 s. `reference/configuration-keys.md` lists the new
  `waffle.database.connect_timeout` key (`DB_CONNECT_TIMEOUT`).
- `reference/http-client.md` documents the body framing fixed in http-client: the length comes from the stream,
  else from the request's single well-formed `Content-Length`, and the caller's `Content-Length` and
  `Transfer-Encoding` are left out whenever libcurl frames an upload. It also tells forwarding callers to give a
  received request its body only when it has one (found by the EcoShield gateway, GATE-02).
- `how-to/configure-connection-pooling.md` no longer says `maxConnections` has no `waffle.database.*` key: the
  skeleton has read `waffle.database.pool_size` (`DB_POOL_SIZE`) since beta6. `explanation/connection-pooling.md`
  gives the probe's real cost, two round trips under PostgreSQL, and drops a method name the pool never exposed.
- Findings fixed the same day: `reference/configuration-keys.md` drops `waffle.debug`, `waffle.log.channel` and
  `waffle.log.stream` (removed from the skeleton) and shows `waffle.paths.event_listeners` resolved under
  `APP_ROOT`; `security.md` and the rate-limit how-to show the `waffle_ratelimit_storage_errors_total` metric.
- `reference/http-client.md`: `Client` implements `SettlingClientInterface` and takes its timeouts from a
  `TimeoutPolicy` (`withTimeouts()`): they are no longer hardcoded ceilings. New *Resilience* section
  (`RetryingClient`, `CircuitBreakerClient`, `CircuitObservers`) and `CircuitOpenException` in the exception
  table.
- `reference/http-client.md`: a host the SSRF guard cannot resolve is a `NetworkException` (cURL code 6), no longer an `SsrfException`.
- `reference/auth.md`: `Client\AuthenticatedSettlingClient`, the outbound credentials decorator that keeps a batch concurrent.
- `how-to/database-migrations.md`: migrations run from the skeleton's production image, which now ships `bin/` and `migrations/`.
- `how-to/database-migrations.md` covers the whole migration cycle — `make:migration`, `db:migrate`, `db:status`,
  `db:rollback` — with each command's exit codes, and the transactional-DDL caveat now names MariaDB, Oracle and
  SQL Server too (OPS-03).
- `reference/console.md`, `reference/data.md` and `reference/contracts.md` document the migration commands,
  `MigrationRunner::rollback()` and `status()`, `MigrationLedger`, `MigrationState` and `MigrationStatus` (OPS-03).
- `reference/contracts.md` shows `KernelInterface::$container` (CARRY-04).
- `reference/contracts.md`, `routing.md` and `pipeline.md` name `Constant::ATTR_PARAMS` for the `_params`
  attribute. `reference/core.md` now says `ControllerDispatcher` reads `_classname`, `_method` and `_params`: it
  said `_controller` and `_route_params`, which the code never read (CARRY-06).
- `reference/container.md` documents `Container::memoise()`. `reference/aot.md` shows the compiled container
  building its inlined services through it: every path now shares one instance, `reset()` only delegates, and
  the Beta-6 "one instance per memo" constraint is gone. Its worker-safety paragraph no longer calls the memo
  per-request: it lives as long as the worker (CARRY-06).
- `reference/configuration-keys.md` no longer says the workspace reads the limiter's and the breaker's Redis
  from `waffle.queue.redis_dsn`: it reads their own `redis_dsn` keys, like the skeleton.
- `README.md` describes `0.1.0-beta7`: the four new components, NET, OPS and DXP-01, and what is not
  documented yet (the new components, beta8 `[DOC-01]`).

## [0.1.0-beta6] — 2026-09

**Theme: the documentation is made to describe the code that actually exists (AXE 3).**

### Added
- Two tutorials, restoring quadrant balance: **Your First Secured CRUD Endpoint** and
  **First Steps with Async Work and Telemetry**.
- A **Beta-6 additions** section in `reference/index.md` covering the two contracts-surface
  changes from the audit remediation (`SubjectResolverInterface`; `#[PublicAccess]` restricted
  to `Attribute::TARGET_METHOD`).

### Changed
- `explanation/architecture.md` rewritten from stale Beta-1/2-era content to the real
  21-component ecosystem, grounded in a `composer.json` sweep of all 21.
- `explanation/performance.md` de-orphaned (3 inbound links) and made the home of the measured
  AXE 5 benchmark numbers — including the reframing of the retired "5–10× RAM vs PHP-FPM"
  claim as a growth *slope* (memory grows 10.5× slower per concurrent request).
- Every reference page verified symbol-by-symbol against the live public surface — roughly 30
  stale claims corrected (pre-ARCH-03 kernel API, beta5 pool signatures, missing beta6
  hardenings).

### Fixed
- A **`#[Rule]` attribute documented across six pages that has never existed** in the codebase,
  swept corpus-wide.
- Duplicate `how-to/security.md` merged into `how-to/secure-a-controller.md` and deleted.
- Link graph checked in full: **331 links, 0 broken, 0 anchor mismatches**.
