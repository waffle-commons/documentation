# How to Enable AOT Compilation

> **Release:** `0.1.0-beta8` &nbsp;|&nbsp; *Compiled normalizers (API-02), RFC-019*

`WAFFLE_AOT=1` makes an application serve its DTOs through classes generated at build time, instead of reading each
class by reflection on every request ([why](../explanation/aot-compilation.md)). It is off by default, and turning it on
changes no answer.

**Coming from an earlier beta?** The flag used to load a compiled container as well. That part is retired:
[step 4](#4-leave-the-compiled-container) says what to remove.

## 1. Compile while building the image

Register the command in `bin/waffle`:

```php
use Waffle\Commons\Serializer\Command\CompileCommand;

$app->add(command: new CompileCommand());
```

Run it in the image build, after the code is copied and before the worker's user is set, so that the files belong to
another user than the one that serves requests:

```dockerfile
RUN php bin/waffle serializer:compile --source=src --output=build/serializer
USER waffle
```

Give the same directory to the loader, in your kernel factory
([How to Serialize DTOs](serialize-dtos.md) builds the serializer around it):

```php
use Waffle\Commons\Serializer\Normalizer\CompiledNormalizerLoader;

$normalizers = new CompiledNormalizerLoader(
    directory: $root . '/build/serializer',
    logger: $logger,
    requireWriteProtected: !in_array($env, ['dev', 'test'], true),
)->load();
```

Without `--output`, the command writes to `var/cache/serializer`. That default suits an image whose `var/cache` the
worker cannot write. The skeleton's worker can write there, and outside `dev` and `test` the loader refuses files that
the worker could rewrite.

Use the `php` CLI: the command checks each file with `php -l`, which `frankenphp php-cli` cannot do.

## 2. Switch it on

Set the flag where the worker starts. `1`, `true`, `on` and `yes` turn it on, in any case:

```bash
WAFFLE_AOT=1 frankenphp run
```

## 3. Check the log

Each worker says at its start what it serves:

| The line starts with | Meaning |
| :--- | :--- |
| `AOT compiled normalizers loaded` | The compiled classes serve. It is a warning on purpose: nothing compared them with the current code. |
| `AOT fast path enabled but no compiled normalizers were found` | The directory holds no build: check `--output` and the loader's `directory`. |
| any other line that ends with `falling back to the interpreted serializer` | The build is damaged, or the worker could rewrite it. The line says which. |

In the last two cases the application still answers, through the interpreted serializer.

**Compile again after every change to a DTO.** An outdated build serves the DTO as it was. Keep the command in the image
build, next to `composer install --no-dev`, and never run it by hand on a server.

To turn AOT off, unset the flag. The files can stay.

## 4. Leave the compiled container

`container:compile` and `route:compile` are deprecated since `0.1.0-beta8` and removed in `1.0.0-RC1`. Until then they
work, and each run says so on the error output. An application that used them loses nothing: the kernel built every
service itself anyway, and no framework code read the route file.

1. Take both commands out of the image build, the deployment scripts and `bin/waffle` (`ContainerCompileCommand`,
   `RouteCompileCommand`).
2. Delete the files they wrote: `var/cache/CompiledContainer.php` and `var/cache/routes.trie.php`, or the paths you gave
   them. A container compiled by beta7 stops the boot with a fatal error if it is still there with `WAFFLE_AOT=1`.
3. Keep `WAFFLE_AOT=1` only if you compile normalizers (step 1). Without them, unset it.

See the [AOT reference](../reference/aot.md) for each class and command, and the
[serializer reference](../reference/serializer.md) for the generated code.

> *Verified for Waffle Framework 0.1.0-beta8 running on PHP 8.5.14+.*
