# Reference: Auth Component (`waffle-commons/auth`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *One key-material rule for every configured key; Basic hash cost caps*

Universal Authentication Bridge — RFC-021. Contracts live in
`Waffle\Commons\Contracts\Auth`; implementations in `Waffle\Commons\Auth`.

## Contracts (`Waffle\Commons\Contracts\Auth`)

| Contract | Surface |
|---|---|
| `UserIdentityInterface` | `string $subject { get; }` · `?string $email { get; }` · `list<string> $roles { get; }` · `array<string, mixed> $claims { get; }` |
| `SecurityContextInterface` (extends `Service\ResettableInterface`) | `authenticate(UserIdentityInterface $identity, ?string $clientIp = null): void` · `isAuthenticated(): bool` · `getIdentity(): ?UserIdentityInterface` · `getClientIp(): ?string` · `reset(): void` |
| `AuthenticatorInterface` | `supports(ServerRequestInterface $request): bool` · `authenticate(ServerRequestInterface $request): UserIdentityInterface` |
| `AuthenticationBridgeInterface` | `authenticate(ServerRequestInterface $request): ?UserIdentityInterface` |
| `CredentialsProviderInterface` | `supports(RequestInterface $request): bool` · `apply(RequestInterface $request): RequestInterface` |
| `Assertion\UserAssertionInterface` | `$subject`, `$email`, `$roles`, `$tenant`, `$issuedAt`, `$expiresAt`, `$ipHash`, `$payload` (all `{ get; }`) |
| `Assertion\AssertionSignerInterface` | `sign(UserAssertionInterface $assertion): string` · `hashClientIp(string $clientIp): string` |
| `Assertion\AssertionVerifierInterface` | `verify(#[\SensitiveParameter] string $headerValue, string $expectedClientIp): UserAssertionInterface` |
| `Token\TokenValidatorInterface` | `validate(#[\SensitiveParameter] string $token, ?string $expectedNonce = null): UserIdentityInterface` |
| `Token\TokenSetInterface` | `$accessToken`, `$tokenType`, `$idToken`, `$refreshToken`, `$expiresIn`, `$scope`, `$issuedAt` · `isExpired(int $now): bool` (`$now` = Unix seconds from the caller's PSR-20 clock) |
| `Token\KeyResolverInterface` | `resolve(string $algorithm, ?string $keyId = null): string` |
| `Oauth\ProviderMetadataInterface` | `$issuer`, `$authorizationEndpoint`, `$tokenEndpoint`, `$jwksUri`, `$userinfoEndpoint` |
| `Oauth\DiscoveryInterface` | `discover(string $issuer): ProviderMetadataInterface` |
| `Oauth\OauthClientInterface` | `createAuthorizationUrl(string $state, string $nonce, string $codeChallenge): string` · `exchangeCode(string $code, string $codeVerifier): TokenSetInterface` · `clientCredentials(?string $scope = null): TokenSetInterface` |

### `Constant` (`Waffle\Commons\Contracts\Auth\Constant`)

| Constant | Value |
|---|---|
| `ASSERTION_HEADER` | `X-Wfl-Assert-User` |
| `SECRET_ENV_KEY` | `WAFFLE_AUTH_SECRET` |
| `ASSERTION_TTL` | `5` (seconds) |
| `MIN_SECRET_BYTES` | `32` |
| `REQUEST_ATTRIBUTE` | `_auth_identity` |
| `API_KEY_HEADER` | `X-Api-Key` |
| `AUTHORIZATION_HEADER` / `BEARER_PREFIX` / `BASIC_PREFIX` | `Authorization` / `Bearer ` / `Basic ` |
| `CLAIM_SUBJECT` … `CLAIM_IP_HASH` | `usr`, `eml`, `rol`, `ten`, `iat`, `exp`, `iph` |
| `OAUTH_TRANSACTION_TTL` | `600` (seconds) |
| `ASSERTION_KEY_INFO` | `waffle-commons/auth/assertion/v1` — HKDF-SHA256 info label of the assertion key |
| `JWT_KEY_INFO` | `waffle-commons/auth/jwt-hs256/v1` — HKDF-SHA256 info label of the HS256 JWT key |
| `OAUTH_TRANSACTION_KEY_INFO` | `waffle-commons/auth/oauth-transaction/v1` — HKDF-SHA256 info label of the OAuth transaction key |
| `WEBAUTHN_CEREMONY_HEADER` | `X-Wfl-Webauthn-Ceremony` — names the pending WebAuthn login ceremony |

Each `*_KEY_INFO` label derives a per-purpose key from the root secret `SECRET_ENV_KEY` names:
`hash_hkdf('sha256', $rootSecret, self::MIN_SECRET_BYTES, self::ASSERTION_KEY_INFO)` (no salt, 32 bytes of output).
The constants are typed (`public const string`, `public const int`).

### Exception hierarchy (HTTP code as exception code)

`AuthExceptionInterface` (500) → `AuthenticationExceptionInterface` (401) →
`InvalidTokenExceptionInterface` (401) · `InvalidAssertionExceptionInterface` (403) →
`SignatureVerificationExceptionInterface` / `ExpiredAssertionExceptionInterface` /
`ClientIpHijackingExceptionInterface` (403). `AuthenticationChallengeExceptionInterface` (extends `AuthExceptionInterface`; `challenge(): string` returns the `WWW-Authenticate` field value, exactly one `Bearer` or `Basic` challenge, never empty and never containing CR or LF; implementations default to 401). Plus `MissingAuthSecretExceptionInterface`
(500, fail-closed boot) and `OauthExceptionInterface` (502).

Each has its class in `Waffle\Commons\Auth\Exception`:

| Class | Code | Thrown when |
|---|---|---|
| `AuthenticationException` | 401 | a scheme claimed the request and rejected what it carried |
| `AuthenticationChallengeException` | 401 | the same, answering with the scheme's challenge (HTTP Basic) |
| `InvalidTokenException` | 401 | a bearer token fails: its structure, algorithm, signature, key or claims; it carries the `Bearer` challenge |
| `InvalidAssertionException` | 403 | an assertion is malformed, lacks a claim, or has too wide a time window |
| `SignatureVerificationException` | 403 | its MAC does not match |
| `ExpiredAssertionException` | 403 | its `exp` is past, or its `iat` in the future |
| `ClientIpHijackingException` | 403 | its `iph` is not the hash of the address observed |
| `MissingAuthSecretException`, `InvalidCredentialConfigurationException` | 500 | a configured secret or credential is refused, at construction |
| `InsecureCredentialTransportException` | 500 | an outbound provider would send credentials over plain HTTP to a host listed for `https`; a PSR-18 `RequestExceptionInterface` |
| `OauthException` | 502 | the OAuth or OIDC flow fails at the provider |
| `ClientCredentialsException` | 502 | the client-credentials grant fails while an outbound request is prepared; also a PSR-18 client exception |

## Implementations (`Waffle\Commons\Auth`)

| Class | Notes |
|---|---|
| `SecurityContext` | Request-scoped, `ResettableInterface`; the component's only mutable service. Register it in the container so the kernel reset chain wipes it per worker loop. |
| `AuthenticationBridge` | `__construct(SecurityContextInterface $context, list<AuthenticatorInterface> $authenticators)` — first `supports()` wins, fail-closed. |
| `Middleware\AuthenticationMiddleware` | PSR-15 — `__construct(AuthenticationBridgeInterface $bridge, ?LoggerInterface $logger = null, ?ClientIpResolverInterface $clientIp = null)`; publishes `_auth_identity`. A rejection is logged with the client (`ip`) and the TCP peer (`peer`); with a resolver, `ip` is the client behind the trusted proxies (*since `0.1.0-beta8`*). |
| `Middleware\GatewayAssertionMiddleware` | PSR-15 downstream firewall — `__construct(AssertionVerifierInterface $verifier, SecurityContextInterface $context)`. |
| `Identity\UserIdentity` | Hooked + `private(set)` immutable identity; `UserIdentity::fromAssertion(UserAssertionInterface): self`. |
| `Identity\ClaimMapping` | `__construct(string $subject = 'sub', ?string $email = 'email', ?string $roles = 'roles', ?string $tenant = null)` · `identityFrom(array $claims): UserIdentity`. |
| `Uab\UserAssertion` | Hooked + `private(set)` VO of the seven claims; virtual `$payload` serializes canonical JSON; enforces `exp − iat ≤ 5`. |
| `Uab\AuthBridgeSigner` | `__construct(#[\SensitiveParameter] string $secret)` (the [key-material rule](#the-key-material-rule), or `MissingAuthSecretException`) · `sign()` · `hashClientIp()`. |
| `Uab\AuthBridgeVerifier` | Same fail-closed constructor · `verify()` — `hash_equals` MAC, temporal window, keyed IP binding. |
| `Authenticator\JwtAuthenticator` | `Authorization: Bearer` → `TokenValidatorInterface`. |
| `Authenticator\AssertionAuthenticator` | `X-Wfl-Assert-User` → verifier, IP from `REMOTE_ADDR`. |
| `Authenticator\ApiKeyAuthenticator` | `__construct(array<string, UserIdentityInterface> $identitiesByKey, string $headerName = 'X-Api-Key')` — every key must pass the [key-material rule](#the-key-material-rule), or `MissingAuthSecretException` at construction; `hash_equals` per candidate. |
| `Authenticator\BasicAuthenticator` | `__construct(#[\SensitiveParameter] array<string, string> $users, list<string> $roles = [], string $realm = 'api', ?LoggerInterface $logger = null)` — `password_verify()` for hashes, `hash_equals()` for opaque tokens. **Hash detection:** a configured value is a **hash** when it contains `$` anywhere, starts with a `{SCHEME}` prefix (`{SSHA}`, `{CRYPT}`, …) or has the shape of a DES crypt(3) value (13 characters, or 20 starting with `_`, from `./0-9A-Za-z`); anything else is an opaque token, so a token must not contain `$`, start with `{…}` or have that shape. Supported hashes are those `password_hash()` writes plus bcrypt `$2a$`/`$2b$`/`$2x$`, MD5-crypt `$1$`, SHA-256-crypt `$5$` and SHA-512-crypt `$6$`; any other hash (yescrypt, scrypt, DES, `{SCHEME}`, Django or Werkzeug PBKDF2) never authenticates. A value that is not printable ASCII without leading or trailing space, or a hash whose parameters are out of range (see [Basic hash cost caps](#basic-hash-cost-caps)), throws `Exception\InvalidCredentialConfigurationException` (HTTP 500, a wiring fault) at construction; its message names the username, never the value. |
| `Jwt\JwtValidator` | `__construct(JwtConfig $config, KeyResolverInterface $keys, JwtParser $parser = new JwtParser())` — allow-list, no `none`, no HS/RS confusion, `exp`/`nbf`/`iat` + leeway, `iss`/`aud`, OIDC `nonce`. |
| `Jwt\JwtConfig` | `__construct(list<string> $algorithms, string $issuer, string $audience, int $leeway = 0, ClaimMapping $mapping = new ClaimMapping())` — supported: `HS256`, `RS256`. |
| `Jwt\Key\StaticKeyResolver` | `__construct(#[\SensitiveParameter] array<string, string> $keysByAlgorithm)` — fail-closed boot: an `HS*` secret that is missing or fails the [key-material rule](#the-key-material-rule) throws `MissingAuthSecretException` at construction, and so does an `RS256` key that is not a PEM RSA public key of at least 2048 bits. `resolve()` returns the key as configured, never its decoded bytes. |
| `Jwt\Key\JwksKeyResolver` | `__construct(string $jwksUri, ClientInterface $http, RequestFactoryInterface $requests, CacheInterface $cache, int $cacheTtl = 3600)` — RS256 only, `kid` selection, JWK→PEM via `JwkConverter`. An unknown `kid` refetches a cached document at most once every `REFRESH_INTERVAL` (60) seconds. While the provider is down and no document is cached, one request every `RETRY_INTERVAL` (10) seconds asks it again; the others are refused at once (401). |
| `Oauth\OauthClient` | `__construct(OauthConfig $config, ClientInterface $http, RequestFactoryInterface $requests, StreamFactoryInterface $streams)` — auth-code + PKCE S256, client-credentials. |
| `Oauth\OidcDiscovery` | `.well-known/openid-configuration` → `ProviderMetadata`, PSR-16 cached, issuer pinning (RFC 8414 §3.3). |
| `Oauth\Preset\ProviderPreset` | `Google` · `Microsoft` · `GitHub` — `metadata()`, `claimMapping()`, `defaultScopes()`. |
| `Oauth\Pkce` | `generateVerifier(): string` · `challenge(string $verifier): string` (S256 only). |
| `Oauth\Transaction\OauthTransaction` | `start(string $returnTo = '/'): self` — high-entropy `state`/`nonce`/verifier. |
| `Oauth\Transaction\OauthTransactionCodec` | Signed short-TTL cookie codec — `__construct(#[\SensitiveParameter] string $secret, int $ttl = Constant::OAUTH_TRANSACTION_TTL)` (the [key-material rule](#the-key-material-rule), or `MissingAuthSecretException`) · `encode()`, `decode()` (403 on tamper/expiry). The codec returns a cookie-safe value (`base64url(JSON).hex(HMAC-SHA256)`); the application chooses the cookie name. |
| `Client\AuthenticatedClient` | PSR-18 decorator — `__construct(ClientInterface $inner, list<CredentialsProviderInterface> $providers)`. |
| `Client\AuthenticatedSettlingClient` | The same decorator over a settling client — `__construct(ClientInterface&SettlingClientInterface $inner, list<CredentialsProviderInterface> $providers)`. Every request of a batch gets its credentials, and `sendRequests()`, `settleRequests()` and `promise()` reach the inner client as one batch or promise. Put it under the resilience decorators so credentials are applied again on every attempt. |
| `Credential\AssertionCredentialsProvider` | `__construct(AssertionSignerInterface $signer, SecurityContextInterface $context, list<string> $allowedHosts, ?string $tenant = null, ?string $peerIp = null)` — no identity/IP ⇒ no header. The receiver checks the assertion's `iph` against the address **it** observes, which between two services is the sender's: set `$peerIp` to that address (the pod's egress IP), unless the receiver's web server restores the end user's from a trusted header. |
| `Credential\BearerCredentialsProvider` / `ApiKeyCredentialsProvider` / `BasicCredentialsProvider` | Static credentials, host-gated, never overwrite. |
| `Credential\ClientCredentialsProvider` | `__construct(OauthClientInterface $oauth, CacheInterface $cache, list<string> $allowedHosts, ?string $scope = null, string $cacheKey = 'waffle.auth.client_credentials')` — token cached until 30 s before expiry. |
| `Credential\HostAllowList` | The gate the outbound providers share — `__construct(list<string> $entries)`, each `[http(s)://]host[:port]`, `https` on port 443 by default · `supports(RequestInterface $request): bool` · `allows(UriInterface $uri): bool`. |
| `Client\Credentials` | The step both clients share — `applied(list<CredentialsProviderInterface> $providers, RequestInterface $request): RequestInterface`: each provider that supports the request adds its header, in registration order. |
| `Jwt\JwtParts` | What `JwtParser` returns: `$header`, `$claims`, `$signature`, and the `$signingInput` the signature covers. |
| `Jwt\Key\JwkSet` | The key selection of `JwksKeyResolver`: RSA signature keys only, of `MIN_MODULUS_BITS` (2048) bits or more. |
| `Oauth\SecureUrl` | `isSecure(string $url): bool` — an identity provider's URL is `https://`, or plain HTTP to a loopback host. |
| `Oauth\TokenSet` | What the token endpoint returned — `fromTokenResponse(array $data, ?int $issuedAt = null): self` · `isExpired(int $now): bool`. |

## The key-material rule

*Since `0.1.0-beta8`.* Every key auth is configured with is judged by one rule, utils'
`Waffle\Commons\Utils\Security\KeyMaterial::isStrong($key, Constant::MIN_SECRET_BYTES)`
([utils.md](utils.md#keymaterial--the-rule-for-a-configured-secret)):

| Constructor | Key checked |
|---|---|
| `Uab\AuthBridgeSigner`, `Uab\AuthBridgeVerifier` | `$secret` |
| `Jwt\Key\StaticKeyResolver` | each `HS*` key (a PEM key is not measured by this rule: an `RS256` one must be an RSA key of 2048 bits or more) |
| `Authenticator\ApiKeyAuthenticator` | each key of `$identitiesByKey` |
| `Oauth\Transaction\OauthTransactionCodec` | `$secret` |
| `WebAuthn\WebAuthnCeremony` | `$decoySecret`, when it is not `null` ([webauthn.md](webauthn.md#registration-ceremony--wafflecommonsauthwebauthnwebauthnceremony)) |

The key is decoded first: entirely hex (even length), then strict canonical base64 or base64url, else its raw
bytes. The decoded material must hold at least 32 bytes, at least 10 distinct bytes and no repeated 8-byte sequence,
and neither the key nor its material may contain `changeme` in any letter case. `openssl rand -hex 32` and
`openssl rand -base64 32` pass; 32 hex characters (16 bytes) do not.

A key that fails throws `MissingAuthSecretException` (HTTP 500, a wiring fault) at construction, so the kernel boot
stops. Its message states the rule (`KeyMaterial::rule()`) and never the key. The components use the key exactly as
configured; the decoded bytes are only measured.

> **All-digit API keys read as hex.** A key made only of the digits `0`–`9`, with an even length, is valid hex, so
> it is decoded before it is measured: 64 digits count as 32 bytes, 40 digits as 20 and fail. Issue API keys as
> `random_bytes()` output in hex or base64, or give a numeric key at least 64 digits.

## Basic hash cost caps

*Since `0.1.0-beta8`.* `BasicAuthenticator` refuses, at construction, a configured hash whose cost parameters are out
of range, with `Exception\InvalidCredentialConfigurationException` (HTTP 500; the message names the username, never
the value). `password_verify()` reuses the cost stored in the hash, so these caps bound the work one login attempt
can cost:

| Hash | Accepted range |
|---|---|
| bcrypt (`$2y$`, `$2a$`, `$2b$`, `$2x$`) | cost 4 to 14 |
| SHA-256-crypt / SHA-512-crypt (`$5$`, `$6$`) with a `rounds=` segment | a plain decimal number, 1 to 1,000,000 (the default without the segment is 5,000) |
| Argon2i / Argon2id | memory `m` from 8 KiB per thread to 262,144 KiB (256 MiB), time `t` 1 to 8, threads `p` 1 to 16, each a plain decimal number |

Hashes written by `password_hash()` with its defaults (bcrypt cost 10 or 12, Argon2id `m=65536,t=4,p=1`) are within
range. Re-hash a credential that is above a cap before the upgrade.

**A weak hash is reported, not refused.** At construction, so once per worker, the optional `$logger` gets one warning
per user whose hash is MD5-crypt (`$1$`), bcrypt with a cost below 10, or SHA-crypt with fewer than 5,000 rounds: they
are quick to attack if the credentials leak. The context holds the `username` and the `weakness`, never the hash. The
user still logs in. A hash cannot be strengthened without the password: replace it with a `password_hash()` one when
its user next gives the password, which is what `password_needs_rehash($hash, PASSWORD_DEFAULT)` tells you to do.

## Quality gates

`composer mago` (zero baselines) · `composer tests` (≥95% statement coverage) ·
`composer igor` (Worker-Mode compatible — zero state errors).
