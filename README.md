# tix-deploy

**English** | [简体中文](README.zh-CN.md)

Deployment manifests, Infrastructure as Code (IaC), and observability stack for the **Tix** ecosystem.

See [ARCHITECTURE.md](ARCHITECTURE.md) for supported deployment topologies, secret/network boundaries, rolling-upgrade semantics, and monitoring layout.

## Overview

`tix-deploy` (`github.com/zakotixera/tix-deploy`) packages and operates the **`tix-server`** services (`tix-control`, `tix-worker`, `tix-allinone`) and **`tix-web`** across every environment — from single-node self-hosting to multi-region SaaS clusters:

- **Self-Hosted & Dev (`compose/`):** Turnkey Docker Compose stacks (`tix-allinone` or split `tix-control` + `tix-worker`, PostgreSQL, Redis, and `tix-web` behind reverse-proxy TLS).
- **Production Clusters (`charts/`):** Kubernetes & Helm charts with independent horizontal autoscaling for `tix-control` and `tix-worker`, PodDisruptionBudgets, graceful lease-draining termination hooks, and multi-region worker pools.
- **Infrastructure as Code (`infra/`):** Declarative OpenTofu / Terraform modules for managed databases, Redis, networking, and KMS/secret provisioning.
- **Observability (`observability/`):** Prebuilt Prometheus scrape configs, alert rules, and Grafana dashboards tracking node health, clock offset drift, lease contention, task throughput, and error rates.

## Architecture Highlights

- **Zero Application Logic:** Strictly declarative packaging, deployment, and operations artifacts — no Go or TypeScript business code.
- **Zero Plaintext Secrets in Git:** Uses external secret injection, KMS/envelope key mounts (`secret.KeyRing` rotation), and `.env.example` templates only.
- **Graceful Lease-Safe Rollouts:** Integrates `tix-server` `/healthz` readiness probes and pre-stop drain hooks (`NodeDraining` via `tix-shared/lifecycle`) so rolling upgrades never drop active tasks.
- **Hardened Runtime Defaults:** Non-root minimal containers, read-only root filesystems, explicit egress/ingress network policies, and TLS/CSP headers for `tix-web`.

## Status

> Repository initialized. Deployment topologies and operational invariants are defined in [ARCHITECTURE.md](ARCHITECTURE.md); Compose, Helm, IaC, and Grafana manifests will follow.

## Related Repositories

- `tix-server` — Backend container images (`tix-control`, `tix-worker`, `tix-allinone`) and `tixctl` migration/ops tooling.
- `tix-web` — Static web console build served behind reverse-proxy/ingress.
- `tix-docs` — Org-wide architecture blueprints (`docs/architecture/repository-family.md`).

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
