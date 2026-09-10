# Profiles and CI

## Profile pattern

The most common CI setup switches profile based on `CI`:

```lua
-- teez.config.lua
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
            test_report = { reporter = "json" },
        },
    },

    projects = { "tests" },
}
```

## GitHub Actions example

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install teez
        run: |
          curl -LO https://github.com/Coditary/teez-cli/releases/download/v0.1.1/teez-0.1.1-linux-x86_64.rqp
          rqp install rqp teez-0.1.1-linux-x86_64.rqp

      - name: Run tests
        run: teez run . --simple

      - name: Upload JUnit
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: junit
          path: reports/junit.xml
```

## Exit codes in CI

teez returns standard codes (see [[Exit Codes]]):

- `0` — success
- `1` — failures or errors
- `130` — interrupted

```yaml
- run: teez run . --simple
  # step fails automatically on exit 1
```

## Tips

| Tip | Why |
|-----|-----|
| Use `--simple` in CI | Avoids ncurses issues in non-TTY logs |
| Set `CI=1` | Activates `ci` profile in config |
| Use `--report junit` | Native CI test result parsing |
| Run `teez discover` in debug | Verify runner before `run` |
| Pin teez version in install URL | Reproducible CI |

## Coverage gates

Combine JUnit coverage export with `--min-line-rate`:

```bash
teez coverage . --reporter junit --min-line-rate 0.80 --output coverage-gate.xml
```

See [[Coverage]].

## Monorepo CI

List all test roots in `projects` and run once from repo root:

```lua
projects = {
    "packages/api/tests",
    "packages/worker/tests",
}
```

Or matrix per package:

```yaml
strategy:
  matrix:
    pkg: [api, worker]
steps:
  - run: teez run packages/${{ matrix.pkg }}/tests --simple
```
