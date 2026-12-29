# How to Authenticate Requests with the Universal Authentication Bridge

The `waffle-commons/auth` component (RFC-021) is Waffle's entire **authentication** layer:
it establishes *who* the caller is. Authorization (*may you do this?*) stays in
`waffle-commons/security` ([Fail-Closed ABAC](../explanation/security-fail-closed-abac.md)).

The bridge is **protocol-agnostic** and works in both directions:

| Direction | You get | Schemes |
|---|---|---|
| Inbound | `AuthenticationMiddleware` + interchangeable authenticators | OAuth2/OIDC, JWT Bearer, gateway assertions, API key, HTTP Basic |
| Outbound | `AuthenticatedClient` (PSR-18 decorator) + credential providers | signed assertions, Bearer tokens, client-credentials, API key, Basic |

## 1. Provide the shared secret (fail-closed)

Every secret-requiring scheme refuses to construct with a key that fails the
[key-material rule](../reference/auth.md#the-key-material-rule) (`MissingAuthSecretException` — RFC-021 §4.2):
at least 32 bytes once a hex or base64 key is decoded, at least 10 distinct bytes, no repeated 8-byte sequence, no
`changeme`. Generate the secret, never choose it:

```bash
openssl rand -hex 32
```

```yaml
# config/app.yaml
waffle:
  auth:
    secret: '%env(WAFFLE_AUTH_SECRET)%'
```

The same rule applies to every key of `ApiKeyAuthenticator`. A key made only of digits, of even length, reads as hex
and counts half its length in bytes: a numeric API key needs at least 64 digits.

**Derive one key per purpose.** Sign assertions, HS256 tokens and the OAuth transaction cookie each with its own key,
derived from the shared secret, so a value signed for one purpose never verifies for another:

```php
$assertionKey = hash_hkdf('sha256', $authSecret, 32, 'waffle-commons/auth/assertion/v1');
$jwtKey       = hash_hkdf('sha256', $authSecret, 32, 'waffle-commons/auth/jwt-hs256/v1');
$oauthKey     = hash_hkdf('sha256', $authSecret, 32, 'waffle-commons/auth/oauth-transaction/v1');
```

The template apps do exactly this (`SecretFactory::authKeys()`), with these labels. Every service of the bridge must
then derive the same keys: see [§7](#7-make-a-bridge-peer-interoperate).

## 2. Wire the inbound bridge

```php
use Waffle\Commons\Auth\AuthenticationBridge;
use Waffle\Commons\Auth\Authenticator\{ApiKeyAuthenticator, AssertionAuthenticator, JwtAuthenticator};
use Waffle\Commons\Auth\Jwt\{JwtConfig, JwtValidator};
use Waffle\Commons\Auth\Jwt\Key\StaticKeyResolver;
use Waffle\Commons\Auth\Middleware\AuthenticationMiddleware;
use Waffle\Commons\Auth\SecurityContext;
use Waffle\Commons\Auth\Uab\{AuthBridgeSigner, AuthBridgeVerifier};

// Request-scoped identity holder — register it in the container so the
// kernel wipes it between FrankenPHP worker loops (ResettableInterface).
$context = new SecurityContext();
$container->set(SecurityContextInterface::class, $context);

$bridge = new AuthenticationBridge($context, [
    new AssertionAuthenticator(new AuthBridgeVerifier($assertionKey)), // X-Wfl-Assert-User
    new JwtAuthenticator(new JwtValidator(                              // Authorization: Bearer
        config: new JwtConfig(algorithms: ['HS256'], issuer: $iss, audience: $aud),
        keys: new StaticKeyResolver(['HS256' => $jwtKey]),
    )),
    new ApiKeyAuthenticator([$apiKey => new UserIdentity(subject: 'svc-demo')]), // X-Api-Key
]);

$stack->add(middleware: new AuthenticationMiddleware($bridge));
// Its place: … TrustedHost → Cors → AnonymousSession → Authentication → Routing → Csrf → Security → …
// (every layer the template apps mount, in order: secure-a-controller.md, section 6).
```

Rules (RFC-021 §3.2): the **first** authenticator whose `supports()` matches wins; invalid
credentials **throw** (401/403, rendered by the error-handler — no fallback, no silent
anonymous downgrade); no credentials at all ⇒ anonymous pass-through (ABAC still decides
access).

## 3. Read the verified identity

```php
use Waffle\Commons\Contracts\Auth\Constant as AuthConstant;
use Waffle\Commons\Contracts\Auth\UserIdentityInterface;

public function me(ServerRequestInterface $request): ResponseInterface
{
    $identity = $request->getAttribute(AuthConstant::REQUEST_ATTRIBUTE); // '_auth_identity'
    if (!$identity instanceof UserIdentityInterface) {
        throw new AuthenticationException('Authentication required.');   // 401
    }

    return $this->jsonResponse(data: ['subject' => $identity->subject, 'roles' => $identity->roles]);
}
```

## 4. Connect to a popular OIDC provider (Google, Microsoft, Keycloak, Auth0…)

```php
use Waffle\Commons\Auth\Oauth\{OauthClient, OauthConfig, OidcDiscovery, Pkce};
use Waffle\Commons\Auth\Oauth\Preset\ProviderPreset;
use Waffle\Commons\Auth\Oauth\Transaction\{OauthTransaction, OauthTransactionCodec};

// Endpoints: from a shipped preset, or from OIDC discovery for any provider.
$metadata = ProviderPreset::Google->metadata();
// $metadata = new OidcDiscovery($http, $requestFactory, $cache)->discover('https://my-keycloak/realms/app');

$oauth = new OauthClient(
    config: new OauthConfig($metadata, $clientId, $clientSecret, 'https://app.example/callback'),
    http: $psr18Client, requests: $requestFactory, streams: $streamFactory,
);

// Login route: mint the stateless transaction (state/nonce/PKCE in a signed cookie).
$tx = OauthTransaction::start(returnTo: '/dashboard');
$codec = new OauthTransactionCodec($oauthKey);                   // signs and re-opens the cookie value
$cookieValue = $codec->encode($tx);                               // set it as a cookie under a name you choose
$url = $oauth->createAuthorizationUrl($tx->state, $tx->nonce, Pkce::challenge($tx->codeVerifier));

// Callback route: reopen the cookie, verify state, exchange the code.
$tx = $codec->decode($cookieValue);
hash_equals($tx->state, $queryState) || throw new OauthException('state mismatch', 403);
$tokens = $oauth->exchangeCode($queryCode, $tx->codeVerifier);
$identity = $jwtValidator->validate($tokens->idToken ?? '', expectedNonce: $tx->nonce);
```

PKCE is **always S256**; `state`/`nonce`/verifier never touch a session — they ride a
short-TTL HMAC-signed cookie. GitHub (OAuth2-only) resolves identities through its
userinfo endpoint instead of an ID token (`ProviderPreset::GitHub`).

For provider-published RS256 keys, swap the key resolver:
`new JwksKeyResolver($metadata->jwksUri, $http, $requestFactory, $cache)` — fetched once,
selected by `kid`, cached (PSR-16). Use a cache every worker shares: when the provider is down
and the keys are no longer cached, the workers then take turns, one request every 10 seconds
asking it again and the others refused at once. Give `$http` a short timeout too
([outbound resilience](make-outbound-calls-resilient.md)): it is what that one request waits.

## 5. Authenticate outbound calls (RFC-021 §4.7)

```php
use Waffle\Commons\Auth\Client\AuthenticatedClient;
use Waffle\Commons\Auth\Credential\{AssertionCredentialsProvider, ClientCredentialsProvider};

$client = new AuthenticatedClient($psr18Client, [
    // Propagate the active identity to a downstream service (Strangler-Fig):
    new AssertionCredentialsProvider($signer, $context, allowedHosts: ['legacy-backend']),
    // Or acquire + cache a client-credentials token for a partner API:
    new ClientCredentialsProvider($oauth, $cache, allowedHosts: ['api.partner.example']),
]);
```

Providers are **host-gated** (credentials never leak to unrelated hosts) and **never
overwrite** a header the caller already set.

## 6. Receive gateway assertions downstream

A Waffle app behind a gateway verifies `X-Wfl-Assert-User` with one middleware:

```php
$stack->add(middleware: new GatewayAssertionMiddleware(new AuthBridgeVerifier($assertionKey), $context));
```

Tampered signature, expired window (> 5 s), or client-IP mismatch ⇒ immediate **403**.
A non-Waffle monolith needs ~40 lines of plain PHP — see the reference implementation in
`workspace/docker/legacy/public/router.php`.

## 7. Make a bridge peer interoperate

Sharing `WAFFLE_AUTH_SECRET` is not enough for two services of the bridge to accept each other's assertions and
tokens when one of them derives per-purpose keys: the template apps never sign with the secret itself. A peer that
signs or verifies with the raw secret, as a service wired directly on the `waffle-commons/auth` classes with
`$authSecret` does, rejects what they sign, and they reject its assertions. Choose one of two fixes, on both sides:

- **Derive the same keys on the peer.** `hash_hkdf('sha256', WAFFLE_AUTH_SECRET, 32, $label)`, one label per purpose:

  | Purpose | Label | Input secret |
  |---|---|---|
  | `X-Wfl-Assert-User` assertions (and the client-IP hash) | `waffle-commons/auth/assertion/v1` | `WAFFLE_AUTH_SECRET` |
  | HS256 Bearer JWTs | `waffle-commons/auth/jwt-hs256/v1` | `WAFFLE_AUTH_SECRET` |
  | OAuth transaction cookie | `waffle-commons/auth/oauth-transaction/v1` | `WAFFLE_AUTH_SECRET` |
  | CSRF tokens (per application, never shared) | `waffle-commons/csrf/v1` | `APP_SECRET` |

  The output is 32 raw bytes, passed as is to `AuthBridgeSigner` / `AuthBridgeVerifier`, `StaticKeyResolver` or
  `OauthTransactionCodec`.

- **Or set the same explicit key on both sides.** In the template apps, `WAFFLE_AUTH_ASSERTION_SECRET`,
  `WAFFLE_AUTH_JWT_SECRET` and `WAFFLE_AUTH_OAUTH_SECRET` (or `waffle.auth.assertion_secret`,
  `waffle.auth.jwt.secret`, `waffle.auth.oauth.transaction_secret`) replace the derived key of their purpose only.
  Each follows the key-material rule. In production two equal keys, or an override equal to `WAFFLE_AUTH_SECRET`,
  refuse the boot.

For a peer that cannot change yet and signs assertions with the raw secret, set `WAFFLE_AUTH_ASSERTION_SECRET` to the
value of `WAFFLE_AUTH_SECRET` and `waffle.auth.legacy_raw_assertion_key: true` in the template app's
`config/app.yaml`. The flag is `false` by default, covers the assertion key only and logs a warning at every boot;
remove it once the peer derives its keys.

Changing a label's version (`…/v1` → `…/v2`) rotates that purpose's key alone, on every service that derives it.

## See also

- [Explanation: The Universal Authentication Bridge](../explanation/authentication-universal-bridge.md)
- [Reference: Auth component](../reference/auth.md)
- [How to Secure a Controller](secure-a-controller.md) (authorization — ABAC voters)
