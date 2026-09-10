# Coverage Export

The `coverage` command **converts** coverage data between formats. It does not run tests — use `teez run . --with-coverage` first (when your runner supports it), then export.

```bash
teez coverage <path> --reporter <format> [options]
```

## Supported reporters

| `--reporter` | Output | Typical use |
|--------------|--------|-------------|
| `lcov` | LCOV tracefile (`.info`) | `genhtml`, Codecov, Coveralls |
| `cobertura` | Cobertura XML | Azure DevOps, Jenkins |
| `junit` | JUnit XML with coverage metrics | CI gates on line rate |
| `json` | teez canonical JSON | tooling |
| `msgpack` | Binary msgpack | compact storage |

## Basic usage

```bash
# Export LCOV from an existing input file
teez coverage . --reporter lcov --input coverage/lcov.info --output coverage/export.lcov

# Cobertura for CI
teez coverage . --reporter cobertura --input coverage.xml --output reports/cobertura.xml
```

If `--input` is omitted, teez resolves paths from `teez.config.lua` and the active profile.

If `--output` is omitted, defaults like `coverage.lcov`, `coverage.cobertura.xml` are used.

## JUnit with minimum line rate

Fail the command when coverage is below a threshold:

```bash
teez coverage . --reporter junit --min-line-rate 0.80 --output coverage-junit.xml
```

Useful for CI quality gates.

## Profile-based coverage reports

Configure defaults per profile:

```lua
return {
    profiles = {
        ci = {
            coverage_report = {
                reporter = "cobertura",
                output = "reports/coverage.xml",
            },
        },
    },
}
```

## Workflow: pytest + LCOV

```bash
# 1. Run tests with coverage collection (plugin-specific)
teez run . --with-coverage

# 2. Convert to LCOV for genhtml
teez coverage . --reporter lcov --output coverage/lcov.info

# 3. Generate HTML report
genhtml coverage/lcov.info -o coverage/html
```

## Config keys (reference)

Set in `teez.config.lua` under profile or root:

```lua
coverage_report = {
    reporter = "lcov",
    input = "build/coverage.info",
    output = "reports/lcov.info",
    min_line_rate = 0.75,  -- junit only
}
```

CLI flags override config values for a single invocation.
