# BETON

[![tests](https://github.com/NetBr3ak/beton/actions/workflows/tests.yml/badge.svg)](https://github.com/NetBr3ak/beton/actions/workflows/tests.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Po polsku](README.pl.md)

BETON is a Claude Code plugin that runs lint, type checks and affected tests after `Write`, `Edit` and `MultiEdit`. It sends failures back to Claude so the next change can address them. A separate guard rejects common shortcuts, such as `# noqa`, `@ts-ignore` and skipped tests, before the tool runs.

The post-edit hook does not undo a write or prevent that write from happening. For Python edits, BETON also follows local imports. For example, editing `pricing.py` can run `test_checkout.py` even though the names differ. Checks whose tool is not installed are skipped. BETON is a feedback loop, not a security sandbox or proof that a change is correct.

The plugin targets Claude Code. Its top-level `bin/` executables prevent
installation in Claude chat and Cowork. See [plugin support by app](https://claude.com/docs/plugins/platform-support).

```mermaid
flowchart LR
    A[Proposed edit] --> B{Known bypass?}
    B -->|yes| C[Refuse before execution]
    B -->|no| D[Write file]
    D --> E[Lint]
    E -->|pass| F[Type check]
    F -->|pass| G[Affected tests]
    E -->|fail| H[Return error to Claude]
    F -->|fail| H
    G -->|fail| H
```

## Install

For the standalone Python test-discovery command, install the tested wheel
from [release v0.3.2](https://github.com/NetBr3ak/beton/releases/tag/v0.3.2).
For npm and checksum verification, see the [release installation guide](packaging/README.md#install-from-the-github-release):

```sh
pip install https://github.com/NetBr3ak/beton/releases/download/v0.3.2/beton_checks-0.3.2-py3-none-any.whl
```

After the package is published on a registry, use one package manager:

```sh
pip install beton-checks
npm install --global beton-checks
cargo install beton-checks
```

Each installs `beton affected path/to/source.py`. These are alternatives, not
three required steps. Every distribution requires Python 3.11 or later; npm
also requires Node.js 22.13 or later. They do not enable Claude Code hooks.
The npm archive includes the plugin for explicit use with `claude --plugin-dir`.
See [standalone command usage and limits](packaging/README.md).

### Claude Code plugin

Requires Bash, Python 3.11 or later, Node.js and a Claude Code version with plugin support. Install the checkers used by your project separately. BETON does not download them.

```bash
claude plugin marketplace add https://github.com/NetBr3ak/beton
claude plugin install beton@beton
```

Restart Claude Code after installing. From a clone, use `claude plugin marketplace add "$PWD"` instead of the URL. See the [Claude Code plugin instructions](https://code.claude.com/docs/en/discover-plugins).

To uninstall from the default user scope:

```bash
claude plugin uninstall beton@beton
claude plugin marketplace remove beton
```

If you installed into a project or local scope, pass the same `--scope` to uninstall. Uninstalling does not remove BETON's counters and last-file state under `~/.claude/`. Remove any manually configured statusline separately. No install or uninstall command changes your project source files.

## Checks

| Language | Lint | Type check | Tests |
|---|---|---|---|
| Python | ruff, else flake8 | mypy, else pyright | pytest |
| TypeScript | eslint | tsc with a nearby tsconfig.json | bun test, else locally installed vitest |
| JavaScript | eslint | Not run | bun test, else locally installed vitest |
| Rust | cargo clippy at a Cargo.toml repository root | Included in clippy | cargo test when matching test files are found |
| Go | staticcheck | go vet | Not run |

For Python, start with `python3 -m pip install ruff mypy pytest`. For TypeScript, install and configure ESLint, TypeScript and your test runner in the project. An installed checker with invalid configuration reports a failure. ESLint runs only when an `eslint.config.*` or `.eslintrc*` file exists in the edited file's directory or above it. tsc checks the whole project but blocks only on errors in the edited file, matched by its full path; errors in other files are left to the test run and CI.

Python discovery follows direct and transitive imports, including dependencies of `conftest.py`. It does not resolve dynamic imports or custom pytest naming rules. Keep the full suite in CI.

BETON also matches tests by `test_NAME.EXT`, `NAME_test.EXT`, `NAME.test.EXT` or `NAME.spec.EXT`. Editing a matching test file runs that file. Discovery stops at the nearest project marker or Git root. The post-edit hook runs tests only inside a Git working tree. It does not run the full suite for every edit, and it does not verify Bash writes.

## Guard and legitimate test removal

The guard checks new text for suppression comments and skip or focus markers. It also checks Bash commands that remove or move conventionally named test files. These are text and syntax checks, not a complete defense against an adversarial agent.

Python test removal has a narrow exception:

- A simple `rm source.py test_source.py` is allowed when every test in the file uses the removed source. Removing unrelated source does not qualify. A test that also reaches retained local code stays protected, whether it uses that code directly or through the module's helpers, constants, fixtures or its test class.
- To remove a Python test function, remove its directly imported source definition first. The guard compares source definitions with Git `HEAD`. Then remove the test through `Edit`, `Write` or `MultiEdit` in the same uncommitted change.
- Removing a test alone or renaming it without removing its source is rejected.

The exception resolves `from module import symbol` and `import module` for modules and package `__init__.py` files next to the test, at the project root or under `src/`. It covers Python test functions and methods named `test_*`. A test stays protected when it uses a relative import, a fixture from `conftest.py`, pytest or a plugin, or a local package the guard cannot map to a file. Other languages and compound shell deletion commands are not resolved. Review these cases yourself before using the opt-out.

To disable only the guard for a Claude Code session:

```bash
BETON_BYPASS_GUARD=off claude
```

To disable both verification hooks, launch with `BETON_MODE=off claude`. Disabled hooks do not record decisions. A string containing a suppression marker can trigger a false positive in source code; document and fixture extensions are excluded.

## Configuration

| Environment variable | Default | Meaning |
|---|---|---|
| `BETON_MODE` | `strict` | `strict` or `off` |
| `BETON_BYPASS_GUARD` | `on` | `off` disables the pre-edit guard |
| `BETON_LINT_TIMEOUT` | `4` | Lint timeout in seconds |
| `BETON_TC_TIMEOUT` | `5` | Type-check timeout in seconds |
| `BETON_TEST_TIMEOUT` | `8` | Test timeout in seconds |
| `BETON_VERIFY_TIMEOUT` | `8` | Legacy fallback for the test timeout |
| `BETON_PAYLOAD_BUDGET` | `2400` | Error-text character budget before truncation markers |

Defaults come from `hooks/post-tool-verify.sh`. The outer Claude Code hook timeout also bounds the chain, so raising stage limits alone does not extend it. A nonzero checker status, including timeout, is a failure even without output. A timeout message names the stage, its limit in seconds and the variable that raises it.

Mode can also be set in `$XDG_CONFIG_HOME/beton/config.json`, or `~/.config/beton/config.json`, with `{"mode":"off"}`. A valid environment value takes precedence.

## Skills and utilities

`beton-swebench` asks Claude to localize a bug, reproduce it, fix it and validate the result. The prompt guides behavior; hooks do not prove that Claude followed these phases. `localize` and `repo-map` are optional subagents. `/beton` lists installed verifier tools.

```bash
bash bin/repo-map . --budget 1800
python3 bin/beton-session-stats --project "$PWD"
python3 bin/beton-stats summary
```

The session utility reports usage from local Claude Code logs, not a provider bill. Its cache-hit ratio is cache-read tokens divided by all input tokens.

`hooks/statusline.sh` renders the last check and daily counters. Counters reset at local midnight, not after a rolling day. This optional integration needs manual configuration in Claude Code user settings. The plugin does not configure it. Do not overwrite an existing statusline. The [statusline documentation](https://code.claude.com/docs/en/statusline) explains how to compose a command using a stable path to your clone.

## Demo and evidence

[The Flask demo](examples/buggy-flask/README.md) contains an intentional expiry-boundary bug. It is not a benchmark. Its README explains how to add a failing test and fix it.

Run the offline checks from a fresh clone:

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install ruff mypy pytest pyyaml
bash scripts/check.sh
```

Node.js is required. ESLint and TypeScript enable additional checker tests. CI installs them and runs the same command. The runner returns a failure if any check fails. See [CONTRIBUTING.md](CONTRIBUTING.md) for the test layout.

The [eval scripts](evals/README.md) include synthetic bug scenarios and optional API experiments. No model-response snapshots or measured model-quality claims are published here. The offline dry run checks that the planted bugs fail their oracle tests; it does not measure model performance. API experiments require a separate SDK install and incur provider charges. CI makes no model API calls.

## Sources and license

The localization workflow draws on [Agentless (Xia et al., 2024)](https://arxiv.org/abs/2407.01489). Hook behavior follows [Anthropic's hook reference](https://code.claude.com/docs/en/hooks).

Code, synthetic scenarios and documentation are distributed under [MIT](LICENSE). No images, fonts, audio or external benchmark datasets are bundled. CI and license badges are rendered externally by GitHub and Shields.io.
