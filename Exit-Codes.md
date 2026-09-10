# Exit Codes

teez uses predictable exit codes for CI/CD:

| Code | Meaning |
|------|---------|
| `0` | All tests passed |
| `1` | Test failure, assertion error, or runtime error |
| `130` | Interrupted (Ctrl+C / SIGINT) |

## Behavior

- **Child process failures** (pytest failure, non-zero ctest) normalize to `1` unless interrupted.
- **SIGINT** during a run terminates active child processes and returns `130` (same convention as many CLI tools).
- **Config / discovery errors** (no plugin, invalid config) return `1` with a message on stderr.

## Shell scripts

```bash
teez run . || case $? in
  1) echo "tests failed"; exit 1 ;;
  130) echo "cancelled"; exit 130 ;;
esac
```

## CI

Most CI systems treat any non-zero exit as failure — `1` and `130` both fail the job. Use `130` detection only if you need to distinguish user cancellation from test failure.
