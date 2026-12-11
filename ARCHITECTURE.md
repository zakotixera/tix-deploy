# Architecture

`tix-deploy` (`github.com/zakotixera/tix-deploy`) owns the packaging, deployment topologies, infrastructure automation, and observability configuration for running **`tix-server`** and **`tix-web`** reliably across local development, single-node self-hosting, and multi-region SaaS production clusters.

> For the broader multi-repository topology and cross-repo governance, see `tix-docs` (`docs/architecture/repository-family.md`).

---

## Core Design Principles

- **Declarative & Reproducible Infrastructure:** Every environment is defined declaratively (Docker Compose, Helm/Kubernetes, OpenTofu/Terraform) with pinned container image digests and repeatable upgrade paths.
- **Strict Separation from Application Code:** `tix-deploy` contains zero business logic. It consumes versioned release artifacts produced by `tix-server` and `tix-web` and configures them strictly via documented environment/config schemas (`TIX_*`).
- **Lease-Safe Rolling Upgrades:** Worker and control-plane rollouts honor `tix-shared/lifecycle` readiness (`/healthz`) and graceful drain (`SIGTERM` -> `NodeDraining`), paired with `version.NodeProtocolVersion` compatibility guarantees so `tix-control` and `tix-worker` upgrade independently without split-brain execution.
- **Defense-in-Depth Secret & Network Isolation:** Plaintext credentials and private keys never enter Git. Ed25519 signing keys (`authx.Signer`), `secret.KeyRing` master keys, and database credentials are mounted exclusively into `tix-control` via external secret stores/KMS; workers receive only scoped HMAC node credentials and public verification keys.
- **Observable by Default:** Every deployment profile ships with structured log collection (`logx`), metrics scraping (`telemetry`), `/healthz` probing, and actionable alert rules.

---

## Production Deployment Topology

```mermaid
flowchart TD
    USERS["Users (Browser & tix-desktop)"]
    EDGE["Hybrid Edge Nodes (tix-desktop ModeClientEdge)"]

    subgraph INGRESS["Edge / Ingress Layer"]
        PROXY["TLS Termination, Rate Limit & Reverse Proxy"]
    end

    subgraph APP["Application Tier"]
        WEB["tix-web (Static Assets / CDN)"]
        CTRL["tix-control Replicas (Stateless Control Plane)"]
        WORKERS["tix-worker Pools (Shared & Dedicated, Multi-Region)"]
    end

    subgraph DATA["Stateful Tier"]
        PG["PostgreSQL (Primary + Replica / Backups)"]
        REDIS["Redis (Idempotency, Rate Limits, Pub/Sub)"]
        KMS["Secret Manager / KMS (Ed25519 + KeyRing Keys)"]
    end

    subgraph OBS["Observability Tier"]
        PROM["Prometheus & Alertmanager"]
        GRAF["Grafana Dashboards"]
        LOGS["Centralized Log Aggregation"]
    end

    USERS --> PROXY
    EDGE -->|"WSS (NodeProtocolVersion + HMAC)"| PROXY
    PROXY --> WEB
    PROXY --> CTRL

    CTRL --> PG
    CTRL --> REDIS
    CTRL -. "secret mount" .-> KMS

    WORKERS <-->|"Internal mTLS / WSS"| CTRL
    WORKERS -. "idempotency store" .-> REDIS

    CTRL -. "metrics & logs" .-> PROM
    WORKERS -. "metrics & logs" .-> PROM
    CTRL -. "structured JSON" .-> LOGS
    WORKERS -. "structured JSON" .-> LOGS
    PROM --> GRAF
```

---

## Planned Repository Layout

```text
tix-deploy/
├── compose/
│   ├── selfhost/        # Single-node Docker Compose (tix-allinone + Postgres + Redis + tix-web)
│   └── cluster-dev/     # Local multi-node dev stack (tix-control + N x tix-worker + monitoring)
├── docker/              # Shared hardened Dockerfile templates & reverse-proxy/Caddy/Nginx configs
├── charts/
│   └── tix/             # Umbrella Helm chart (tix-control, tix-worker pools, tix-web, migrations job)
├── infra/
│   └── opentofu/        # Reusable cloud IaC modules (VPC, managed Postgres/Redis, KMS, IAM)
├── observability/
│   ├── prometheus/      # Scrape configs & alert rules (lease expiry, clock drift, error spikes)
│   └── grafana/         # Prebuilt JSON dashboards (cluster topology, worker latency, SaaS SLOs)
└── runbooks/            # Operational runbooks (key rotation, kill-switch incident response, DB restore)
```

---

## Supported Deployment Profiles

| Profile | Target Audience | Components |
| --- | --- | --- |
| **Self-Hosted Single Node** (`compose/selfhost`) | Individual operators & small teams | `tix-allinone` + `tix-web` + PostgreSQL + Redis + automatic TLS reverse proxy |
| **Local Multi-Node Dev** (`compose/cluster-dev`) | Core contributors testing failover & fencing | `tix-control` + multiple `tix-worker` replicas + Postgres + Redis + Prometheus/Grafana |
| **Production SaaS Cluster** (`charts/tix` + `infra/`) | Multi-tenant hosted SaaS | HA `tix-control` replicas, region-tagged `tix-worker` autoscaling pools, managed Postgres/Redis, KMS secret injection, and automated pre-upgrade `tixctl` migrations |

---

## Operational Invariants

1. **Zero Secret Commits:** CI secret scanning rejects any committed credentials, private keys, or unmasked `.env` files.
2. **Migration-Before-Rollout:** Kubernetes/Helm upgrades execute `tixctl` schema migrations as a pre-upgrade hook before rolling `tix-control` pods.
3. **Graceful Drain Enforcement:** `terminationGracePeriodSeconds` and pre-stop hooks allow `tix-worker` pods to transition to `NodeDraining` and hand off active leases cleanly before container stop.
4. **Least-Privilege Runtime:** All containers run as non-root UIDs with dropped Linux capabilities, read-only root filesystems, and explicit resource requests/limits.
