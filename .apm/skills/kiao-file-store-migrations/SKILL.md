---
name: kiao-file-store-migrations
description: Write, review or stage a KIAO migration for a persisted DCMS document format shared by a client and worker.
---

# DCMS file-store migrations

Read the [migration contract](references/contract.md) for stable source identity, format-based selection, exclusions, checksums, staging and cutovers. Use `kiao-dcms` for document, link and path semantics.

Identify the old and new document shapes before writing a migration. Check the affected consumers, test repeated execution and rehearse the change against a copy of real store data.
