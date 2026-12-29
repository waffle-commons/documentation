# Core Reference (`waffle-commons/waffle`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *The kernel refuses a container it cannot lock; an undecoded JSON body keeps its own status*

The framework kernel. Orchestrates the PSR-15 middleware stack, dispatches lifecycle events, and resolves controllers via the container. The kernel itself stays agnostic of routing, security, logging, and HTTP — every concrete dependency is injected.

## The Kernel

`Waffle\Kernel` extends `Waffle\Abstract\AbstractKernel`, which implements `Waffle\Commons\Contracts\Core\KernelInterface`.

```php
namespace Waffle\Abstract;

abstract class AbstractKernel implements KernelInterface, TerminableInterface
{
    protected string $environment = Constant::ENV_PROD;
    protected bool $booted = false;

    protected(set) ?System $system = null;                          // asymmetric visibility
    protected ?EventDispatcherInterface $dispatcher = null;

    public function __construct(
        public protected(set) ConfigInterface $config,
        public protected(set) ContainerInterface $container,
        protected SecurityInterface $security,
        protected(set) MiddlewareStackInterface $middlewareStack,
        protected LoggerInterface $logger = new NullLogger(),
    );
}
```

## Constructor injection (ARCH-03)

Every **required** collaborator — config, container, security, middleware stack — is a mandatory constructor parameter, so a half-built kernel is unrepresentable. The previous nullable fields + `set*()` setters + `validateState()` temporal-coupling machinery are gone. The PSR-3 logger defaults to `NullLogger`.

The **one** optional collaborator keeps a boot-time setter (marked `#[WorkerSafe(scope: 'boot-time')]`); every lifecycle hook no-ops when it is absent:

```php
public function setEventDispatcher(EventDispatcherInterface $dispatcher): void;
```

## Lifecycle

### `boot(): static`

Settles the kernel's environment: the `waffle.env` configuration key, else the `APP_ENV` process variable, else `prod` (*since `0.1.0-beta8`*; the `APP_ENV` fallback stays through 1.x). The template apps fill the key from `APP_ENV` through the environment registry, so a value from `.env` counts. A `waffle.env` value that is not a string refuses the boot (`InvalidConfigurationExceptionInterface`). `configure()` sets the `$booted` guard; once it has, `boot()` is a no-op.

### `configure(): void`

Runs once after `boot()` (guarded by `$booted`). Scans the `waffle.paths.services` / `waffle.paths.controllers` config directories via `ContainerFactory`; both are relative to the application root, which is the `waffle.paths.root` key, else the `APP_ROOT` constant. Without either, the boot stops with an `InvalidConfigurationException`. Builds the `System` binding. Registers a default `ControllerDispatcher` under `RequestHandlerInterface` **only when that slot is empty** — the lookup is `has()`-gated and idempotent, so a pre-registered terminal handler is left untouched. Then it locks the container: one that does not implement `LockableContainerInterface` stops the boot with a `ContainerException` (*since `0.1.0-beta8`*), because it would accept new services for as long as the worker lives. The locked container goes to `CompiledContainerLoader`, which swaps in a compiled container when `WAFFLE_AOT=1` and one exists, and otherwise returns the runtime container unchanged. That last step is deprecated since `0.1.0-beta8` and removed in `1.0.0-RC1` ([aot.md](aot.md#deprecated-the-compiled-container-and-the-route-export)).

### `handle(ServerRequestInterface): ResponseInterface`

The request hot-path:

1. Calls `boot()->configure()` lazily if not yet booted.
2. Dispatches `RequestReceivedEvent`. Listeners may swap the request via the returned event instance.
3. **Resolves** the terminal handler from the container under `Psr\Http\Server\RequestHandlerInterface` (type-checked) and runs the middleware stack against it — there is no hard-coded `new ControllerDispatcher(...)` on the hot path, so an app can pre-register its own terminal handler (Beta-1 Phase 1 decoupling).
4. Dispatches `ResponseGeneratedEvent`. Listeners may swap the response.
5. Returns the response.

### `terminate(ServerRequestInterface, ResponseInterface): void`

Called by `WaffleRuntime` after the response has been emitted. Dispatches `TerminateEvent` for post-response async work (audit logging, fire-and-forget tasks).

### `reset(): void`

Called between FrankenPHP worker requests. Calls `$container->reset()`, then drains the logger when it implements `ResettableInterface` (so buffered log entries never bleed across worker requests). A container reset that throws does not skip the logger: the first exception is thrown again once both steps have run.

## Lifecycle events

All four live in `Waffle\Event\*`. They expose their state through asymmetric visibility (`public private(set)`): read a property, replace it with the immutable `with*()` factories.

| Event | When | Stoppable | Read | Mutate |
| :--- | :--- | :--- | :--- | :--- |
| `RequestReceivedEvent` | Before the middleware pipeline runs. | No | `$event->request` | `$event->withRequest($r)` |
| `ResponseGeneratedEvent` | After the pipeline returns. | No | `$event->response` | `$event->withResponse($r)` |
| `TerminateEvent` | After the response is emitted. | No | `$event->request`, `$event->response` | — (immutable, post-emit) |
| `ControllerArgumentsResolvedEvent` | Between argument resolution and controller invocation. | No | `$event->request`, `$event->controller`, `$event->method`, `$event->arguments` | — |

## Controller plumbing

| Class | Role |
| :--- | :--- |
| `Waffle\Handler\ControllerDispatcher` | Terminal PSR-15 handler. Resolves `_classname` + `_method` + `_params` from the request attributes and invokes the controller method. A controller that cannot run, or whose result no response can carry, raises `Waffle\Exception\ControllerDispatchException` (*since `0.1.0-beta8`*): a `\RuntimeException` implementing `WaffleExceptionInterface`, rendered as a `500`. |
| `Waffle\Handler\ControllerArgumentResolver` | Hydrates the controller method's arguments. Each parameter takes the first source that serves it: the route parameter of the same name, the PSR-7 request, a `#[Dto]` built from the body, a service of the container, its default value, `null` when the type allows it. A parameter none of them serves raises a `ControllerDispatchException`. A `#[Dto]` goes through the [serializer](serializer.md) when one is wired; the rest of this cell describes the kernel's own hydration, used without it. It instantiates the DTO from the parsed body, and validation happens inside the DTO's Property Hooks (RFC-011). Beta-1 hardening: each body value is **pre-validated** against the constructor parameter's declared type (`assertAssignable()` — scalars, unions, and nullability) and a mismatch (e.g. a string for `int $age`) becomes a field-level `422` carrying the offending `field` and **no** `previous` chain, so a native `\TypeError` can never reach the catch. Property Hook failures during construction are then unified: typed `ValidationExceptionInterface` bubbles verbatim (preserving `field`); a plain `\InvalidArgumentException` is rewrapped as a `422` whose message is generic ("The payload is invalid."), with `previous` chained for the log. The framework never catches `\Error` subclasses. **Since `0.1.0-beta8`**, a JSON body the request factory did not decode keeps its own status instead of a `422`: `Waffle\Exception\UndecodedBodyException`, `400` when it is malformed or nested too deeply, `413` when it is too long ([limits](http.md#globalsfactory--building-a-psr-7-serverrequest)). **Beta6 audit hardening:** a route path parameter typed `int`/`float`/`bool` (e.g. `orders/{id}` → `show(int $id)`) is validated *before* casting, mirroring the DTO path — `int` via `FILTER_VALIDATE_INT` (rejects out-of-range digit strings instead of silently aliasing to `PHP_INT_MAX`), `float` via `is_numeric()` **and** `is_finite()` (rejects overflow-to-`INF` strings like `"1e400"`), `bool` via an explicit `FILTER_VALIDATE_BOOLEAN` allow-list. Any mismatch is the same field-level `422`, not a silent `(int) 'abc'` → `0`-style normalization. |
| `Waffle\Handler\ControllerResponseConverter` | Converts what a controller returns into a PSR-7 `ResponseInterface`. A response is passed on as it is, `null` becomes a `204`, a `#[Dto]` is written as JSON by the serializer when one is wired, an array or a `\JsonSerializable` as JSON. An `int`, a `float`, a `bool` or any other object raises a `ControllerDispatchException`. A bare `string` return is now **escaped by default** (`htmlspecialchars($result, ENT_QUOTES \| ENT_SUBSTITUTE, 'UTF-8')`) before being written as `text/html` — the actual injection-prevention mechanism (Beta6 audit hardening). A controller that deliberately wants unescaped HTML returns a `Waffle\Handler\RawHtml` value object instead, which is written verbatim. Every `text/html` response still carries `Content-Security-Policy: default-src 'self'; form-action 'self'; base-uri 'self'` + `X-Content-Type-Options: nosniff` as **defense-in-depth**, not the injection-prevention mechanism itself — the CSP alone was never sufficient (it blocks script execution but not `form-action`/meta-refresh-based markup injection), which is why the escaping was added. The CSP is configurable via the `$stringResponseCsp` constructor parameter. |
| `Waffle\Core\BaseController` | Empty controller class that extends `AbstractController`, so it provides `jsonResponse(array $data, int $status = 200)`. |
| `Waffle\Abstract\AbstractController` | Abstract base that user controllers may extend. It implements `BaseControllerInterface`, an empty marker that nothing reads: deprecated since 0.1.0-beta8, removed in 1.0.0-RC1; use the `#[Route]` attribute (`Waffle\Commons\Contracts\Routing\Attribute\Route`), by which routing discovers a controller. |
| `Waffle\Service\ReflectionService` | The `ReflectionServiceInterface` the two above use to read attributes and parameters and to build DTOs. Stateless. |
| `Waffle\Abstract\AbstractSystem` | The base of `Waffle\Core\System`, which holds the security and the configuration the kernel wires. The kernel's own: an application never touches it. |

## Exceptions

- `RouteNotFoundException` — extends `WaffleException`, implements `RouteNotFoundExceptionInterface`. Rendered as RFC 7807 `404`.
- `ValidationException` — extends `WaffleException`, implements `ValidationExceptionInterface`. Rendered as RFC 7807 `422`, with the optional `getField()` surfaced into the payload.
- `RenderingException` — extends `WaffleException`; generic rendering failures.
- `InvalidConfigurationException` — extends `\Exception` directly, implements `InvalidConfigurationExceptionInterface`; raised when a configuration value is missing or has an invalid type.

- `ControllerDispatchException` and `UndecodedBodyException` — see [Controller plumbing](#controller-plumbing).

`ErrorHandlerMiddleware` gives a `ValidationExceptionInterface` the status 422. Any other exception whose code is between 400 and 599 keeps it as its status; then the route contracts give 404 and 405, an `\InvalidArgumentException` 400, and everything else 500 ([error-handler.md](error-handler.md)).
