---
tool: dbt
type: cli
auth: profiles-yml
verified: 2026-11-30
description: Run dbt Core locally in an isolated venv next to a global dbt Fusion binary, and which commands an agent may run without asking.
---

# dbt — local Core CLI

Many machines already have **dbt Fusion** (a Rust binary, often `~/.local/bin/dbt`). A project that locks **dbt Core** needs Core, and installing Core over Fusion breaks whatever else uses Fusion. Keep both, side by side:

| Command | What | Use for |
|---------|------|---------|
| `dbt` | Fusion (leave alone) | Repos that use Fusion |
| `dbtc` | dbt Core in `~/.venvs/dbt-core` | Repos that lock dbt Core |

## Install

Match the versions in the project's lockfile (`uv.lock` / `requirements*.txt`), not "latest". Example for a Trino + Snowflake setup:

```bash
python3 -m venv ~/.venvs/dbt-core
~/.venvs/dbt-core/bin/pip install --only-binary=:all: --no-binary=halo \
  "dbt-core==1.11.16" "dbt-trino==1.9.3" dbt-snowflake
ln -s ~/.venvs/dbt-core/bin/dbt ~/.local/bin/dbtc
dbtc --version     # → Core installed: 1.11.16; plugins listed
dbt --version      # unchanged (Fusion)
```

- `--no-binary=halo` is only needed if you add `dbt-metricflow`, whose `halo` dependency ships as an sdist and otherwise makes the resolver report false conflicts.
- If the project builds its env with `uv sync`, note that uv does not read `pip.conf`; a corporate index needs `UV_INDEX_*` credentials or a `~/.netrc` entry. The pip venv above is the workaround.
- CI may pin different dbt versions than the lockfile. Treat the local venv as dev only; CI is the authority.

## Profiles

`dbtc` reads `~/.dbt/profiles.yml` like any dbt. That file holds connection details — keep it mode 600 and never paste it into a chat.

## Agent rules

- Offline, no warehouse connection, fine to run: `dbtc --version`, `dbtc parse`, `dbtc ls`, `dbtc deps`.
- These load profiles and connect to the warehouse, so run them only when the user asks in that message: `dbtc run`, `build`, `test`, `compile`, `docs generate`, `debug`.
- Never replace or shadow the global `dbt`.
