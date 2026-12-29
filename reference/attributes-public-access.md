# `#[PublicAccess]` — Attribute Reference

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *On methods only, since `0.1.0-beta6` (SEC-05)*
> **Diátaxis quadrant:** Reference
> **Component:** `waffle-commons/contracts`
> **Namespace:** `Waffle\Commons\Contracts\Security\Attribute`

Explicit opt-out from the fail-closed ABAC default. A controller action to which no `#[Voter]` applies is denied with HTTP 403 unless its **method** carries `#[PublicAccess]`.

## Signature

```php
namespace Waffle\Commons\Contracts\Security\Attribute;

#[Attribute(Attribute::TARGET_METHOD)]
final readonly class PublicAccess {}
```

- **Target:** `TARGET_METHOD` only, since `0.1.0-beta6` (SEC-05). On a class it does nothing: the framework never reads it there, and its actions still answer 403. A static analyser reports the placement (`invalid-attribute-target` in Mago). A class-wide opt-out would also open every method added later, by someone who never looked at the class.
- **Repeatable:** No.
- **Constructor parameters:** None. The attribute is a tag, not a configuration carrier.

## Resolution semantics

`Waffle\Commons\Security\Container\SecureContainer::analyze($controller, $method, $request)` consults `#[PublicAccess]` only when no `#[Voter]` applies to the action. The check order is:

1. Does the **class** or the **method** carry any `#[Voter]`? → Run all of them; `#[PublicAccess]` is ignored.
2. Has the **method** `#[PublicAccess]`? → Permit.
3. Otherwise → Deny with a `SecurityException` of code 403.

The implication: **a `#[Voter]` always wins.** An action cannot opt out of a voter its class declares: with `#[Voter(MemberVoter::class)]` on the controller, a method marked `#[PublicAccess]` still needs that voter's approval. Put a public action in a controller without a class-level voter.

## Examples

### Public health probe (method-level)

```php
use Waffle\Commons\Contracts\Security\Attribute\PublicAccess;
use Waffle\Commons\Contracts\Routing\Attribute\Route;

#[Route(path: '/', name: 'app')]
final class HealthController
{
    #[Route(path: '/health', name: 'health')]
    #[PublicAccess]
    public function ping(): Response { /* ... */ }
}
```

### One public action and one protected action

```php
use Waffle\Commons\Contracts\Routing\Attribute\Route;
use Waffle\Commons\Contracts\Security\Attribute\PublicAccess;
use Waffle\Commons\Contracts\Security\Attribute\Voter;
use App\Security\Voter\AdminOnly;

#[Route(path: '/', name: 'app')]
final class StatusController
{
    #[Route(path: '/status', name: 'status.public')]
    #[PublicAccess]
    public function summary(): Response { /* ... */ }

    #[Route(path: '/status/internal', name: 'status.internal')]
    #[Voter(AdminOnly::class)]
    public function detailed(): Response { /* ... */ }
}
```

Each action states its own rule: `summary()` is public, `detailed()` asks its voter, and a third method without either attribute would answer 403.

## Common mistakes

| Pattern | Result | Why |
| :--- | :--- | :--- |
| Mixed `#[PublicAccess]` *and* `#[Voter]` on the same method. | Voter runs; `#[PublicAccess]` ignored. | A voter declares intent to enforce; `#[PublicAccess]` only applies when there is no policy. |
| `#[PublicAccess]` on the class. | HTTP 403 on every action without its own attribute. | The attribute is read on methods only. |
| `#[Voter]` on the class, `#[PublicAccess]` on one method. | The voter runs for that method too. | A class-level voter applies to every action of the class. |
| Omitting both `#[Voter]` and `#[PublicAccess]`. | HTTP 403 at runtime. | Fail-closed default — see [Fail-Closed ABAC](../explanation/security-fail-closed-abac.md). |

## Related documents

- [Explanation: Fail-Closed ABAC](../explanation/security-fail-closed-abac.md)
- [Reference: `waffle-commons/security`](./security.md)
