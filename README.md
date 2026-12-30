# Spring Boot Tools for Claude Code and Codex

[![Release](https://img.shields.io/github/v/release/alefiengo/spring-boot-tools)](https://github.com/alefiengo/spring-boot-tools/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A migration from Spring Boot 3 to 4 can compile, start and still change the JSON
your API returns. This plugin gives Claude Code and Codex guidance for catching
changes like that, and tools for building, testing and reviewing Spring Boot
applications.

It provides 16 shared skills and seven MCP tools. Claude Code additionally loads seven specialist agents and five hooks.

## Example: a migration that passes the build

Ask for the migration in plain words:

```text
Migrate this project from Spring Boot 3 to 4. Before editing anything, list
what will break and what will change without an error.
```

The [migration skill](skills/spring-boot-3-to-4-migration/SKILL.md) sends Claude
to compare real responses, because a passing build is not enough. These come
from the same `GET /orders/1` in a small sample API, with `createdAt` removed:

```text
Before, Spring Boot 3.5.16
{"id":1,"customer":"Ada","status":"NEW"}

After the OpenRewrite recipe, 4.0.11: builds and starts, but null fields appear
{"customer":"Ada","id":1,"note":null,"status":"NEW"}

After the skill's fix, 4.2.1
{"customer":"Ada","id":1,"status":"NEW"}
```

The application's `ObjectMapper` bean no longer configures the responses in
Boot 4; the skill says to define a `JsonMapper` bean instead. It also covers two
other problems reproduced in that sample on 4.2.1:

- With only `flyway-core`, the application starts without running its migrations.
  The first request fails with `Table "ORDERS" not found`.
- `spring-boot-starter-amqp` no longer brings `RabbitTemplate`, so the code stops
  compiling. The replacement is `spring-boot-starter-rabbitmq`.

These results were recorded on 2026-12-30 by applying the skill's steps by hand.
They are not a model transcript or an evaluation result.

## Install

You need Node.js 22 or newer, Python 3.11 or newer and a JDK on Linux, macOS or
WSL; see [Requirements](#requirements). For Claude Code, run:

```bash
claude plugin marketplace add https://github.com/alefiengo/spring-boot-tools
claude plugin install spring-boot-tools@spring-boot-tools-marketplace
```

Then start `claude` in your Spring Boot project and ask for what you need. To
review your current changes, use `/spring-boot-tools:sb-pr-review`. For Codex,
follow [its setup](#codex).

If the plugin helps you, consider giving the repository a star.

## Requirements

- Node.js 22 or newer and npm for the MCP server (Node 20 reached end of
  life on 2026-04-30).
- Python 3.11 or newer and Bash on Linux, macOS or WSL.
- A JDK compatible with the application and its Maven or Gradle wrapper.
  A global build-tool installation is used when no wrapper is available.
- Optional Java diagnostics: an installed Eclipse JDT Language Server with
  its `jdtls` launcher on `PATH`.

Skills target Spring Boot 4 applications and include migration guidance for
Boot 3 projects. Inspect the application's build before selecting dependency
versions or adapting examples.

## Installation details

### Claude Code marketplace

Claude Code installs the MCP dependencies itself when it copies the plugin
from a marketplace: `package.json` and `package-lock.json` sit at the plugin
root, where its automatic installer looks. If the install is skipped or
fails, `/plugin` shows a note and the MCP server cannot start; run `npm ci` in
the installed plugin root
(`~/.claude/plugins/cache/spring-boot-tools-marketplace/spring-boot-tools/<version>/`)
and `/reload-plugins`. A team can enable the plugin in its application's
`.claude/settings.json`:

```json
{
  "enabledPlugins": {
    "spring-boot-tools@spring-boot-tools-marketplace": true
  }
}
```

The plugin registers its MCP server, hooks and optional Java language server
from `.mcp.json`, `hooks/hooks.json` and `.lsp.json`.

### Local checkout

Clone the plugin and install its server dependencies:

```bash
git clone https://github.com/alefiengo/spring-boot-tools ~/dev/spring-boot-tools
npm ci --prefix ~/dev/spring-boot-tools
cd /path/to/your/spring-project
claude --plugin-dir ~/dev/spring-boot-tools
```

With `--plugin-dir` or a marketplace added from a local path, the plugin loads
in place and nothing is installed for you, so the `npm ci` step is required.

### Installation doctor

Check a local installation without changing it:

```bash
python3 /absolute/path/to/spring-boot-tools/scripts/install-doctor.py \
  --workspace /absolute/path/to/application --project /absolute/path/to/application
```

Add `--json` for structured diagnostics. The doctor checks local prerequisites,
registrations and workspace selection; it does not install packages, change
host configuration, contact services or execute builds.

### Codex

Codex uses the same MCP implementation, a local executor and the bundled
launcher. It does not load the Claude hooks or agents, so its verification is
explicit and does not depend on Claude's Stop hook. Install the dependencies
with `npm ci --prefix /absolute/path/to/spring-boot-tools` and register a local
marketplace as described in [Codex support](docs/codex.md), which also covers
configuration and host differences. Then start Codex in the application
workspace:

```bash
node /absolute/path/to/spring-boot-tools/codex/run.mjs -C /absolute/path/to/application
```

Starting bare `codex` does not work unless `SBT_PLUGIN_ROOT` is set to the
absolute plugin path. The manifests were validated with Claude Code 2.1.322 and
the Codex protocol checks ran against Codex CLI 0.167.0; other versions have
not been verified.

### Configuration

Plugin options (set them when the plugin is enabled; `options` needs Claude
Code 2.1.271 or newer):

| Option | Values | Default | Effect |
|---|---|---|---|
| `app_port` | 1-65535 | 8080 | Default application port for Actuator and runtime OpenAPI inspection (MCP server) |
| `stop_verification` | `verify`, `compile`, `off` | `verify` | Build check when Claude stops: Maven `verify` / Gradle `check`, Maven `compile` / Gradle `classes` (never counts as a full verification), or none |
| `stop_timeout_seconds` | 30-600 | 300 | Time limit for that build (the Stop hook itself allows 660 s) |

Defaults reach the two consumers differently (verified with Claude Code
2.1.330). The MCP server receives `app_port` through `${user_config.app_port}`
in `.mcp.json`, and that substitution does receive the default 8080 when the
option was never configured; the server also falls back to 8080 if the variable
is absent or empty. Hooks do not get that treatment: for a hook, an option that
was never configured has no default, `${user_config.KEY}` fails with "Plugin
option ... isn't set" and `CLAUDE_PLUGIN_OPTION_<KEY>` is not exported.
Shell-form hook commands, which this plugin uses, reject `${user_config.*}`;
Claude Code substitutes it only in exec-form hook `args`, MCP/LSP configuration
and skill/agent content. The Stop hook therefore reads the environment
variables itself, treats an absent or empty value as the default and, for an
invalid value, shows a notice and uses the default. Project build files
determine the build tool and dependency versions.

## Update to v0.5.1

The [v0.5.1 release](https://github.com/alefiengo/spring-boot-tools/releases/tag/v0.5.1)
updates the migration guidance to Spring Boot 4.2 and has no compatibility
changes from v0.5.0. In Claude Code, update the plugin with:

```bash
claude plugin marketplace update spring-boot-tools-marketplace
claude plugin update spring-boot-tools@spring-boot-tools-marketplace
```

When updating from a version older than v0.5.0, see the
[v0.5.0 release](https://github.com/alefiengo/spring-boot-tools/releases/tag/v0.5.0)
and the [changelog](CHANGELOG.md) for compatibility changes:

- Node.js 22 or later is required; the installation doctor rejects older
  versions. Update Node.js before updating the plugin.
- The static `openapi_endpoints` inventory returns `version: null` instead of
  `"1"` for paths without a `/v<N>` segment.
- `run_tests` with `testClass` in a Gradle multi-project build requires
  `module`, and `check_migrations` status is Maven-only.
- A fifth hook, `session-baseline`, runs at session start. The Stop hook skips
  verification when nothing changed during the session (never on a tree whose
  last check failed) and is configurable with `stop_verification` and
  `stop_timeout_seconds` (see [Configuration](#configuration)).
- `guard-secrets` asks before writing local `.env` files and detects more
  credential formats, so some edits it allowed before are now denied.

After updating, restart the host so it reloads the manifests, hooks and MCP
server. The MCP dependencies changed in v0.5.0: a marketplace update installs
them automatically, while a checkout used with `--plugin-dir` needs `npm ci` in
its root. Then use the installation doctor above to check the bundle and
workspace. Do not copy hook registrations from an older version into the
updated installation. When updating from a version older than v0.4.0, also
read the [v0.4.0 release](https://github.com/alefiengo/spring-boot-tools/releases/tag/v0.4.0)
notes.

## Skills

Claude selects skills from their descriptions and the request context. Each
skill lives in `skills/<name>/SKILL.md`.

| Skill | Purpose |
|---|---|
| `spring-boot-initializr` | Initialize an explicitly requested new project without overwriting existing work |
| `spring-boot-api-contracts` | REST contracts, error responses and OpenAPI |
| `spring-boot-build-run` | Build, startup, profiles and troubleshooting |
| `spring-boot-ci` | Build gates, scans and image publication in CI |
| `spring-boot-codegen` | Controllers, services, entities, repositories and DTOs |
| `spring-boot-contract-testing` | Pact and Spring Cloud Contract workflows |
| `spring-boot-database` | Flyway, persistence mappings and SQL |
| `spring-boot-docker` | Images, Compose, persistence and container startup |
| `spring-boot-load-testing` | Gatling, k6 and measurable acceptance criteria |
| `spring-boot-modulith` | Module boundaries and architecture verification |
| `spring-boot-observability` | Logs, metrics, traces and Actuator diagnostics |
| `spring-boot-performance` | Query behavior, pools, caching and measurement |
| `spring-boot-security-hardening` | Authentication, authorization, cookies and CSRF |
| `spring-boot-testing` | Unit, slice and integration tests |
| `spring-boot-3-to-4-migration` | Staged migration from Spring Boot 3 to 4 |
| `sb-pr-review` | Relevant reviewers, one verification gate and a shared verdict |

For example, ask Claude to design an API, investigate slow queries or write
tests for a specific behavior. With `/spring-boot-tools:sb-pr-review`, Claude
selects the relevant reviewers for the current changes and coordinates a
verification gate.

To create a project, explicitly ask, for example:

```text
Initialize a new Spring Boot project in /path/to/new-service with Maven,
Java and the web dependency. Use currently available Initializr options.
```

The initializer checks the active workspace and destination for an existing
Maven/Gradle project context before contacting Spring Initializr. It never
re-scaffolds an existing application, overwrites nonempty destinations or
runs generated builds. See the initialization skill for supported targets.

## Specialist agents

| Agent | Responsibility | Output permissions |
|---|---|---|
| `sb-architect` | Domain design, boundaries and implementation planning | Read-only; returns the design document as its final message |
| `sb-api-designer` | Routes, payloads, errors and API contracts | Read-only; returns the contract document as its final message |
| `sb-code-reviewer` | Correctness, security and maintainability | Read-only |
| `sb-runtime-reviewer` | Transactions, query paths, concurrency and N+1 | Read-only |
| `sb-migration-reviewer` | Migration history, compatibility and locking | Read-only |
| `sb-docker-reviewer` | Packaging, persistence, startup and CI | Read-only |
| `sb-test-writer` | Tests tied to observable behavior and risks | Test sources and fixtures |

`sb-test-writer` has `Write` and `Edit` tools with no technical path
restriction: its limit to test sources and fixtures is enforced only by its
instructions, so review its changes before use. The other agents lack write
tools.

Ask for an agent by name when a specific role is useful. Design before
implementation; select reviewers from the changed behavior. The caller
supplies reviewers with diffs and build results. Changes confined to prose
need no application build or application reviewers.

## MCP tools

Build execution and verification share one runtime so hooks and tools can
coordinate their work.

| Tool | Responsibility |
|---|---|
| `initialize_project` | Generate a project through Spring Initializr into an absent target; refuse existing project contexts, targets and destination paths that contain a symbolic link (the error names the component) |
| `analyze_project` | Discover projects/modules, declared dependencies, configuration and persistence mappings; unparseable YAML documents are reported in `warnings` (path, position and a fixed error category, never configuration text) instead of failing the inventory |
| `run_build` | Execute controlled Maven/Gradle tasks with module/profile scope |
| `run_tests` | Run tests and summarize fresh XML reports and failures; `testClass` filters need `module` in a multi-project Gradle build, and a Maven filter that executes no test returns `ok: false` |
| `check_migrations` | Inspect migration names, versions, ordering and SQL risks; explicitly request database status (Maven only; Gradle projects get an explanation) |
| `openapi_endpoints` | Inspect static mappings or runtime OpenAPI and compare them; static `version` is `null` unless the path has a literal `/v<N>` segment |
| `actuator_health` | Inspect health, readiness and liveness with access diagnostics |

A test filter that executes nothing is reported, not passed. Maven filters add
`-Dsurefire.failIfNoSpecifiedTests=false` so unrelated reactor modules do not
fail the run, then the runtime checks fresh reports and returns `ok: false`
with the real exit code when no test ran. Gradle rejects a filter that matches
nothing in a task, so in a multi-project build pass `module`. A build that
exceeds its timeout or is cancelled receives SIGTERM and up to 750 ms to clean up
(the wait ends early when the build tree has exited), then SIGKILL; stopping the
MCP server waits up to 1 s for its builds before it kills them.

Static inventories describe available source evidence. A static route that
contains an unresolved `${...}` placeholder is kept and reported once per file
and placeholder in `warnings`; in `compare` such routes appear under
`comparison.unresolved`, and runtime OpenAPI paths that could match by method
and literal fragments appear under `comparison.unresolvedRuntime`, instead of
being counted as differences. Runtime endpoints and
configured database inspection provide additional evidence when requested.
`actuator_health` and `openapi_endpoints` only contact the local application
(`localhost`, `127.0.0.0/8` or `::1`); another host is rejected. A 5xx response
body that is not a health document is not returned, and ports that the fetch
standard blocks (for example 6666 or 10080) cannot be inspected over HTTP.

## Automatic hooks

| Hook | Event | Behavior |
|---|---|---|
| `guard-secrets` | Before Write/Edit | Inspect proposed configuration, Compose and `.env` files for newly introduced hard-coded credentials, credentials in URLs, AWS/GitHub/Slack tokens and private-key blocks; denies in application configuration, Compose files and `.env.example`-style templates; asks for confirmation for local `.env`, `.env.*` and `*.env` files and in test paths |
| `guard-ddl` | Before Write/Edit | Reject newly introduced destructive Hibernate schema settings outside recognized development configuration; `src/test/**`, `*-test.*` and `application-test*` are exempt |
| `lint-migration` | After Write/Edit | Check migration names and flag destructive SQL |
| `session-baseline` | SessionStart (`startup`, `clear`) | Record the project input fingerprint for the new session so Stop can skip verification when nothing changed; silent on any error |
| `verify-on-stop` | Stop | Per `stop_verification` / `stop_timeout_seconds`, run or reuse an equivalent successful Maven verify / Gradle check, or skip silently when inputs are unchanged since the session started; when Claude is already continuing because of a Stop hook it reports the result without blocking again; a block names the inputs that changed |

The edit guards compare the proposed content with the current file, so an
unrelated edit is not blocked by a value that was already there; only a
literal the edit introduces is flagged. Discovery errors other than "no
project found" (for example an untrusted directory) are reported as a notice
instead of being skipped silently.

`guard-secrets` is a heuristic over a few file types. It does not inspect Java
sources (`String password = "..."`), JSON, XML or other file types. Of a
multi-line YAML scalar only the first line is checked; URLs whose password
contains an unencoded `/` or `@` and JDBC `;password=...` parameters are not
detected; only the listed token formats are recognized; and comments are
checked for tokens only, not for keys or URLs. Values such as `password` or
`secret` are not treated as placeholders. In `.env` files a single-quoted value
is literal, so `'${VAR}'` is flagged like any literal, also as the password of a
URL; a block scalar after a credential key is checked by its first content line: with
the indicator (`|` or `>`) on the key's line it is always flagged, with the
indicator on the next line the content is classified like an ordinary value (a
placeholder is allowed); the finding includes that content line, so editing only
the body of an existing block is detected;
`classpath:` and `file:` references under `private-key`, `signing-key` or
`credentials` are exempt on either line. Under test
paths (`src/test/**`, `*-test.*`, `application-test*`) Spring configuration,
Compose files and `.env` templates ask instead of deny. Keep independent secret
scanning.

The Stop hook skips verification when the project fingerprint equals the one
`session-baseline` recorded when the session started (stored under
`~/.cache/spring-boot-tools/build-<hash>/sessions/`, or the per-uid private
`spring-boot-tools-<uid>` directory in the temporary directory when the runtime
falls back to it; at most 64 per project).
`resume`, `fork` and `compact` do not record a new baseline. A resumed or
compacted session keeps the baseline recorded when it started, so it can still
skip when nothing changed; a forked session has a new ID and no baseline, so it
always verifies.
Stop never skips when the current fingerprint equals a failure recorded for the
project: the last `verify` and the last `compile` Stop check that failed, timed
out or blocked because inputs changed are kept separately in
`stop-unverified.json` (the project's private state directory, updated under an
exclusive lock with a 5-second wait). A compile result never replaces or clears
the `verify` entry; a passing `verify` clears both, a passing `compile` only the
`compile` entry, and failures recorded by a concurrent Stop after a passing
build started are kept. An unreadable, undecodable or locked record never allows
a skip.
It can still skip a tree that changed outside Claude Code after the last Stop check and was never verified.
A baseline that cannot be recorded or read means Stop verifies as before.

Verification reuse requires matching project inputs, task, module and
profiles. Failed/cancelled builds and compile/test-only results cannot satisfy
a full verification gate. Explicit reruns can force execution. The input
fingerprint ignores host and session identity (`CLAUDE_*`, `CODEX_*` and
`HERDR_*` variables; `CLAUDECODE`, `AI_AGENT`, `GIT_EDITOR`,
`COREPACK_ENABLE_AUTO_PIN`, `WSL_INTEROP`, `WARP_TERMINAL_SESSION_UUID`;
terminal, multiplexer, SSH and VS Code IPC handles) and, only when Git tracks the
project's build descriptors and wrappers, untracked files that Git ignores, so a
hook and an MCP call from different sessions can share a result. Sources under
`src/`, build configuration (`pom.xml`, `build.gradle*`, `settings.gradle*`,
`gradle.properties`, `.mvn/**`, `gradle/**`), Spring Boot's default
configuration files (`application*.{yml,yaml,properties}` at each module root,
in `config/` and its immediate subdirectories) and wrappers stay inputs even when
ignored; other ignored files, such as a local `.env` outside `src/`, do not
invalidate reuse. When Git cannot report ignored files, or does not track those
files, the runtime falls back to counting them. Unreadable subtrees inside
ignored directories are skipped, and a walk of more than 100 000 entries
disables reuse (the build still runs). When inputs differ the result lists up to 20
`changedInputs` (with `changedInputsTruncated`). The shared
runtime serializes plugin builds for a project and captures test reports
inside that lock.

The former `post-edit-compile` marker hook has been removed: Stop and MCP
verification inspect current fingerprints directly, including edits made
outside the host's Write/Edit tools. No compilation runs after every edit.

## Evidence and evaluation

The repository records no behavioral evaluation results, and no live
comparative effectiveness or cost-saving result is claimed. The
[capability matrix](docs/capability-matrix.md) covers host differences and the
distinction between functional tests and measured usefulness. The
[component evidence inventory](docs/component-evidence.json) distinguishes
functional coverage from measured model benefit. The
[evaluation methodology](docs/evaluation-methodology.md) explains offline
baseline/full/component preparation, provenance and separate generation/judging
metrics.

## Repository validation

GitHub Actions and automatic Dependabot updates are disabled for this
repository. Changes are validated locally before merging;
`scripts/validate-local.sh` runs the deterministic checks and prints an
environment header for pull requests. See [CONTRIBUTING.md](CONTRIBUTING.md)
for those checks, Java examples, real Maven/Gradle fixtures and dependency
audits. Linux and WSL2 are exercised; macOS is unverified. No hosted check is
required to merge. The shipped CI skill remains available for application projects.

## Repository layout

Versioned top-level directories and configuration files:

| Path | Contents |
|---|---|
| `.claude-plugin/` | Plugin and marketplace manifests |
| `.codex-plugin/` | Codex compatibility manifest |
| `codex/` | Codex MCP configuration and workspace-preserving launchers |
| `.github/` | Issue forms and PR template |
| `agents/` | Specialist design, review and test-writing roles |
| `docs/` | Architecture, shared runtime behavior and operational limits |
| `evals/` | Behavioral prompts, graders, fixtures and frozen-response judge tooling |
| `hooks/` | Event registration, Bash launchers and Python hook implementation |
| `mcp-server/` | Node.js MCP server (ES module scope marker only; dependencies live in the root `package.json`) |
| `package.json`, `package-lock.json` | MCP server dependencies and lockfile at the plugin root, where Claude Code's automatic installer looks |
| `runtime/` | Shared project discovery, build execution and local gate records |
| `scripts/` | Offline installation diagnostics and the local validation runner |
| `skills/` | Task guidance in one `SKILL.md` per skill |
| `tests/` | Deterministic regression suites and executable Java/Pact/Gatling examples |
| `.gitignore` | Exclusions for local state, dependencies and generated artifacts |
| `.lsp.json` | Optional Java language-server registration |
| `.mcp.json` | MCP server launch configuration and project/user settings |

The root documentation consists of this README, `CONTRIBUTING.md`,
`SECURITY.md`, `CHANGELOG.md`, `AGENTS.md` and `LICENSE`. Generated dependencies, caches and evaluation
reports are excluded from version control.

See [CONTRIBUTING.md](CONTRIBUTING.md) for validation and development,
[evals/README.md](evals/README.md) for model evaluations, and
[SECURITY.md](SECURITY.md) for security reporting and trust boundaries.
The project is licensed under the [MIT license](LICENSE).

See the [changelog](CHANGELOG.md) for release changes and compatibility notes,
the [release procedure](docs/releases.md) for publication and local evidence,
and the [v0.1.0-baseline audit from 2026-10-31](docs/audit-2026-10-31.md) for
its findings, validation and coverage limits (historical; counts in it predate
later releases).
