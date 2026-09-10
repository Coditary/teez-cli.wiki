# Discovery

```bash
teez discover <path> [--json]
```

Shows which runner plugin(s) teez would use for the given path, including priority, match reason, and the underlying shell command.

## Example output

```
Target:  /home/user/myproject
Config:  /home/user/myproject
Runners: 1
Runner:  pytest (teez-plugin-pytest.lua)
Priority:100
Matched: anchor=pytest.ini
Run:     pytest -v --tb=line /home/user/myproject/tests
List:    pytest --collect-only -q /home/user/myproject/tests
```

## How matching works (user view)

teez scans the target directory for **anchor files** defined in runner manifests:

| Signal | Typical runner |
|--------|----------------|
| `pytest.ini`, `pyproject.toml` | pytest |
| `*.teez.lua` files | teez-worker |
| CTest `CTestTestfile.cmake` in build dir | ctest |
| `vitest.config.ts` (custom plugin) | vitest |

Higher **priority** wins when multiple runners could match. You can force a runner:

```lua
return {
    plugins = { "teez-worker" },
}
```

## JSON output

```bash
teez discover . --json
```

Useful for tooling and debugging CI discovery issues.

## No match?

Common causes:

1. **Missing anchor** — no `pytest.ini`, no `*.teez.lua`, etc.
2. **Wrong directory** — point at the test root or CTest build folder
3. **Missing plugins** — broken install; reinstall from [[Installation]]
4. **Custom plugin not loaded** — set `plugins_dir` in config

## Related

- [[Configuration]] — `plugins`, `runners`, `projects`
- [[Getting Started]] — first-time setup
- Plugin development: [teez-core Discovery](https://github.com/Coditary/teez-core/wiki/Discovery)
