# cath-requirements-db

A DOORS-style requirements traceability database for **CaTH**. The SQL files in this
repo are the **source of truth**; the SQLite `.db` is a disposable build artefact,
synced nightly from the [CaTH Kanban board](https://github.com/orgs/hmcts/projects/43)
(GitHub Project #43 on `hmcts/cath-service`).

## Layout

```
schema.sql              # table definitions (requirement, requirement_link, requirement_change)
seed.sql                # initial data set
migrations/             # numbered, append-only changes applied in order after seed.sql
scripts/init_db.sh      # rebuild requirements.db from scratch
scripts/new_migration.sh# scaffold the next numbered migration
.github/workflows/      # requirements-sync.yml — nightly sync from the Kanban board
```

## The model

Three tables (see `schema.sql` for the full definition):

- **`requirement`** — the core object. Each row holds the *current* state. `ref` (e.g.
  `REQ-0042`) is the stable human identifier: never reused, never changed, even if the
  text is rewritten.
- **`requirement_link`** — directional, typed traceability between requirements
  (`derives_from`, `depends_on`, `refines`, `satisfies`, `conflicts_with`).
- **`requirement_change`** — an append-only, field-level change log. This is the history;
  every edit bumps the affected requirement's `version` and appends a row here.

## Building the database

The `.db` is gitignored — rebuild it from the SQL any time. Requires `sqlite3`.

```bash
./scripts/init_db.sh            # builds ./requirements.db
./scripts/init_db.sh /tmp/x.db  # or to a chosen path
```

It applies, in order: `schema.sql`, `seed.sql`, then every `migrations/*.sql`. It is
re-runnable and rebuilds cleanly every time.

## Making a change

Never edit `seed.sql` or an existing migration to change data — add a new migration:

```bash
./scripts/new_migration.sh "split REQ-0042 into two"
# -> migrations/0NN_split_req_0042.sql
```

Fill in the SQL inside the `BEGIN TRANSACTION` / `COMMIT`. Record the edit in
`requirement_change` (incrementing the requirement's `version`) so the audit trail stays
complete, then make the corresponding change to the `requirement` row(s). Rebuild and
check integrity before opening a PR:

```bash
./scripts/init_db.sh
sqlite3 requirements.db "PRAGMA integrity_check; PRAGMA foreign_key_check;"
```

## Nightly sync

`.github/workflows/requirements-sync.yml` runs at 04:00 UTC. It detects drift between
this repo's committed SQL and the live CaTH Kanban board (new requirements, board status
changes, and merged implementation PRs), writes a new numbered migration capturing the
delta, and commits it straight to the default branch. An independent build & integrity
gate re-verifies the database after the run, so a bad migration fails the job loudly. An
empty delta is the normal outcome — nothing is committed.
