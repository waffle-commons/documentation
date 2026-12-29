# Reference: `wfl` — Waffle Local Developer CLI

`wfl` is the host-side developer CLI for the `waffle-commons` monorepo. It is a single Bash script (`bin/wfl`) that wraps `docker` / `docker compose`, `composer`, `mago`, and PHPUnit so every command runs **inside the `waffle-dev` container** — you never run PHP on the host (per `CLAUDE.md`).

> **Scope:** This sheet documents the commands that physically exist in `bin/wfl`. Run `wfl help` for the same surface in your terminal.

## Installation

`wfl init` symlinks the script into `~/.local/bin/wfl`. If that directory is on your `$PATH`, `wfl` is then available globally:

```bash
./bin/wfl init      # init submodules, boot Docker, install git hooks, symlink wfl
```

If `~/.local/bin` is not on your `$PATH`, `wfl init` prints a warning telling you to add it to your shell rc.

## Environment

| Item | Value |
| :--- | :--- |
| Primary container | `waffle-dev` |
| Legacy container | `legacy-backend` |
| Redis container | `waffle-redis` |
| Compose file | `workspace/docker-compose.yml` |
| Active PHP profile | `workspace/docker/php/mode-active.ini` (symlink → `mode-debug.ini` or `mode-bench.ini`) |

## Command reference

The first six groups are for daily work on a component, and the last one is for the Academy's labs. Those in between
serve the framework's maintainers: the repositories, the releases and their audit, the Claude Code layer.

### Lifecycle

| Command | Description |
| :--- | :--- |
| `wfl init [--https] [--skip-docker] [--skip-composer] [--skip-ai] [--no-link]` | From a fresh clone to a working checkout: the submodules (private ones are skipped), the Docker stack, `composer install` in each component, the git hooks, and `wfl` linked into `~/.local/bin`. Safe to run again. |
| `wfl doctor [--prereqs]` | What this machine or this checkout lacks, each point with its fix. |
| `wfl build [args…]` | `docker compose build` (extra args passed through). |
| `wfl up [args…]` | `docker compose up -d` (extra args passed through). |
| `wfl down [args…]` | `docker compose down` (extra args passed through). |
| `wfl status` | Print the active PHP profile and the state of the `waffle-dev`, `legacy-backend`, and `waffle-redis` containers. |
| `wfl docker:reset` | Recreate the development stack: `compose down`, `docker system prune`, then `up --build`. The prune covers the whole machine, other projects included: every stopped container, unused network, dangling image and the build cache. The volumes stay. |

### Execution (inside the container)

| Command | Description |
| :--- | :--- |
| `wfl shell [component]` | Open a Bash shell in the container; with a component name, `cd`s into `/waffle-commons/<component>` first. |
| `wfl run [component] <cmd…>` | Run an arbitrary command in a component (if the first arg is an existing component dir) or at the monorepo root otherwise. |
| `wfl mago [component]` | Run `composer mago` (fmt + lint + analyze + guard) for a component. It runs the Mago release that `scripts/mago-pinned.sh` pins, once its archive is checked. Defaults to the component inferred from your current directory. |
| `wfl test [component] [--filter=PATTERN]` | Run `composer tests` for a component; `--filter` goes to PHPUnit. Defaults to the component inferred from your current directory. |
| `wfl igor [args…]` | Run the **monorepo-wide** Igor memory-leak / shared-state audit (`igor.sh`) across every component that declares `igor-php/igor-php`. Takes no component argument; forwards all flags verbatim (`--silent`, `--local`, `-c <component>`, `-- <igor args>`). On the host it `docker exec`s each audit into `waffle-dev`; it self-detects local mode when already inside the container. The auditor is the release in `.igor-version`, run by `scripts/igor-pinned.sh` once its archive matches `.igor-sha256`; to try another one, set `IGOR_VERSION` and `IGOR_SHA256`. |
| `wfl compare-audit [component…]` | **SEC-03 gate.** Run the timing-safe-comparison scanner (`scripts/sec03-compare-audit.php`, reusing the unit-tested `SensitiveComparisonScanner`) that bans naive `===` / `!==` on secret/token/HMAC/signature operands which must use `hash_equals()`. No args ⇒ sweeps the security-sensitive components; otherwise the named ones. Non-zero exit on any finding. |
| `wfl check:all [--with-tests]` | **DX-01.** Parallel static-gate sweep: runs `composer mago` (fmt+lint+analyze+guard) across every component that ships a mago script, bounded by `WFL_CHECK_JOBS` (default 4 — full fan-out exhausts file descriptors on the macOS/Docker share), and prints a green/red summary. `--with-tests` also runs `composer tests` per component. |

When no component is given, `wfl` infers it from your working directory (you must be inside `<repo>/<component>/…`); otherwise it asks you to pass one explicitly.

### Definition of done and coverage

| Command | Description |
| :--- | :--- |
| `wfl dod <component> [--compare-audit]` | The whole definition of done in one run: Mago with no output, the tests, coverage of 95 % or more and never below the component's floor, Igor with no KO, no known advisory. `--compare-audit` adds the SEC-03 gate. |
| `wfl dod:sweep [component…] [--compare-audit]` | The same over several components in turn (all of them by default), one verdict line each; logs in `tmp/dod-sweep/`. |
| `wfl coverage <component>` | The line coverage of the last test run. |
| `wfl coverage:gaps <component> [threshold]` | The source files below the threshold (95 by default), with the number of lines no test reaches. |
| `wfl coverage:ratchet <component…>\|--all [--dry-run]` | Raise a component's floor (`.coverage-floors`) to its last measured coverage; never lower it. |
| `wfl mutation <component> [--min-msi=N] [--ratchet]` | Mutation testing with the pinned Infection release, against the component's floor (`.mutation-floors`). |
| `wfl flake-hunt <component> [runs] [--filter=PATTERN]` | Loop PHPUnit (20 runs by default) to catch a test that fails now and then. |

### Development

| Command | Description |
| :--- | :--- |
| `wfl link <consumer> <provider>` | Add a Composer `path` repository (`../<provider>`, non-symlink) to `<consumer>/composer.json` and `composer update waffle-commons/<provider>` so the consumer builds against your **local** provider checkout. |
| `wfl unlink <consumer> <provider>` | Remove that `path` repository from `<consumer>/composer.json` and `composer update` back to the registry version. |
| `wfl sync:contracts [component\|--all]` | Copy the current `contracts/src` and `utils/src` over a consumer's vendored copies, when it passes Mago but fails its tests after a contract changed. |
| `wfl sync:demos [workspace\|skeleton\|--all]` | Refresh the framework copies in the template apps' `vendor/`, then their autoloader. |
| `wfl csrf-init [token-id]` | Generate a matching `WAFFLE_SID` cookie value and a signed `X-CSRF-Token` (HMAC over `nonce ‖ expiresAt ‖ id ‖ anon:sid`, matching the server's `anon:`/`auth:` binding) for manual API testing. Token id defaults to `_default`. Signs with the key the app uses: `WAFFLE_CSRF_SECRET` from the environment or `.env` when it has 32 bytes or more, otherwise the key derived from `APP_SECRET` (HKDF-SHA256, as `SecretFactory::csrf()` does); generates an ephemeral secret if neither is found. |
| `wfl secret-gen` | Print a fresh 32-byte (256-bit) cryptographically secure application secret, suitable for `APP_SECRET`, `WAFFLE_AUTH_SECRET` or `WAFFLE_CSRF_SECRET`. |
| `wfl xref <Symbol> [--tests]` | Every reference to a PHP symbol in the components' `src/`, vendored copies left out. |
| `wfl boot-smoke <app>` | Boot a template app's kernel without HTTP. |
| `wfl docs:coverage [check…] [--all]` | What this documentation leaves out (components, public types, commands) and what it says that the code no longer does (names, signatures, links). Read-only; no Docker. |

### PHP profile switching

The active PHP profile is a symlink that `wfl` flips, then it restarts the `waffle` service.

| Command | Description |
| :--- | :--- |
| `wfl debug` | Activate the 🐛 **debug** profile (`mode-debug.ini`: Xdebug on, JIT off) and restart the container. |
| `wfl bench` | Activate the 🚀 **bench** profile (`mode-bench.ini`: Xdebug off, JIT on) and restart the container. |

### Maintenance

| Command | Description |
| :--- | :--- |
| `wfl logs clear` | Truncate `/tmp/xdebug.log` and `/var/log/caddy/*.log` inside the container. |
| `wfl cache clear [component]` | Remove the PSR-16 framework cache (`var/cache/psr16`) for a component. |
| `wfl components` | List the known submodule components (read from `.gitmodules`). |
| `wfl help` | Print the built-in help. |

### State of the repositories

| Command | Description |
| :--- | :--- |
| `wfl changed` | The repositories with uncommitted changes. |
| `wfl sync:status [--fetch]` | Per repository: branch, uncommitted files, commits ahead of and behind `origin/main`, and whether the umbrella pins its current commit. Read-only. |
| `wfl local-only` | The commits that exist on no remote, and the age of the last backup. |
| `wfl ci:check` | What each component's CI, Dependabot and toolchain files have that differs from `component-template`. |
| `wfl ci:runs [--pushed] [--failures] [repository…]` | After a push, the GitHub Actions runs of each repository's local HEAD (or of its last pushed commit); `--failures` adds the error lines. |
| `wfl rulesets:check [repository…]` | Compare the GitHub rulesets of every public repository with the umbrella's `*-ruleset.json` files. |
| `wfl rulesets:sync [repository…]` | Create or update those rulesets to match the files. It changes the repositories' settings on GitHub. |

### Releases and supply chain

| Command | Description |
| :--- | :--- |
| `wfl pre-release [component\|--all]` | Is a component ready to be released: the definition of done, its version stamp and its CHANGELOG entry. |
| `wfl new-component <Name> <git-url> "<description>" [slug]` | Create a component from `component-template` and wire it into the umbrella. |
| `wfl monorepo:sync [--fix]` | **DX-01.** Report (or with `--fix`, align) the `waffle-commons/*` sibling version constraints each component declares, against the monorepo `self.version` convention (the template apps are out of scope). Read-only by default. |
| `wfl php:floor <release>` | Move the PHP release that every repository requires: manifests, CI, lock hashes. It commits nothing. |
| `wfl sbom <component…>\|--all` | A CycloneDX 1.5 bill of materials from `composer.lock`, in `tmp/sbom/`. |
| `wfl images:pin [--write] [--pull] [--verify]` | Report, or pin, the base and service images without a digest; `--verify` checks each pin against the image its tag names. |
| `wfl offline warm\|check\|status [component…]` | Fill the local Composer cache, then prove that the components install with the network off. |
| `wfl backup [--dest DIR] [--dry-run]` | Bundle every repository outside the checkout. |
| `wfl backup:schedule install [--at HH:MM]\|uninstall\|status` | A daily backup through a macOS LaunchAgent. |
| `wfl bench:test [module…]` | The tests of the measurement tools in `bench/`. No Docker, no network. |
| `wfl drain-check [image]` | Send SIGTERM to a FrankenPHP image under the skeleton's Caddyfile, and check that requests in flight finish and that `/readyz` answers 503. |
| `wfl rolling-restart [--path=marker\|delay\|none] [--rate=N] [--build]` | Restart two production replicas behind a load balancer, under load, and count the lost requests: none is the criterion. |

### Release audit

One run per release, in `project_system/Audits/<release>/<run>/`, which stays on the maintainer's machine.

| Command | Description |
| :--- | :--- |
| `wfl audit:init <version> […]` | Start a run: each repository's commit, the tool versions, how the work is split. |
| `wfl audit:evidence <version> [repository…]` | Run the automated tools once per repository: Mago's metrics, Psalm's taint analysis, `composer audit`, Igor, SEC-03. |
| `wfl audit:calibrate <version>` | Prepare known, fixed defects that measure what the reviewers find. |
| `wfl audit:status <version> [--json]` | What is done, and the next step. |
| `wfl audit:claims <version> <unit> [--ids a,b]` | The claims of a review without its reasoning, for a blind verification. |
| `wfl audit:assemble <version>` | Join the parts of a large ledger. |
| `wfl audit:link <version> --tickets <folder>` | Write each fix's roadmap item and ticket into the ledger. |
| `wfl audit:check <version> [--gate] [--render]` | Check the ledger against the run; `--gate` says whether the release is clear. |
| `wfl audit:sign <version> <ID> fix\|accept\|post-v1 […]` | Record the maintainer's decision on a finding, typed in their own terminal. |
| `wfl audit:fixed <version> <ID> <repository>@<commit>` | Record the commit that fixed a finding, once its fix has been checked. |
| `wfl audit:profile <version> [--profile …]` | Choose the model and the effort of the reviewers. |

### Claude Code layer

| Command | Description |
| :--- | :--- |
| `wfl ai:check [--no-claude]` | Check the skills, agents and plugins of the repository, and run its scripts' tests. |
| `wfl ai:settings [--write] [--telemetry] [--sandbox]` | Merge the hardened Claude Code settings; without `--write`, only show what would change. |
| `wfl ai:telemetry [--raw]` | A digest of Claude Code's own metrics. |
| `wfl mcp:check [--quick]` | Open a real session with each MCP server and make one read-only call. |
| `wfl wf-report <file>` | Summarise the JSON output of a workflow or an agent. |

### Academy

| Command | Description |
| :--- | :--- |
| `wfl academy:test [--lab=NAME]` | Run the Waffle Academy labs PHPUnit suite (`academy/labs`, inside the container). `--lab=NAME` (or `--lab NAME`) forwards `--filter NAME` to PHPUnit. |
| `wfl academy:solve [--lab=N_MM]` | Copy the reference solutions into the labs. |
| `wfl academy:reset` | Remove them again. |
| `wfl academy:verify` | Prove the reference solutions: copy them, run Mago and PHPUnit, remove them. |
| `wfl academy:serve [:PORT]` | Serve the sandbox app through the FrankenPHP worker (port 8000 by default). |

> **Note on `link` / `unlink`:** both take **two** arguments — the *consumer* component and the *provider* component, in that order. For example, `wfl link routing utils` makes `routing` build against your local `utils` checkout.

## See also

- [How-To: Local multi-component workflow](../how-to/local-development-workflow.md) — `link` / `unlink` / `debug` / `bench` in practice.
- [How-To: Secure a Controller](../how-to/secure-a-controller.md) — `wfl csrf-init` for testing CSRF-protected routes.
