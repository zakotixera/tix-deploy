# tix-deploy

[English](README.md) | **简体中文**

**Tix** 生态系统的部署编排清单、基础设施即代码（IaC）与可观测性监控栈。

关于部署拓扑、密钥与网络隔离边界、租约安全的滚动升级机制以及监控体系设计，请参阅 [ARCHITECTURE.md](ARCHITECTURE.md)。

## 概述

`tix-deploy`（`github.com/zakotixera/tix-deploy`）负责在各类环境中打包与运维 **`tix-server`** 的服务端组件（`tix-control`、`tix-worker`、`tix-allinone`）与 **`tix-web`**，覆盖从单机自托管到多区域 SaaS 生产集群：

- **单机自托管与本地开发（`compose/`）：** 开箱即用的 Docker Compose 编排方案（支持 `tix-allinone` 单体或 `tix-control` + `tix-worker` 拆分拓扑，集成 PostgreSQL、Redis 与带 TLS 的反向代理）。
- **生产级集群（`charts/`）：** Kubernetes 与 Helm Chart，支持 `tix-control` 与 `tix-worker` 独立水平扩缩容、PodDisruptionBudget、租约优雅排水停机钩子及多区域节点池。
- **基础设施即代码（`infra/`）：** 基于 OpenTofu / Terraform 的声明式模块，用于托管数据库、Redis、网络拓扑与 KMS/密钥管理编排。
- **可观测性栈（`observability/`）：** 预置 Prometheus 采集配置、告警规则与 Grafana 仪表盘，实时观测节点健康度、时钟偏移、租约竞争、任务吞吐与错误率。

## 架构亮点

- **零业务逻辑侵入：** 严格保持纯声明式打包、部署与运维配置，不包含任何 Go 或 TypeScript 业务代码。
- **零明文密钥入库：** 仅保留 `.env.example` 模板，通过外部密钥管理器与 KMS 挂载（支持 `secret.KeyRing` 密钥轮换）注入运行凭据。
- **租约安全的滚动发布：** 深度对接 `tix-server` `/healthz` 就绪探针与 `preStop` 平滑排水钩子（借助 `tix-shared/lifecycle` 进入 `NodeDraining`），确保升级过程不中断在途任务。
- **默认安全加固：** 非 root 最小化容器、只读根文件系统、显式出/入站网络策略以及面向 `tix-web` 的 TLS/CSP 安全响应头。

## 当前状态

> 仓库已初始化。部署拓扑与运维不变量已在 [ARCHITECTURE.md](ARCHITECTURE.md) 中定义，后续将补充 Compose、Helm、IaC 与 Grafana 编排清单。

## 关联仓库

- `tix-server` — 服务端容器镜像（`tix-control`、`tix-worker`、`tix-allinone`）及 `tixctl` 迁移运维工具。
- `tix-web` — 托管于反向代理/CDN 之后的浏览器端静态构建产物。
- `tix-docs` — 组织级架构蓝图（`docs/architecture/repository-family.md`）。

## 开源许可

基于 [Apache License, Version 2.0](LICENSE) 许可发布。
