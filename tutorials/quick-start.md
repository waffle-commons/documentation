# Quick Start Guide (`0.1.0-beta8`)

Welcome to the Waffle Framework. In this lesson you create a project from the `waffle-commons/skeleton` template, write
a controller, validate its input, then see how the kernel and the runtime fit together.

## Prerequisites

- **Docker** with Docker Compose. The application, its Redis and its PostgreSQL run in containers.
- To create the project on your own machine: **PHP 8.5.14+** with the `redis` and `yaml` extensions, and **Composer 2**.
  Without them, the script of step 1 does the same with Docker alone.

## 1. Create the project

```bash
composer create-project waffle-commons/skeleton:0.1.0-beta8 my-app
cd my-app
docker compose up -d
```

Name the version: until `1.0.0` every Waffle release is a beta, and Composer offers only stable releases unless you
name one.

**No PHP or Composer on your machine?** Download the skeleton's script, read it, then run it:

```bash
curl -fsSLO https://raw.githubusercontent.com/waffle-commons/skeleton/0.1.0-beta8/create-project.sh
less create-project.sh
bash create-project.sh my-app
cd my-app
docker compose up -d
```

The first start builds the development image, which takes several minutes. The next ones take seconds. The installation
also wrote a `.env` with secrets of its own, so there is nothing to configure.

Check that the application answers (`-k` accepts the self-signed certificate that FrankenPHP creates for `localhost`):

```bash
curl -k https://localhost/
# → {"message":"Hello from Waffle!"}
```

If one of the ports 80, 443, 6379 or 5432 is already taken on your machine, choose another in `.env` (`HTTP_PORT`,
`HTTPS_PORT`, `HTTP3_PORT`, `REDIS_PUBLISHED_PORT`, `DB_PUBLISHED_PORT`): the project's `README.md` explains how.

## 2. Write your first controller

The skeleton already ships demonstration controllers, `HelloController` among them. Yours is a new one. Create
`src/Controller/GreetingController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use Psr\Http\Message\ResponseInterface;
use Waffle\Commons\Contracts\Routing\Attribute\Route;
use Waffle\Commons\Contracts\Security\Attribute\PublicAccess;
use Waffle\Core\BaseController;

// The class carries #[Route] too: its path and its name prefix those of the methods.
// Without it, the application refuses to start and names the class.
#[Route(path: '/greetings', name: 'greetings_')]
final class GreetingController extends BaseController
{
    // Authorization is FAIL-CLOSED: an action that carries no #[Voter] is denied
    // with a 403, unless it opts out with #[PublicAccess], as this demo does.
    #[Route(path: '/{name}', name: 'show')]
    #[PublicAccess]
    public function show(string $name): ResponseInterface
    {
        return $this->jsonResponse(data: ['message' => "Hello $name"]);
    }
}
```

`{name}` in the path goes to the parameter of the same name, converted to the type the method declares.
`BaseController::jsonResponse()` returns a PSR-7 `ResponseInterface` with `Content-Type: application/json`.

## 3. Hit the endpoint

The development stack watches `src/`, `config/` and `.env`, and restarts its PHP workers when a file changes. Within a
few seconds the new route answers:

```bash
curl -k https://localhost/greetings/Waffle
```

Expected output:

```json
{"message":"Hello Waffle"}
```

If nothing answers, a file probably holds an error: `docker compose logs --tail 20 php` shows it, and the workers come
back once the file is corrected.

## 4. Validate input with a DTO (PHP 8.5 Property Hooks)

Waffle ships **no validation package**. A rule about a value belongs to the value, and PHP 8.5 **Property Hooks** say it
there. When a controller parameter is typed with a class marked `#[Dto]`, the framework decodes the JSON request body,
matches its keys to the constructor's parameters by name, and builds the object. The hook does the validating.

Create `src/Dto/GreetingInput.php`:

```php
<?php

declare(strict_types=1);

namespace App\Dto;

use Waffle\Commons\Contracts\Attribute\Dto;
use Waffle\Commons\Utils\Exception\ValidationException;

#[Dto]
final class GreetingInput
{
    public function __construct(
        // `private(set)` makes the value read-only to callers (the DTO is
        // effectively immutable) while the `set` hook still validates on
        // hydration. A `set` hook cannot live on a `readonly` property, so
        // asymmetric visibility is the idiomatic way to get both.
        public private(set) string $name {
            set(string $value) {
                $clean = mb_trim($value);

                if ($clean === '' || preg_match('/^\p{L}+$/u', $clean) !== 1) {
                    // ValidationException implements the
                    // ValidationExceptionInterface marker, so JsonErrorRenderer
                    // maps this to RFC 7807 HTTP 422 with `field: "name"`.
                    throw new ValidationException(
                        message: 'Field "name" must be a non-empty, alphabetic string.',
                        field: 'name',
                    );
                }

                $this->name = $clean;
            }
        },
    ) {}
}
```

Then add an action to `GreetingController`, with its two imports. The object is built and validated *before* your code
runs:

```php
use App\Dto\GreetingInput;
use Waffle\Commons\Contracts\Routing\Constant as Routing;

    // `methods` is required: a route answers GET, HEAD and OPTIONS by default,
    // and a DTO needs a request body.
    #[Route(path: '', methods: [Routing::METHOD_POST], name: 'create')]
    #[PublicAccess]
    public function create(GreetingInput $input): ResponseInterface
    {
        return $this->jsonResponse(data: ['message' => "Hello {$input->name}!"], status: 201);
    }
```

A valid body passes straight through:

```bash
curl -k -X POST https://localhost/greetings \
  -H 'Content-Type: application/json' \
  -d '{"name":"Ada"}'
# → 201 {"message":"Hello Ada!"}
```

An invalid one never reaches your action. The hook throws, and the `ErrorHandlerMiddleware` renders an RFC 7807 `422`:

```bash
curl -k -X POST https://localhost/greetings \
  -H 'Content-Type: application/json' \
  -d '{"name":"Ada123"}'
```

```json
{
  "type":     "about:blank",
  "title":    "Unprocessable Content",
  "status":   422,
  "detail":   "Field \"name\" must be a non-empty, alphabetic string.",
  "instance": "/greetings",
  "field":    "name"
}
```

The development stack runs in debug mode, so its answer also carries `trace`, `file` and `line`. Production never sends
them: there, the application refuses to start with debug on.

A body without `name`, or with a number in it, gets a `422` as well, and your hook does not even run. A plain
`\InvalidArgumentException` thrown from a hook becomes a `422` too, but the client reads a neutral "The payload is
invalid." and no `field`: throw a `ValidationException` when you want your own message and the field's name in the
answer. See [How-To: Error Handling](../how-to/error-handling.md) for the complete mapping.

### Reusable checks with `Assert`

The hook above writes its rule by hand, which is right when the rule is yours. For the common ones (e-mail, length,
numeric range, IP…), `waffle-commons/utils` ships a stateless `Assert` helper that **validates *and* returns the
cleansed value**, so a field fits on one line. The skeleton's `src/Dto/RegistrationInput.php` uses it:

```php
use Waffle\Commons\Utils\Assert;

    // validated, then stored trimmed and lower-cased, in one line
    public private(set) string $email {
        set => Assert::email($value);
    }
```

A refused value is a `422` here too. See [How-To: Validate & Cleanse Input](../how-to/validate-input.md) and the
[Utils Reference](../reference/utils.md#assert--input-validation--cleansing).

## 5. The kernel, assembled in your `AppKernelFactory`

`src/Factory/AppKernelFactory.php` belongs to your application. Its `create()` method builds every component, by hand and
in the open, and ends with the kernel:

```php
$kernel = new Kernel(
    config: $config,
    container: $secureContainer,
    security: $security,
    middlewareStack: $stack,
    logger: $kernelLogger,
);
$kernel->setEventDispatcher($eventDispatcher);
```

Every collaborator the kernel cannot work without is a constructor parameter, so a half-built kernel cannot exist. The
event dispatcher is the one optional part: without it, the lifecycle events are simply not sent. The kernel boots on the
first request it handles, so the factory never has to call `boot()`.

Read the method once from top to bottom: the container, the configuration, the cache and the database pool, the
authentication bridge, the security component, the middleware stack, the events, then the router. The order of the stack
is the part to know. A request crosses it from top to bottom, and its response comes back up:

| Middleware | What it does there |
|---|---|
| `SecureHeadersMiddleware` | Outermost, so that error responses carry the security headers too |
| `ErrorHandlerMiddleware` | Turns whatever is thrown further in into an RFC 7807 response |
| `MetricsMiddleware` | Answers `/waffle-metrics` to who may read it |
| `ProbeMiddleware` | Answers `/healthz` and `/readyz`, behind a rate limiter of its own |
| `TracingMiddleware` | Opens the request's span and counts the request |
| `ErrorHandlerMiddleware`, again | The same object, so that the tracing counts the status the client receives |
| `TrustedHostMiddleware` | Refuses an unknown `Host` with a `400` |
| `CorsMiddleware` | Answers preflight requests; no other origin is allowed until you list it |
| `AnonymousSessionMiddleware` | Issues the `WAFFLE_SID` cookie that CSRF tokens are bound to |
| `RefusedCredentialsMiddleware` | Stops an address that presents too many refused credentials |
| `AuthenticationMiddleware` | Checks the credentials a request presents (JWT, gateway assertion…) |
| `RateLimitMiddleware` | Counts requests by subject, or by client address |
| `CoreRoutingMiddleware` | Finds the route, or answers `404`, `405` and `OPTIONS` |
| `CsrfMiddleware` | Checks the token of an action marked `#[RequiresCsrfToken]` |
| `SecurityMiddleware` | Applies `#[Voter]` and `#[PublicAccess]`; an action with neither is refused |
| `TransactionIsolationMiddleware` | Wraps a write request in one database transaction |

Your action runs after the last one. In debug mode the stack also holds the profiler's headers and the API
documentation page, `/_docs`. The [security reference](../reference/security.md) gives the reasons for this order.

## 6. The runtime, `public/index.php`

The front controller reads the environment, asks the factory for the kernel, and hands it to the runtime:

```php
$kernel = AppKernelFactory::create(env: $env, debug: $debug);

$globals = new GlobalsFactory(uploadBaseDir: $root . '/var/uploads');
$runtime = new WaffleRuntime($globals, new ResponseEmitter(), LoggerFactory::create(LogChannel::CORE));
$runtime->loop(kernel: $kernel, maxRequests: $maxRequests);
```

`WaffleRuntime` knows only interfaces. Its public API is:

```php
public function __construct(
    GlobalsFactoryInterface $globalsFactory,
    ResponseEmitterInterface $emitter,
    ?LoggerInterface $logger = null,
);

public function loop(KernelInterface $kernel, int $maxRequests = 500): void;
```

Give it a logger: outside the error handler, it is the only trace of a failure.

Under FrankenPHP's worker mode the application stays in memory, and `loop()`:

1. Boots the kernel once, when the worker starts.
2. For each request, builds a fresh PSR-7 request, calls `$kernel->handle()`, sends the response, then runs the work
   deferred until after it (`$kernel->terminate()`).
3. Calls `$kernel->reset()` after **every** request, even a failed one. That is what keeps one visitor's data out of the
   next visitor's request, and it is why a service that holds request state implements `ResettableInterface`.
4. Collects cyclic garbage every 50 requests.
5. Stops after `$maxRequests` requests, and FrankenPHP starts a fresh worker. `public/index.php` reads the number from
   the `MAX_REQUESTS` environment variable (500 by default).

A malformed request is answered with a `400`, and an exception that escapes the kernel with a `500`, both without detail
and both logged. Outside worker mode the same loop serves one request, then returns.

## 7. What's next

- Continue the lessons: [Your First Secured CRUD Endpoint](first-secured-crud-endpoint.md) (fail-closed access control,
  CSRF, a pooled transactional write), then
  [First Steps with Async Work and Telemetry](first-async-and-telemetry.md).
- Protect an action: [How-To: Secure a Controller](../how-to/secure-a-controller.md), and the
  [explanation of the CSRF tokens](../explanation/security-csrf-double-submit.md).
- Route a catch-all: [How-To: Routing](../how-to/routing.md) documents the `priority` parameter and the multi-segment
  `{path:.*}` that the edge-gateway pattern uses.
- Hook into the lifecycle: [How-To: Events](../how-to/events.md) for `RequestReceivedEvent`, `ResponseGeneratedEvent`
  and `TerminateEvent`.
- Before you deploy: the project's `README.md` describes the production image and the two secrets it asks for.

---

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.14+.*
