# teez CLI Wiki

**teez** (*test everything easy*) is a unified test runner. The CLI discovers your project, picks the right runner (pytest, CTest, teez-worker, …), runs tests, and streams results.

This wiki covers **installation, configuration, and daily CLI usage**. For plugin internals see the [teez-core Wiki](https://github.com/Coditary/teez-core/wiki). For writing `*.teez.lua` tests see the [teez-worker Wiki](https://github.com/Coditary/teez-worker/wiki).

## Quick links

| I want to… | Start here |
|------------|------------|
| Install teez | [[Installation]] |
| Run my first tests | [[Getting Started]] |
| Configure a monorepo / workspace | [[Configuration]] |
| See which runner teez would use | [[Discovery]] |
| Filter tests (`-n`, `-t`, CTest `-R`) | [[Filtering]] |
| Get JSON / live UI output | [[Output Modes]] |
| Export JUnit or JSON reports | [[Test Reports]] |
| Convert coverage to LCOV / Cobertura | [[Coverage]] |
| Set up CI profiles | [[Profiles and CI]] |
| Understand exit codes | [[Exit Codes]] |
| Fix install / plugin issues | [[FAQ and Troubleshooting]] |

## Commands at a glance

| Command | Purpose |
|---------|---------|
| `teez run <path>` | Run tests |
| `teez list <path>` | List tests without running |
| `teez discover <path>` | Show matched runner and command |
| `teez coverage <path>` | Export coverage to another format |
| `teez config <path>` | Show or validate `teez.config.lua` |
| `teez init <path>` | Create starter config and `plugins/` folder |

## Typical workflow

```bash
# 1. Install (see Installation)
rqp install rqp https://github.com/Coditary/teez-cli/releases/download/v0.1.1/teez-0.1.1-linux-x86_64.rqp

# 2. Initialize a project (optional)
teez init .

# 3. Discover what teez will run
teez discover .

# 4. Run tests
teez run .

# 5. CI: profile + JUnit report
CI=1 teez run . --profile ci --report junit --report-output reports/junit.xml
```

## Chapters

- **[[Installation]]** — ReqPack, tar.gz, local build
- **[[Getting Started]]** — first run, workspace layout
- **[[Configuration]]** — `teez.config.lua`, profiles, projects
- **[[Commands Overview]]** — all subcommands
- **[[Running Tests]]** — `run`, coverage collection, snapshots
- **[[Listing Tests]]** — `list`, tree vs flat output
- **[[Discovery]]** — how teez picks a runner
- **[[Filtering]]** — file, type, name, CTest filters
- **[[Output Modes]]** — default UI, `--simple`, `--json`, `--progress`
- **[[Test Reports]]** — `--report json|junit`
- **[[Coverage]]** — `--reporter lcov|cobertura|…`
- **[[Profiles and CI]]** — `ci` vs `local`, env-based config
- **[[Exit Codes]]** — `0`, `1`, `130`
- **[[FAQ and Troubleshooting]]** — common problems
