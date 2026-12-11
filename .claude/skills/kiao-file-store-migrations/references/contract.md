---
document:
  status: DRAFT
  role: PRIMARY_SOURCE
---

# File-store migrations

The common worker runs independent, named sources before serving requests. The assembly selects
one base source and any additional sources. All pending base scripts run first; additional sources
run in manifest order, each in ascending numeric version. Versions in different sources may overlap.

The active base source is **`kiao`, baseline 18 (2026-10-20)**. V001–V018 are retired;
**V019** moves Markdown document metadata under `document:`. The next base migration is **V020**.
Repository history: `migrations/cutover-2026-10-20.md` and `migrations/history.md`.

## Configuration and identity

Use `KIAO_WORKER_MIGRATIONS_PATH=/absolute/source` for one base source, or
`KIAO_WORKER_MIGRATIONS_SOURCES=/absolute/sources.json` for an assembly. Setting both is an error.
Empty settings disable discovery. `KIAO_WORKER_MIGRATIONS_ENABLED=false` disables the whole runner.
A configured source that is missing or malformed aborts startup; it never silently becomes empty.

An assembly manifest contains:

```json
{"base":"./base","additional":["./extension"]}
```

Paths are relative to the manifest (absolute paths are also accepted). Each directory contains
`source.json`, for example:

```json
{"id":"extension","baseline":0}
```

An ID matches `[a-z][a-z0-9._-]*`. It names the history, independent of its checkout, install or
assembly path. Duplicate IDs or directories are errors. Keep the ID when relocating a source;
never reuse an ID for a different history. Removing a source from an assembly retains its ledger,
so adding it back resumes that same history. A new source starts at its declared baseline.
Additional sources do not inherit the base version, including when first added to an existing store.
Source declarations and their delivery belong to the assembly; the worker knows no extension names.

`baseline` is the highest retired version. Scripts at or below it are forbidden on disk. It is a
release boundary, not an author-controlled way to skip a failed migration. Changing a recorded
baseline requires a separate coordinated cutover; normal startup refuses a mismatch.
`legacyLastScript` is reserved for the base source's documented flat-ledger transition.

## Execution and ledger

Only regular files directly in a source named `V<positive integer>__<name>.js` are discovered.
Directories, examples, tests and the template are not migrations. Duplicate numeric versions within
a source are errors, including differently padded spellings of the same number.

```sh
node V020__example.js <absolute-dcms-root>
```

The script starts in the DCMS root with these environment variables.

| Variable | Value |
| --- | --- |
| `KIAO_DATA_ROOT` | DCMS root, also passed as `argv[2]` |
| `KIAO_WORKER_STATE_PATH` | configured worker state directory excluded from migration walks |
| `KIAO_MIGRATION_SOURCE` | stable source ID |
| `KIAO_MIGRATION_VERSION` | version within that source |
| `KIAO_MIGRATION_LIB` | base source's `lib/`, including in installed deliveries |

Keep additional helpers in the source's own `lib/` and require them relative to the script.
Use `KIAO_MIGRATION_LIB` for shared helpers. The `dcmsRoot()` helper reads the path from
`argv[2]`, then `KIAO_DATA_ROOT`, then the current working directory. A manual run must supply
`KIAO_MIGRATION_LIB` when needed.
Shared helpers must remain compatible with all active scripts; do not change their meaning under an
already-applied migration. A changed script includes changed comments in its SHA-256.

`<state>/files-migrations.json` has format version 2, the DCMS root (`dataRoot`) and a `sources`
map. Each source records `baseline`, `schemaVersion` and its own `applied` entries (script, name,
SHA-256, time, duration). A missing ledger means the documents must already be at the supported
baseline. The worker refuses a ledger bound to a different DCMS root. For a rehearsal, use a
copy of the store and its state and set **the copied ledger's** `dataRoot` to the copied DCMS root.

One `files-migrations.lock` covers discovery, loading/converting the ledger, validation, all sources
and persistence. The serving process also holds `state.lock` for its lifetime. Every configured
source is checked before any script runs. A successful script is recorded immediately by atomic
replacement of the ledger. Startup also persists new sources and compaction when no scripts run.

A nonzero exit or timeout stops the entire batch; later versions and sources stay pending. The
per-script timeout is `KIAO_WORKER_MIGRATIONS_TIMEOUT_SECONDS` (600 by default). With
`KIAO_WORKER_MIGRATIONS_FAIL_ON_ERROR=false`, script/runtime/checksum failures warn and permit
service startup, **without continuing the batch**. Invalid configuration, corrupt/unsupported
ledgers, stale retired scripts and ledger-write failures always abort. A failed script, or one
whose success was not durably recorded before a crash, runs again: scripts must tolerate partial
writes. This is not a transaction across documents and ledger.

Applied scripts must remain present and byte-identical; inserted versions below the current version
are errors. Fix an applied migration in a new version. **The sole exception is an explicit history
retirement delivered with a checked baseline transition:** replace all active script directories,
rehearse on copies, compact the corresponding history, verify restarts and preserve the knowledge.
Never delete/reset a live ledger while the retired scripts are discoverable. Git history and
hybridflow-store's independent PostgreSQL migrations are unaffected.

For a stopped store, `worker migrate-files` uses the same configuration and locks, runs only the
file migrations, and exits. It requires enabled, configured sources. Use the same default fatal policy for rehearsals and cutovers.

## Authoring

1. Select the source and use its next unused number **above its baseline** (base: V020).
2. Copy `migrations/migration-template.js`. Select by document shape, not filename alone.
3. Use `loadIgnore(root)`/`scan(...)` for `.kiao-files` migration exclusions in `kiao-dcms`. Never rewrite arbitrary reachable
   files or blindly replace substrings. Ask with the path list if the intended document format is uncertain.
4. Leave unrelated, invalid and already-current documents unchanged. A second run must preserve
   their bytes. Report changed paths/counts, unresolved references, collisions and skipped shapes.
5. For renames, use the shared link fixer to match DCMS links at token boundaries, with support
   for raw and percent-encoded spellings and child suffixes. It encodes new spaces in Markdown
   destinations and preserves raw JSON values.
   Decide collisions **before** rewriting links, then rewrite links before moves so retries can
   reconstruct unfinished moves. Never overwrite an occupied destination.
   Shared link fixer
6. Add focused fixtures/tests under `test/` and pin the script in `test/active-checksums.json` before
   delivery. Applied scripts and their meaning are immutable outside the coordinated exception above.
7. Rehearse on a copy of a real store, read the document diff, exercise a failed run and restart.

```sh
node --test migrations/test/*.test.js
cd operation/worker && go test ./internal/files/
```

`bin/stage-file-migrations.js <sources.json> <destination>` stages only source declarations, active
scripts and `lib/` dependencies, with a relocatable assembly manifest. It replaces the destination
in full after validation. Tests, documentation and examples never enter deployed discovery.
The executable installer accepts `KIAO_MIGRATIONS_ASSEMBLY`; otherwise it stages the base assembly.
Local startup enables the configured assembly as before. The executable requires `--migrations`;
the Docker image requires an explicit path/manifest setting. Neither target opts in during install.
