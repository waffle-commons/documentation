# HTTP Reference (`waffle-commons/http`)

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; `UploadedFile::moveTo()` path-traversal guard (SEC-05); opt-in stream tracing (DIAG-03); the body-error attribute
> **PSR Compliance:** PSR-7 (HTTP Messages), PSR-17 (HTTP Factories)

Strict, immutable PSR-7/17 implementation tuned for FrankenPHP worker mode. No singletons, no superglobal touching outside the explicit `GlobalsFactory`. The `ResponseEmitter` reads response bodies in 8 KiB chunks to keep large payload streaming memory-bounded.

## Message classes (PSR-7)

| Class | Implements |
| :--- | :--- |
| `Waffle\Commons\Http\Request` | `Psr\Http\Message\RequestInterface` |
| `Waffle\Commons\Http\ServerRequest` | `Psr\Http\Message\ServerRequestInterface` |
| `Waffle\Commons\Http\Response` | `Psr\Http\Message\ResponseInterface` |
| `Waffle\Commons\Http\Stream` | `Psr\Http\Message\StreamInterface` |
| `Waffle\Commons\Http\Uri` | `Psr\Http\Message\UriInterface` |
| `Waffle\Commons\Http\UploadedFile` | `Psr\Http\Message\UploadedFileInterface` |
| `Waffle\Commons\Http\Abstract\AbstractMessage` | Shared base for `Request` / `ServerRequest` / `Response`. |

`Uri` refuses a numeric host that is not a dotted-quad IPv4 address (`127.1`, `2130706433`, `0x7f000001`) with an
`\InvalidArgumentException`: a resolver would read it as an address no rule has seen (utils'
[`NumericHost`](utils.md#numerichost--a-number-that-is-not-an-address), *since `0.1.0-beta8`*). A `Host` header that
holds one leaves the request without a host, which `TrustedHostMiddleware` refuses with a `400`.

`Response` gives each status its RFC 9110 reason phrase, `Content Too Large` for 413 and `Unprocessable Content` for
422 (*since `0.1.0-beta8`*), unless you pass one.

## Factories (PSR-17)

| Factory | Method |
| :--- | :--- |
| `Waffle\Commons\Http\Factory\RequestFactory` | `createRequest()` |
| `Waffle\Commons\Http\Factory\ServerRequestFactory` | `createServerRequest()` |
| `Waffle\Commons\Http\Factory\ResponseFactory` | `createResponse()` |
| `Waffle\Commons\Http\Factory\StreamFactory` | `createStream()`, `createStreamFromFile()`, `createStreamFromResource()` |
| `Waffle\Commons\Http\Factory\UriFactory` | `createUri()` |
| `Waffle\Commons\Http\Factory\UploadedFileFactory` | `createUploadedFile()` |

```php
final class UploadedFileFactory implements UploadedFileFactoryInterface
{
    /**
     * @param string|null $baseDir The upload root: an existing directory every `moveTo()`
     *        destination of the files this factory creates must resolve inside.
     */
    public function __construct(
        private readonly ?string $baseDir = null,
    ) {}
}
```

The factory forwards `$baseDir` to every `UploadedFile` it creates, so its `moveTo()` targets are contained as
described below; without it only `Assert::safePath()` screens the target, so a caller with an upload root should
always pass it. A file PHP received as an upload is *moved* by `moveTo()`. Any other stream, including one that
names a file on disk, is *copied*: `moveTo()` writes its content to the destination and leaves the source in place,
so the caller deletes the source file when it no longer needs it.

## Secure file uploads (SEC-05)

`UploadedFile::moveTo($target)` screens its destination through
[`Assert::safePath()`](utils.md) before touching the filesystem: a target containing a
directory-traversal segment (`../`, `..\`) or a null byte is rejected, so a crafted
upload cannot escape its intended directory.

**Containment (`$baseDir`, Beta-6 / SEC-03).** `UploadedFile`'s constructor takes an
optional sixth parameter, `?string $baseDir = null` — an existing directory every
`moveTo()` destination must resolve inside, enforced via
[`Assert::within()`](utils.md). `safePath()` alone only rejects literal `..` segments;
it does not stop a fully qualified target from pointing outside the intended
directory. `null` (the default) preserves prior behaviour, but callers with a
configured upload root should always supply it. `GlobalsFactory` propagates its own
`$uploadBaseDir` into every `$_FILES`-derived instance (see below).

**Never build that target from raw client metadata.** `getClientFilename()` and
`getClientMediaType()` are attacker-controlled — treat them as display labels only.
Derive the stored name yourself (e.g. a generated id) and, when you must keep a
caller-supplied fragment, confine it with [`Assert::within($baseDir, $fragment)`](utils.md):

```php
$target = Assert::within($uploadDir, bin2hex(random_bytes(16)) . '.bin');
$uploadedFile->moveTo($target);
```

## `GlobalsFactory` — building a PSR-7 ServerRequest

```php
namespace Waffle\Commons\Http\Factory;

use Waffle\Commons\Contracts\Http\GlobalsFactoryInterface;

class GlobalsFactory implements GlobalsFactoryInterface
{
    public const string BODY_ERROR_ATTRIBUTE = RequestBodyError::ATTRIBUTE;           // 'waffle.body_error'
    public const string BODY_ERROR_MALFORMED_JSON = RequestBodyError::MALFORMED_JSON; // 'malformed_json'
    public const string BODY_ERROR_TOO_LARGE = RequestBodyError::TOO_LARGE;           // 'too_large'
    public const int DEFAULT_MAX_JSON_BYTES = 1_048_576;
    public const int DEFAULT_MAX_JSON_DEPTH = 64;

    /**
     * @param (callable(): StreamInterface)|null $bodyStreamFactory
     */
    public function __construct(
        ?callable $bodyStreamFactory = null,
        ?UploadedFilesNormalizer $uploadedFilesNormalizer = null,
        ?ServerRequestHeadersMapper $headersMapper = null,
        ?ServerRequestUriMapper $uriMapper = null,
        ?string $uploadBaseDir = null,   // SEC-03: containment root for $_FILES-derived UploadedFile
        int $maxJsonBytes = self::DEFAULT_MAX_JSON_BYTES, // at least 1, else InvalidArgumentException
        int $maxJsonDepth = self::DEFAULT_MAX_JSON_DEPTH, // 1 to 2147483647, else InvalidArgumentException
    );

    public function createFromGlobals(): ServerRequestInterface;
}
```

`createFromGlobals()` reads `$_SERVER`, `$_GET`, `$_POST`, `$_COOKIE`, `$_FILES`, and `php://input` (the body factory is injectable for tests). The result is a fully populated `Waffle\Commons\Http\ServerRequest`. The `$_FILES` tree is normalised by `UploadedFilesNormalizer`, header and URI reconstruction are delegated to `ServerRequestHeadersMapper` / `ServerRequestUriMapper` (all default to fresh instances). `$uploadBaseDir` seeds the default normaliser so every constructed `UploadedFile` enforces `moveTo()` containment; it is ignored when an explicit normalizer is supplied.

**A body that does not parse** (*since `0.1.0-beta8`*). The factory runs before the PSR-15 pipeline, so before
authentication and the rate limiter. It decodes a posted JSON body only up to `$maxJsonBytes` and `$maxJsonDepth`, and
it reports a body it did not decode instead of throwing: the parsed body stays `null`, as for an empty body, and the
request carries the attribute `waffle.body_error`
([`RequestBodyError`](utils.md#requestbodyerror--a-body-that-was-not-decoded) in utils):

| Value | The body | Status to answer |
| :--- | :--- | :--- |
| `malformed_json` | is not valid JSON, or nests deeper than `$maxJsonDepth` | `400` |
| `too_large` | is longer than `$maxJsonBytes` (reading stops one byte past it) | `413` |

The attribute is absent when the body parsed or was empty, so a `null` parsed body without it still means "no body
content" (PSR-7). The raw body is back at its start in every case. `$maxJsonDepth` counts levels as `json_decode()`
does, the innermost value included: 64 fits 63 nested lists or objects.

A `#[Dto]` parameter answers for you: a registered serializer decodes the raw body within its own limits, and without
one the argument resolver throws `Waffle\Exception\UndecodedBodyException` with the status above. A controller that
reads the body itself checks the attribute:

```php
if ($request->getAttribute(RequestBodyError::ATTRIBUTE) === RequestBodyError::TOO_LARGE) {
    return $this->responseFactory->createResponse(413);
}
```

To accept longer documents, raise the limit where `public/index.php` builds the factory, and the serializer's with it:

```php
$globals = new GlobalsFactory(maxJsonBytes: 5_242_880);
$serializer = new Serializer($normalizers, new JsonCodec(maxBytes: 5_242_880));
```

To accept less, lower both as well: the serializer hydrates a body the factory has decoded without applying its own
limits again.

**Methods** (*since `0.1.0-beta8`*). `Request` and `ServerRequest` refuse a method that is not an RFC 9110 token
with `\InvalidArgumentException`.

**Subclassing messages** (*since `0.1.0-beta8`*). `Abstract\AbstractMessage` keeps its headers, body and protocol
version in `readonly` fields set by a new protected constructor,
`protected function __construct(array $headers, StreamInterface $body, string $protocolVersion = '1.1')`, and its withers copy with PHP 8.5's
`clone($this, [...])`. A third-party subclass must call `parent::__construct()`. `Abstract\AbstractRequest`, the
request line `Request` and `ServerRequest` share, is `@internal`.

> **Security note.** `GlobalsFactory` does **not** enforce trusted hosts. Host-header anti-poisoning is the job of `Waffle\Commons\Pipeline\Middleware\TrustedHostMiddleware`, which runs between `ErrorHandlerMiddleware` and `CoreRoutingMiddleware`.

## Client IP behind trusted proxies (NET-01)

*Added in `0.1.0-beta7` (NET-01).* `Waffle\Commons\Http\ClientIp\TrustedProxyClientIpResolver` implements
`Waffle\Commons\Contracts\Http\ClientIpResolverInterface`: the address of the client behind a reverse proxy
or an ingress. Every IP-bound check — the rate limiter first — goes through it instead of reading
`REMOTE_ADDR`.

```php
final readonly class TrustedProxyClientIpResolver implements ClientIpResolverInterface
{
    /**
     * @param list<string> $trustedProxies Proxy addresses or CIDR ranges (`10.0.0.0/8`, `fd00::/8`).
     *
     * @throws InvalidArgumentException When an entry is neither an IP address nor a CIDR range (a
     *         Waffle\Commons\Utils\Exception\ValidationException, from Assert::parseCidr()).
     */
    public function __construct(array $trustedProxies = []);

    #[\Override]
    public function resolve(ServerRequestInterface $request): ?string;
}
```

- `REMOTE_ADDR` not a trusted proxy (or no proxy configured): `REMOTE_ADDR` is the client.
- `REMOTE_ADDR` a trusted proxy: `X-Forwarded-For` is walked **from the right**; each hop a trusted proxy
  appended is skipped, and the first address that is not a trusted proxy is the client. A client can
  prepend anything to the header; it cannot make a trusted proxy append a false hop.
- A malformed hop stops the walk and `REMOTE_ADDR` is returned rather than a guess. No `REMOTE_ADDR`, or
  one that is not an IP address: `null`.
- IPv4 and IPv6 alike; a CIDR range matches only addresses of its own family.
- **Parsing** (*since `0.1.0-beta8`*). Each entry goes through utils' `Assert::parseCidr()` once, at construction,
  and each hop through `Assert::packedInCidr()` ([utils.md](utils.md#methods)). The prefix is ASCII decimal digits
  only, as everywhere else in the framework: `10.0.0.0/08` reads as `/8`, while `10.0.0.0/+8`, `"10.0.0.0/8 "` (a
  trailing space), an empty prefix or one above the family's bit length refuse construction. Entries are not trimmed.

## `ResponseEmitter` — emitting a PSR-7 Response

```php
namespace Waffle\Commons\Http\Emitter;

class ResponseEmitter implements ResponseEmitterInterface
{
    public function emit(ResponseInterface $response): void; // throws RuntimeException if headers sent
}
```

Behaviour:

- Throws `\RuntimeException` if `headers_sent()` is true.
- Sends the HTTP status line via `header()` with `replace: true`.
- For each header, sends one `header()` per value (combining for everything except `Set-Cookie`).
- Reads `$response->getBody()` in 8 KiB chunks (`while (!$body->eof()) echo $body->read(8192);`).

## Returning responses from controllers

The recommended path inside a controller is to use the helper on `Waffle\Core\BaseController`:

```php
return $this->jsonResponse(data: ['status' => 'ok']);
```

When you need finer control, use the PSR-17 factory directly:

```php
use Psr\Http\Message\ResponseFactoryInterface;

public function show(ResponseFactoryInterface $factory): ResponseInterface
{
    $response = $factory->createResponse(200)->withHeader('Content-Type', 'text/plain');
    $response->getBody()->write('Hello World');
    return $response;
}
```

## Integration with `WaffleRuntime`

The application wires these `http` classes into the agnostic runtime:

```php
$runtime = new WaffleRuntime(
    globalsFactory: new GlobalsFactory(),       // required — the app supplies the concretes
    emitter: new ResponseEmitter(),             // required — the app supplies the concretes
    logger: LoggerFactory::create(LogChannel::CORE), // optional — the only trace of a failure the error handler cannot see
);
$runtime->loop($kernel, maxRequests: 500);
```

The runtime builds a fresh `ServerRequestInterface` from `GlobalsFactory` on every iteration of its worker loop, calls `$kernel->handle($request)`, and emits via `ResponseEmitter::emit()`. See [runtime.md](runtime.md) for the loop semantics.
