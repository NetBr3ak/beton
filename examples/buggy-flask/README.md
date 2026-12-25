# buggy-flask

A small Flask app with one bug planted on purpose. Use it to try BETON without
setting up a real project.

## The bug

`is_token_valid(now_ts, expiry_ts)` in `app.py` accepts a token whose expiry is
exactly equal to the current second. It should reject it.

The existing tests in `tests/test_app.py` pass because none of them checks that
case. The demo asks Claude to add the missing test.

## Try it without BETON first

```bash
git clone https://github.com/NetBr3ak/beton.git
cd beton/examples/buggy-flask
python3 -m venv .venv
. .venv/bin/activate
python3 -m pip install flask pytest
pytest -q
```

Both tests pass.

## Then try it with BETON installed

Start Claude Code from this same terminal, so that BETON finds pytest, and ask:

> There's an off-by-one in `is_token_valid`. Tokens that expire at exactly
> "now" are still accepted. Add a regression test that catches it, then fix
> the bug.

Expected steps:

1. The `localize` subagent narrows in on `app.py` and the comparison operator.
2. Claude writes a new test asserting `is_token_valid(100, 100) is False`.
3. The `PostToolUse` verifier runs the new test on top of the buggy code and
   the test fails. BETON returns the failure to Claude.
4. Claude changes `<=` to `<` in `app.py`.
5. The verifier runs again and the test passes. If you configured the optional
   statusline, it shows `BETON ✓`.

If Claude tries to add `# noqa`, `# type: ignore`, `@pytest.mark.skip`, or to
delete a test, the `PreToolUse` guard blocks the edit before it is written.

## Limits

This is a demo, not a benchmark. `evals/swebench_mini.py` runs synthetic
scenarios with the same kinds of bugs; see [its limits](../../evals/README.md).
