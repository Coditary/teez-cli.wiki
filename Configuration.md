# Configuration

Configuration lives in **`teez.config.lua`** (Lua table). teez searches upward from the target path until it finds a config file.

## Minimal config

```lua
return {
    profile = os.getenv("CI") and "ci" or "local",
}
```

## Common options

| Key | Type | Description |
|-----|------|-------------|
| `profile` | string | Active profile name (`local`, `ci`, …) |
| `projects` | list of paths | Sub-projects when target is the config root |
| `plugins_dir` | string | Extra plugin directory (relative to config root) |
| `plugins` | list | Explicit runner plugins to try (by manifest name) |
| `harnesses` | list | Harness plugins for worker tests |
| `parallel_runners` | bool | Run multiple matched runners in parallel (default: `true`) |
| `runners` | table | Per-runner overrides (include, exclude, plugin-specific fields) |
| `types` | table | Worker test type → glob mapping |
| `profiles` | table | Named profile overrides |

## Profiles

Profiles merge settings on top of the base config. Activate via config `profile` key or CLI `--profile`:

```lua
return {
    profile = "local",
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
}
```

```bash
teez run . --profile ci
```

## Runner overrides

Override include/exclude globs or pass plugin-specific options:

```lua
return {
    runners = {
        pytest = {
            pattern = "unit",
            args = { "-q" },
        },
        ctest = {
            build_dir = "build",
            regex = "^unit_",
            exclude = "slow",
            parallel = 4,
        },
        teez = {
            include = { "tests/**/*.teez.lua" },
        },
    },
}
```

## Worker test types

Map logical types to file globs for filtering with `-t`:

```lua
return {
    types = {
        unit = "tests/unit/**",
        integration = { "tests/integration/**", "e2e/**" },
        system = "tests/system/**",
    },
}
```

```bash
teez run . -t integration
```

## Custom plugins directory

Place project-specific manifests in `plugins/` (created by `teez init`):

```lua
return {
    plugins_dir = "plugins",
}
```

Or point to an absolute path:

```lua
return {
    plugins_dir = "/opt/company/teez-plugins",
}
```

## CLI overrides

| Flag | Effect |
|------|--------|
| `--config <path>` | Use a specific config file |
| `--profile <name>` | Override active profile |

## Validate config

```bash
teez config .              # print resolved config
teez config . --validate   # check project paths exist
teez config . --json       # machine-readable output
```

## Environment variables

| Variable | Effect |
|----------|--------|
| `CI` | Commonly used in configs: `profile = os.getenv("CI") and "ci" or "local"` |
| `TEEZ_PLUGIN_DIR` | Override bundled plugin search path (advanced) |
| `TEEZ_UPDATE_SNAPSHOTS` | Set by `--update-snapshots` for worker golden files |

## `worker_bin` (non-embedded builds only)

When teez is built **without** an embedded worker, point to the worker executable:

```lua
return {
    worker_bin = "/usr/local/bin/teez-worker",
}
```

Release binaries and sibling workspace builds embed the worker — this is usually not needed.
