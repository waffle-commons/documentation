<p align="center">
<img src="https://github.com/waffle-commons/.github/blob/main/assets/logo.png" alt="Waffle Ecosystem Logo">
</p>

# Waffle Framework Documentation

> **Strict, Secure, Fast.**

> [!WARNING]
> **BETA SOFTWARE**
> This version (`0.1.0-beta8`) is the **API freeze**, the last beta: between it and `1.0.0`, only bug fixes, security fixes, documentation and the removal of what it deprecates ship. The contracts were reviewed symbol by symbol; `contracts/BC-POLICY.md` states what the promise covers, what is `@internal`, and each change this release makes (§8). The beta5 research spikes have their verdicts: finish-request deferral and WebAuthn passkeys stay in 1.0, reactive broadcasting does not. Every symbol deprecated here, `#[Broadcast]` included, is removed in `1.0.0-RC1`. Upgrading from beta7 changes code ([How to Upgrade to 1.0](how-to/upgrade-to-1.0.md) puts the work in order): the container returns objects and locks at boot, and a `dev` boot now refuses a shared service that keeps mutable state (the upgrade note in [reference/container.md](reference/container.md)); `save()` is an upsert on every backend; the queue's `acknowledge()` and `release()` return `bool`; the CSRF manager's second parameter is now `$binding` (rename a `sessionId:` named argument); retry and circuit-breaker settings out of range fail the boot; the compiled normalizers must be rebuilt; and the compiled container is retired ([How to Enable AOT](how-to/enable-aot.md#4-leave-the-compiled-container)). The [CHANGELOG](CHANGELOG.md) lists each page that changed. The four components beta7 added (`queue`, `openapi`, `serializer`, `testing`) are now documented. The skeleton image runs FrankenPHP 1.14.3 on PHP 8.5.14. Mago stays at zero output with no baseline, and `wfl igor` stays a 0-KO gate. Beta-7's production surface, Beta-6's audit fixes and measured benchmark, Beta-5's runtime power (AOT, connection pooling, async deferral, telemetry, WebAuthn) and the Beta-1→4 security foundations all remain in place. Do not use in critical production environments without an independent security audit.

## 🎯 The Beta-8 contract

Waffle Beta-8 is built around two non-negotiable principles:

- **🧹 Zero-Debt.** Every component passes `composer mago` (`fmt`, `lint`, `analyze`, `guard`) and `composer tests` with **zero errors, zero warnings, zero deprecations, zero infos, zero notices, zero helps, zero notes** — now including a repo-wide `cyclomatic-complexity` ceiling. No baseline files (`mago-*-baseline.toml`) exist anywhere in the tree — exceptions to the rule live as documented, reviewable `[analyzer.ignore]` entries in each component's `mago.toml`.
- **🐘 PHP 8.5 Strict.** Property Hooks for DTO validation, Asymmetric Visibility (`public private(set)`) for safe state exposure, typed constants for ecosystem-wide identifiers, `final readonly` for value objects, and `#[\Override]` on every interface implementation. The `mixed` type is forbidden in component surfaces (PSR-mandated exceptions aside); no contract declares it beyond what PSR-6 and PSR-16 force, and the deprecated `MutationRecord::$value` keeps it only until `1.0.0-RC1`.

`mago guard` enforces the **architectural perimeter** in every component: each `mago.toml` declares the exact list of permitted dependencies, and structural rules enforce `*Interface`, `*Exception`, and `Enum\` conventions across the whole ecosystem.

## Architecture

We follow the **Diátaxis** documentation framework to help you find exactly what you need.

| Quadrant | Goal | Description | Link |
| :--- | :--- | :--- | :--- |
| **Tutorials** | **Learning** | Step-by-step lessons to get you started. | [Start Here](tutorials/quick-start.md) |
| **How-To Guides** | **Problem Solving** | Practical recipes for specific tasks. | [Browse Guides](how-to/) |
| **Reference** | **Information** | Technical specifications of components. | [API Reference](reference/index.md) |
| **Explanation** | **Understanding** | Background, context, and design philosophy. | [Deep Dive](explanation/) |

## 🚀 Quick Navigation

### New to Waffle?
- [**Installation & First App**](tutorials/quick-start.md): create a project with nothing but Docker, then write an endpoint that validates its own input.
- [**Your First Secured CRUD Endpoint**](tutorials/first-secured-crud-endpoint.md): Fail-closed ABAC, `#[Voter]`, CSRF, property-hook validation, and a pooled transactional write — step by step.
- [**First Steps with Async Work and Telemetry**](tutorials/first-async-and-telemetry.md): Defer post-response work, scrape `/waffle-metrics`, and read the memory gauges.

### Solving a Problem?
- [**Upgrade from the Beta Series to 1.0**](how-to/upgrade-to-1.0.md): the requirements, the compiled artefacts, the contract signatures, the boot checks and the deprecations, then `1.0.0-RC1` and `1.0.0` (DOC-01).
- [**Secure Your Controller**](how-to/secure-a-controller.md): Security level, `#[Voter]`, `#[PublicAccess]`, CSRF.
- [**Authenticate Requests**](how-to/authentication.md): OAuth2/OIDC, JWT Bearer, gateway assertions, API keys — inbound + outbound (RFC-021).
- [**Configure CORS**](how-to/configure-cors.md): Fail-closed cross-origin policy, exact-origin allow-list, the `*`-with-credentials ban (SEC-04).
- [**Add Middleware**](how-to/middleware.md): Intercepting requests.
- [**Manage Configuration**](how-to/configuration.md): YAML + `%env(VAR)%` placeholders.
- [**Handle Errors**](how-to/error-handling.md): RFC 7807 JSON responses.
- [**Use Events**](how-to/events.md): PSR-14, `#[AsEventListener]`, lifecycle events.
- [**Routing**](how-to/routing.md): `#[Route]`, each parameter typed by the method signature.
- [**Validate & Cleanse Input**](how-to/validate-input.md): `Assert` inside PHP 8.5 property hooks → RFC 7807 422.
- [**Run Database Migrations**](how-to/database-migrations.md): `waffle.database.*` config, then `make:migration`, `db:migrate`, `db:status` and `db:rollback` (RFC-022, OPS-03).
- [**Rate-Limit Requests**](how-to/rate-limit-requests.md): a token bucket per subject or client IP, shared in Redis, with `RateLimit-*` headers and `429` (NET-01).
- [**Make Outbound Calls Resilient**](how-to/make-outbound-calls-resilient.md): timeouts, bounded retries and a per-origin circuit breaker (NET-02/03).
- [**Run on Kubernetes**](how-to/run-on-kubernetes.md): `/healthz` and `/readyz`, draining before SIGTERM, migrations as a Job (OPS-01/02/03).
- [**Run Background Jobs**](how-to/run-background-jobs.md): dispatch messages to Redis Streams, run `queue:work`, retries and dead letters, mail in the background (QUEUE-01/02/03).
- [**Serialize DTOs**](how-to/serialize-dtos.md): `#[Dto]` ↔ JSON at the HTTP boundary, compiled normalizers for `WAFFLE_AOT=1`, `Accept` negotiation (API-02).
- [**Generate an OpenAPI Document**](how-to/generate-an-openapi-document.md): OpenAPI 3.1 from routes and DTOs, `#[OA\*]` attributes, Swagger UI in debug mode (API-01).
- [**Test Through the Kernel**](how-to/test-through-the-kernel.md): `WaffleTestCase` requests through the real pipeline, with clock, queue, mailer and HTTP doubles (TEST-01).
- [**Work on Multiple Components Locally**](how-to/local-development-workflow.md): `wfl link` / `unlink` / `debug` / `bench`.

### Need API Details?
- [**Security**](reference/security.md)
- [**Auth**](reference/auth.md)
- [**Routing**](reference/routing.md)
- [**Data & Persistence**](reference/data.md)
- [**Queue**](reference/queue.md) · [**OpenAPI**](reference/openapi.md) · [**Serializer**](reference/serializer.md) · [**Testing**](reference/testing.md)
- [**`wfl` Developer CLI**](reference/wfl.md)
- [**Configuration Keys**](reference/configuration-keys.md)
- [**Index of Components**](reference/index.md)

### Under the Hood
- [**Architecture**](explanation/architecture.md): The Component-First philosophy, the contracts perimeter, and the statelessness mandate.
- [**Performance Strategy**](explanation/performance.md): Worker mode, preloading + AOT, memory-bounded proxying, pooling — and the measured Beta-7 numbers.
- [**The Universal Data & Persistence Layer**](explanation/data-persistence.md): Why no ORM — SQR, per-backend compilers, stateless repositories, honest drivers (RFC-022).
- [**The Request Lifecycle**](explanation/lifecycle.md): From index.php to Response.
- [**Fail-Closed ABAC**](explanation/security-fail-closed-abac.md): Why missing voters now deny (Beta-1 / SEC-02).
- [**The Two Authorization Layers**](explanation/security-two-layer-authorization.md): Object-integrity Level ladder vs. context-aware voters — why there are two `analyze()` methods (Beta-5 / AUTHZ-01, ARCH-01).
- [**The Universal Authentication Bridge**](explanation/authentication-universal-bridge.md): One contract surface for every identity provider — and the zero-leak SecurityContext (RFC-021).
- [**CSRF: Signed Double-Submit**](explanation/security-csrf-double-submit.md): Stateless HMAC bound to the principal: the subject, else the browser's anonymous session (Beta-1 / SEC-01).

***

*Written for Waffle Framework 0.1.0-beta8 on PHP 8.5 (the skeleton image runs 8.5.14). The pages were updated with each beta8 change, listed in the CHANGELOG; the four beta7 components are documented.*

***

> [![Discord](https://img.shields.io/discord/755288001592033391?color=7289da&label=discord&logo=discord&style=for-the-badge)](https://discord.gg/eKgywnfXr2)<br />
> *Join the core team and contributors on Discord to shape the future of cloud-native PHP.*

