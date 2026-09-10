# Getting Started

## 1. Pick a project directory

`teez` operates on a directory that contains tests or runner anchor files (`pytest.ini`, `CMakeLists.txt` + CTest build, `*.teez.lua`, …).

```bash
cd my-project
teez discover .
```

`discover` shows which runner plugin matched and the command teez would execute.

## 2. Optional: create `teez.config.lua`

```bash
teez init .
```

This creates:

- `teez.config.lua` — workspace settings
- `plugins/README.md` — placeholder for custom plugins

Add a demo worker test:

```bash
teez init . --with-demo
# creates tests/smoke.teez.lua
```

## 3. Run tests

```bash
teez run .
```

Default output uses a live terminal status band (progress, pass/fail counts). Use `--simple` for plain scrolling text or `--json` for machine-readable output (see [[Output Modes]]).

## 4. List tests without running

```bash
teez list .           # tree view
teez list . --flat    # one id per line
teez list . --json    # NDJSON objects
```

## Workspace with multiple projects

For a repo root that contains several test folders, list them in `projects`:

```lua
-- teez.config.lua
return {
    profile = os.getenv("CI") and "ci" or "local",
    projects = {
        "services/api/tests",
        "services/worker/tests",
        "integration",
    },
}
```

Then from the repo root:

```bash
teez run .      # runs all listed projects
teez list .     # lists tests from all projects
```

Or target a single folder directly:

```bash
teez run services/api/tests
```

## What teez auto-detects

| You have… | Typical runner |
|-----------|----------------|
| `*.teez.lua` files | teez-worker |
| `pytest.ini` or `pyproject.toml` with pytest | pytest |
| CTest build directory | ctest |
| Custom `plugins/*.json` + anchor files | your plugin |

See [[Discovery]] for details.

## Next steps

- [[Configuration]] — profiles, runner overrides, parallel execution
- [[Filtering]] — run a subset of tests
- [[Profiles and CI]] — JUnit reports in CI
- [[Coverage]] — export LCOV / Cobertura
