---
tool: snowflake
type: cli
auth: pat-config-toml
verified: 2026-11-30
description: Official Snowflake CLI (`snow`) — install into an isolated venv, reuse ~/.snowflake/config.toml, run batched SQL files, and the gotchas found testing it.
---

# `snow` — official Snowflake CLI

Use when there is no Snowflake MCP, or for things the `cli.py` wrapper does not do: running `.sql` files, DDL, stage and object management, Snowpark/Streamlit deploys. `cli.py` stays the quick JSON-introspection path.

## Install (isolated venv)

An isolated venv keeps its dependency pins away from the shared 10x `.venv`.

```bash
python3 -m venv ~/.venvs/snowflake-cli
~/.venvs/snowflake-cli/bin/pip install snowflake-cli
ln -s ~/.venvs/snowflake-cli/bin/snow ~/.local/bin/snow   # optional, if ~/.local/bin is on PATH
snow --version
```

pip uses whatever `index-url` is in your `pip.conf` (public PyPI, or a corporate mirror such as Artifactory). Nothing here needs extra flags.

## Credentials

`snow` reads `~/.snowflake/config.toml` (`[connections.default]`) natively — the same file `cli.py` and the Snowflake VS Code extension use. Do not create a second copy of the token. The file must be mode 600.

## Verify

```bash
snow connection test
# → Status OK, plus host/account/user/role/warehouse
```

This opens a real connection with your token, so run it yourself or only when asked.

In the one privatelink account this was tested on, `snow` connected with no `insecure_mode` setting (the `cli.py` wrapper hard-codes `insecure_mode=True`). If yours fails on TLS, try `insecure_mode = true` in the connection block.

## Role

A connection with no `role` set runs as your user default, which may be `PUBLIC`. Pass the role you actually need, or set `role` in `config.toml`:

```bash
snow sql --role MY_ROLE --format json -q "SELECT CURRENT_ROLE(), CURRENT_WAREHOUSE()"
```

## Batch statements — one connection per call

Every `snow` invocation opens a new connection. Repeated calls from an agent loop have triggered account lockouts. Put statements in one call:

```bash
# several statements in -q
snow sql --role MY_ROLE --format json -q "SELECT 1; SELECT 2"

# or a file; output is a JSON array with one entry per statement
snow sql --role MY_ROLE --format json -f queries.sql
```

Output can be large (`SHOW GRANTS` returned >1000 rows in testing); filter in Python rather than printing.

## Gotchas (verified)

- **Session state does not persist across calls.** A `TEMPORARY` table or `USE SCHEMA` from one `snow sql` call is gone in the next. Put create / insert / select / drop in a single `-f` file. Verified: `USE SCHEMA ...; CREATE TEMPORARY TABLE ...; INSERT ...; SELECT ...; DROP TABLE ...;` ran cleanly in one file.
- **`snow object list --in` takes a scope and one identifier**, not a dotted name. `--in schema DB.SCHEMA` fails with "Scope name must be a valid identifier". Scope to the database and narrow with `--like`:

  ```bash
  snow object list table --role MY_ROLE --like "ORDERS%" --in database MY_DB --format json
  ```

- `snow stage` subcommands each open their own connection, so a `TEMPORARY` stage will not survive between them. Untested; use a real scratch stage.

## Agent rules

`snow sql`, `snow connection test`, `snow stage` and `snow object` all load the token and hit Snowflake. Run them only when the user asks in that message, and batch.
