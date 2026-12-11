---
document:
  status: APPROVED
  role: PRIMARY_SOURCE
---

# worker wire protocol

The contract between `exchange/dashboard` (and any other client) and this service.

**`reference/kiao-worker` holds the canonical TypeScript types** for this whole contract:
`types.ts` for the file and git DTOs, `harness-types.ts` for the harness DTOs and the WebSocket
protocol. Go request and response models live beside their owning capabilities under
`internal/files`, `internal/hybridflow-runner` and `internal/toolbox`. Socket framing lives in
`internal/hybridflow-runner/http`, with event routing under `internal/hybridflow-runner/turns/events`.
Keep the client types and Go models in agreement when changing the contract.

**Preserve HTTP compatibility:** add endpoints and fields without renaming or removing existing
ones. The [endpoint guide](#changing-an-endpoint) describes the implementation checks.
The WebSocket uses `hello.protocolVersion`; its versioning rule in `kiao-hybridflow-development`
requires a client with a mismatched version to stop and request a reload.

**The wire is harness-neutral.** Claude, Codex, Muse and Pi share the same message
shapes. The `harness` field identifies the tooling that supplies the model and permission options.

Runner HTTP endpoints under `/hybridflow-runner/…` also accept `/harnesses/…` and `/claude/…`
as compatibility aliases, with the same handlers and payloads. The socket accepts
`/ws/hybridflow-runner`, `/ws/harness` and `/ws/claude`; every path uses the same protocol version.

## Path prefixes

Clients reach the service through a proxy that strips a prefix:

| Environment | Client-side URL | Reaches |
|---|---|---|
| prod (`bin/docker/kiao-image/kiao.conf.template`) | `/api/files/…` | `/…` |
| prod | `/api/ws/hybridflow-runner` | `/ws/hybridflow-runner` |
| Vite (`exchange/dashboard/vite.config.ts`) | `/api/files/…` | `/…` |
| Vite | `/api/ws/…` | `/ws/…` |

`/api/hybridflow-runner/…` is rewritten by the Vite proxy but has **no nginx location in prod** —
reach the usage endpoint as `/api/files/hybridflow-runner/usage`, which resolves in both environments.
`WorkerClient.getHarnessUsage()` does exactly that.

The socket has its own proxy location: production accepts `/api/ws/hybridflow-runner` and
the compatibility aliases `/api/ws/harness` and `/api/ws/claude`.

## Requests and authorization

All JSON responses are `application/json`; `/git/original` and `/git/working` return
`text/plain`. Authentication is a bearer token (header, or `?access_token=` for the socket).

Each installation serves one owner. All applications use the owner's account with the
`files_user` realm role for protected routes in worker and hybridflow-store. Assign the role
explicitly and keep public registration disabled. JWT checks validate signature, issuer and
expiry before the role. Missing or invalid credentials get `401`. A valid human JWT lacking
`files_user`, including one with only `files_reader`, gets `403`.

Worker issues a callback token per turn. It carries the caller identity, is validated by the
turn registry and is revoked at completion. The current turn's registrations determine the MCP
set given to its harness.

The configured working directory identifies task scope. Enforce filesystem bounds,
state-directory protection and harness permissions at their respective boundaries.
`GET /healthz` is an unauthenticated liveness probe.

## Credential Store

`GET /credentials` returns `entries`, `procedures` and named-key `templates`. Each entry describes its fields and reports `hasSecret` and `tested`. The owner can send a partial `{user, url, secret}` to `PUT /credentials/{id}`, clear it with `DELETE /credentials/{id}`, or invoke its test with `POST /credentials/{id}/test`. Successful mutations return the updated entry. Validation failures return HTTP 400. The worker also saves completed harness sign-ins to the matching entry. Worker storage and migration details are in `operation/worker/docs/solution-design/configuration.md`.

## Changing an endpoint

Use the shared TypeScript types and verify every affected client against the Go response shape. Worker implementation guidance is in `operation/worker/ADDING-AN-ENDPOINT.md`.
