# HTTP Client Reference (`waffle-commons/http-client`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; SEC-02 SSRF guard (resolve → validate → pin), on by default · explicit proxies only · gateway-status circuit failures
> **PSR Compliance:** PSR-18 (`Psr\Http\Client\ClientInterface`), consumes PSR-7 messages, PSR-17 factories

A high-performance PSR-18 HTTP client tuned for FrankenPHP resident-worker proxying. Holds a persistent `\CurlHandle` and `\CurlMultiHandle`, reused via `curl_reset()` across every `sendRequest()` so libcurl's DNS cache and keep-alive pool stay warm. The transfer is driven through the multi interface (`curl_multi_exec` + `curl_multi_select`) rather than the blocking `curl_exec()`, so the worker parks on a socket-level wait instead of busy-spinning. Bodies stream in 8 KiB chunks **in both directions** — request bodies are pulled from the PSR-7 request stream, response bodies pushed into a PSR-7 stream — so neither is materialised whole in worker memory.

## `Client` — surface

```php
namespace Waffle\Commons\HttpClient;

final readonly class Client implements ClientInterface, ConcurrentClientInterface, SettlingClientInterface
{
    #[\Deprecated(message: 'use TimeoutPolicy::DEFAULT_CONNECT_MS', since: '0.1.0-beta8')]
    public const int CONNECT_TIMEOUT_MS = 1000;
    #[\Deprecated(message: 'use TimeoutPolicy::DEFAULT_TOTAL_MS', since: '0.1.0-beta8')]
    public const int TIMEOUT_MS = 10_000;
    public const int CHUNK_SIZE = 8_192;

    /**
     * @param SsrfGuard|null $ssrfGuard The SSRF guard (SEC-02): a strict one by default; `null` is the
     *        explicit opt-out, for a client whose destinations never come from user input.
     */
    public function __construct(
        private ResponseFactoryInterface   $responseFactory,
        private StreamFactoryInterface     $streamFactory,
        private ?SsrfGuard                 $ssrfGuard = new SsrfGuard(),               // SEC-02: on by default
        private TracerInterface            $tracer = new NullTracer(),                 // Beta-5 telemetry
        private TextMapPropagatorInterface $propagator = new NullTextMapPropagator(),  // W3C trace context
    );

    /** A copy using other timeouts (NET-02): an immutable wither, never mutable client state. */
    public function withTimeouts(TimeoutPolicy $timeouts): self;

    /** A copy that sends every request through `$proxy` (a CURLOPT_PROXY URL); '' restores "no proxy". */
    public function withProxy(#[\SensitiveParameter] string $proxy): self;

    public function sendRequest(RequestInterface $request): ResponseInterface;

    /** @return array<array-key, ResponseInterface> Concurrent fan-out (Beta-5 / ASYNC). */
    public function sendRequests(array $requests): array;

    /** @return array<array-key, ResponseInterface|ClientExceptionInterface> Every request settled (NET-02/03). */
    public function settleRequests(array $requests): array;

    public function promise(RequestInterface $request): PromiseInterface;
}
```

`sendRequest()` wraps every transfer in a CLIENT span and injects W3C trace context onto the outbound request (no-op with the default `NullTracer`/`NullTextMapPropagator`). The span's `url.full` holds the scheme, host, port and path, and the names of the query's parameters (`?token=…`): never the user-info nor a query value, since a trace leaves the process (*since `0.1.0-beta8`*). The concurrent surface comes from `Waffle\Commons\Contracts\HttpClient\ConcurrentClientInterface`: `sendRequests()` drives several transfers on the shared multi handle at once, and `promise()` returns a lazy `PromiseInterface` (`state()`, `then()`, `catch()`, `wait(): ResponseInterface`). `settleRequests()` (`SettlingClientInterface`, *added in `0.1.0-beta7`*) runs the same concurrent batch but throws nothing: each request ends with its response or the exception its transfer failed with — what the resilience decorators below need.

**Timeouts** (*`0.1.0-beta7`, NET-02*) come from a private `TimeoutPolicy`, `new TimeoutPolicy()` (1 s connect, 10 s total) unless `withTimeouts()` returns a copy with another one. `withTimeouts()` uses PHP 8.5's `clone($this, ['timeouts' => $timeouts])`, so a `readonly` client gets a modified copy without a mutable property. The `CONNECT_TIMEOUT_MS` / `TIMEOUT_MS` constants keep the former ceilings' values, but the client no longer reads them: they are `#[\Deprecated]` since `0.1.0-beta8` (the native attribute applies to class constants since PHP 8.4, and reading one raises an `E_USER_DEPRECATED` notice), and removed in `1.0.0-RC1`. Use `TimeoutPolicy::DEFAULT_CONNECT_MS` and `DEFAULT_TOTAL_MS`.

**Proxies are explicit** (*since `0.1.0-beta8`*). The client sets `CURLOPT_PROXY` to an empty string on every transfer, so libcurl ignores `http_proxy`, `https_proxy` and `ALL_PROXY` in the process environment, and `CURLOPT_NOPROXY` is empty, so `no_proxy` cannot bypass a configured proxy. A deployment that must leave through an egress proxy calls `withProxy('http://egress:3128')` (an immutable copy, like `withTimeouts()`). Through a proxy, the proxy resolves the target name itself: the SSRF guard still vets the host, but its `CURLOPT_RESOLVE` pin does not bind the address the proxy connects to, so the proxy must enforce its own egress policy.

**Methods** (*since `0.1.0-beta8`*). A request whose method is not an RFC 9110 token is refused with a `RequestException` before any transfer, whatever PSR-7 library built it.

**Hosts.** Before any check, the target host is put in one canonical form that the guard, its DNS lookups, the pin and the URL handed to cURL all share: a registered name is percent-decoded once, converted to ASCII (UTS #46) when it holds non-ASCII characters, and lowercased; it must then be a plain DNS name or a dotted-quad IPv4 address, and a bracketed host must be an IPv6 address (with an optional RFC 6874 zone). A name whose last label reads as a number — a numeric IPv4 shorthand such as `127.1`, `10.1` or `0x7f.1` — is refused with a `RequestException`, **with or without an SSRF guard** (*since `0.1.0-beta8`*). Write an upstream address as a full dotted quad (`127.0.0.1`) or as a name.

## Beta-1 / SEC-03 — SSRF protocol allowlist

`Client::applyRequest()` enforces:

```php
CURLOPT_PROTOCOLS       => CURLPROTO_HTTP | CURLPROTO_HTTPS,
CURLOPT_REDIR_PROTOCOLS => CURLPROTO_HTTP | CURLPROTO_HTTPS,
```

This blocks SSRF pivots via `file://`, `gopher://`, `dict://`, `ldap://`, `telnet://`, … even when a caller-supplied URL or a server-supplied `Location` header tries to switch protocols mid-flight.

## SEC-02 — SSRF guard (resolve → validate → pin)

Unless the client is built with `ssrfGuard: null`, every `sendRequest()` (and every request of a concurrent batch) resolves the target host, asserts that **every** resolved IP is publicly routable, and pins the vetted address into the transport via `CURLOPT_RESOLVE` — *before* any socket is opened. A non-public resolution throws `SsrfException` (a PSR-18 `RequestExceptionInterface`), fail-closed. A host that does not resolve at all throws `NetworkException` with code `CURLE_COULDNT_RESOLVE_HOST`, as cURL reports it for a host it resolves itself: an outage of the name rather than a refusal, so a retry policy retries it and a circuit breaker counts it. Nothing is sent either way.

```php
use Waffle\Commons\HttpClient\Client;
use Waffle\Commons\HttpClient\Security\SsrfGuard;

$client = new Client($psr17, $psr17);                    // a strict SsrfGuard, by default

// A private upstream the application owns: allow-list it by name or CIDR range.
$upstream = new Client($psr17, $psr17, new SsrfGuard(allowedHosts: ['legacy.internal', '10.20.0.0/16']));

// A client whose destinations never come from user input: opt out explicitly.
$internal = new Client($psr17, $psr17, ssrfGuard: null);
```

```php
final readonly class SsrfGuard
{
    /**
     * @param list<string> $allowedHosts Exact host names (case-insensitive) and/or CIDR ranges, the latter
     *        matching a literal-IP target only. A match skips the public-IP check and the pin for that host.
     */
    public function __construct(
        private HostResolverInterface $resolver = new SystemHostResolver(),
        private array $allowedHosts = [],
    ) {}
}
```

- **Validation:** `Assert::isPublicIp()` rejects loopback / RFC 1918 / RFC 4193 / link-local / CGNAT / multicast / reserved ranges (IPv4 + IPv6, incl. IPv4-mapped). If *any* resolved IP is non-public the request is refused — defeating a DNS-rebinding record that mixes a public and a private answer.
- **Pinning (TOCTOU defence):** the vetted IP is pinned with `CURLOPT_RESOLVE` so libcurl reuses exactly the address that was validated — closing the time-of-check/time-of-use gap between the DNS check and the connection. Combined with `CURLOPT_FOLLOWLOCATION => false` (redirects never auto-followed), there is no unvalidated hop.
- **Host resolution** is abstracted behind `HostResolverInterface`; the default `SystemHostResolver` uses `gethostbynamel()` and short-circuits literal IPs. Supply a caching / DoH resolver if needed.
- **On by default** (*since `0.1.0-beta8`*): a `Client` built without a guard argument gets `new SsrfGuard()`, which refuses every private or reserved address. A client that calls private upstreams (a proxied legacy backend, a service on the cluster network, the auth bridge's assertion propagation) passes an `SsrfGuard` whose `allowedHosts` names them, or opts out with `ssrfGuard: null` when none of its destinations can come from user input. Prefer the allow-list: it keeps every other destination checked.
- **Blocklist scope:** the IETF protocol-assignment block `2001::/23` is refused as a whole, so a few globally routable anycast services inside it (such as `2001:1::1` or `2001:4:112::1`) are refused too, as are the 6to4 (`2002::/16`) and NAT64 (`64:ff9b::/96`, `64:ff9b:1::/48`) prefixes that embed an IPv4 address. A deployment that reaches public services through 6to4 or NAT64 allow-lists those hosts by name.

## Hardcoded cURL defaults

The client enforces a security baseline that callers cannot lower:

| Option | Value | Why |
| :--- | :--- | :--- |
| `CURLOPT_PROTOCOLS` | `CURLPROTO_HTTP \| CURLPROTO_HTTPS` | SSRF allowlist (request URL). |
| `CURLOPT_REDIR_PROTOCOLS` | `CURLPROTO_HTTP \| CURLPROTO_HTTPS` | SSRF allowlist (redirect target). |
| `CURLOPT_SSL_VERIFYPEER` | `true` | Forces certificate validation. |
| `CURLOPT_SSL_VERIFYHOST` | `2` | Forces hostname match. |
| `CURLOPT_FOLLOWLOCATION` | `false` | The client never silently follows redirects. |
| `CURLOPT_CONNECTTIMEOUT_MS` | `TimeoutPolicy::$connectMs` (1 000 by default) | Connect timeout, 1 to 30 000 ms through `withTimeouts()` — never `0`, which cURL reads as "no timeout". |
| `CURLOPT_TIMEOUT_MS` | `TimeoutPolicy::$totalMs` (10 000 by default) | Total timeout, 1 to 120 000 ms. A hung legacy backend must never lock a worker thread. |
| `CURLOPT_NOSIGNAL` | `true` | Required for resident-worker safety. |
| `CURLOPT_BUFFERSIZE` | `8_192` | Chunk size for response streaming via `CURLOPT_WRITEFUNCTION`. |
| `CURLOPT_UPLOAD` + `CURLOPT_READFUNCTION` | set when a body is present | Streams the request body in `CHUNK_SIZE` chunks instead of buffering it with `CURLOPT_POSTFIELDS`. |
| `CURLOPT_INFILESIZE` | body length, when known | Advertises `Content-Length`. The length is the stream's size, else the request's single well-formed `Content-Length`; omitted when neither gives one (→ `Transfer-Encoding: chunked`). |

`SELECT_TIMEOUT` (private, `1.0`s) bounds each `curl_multi_select()` park.

## Transfer model (non-blocking)

`execute()` adds the easy handle to the persistent multi handle, then loops `curl_multi_exec()` / `curl_multi_select()` until the transfer completes — the worker waits on the socket set, never busy-spinning a CPU and never blocking inside `curl_exec()`. The per-transfer result is read from `curl_multi_info_read()`; a `CURLM_*`-level failure maps to `NetworkException`. The easy handle is removed from the multi handle in a `finally` block, but both handles persist across requests so keep-alive survives. The same multi handle powers the shipped concurrent fan-out (`sendRequests()` / `promise()`).

## Streaming model

**Request body.** When the PSR-7 request carries a body, `applyRequestBody()` enables `CURLOPT_UPLOAD` and registers a `CURLOPT_READFUNCTION` that pulls `CHUNK_SIZE` bytes at a time from the request stream — a large multipart/chunked upload is forwarded without ever buffering the whole payload (unlike `CURLOPT_POSTFIELDS`). The request method set via `CURLOPT_CUSTOMREQUEST` is preserved. Known body lengths use `CURLOPT_INFILESIZE`; unknown lengths fall back to `Transfer-Encoding: chunked`.

**One framing per body** *(changed in 0.1.0-beta7)*. The body length is the stream's own size, else the request's single well-formed `Content-Length` (a stream such as `php://input` in a FrankenPHP worker cannot report its size, while the client that sent it declared one), else unknown. When the client uploads a body, libcurl writes the framing itself, so the request's own `Content-Length` and `Transfer-Encoding` headers are left out. Before this, an unsized body went out chunked next to the caller's `Content-Length` — two framings in one request, which RFC 9112 §6.1 forbids and nginx refuses with 400. A request that sends no body keeps its headers as given. A caller that forwards a received request should give it its body only when it has one: an unsized empty stream is still sent as an empty chunked body.

**Response.** The header callback (`CURLOPT_HEADERFUNCTION`) parses the status line and headers as libcurl emits them. The body callback (`CURLOPT_WRITEFUNCTION`) writes each chunk directly into a PSR-7 stream (typically `php://temp`-backed). The full body never lives in PHP memory; it streams from libcurl into the stream and out to the caller.

## Exception hierarchy

| Class | Extends | Implements (PSR-18) | Thrown when |
| :--- | :--- | :--- | :--- |
| `HttpClientException` | `RuntimeException` | `ClientExceptionInterface` | cURL handle could not be allocated. |
| `NetworkException` | `HttpClientException` | `NetworkExceptionInterface` | Transport failure: DNS (including a host the SSRF guard cannot resolve), connect timeout, read timeout, TLS error, peer reset, partial-file, send/recv error. |
| `RequestException` | `HttpClientException` | `RequestExceptionInterface` | Protocol-level failure (malformed URL, empty response), a method that is not an RFC 9110 token, a host that cannot be put in canonical form (a numeric IPv4 shorthand included), or any non-network cURL error. |
| `SsrfException` | `HttpClientException` | `RequestExceptionInterface` | The SSRF guard refused the target host (missing, or a non-public IP). |
| `CircuitOpenException` | `HttpClientException` | `Contracts\CircuitBreaker\Exception\CircuitOpenExceptionInterface` | *`0.1.0-beta7`.* `CircuitBreakerClient` refused the call: the target origin's circuit is open. Code `503`, the status the error handler renders. Never retried. |

The libcurl errno → PSR-18 mapping lives in the internal `TransferErrors` class (*since `0.1.0-beta8`*; it was the private `Client::mapCurlError()`). The full list of "network" errnos: `CURLE_COULDNT_RESOLVE_PROXY`, `CURLE_COULDNT_RESOLVE_HOST`, `CURLE_COULDNT_CONNECT`, `CURLE_OPERATION_TIMEOUTED`, `CURLE_SSL_CONNECT_ERROR`, `CURLE_GOT_NOTHING`, `CURLE_SEND_ERROR`, `CURLE_RECV_ERROR`, `CURLE_PARTIAL_FILE`.

Everything else maps to `RequestException`.

## Usage

```php
use Waffle\Commons\HttpClient\Client;
use Nyholm\Psr7\Factory\Psr17Factory;

$psr17 = new Psr17Factory();
$client = new Client(
    responseFactory: $psr17,
    streamFactory:   $psr17,
);

$request = $psr17->createRequest('GET', 'https://api.example.com/users');
$response = $client->sendRequest($request);

echo $response->getStatusCode();    // 200
echo (string) $response->getBody(); // streamed body
```

## Worker-mode safety

- The `\CurlHandle` and `\CurlMultiHandle` are reused across requests. `curl_reset()` clears per-request state on the easy handle without freeing it; the easy handle is added to / removed from the multi handle each call.
- No instance state lives between `sendRequest()` calls beyond the two handles (the class is `final readonly`).
- Driving the transfer through `curl_multi_select()` means the worker waits on the socket rather than blocking in `curl_exec()`; combined with the `TimeoutPolicy` bound (no infinite timeout can be built), a hung remote endpoint can never lock a FrankenPHP worker.
- The resilience decorators below are stateless too: retry counts live on the call stack, and circuit state in Redis.

## Resilience (NET-02/03)

*Added in `0.1.0-beta7` (NET-02/03, RFC-024).* Two decorators around any PSR-18 client, composed
`RetryingClient(CircuitBreakerClient(client))`: every attempt asks the breaker first, and the breaker's
refusal is never retried. Both implement `SettlingClientInterface`, so a concurrent batch stays concurrent
through them. Guide: [How to: Make Outbound Calls Resilient](../how-to/make-outbound-calls-resilient.md).

### `Waffle\Commons\HttpClient\Resilience\RetryingClient`

```php
final readonly class RetryingClient implements ClientInterface, SettlingClientInterface
{
    /**
     * The longest retry budget a policy could carry here: one day, in milliseconds.
     *
     * @deprecated since 0.1.0-beta8: use RetryPolicy::MAX_BUDGET_MS; removed in 1.0.0-RC1
     */
    #[\Deprecated(message: 'use RetryPolicy::MAX_BUDGET_MS', since: '0.1.0-beta8')]
    public const int MAX_BUDGET_MS = 86_400_000;

    /**
     * @param (Closure(int): void)|null $sleep Waits the given milliseconds; `usleep` when null.
     */
    public function __construct(
        private ClientInterface $inner,
        private RetryPolicy $policy = new RetryPolicy(),
        private ?Closure $sleep = null,
    ) {}

    /** A copy with another policy: the per-request override is an immutable wither. */
    public function withPolicy(RetryPolicy $policy): self;
}
```

- `RetryingClient::MAX_BUDGET_MS` (one day) is **deprecated since `0.1.0-beta8`, removed in `1.0.0-RC1`**: the
  client no longer checks it. The ceiling is `RetryPolicy::MAX_BUDGET_MS` (`120_000` ms, two minutes): the
  `RetryPolicy` constructor refuses a larger `budgetMs` with `\InvalidArgumentException`, so an application that
  reads the budget from configuration fails at boot on a larger value. The policy bounds both sides: 1 to
  `RetryPolicy::MAX_ATTEMPTS` (`10`) attempts, a base delay and a cap of 1 to `RetryPolicy::MAX_DELAY_MS`
  (`60_000`) ms, and base delay ≤ cap ≤ budget. See `contracts/BC-POLICY.md` for what is stable.

- Retries a transport failure (`NetworkExceptionInterface`) or a `429` / `502` / `503` / `504`
  (`RetryPolicy::RETRYABLE_STATUSES`), for `GET`, `HEAD`, `OPTIONS`, `PUT` and `DELETE` only, unless the
  policy sets `retryNonIdempotent`.
- Exponential backoff with full jitter, capped at `maxDelayMs`; a numeric `Retry-After` may exceed the cap
  when it fits the remaining `budgetMs`. No wait starts that would overrun the budget: the last response or
  failure is returned then.
- Every attempt goes through the inner client again: its SSRF guard resolves, validates and pins the host
  anew.
- A batch retries in waves: each request keeps its own attempts, backoff, `Retry-After` and budget, and
  the requests to retry go out again together once the longest of their waits has passed. A promise runs
  the retries when it is waited on.

### `Waffle\Commons\HttpClient\Resilience\CircuitBreakerClient`

```php
final readonly class CircuitBreakerClient implements ClientInterface, SettlingClientInterface
{
    public const string TRANSITIONS_METRIC = 'waffle_circuit_transitions_total';
    public const string STATE_METRIC = 'waffle_circuit_state';
    public const string STORAGE_ERRORS_METRIC = 'waffle_circuit_storage_errors_total';

    /** The response statuses that count as a failure of the upstream by default. */
    public const array FAILURE_STATUSES = [502, 503, 504];

    public function __construct(
        private ClientInterface $inner,
        private CircuitStateStorageInterface $storage,
        private CircuitBreakerPolicy $policy = new CircuitBreakerPolicy(),
        private CircuitObservers $observers = new CircuitObservers(),
    ) {}

    /** A copy that counts these response statuses, and only these, as a failure of the upstream. */
    public function withFailureStatuses(int ...$statuses): self;

    /**
     * A copy whose circuits are keyed by origin plus the group `$group` names for a request.
     * Each group is a circuit of its own: map requests to a small, fixed set of groups.
     *
     * @param Closure(RequestInterface): string $group
     */
    public function withCircuitGroup(Closure $group): self;
}
```

- One circuit per target origin, `scheme://host:port` (`http` and the scheme's default port when the URI
  omits them; the scheme read case-insensitively), kept in the shared `CircuitStateStorageInterface`.
- **Counted failures** (*since `0.1.0-beta8`*): a transport failure, or a gateway status in
  `FAILURE_STATUSES` (`502`, `503`, `504`). Any other response is a success, a `500` included: it is the
  upstream application answering, not the upstream being down. `withFailureStatuses(500, 502, 503, 504)`
  widens the set (the list given replaces the default) for an upstream whose `500` does mean "down".
- **What opens a circuit:** the policy's failure rate over its window, or a run of failures; the shared storage
  decides ([data.md](data.md#shared-state-for-limiters-and-breakers-net-0103)).
- **Circuit groups** (*since `0.1.0-beta8`*): `withCircuitGroup(static fn(RequestInterface $r): string => …)`
  keys each circuit by origin plus the group the closure names (`origin group`), so the failures of one route
  group (say, `/reports/`) do not open the circuit of the others on the same host. An empty group keeps the
  origin's own circuit. Each group is a circuit of its own, with its own storage key and its own series of
  every metric: map requests to a small, fixed set of groups (a route prefix), never to a raw path or a value
  the client chooses. The circuit's name, in the metric labels, the `CircuitStateChanged` event and the
  `CircuitOpenException` message, is the origin followed by a space and the group
  (`https://api.example.com:443 reports`).
- An open circuit throws `CircuitOpenException` (`503`) before any connection. A batch checks every
  request's circuit before any is sent; a refused request settles as its `CircuitOpenException`.
- When the storage is unavailable, the breaker behaves as closed: the call goes through, the observers'
  logger gets a warning and `waffle_circuit_storage_errors_total{circuit}` is incremented (RFC-024 §5.2).
- Reporting: `waffle_circuit_state{circuit}` (gauge: `0` closed, `1` half-open, `2` open) after every
  decision; on a transition, `waffle_circuit_transitions_total{circuit,to}` and a PSR-14
  `CircuitStateChanged` event.

### `Waffle\Commons\HttpClient\Resilience\CircuitObservers`

```php
final readonly class CircuitObservers
{
    public function __construct(
        public ?EventDispatcherInterface $events = null,
        public ?MetricsRegistryInterface $metrics = null,
        public LoggerInterface $logger = new NullLogger(),
    ) {}
}
```

Where a breaker reports: transitions as events and metrics, storage outages as a warning and a metric.
Every observer is optional. The policies and the storage contract are in
[contracts.md](contracts.md#outbound-resilience-net-0203); the Redis storage in
[data.md](data.md#shared-state-for-limiters-and-breakers-net-0103).

## PHP 8.5 features used

- `final readonly class Client` with promoted constructor properties.
- Typed integer constants for `CONNECT_TIMEOUT_MS`, `TIMEOUT_MS`, `CHUNK_SIZE`.
- `#[\Override]` on PSR-18 implementation.
- `match` for HTTP-version negotiation.
- `clone($this, ['timeouts' => $timeouts])` — PHP 8.5 *clone with* — for the `withTimeouts()`, `withProxy()`, `withPolicy()`, `withFailureStatuses()` and `withCircuitGroup()` withers on `readonly` classes.
- The native `#[\Deprecated]` attribute on class constants for `CONNECT_TIMEOUT_MS` and `TIMEOUT_MS`.

## Related

- [http.md](http.md) — the PSR-7/17 implementation that produces the requests this client sends.
- [explanation/security-csrf-double-submit.md](../explanation/security-csrf-double-submit.md) — CSRF protection covers inbound; this client covers outbound.
