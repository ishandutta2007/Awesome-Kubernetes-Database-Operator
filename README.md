# Awesome-Kubernetes-Database-Operator

# Top Kubernetes Database Operator Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Declarative Database Lifecycle, High Availability & Self-Hosted Operators*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Kubernetes Database Operators**. These tools extend the Kubernetes control plane to manage stateful databases—PostgreSQL, MySQL, MongoDB, Kafka, Redis, CockroachDB—through Custom Resources, automating provisioning, failover, scaling, backups, and upgrades without manual runbooks.

**Examples** include CloudNativePG, Zalando Postgres Operator, Percona Operator, Strimzi, Vitess, KubeDB, CockroachDB Operator, Redis Enterprise Operator, MongoDB Kubernetes Operator, and Crossplane, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category is **almost entirely open-source at the operator layer**—the "SaaS" section is minimal because these operators are software you deploy into your own cluster, not hosted services. **CloudNativePG** is the leading PostgreSQL operator (CNCF Incubating), with Lease-based primary election, declarative `DatabaseRole` management, and OpenTelemetry log export . **Zalando Postgres Operator** is production-proven for over five years, powered by Patroni with PgBouncer pooling and in-place major upgrades . **Strimzi** is the established Kafka operator on Kubernetes, now using static KRaft controller quorums after removing ZooKeeper support in v0.46 . **Vitess** provides horizontal MySQL sharding with a Kubernetes Operator that added cluster-level backup schedules . The gap versus managed DBaaS is **operational simplicity**—KubeDB powers a public DBaaS launch in 30 days with 10+ engines , while self-managed operators require you to own the control plane, upgrades, and incident response.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[KubeDB (AppsCode)](https://kubedb.com/)**  
  **Enterprise-grade Kubernetes database operator suite**—powers a public cloud provider's white-label DBaaS launch in **30 days** with **10+ production databases** live (PostgreSQL, MySQL, Redis, MongoDB, Kafka, Elasticsearch) . **Capabilities**: self-service customer portal via ACE UI, automated provisioning/scaling/upgrades/failover/backups, high availability, KubeStash backups, RBAC, TLS, network policies, and multi-tenancy . **Scale**: **25+ DB engines**, **10K+ active databases**, **99.9% response SLA**, 24/7 expert support . **Best for**: cloud providers and enterprises wanting a production-grade, multi-engine DBaaS platform on Kubernetes—accepting commercial licensing.

- **[CockroachDB Cloud (Managed)](https://www.cockroachlabs.com/)**  
  **Managed CockroachDB**—the same operator running **600+ clusters in CockroachDB Cloud** is now GA for self-hosted production workloads . **Best for**: teams wanting CockroachDB without operating the operator themselves.

## Open-Source GitHub Projects

- **[CloudNativePG](https://github.com/cloudnativepg/cloudnativepg)**  
  **CNCF Incubating PostgreSQL operator**—the leading operator for running PostgreSQL on Kubernetes . **v1.31.0 highlights**: **safer failover and switchover** via `primaryLease`—switchover waits until the new primary has all data from the previous primary, preventing data loss with asynchronous replication; diverged replicas are excluded from read services and failover quorum . **OpenTelemetry log export** via standard `OTEL_*` environment variables—PostgreSQL and PGAudit records exported as structured attributes without slowing PostgreSQL . **In-place resource resizing** via `pods/resize` subresource—no restart or switchover when only container resources change (requires Kubernetes 1.33+) . **Failure domain-aware synchronous replication**—synchronous standbys restricted to different availability zones . **Declarative role management**: `DatabaseRole` CRD with generated passwords, per-role certificate lifetime, and database privileges (`CONNECT`, `CREATE`, `TEMPORARY`) via `.spec.permissions` . **PostgreSQL 19 support** . **Best for**: teams wanting the most actively developed PostgreSQL operator with CNCF governance and production-grade failover semantics.

- **[Zalando Postgres Operator](https://github.com/zalando/postgres-operator)**  
  **Production-proven PostgreSQL operator powered by Patroni**—used in production at Zalando for **over five years** . **Features**: rolling updates on cluster changes (including quick minor version updates), **live volume resize without pod restarts** (AWS EBS, PVC), **PgBouncer connection pooling**, fast in-place major version upgrade with global cluster upgrade support, pod protection during bootstrap, configurable maintenance windows, restore and cloning on AWS/GCS/Azure, logical backups to S3/GCS, standby clusters from WAL archive or remote host, custom TLS certificates, UI for creating/editing cluster manifests, OpenShift compatibility, and multi-arch support . **Version support**: v2.0.1 supports PostgreSQL 14–18 and Kubernetes 1.27+ . **Best for**: teams wanting a battle-tested PostgreSQL operator with Patroni HA and PgBouncer pooling—accepting v1→v2 migration documentation requirements.

- **[Percona Operator for PostgreSQL](https://github.com/percona/percona-postgresql-operator)**  
  **Hard fork of Crunchy PGO** as of v3.0.0 (May 2026)—fully independent, empowering Percona and community to drive features . **Crunchy CRD migration**: all Crunchy CRDs renamed and moved under `upstream.pgv2.percona.com`—legacy CRDs preserved alongside new ones for seamless migration without manual intervention . **LDAP authentication** (v2.9.0)—centralizes database access around corporate identity systems . **cert-manager auto-detection**—Operator requests certificates from cert-manager when deployed . **Major upgrades** use official Percona Docker image `percona/percona-distribution-postgresql-upgrade` . **Namespace scoping** for OLM installations—honors OperatorGroup settings for all-namespaces or single-namespace modes . **Best for**: teams already on Crunchy PGO wanting a fully independent, actively maintained fork with Percona support—accepting CRD migration.

- **[Strimzi](https://github.com/strimzi/strimzi-kafka-operator)**  
  **Kafka operator for Kubernetes**—manages Kafka clusters, Kafka Connect, MirrorMaker, HTTP Bridge, and Cruise Control via Custom Resources . **KRaft-only**: **ZooKeeper-based Kafka clusters removed in v0.46**—all deployments use **static controller quorums**; dynamic scaling of controller quorums is not supported because Apache Kafka does not yet support migration between static and dynamic quorums . **Deployment**: manual YAML, OLM from OperatorHub.io, or Helm chart . **TLS management**: Cluster Operator automatically sets up and renews TLS certificates for encryption and authentication; manual renewal and key replacement supported . **Listener configuration**: internal (plain, TLS, cluster-ip), external (route, loadbalancer, nodeport, ingress)—TLS required for route and ingress . **Best for**: teams running Kafka on Kubernetes wanting declarative cluster management—accepting KRaft-only architecture and static controller quorum limitations.

- **[Vitess](https://github.com/vitessio/vitess)**  
  **MySQL-compatible horizontal sharding with Kubernetes Operator**—v24.0.0 (April 2026) and Operator v2.17.0 . **Query serving**: **window function pushdown for sharded keyspaces** when `PARTITION BY` aligns with a unique vindex—executes on each shard in parallel for analytical workloads; **view routing rules**; **tablet targeting via `USE keyspace:shard@tablet_type|tablet_alias`** for debugging and cache warming; dynamic `JSON_EXTRACT` path arguments . **VTGate**: GTID-based binlog streaming via new `BinlogDumpGTID` gRPC RPC; session-aware balancer mode; refined replication-lag defaults . **VReplication**: per-shard start/stop control; automatic tablet retry on tablet-specific errors (binlog purging, GTID set mismatches) with failing tablet added to ignore list . **Operator**: **cluster- and keyspace-level backup schedules** (no longer per-shard), configurable backup methods per schedule, shared PITR binlog storage, **Kubernetes 1.35 support** . **Observability**: ~150 additional Go runtime metrics exposed via Prometheus across all components . **Best for**: teams needing MySQL-compatible horizontal sharding with zero-downtime resharding—accepting Vitess operational complexity.

- **[CockroachDB Kubernetes Operator](https://github.com/cockroachdb/cockroachdb-operator)**  
  **GA for self-hosted production workloads**—the same operator running **600+ clusters in CockroachDB Cloud** . **Full lifecycle management**: Day 0 secure deployment (TLS via cert-manager, externally managed, or self-signed certificates; post-init SQL for declarative bootstrap of users/databases/settings), Day 1 zero-downtime upgrades and scaling, Day 2 storage/topology/observability (dedicated log stores, WAL failover, storage expansion) . **Multi-region topology**: adding a second region is a declarative change to one field—no runbooks or manual sequencing . **Migration**: opt-in automatic migration controller replaces nodes one at a time with full rollback—legacy Public Operator and StatefulSet Helm charts remain supported until **27.3**, then enter a **12-month maintenance period** . **Source available** at `github.com/cockroachdb/cockroachdb-operator` . **Best for**: teams running self-hosted CockroachDB wanting zero-downtime multi-region topology changes—accepting migration from legacy operator.

- **[Crossplane](https://github.com/crossplane/crossplane)**  
  **Kubernetes-native infrastructure management**—v2.0 (August 2025) extends beyond infrastructure to manage applications alongside cloud resources . **Applications as first-class citizens**: compositions can include **any Kubernetes resource**—provision a database, configure networking, deploy an application, and set up monitoring in one cohesive abstraction . **Namespaced by default**: Composite Resources (XRs) and Managed Resources (MRs) are now namespaced—better isolation, aligns with Kubernetes conventions; cluster-scoped resources are explicit choice . **Declarative day-two operations**: new **Operation** type supports one-off, scheduled, and event-driven workflows for upgrades, backups, and maintenance . **Managed resource filtering**: install only the managed resources you need instead of everything from a provider . **Backward compatibility**: existing compositions, providers, and composite resources continue to work . **Best for**: platform teams wanting a universal control plane for both infrastructure and applications—accepting Crossplane-specific composition concepts.

### Additional Strong Open-Source Options

- **MongoDB Kubernetes Operator** — Official operator for MongoDB Community and Enterprise—manages replica sets, sharded clusters, and backups via Custom Resources. **Best for**: teams running MongoDB on Kubernetes wanting vendor-supported lifecycle management.
- **Redis Enterprise Operator** — Official Redis operator for Kubernetes—Helm chart (public preview) for Redis Enterprise 7.8.6; requires at least three worker nodes . **Limitations**: upgrades and migrations not supported; no multi-namespace, rack-awareness, or Vault integration configuration options; limited testing for Active-Active, air-gapped, and IPv6/dual-stack . **Best for**: teams running Redis Enterprise wanting official Kubernetes support—accepting preview limitations.

**Frameworks for building custom systems**: For **PostgreSQL with CNCF governance and production-grade failover semantics**, **CloudNativePG** provides Lease-based primary election, declarative role management, and OpenTelemetry log export . For **battle-tested PostgreSQL with Patroni HA and PgBouncer pooling**, **Zalando Postgres Operator** has five+ years of production use at Zalando . For **Kafka on Kubernetes**, **Strimzi** is the established operator—accepting KRaft-only architecture . For **MySQL-compatible horizontal sharding**, **Vitess** provides window function pushdown and cluster-level backup schedules . For **CockroachDB with zero-downtime multi-region topology changes**, the **CockroachDB Operator** runs 600+ clusters in CockroachDB Cloud . For **infrastructure and application composition**, **Crossplane 2.0** manages both in one abstraction . For **multi-engine DBaaS**, **KubeDB** powers a 30-day public DBaaS launch with 10+ engines .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Strimzi removed ZooKeeper support in v0.46**: All deployments now use **static KRaft controller quorums**—dynamic scaling of controller quorums is not supported because Apache Kafka does not yet support migration between static and dynamic quorums . Adding/removing controller node pools, scaling controller pools, or changing storage type for controller pools is limited.
- **Percona Operator for PostgreSQL is a hard fork of Crunchy PGO**: Crunchy CRDs are renamed and moved under `upstream.pgv2.percona.com`—legacy CRDs preserved alongside new ones for seamless migration without manual intervention . Brief disruptions to pgBackRest operations may occur during CRD migration (typically 1–2 minutes) .
- **CockroachDB Operator migration timeline**: Legacy Public Operator and StatefulSet Helm charts remain supported until **27.3**, then enter a **12-month maintenance period** . Migrate before the deadline.
- **Redis Enterprise Operator Helm chart is public preview**: **Not supported on production workloads**—only new installations supported; upgrades and migrations not supported; no multi-namespace, rack-awareness, or Vault integration configuration; limited testing for Active-Active, air-gapped, and IPv6/dual-stack .
- **Zalando Postgres Operator v1→v2 migration requires documentation review**: If you have been using Postgres Operator since v1.x, read the migration docs before deploying v2 .
- **CloudNativePG `primaryLease` switchover can be held back**: With asynchronous replication, a replica can lag behind the primary—promotion is held back until the replica has all data from the previous primary. Options: wait, promote anyway by removing the `cnpg.io/position` annotation from the Lease, or cancel with `kubectl cnpg promote --force`. Failovers are never held back .
- **Crossplane 2.0 namespaced by default**: Composite Resources and Managed Resources are now namespaced—cluster-scoped resources are an explicit choice . Existing compositions continue to work.
- **KubeDB is commercial**: The 30-day DBaaS launch and 10+ engine support are enterprise-grade capabilities—KubeDB is not free software .

---

**Made for platform engineers, database administrators, and SREs evaluating Kubernetes database operator infrastructure.**  
Let's make operator choices more open, lifecycle-aware, and honestly scoped.
