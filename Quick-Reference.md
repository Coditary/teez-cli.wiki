# Quick Reference

## Install

```bash
rqp install rqp https://github.com/Coditary/teez-cli/releases/download/v0.1.1/teez-0.1.1-linux-x86_64.rqp
```

## Commands

```bash
teez run <path>              # run tests
teez list <path>             # list tests
teez discover <path>         # show runner + command
teez coverage <path>         # export coverage format
teez config <path>           # show config
teez init <path>             # scaffold config
```

## Common flags

```bash
--config <file>              # config path
--profile <name>             # active profile
--simple                     # no live UI
--json                       # JSON summary
--progress --json            # NDJSON stream
--report junit --report-output out.xml
--with-coverage              # collect coverage on run
--update-snapshots           # update worker goldens
```

## Filters

```bash
-t <type>                    # worker type
-n <glob>                    # name glob
-f <regex>                   # file regex
-R <regex>                   # CTest -R
-E <regex>                   # CTest -E
```

## Coverage reporters

`json` · `msgpack` · `lcov` · `cobertura` · `junit`

```bash
teez coverage . --reporter lcov --output coverage.lcov
```

## Test report formats

`json` · `junit`

```bash
teez run . --report junit --report-output reports/junit.xml
```

## Exit codes

`0` pass · `1` fail · `130` interrupted

## Config snippet

```lua
return {
    profile = os.getenv("CI") and "ci" or "local",
    projects = { "tests" },
    profiles = {
        ci = { test_report = { reporter = "junit", output = "reports/junit.xml" } },
    },
}
```
