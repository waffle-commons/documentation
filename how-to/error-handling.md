# How-To: Error Handling

> **Beta-1** — Waffle ships a PSR-15 `ErrorHandlerMiddleware` paired with an RFC 7807 ("Problem Details for HTTP APIs") JSON renderer.

## 1. Automatic handling

`Waffle\Commons\ErrorHandler\Middleware\ErrorHandlerMiddleware` is the **outermost** middleware in the kernel's stack — it wraps `$handler->handle()` in `try { … } catch (Throwable)` and delegates to `Waffle\Commons\ErrorHandler\Renderer\JsonErrorRenderer` for response construction.

```php
$stack
    ->add(new ErrorHandlerMiddleware($renderer, $logger))   // outermost — catches everything
    ->add(/* … */);
```

Every `Throwable` raised deeper in the stack is logged via the injected `Psr\Log\LoggerInterface` and rendered as a JSON response.

## 2. Throw an exception, get an RFC 7807 response

```php
public function show(ServerRequestInterface $request): ResponseInterface
{
    throw new \RuntimeException('Something went wrong.');
}
```

Production response (`debug = false`):

```http
HTTP/1.1 500 Internal Server Error
Content-Type: application/problem+json

{
  "type":     "about:blank",
  "title":    "Internal Server Error",
  "status":   500,
  "detail":   "An internal server error occurred.",
  "instance": "/show"
}
```

Debug response (`debug = true`):

```json
{
  "type":     "about:blank",
  "title":    "Internal Server Error",
  "status":   500,
  "detail":   "Something went wrong.",
  "instance": "/show",
  "trace":    ["#0 …", "#1 …"],
  "file":     "/app/src/Controller/UserController.php",
  "line":     42
}
```

In production mode any 5xx `detail` is masked to `"An internal server error occurred."`; in debug mode the original message plus `trace` / `file` / `line` are exposed.

## 3. Use contract interfaces to pick the HTTP status

`JsonErrorRenderer::determineStatusCode()` walks **interfaces**, not exception classes — your application exceptions opt into a specific status by implementing the right contract interface. The built-in mappings, in precedence order:

| Rule | HTTP status |
| :--- | :--- |
| `Waffle\Commons\Contracts\Exception\Validation\ValidationExceptionInterface` (always wins, regardless of code) | `422` |
| Exception `getCode()` already a valid HTTP error status (`400`–`599`) | that code |
| `Waffle\Commons\Contracts\Routing\Exception\RouteNotFoundExceptionInterface` | `404` |
| `Waffle\Commons\Contracts\Routing\Exception\MethodNotAllowedExceptionInterface` | `405` |
| `\InvalidArgumentException` | `400` |
| Anything else | `500` |

```php
use Waffle\Commons\Contracts\Exception\Validation\ValidationExceptionInterface;

final class InvalidEmailException
    extends \DomainException
    implements ValidationExceptionInterface
{
    public function __construct(private readonly string $field, string $message)
    {
        parent::__construct($message);
    }

    public function getField(): ?string { return $this->field; }
}

// …

throw new InvalidEmailException(field: 'email', message: 'Invalid email format.');
```

The renderer produces:

```json
{
  "type":     "about:blank",
  "title":    "Unprocessable Content",
  "status":   422,
  "detail":   "Invalid email format.",
  "instance": "/register",
  "field":    "email"
}
```

The `field` key is added automatically when the exception implements `ValidationExceptionInterface` and `getField()` returns non-null (RFC-011).

### DTO Property Hook failures (Beta-1 Phase 3)

When a controller parameter is typed with a `#[Dto]`-marked class, `ControllerArgumentResolver` hydrates it from the parsed PSR-7 body and calls the constructor. Two layers turn bad input into a unified `Waffle\Commons\Utils\Exception\ValidationException` (422) before the middleware pipeline ever sees it:

**1. Type pre-validation (before construction).** Each body value is checked against the constructor parameter's declared type by `assertAssignable()` — scalars (`int`, `float`, `string`, `bool`, `array`), unions, and nullability. A mismatch (e.g. the body sends a string where the DTO declares `int $age`) becomes a field-level `422` carrying the offending `field` and **no** `previous` chain. This is why a native `\TypeError` can never be thrown by construction — the framework deliberately never catches `\Error` subclasses.

**2. Property Hook validation (during construction).** Validation lives **inside the DTO's PHP 8.5 Property Hooks** — there is no external validator. Whatever a hook throws once types already line up is translated:

| Hook throws | Resolver outcome |
| :--- | :--- |
| `Waffle\Commons\Contracts\Exception\Validation\ValidationExceptionInterface` (typed) | Bubbles verbatim — `field` is preserved. |
| `\InvalidArgumentException` (standard PHP) | Wrapped as `ValidationException(422)`, `field: null`, `previous` chained. |

Because both layers resolve to a `ValidationException`, the `JsonErrorRenderer` mapping above applies uniformly: the client always gets a clean `422` RFC 7807 payload — with `field` on a type mismatch or a typed hook rejection, without `field` for a plain `\InvalidArgumentException`.

```php
use Waffle\Commons\Contracts\Attribute\Dto;
use Waffle\Commons\Utils\Exception\ValidationException;

#[Dto]
final class CreateUserDto
{
    public string $email {
        set(string $value) {
            if (!filter_var($value, FILTER_VALIDATE_EMAIL)) {
                // Throwing a typed ValidationException preserves the `field`
                // slot in the rendered 422 payload.
                throw new ValidationException(message: 'Invalid email.', field: 'email');
            }
            $this->email = strtolower($value);
        }
    }

    public function __construct(string $email)
    {
        $this->email = $email;
    }
}
```

## 4. Customizing the renderer

`JsonErrorRenderer`'s constructor takes a PSR-17 `ResponseFactoryInterface` and a `bool $debug` flag:

```php
$renderer = new JsonErrorRenderer(
    responseFactory: new \Waffle\Commons\Http\Factory\ResponseFactory(),
    debug: $config->getBool('app.debug', default: false) ?? false,
);
```

`debug` should be **false** in production. Application errors then surface as their masked `500` form; only the log message receives the full detail.
