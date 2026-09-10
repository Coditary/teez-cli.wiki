# Listing Tests

```bash
teez list <path> [options]
```

Lists test IDs that `teez run` would execute, without running them.

## Output formats

### Tree (default)

Hierarchical view grouped by suite/file:

```bash
teez list .
```

### Flat

One test id per line — ideal for scripting:

```bash
teez list . --flat
```

Example worker id format:

```
tests/smoke.teez.lua::Smoke > executes local shell script
```

### JSON (NDJSON)

One JSON object per line:

```bash
teez list . --json
```

## Filters

All [[Filtering]] flags work with `list`:

```bash
teez list . -t unit
teez list . -n "*smoke*"
teez list . -R "^unit_"
```

## Use cases

| Goal | Command |
|------|---------|
| Count tests | `teez list . --flat \| wc -l` |
| Check discovery | Compare `list` vs `discover` output |
| CI matrix shards | Split `--flat` output across jobs |
| IDE test explorer | Consume `--json` stream |

## Errors

If no runner matches, `list` fails with:

```
error: no matching plugin found for: <path>
```

Fix with [[Discovery]] / [[Configuration]], or install a release that includes bundled plugins ([[Installation]]).
