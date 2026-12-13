---
document:
  status: APPROVED
  role: PRIMARY_SOURCE
---

# KIAO containers and assembly boundaries

| Container | Owns |
| --- | --- |
| Dashboard | React/Vite interface and plugin host |
| worker | Document service, turn and chain execution, machine toolbox |
| hybridflow-store | Boards, flow nodes, runners and execution provenance in PostgreSQL |
| agentic-resource-manager | Git working trees, agent and resource releases, APM resolution and package preparation |

DCMS and Hybridflow are **functional sets** that span containers.

- **DCMS** combines Dashboard's document views and worker's `files` service.
- **Hybridflow** combines Dashboard's boards, conversations and agent views, worker's
  `hybridflow-runner`, hybridflow-store and agentic-resource-manager.

**kiao** names the Docker image, the installed executable and their build tooling. The
services packaged with kiao run separately.

Base configuration receives issuer, service URLs, plugins and other assembly inputs explicitly. Use loopback placeholders or `example.com` for examples. The base distributions resolve and build from their own sources and declared dependencies.

The browser and runner use the same selected hybridflow-store instance. `KIAO_WORKER_HYBRIDFLOW_URL` and `KIAO_WORKER_HYBRIDFLOW_TOKEN` select a remote service. A remote service URL and a local database URL are mutually exclusive. The default image starts its own hybridflow-store and PostgreSQL. Each runner loads the selected agent publication on the executing machine and records execution provenance centrally.
