# How to Upgrade from the Beta Series to 1.0

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *From `0.1.0-beta7` to the API freeze, then to `1.0.0-RC1` and `1.0.0` (DOC-01)*

`0.1.0-beta8` is the API freeze and the last beta. Between it and `1.0.0`, only bug fixes, security fixes,
documentation and the removal of what beta8 deprecates ship. The upgrade is therefore two moves:

- from beta7 to beta8, where your code changes (sections 1 to 7);
- from beta8 to `1.0.0-RC1`, then `1.0.0`, where nothing else changes once no deprecated symbol is left (section 8).

This guide puts the work in order. The complete list of what an application has to plan for is §8 of the contracts'
backward-compatibility policy, `vendor/waffle-commons/contracts/BC-POLICY.md` once installed, and each component's
`CHANGELOG.md` gives the details. On an earlier beta, upgrade to `0.1.0-beta7` first, one release at a time, with
each component's CHANGELOG.

**You need:** your application's test suite, and an environment where it boots with `APP_ENV=dev`, where the
skeleton turns on the container's compliance scan (section 4).

---

## 1. Move the requirements

The `waffle-commons/*` packages are released together, with the umbrella tag: move them all at once.

```json
{
    "require": {
        "php": "^8.5.14",
        "waffle-commons/waffle": "^0.1.0-beta8"
    },
    "minimum-stability": "beta",
    "prefer-stable": true
}
```

List every `waffle-commons/*` package you require at `^0.1.0-beta8`, then update them with their dependencies:

```bash
composer update 'waffle-commons/*' --with-all-dependencies
```

Five requirements move with beta8. If your `composer.json` pins one of them lower, the update fails until you raise
it:

| Requirement | `0.1.0-beta7` | `0.1.0-beta8` | Why |
|---|---|---|---|
| PHP, in every package | `^8.5` | `^8.5.14` | The security release of December 2026. The skeleton image runs it, under FrankenPHP 1.14.3. Pin its `php8.5` tag: since FrankenPHP 1.14.0, `php8` is PHP 8.6. |
| `predis/predis`, required by `waffle-commons/cache` | `^2.4` | `^3.9.0` | The first release without the published advisories. An application that pins `^2` moves to `^3.9.0` in the same update. |
| `web-auth/webauthn-lib`, required by `waffle-commons/auth` | `^5.3` | `^5.3.18` | The first release without the published advisories. |
| `symfony/serializer`, required by `waffle-commons/auth` | `^8.1` | `~8.1.15 \|\| ^8.2.2` | The same. 8.2.0 and 8.2.1 are affected too. |
| `symfony/http-client`, required by `waffle-commons/telemetry-otel` | `^8.1` | `~8.1.15 \|\| ^8.2.2` | The same. 8.2.0 and 8.2.1 are affected too. |

## 2. Drop the compiled container, rebuild the normalizers

This section concerns applications that run with `WAFFLE_AOT=1` or that run a `*:compile` command.

- **The compiled container is retired.** Take `container:compile` out of your build and delete the file it wrote. It is
  not harmless: a container compiled by beta7 declares `get(): mixed`, which beta8's `ContainerInterface::get(): object`
  refuses, so with `WAFFLE_AOT=1` PHP stops when it loads the class. You lose nothing: under the kernel, the compiled
  container handed every service back to the runtime container.
- **So is `route:compile`.** The router reads the routes from the code at every worker boot, and ignores both what that
  command wrote and the `waffle.routes.*` keys earlier versions left in the cache.
- **Rebuild the compiled normalizers.** Those of beta7 have no `serializer-manifest.json`, so the loader leaves the
  interpreted serializer in place and logs a warning. Compile them into a directory the worker user cannot write:
  outside `dev` and `test`, the loader refuses files the worker could rewrite.

```bash
php bin/waffle serializer:compile --source=src --output=build/serializer   # the directory your loader reads
```

[How to Enable AOT](enable-aot.md) gives both procedures step by step.

## 3. Fix what no longer loads

Contracts changed signatures before the freeze. PHP refuses a class that no longer matches its interface when it loads
it, so these surface on the first boot or the first test that touches the class. Symbols are relative to
`Waffle\Commons\Contracts\`.

**If your code implements one of these contracts:**

| Contract | What beta8 declares, and what to change |
|---|---|
| `Container\ContainerInterface` | `public function get(string $id): object;` and `public function set(string $id, object\|string $concrete): void;`. A container of your own must also implement `Container\LockableContainerInterface` (`lock(): void`), or the kernel refuses it (section 4). |
| `Data\Connection\ConnectionInterface` | Delete `kind()` and `id()`: their `#[\Override]` is now a fatal error. Narrow a lease with `instanceof PdoConnectionInterface` or `RedisConnectionInterface`. |
| `Data\Connection\ConnectionPoolInterface` | It extends `Service\ResettableInterface`: declare `reset()`, which returns every borrowed lease, rolls back an open transaction and ends a request scope. |
| `Queue\QueueConsumerInterface` | `acknowledge(Envelope $envelope): bool` and `release(Envelope $envelope, DateTimeImmutable $availableAt): bool`. Return false when the receipt is no longer in flight. |
| `Security\SubjectResolverInterface` | `resolve(ServerRequestInterface $request): ?object`. An implementation that declares `mixed`, an array or a scalar no longer loads: return the domain object, or a value object that holds the route parameters. |
| `Security\VoterInterface` | `decide(SecurityContextInterface $ctx, ?object $subject = null): bool`. A `mixed $subject` still loads; narrow it to match. |
| `Validation\ViolationInterface` | `getInvalidValue(): object`: the validated object, with the failing value at `getPropertyPath()`. |
| `Cache\StampedeProtectionInterface` | `compute(...)` returns `string\|int\|float\|bool\|array\|null`; a callback that returns an object now fails. |
| `Console\InputInterface` | Add `withArgumentNames(array $names): static`, which returns a copy bound to the names. |
| `Handler\ArgumentResolverInterface`, `Handler\ResponseConverterInterface` | `resolve()` takes `object $controller`; `convert(int\|float\|string\|bool\|array\|object\|null $result)`. |
| `Telemetry\Metrics\PoolStatsInterface` | `idle()` is renamed `idleConnections()`. |
| `EventDispatcher\ListenerProviderInterface` | Removed: implement PSR-14's `Psr\EventDispatcher\ListenerProviderInterface`. |

<!-- docs-coverage: ignore ExitCode::isSuccess, Constant::OAUTH_TRANSACTION_COOKIE, Constant::COMMAND_NAME_SEPARATOR, MetricType::Histogram -->
**If your code calls or names one of these:**

| Symbol | Change |
|---|---|
| `Auth\Token\TokenSetInterface::isExpired()` | Pass the time: `isExpired(int $now)`, in Unix seconds from your PSR-20 clock. |
| `Security\Csrf\CsrfTokenInterface::isExpired()` | Pass the time: `isExpired(DateTimeImmutable $now)`, your clock's `now()`. |
| `Security\Csrf\CsrfTokenManagerInterface::issue()`, `validate()`, `refresh()` | The second parameter is `$binding`: rename a `sessionId:` named argument. |
| `Console\Enum\ExitCode::isSuccess()`, `isFailure()` | Removed: compare with `ExitCode::SUCCESS`. |
| `Auth\Constant::OAUTH_TRANSACTION_COOKIE` | Removed: name your own transaction cookie. |
| `Console\Constant::COMMAND_NAME_SEPARATOR`, `System\SystemInterface`, `Parser\YamlParserInterface` | Removed. The `System` and `Parser` namespaces go with them; config's `YamlParser` stays a concrete class. |
| `Telemetry\Metrics\Enum\MetricType::Histogram` | Removed: `observe()` is exported as `<name>_sum` and `<name>_count`. |

Run your static analysis and your test suite after these edits: they find the rest. Every contracts change of
beta8 is in the contracts CHANGELOG, each signature change marked **BC**.

## 4. Provide what the boot now checks

Several components now check their configuration when they are built, so a setting that beta7 accepted can stop the
boot. A refusal names the rule that failed; a secret's refusal never carries its value.

**Secrets and tokens follow one key-material rule**, utils' `Security\KeyMaterial::isStrong()`: at least 32 bytes of
key material once hex or base64 is decoded, at least 10 distinct bytes, no repeated 8-byte sequence and no
`changeme`. `openssl rand -hex 32` produces a value that passes. The rule covers:

- auth: the JWT HS keys (`StaticKeyResolver`), the bridge's `AuthBridgeSigner` and `AuthBridgeVerifier`, the
  `OauthTransactionCodec`, the WebAuthn decoy secret and every `ApiKeyAuthenticator` key
  (`MissingAuthSecretException`);
- security: the `CsrfTokenManager` secret (`InvalidArgumentException`);
- pipeline and telemetry: a bearer token given to `ProbeMiddleware` or `MetricsMiddleware`
  (`InvalidProbeTokenException`, `InvalidMetricsTokenException`);
- queue: the optional signing key of `EnvelopeCodec`.

**Other settings with bounds:**

- auth's `StaticKeyResolver` takes, for `RS256`, a PEM RSA public key of at least 2048 bits
  (`MissingAuthSecretException`). A shorter key signs tokens nobody should trust: issue a new pair before you upgrade.
- auth's `BasicAuthenticator` takes bcrypt costs 4 to 14, SHA-crypt rounds up to 1,000,000, and Argon2 hashes up to
  256 MiB of memory, a time of 8 and 16 threads (`InvalidCredentialConfigurationException`). Re-hash a credential
  above a cap before you upgrade.
- http-client's `RetryPolicy` takes at most 10 attempts, delays up to 60 000 ms, a budget up to 120 000 ms, and a
  base delay no higher than its cap, itself no higher than the budget. `CircuitBreakerPolicy` takes at most 10
  half-open trials, and a window and a cool-down up to 3 600 s. Out of range, they throw `\InvalidArgumentException`.
- A queue name keeps to letters, digits, `.`, `_` and `-`, at most 200, and `failed` is reserved
  (`InvalidQueueNameException`; `queue:work --queue` exits 64).
- pipeline's `TrustedHostMiddleware` refuses an empty list (`InvalidTrustedHostsException`). Pass `allowEmpty: true`
  where the check must stay off, in development and tests.

**Routes and listeners:**

- two routes with the same path and an overlapping HTTP method stop the discovery (`DuplicateRouteException`, naming
  both handlers), where beta7 dropped the second one silently;
- a method that carries `#[Route]` in a class that does not stops it too (`MissingClassRouteException`, naming the
  method), where beta7 ignored the route. Add `#[Route('/')]` to the class to serve the route at the path it declares.
  Nobody has reached that route so far, so check who may call it first;
- an `#[AsEventListener]` the provider cannot resolve throws `InvalidListenerException` instead of being skipped
  ([Use Events](events.md)).

**The container is locked at every boot.** In `configure()`, once the services are registered, the kernel locks its container: afterwards
`set()` throws, while `get()`, `has()` and `reset()` keep working. Register every service at boot, never during a
request. A container that does not implement `Container\LockableContainerInterface` stops the boot.

**The compliance scan runs (DIAG-02).** A container built with `strictComplianceScan: true` checks its shared
instances when it is locked. The skeleton turns the scan on in `dev`. A beta7 boot never locked the container, so the
scan never ran: after the upgrade, a dev boot can stop on a `ComplianceException` that names `Class::$property`. Make
the property `readonly`, implement `ResettableInterface` with a `reset()`, or mark a property set once at boot
`#[WorkerSafe]`. The [container reference](../reference/container.md) has the details, and what does not count as a
fix.

## 5. Check the behaviour that changed

These run without an error but behave differently. §8.3 of `BC-POLICY.md` has the complete list.

- **CSRF tokens issued before beta8 stop validating.** A form open during the deploy fails once; it works again after
  a reload.
- **Routes match their path exactly, slashes included.** A route declared as `/users` does not match `/users/` or
  `//users`: both answer 404. Declare the second path if your clients use it.
- **`save()` persists whether or not the record exists**, on every backend: SQL compiles an upsert per dialect, and
  GraphQL inserts with `on_conflict`. A mapper's `toRow()` must therefore return every column the table requires:
  beta7 only updated an existing record, and accepted a row that left one out.
- **The cache stores every value as JSON.** `ArrayCache` returns an object as an associative array, as the file and
  Redis adapters did, and refuses a value JSON cannot encode (`set()` returns false). A TTL of 0 or less deletes the
  entry. `RedisCache::compute()` runs a Lua script, so the Redis ACL must allow `EVAL` for the cache's user.
- **Outbound calls are guarded.** The http-client's SSRF guard is on by default: pass `ssrfGuard: null` to turn it
  off, or an `SsrfGuard` with an allow-list for private upstreams. Proxy settings from the environment are ignored:
  use `Client::withProxy()`. The circuit breaker counts a transport failure or a 502, 503 or 504; a 500 is the
  upstream answering, so it counts as a success. A circuit also opens on ten failures in a row, or `minimum_calls` when
  it is higher, whatever the healthy calls before.
- **A numeric host is an IPv4 address only as a dotted quad.** `Uri` refuses a shorthand such as `127.1` or
  `2130706433` with an `\InvalidArgumentException`, and so does an outbound call. A `Host` header that holds one
  leaves the request without a host, which `TrustedHostMiddleware` answers with a 400.
- **A posted JSON body is decoded up to 1 MiB and 64 levels**, before the pipeline runs. A longer or deeper one is left
  unparsed, and a `#[Dto]` parameter then answers 413 or 400; a malformed one answers 400, where the built-in hydration
  answered 422. Raise the limits with `new GlobalsFactory(maxJsonBytes: …, maxJsonDepth: …)` in `public/index.php`, and
  the serializer's `JsonCodec` with them ([HTTP reference](../reference/http.md)).
- **Compiled normalizers must be out of the worker's reach.** `CompiledNormalizerLoader` no longer loads a build the
  worker can write: it logs why, and the interpreted normalizers serve. Compile at image build, as root, and run the
  worker as another user. In development, pass `requireWriteProtected: false`.
- **`Router::$routes` is read-only from outside.** Code that filled it, a test for instance, boots the router on a
  directory of controllers.
- **Passkeys run in a top-level page.** A registration or a login in an iframe that is not same-origin with the
  page around it is refused ([WebAuthn reference](../reference/webauthn.md)).
- **Console exit codes.** A usage error or an unknown command exits 64. `security:audit` and
  `security:compare-audit` exit 1 on findings. Check scripts that test for one exit code.
- **The queue.** `acknowledge()` and `release()` return false for a delivery another worker already settled, and
  `queue:work` reports it as settled elsewhere.
- **The kernel's environment** comes from the `waffle.env` configuration key, then `APP_ENV`, then `prod`.
- **The API documentation route.** `ApiDocsMiddleware` answers nothing until it is enabled: pass
  `enabled: $debug` ([OpenAPI reference](../reference/openapi.md)).
- **Error responses.** Every 401 carries a `WWW-Authenticate` challenge, while a voter's denial of an anonymous caller
  stays 403. The 422 title is `Unprocessable Content`, and `Response` uses RFC 9110's reason phrases for 413 and 422.
  The rate limiter's 429 and 503 bodies are complete `application/problem+json` documents.
- **A refused scrape looks like an unknown path.** `MetricsMiddleware` no longer answers a 404 of its own: the
  application answers, with its 404 or its catch-all page. A scraper that gets that page sent a wrong token.

## 6. Bring your own code up to the beta8 skeleton

`composer update` changes the framework packages, not your application. If you created the project from the
skeleton, its kernel factory, `config/app.yaml`, `public/index.php` and `.env.example` are your code: compare them
with the beta8 skeleton and port what you need. The skeleton's beta8 changes:

- **Production secrets.** Every environment except `dev` and `test` refuses to boot without `APP_SECRET` and
  `WAFFLE_AUTH_SECRET`, as two distinct values that pass the skeleton's secret rule, or with the `.env.example`
  placeholder. Generate each with `openssl rand -hex 32`.
- **Bridge keys are derived.** The skeleton signs and verifies with keys derived from `WAFFLE_AUTH_SECRET` (HKDF-SHA256,
  with the labels of the contracts' `Auth\Constant`: `ASSERTION_KEY_INFO`, `JWT_KEY_INFO` and `OAUTH_TRANSACTION_KEY_INFO`), never with
  the secret itself. Tokens and assertions signed before stop validating, and a bridge peer must derive the same
  keys. For a peer that cannot yet, `waffle.auth.legacy_raw_assertion_key: true` keeps the raw secret for the
  assertion key alone, with a warning at every boot.
- **Production guards.** Outside `dev` and `test`, an empty `waffle.trusted_hosts` or a false
  `waffle.security.cookie.secure` refuses the boot, and `public/index.php` refuses `APP_ENV=test`, the environment of
  the PHPUnit suite.
- **Metrics and probes are closed by default.** `/waffle-metrics` and the detailed `/readyz` report answer only to
  `waffle.telemetry.metrics.token` (`METRICS_TOKEN`, under the key-material rule) or to an address listed in
  `waffle.telemetry.metrics.allowed_ips`: loopback is no longer allowed unless you list it.
- **The pre-authentication bucket counts refused credentials**, not attempts: `RefusedCredentialsMiddleware` replaces
  the plain rate limiter in front of the bridge, an accepted credential costs nothing, and the refusal that empties the
  bucket stops the address for one period. `pre_auth.capacity` is now 10 refusals a minute: lower the 120 of an
  earlier `config/app.yaml` ([rate-limit how-to](rate-limit-requests.md)).
- **Each instance has its own `/readyz` bucket**, so instances probed from one address no longer share one.
- **A database that is down no longer makes the instance unready.** `waffle.health.required` is empty, and
  `HealthFactory` builds the `db.pool` check with `critical: false`. In a project created earlier, make both changes:
  the check is critical unless told otherwise, so an empty list alone changes nothing. To keep the old behaviour, list
  `db.pool` ([Kubernetes how-to](run-on-kubernetes.md#1-point-the-probes-at-healthz-and-readyz)).
- **A Redis address that names a database stops the boot.** The pool of the rate limiter, the circuit breakers and the
  passkeys always uses database 0, and ignored the end of `redis://host:6379/2`. `RedisPoolFactory` now refuses it, as
  it does a fragment or an option. The cache's `?timeout=…&read_write_timeout=…` still passes. Give each application
  that shares a Redis its own `redis_prefix` instead.
- **Denial logs name the client.** The kernel factory gives `RateLimitFactory::clientIp()` to the authentication, CSRF
  and security middlewares, the probes and `/waffle-metrics`: behind the `trusted_proxies`, `ip` is the client and
  `peer` the proxy.
- **Database statements are bounded** by `waffle.database.statement_timeout_ms` (`DB_STATEMENT_TIMEOUT_MS`), 5 000 ms
  by default; `0` turns the bound off. The server applies it, so a frozen one does not
  ([Kubernetes how-to](run-on-kubernetes.md#1-point-the-probes-at-healthz-and-readyz)).
- **Passkeys need a shared atomic store.** Outside `dev` and `test`, the skeleton refuses to boot with passkeys on a
  cache that is not Redis. Set `waffle.auth.webauthn.enabled: false` for an application without passkeys.
- **Passkey registration is closed outside `dev` and `test`** until `waffle.auth.webauthn.registration` says who may
  register: `authenticated` for a signed-in account, or `open`. The registration routes moved to
  `WebAuthnRegistrationController`, with the same paths ([passkeys how-to](register-and-verify-passkeys.md#6-try-it-in-the-skeleton)).
- **The development stack listens on `127.0.0.1`.** Set `HTTP_BIND_ADDRESS` in `.env` to reach it from another machine.
- **The production stack fixes no image or container name.** Compose names them after the project, so two projects
  share a host: a script that named the container uses `docker compose exec php` instead.
- **The runtime has a logger.** `public/index.php` passes `LoggerFactory::create(LogChannel::CORE)` as the third
  argument of `WaffleRuntime`. Without it, a failure outside the error handler (a malformed request, a listener that
  throws, a failed `terminate()`) leaves no trace.
- **The request counter shows what clients received.** `AppKernelFactory` mounts the same error handler again right
  after `TracingMiddleware`. In a project created earlier, a 401, 404 or 422 counts as a 500 in
  `waffle_http_requests_total` until you add it ([metrics how-to](enable-telemetry-and-metrics.md)); an alert set on
  that counter then goes quiet.
- **Event listeners are reset between requests.** `EventListenerDiscovery::discover()` also takes the container and
  registers each listener there. A listener that keeps state implements `ResettableInterface`; in `dev`, one that does
  not stops the boot.
- **`composer mago` and `composer igor` check their tool before they run it**, through `scripts/mago-pinned.sh` and
  `scripts/igor-pinned.sh`: the program is the one of a release whose SHA-256 the script holds. Copy the two scripts
  and the entries of `composer.json` that call them (`formatter`, `linter`, `analyzer`, `guard`, `igor`) into a
  project created earlier. They pin Mago 1.61 and igor-php 0.11, the releases beta8 requires.
- **The reactive demo is gone**, with the broadcast it demonstrated (section 7).

## 7. Replace the deprecated symbols

What beta8 deprecates keeps working until `1.0.0-RC1` removes it. PHP emits an `E_USER_DEPRECATED` message for each
call of a method or function, each read of a constant and each class that uses a trait marked `#[\Deprecated]`: run
your tests with PHPUnit's `--display-deprecations` to list them. Classes, interfaces, properties and attributes carry a `@deprecated` docblock
instead, which PHP never reports: search your code for them, or let a static analyser that reads `@deprecated`
find them. The most common replacements:

| Deprecated | Use instead |
|---|---|
| waffle's `Waffle\Exception\ValidationException`, runtime's `Exception\ValidationException` | Throw `Waffle\Commons\Utils\Exception\ValidationException`; catch the contract `Exception\Validation\ValidationExceptionInterface`. |
| waffle's `Waffle\Exception\RouteNotFoundException` | Catch the contract `Routing\Exception\RouteNotFoundExceptionInterface`. |
| `#[Broadcast]` and the write-hook broadcast (contracts' `Reactive\*`; waffle's `RequestBroadcastBuffer`, `SseBroadcastTransport`, `BroadcastFlushListener`) | Nothing in 1.0: dispatch an explicit event and push server-sent events from its listener. A hub-tested design is planned for 1.1. |
| `container:compile`, `route:compile` and what they use: console's two commands, `ContainerCompiler` and `CompilerException`; contracts' `CompilableContainerInterface` and `CompiledContainerInterface`; `Container::classDefinitions()` and `memoise()`; `SecureContainer::classDefinitions()`; routing's `RouteTrie::toArray()`, `fromArray()`, `isCompatible()` and `FORMAT`, `TrieArtifact` and `IncompatibleRouteTrieException` | Nothing: remove them from your build and your code (section 2). |
| `#[Route(arguments: …)]` and routing's `Attribute\Argument` | Remove them: discovery reads the arguments from the method signature. At `1.0.0-RC1`, `arguments:` fails as an unknown named parameter. |
| `new Router($directory, $cache)` | `new Router($directory)`: the router no longer uses a cache. With a tracer, `new Router($directory, tracer: $tracer)`. |
| `CsrfTokenManagerInterface::refresh()`, `hasValid()`, `revoke()` | `issue()` for the first two; rotate the signing secret instead of `revoke()`. |
| contracts' `Http\ServerRequestFactoryInterface` | PSR-17's `Psr\Http\Message\ServerRequestFactoryInterface`. |
| auth's `WebAuthn\WebAuthnChallengeStoreInterface` | The contract `Auth\WebAuthn\WebAuthnChallengeStoreInterface`. |
| auth's `WebAuthnCeremony::finishRegistration()` | `completeRegistration()`, with a `WebAuthnRegistrationStoreInterface` that keeps the options on the server. |
| auth's `Codec\Base64Url` | utils' `Waffle\Commons\Utils\Codec\Base64Url`, with the same two methods. |
| `Constant\Constant::METHOD_GET`, `METHOD_POST` | `Routing\Constant::METHOD_GET`, `METHOD_POST`. |
| http-client's `Client::CONNECT_TIMEOUT_MS`, `Client::TIMEOUT_MS`, `RetryingClient::MAX_BUDGET_MS` | The contracts' `HttpClient\TimeoutPolicy::DEFAULT_CONNECT_MS`, `DEFAULT_TOTAL_MS` and `HttpClient\RetryPolicy::MAX_BUDGET_MS`. |
| console's `ArgvInput::bindArgumentNames()` | `InputInterface::withArgumentNames()`, which returns a bound copy. |
| `SecurityExceptionInterface::serialize()`, waffle's `WaffleException::serialize()` | `getMessage()` and `getCode()`, plus `getPrevious()` for the chain. |
| config's handling of the unprefixed `DEBUG` variable | `APP_DEBUG`. |
| async's `InvalidBudgetException::budget()` | Its `$budget` property. |
| runtime's `ProcessAuditRunner::openProcess()` | Override `startProcess()`: the runner no longer calls the former. |
| config's `Trait\ParserTrait`, routing's `Trait\RequestTrait`, telemetry's `Support\Coerce` | Nothing: the framework does not use them. Keep a copy if your code does. |

`BC-POLICY.md` lists every one of them: §8.1 for contracts, §8.2 for the components.

## 8. Move to `1.0.0-RC1`, then `1.0.0`

Once no deprecated symbol is left, nothing else in your code has to change:

1. Try the release candidate with an exact constraint, `"waffle-commons/waffle": "1.0.0-RC1"`, for every package. It
   removes every symbol beta8 deprecates, so `1.0.0` ships none.
2. Once `1.0.0` is out, require `^1.0`. `1.0.0` carries the code of the release candidate that passed its soak.

From `1.0.0` on, the contracts follow Semantic Versioning (`BC-POLICY.md` §5): a symbol is deprecated in a minor
release, keeps working until the end of the major version, and is removed only in the next major.

## 9. Check the upgrade

1. `composer audit` reports no advisory.
2. Your static analysis and your test suite pass, with deprecations displayed.
3. The application boots with `APP_ENV=dev`, where the compliance scan runs, and with your production settings in a
   staging environment, where the boot checks of sections 4 and 6 run.
4. With `WAFFLE_AOT=1`, the log holds no `falling back to the interpreted serializer` warning.
5. If your project has the igor-php audit, `composer igor` reports 0 KO.

> *Checked against the `0.1.0-beta8` source of each component, on PHP 8.5.14.*
