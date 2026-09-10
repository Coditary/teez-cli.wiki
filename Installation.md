# Installation

## Recommended: ReqPack (`.rqp`)

Pre-built binaries for Linux and macOS (x86_64 and aarch64) are published on GitHub Releases.

```bash
# Latest Linux x86_64
rqp install rqp https://github.com/Coditary/teez-cli/releases/download/v0.1.1/teez-0.1.1-linux-x86_64.rqp
```

After install, `teez` is available at `~/.local/bin/teez` (ensure `~/.local/bin` is on your `PATH`).

### ReqPack repository index

Add the release `index.json` to your ReqPack config (`~/.config/reqpack/config.lua`):

```lua
rqp = {
  repositories = {
    "https://github.com/Coditary/teez-cli/releases/download/v0.1.1/index.json",
  },
}
```

Then install by name:

```bash
rqp install teez
```

## tar.gz archive

Download the matching archive from [Releases](https://github.com/Coditary/teez-cli/releases), extract, and put `bin/teez` on your `PATH`:

```bash
curl -LO https://github.com/Coditary/teez-cli/releases/download/v0.1.1/teez-0.1.1-linux-x86_64.tar.gz
tar xzf teez-0.1.1-linux-x86_64.tar.gz
export PATH="$PWD/teez-0.1.1-linux-x86_64/bin:$PATH"
```

Linux packages include bundled libraries (`lib/`) and plugins (`share/teez/plugins/`) — no separate plugin install needed.

## Build from source

For development or when no release matches your platform:

```bash
git clone https://github.com/Coditary/teez-cli.git
git clone https://github.com/Coditary/teez-core.git    # sibling
git clone https://github.com/Coditary/teez-worker.git # sibling (optional, embedded)

cd teez-cli
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/teez --help
```

Requirements: CMake ≥ 3.20, C++20 compiler (GCC ≥ 11 or Clang ≥ 14), libcurl, ncursesw (for live UI).

Disable the terminal UI if ncurses is unavailable:

```bash
cmake -B build -DTEEZ_ENABLE_UI=OFF
```

## Verify installation

```bash
teez discover .
teez list .
```

If `Runners: (no match)` appears, see [[FAQ and Troubleshooting]].

## Upgrading

Install the newer `.rqp` or extract a newer tar.gz. ReqPack keeps versioned installs under `~/.local/share/teez/` and updates the `~/.local/bin/teez` symlink.

## What gets installed

| Path | Content |
|------|---------|
| `~/.local/bin/teez` | Symlink to active version |
| `~/.local/share/teez/<version>/bin/teez` | Binary |
| `~/.local/share/teez/<version>/lib/` | Bundled shared libs (Linux) |
| `~/.local/share/teez/<version>/share/teez/plugins/` | Built-in runner plugins |
