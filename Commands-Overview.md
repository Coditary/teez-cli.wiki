# Commands Overview

```
teez [--config <file>] [--profile <name>] <command> [options] [path]
```

Default `path` is the current directory (`.`).

## Global options

| Option | Description |
|--------|-------------|
| `--config <file>` | Path to `teez.config.lua` |
| `--profile <name>` | Active config profile |

## Subcommands

### `run`

Execute tests. See [[Running Tests]].

```bash
teez run [path] [filters] [output flags] [report flags]
```

### `list`

List discovered tests without running. See [[Listing Tests]].

```bash
teez list [path] [--flat] [--json]
```

### `discover`

Show matched runner(s) and commands. See [[Discovery]].

```bash
teez discover [path] [--json]
```

### `coverage`

Convert coverage input to another format (no test run). See [[Coverage]].

```bash
teez coverage [path] --reporter <format> [--input <file>] [--output <file>]
```

### `config`

Display or validate configuration.

```bash
teez config [path] [--validate] [--json]
```

### `init`

Scaffold `teez.config.lua` and `plugins/`.

```bash
teez init [path] [--force] [--with-demo] [--json]
```

### `worker` (embedded builds)

Hidden subcommand when worker is linked into `teez`. Normally you use `teez run` instead.

```bash
teez worker [--list] [--update-snapshots] <directory>
```

## Shared filter flags

Available on `run` and `list`. See [[Filtering]].

| Flag | Applies to |
|------|------------|
| `-f, --file <regex>` | Worker / generic file filter |
| `-t, --type <name>` | Worker test type (repeatable) |
| `-p, --pattern <substring>` | Test id substring |
| `-n, --name <glob>` | Test name glob |
| `--name-pattern <regex>` | Test name regex |
| `-R, --regex <regex>` | CTest `-R` |
| `-E, --exclude <regex>` | CTest `-E` |
| `-L, --label <label>` | CTest `-L` |
| `--exclude-label <label>` | CTest `-LE` |

`-n` and `--name-pattern` cannot be combined.

## Help

```bash
teez --help
teez run --help
```
