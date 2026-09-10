# Filtering

Filters apply to both `teez run` and `teez list`.

## Worker / generic filters

| Flag | Description |
|------|-------------|
| `-f, --file <regex>` | Only files whose path matches the regex |
| `-t, --type <name>` | Only tests of this type (repeatable). Types defined in `teez.config.lua` → `types` |
| `-p, --pattern <substring>` | Test id must contain this substring |
| `-n, --name <glob>` | Test name matches glob (`*`, `?`) |
| `--name-pattern <regex>` | Test name matches regex |

`-n` and `--name-pattern` are mutually exclusive.

### Examples

```bash
# Only integration tests (requires types in config)
teez run . -t integration

# Tests whose name contains "smoke"
teez run . -p smoke

# Glob on test name
teez run . -n "*HTTP*"

# Regex on test name
teez run . --name-pattern "^should_.*"
```

### Type configuration

```lua
return {
    types = {
        unit = "tests/unit/**",
        e2e = "tests/e2e/**",
    },
}
```

## CTest filters

Passed through to CTest when the ctest runner is active:

| Flag | CTest equivalent |
|------|------------------|
| `-R, --regex <regex>` | `-R` |
| `-E, --exclude <regex>` | `-E` |
| `-L, --label <label>` | `-L` |
| `--exclude-label <label>` | `-LE` |

```bash
teez run build -R "^unit_" -E "slow"
teez run build -L "fast"
```

## Combining filters

Worker filters compose (file AND type AND name). CTest flags are independent of worker flags — only the active runner's filters apply.

## Filtered list before run

```bash
teez list . -t unit --flat
teez run . -t unit
```
