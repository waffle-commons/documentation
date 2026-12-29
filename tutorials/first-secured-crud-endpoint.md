# Tutorial: Your First Secured CRUD Endpoint (`0.1.0-beta8`)

In this lesson you build a `POST /notes` endpoint that is **denied by default**, then earn access to it step by step the Waffle way: an ABAC voter, a CSRF token, input validated by PHP 8.5 property hooks, and a database write that runs inside a pooled, failsafe transaction.

By the end you will have *seen* — not just read — Waffle's three security reflexes: **fail-closed authorization**, **CSRF tokens bound to the caller**, and **transactional writes on a pinned pooled connection**.

**You will need:** Docker with Docker Compose, `jq` for the shell snippets, and PHP 8.5.14+ with Composer 2 to create the project (or [the script that needs Docker only](quick-start.md#1-create-the-project)).

## 1. Create the project

```bash
composer create-project waffle-commons/skeleton:0.1.0-beta8 my-notes
cd my-notes
docker compose up -d
```

Name the version: until `1.0.0` every Waffle release is a beta, and Composer offers only stable releases unless you name one. The first start builds the development image, which takes several minutes.

If you followed the [Quick Start](quick-start.md), go on with its project instead: everything below works there too.

## 2. See what started

```bash
docker compose ps
```

**Expected result:** three services run: `php` (your application, on FrankenPHP), `waffle-redis` and `waffle-postgres`, the last two marked `healthy`. The skeleton's `config/app.yaml` uses Redis for the shared cache and the rate limiter, and PostgreSQL as the relational database. Creating the project wrote a `.env` with a generated password for each, so there is nothing to configure.

The application serves on `https://localhost/` with a certificate it signed itself, hence the `-k` on every `curl` below. It also watches `src/`, `config/` and `.env`: a few seconds after you save a file, the new code answers.

## 3. First contact: a public route

Create `src/Controller/NoteController.php` with a ping action. Two things matter here: routes are declared with the `#[Route]` attribute, on the class as well as on each method, and a public endpoint must **say so** with `#[PublicAccess]` — Waffle's ABAC is fail-closed, so an unmarked action is denied, not allowed.

```php
<?php

declare(strict_types=1);

namespace App\Controller;

use Psr\Http\Message\ResponseInterface;
use Waffle\Commons\Contracts\Routing\Attribute\Route;
use Waffle\Commons\Contracts\Routing\Constant as Routing;
use Waffle\Commons\Contracts\Security\Attribute\PublicAccess;
use Waffle\Core\BaseController;

#[Route(path: '/', name: 'notes_')]
final class NoteController extends BaseController
{
    #[Route(path: 'notes/ping', methods: [Routing::METHOD_GET], name: 'ping')]
    #[PublicAccess]
    public function ping(): ResponseInterface
    {
        return $this->jsonResponse(data: ['pong' => true]);
    }
}
```

```bash
curl -sk https://localhost/notes/ping
```

**Expected result:**

```json
{"pong":true}
```

## 4. Give the notes a table

Drop a migration into `migrations/` — the filename is the version key, applied in lexicographic order:

```sql
-- migrations/Version2026080102_CreateNotesTable.sql
CREATE TABLE IF NOT EXISTS notes (
    id VARCHAR(36) PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    body TEXT NOT NULL,
    author VARCHAR(64) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Run the migrations from inside the container:

```bash
docker compose exec php php bin/waffle db:migrate
```

**Expected result:** each pending version is printed as it is applied (the skeleton ships a `users` migration, so a fresh database applies two), ending with:

```
Done — 2 migration(s) applied.
```

Run it again — already-applied versions are recorded in `waffle_migrations` and skipped: `Database is already up to date — nothing to apply.` A second file, `Version2026080102_CreateNotesTable.down.sql`, would let `db:rollback` undo this one: see [How-To: Run Database Migrations](../how-to/database-migrations.md).

## 5. Shape the input: a DTO that validates itself

Waffle has no validation framework. Validation is **domain logic that lives on the value**, written as PHP 8.5 **property hooks**. Create `src/Dto/NoteInput.php`:

```php
<?php

declare(strict_types=1);

namespace App\Dto;

use Waffle\Commons\Contracts\Attribute\Dto;
use Waffle\Commons\Utils\Assert;
use Waffle\Commons\Utils\Exception\ValidationException;

#[Dto]
final class NoteInput
{
    // Full `set` hook: a bespoke rule, with a `field` key for the RFC 7807 payload.
    // (`private(set)` keeps the DTO externally immutable — a `set` hook cannot
    // live on a `readonly` property, so asymmetric visibility does both jobs.)
    public private(set) string $title {
        set(string $value) {
            $clean = mb_trim($value);

            if ($clean === '' || mb_strlen($clean) > 120) {
                throw new ValidationException(
                    message: 'Field "title" must be a non-empty string of at most 120 characters.',
                    field: 'title',
                );
            }

            $this->title = $clean;
        }
    }

    // Short hook: `Assert` validates AND returns the cleansed value in one line.
    public private(set) string $body {
        set => Assert::length(Assert::notEmpty($value), 1, 2000);
    }

    public function __construct(string $title, string $body)
    {
        $this->title = $title;
        $this->body = $body;
    }
}
```

When a controller parameter is type-hinted with a `#[Dto]` class, the argument resolver decodes the JSON body, maps keys to constructor parameters by name, and instantiates it — the hooks fire **before your action runs**. Invalid input never reaches you.

## 6. The write endpoint — and your first 403

Add the `create` action to `NoteController`. Write it *complete* — DTO input, identity lookup, pooled INSERT — but attach **no security attribute yet**:

```php
use App\Dto\NoteInput;
use Psr\Http\Message\ServerRequestInterface;
use Waffle\Commons\Contracts\Auth\Constant as AuthConstant;
use Waffle\Commons\Contracts\Auth\UserIdentityInterface;
use Waffle\Commons\Contracts\Data\Connection\RelationalConnectionPoolInterface;

    #[Route(path: 'notes', methods: [Routing::METHOD_POST], name: 'create')]
    public function create(
        NoteInput $input,
        ServerRequestInterface $request,
        RelationalConnectionPoolInterface $pool,
    ): ResponseInterface {
        $identity = $request->getAttribute(AuthConstant::REQUEST_ATTRIBUTE);
        $author = $identity instanceof UserIdentityInterface ? $identity->subject : 'anonymous';

        $id = bin2hex(random_bytes(18)); // 36 hex characters: they fit the VARCHAR(36) key

        // The TransactionIsolationMiddleware has already pinned ONE pooled
        // connection and opened a transaction for this write request; acquire()
        // returns that same lease, so this INSERT commits on normal return and
        // rolls back on any uncaught exception.
        $statement = $pool->acquire()->pdo()->prepare(
            'INSERT INTO notes (id, title, body, author) VALUES (?, ?, ?, ?)',
        );
        $statement->execute([$id, $input->title, $input->body, $author]);

        return $this->jsonResponse(data: ['id' => $id, 'title' => $input->title, 'author' => $author], status: 201);
    }
```

Now try it:

```bash
curl -sk -X POST https://localhost/notes \
  -H 'Content-Type: application/json' \
  -d '{"title":"First note","body":"Hello, Waffle."}'
```

**Expected result: HTTP `403`.** An RFC 7807 body whose detail (visible in dev; masked in production) reads:

```
Security Policy Violation: App\Controller\NoteController::create declares no #[Voter]
and is not marked #[PublicAccess]. Add a Voter or explicitly opt out with #[PublicAccess].
```

This is **fail-closed ABAC**: an action with no explicit policy is a missing decision, and a missing decision is a *deny*. Forgetting security cannot silently publish an endpoint.

## 7. Authenticate the caller

A voter decides *who* may write notes — so first the request needs a *who*. The skeleton wires the Universal Authentication Bridge (RFC-021), which verifies JWT Bearer tokens. Its secret, `WAFFLE_AUTH_SECRET`, was generated into your `.env` when you created the project, and each use of it gets a key of its own, derived from it.

In a real application an identity provider issues the tokens. So that this lesson needs none, the skeleton ships a demonstration issuer (`src/Controller/AuthDemoController.php`), which answers only in the `dev` and `test` environments. Ask it for one:

```bash
TOKEN=$(curl -sk -X POST https://localhost/auth/demo-token | jq -r .token)
echo "$TOKEN"
```

**Expected result:** a three-part `eyJ…` JWT, for the subject `demo-user` with the role `ROLE_DEMO`. It expires after 5 minutes — re-run the command whenever a later step suddenly answers `401`.

## 8. The voter: who may write notes

Create `src/Security/NoteAuthorVoter.php`. A voter receives the request-scoped security context (`$ctx` — the verified identity, or `null` when anonymous) and the subject under decision, and returns a plain boolean:

```php
<?php

declare(strict_types=1);

namespace App\Security;

use Waffle\Commons\Contracts\Auth\SecurityContextInterface;
use Waffle\Commons\Contracts\Security\VoterInterface;

final class NoteAuthorVoter implements VoterInterface
{
    #[\Override]
    public function decide(SecurityContextInterface $ctx, ?object $subject = null): bool
    {
        // Anonymous callers have no identity, so `?->` makes this deny-by-default.
        return in_array('ROLE_DEMO', $ctx->getIdentity()?->roles ?? [], strict: true);
    }
}
```

Attach it to the action:

```php
use App\Security\NoteAuthorVoter;
use Waffle\Commons\Contracts\Security\Attribute\Voter;

    #[Route(path: 'notes', methods: [Routing::METHOD_POST], name: 'create')]
    #[Voter(name: NoteAuthorVoter::class)]
    public function create(/* … unchanged … */)
```

Try anonymously, then authenticated:

```bash
# Anonymous → the voter sees no identity → 403
curl -sk -X POST https://localhost/notes \
  -H 'Content-Type: application/json' \
  -d '{"title":"First note","body":"Hello, Waffle."}'

# Authenticated → ROLE_DEMO passes the voter → 201
curl -sk -X POST https://localhost/notes \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"title":"First note","body":"Hello, Waffle."}'
```

**Expected results:** `403` for the first call; for the second, something like:

```json
{"id":"6f1f0c4bcadb54f3f0f6e9c2d94b1a7e00aa","title":"First note","author":"demo-user"}
```

And the row really is in PostgreSQL, written inside the middleware's transaction:

```bash
docker compose exec waffle-postgres psql -U waffle -d waffle \
  -c 'SELECT title, author FROM notes;'
```

While you are here, watch the property hooks earn their keep — an invalid title never reaches your action:

```bash
curl -sk -X POST https://localhost/notes \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"title":"   ","body":"Hello."}'
```

**Expected result:** an RFC 7807 `422 Unprocessable Content` whose detail is your hook's message — thrown by the DTO, rendered by the error handler.

## 9. CSRF: prove the request came from your client

A script that sends its own `Authorization` header is safe from cross-site requests: no browser adds that header by itself. A session cookie is another matter. The browser attaches it to every request for your site, whichever page started it. An endpoint that a browser session will reach needs proof that the request came from your own pages. Mark it CSRF-protected:

```php
use Waffle\Commons\Contracts\Security\Csrf\Attribute\RequiresCsrfToken;

    #[Route(path: 'notes', methods: [Routing::METHOD_POST], name: 'create')]
    #[Voter(name: NoteAuthorVoter::class)]
    #[RequiresCsrfToken(id: 'form:notes')]
    public function create(/* … unchanged … */)
```

Re-run the authenticated `curl` from step 8. **Expected result: `403`** — the CSRF middleware runs before the voter and rejects the missing token.

Waffle's CSRF is a **stateless signed double-submit**: the token is an HMAC over a nonce, an expiry, the logical id (`form:notes`), and a *binding principal* — `auth:<subject>` when authenticated, else `anon:<WAFFLE_SID>`. Nothing is stored server-side; the same manager that issued the token can verify it from the request alone. Add an issuing action to `NoteController`:

```php
use RuntimeException;
use Waffle\Commons\Contracts\Security\Csrf\CsrfTokenManagerInterface;
use Waffle\Commons\Security\Csrf\CsrfBindingResolver;

    #[Route(path: 'csrf/notes', methods: [Routing::METHOD_GET], name: 'csrf')]
    #[PublicAccess]
    public function csrf(ServerRequestInterface $request, CsrfTokenManagerInterface $tokens): ResponseInterface
    {
        // The token is HMAC-bound to the CALLER. Fetch it with the same
        // credentials you will POST with, or the binding will not match.
        $binding = CsrfBindingResolver::resolve($request)
            ?? throw new RuntimeException('No CSRF binding: is AnonymousSessionMiddleware in the stack?');

        return $this->jsonResponse(data: ['csrf' => $tokens->issue('form:notes', $binding)->getValue()]);
    }
```

Complete the ceremony — token fetched *as* `demo-user`, spent *as* `demo-user`:

```bash
CSRF=$(curl -sk https://localhost/csrf/notes -H "Authorization: Bearer $TOKEN" | jq -r .csrf)

curl -sk -X POST https://localhost/notes \
  -H "Authorization: Bearer $TOKEN" \
  -H "X-CSRF-Token: $CSRF" \
  -H 'Content-Type: application/json' \
  -d '{"title":"Second note","body":"Now with CSRF."}'
```

**Expected result:** `201` and a new note. Now prove the binding: replay the same `X-CSRF-Token` **without** the `Authorization` header. **Expected result: `403`** — a token minted for `auth:demo-user` does not verify for an anonymous (`anon:<sid>`) request. A token stolen from one visitor is useless in another's session, and you just watched why.

## 10. Read it back

Finish the loop with a read endpoint. CSRF does not apply to safe methods, and reads are not wrapped in the write transaction: same pool, no pinning. The `{id}` of the path goes to the parameter of the same name:

```php
    #[Route(path: 'notes/{id}', methods: [Routing::METHOD_GET], name: 'show')]
    #[Voter(name: NoteAuthorVoter::class)]
    public function show(string $id, RelationalConnectionPoolInterface $pool): ResponseInterface
    {
        $statement = $pool->acquire()->pdo()->prepare(
            'SELECT id, title, body, author FROM notes WHERE id = ?',
        );
        $statement->execute([$id]);
        $note = $statement->fetch(\PDO::FETCH_ASSOC);

        if (!is_array($note)) {
            return $this->jsonResponse(data: ['error' => 'Note not found.'], status: 404);
        }

        return $this->jsonResponse(data: $note);
    }
```

```bash
curl -sk "https://localhost/notes/<id-from-step-9>" -H "Authorization: Bearer $TOKEN"
```

**Expected result:** the stored note as JSON — and a `403` if you drop the Bearer header, because the voter guards reads too.

## What you built

| Layer | Attribute / mechanism | What you observed |
| :--- | :--- | :--- |
| Fail-closed ABAC | *(no attribute)* → `#[Voter]` / `#[PublicAccess]` | `403` until a policy existed; voter denies anonymous callers |
| Authentication | JWT Bearer via the RFC-021 bridge | `sub`/`roles` claims became the voter's `$ctx` identity |
| CSRF | `#[RequiresCsrfToken(id: 'form:notes')]` | stateless HMAC token, cryptographically bound to the caller |
| Validation | `#[Dto]` + property hooks | RFC 7807 `422` before your action ran |
| Persistence | `RelationalConnectionPoolInterface` + `TransactionIsolationMiddleware` | pooled INSERT inside one failsafe transaction |

## Where to go next

- Ownership rules (IDOR defence) and the two authorization layers: [How-To: Secure a Controller](../how-to/secure-a-controller.md)
- Real identity providers (OAuth2/OIDC, gateway assertions, API keys): [How-To: Authenticate Requests](../how-to/authentication.md)
- Why the CSRF design is stateless: [Explanation: CSRF Signed Double-Submit](../explanation/security-csrf-double-submit.md)
- Pool sizing, heal-on-lease, reset semantics: [Explanation: Memory-Resident Connection Pooling](../explanation/connection-pooling.md)
- Keep going with the next lesson: [First Steps with Async Work and Telemetry](first-async-and-telemetry.md)

> *Verified for Waffle Framework 0.1.0-beta6 running on PHP 8.5.6+.*
