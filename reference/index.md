# Waffle Components Reference

The map of this documentation: every component of the `0.1.0-beta8` release, and the pages that cover it. Each component is an autonomous Git repository that depends only on `waffle-commons/contracts` — plus `waffle-commons/utils` where declared, and any explicit additions in its own `composer.json` — a perimeter enforced by `mago guard` (see [Architecture](../explanation/architecture.md)).

## Where each component is documented

A dash means that the component has no page of that kind; its reference page then holds the examples.

| Component | Learn it (tutorials) | Do something with it (how-to) | Look it up (reference) | Understand it (explanation) |
| :--- | :--- | :--- | :--- | :--- |
| `waffle-commons/contracts` | [First secured CRUD endpoint](../tutorials/first-secured-crud-endpoint.md) | [Upgrade to 1.0](../how-to/upgrade-to-1.0.md) | [contracts](contracts.md) · [`#[PublicAccess]`](attributes-public-access.md) | [Architecture](../explanation/architecture.md) |
| `waffle-commons/waffle` | [Quick start](../tutorials/quick-start.md) · [First secured CRUD endpoint](../tutorials/first-secured-crud-endpoint.md) | [Test through the kernel](../how-to/test-through-the-kernel.md) | [core](core.md) | [The request lifecycle](../explanation/lifecycle.md) |
| `waffle-commons/runtime` | — | [Run on Kubernetes](../how-to/run-on-kubernetes.md) | [runtime](runtime.md) | [The request lifecycle](../explanation/lifecycle.md) · [Performance](../explanation/performance.md) |
| `waffle-commons/http` | [Quick start](../tutorials/quick-start.md) | — | [http](http.md) | [The request lifecycle](../explanation/lifecycle.md) |
| `waffle-commons/routing` | [Quick start](../tutorials/quick-start.md) | [Routing](../how-to/routing.md) | [routing](routing.md) | [Ahead-of-time compilation](../explanation/aot-compilation.md) |
| `waffle-commons/pipeline` | — | [Add middleware](../how-to/middleware.md) · [Run on Kubernetes](../how-to/run-on-kubernetes.md) | [pipeline](pipeline.md) | [The request lifecycle](../explanation/lifecycle.md) |
| `waffle-commons/security` | [First secured CRUD endpoint](../tutorials/first-secured-crud-endpoint.md) | [Secure a controller](../how-to/secure-a-controller.md) · [Configure CORS](../how-to/configure-cors.md) · [Rate-limit requests](../how-to/rate-limit-requests.md) | [security](security.md) | [Fail-closed ABAC](../explanation/security-fail-closed-abac.md) · [The two authorization layers](../explanation/security-two-layer-authorization.md) · [CSRF](../explanation/security-csrf-double-submit.md) |
| `waffle-commons/auth` | [First secured CRUD endpoint](../tutorials/first-secured-crud-endpoint.md) | [Authenticate requests](../how-to/authentication.md) · [Register and verify passkeys](../how-to/register-and-verify-passkeys.md) | [auth](auth.md) · [WebAuthn](webauthn.md) | [The authentication bridge](../explanation/authentication-universal-bridge.md) · [WebAuthn and passkeys](../explanation/webauthn-passkeys.md) |
| `waffle-commons/http-client` | — | [Make outbound calls resilient](../how-to/make-outbound-calls-resilient.md) | [http-client](http-client.md) | — |
| `waffle-commons/async` | [Async work and telemetry](../tutorials/first-async-and-telemetry.md) | [Defer post-response work](../how-to/defer-post-response-work.md) | [async](async.md) | [Finish-request deferral](../explanation/async-finish-request-deferral.md) |
| `waffle-commons/queue` | — | [Run background jobs](../how-to/run-background-jobs.md) | [queue](queue.md) | — |
| `waffle-commons/container` | — | — | [container](container.md) | — |
| `waffle-commons/event-dispatcher` | — | [Use events](../how-to/events.md) | [event-dispatcher](event-dispatcher.md) | — |
| `waffle-commons/data` | [First secured CRUD endpoint](../tutorials/first-secured-crud-endpoint.md) | [Run database migrations](../how-to/database-migrations.md) · [Configure connection pooling](../how-to/configure-connection-pooling.md) | [data](data.md) · [Connection pool](connection-pool.md) | [Data and persistence](../explanation/data-persistence.md) · [Connection pooling](../explanation/connection-pooling.md) |
| `waffle-commons/cache` | — | — | [cache](cache.md) | — |
| `waffle-commons/config` | — | [Manage configuration](../how-to/configuration.md) | [config](config.md) · [Every key](configuration-keys.md) | — |
| `waffle-commons/log` | [Async work and telemetry](../tutorials/first-async-and-telemetry.md) | — | [log](log.md) | — |
| `waffle-commons/error-handler` | [Quick start](../tutorials/quick-start.md) | [Handle errors](../how-to/error-handling.md) | [error-handler](error-handler.md) | — |
| `waffle-commons/telemetry` | [Async work and telemetry](../tutorials/first-async-and-telemetry.md) | [Enable telemetry and metrics](../how-to/enable-telemetry-and-metrics.md) | [telemetry](telemetry.md) | [Contract-first observability](../explanation/observability-telemetry.md) |
| `waffle-commons/telemetry-otel` | — | [Enable telemetry and metrics](../how-to/enable-telemetry-and-metrics.md) | [telemetry-otel](telemetry-otel.md) | [Contract-first observability](../explanation/observability-telemetry.md) |
| `waffle-commons/serializer` | — | [Serialize DTOs](../how-to/serialize-dtos.md) · [Enable AOT](../how-to/enable-aot.md) | [serializer](serializer.md) · [AOT](aot.md) | [Ahead-of-time compilation](../explanation/aot-compilation.md) |
| `waffle-commons/openapi` | — | [Generate an OpenAPI document](../how-to/generate-an-openapi-document.md) | [openapi](openapi.md) | — |
| `waffle-commons/console` | [First secured CRUD endpoint](../tutorials/first-secured-crud-endpoint.md) | [Run database migrations](../how-to/database-migrations.md) · [Run background jobs](../how-to/run-background-jobs.md) | [console](console.md) | — |
| `waffle-commons/testing` | — | [Test through the kernel](../how-to/test-through-the-kernel.md) | [testing](testing.md) | — |
| `waffle-commons/utils` | [Quick start](../tutorials/quick-start.md) | [Validate and cleanse input](../how-to/validate-input.md) | [utils](utils.md) | — |

Pages about more than one component:

- [Architecture](../explanation/architecture.md), [Performance strategy](../explanation/performance.md) and [The request lifecycle](../explanation/lifecycle.md): how the components fit together, and what that costs.
- [Every configuration key](configuration-keys.md): each `waffle.*` key the skeleton declares, with the component that reads it.
- [How to Upgrade to 1.0](../how-to/upgrade-to-1.0.md): what changes from beta7 to beta8, then to `1.0.0`.
- [How to Work on Multiple Components Locally](../how-to/local-development-workflow.md): for contributors to the framework.

## What each component does

| Component | Description |
| :--- | :--- |
| `contracts` | Root interface package. Every other component depends only on this. |
| `waffle` | Framework facade — `AbstractKernel`, `ControllerArgumentResolver`, attribute dispatcher. |
| `runtime` | FrankenPHP worker bootstrap, classic SAPI fallback, `RuntimeInterface`. |
| `http` | PSR-7/17 implementation, `GlobalsFactory`, `ResponseEmitter`, trusted-hosts hardening. |
| `routing` | `#[Route]` attribute router, O(depth) matching. |
| `pipeline` | PSR-15 middleware stack and request handler. |
| `security` | Fail-closed ABAC engine, `#[Voter]` / `#[PublicAccess]` attributes, stateless HMAC CSRF whose token binds to `auth:<subject>` for an authenticated request or `anon:<session id>` (the `WAFFLE_SID` cookie) for an anonymous one, `AnonymousSessionMiddleware`. |
| `auth` | Universal Authentication Bridge (RFC-021): OAuth2/OIDC + JWT (HS256/RS256, JWKS) + `X-Wfl-Assert-User` gateway assertions + API key/Basic, inbound middleware + outbound PSR-18 `AuthenticatedClient`; fail-closed, resettable `SecurityContext`. |
| `http-client` | PSR-18 cURL client with `CURLOPT_PROTOCOLS` SSRF allowlist (HTTP/HTTPS only). |
| `async` | Fiber-based finish-request task deferral (ASYNC-01, RFC-015): short post-response work drained on `TerminateEvent` under a bounded per-request budget — not a queue. |
| `queue` | Background jobs (QUEUE-01/02/03): a Redis Streams queue with bounded retries and a dead-letter store; the `queue:work` worker ships in `console`; mail is a contract only. |
| `container` | PSR-11 container with autowiring and `ResettableInterface` for worker-mode reset. |
| `event-dispatcher` | PSR-14 dispatcher and listener provider; `#[AsEventListener]` discovery. |
| `data` | Worker-safe persistence (RFC-022): connection pools, the backend-agnostic query AST (SQR) with per-backend compilers, seven typed stateless repositories with the full CRUD write surface, live drivers, migrations, and OPcache warm-up. |
| `cache` | PSR-6 + PSR-16 adapters: `ArrayCache`, `FileCache`, `RedisCache`, with stampede protection. |
| `config` | Native YAML (ext-yaml) configuration loader with strict typing. |
| `log` | PSR-3 `StreamLogger` (JSON, stdout/stderr), `LogChannel` enum-style constants. |
| `error-handler` | RFC 7807 JSON error renderer and PSR-15 middleware. |
| `telemetry` | SDK-free Prometheus observability (OBS-02, RFC-005): APCu-backed `MetricsRegistry`, stateless collectors, and the fail-closed `/waffle-metrics` middleware (bearer `hash_equals` + IP allow-list). |
| `telemetry-otel` | The sole OpenTelemetry-SDK importer (OBS-01, RFC-005): `TracerInterface` binding + W3C `traceparent` propagation; opt-in, keeps the SDK out of the core perimeter. |
| `serializer` | `#[Dto]` ↔ JSON at the HTTP boundary (API-02): normalizers compiled by `serializer:compile` for `WAFFLE_AOT=1`, an interpreted fallback, `Accept` negotiation. |
| `openapi` | OpenAPI 3.1 generated at build time from `#[Route]` and typed DTOs (API-01): `openapi:generate`, the `#[Operation]` / `#[Response]` / `#[Property]` attributes, a debug-only Swagger UI at `/_docs`. |
| `console` | Zero-magic CLI runtime: `cache:clear`, `route:list`, `security:audit`, `security:compare-audit`, `db:migrate`, `igor:audit`, `data:warmup` and the ten `make:*` scaffolding makers (RFC-020). `container:compile` and `route:compile` are deprecated since `0.1.0-beta8`. |
| `testing` | Dev-only kernel testing bridge (TEST-01): `WaffleTestCase` sends requests through the real pipeline in-process; doubles for the clock, the queue, the mailer, the HTTP client and the limiter store. |
| `utils` | Pure-function helpers shared across components (no I/O): `Assert` (validation & cleansing), `ClassParser`, `AttributeReader`, `ReflectionInspector`. |

## Developer tooling

| Tool | Description | Reference |
| :--- | :--- | :--- |
| **`wfl`** | Host-side developer CLI (`bin/wfl`) wrapping Docker / Composer / Mago / PHPUnit: lifecycle, per-component `mago` / `tests`, local component linking (`wfl link <consumer> <provider>`), and PHP debug/bench profile switching. | [wfl.md](wfl.md) |
| **Igor-PHP** | Worker-mode memory-neutrality gate — a static `ΔM = 0` audit (state mutation, incomplete `reset()`, dangerous globals) wired into the resident-state components (`runtime`, `container`, `data`, `security`, …). Run per component as `composer igor`, monorepo-wide as `./igor.sh` / `wfl igor`, or from the app console as `igor:audit` (engine in `runtime`). | [runtime.md](runtime.md) |

## Conventions

Every interface is named `*Interface`, every class of an `Exception\` namespace `*Exception`, and an `Enum\` namespace holds nothing but enums: `mago guard` enforces these through each component's `mago.toml`. A symbol marked `@internal` serves the framework's own components and may change in any release. What the compatibility promise covers is in [`BC-POLICY.md`](https://github.com/waffle-commons/contracts/blob/main/BC-POLICY.md); what each release added is in the component's own CHANGELOG.
