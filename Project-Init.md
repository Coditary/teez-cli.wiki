# Project Init

```bash
teez init <path> [options]
```

Scaffolds teez configuration for a new or existing project.

## What it creates

| Path | Description |
|------|-------------|
| `teez.config.lua` | Starter workspace config |
| `plugins/README.md` | Guide for custom runner manifests |

With `--with-demo`:

| Path | Description |
|------|-------------|
| `tests/smoke.teez.lua` | Minimal worker test example |

## Options

| Flag | Description |
|------|-------------|
| `--force` | Overwrite existing files |
| `--with-demo` | Add demo `smoke.teez.lua` |
| `--json` | Print result as JSON |

## Example

```bash
mkdir my-service && cd my-service
teez init . --with-demo
teez run .
```

## Generated config highlights

The template includes commented examples for:

- `plugins` / `harnesses` selection
- `runners` overrides (vitest, ctest, teez)
- `types` for worker filtering
- `profiles` with `test_report` for CI

Edit `teez.config.lua` after init — see [[Configuration]].

## When not to use `init`

- **Existing pytest project** — add a minimal `teez.config.lua` manually if needed; discovery works without init.
- **Monorepo root** — init once at root with `projects` list rather than per-package.
