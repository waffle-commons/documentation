# How to Register and Verify Passkeys (WebAuthn)

The `waffle-commons/auth` component ships a WebAuthn / passkey scheme (AUTH-01, RFC-021): your users enrol a FaceID / TouchID / Windows Hello passkey or a YubiKey, then log in with it. The cryptography lives behind one audited adapter (`WebAuthnLibAdapter`, the sole importer of `web-auth/webauthn-lib`); your application supplies **three stores** — one for enrolled credentials, one for pending login challenges, one for pending registrations — and the framework stays stateless across FrankenPHP worker requests.

This recipe walks the two ceremonies end to end. For the full API, see the [WebAuthn reference](../reference/webauthn.md); for the design rationale, [WebAuthn & Passkeys](../explanation/webauthn-passkeys.md).

## 1. Build the verifier (the relying-party config)

The adapter is configured once with your relying party and reused read-only across requests. Wire it in your container / `bin` bootstrap:

```php
use Waffle\Commons\Auth\WebAuthn\WebAuthnLibAdapter;
use Waffle\Commons\Contracts\Auth\WebAuthn\WebAuthnVerifierInterface;

$verifier = new WebAuthnLibAdapter(
    relyingPartyId:   'example.com',              // the effective domain (no scheme, no port)
    relyingPartyName: 'Example App',              // shown by the authenticator UI
    allowedOrigins:   ['https://example.com'],    // exact client origins you accept
    userVerification: 'preferred',                // 'preferred' (default) | 'required'
);
$container->set(WebAuthnVerifierInterface::class, $verifier);
```

Set `userVerification: 'required'` for **passwordless** logins — the library then rejects any response whose authenticator did not verify the user (biometric / PIN). The value is validated at construction: an unsupported string throws `WebAuthnException` immediately (fail-closed), so a misconfigured relying party never boots into a weakened state. `'discouraged'` is intentionally not accepted.

> The relying-party id and origins are security-critical: they bind every passkey to your domain. A mismatch between `relyingPartyId`, `allowedOrigins`, and the URL the browser actually loads makes every ceremony fail. Run both ceremonies in a top-level page: a ceremony in an iframe that is not same-origin with the page around it is refused (*since `0.1.0-beta8`*).

## 2. Implement the app-provided stores

The framework owns the crypto; **you** own the state. Implement these interfaces against storage every worker
shares (database, Redis, …), never worker memory:

```php
use Waffle\Commons\Contracts\Auth\WebAuthn\SignCountCompareAndSetInterface;
use Waffle\Commons\Contracts\Auth\WebAuthn\WebAuthnChallengeStoreInterface;
use Waffle\Commons\Contracts\Auth\WebAuthn\WebAuthnRegistrationStoreInterface;
use Waffle\Commons\Contracts\Auth\WebAuthn\AssertionOptionsInterface;
use Waffle\Commons\Contracts\Auth\WebAuthn\CredentialRepositoryInterface;
use Waffle\Commons\Contracts\Auth\WebAuthn\RegisteredCredentialInterface;
use Waffle\Commons\Contracts\Auth\WebAuthn\RegistrationOptionsInterface;

// Enrolled passkeys — the ONLY persistent state of the surface.
final class PdoCredentialRepository implements CredentialRepositoryInterface, SignCountCompareAndSetInterface
{
    #[\Override]
    public function findByCredentialId(string $credentialId): ?RegisteredCredentialInterface { /* … */ }
    #[\Override]
    public function findByUserHandle(string $userHandle): array { /* list<RegisteredCredentialInterface> */ }
    #[\Override]
    public function save(RegisteredCredentialInterface $credential): void { /* … */ }
    #[\Override]
    public function updateSignCount(string $credentialId, int $signCount): void { /* never move the counter back */ }

    // UPDATE credentials SET sign_count = :new WHERE id = :id AND sign_count = :expected — one statement.
    #[\Override]
    public function compareAndSetSignCount(string $credentialId, int $expectedSignCount, int $signCount): bool { /* … */ }
}

// Pending login options — single-use, never in worker memory.
final class CacheChallengeStore implements WebAuthnChallengeStoreInterface
{
    #[\Override]
    public function take(string $ceremonyId): ?AssertionOptionsInterface { /* fetch + delete, atomically */ }
}

// Pending registration options — the same rules.
final class CacheRegistrationStore implements WebAuthnRegistrationStoreInterface
{
    #[\Override]
    public function take(string $ceremonyId): ?RegistrationOptionsInterface { /* fetch + delete, atomically */ }
}
```

`updateSignCount()` must never store a counter lower than or equal to the stored one, except `0` over `0` (an
authenticator without a counter). Implement `SignCountCompareAndSetInterface` too: `WebAuthnAuthenticator` then
advances the counter atomically and rejects the assertion that loses a race, which a plain write cannot see. Without
it, the authenticator logs a warning at construction. "Fetch + delete" must be one atomic operation (a Redis
`GETDEL`, a `DELETE … RETURNING`), or two workers could both take the same ceremony.

Persist credential fields exactly as received — `credentialId()`, `publicKey()`, `userHandle()`, `signCount()`, and `transports()` are all base64url-safe strings / scalars, so a `RegisteredCredential` round-trips cleanly through a database or cache.

## 3. Register a passkey (attestation ceremony)

Use `WebAuthnCeremony` to bookend enrolment. It excludes the user's already-enrolled passkeys automatically.

```php
use Waffle\Commons\Auth\WebAuthn\WebAuthnCeremony;
use Waffle\Commons\Auth\WebAuthn\WebAuthnUser;

$ceremony = new WebAuthnCeremony(
    $verifier,
    $credentials,
    registrations: $registrationStore,   // WebAuthnRegistrationStoreInterface, for completeRegistration()
    decoySecret: $decoySecret,           // optional; under the key-material rule (openssl rand -hex 32)
);

// --- Route A: GET /webauthn/register/options ---
$user = new WebAuthnUser(
    id:          $opaqueUserHandle,   // stable, opaque, NON-PII surrogate (never an email)
    name:        'ada@example.com',   // machine-facing account name
    displayName: 'Ada Lovelace',      // shown by the authenticator UI
);
$options = $ceremony->startRegistration($user);

// Keep the options server-side against a random ceremony id, then hand the JSON to the browser.
$ceremonyId = bin2hex(random_bytes(16));
$myRegistrationStore->put($ceremonyId, $options);  // your storage, the store's write side
return $this->jsonResponse(data: ['ceremonyId' => $ceremonyId, 'options' => $options->toArray()]);
// Browser: navigator.credentials.create({ publicKey: options }) → returns an attestation response
```

```php
// --- Route B: POST /webauthn/register/verify ---
$ceremonyId = $request->getHeaderLine('X-Wfl-Webauthn-Registration'); // your own header name
$clientResponseJson = (string) $request->getBody();                  // the browser's attestation JSON

$credential = $ceremony->completeRegistration($ceremonyId, $clientResponseJson);
// completeRegistration() takes the options you kept (single use), verifies the attestation
// AND save()s the credential for you. An unknown or expired ceremony, a failed attestation,
// or a credential id already registered throws InvalidWebAuthnRegistrationException (HTTP 400)
// and persists nothing.
```

The options carry the challenge the verifier binds the attestation to, and the user handle the credential will
belong to, so they never round-trip through the client: `completeRegistration()` replays them by id. Never send the
registration ceremony id in `X-Wfl-Webauthn-Ceremony`: the authentication bridge runs before routing and takes every
request carrying that header as a login, so the finish request would never reach your controller. The adapter advertises ES256 and RS256 and requests `none` attestation, so platform authenticators (FaceID/TouchID/Windows Hello) and roaming keys (YubiKeys) all enrol without an attestation-metadata service.

## 4. Log in with a passkey (assertion ceremony)

Issue login options, then let the inbound authenticator verify the assertion.

```php
// --- Route C: GET /webauthn/login/options ---
$options = $ceremony->startAuthentication($userHandle); // scoped to the user's passkeys; empty handle ⇒ discoverable login
$ceremonyId = bin2hex(random_bytes(16));
$myChallengeStore->put($ceremonyId, $options);
return $this->jsonResponse(data: ['ceremonyId' => $ceremonyId, 'options' => $options->toArray()]);
// Browser: navigator.credentials.get({ publicKey: options }) → returns an assertion response
```

The browser then POSTs the assertion response **with the `X-Wfl-Webauthn-Ceremony` header** naming the pending ceremony. Register `WebAuthnAuthenticator` in the bridge and the verification is automatic:

```php
use Waffle\Commons\Auth\AuthenticationBridge;
use Waffle\Commons\Auth\Middleware\AuthenticationMiddleware;
use Waffle\Commons\Auth\WebAuthn\WebAuthnAuthenticator;

$bridge = new AuthenticationBridge($context, [
    new WebAuthnAuthenticator($verifier, $challengeStore, $credentials, $logger), // X-Wfl-Webauthn-Ceremony
    // … your other schemes (JWT, assertions, API key) — first match wins
]);
$stack->add(middleware: new AuthenticationMiddleware($bridge));
```

`WebAuthnAuthenticator::supports()` matches on the `X-Wfl-Webauthn-Ceremony` header (`WebAuthnAuthenticator::CEREMONY_HEADER`, which is `Waffle\Commons\Contracts\Auth\Constant::WEBAUTHN_CEREMONY_HEADER`). On a valid assertion it advances the stored signature counter (clone detection, by compare-and-set when the repository offers it) and produces a `UserIdentity` keyed on the credential's user handle — readable downstream exactly like any other authenticated identity (see [How to Authenticate Requests](authentication.md) §3).

## 5. What fail-closed looks like

| Situation | Result |
|---|---|
| Unsupported `userVerification` value | `WebAuthnException` at **construction** (the adapter never builds) |
| Bad challenge / origin / signature, a cross-origin iframe, or unsupported attestation format on registration | `InvalidWebAuthnRegistrationException` → **400**; credential never enrolled |
| Unknown, consumed or expired registration ceremony; credential id already registered | `InvalidWebAuthnRegistrationException` → **400** |
| The counter changed during verification (compare-and-set lost) | `InvalidWebAuthnAssertionException` → **401** |
| A decoy secret that fails the key-material rule | `MissingAuthSecretException` at **construction** |
| Bad challenge / origin / signature, a cross-origin iframe, unknown credential, or non-monotonic counter on login | `InvalidWebAuthnAssertionException` → **401** (also an `AuthenticationExceptionInterface`) |
| Malformed assertion body / missing credential id | `InvalidWebAuthnAssertionException` → **401** |
| Corrupt stored base64url credential field | `WebAuthnException` |

Every one of these is an `AuthExceptionInterface`, so a single `catch (AuthExceptionInterface)` covers passkey failures alongside JWT, HMAC, and OAuth — and the error-handler renders the status carried in the exception code. There is no fallback to the next scheme and never a silent anonymous downgrade.

## 6. Try it in the skeleton

The skeleton ships the ceremonies as a demo: `App\Controller\WebAuthnRegistrationController` registers a passkey,
`App\Controller\WebAuthnController` starts a login. Each keeps its options server-side against an opaque, single-use
`ceremony_id`:

| Route | Request | Response |
|---|---|---|
| `POST /webauthn/register-start` | — | `{"ceremony_id", "user_handle", "challenge", "publicKey", "note"}`: pass `publicKey` to `navigator.credentials.create()` |
| `POST /webauthn/register-finish` | the attestation JSON, with `X-Wfl-Webauthn-Registration: <ceremony_id>` | `201 {"credential_id", "user_handle"}` |
| `POST /webauthn/assert-start` | — | `{"ceremony_id", "challenge", "publicKey", "note"}`: pass `publicKey` to `navigator.credentials.get()` |
| any route | the assertion JSON, with `X-Wfl-Webauthn-Ceremony: <ceremony_id>` | the request runs authenticated as the passkey's user handle |

**Who may register is a setting**, `waffle.auth.webauthn.registration`, because a public registration route lets anyone
create accounts and fill your store:

| Value | Who registers | For whom | Default in |
|---|---|---|---|
| `open` | anyone | a new random user handle; the credential lives for one day | `dev`, `test` |
| `authenticated` | a signed-in account (`401` without one) | the account itself: its verified subject is the user handle, and only it can finish the registration it started | — |
| `disabled` | nobody: the two routes do not exist | — | every other environment |

So a production deployment registers nobody until you choose. Set `authenticated` when your users add a passkey to
an account they already have; for an application whose first sign-up is a passkey, write your own registration, with
the invitation, e-mail proof or rate limit your accounts need. Any other value refuses the boot.

Its stores live in Redis when `waffle.cache.adapter` is `redis` (atomic commands, under
`waffle.auth.webauthn.redis_prefix`), with a compare-and-set counter. With the `file` adapter they fall back to the
PSR-16 cache; with `array`, which is emptied at the end of each request, to a `file` cache of their own under
`var/cache/passkeys`. `dev` and `test` accept both with a warning; **any other environment refuses to boot with
passkeys on a non-Redis cache**. An application without passkeys sets `waffle.auth.webauthn.enabled: false`: no ceremony route,
store or authenticator is wired, and production boots on any cache adapter. See
[Configuration Keys](../reference/configuration-keys.md#universal-authentication-bridge--rfc-021).

## See also

- [Explanation: WebAuthn & Passkeys](../explanation/webauthn-passkeys.md)
- [Reference: WebAuthn / passkeys](../reference/webauthn.md)
- [How to Authenticate Requests with the Universal Authentication Bridge](authentication.md) — the inbound bridge WebAuthn plugs into
- [How to Secure a Controller](secure-a-controller.md) — authorization (ABAC voters) after authentication

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.13+.*
