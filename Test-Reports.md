# Test Reports

After a test run, teez can write structured results to a file.

## CLI flags

```bash
teez run . --report <format> --report-output <path>
```

| `--report` | Format | Extension |
|------------|--------|-----------|
| `json` | Canonical teez test report | `.json` |
| `junit` | JUnit XML | `.xml` |

## Profile defaults

Avoid repeating flags in CI by setting `test_report` in a profile:

```lua
return {
    profile = os.getenv("CI") and "ci" or "local",
    profiles = {
        ci = {
            test_report = {
                reporter = "junit",
                output = "reports/junit.xml",
            },
        },
        local = {
            test_report = {
                reporter = "json",
                output = "reports/local.json",
            },
        },
    },
}
```

```bash
CI=1 teez run .    # uses ci profile → writes junit.xml
```

## JUnit for CI systems

```bash
teez run . --report junit --report-output reports/junit.xml
```

Compatible with GitHub Actions test reporters, Jenkins, GitLab CI test parsing.

## JSON for custom tooling

The JSON report is teez's **canonical model** (suites, cases, timing, messages). Use it for:

- Custom dashboards
- Merging results from sharded runs
- Converting to other formats programmatically

## Difference from `--json` run output

| Mechanism | When | Content |
|-----------|------|---------|
| `--json` / `--progress --json` | During run | Streaming events |
| `--report json` | After run | Complete structured report file |

## Combining with coverage

Test reports and coverage export are independent:

```bash
teez run . --report junit --report-output reports/junit.xml --with-coverage
teez coverage . --reporter lcov --output reports/coverage.lcov
```
