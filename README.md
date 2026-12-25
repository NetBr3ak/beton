# BETON

[![tests](https://github.com/NetBr3ak/beton/actions/workflows/tests.yml/badge.svg)](https://github.com/NetBr3ak/beton/actions/workflows/tests.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Po polsku](README.pl.md)

BETON is an open-source plugin for Claude Code. After each edit it runs the linter, the type checker and the related tests, and sends errors back to Claude, so a mistake shows up while the change is still small. It also rejects common shortcuts, such as `# noqa`, `@ts-ignore` and skipped tests, before they are written.

It supports Python, TypeScript, JavaScript, Rust and Go. Not every language has all three checks: see [Checks](#checks).

Version 0.3.2, released on 26 November 2026 ([release notes](https://github.com/NetBr3ak/beton/releases)).

Limits to know before you install it:

- The check runs after the edit. It does not undo the edit.
- It covers the `Write`, `Edit` and `MultiEdit` tools. It does not check files written through Bash.
- If a tool is not on your `PATH`, its check is skipped without a message and counts as passed. JavaScript and TypeScript tests are the exception: without bun, BETON calls Vitest through `npx`, and a missing Vitest is reported as a failure.
- The default time limits are 4 seconds for lint, 5 for type checks and 8 for tests. A check that takes longer counts as a failure. You can [raise the limits](#configuration).
- It is not a security sandbox or proof that a change is correct. Keep the full test suite in CI.

## Install

You need Claude Code with plugin support, Bash, Python 3.11 or later and Node.js.

```bash
claude plugin marketplace add https://github.com/NetBr3ak/beton
claude plugin install beton@beton
```

Restart Claude Code after installing. Install the linters, type checkers and test runners of your project separately, because BETON does not download them. `/beton` shows whether ruff, mypy, pytest, eslint, tsc, bun and vitest are on your `PATH`.

From a clone, use `claude plugin marketplace add "$PWD"` instead of the URL. See the [Claude Code plugin instructions](https://code.claude.com/docs/en/discover-plugins). The plugin cannot be installed in Claude chat or Cowork, because it has executables in a top-level `bin/` directory. See [plugin support by app](https://claude.com/docs/plugins/platform-support).

## Example

In this project `test_checkout.py` tests `checkout.py`, which imports `pricing.py`. An edit changes the price in `pricing.py` from 1 to 2. For Python, BETON follows the imports, so it runs `test_checkout.py` and returns the failure to Claude (shortened, with relative paths):

```text
src/shop/pricing.py: verifier errors. Fix before proceeding.
tests/test_checkout.py:3: in test_total
    assert price() == 1
E   assert 2 == 1
1 failed in 0.01s
```

A separate guard refuses shortcuts. If Claude tries to add `# noqa`, the edit does not happen (message shortened, with a relative path):

```text
BETON BYPASS REFUSED: 'noqa' pattern in src/shop/pricing.py. Fix the underlying error rather than suppressing it.
```

The order of the checks:

```mermaid
flowchart LR
    A[Proposed edit] --> B{Known bypass?}
    B -->|yes| C[Refuse before execution]
    B -->|no| D[Write file]
    D --> E[Lint]
    E -->|pass| F[Type check]
    F -->|pass| G[Related tests]
    E -->|fail| H[Return error to Claude]
    F -->|fail| H
    G -->|fail| H
```

## Checks

| Language | Lint | Type check | Tests |
|---|---|---|---|
| Python | ruff, else flake8 | mypy, else pyright | pytest |
| TypeScript | eslint | tsc with a nearby tsconfig.json | bun test, else locally installed vitest |
| JavaScript | eslint | Not run | bun test, else locally installed vitest |
| Rust | cargo clippy at a Cargo.toml repository root | Included in clippy | cargo test when matching test files are found |
| Go | staticcheck | go vet | Not run |

For Python, start with `python3 -m pip install ruff mypy pytest`. For TypeScript and JavaScript, BETON looks for `eslint` and `tsc` on your `PATH`, not in `node_modules/.bin`. You can install them with `npm install -g eslint typescript`. Keep their configuration files and Vitest in the project. An installed checker with invalid configuration reports a failure. ESLint runs only when an `eslint.config.*` or `.eslintrc*` file exists in the edited file's directory or above it. tsc checks the whole project, but BETON reports only errors in the edited file, matched by its full path. Errors in other files are left to the test run and CI.

Python discovery follows direct and transitive imports, including dependencies of `conftest.py`. It does not resolve dynamic imports or custom pytest naming rules.

BETON also matches tests by `test_NAME.EXT`, `NAME_test.EXT`, `NAME.test.EXT` or `NAME.spec.EXT`. Editing a matching test file runs that file. Discovery stops at the nearest project file, such as `pyproject.toml`, or at the Git root. The post-edit hook runs tests only inside a Git working tree. It does not run the full suite for every edit.

## Guard and legitimate test removal

The guard checks new text for suppression comments and skip or focus markers. It also checks Bash commands that remove or move conventionally named test files. These are text and syntax checks, not a complete defence against an agent that deliberately avoids the rules.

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
| `BETON_VERIFY_TIMEOUT` | `8` | Older name for the test timeout, used when `BETON_TEST_TIMEOUT` is not set |
| `BETON_PAYLOAD_BUDGET` | `2400` | Maximum length of the error text in characters. Longer text is shortened in the middle. |

Defaults come from `hooks/post-tool-verify.sh`. The outer Claude Code hook timeout also bounds the chain, so raising stage limits alone does not extend it. A nonzero checker status, including timeout, is a failure even without output. A timeout message names the stage, its limit in seconds and the variable that raises it.

Mode can also be set in `$XDG_CONFIG_HOME/beton/config.json`, or `~/.config/beton/config.json`, with `{"mode":"off"}`. A valid environment value takes precedence.

## Uninstall

To uninstall from the default user scope:

```bash
claude plugin uninstall beton@beton
claude plugin marketplace remove beton
```

If you installed into a project or local scope, pass the same `--scope` to uninstall. Uninstalling does not remove BETON's counters and last-file state under `~/.claude/`. Remove any manually configured statusline separately. No install or uninstall command changes your project source files.

## Standalone command

You can use the search for related Python tests without Claude Code. This command does not install the plugin or its hooks. Install the wheel from [release v0.3.2](https://github.com/NetBr3ak/beton/releases/tag/v0.3.2):

```sh
pip install https://github.com/NetBr3ak/beton/releases/download/v0.3.2/beton_checks-0.3.2-py3-none-any.whl
beton affected path/to/source.py
```

It needs Python 3.11 or later and prints one test path per line. The package is not on PyPI, npm or crates.io, so `pip install beton-checks` does not work.

The release also has an npm archive, which needs Node.js 22.13 or later and includes the plugin for use with `claude --plugin-dir`. See [installation, checksums and limits](packaging/README.md#install-from-the-github-release).

## Skills and utilities

`beton-swebench` asks Claude to find a bug, reproduce it, fix it and validate the result. The plugin adds the text of this skill to every Claude Code session at the start, unless the [mode](#configuration) is `off`. The prompt guides the model; hooks do not prove that Claude followed these steps. `localize` and `repo-map` are optional subagents.

From a clone, you can also run:

```bash
bash bin/repo-map . --budget 1800
python3 bin/beton-session-stats --project "$PWD"
python3 bin/beton-stats summary
```

The session utility reports usage from local Claude Code logs, not a provider bill. Its cache-hit ratio is cache-read tokens divided by all input tokens.

`hooks/statusline.sh` renders the last check and daily counters. Counters reset at local midnight, not after a rolling day. This optional integration needs manual configuration in Claude Code user settings. The plugin does not configure it. If you already have a statusline, do not overwrite it. The [statusline documentation](https://code.claude.com/docs/en/statusline) explains how to compose a command using a stable path to your clone.

## Demo and tests

[The Flask demo](examples/buggy-flask/README.md) has one bug planted on purpose: it accepts a token that expires at the current second. It is not a benchmark. Its README explains how to add a failing test and fix it.

Run the offline checks from a fresh clone:

```bash
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install ruff mypy pytest pyyaml
bash scripts/check.sh
```

Node.js is required. ESLint and TypeScript enable additional checker tests. CI installs them and runs the same command. The runner returns a failure if any check fails. See [CONTRIBUTING.md](CONTRIBUTING.md) for the test layout.

The [eval scripts](evals/README.md) include synthetic bug scenarios and optional API experiments. No model-response snapshots or measured model-quality claims are published here. The offline dry run checks that the planted bugs fail their oracle tests; it does not measure model performance. API experiments require a separate SDK install and incur provider charges. CI makes no model API calls.

## Sources and licence

The bug-finding steps draw on [Agentless (Xia et al., 2024)](https://arxiv.org/abs/2407.01489). The hooks follow [Anthropic's hook reference](https://code.claude.com/docs/en/hooks).

Code, synthetic scenarios and documentation are distributed under [MIT](LICENSE).
