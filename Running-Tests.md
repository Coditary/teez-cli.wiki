# Running Tests

```bash
teez run <path> [options]
```

`teez` discovers the appropriate runner, builds the underlying command (e.g. `pytest`, `ctest`, `teez worker`), streams output, and returns a CI-friendly exit code.

## Basic examples

```bash
teez run .                          # current directory
teez run tests/integration          # specific folder
teez run build                      # CTest build dir (with ctest runner)
```

## Output modes

| Flags | Behavior |
|-------|----------|
| *(default)* | Live terminal UI with status band |
| `--simple` | Plain scrolling output |
| `--json` | Single JSON summary at end |
| `--progress --json` | NDJSON stream (one event per line) |

See [[Output Modes]] for event shapes and IDE integration.

## Collect coverage during run

```bash
teez run . --with-coverage
```

Runs via the plugin's coverage path when supported (e.g. pytest with coverage plugin). Use [[Coverage]] to export results afterward.

## Update worker snapshots

```bash
teez run . --update-snapshots
```

Rewrites golden snapshot files for worker tests that use `t.assert_snapshot`. Equivalent to setting `TEEZ_UPDATE_SNAPSHOTS=1`.

## Test reports

Write results to a file after the run:

```bash
teez run . --report junit --report-output reports/junit.xml
teez run . --report json --report-output reports/results.json
```

Supported reporters: `json`, `junit`. Profile-based defaults are configured in `teez.config.lua` (see [[Test Reports]]).

## Parallel projects

When `projects` is set in config and you run from the config root, teez iterates all listed paths. Failures in any project yield a non-zero exit code.

## Multiple runners

When several runners match the same directory and `parallel_runners` is `true` (default), teez may run them concurrently. Pin a single runner with explicit `plugins` in config:

```lua
return {
    plugins = { "pytest" },
}
```

## Exit behavior

| Result | Exit code |
|--------|-----------|
| All passed | `0` |
| Test failure or runtime error | `1` |
| Ctrl+C / SIGINT | `130` |

See [[Exit Codes]].

## Tips

- Use `teez discover <path>` before `run` to verify the matched runner.
- Use `teez list <path> -f 'integration'` to preview filtered tests.
- In CI, prefer `--profile ci --report junit` over parsing terminal output.
