---
name: env-bootstrap
description: Pre-flight environment audit for reproducible runs. Verifies toolchains, versions, and project config before implementation, CI reproduction, or benchmark work, and writes a machine fingerprint used as a cache key. Use when starting a task that must be reproducible across machines.
---

# env-bootstrap

Before starting implementation, benchmark, or CI-reproduction work,
produce the environment report so results are attributable to a known
machine state.

## Steps

1. Run the audit script from this skill's directory:

   ```
   python3 scripts/bootstrap.py
   ```

2. Read the generated `env-report.md` in the working directory. It
   contains the toolchain table, OS profile, and the machine
   fingerprint (sha256-based cache key).
3. If required tools are missing or below the project's version floor,
   report the gaps to the user before continuing.
4. Keep `env-report.md` alongside the run — reproduction notes should
   reference it.

The audit is read-only: it inspects PATH, config files, and tool
versions, and writes nothing except `env-report.md`.
