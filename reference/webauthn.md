# WebAuthn / Passkeys Reference (`waffle-commons/auth`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *The WebAuthn / passkey surface (AUTH-01 / AXE6) under RFC-021; an atomic signature counter, server-held registration options, a decoy for unknown handles.*
> **Requires:** PHP 8.5.14+, `ext-openssl`, `web-auth/webauthn-lib ^5.3.18`, `symfony/serializer ^8.1.15` (not 8.2.0 or 8.2.1), `symfony/uid ^8.1`. Depends only on `waffle-commons/contracts`.

The WebAuthn surface is the passkey scheme of the Universal Authentication Bridge. The cryptographic core sits behind a single contract (`Waffle\Commons\Contracts\Auth\WebAuthn\WebAuthnVerifierInterface`) and one concrete adapter (`Waffle\Commons\Auth\WebAuthn\WebAuthnLibAdapter`) — the **only** class that imports `web-auth/webauthn-lib`. Everything else (the ceremony service, the inbound authenticator, the option/credential DTOs) speaks the contract. The component is stateless across FrankenPHP worker requests; the only stateful pieces — the challenge store and the credential repository — are interfaces the integrating app provides.

For the architectural reasoning (why one wrapper, the stateless split, configurable UV, fail-closed), see [Explanation: WebAuthn & Passkeys](../explanation/webauthn-passkeys.md).

## Contracts (`Waffle\Commons\Contracts\Auth\WebAuthn`)

| Contract | Surface |
|---|---|
| `WebAuthnVerifierInterface` | `createRegistrationOptions(WebAuthnUserInterface $user, list<RegisteredCredentialInterface> $existing = []): RegistrationOptionsInterface` · `verifyRegistration(RegistrationOptionsInterface $options, string $clientResponseJson): RegisteredCredentialInterface` · `createAssertionOptions(list<RegisteredCredentialInterface> $allowed = []): AssertionOptionsInterface` · `verifyAssertion(AssertionOptionsInterface $options, string $clientResponseJson, RegisteredCredentialInterface $credential): int` |
| `RegistrationOptionsInterface` | `challenge(): string` (base64url) · `toArray(): array<string, mixed>` · `toJson(): string` |
| `AssertionOptionsInterface` | `challenge(): string` (base64url) · `toArray(): array<string, mixed>` · `toJson(): string` |
| `RegisteredCredentialInterface` | `credentialId(): string` · `publicKey(): string` (COSE, base64url) · `userHandle(): string` · `signCount(): int` · `transports(): list<string>` |
| `WebAuthnUserInterface` | `id(): string` (opaque, stable, non-PII handle) · `name(): string` · `displayName(): string` |
| `CredentialRepositoryInterface` | `findByCredentialId(string $credentialId): ?RegisteredCredentialInterface` · `findByUserHandle(string $userHandle): list<RegisteredCredentialInterface>` · `save(RegisteredCredentialInterface $credential): void` · `updateSignCount(string $credentialId, int $signCount): void` |

`RegistrationOptionsInterface` and `AssertionOptionsInterface` map to the WebAuthn `PublicKeyCredentialCreationOptions` / `PublicKeyCredentialRequestOptions`; `RegisteredCredentialInterface` maps to a `PublicKeyCredentialSource`; `WebAuthnUserInterface` maps to a `PublicKeyCredentialUserEntity`. `CredentialRepositoryInterface` is the persistence boundary — **the only stateful part of the contract surface**, implemented by the app and injected into the ceremony and authenticator; it lives in application storage (database, Redis, …), never in worker memory.

### The sign-count contract

`updateSignCount(string $credentialId, int $signCount): void` advances the stored signature counter after a verified
assertion, and is a no-op for an unknown credential id. The counter only moves forward: an implementation must never
store a `$signCount` lower than or equal to the value already stored, with one exception. An authenticator without a
counter reports `0` on every assertion; while the stored value is also `0`, the verifier skips the monotonic check and
passes `0`, which leaves the stored `0` in place. A `0` over a non-zero stored value is never valid.

A read-then-write cannot hold that rule when two assertions for the same credential run concurrently, as a cloned
authenticator would. A repository that can offer an atomic compare-and-set implements auth's
`Waffle\Commons\Contracts\Auth\WebAuthn\SignCountCompareAndSetInterface` as well, and `WebAuthnAuthenticator` uses it
instead of `updateSignCount()` ([below](#inbound-authenticator--wafflecommonsauthwebauthnwebauthnauthenticator)).

## Cryptographic core — `Waffle\Commons\Auth\WebAuthn\WebAuthnLibAdapter`

`final readonly` class (readonly since `0.1.0-beta8`) implementing `WebAuthnVerifierInterface`, and the sole importer of `web-auth/webauthn-lib`.

```php
public function __construct(
    string $relyingPartyId,                 // effective domain, e.g. 'example.com'
    string $relyingPartyName,               // human-facing RP name (authenticator UI)
    array $allowedOrigins,                  // list<string>, e.g. ['https://example.com']
    string $userVerification = 'preferred', // 'preferred' (default) | 'required'
);

public function createRegistrationOptions(WebAuthnUserInterface $user, array $existing = []): RegistrationOptionsInterface;
public function verifyRegistration(RegistrationOptionsInterface $options, string $clientResponseJson): RegisteredCredentialInterface;
public function createAssertionOptions(array $allowed = []): AssertionOptionsInterface;
public function verifyAssertion(AssertionOptionsInterface $options, string $clientResponseJson, RegisteredCredentialInterface $credential): int;
```

- **Stateless construction.** The library serializer and both ceremony validators (`AuthenticatorAttestationResponseValidator`, `AuthenticatorAssertionResponseValidator`) are built once in the constructor from the relying-party config and reused read-only across requests (FrankenPHP worker rule). The component passes the `igor-php` audit with zero state findings.
- **Algorithms.** Registration advertises **ES256** (COSE `-7`, ECDSA P-256/SHA-256 — mandatory-to-implement) and **RS256** (COSE `-257`).
- **Attestation.** Conveyance is requested as `none`; the support manager registers `NoneAttestationStatementSupport`. The relying party does not collect device-identifying attestation.
- **User verification.** Accepts only `'preferred'` or `'required'` (the `AuthenticatorSelectionCriteria` constants). The value is **validated at construction** — an unsupported value throws `WebAuthnException` (fail-closed, never a silent widening of UV). The requirement is carried on **both** ceremonies: the registration `authenticatorSelection` and the assertion options, so the library's `CheckUserVerification` step can reject a UV-less response at enrolment *or* login.
- **Cross-origin iframes** (*since `0.1.0-beta8`*). A ceremony whose client data reports an iframe that is not same-origin with its ancestors (`crossOrigin` set to true, or a `topOrigin`) is refused before the library's checks run: `verifyRegistration()` throws `InvalidWebAuthnRegistrationException` and `verifyAssertion()` throws `InvalidWebAuthnAssertionException`. The relying party expects no framed ceremony and configures no top-origin validator (Web Authentication Level 3, §7.1 steps 10–11, §7.2 steps 13–14).
- **Exclude / allow lists.** `createRegistrationOptions()` builds `excludeCredentials` from `$existing` (prevents double-registration on one authenticator); `createAssertionOptions()` builds `allowCredentials` from `$allowed` (an empty list enables a usernameless/discoverable login).
- **Skipped Level 3 check.** The backup flags (backup eligibility, backup state) are not modelled in 1.0: `RegisteredCredentialInterface` does not carry them and `CredentialRepositoryInterface` does not store them, so verification skips the WebAuthn Level 3 check that a credential's backup eligibility is unchanged. See `contracts/BC-POLICY.md`.
- **Counter return.** `verifyAssertion()` returns the new signature counter (`int`) the caller persists (see [the sign-count contract](#the-sign-count-contract)); a non-monotonic counter is rejected by the library as a cloned authenticator.
- **base64url discipline.** Every binary field is carried as base64url (via utils' [`Base64Url`](utils.md#base64url--unpadded-base64url)); a stored field that does not strict-decode raises `WebAuthnException`.

`createRegistrationOptions()` / `createAssertionOptions()` wrap any server-side build/serialize failure as `WebAuthnException`. `verifyRegistration()` wraps any verification failure as `InvalidWebAuthnRegistrationException` (the credential is never enrolled); `verifyAssertion()` wraps any failure as `InvalidWebAuthnAssertionException`.

## Registration ceremony — `Waffle\Commons\Auth\WebAuthn\WebAuthnCeremony`

`final readonly` service that bookends the **enrolment** ceremony, separate from the inbound authenticator.

```php
/**
 * @throws MissingAuthSecretException A decoy secret that fails the key-material rule (fail-closed boot).
 */
public function __construct(
    private WebAuthnVerifierInterface $verifier,
    private CredentialRepositoryInterface $credentials,
    private ?WebAuthnRegistrationStoreInterface $registrations = null,
    #[\SensitiveParameter]
    private ?string $decoySecret = null,
);

public function startRegistration(WebAuthnUserInterface $user): RegistrationOptionsInterface;              // excludes the user's already-enrolled credentials
public function completeRegistration(string $ceremonyId, string $clientResponseJson): RegisteredCredentialInterface; // replays the server-held options, verifies, then save()s
#[\Deprecated(message: 'use completeRegistration()', since: '0.1.0-beta8')]
public function finishRegistration(RegistrationOptionsInterface $options, string $clientResponseJson): RegisteredCredentialInterface; // the caller supplies the options
public function startAuthentication(string $userHandle): AssertionOptionsInterface;                        // login options scoped to the user's passkeys (empty handle ⇒ discoverable login)
```

- `startRegistration()` looks up the user's enrolled passkeys (`findByUserHandle()`) and passes them as the exclude
  list. Persist the returned options server-side against an opaque, random ceremony id.
- `completeRegistration()` (*since `0.1.0-beta8`*) takes the options for `$ceremonyId` from the injected
  `WebAuthnRegistrationStoreInterface` (single use) and verifies the attestation response against them, so the client
  never supplies the options it is verified against. On success it persists the credential through the injected
  repository — the verifier never stores anything. A failed attestation, or a credential id that is already
  registered (to anyone), throws `InvalidWebAuthnRegistrationExceptionInterface` and persists nothing. An empty,
  unknown, consumed or expired id throws `InvalidWebAuthnRegistrationException` (400); no registration store
  configured throws `WebAuthnException` (a wiring fault).
- `finishRegistration()` is deprecated since `0.1.0-beta8` and removed in `1.0.0-RC1`: it does the same against the
  `$options` its caller passes, and nothing can check that the server issued them.
- `startAuthentication()` lists the user's credential ids, so the handle must be an opaque surrogate or come from an
  authenticated context, never a username an anonymous caller types. With `$decoySecret` set, an unknown non-empty
  handle gets one deterministic decoy descriptor (an HMAC-SHA256 of the handle under the secret, cut to 32 bytes,
  never persisted) instead of an empty list. An assertion made with a decoy is refused by the same check as one with
  a wrong signature (see the [authenticator](#inbound-authenticator--wafflecommonsauthwebauthnwebauthnauthenticator)).
  A decoy is always one descriptor with a 32-byte id and the transports `internal` and `hybrid`, so it does not hide
  a user who has several passkeys, or a passkey of another kind: the handle must stay opaque all the same.
  `$decoySecret` follows the [key-material rule](auth.md#the-key-material-rule).

### `Waffle\Commons\Contracts\Auth\WebAuthn\WebAuthnRegistrationStoreInterface`

The registration twin of the [challenge store](#challenge-store--wafflecommonscontractsauthwebauthnwebauthnchallengestoreinterface),
app-provided:

```php
/** The options issued for the pending enrolment ceremony, or null when unknown, already consumed, or expired. */
public function take(string $ceremonyId): ?RegistrationOptionsInterface;
```

An implementation returns the options at most once, the read and the removal being one atomic step, and expires them
no later than the options' own `timeout` (five minutes is a sensible ceiling).

## Inbound authenticator — `Waffle\Commons\Auth\WebAuthn\WebAuthnAuthenticator`

`final readonly` implementation of `Waffle\Commons\Contracts\Auth\AuthenticatorInterface` — the WebAuthn **login** scheme of the bridge, mirroring `JwtAuthenticator`.

```php
public const string CEREMONY_HEADER = Constant::WEBAUTHN_CEREMONY_HEADER; // 'X-Wfl-Webauthn-Ceremony'

public function __construct(
    private WebAuthnVerifierInterface $verifier,
    private WebAuthnChallengeStoreInterface $challenges,
    private CredentialRepositoryInterface $credentials,
    ?LoggerInterface $logger = null,
);

public function supports(ServerRequestInterface $request): bool;                  // presence of CEREMONY_HEADER
public function authenticate(ServerRequestInterface $request): UserIdentityInterface;
```

**Unknown credentials** (*since `0.1.0-beta8`*). An assertion whose credential id is not registered goes through the
same checks as an enrolled ES256 passkey, against a key nobody uses, and is then refused (401) whatever they answer:
neither the time nor the step of the refusal says that the id is unknown. The user handle the client asserts is compared
last, once the signature holds, so asserting another one says nothing either. An RS256 passkey is verified by another
algorithm, whose time can differ.

**Atomic counter** (*since `0.1.0-beta8`*). A credential repository that also implements
`Waffle\Commons\Contracts\Auth\WebAuthn\SignCountCompareAndSetInterface` (since `0.1.0-beta8`) has its counter advanced atomically:

```php
interface SignCountCompareAndSetInterface
{
    /** Replace the stored counter with `$signCount` if, and only if, it still equals `$expectedSignCount`. */
    public function compareAndSetSignCount(string $credentialId, int $expectedSignCount, int $signCount): bool;
}
```

Implement it with a single conditional write (`UPDATE … SET sign_count = :new WHERE id = :id AND sign_count =
:expected`, or a Redis script). When it returns `false` — the counter changed during verification, as when two
assertions from a cloned authenticator race — `authenticate()` throws `InvalidWebAuthnAssertionException` (401).
The expected value is the counter of the credential as it was read before verification. A repository without the
interface falls back to `updateSignCount()`, a plain write that cannot see such a race; the optional PSR-3 `$logger`
receives a warning at construction (`… does not implement SignCountCompareAndSetInterface: the signature counter is
a plain write, so concurrent assertions from a cloned authenticator are not detected.`, with the repository class in
its context), once per worker boot, never per request. Production repositories should implement the interface.

- `supports()` is a pure presence check on `X-Wfl-Webauthn-Ceremony` (the header naming the pending login ceremony). This is what lets the bridge's *first-match-wins* chain route a passkey login to this scheme.
- `authenticate()` reads the ceremony id from the header, takes the issued options from the challenge store, narrows the PSR-7 body's `id` field with `is_string()` (the untyped wire boundary), looks up the stored credential, delegates the crypto to `verifyAssertion()`, advances the stored counter (compare-and-set when offered, else `updateSignCount()`), and returns a `Waffle\Commons\Auth\Identity\UserIdentity` keyed on the credential's `userHandle()`.
- **Fail-closed:** a missing/unknown ceremony id, a missing/unknown credential, malformed JSON, a body longer than 64 KiB or nested past sixteen levels (*since `0.1.0-beta8`*), a missing credential id, or any verification failure throws `InvalidWebAuthnAssertionException` (HTTP 401) — which is an `AuthenticationExceptionInterface`, so the bridge renders it as a fail-closed 401 with no scheme fallback.

## Challenge store — `Waffle\Commons\Contracts\Auth\WebAuthn\WebAuthnChallengeStoreInterface`

The stateful, **app-provided** half of the login surface — single-use, never in worker memory. A contract since 0.1.0-beta8; `Waffle\Commons\Auth\WebAuthn\WebAuthnChallengeStoreInterface` remains as an empty extension, deprecated since 0.1.0-beta8, removed in 1.0.0-RC1 — type against the contract.

```php
public function take(string $ceremonyId): ?AssertionOptionsInterface; // single-use; null when unknown/consumed/expired
```

The challenge a login mints is persisted here against an opaque ceremony id (a cache, session, database, …) and replayed when the browser returns its assertion. `take()` consumes it in one atomic step — a second call for the same id MUST return `null`.

## Option DTOs

Both implement their contract and validate the challenge with PHP 8.5 property hooks; `public private(set)` provides write-once immutability (hooked properties cannot be `readonly`).

### `Waffle\Commons\Auth\WebAuthn\RegistrationOptions`

```php
public private(set) string $challenge; // base64url, non-empty (hook-validated)
public private(set) string $json;      // library-serialized creation options, non-empty (hook-validated)

public function __construct(string $challenge, string $json);
public function challenge(): string;
public function toArray(): array;       // array<string, mixed> via OptionsCodec; throws WebAuthnException on corrupt JSON
public function toJson(): string;       // the JSON for navigator.credentials.create()
```

### `Waffle\Commons\Auth\WebAuthn\AssertionOptions`

Identical shape; `toJson()` returns the JSON for `navigator.credentials.get()` and `verifyAssertion()` replays it. An empty challenge or empty JSON throws `\InvalidArgumentException` at construction.

## Value objects

### `Waffle\Commons\Auth\WebAuthn\RegisteredCredential`

`final readonly` implementation of `RegisteredCredentialInterface`. Maps to the library's `CredentialRecord`; every binary field is a base64url string so it is JSON/storage friendly.

```php
/** @param list<string> $transports */
public function __construct(
    string $credentialId,   // base64url
    string $publicKey,      // COSE public key, base64url
    string $userHandle,     // the app's opaque, stable handle (== WebAuthnUserInterface::id())
    int $signCount,
    array $transports = [], // e.g. ['internal', 'usb', 'nfc']
);
```

### `Waffle\Commons\Auth\WebAuthn\WebAuthnUser`

`final readonly` implementation of `WebAuthnUserInterface`.

```php
public function __construct(string $id, string $name, string $displayName);
```

`$id` MUST be a stable, opaque, non-PII surrogate (WebAuthn §4) — never an email. The library caps the handle at 64 bytes; an over-long handle is rejected by the verifier when the options are built.

## Codec & internals

### `Waffle\Commons\Auth\WebAuthn\OptionsCodec`

Typed boundary around the library-serialized options JSON: the single place that narrows the untyped `json_decode()` result back to an `array<string, mixed>` for the option DTOs' `toArray()`.

```php
public static function decode(string $json): array; // array<string, mixed>; throws WebAuthnException when not a decodable object
```

### `Waffle\Commons\Auth\Codec\Base64Url`

Deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`: use utils' `Waffle\Commons\Utils\Codec\Base64Url` ([utils.md](utils.md#base64url--unpadded-base64url)), the one copy the security paths share. Both methods, deprecated too, delegate to it.

```php
public static function encode(string $binary): string;
public static function decode(string $value): ?string; // null on anything encode() would not have written
```

## Exceptions

All sit under the bridge's exception tree, so a `catch (AuthExceptionInterface)` covers passkey failures alongside JWT, HMAC, and OAuth. The HTTP status travels as the exception code.

| Concrete (`Waffle\Commons\Auth\WebAuthn\Exception`) | Contract (`Waffle\Commons\Contracts\Auth\WebAuthn\Exception`) | When |
|---|---|---|
| `WebAuthnException` (`class`, extends `AuthException`) | `WebAuthnExceptionInterface` (extends `AuthExceptionInterface`) | Base passkey failure — unsupported UV value at construction, a server-side build/serialize failure, corrupt stored base64url, or a non-decodable options JSON. |
| `InvalidWebAuthnRegistrationException` (`final`, HTTP **400**) | `InvalidWebAuthnRegistrationExceptionInterface` (extends `WebAuthnExceptionInterface`) | Attestation (registration) verification failed: wrong challenge/origin, a ceremony in a cross-origin iframe, bad signature, or unsupported attestation format; an unknown, consumed or expired registration ceremony; a credential id already registered. The credential is never enrolled. |
| `InvalidWebAuthnAssertionException` (`final`, HTTP **401**) | `InvalidWebAuthnAssertionExceptionInterface` (extends `WebAuthnExceptionInterface` **and** `AuthenticationExceptionInterface`) | Assertion (login) verification failed: wrong challenge/origin, a ceremony in a cross-origin iframe, bad signature, unknown credential, or a non-monotonic signature counter (cloned authenticator). Rendered as a fail-closed 401 by the bridge. |

## Worker-safety contract

The adapter, ceremony service, inbound authenticator, option DTOs, value objects, and codecs are stateless / immutable — the WebAuthn surface adds zero per-request worker state. The only stateful collaborators are the app-provided `CredentialRepositoryInterface`, `WebAuthnChallengeStoreInterface` and `WebAuthnRegistrationStoreInterface`, which live in application storage, never in the worker. The component passes the `igor-php` worker-mode audit with zero findings.

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.14+.*
