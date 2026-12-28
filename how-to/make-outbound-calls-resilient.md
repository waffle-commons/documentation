# How to Make Outbound Calls Resilient

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Timeouts, bounded retries and a shared circuit breaker (NET-02/03, RFC-024)*

An upstream that slows down or fails should cost your API a bounded amount of time, not a worker per
request. This guide sets the transfer timeouts, adds bounded retries, and puts a circuit breaker in front
of each upstream origin. The skeleton ships all three wired from `config/app.yaml`; the steps show what
that wiring does.

## 1. Bound every transfer

`Client` takes its connect and total timeouts from a `TimeoutPolicy`. The defaults are 1 s to connect and
10 s in total, and the policy cannot express an infinite timeout: cURL reads `0` as "no timeout", so its
property hooks refuse anything below 1 ms and above 30 000 ms (connect) or 120 000 ms (total).

```yaml
# config/app.yaml
waffle:
  http_client:
    resilience:
      connect_timeout_ms: 1000
      total_timeout_ms: 10000
```

```php
$client = new Client($responseFactory, $streamFactory)   // a strict SsrfGuard by default
    ->withTimeouts(new TimeoutPolicy(connectMs: 500, totalMs: 4000));
```

`withTimeouts()` returns a copy: the client is `final readonly`, so a per-call override never changes the
instance other requests use. Use `TimeoutPolicy::DEFAULT_CONNECT_MS` and `TimeoutPolicy::DEFAULT_TOTAL_MS`
for the defaults: `Client::CONNECT_TIMEOUT_MS` and `Client::TIMEOUT_MS` are deprecated and removed in
`1.0.0-RC1`.

### Private upstreams and egress proxies

Since `0.1.0-beta8` a `Client` checks every destination with an `SsrfGuard` unless told otherwise, so a
private upstream (a legacy backend on the compose or cluster network, say) is refused until you name it:

```php
$client = new Client(
    $responseFactory,
    $streamFactory,
    new SsrfGuard(allowedHosts: ['legacy-nginx']),   // exact names, or CIDR ranges for literal-IP targets
);
```

Pass `ssrfGuard: null` only for a client none of whose destinations can come from user input. Write a
numeric upstream as a full dotted quad (`10.0.0.12`): a shorthand such as `10.12` or `127.1` is refused
with a `RequestException`, with or without a guard.

The client ignores `http_proxy`, `https_proxy`, `ALL_PROXY` and `no_proxy` in the environment. Behind an
egress proxy, set it explicitly; the proxy then resolves the target names, so it must apply its own egress
policy:

```php
$client = $client->withProxy('http://egress.internal:3128');
```

## 2. Retry what is safe to retry

`RetryingClient` wraps any PSR-18 client:

```yaml
    resilience:
      max_attempts: 3            # 1 to 10, the first attempt included; 1 turns retries off
      base_delay_ms: 100
      max_delay_ms: 2000
      budget_ms: 15000
      retry_non_idempotent: false
```

- **What is retried:** a transport failure (`NetworkExceptionInterface`) or a `429`, `502`, `503` or
  `504` response (`RetryPolicy::RETRYABLE_STATUSES`).
- **Which requests:** idempotent methods only — `GET`, `HEAD`, `OPTIONS`, `PUT`, `DELETE` — unless
  `retry_non_idempotent` is set. A `POST` that timed out may have been processed; retrying it is your
  decision, not the client's.
- **How long it waits:** exponential backoff with full jitter, capped at `max_delay_ms`. A numeric
  `Retry-After` from the upstream may exceed the cap when it fits the remaining budget.
- **The hard bound:** no wait starts once `budget_ms` would be exceeded; the last response or failure is
  returned instead. Retries cannot multiply the worst case. The budget itself is at most two minutes
  (`RetryPolicy::MAX_BUDGET_MS`, 120 000 ms; `RetryingClient::MAX_BUDGET_MS` is deprecated since
  `0.1.0-beta8`, removed in `1.0.0-RC1`): a larger one, like any value outside the policy's bounds, throws
  `\InvalidArgumentException` when the `RetryPolicy` is built, so a mistyped `budget_ms` fails at boot.
- **Every attempt is a new transfer** through the inner client, so the SSRF guard resolves, validates and
  pins the host again — DNS can change between attempts.

## 3. Put a breaker in front of each upstream

`CircuitBreakerClient` keeps one circuit per target origin (`https://api.example.com:443`). Its state lives
in Redis, so every worker sees the same circuit; a per-worker breaker would open once per worker and
protect nothing.

```yaml
    breaker:
      enabled: true
      failure_rate_percent: 50     # open when half the calls in the window failed…
      minimum_calls: 10            # …out of at least 10 calls
      window_seconds: 60
      cool_down_seconds: 30        # then let a trial call through
      half_open_trials: 1
      redis_dsn: '%env(REDIS_DSN)%'
```

- The circuit opens on that failure rate, and, since `0.1.0-beta8`, on a run of failures: ten in a row within
  `window_seconds`, or `minimum_calls` of them when it is higher. The rate counts the healthy calls of before an
  outage; a run does not, so a dead upstream opens its circuit at once even under load.
- A transport failure or a gateway status — `502`, `503` or `504`
  (`CircuitBreakerClient::FAILURE_STATUSES`) — counts as a failure; any other response, a `4xx` or a `500`
  included, counts as a success: the upstream application answered. For an upstream whose `500` does mean
  it is down, widen the set (the list replaces the default):

  ```php
  $breaker = $breaker->withFailureStatuses(500, 502, 503, 504);
  ```
- One busy route group should not open the circuit of a whole host. `withCircuitGroup()` adds a group to the
  circuit key, from a closure over the request; an empty string keeps the origin's own circuit:

  ```php
  $breaker = $breaker->withCircuitGroup(
      static fn(RequestInterface $request): string => str_starts_with($request->getUri()->getPath(), '/reports/')
          ? 'reports'
          : '',
  );
  ```

  Each group is a circuit of its own, with its own Redis key and its own metric series. Keep the groups a
  small, fixed set, as above: a closure that returned the raw path would open a new circuit for every URL a
  client sends.
- An open circuit fails fast with `CircuitOpenException`, code `503`, before any connection is opened. The
  error handler renders that status.
- After the cool-down the circuit is half-open: `half_open_trials` calls go through (1 to
  `CircuitBreakerPolicy::MAX_HALF_OPEN_TRIALS`, `10`); a success closes the
  circuit, a failure opens it again.
- **When Redis itself is down**, the breaker behaves as closed: calls go through, with a warning and the
  `waffle_circuit_storage_errors_total` metric. Failing fast would turn a Redis outage into an outage of
  every upstream integration; the timeouts still bound each attempt.

## 4. Size the values for an outage

A PHP worker serves one request at a time. While an upstream is down, every request that calls it holds its worker
until the call fails, and your other pages, `/readyz` included, wait for the workers that are left. Five values decide
how long that lasts:

| Value | What it bounds | Keep it |
| :--- | :--- | :--- |
| `connect_timeout_ms` | how long a machine that is gone holds a worker | about four round trips: 250 ms on one network, 1 s across the internet |
| `total_timeout_ms` | how long an upstream that accepts the connection and says nothing holds one | the longest answer worth waiting for |
| `budget_ms` | whether a call that used up its total timeout is sent again | at most `total_timeout_ms`, unless a second wait is worth a worker |
| `minimum_calls` | the failures a circuit needs before it can open | at most the number of PHP workers of all instances: a silent upstream gives one failure per waiting worker |
| `window_seconds` | how long those failures count | at least `total_timeout_ms`: a silent upstream gives none before that |

The template apps keep the contract's defaults, which suit an upstream anywhere: 1 s, 10 s, 15 s, 10 calls and 60 s. An
application whose upstream sits on the same network lowers the first and the third.

## 5. Compose them in this order

```php
// RetryingClient(CircuitBreakerClient(client)): every attempt asks the breaker first,
// and the breaker's refusal is never retried. RedisPoolFactory is the skeleton's
// App\Factory\RedisPoolFactory (a phpredis pool from a redis:// DSN).
$resilient = new RetryingClient(
    new CircuitBreakerClient(
        $client,
        new RedisCircuitStateStorage(RedisPoolFactory::create($dsn)),
        new CircuitBreakerPolicy(failureRatePercent: 50, minimumCalls: 10),
        new CircuitObservers($eventDispatcher, $metricsRegistry, $logger),
    ),
    new RetryPolicy(maxAttempts: 3),
);
```

The skeleton's `App\Factory\HttpClientFactory::register()` builds exactly this for both outbound clients
it puts in the container: `ConcurrentClientInterface` (the fan-out demo) and `ClientInterface`, whose inner
client is `AuthenticatedSettlingClient` — the outbound credentials stay **under** the retries, so the
signed assertion is applied again on every attempt.

## 6. Keep concurrent batches concurrent

`ConcurrentClientInterface::sendRequests()` throws the first failure and drops the other outcomes, which a
breaker and a retry policy both need. The decorators therefore settle a batch through
`SettlingClientInterface::settleRequests()`: every request ends with its response or its exception, the
breaker checks every request's circuit before any is sent, and retries go out in waves — each request
keeps its own attempts and budget. A decorator that does not implement `SettlingClientInterface` below
them is sent one request at a time, which is why the skeleton's credentials decorator is the *settling*
one.

## 7. Watch the circuits

- **Events:** each transition dispatches `Waffle\Commons\Contracts\CircuitBreaker\Event\CircuitStateChanged`
  (`$circuit`, `$from`, `$to`) through PSR-14 — a listener in any component can react without importing
  `http-client`.
- **Metrics** on `/waffle-metrics`: `waffle_circuit_transitions_total{circuit,to}`,
  `waffle_circuit_state{circuit}` (0 closed, 1 half-open, 2 open) and
  `waffle_circuit_storage_errors_total{circuit}`.
- **Redis:** each circuit is a hash under `waffle:circuit:<origin>`.

Under fault injection on the workspace stack (beta7, 2026-10-21), stopping the upstream opened its circuit
on the first failing request; while open, requests failed in 11–23 ms without a call; after the cool-down
a trial with the upstream still down re-opened it, and with the upstream back the trial closed it.

Under load (beta8, 2026-12-28, on a laptop: two production replicas with eight workers in all, 150 requests per second,
one in ten calling the upstream), an upstream whose machine stopped answering for 40 seconds failed only the requests
that needed it. The slowest of the other pages took 0.13 s. Before a run of failures counted, the same outage left every
page unanswered for 32 seconds.

## Related

- [Reference: HTTP Client — resilience](../reference/http-client.md#resilience-net-0203)
- [Reference: Contracts — outbound resilience](../reference/contracts.md#outbound-resilience-net-0203)
- [Reference: Configuration Keys](../reference/configuration-keys.md)
- [How to: Rate-Limit Requests](rate-limit-requests.md)
