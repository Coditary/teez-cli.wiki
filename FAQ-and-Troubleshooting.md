# FAQ and Troubleshooting

## `Runners: (no match)` / no matching plugin

**Cause:** teez could not find a runner for the target directory.

**Fix:**

1. Run from the correct directory (test root or CTest build folder).
2. Ensure anchor files exist (`pytest.ini`, `*.teez.lua`, …).
3. Reinstall teez from a recent release — plugins ship in `share/teez/plugins/` ([[Installation]]).
4. For dev builds, build with `teez-core` as sibling so plugins are available.
5. Override with `plugins_dir` in `teez.config.lua` if using custom plugins.

## `no version information available` linker warnings (Linux)

**Cause:** Older installs linked against system libs on a different distro.

**Fix:** Upgrade to **v0.1.1+** which bundles libraries with RPATH. Warnings should disappear.

## `teez: command not found`

Add `~/.local/bin` to `PATH`:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## Live UI garbled / broken terminal

Use plain output:

```bash
teez run . --simple
```

Or install ncurses development libraries and rebuild.

## pytest not found

teez invokes `pytest` on `PATH`. Install pytest in your venv and activate it before running teez.

## CTest runner finds no tests

Point at the **build directory** that contains `CTestTestfile.cmake`:

```bash
cmake -B build && cmake --build build
teez run build
```

Configure `runners.ctest.build_dir` in config if needed.

## Worker snapshots keep failing

Update golden files intentionally:

```bash
teez run . --update-snapshots
```

Commit the updated snapshot artifacts.

## `-n` and `--name-pattern` error

These flags are mutually exclusive. Use one or the other.

## How do I add Vitest / custom runners?

Add a manifest + Lua plugin under `plugins/` (see [teez-core Writing Plugins](https://github.com/Coditary/teez-core/wiki/Writing-Plugins)) and reference it in config.

## Where is the backend documented?

- Plugin/discovery internals → [teez-core Wiki](https://github.com/Coditary/teez-core/wiki)
- Writing `*.teez.lua` tests → [teez-worker Wiki](https://github.com/Coditary/teez-worker/wiki)
