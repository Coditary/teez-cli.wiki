# Output Modes

`teez run` supports several output styles for humans and machines.

## Default (live UI)

When neither `--json`, `--progress`, nor `--simple` is set, teez shows a **live terminal status band** (requires ncurses). You see:

- Current test / phase
- Pass / fail / skip counts
- Per-file progress

Best for local development.

## Simple scrolling output

```bash
teez run . --simple
```

Plain text stream — no status band. Use when:

- Terminal does not support ncurses
- Output is captured in a log file
- You prefer full scrollback

## JSON summary

```bash
teez run . --json
```

Emits a **single JSON object** at the end with run summary (pass/fail counts, duration). No per-test stream.

## NDJSON progress stream

```bash
teez run . --progress --json
```

Emits **one JSON object per line** (newline-delimited JSON) for each event:

| `event` | Meaning |
|---------|---------|
| `start` | Run or suite started |
| `pass` | Test passed |
| `fail` | Test failed |
| `skip` | Test skipped |
| `output` | Unparsed runner output line |
| `coverage` | Coverage data point |
| `end` | Run finished |

Ideal for VS Code extensions, custom dashboards, and CI parsers.

## `list` JSON

```bash
teez list . --json
```

Separate from run output — one object per discovered test.

## Choosing a mode

| Scenario | Flags |
|----------|-------|
| Local dev | *(default)* |
| CI log file | `--simple` |
| GitHub Actions summary parser | `--progress --json` |
| Post-run tooling | `--json` or `--report` (see [[Test Reports]]) |

## Disabling UI at build time

Distributions built with `-DTEEZ_ENABLE_UI=OFF` always use simple output (no ncurses).
