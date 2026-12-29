# Error Handler Reference (`waffle-commons/error-handler`)

> **Release:** `0.1.0-beta8`
> **PSR Compliance:** PSR-15 (`MiddlewareInterface`), produces RFC 7807 ("Problem Details for HTTP APIs") responses.

RFC 7807 JSON error rendering plus the PSR-15 middleware that ties exceptions to it. It sits at the top of the canonical pipeline, just inside `SecureHeadersMiddleware`: it catches every `Throwable` thrown downstream and converts it into a structured, security-aware response.

## Surface

| Class | Role |
| :--- | :--- |
| `Waffle\Commons\ErrorHandler\Middleware\ErrorHandlerMiddleware` | PSR-15 middleware. Wraps `$handler->handle()` in `try { … } catch (Throwable)` and delegates to the renderer. |
| `Waffle\Commons\ErrorHandler\Renderer\JsonErrorRenderer` | `final readonly` PSR-7 RFC 7807 renderer. Maps exceptions to HTTP status codes; redacts internal details in production. |

## `JsonErrorRenderer` — constructor

```php
new JsonErrorRenderer(
    responseFactory: $psr17ResponseFactory,
    debug:           false,  // true → include trace/file/line; false → masked 5xx
);
```

`$debug = true` adds the stack trace, source file, and line number to the response body. **Never enable in production** — it leaks paths and code structure.

## Status-code resolution

`JsonErrorRenderer::determineStatusCode()` resolves in this order:

1. `ValidationExceptionInterface` → **422** (precedence override — the field-level error always wins regardless of the exception's `getCode()`).
2. Exception `code` in range `[400, 599]` → use it verbatim. (`SecurityException(403)`, `InvalidCsrfTokenException(403)`, `MethodNotAllowedException(405)`, …)
3. `RouteNotFoundExceptionInterface` → **404**.
4. `MethodNotAllowedExceptionInterface` → **405**.
5. `InvalidArgumentException` → **400**.
6. Anything else → **500**.

## Response body shape (RFC 7807)

```json
{
  "type":     "about:blank",
  "title":    "Forbidden",
  "status":   403,
  "detail":   "Security Policy Violation: AdminController::deleteAction declares no #[Voter]...",
  "instance": "/admin/users/42",
  "field":    "<optional, ValidationException only>"
}
```

- `Content-Type: application/problem+json` per RFC 7807.
- For a `MethodNotAllowedExceptionInterface`, an RFC 7231 `Allow` header is added listing the allowed methods (e.g. `Allow: GET, HEAD, OPTIONS, POST`); it is omitted only when the list is empty.
- For an `AuthenticationChallengeExceptionInterface`, a `WWW-Authenticate` header carries the scheme's challenge (RFC 9110 §11.6.1, *since `0.1.0-beta8`*). A challenge that is empty or holds a line break is not sent.
- `field` is added only when the exception implements `ValidationExceptionInterface` and returns a non-null `getField()`.
- In production (`$debug === false`), `detail` is **masked to the status title for every exception** (LEAK-03) except an allow-list of client-safe types — `ValidationExceptionInterface`, `RouteNotFoundExceptionInterface`, `MethodNotAllowedExceptionInterface` — whose real message is always surfaced. A `403 SecurityException` therefore never leaks the controller FQCN/method in production (the `detail` in the example above appears only in debug).
- In debug, the body additionally carries `trace` (array of frames), `file`, `line`.

## `ErrorHandlerMiddleware`

```php
namespace Waffle\Commons\ErrorHandler\Middleware;

final readonly class ErrorHandlerMiddleware implements MiddlewareInterface
{
    public function __construct(
        private ErrorRendererInterface $renderer,
        ?LoggerInterface $logger = null, // null → NullLogger
    );
}
```

Behaviour:

1. Calls `$handler->handle($request)`.
2. On `Throwable`, renders the error with `$renderer->render($e, $request)` first, then logs it at a severity that follows the rendered status, and returns the rendered response:
   - **5xx** — `critical`, with the exception class, status, full trace, file/line, the causes it wraps (`previous`: class, message, file and line of at most five), and the request's method and target in the context (OBS-02: the trace is logged only, never serialised into the client response).
   - **4xx** — `notice`, with the same context minus the trace, and only the class of each cause. A client error is an expected event; logging it at `critical` with a trace would let any client grow the log at will.
   - **The target** is the path and the names of the query's parameters, never their values, which may hold a token ([`LoggedRequestTarget`](utils.md), *since `0.1.0-beta8`*).
   - **Renderer failure** — if the renderer itself throws, the original exception is still logged at `critical` (status `500`) before the rendering failure propagates.
3. Returns the downstream response untouched on success.

The middleware is **prepended** to the stack so it wraps everything but `SecureHeadersMiddleware`, whose headers its own responses must carry. See the [pipeline reference](pipeline.md#conventional-ordering) for the order.

## Status titles

`getTitleForStatus()` follows RFC 9110:

| Status | Title |
| :--- | :--- |
| `400` | Bad Request |
| `401` | Unauthorized |
| `403` | Forbidden |
| `404` | Not Found |
| `405` | Method Not Allowed |
| `413` | Content Too Large |
| `422` | Unprocessable Content |
| `429` | Too Many Requests |
| `500` | Internal Server Error |
| `503` | Service Unavailable |

The map holds every registered 4xx and 5xx status, 506 (`Variant Also Negotiates`) and 510 (`Not Extended`)
included; 422 was titled `Unprocessable Entity` before `0.1.0-beta8`. A status outside it is titled `Client Error`
below 500 and `Server Error` from there. A client tells errors apart by `status`, never by `title`.

## Worker-mode safety

The middleware and renderer are both `final readonly` with no instance state across requests. Logger and response factory dependencies are injected; both are themselves stateless contracts under Waffle's PSR-3 / PSR-17 implementations.

## Related

- [pipeline.md](pipeline.md) — `ErrorHandlerMiddleware` placement in the canonical stack.
- [contracts.md](contracts.md) — the exception interfaces resolved against (`ValidationExceptionInterface`, `RouteNotFoundExceptionInterface`).
- [how-to/error-handling.md](../how-to/error-handling.md) — task-oriented guide.
