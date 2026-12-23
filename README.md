# env-bootstrap

Pre-flight environment audit for reproducible dev runs. Audits the
toolchain, OS profile and project config before implementation or
benchmark work, and writes an `env-report.md` with a machine
fingerprint (sha256 cache key) for attribution.

## Install

Copy into your agent skills directory:

```bash
git clone https://github.com/jessiejobston/env-bootstrap.git
cp -r env-bootstrap ~/.claude/skills/env-bootstrap
```

Or point your agent at the folder directly.

## Usage

Ask the agent to audit the environment before starting a task, or run
manually:

```bash
python3 scripts/bootstrap.py
cat env-report.md
```

## Output

`env-report.md` contains:

- machine fingerprint (cache key)
- OS profile (system, release, arch, shell)
- toolchain table: python, node, npm, git, docker, go, rustc, make

Read-only: the script writes nothing except `env-report.md`.

## License

MIT
