![Awesome Edge Database Connection Pooling](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Focus-Serverless%20%26%20Edge%20DB%20Pooling-0ea5e9?style=flat-square" alt="Focus" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Edge Database Connection Pooling

## 🌐 Top Edge Database Connection Pooling Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Serverless & Edge Connection Pooling, Transaction-Mode Multiplexing, Read/Write Splitting, Query Caching Proxies & Zero-Downtime Failover*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Database Connection Pooling**. These proxies and connection multiplexers solve the connection-exhaustion bottleneck of serverless functions, edge workers, and high-concurrency microservices—maintaining warm regional database connection pools, multiplexing thousands of ephemeral client sessions over a few persistent TCP/TLS sockets, splitting read/write traffic, and accelerating edge-to-origin queries.

**Examples** include Cloudflare Hyperdrive, PgBouncer (Managed/Cloud), Amazon RDS Proxy, Supabase Supavisor, Neon Connection Pooler, PlanetScale, Prisma Accelerate, ScaleGrid, ProxySQL (Enterprise), and Heimdall Data (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-tenant Postgres connection poolers (Supavisor, PgBouncer, PgCat, PgDog, Odyssey, pgagroal), MySQL/MariaDB proxies (ProxySQL, Vitess VTGate, MaxScale), Redis/Memcached poolers (Twemproxy, Predixy), and protocol-aware SQL accelerators — ideal for backend engineers, serverless architects, DBAs, and SREs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The edge and serverless database connection pooling sector sits within the broader **$80B–$100B+ Database Management Software (DBMS)** and rapidly expanding **Cloud DBaaS** markets, serving as critical infrastructure for serverless functions, edge workers, and microservices. The sector is **highly fragmented** across database-specific open-source proxies (PgBouncer, ProxySQL), hyperscaler-managed proxies (AWS RDS Proxy), and modern serverless DBaaS platforms (Supabase, Neon, PlanetScale, Cloudflare Hyperdrive) rather than being a winner-take-all market.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon RDS Proxy](https://amazon.com)** | Fully managed, highly available database proxy for Amazon RDS and Aurora that pools and shares database connections, reduces failover times by up to 66%, and enforces IAM authentication. | Starts at **$0.015 per vCPU-hour** (or ~$0.015/ACU-hour for Aurora Serverless v2; minimum 2 vCPUs for standard RDS instances). | **No free tier or free trial** (excluded from AWS Free Tier; billed continuously per vCPU-hour while provisioned). | **~$2.7T–$2.85T** market cap; AWS FY25 revenue **$128.7B** (Amazon **$716.9B**) |
| **[Cloudflare Hyperdrive](https://cloudflare.com)** | Globally distributed database connector and connection pooler that turns regional PostgreSQL and MySQL databases into fast, globally accessible databases from Cloudflare Workers with edge query caching. | Workers Paid plan starts at **$5/month** (includes unlimited Hyperdrive queries, 10M Workers requests, and 30M CPU ms/month). | **Free forever (Workers Free):** 100,000 database queries/day (resets 00:00 UTC) and up to 20 origin connections per Hyperdrive config. | **~$105B–$125B** market cap; **$2.17B** FY25 revenue (~$2.73B TTM) |
| **[Supabase Supavisor (Managed Cloud Pooler)](https://supabase.com)** | Cloud-native, multi-tenant PostgreSQL connection pooler built into Supabase handling millions of concurrent serverless and edge connections via IPv4/IPv6 transaction mode. | Pro plan starts at **$25/month** (includes $10 compute credit for Micro compute with 200 pooler connections, 8 GB DB, 250 GB egress). | **Free forever:** 2 active projects, 500 MB DB, 1 GB file storage, 5 GB uncached + 5 GB cached egress/month; projects pause after 7 days of inactivity. | **$10.5B** valuation; **~$170M–$250M+** ARR |
| **[Aiven for PostgreSQL & MySQL (Built-in Pooler)](https://aiven.io)** | Managed open-source data cloud providing configurable per-service PgBouncer connection pools, private networking, and automated zero-downtime upgrades. | Developer tier starts at **$5/month** (1 CPU, 1 GB RAM, 8 GB storage, always-on). | **Free forever:** 1 single-node VM (1 CPU, 1 GB RAM, 1 GB storage), max 20 connections, no static IPs/VPC, powers off after extended inactivity. | **~$3B** valuation; **$100M+** ARR |
| **[Neon Connection Pooler](https://neon.tech)** | Managed PgBouncer-powered connection pooling built into Neon serverless Postgres supporting up to 10,000+ concurrent pooled connections alongside instant compute autoscaling. | Launch plan starts at **$0.106 per CU-hour** + **$0.35/GB-month** storage (usage-based, up to 20 GB storage and 16 CU autoscaling). | **Free forever:** 100 projects, 1 GB storage/project, 100 CU-hours/project, 5 GB egress/project, 10 branches, scales to zero after 5 min inactivity. | **$1B** acquisition by Databricks (May 2025); **~$15M–$25M+** est. ARR |
| **[PlanetScale (VTGate Serverless Driver & Pooler)](https://planetscale.com)** | Cloud-native MySQL platform powered by Vitess providing built-in connection pooling, HTTP/Fetch serverless drivers for edge runtimes, and zero-downtime shard routing. | Single-node Postgres starts at **$5/month** (PS-5); HA Postgres starts at **$15/month**; Vitess (MySQL) clusters start at **$39/month**. | **No free tier or free trial** (Hobby tier deprecated April 2024; charges begin immediately upon database creation). | **$1B** valuation; **~$10M–$15M+** est. ARR |
| **[Crunchy Bridge (Managed PgBouncer)](https://crunchydata.com)** | Managed cloud PostgreSQL service offering built-in transaction and session connection pooling, automated failover, and multi-region read replicas. | `Hobby-0` tier starts at **$9–$10/month** (prorated to the second based on usage). | **No permanent free tier or free trial** (billed per second/hour from provisioning on `Hobby-0` and above). | **~$250M** acquisition by Snowflake (June 2025); **$30M+** est. ARR |
| **[Prisma Accelerate](https://prisma.io)** | Global database connection pooler and managed edge query cache enabling serverless and edge applications to maintain warm database pools across global regions. | Starter plan starts at **$10/month**; Pro plan starts at **$49/month** (plus usage overages). | **Free forever:** 60,000 database operations/month and 1 KiB egress/query with hard spend limits enabled by default. | **Private** (VC-backed, undisclosed valuation) |
| **[ScaleGrid (Managed Connection Pooling)](https://scalegrid.io)** | Multi-cloud Database-as-a-Service (DBaaS) platform featuring integrated PgBouncer and ProxySQL connection pooling, automated failovers, and high-availability clusters. | Dedicated hosting starts at **$10/month** (Redis), **$13/month** (PostgreSQL), **$18/month** (MongoDB), and **$23/month** (MySQL). | **7-day free trial** (no credit card required): limited to 1 Micro standalone instance per DB type (Clone, Peek at Backup, and Scaling disabled; BYOC trials have no feature limits). | **Private** (~**$2.2M** est. annual revenue) |
| **[Heimdall Data](https://heimdalldata.com)** | Database proxy platform offering intelligent connection pooling, automated read/write splitting, SQL query caching into Redis/Hazelcast, and Active Directory authentication. | Commercial/Enterprise packages start around **$210–$420/month** (or hourly via AWS/Azure/GCP/Oracle Marketplaces). | **Free Developer Edition** for non-production/PoC use, plus **14–30 day cloud marketplace free trials** (varies by cloud provider). | **Private** (~**$500K–$600K** est. annual revenue) |



## 🛠️ Open-Source GitHub Projects

- **[Envoy Proxy (Postgres & MySQL Network Filters)](https://github.com/envoyproxy/envoy)** [![GitHub stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  CNCF graduated cloud-native edge and service proxy featuring L4 TCP connection pooling, TLS termination, and wire-protocol inspection filters for PostgreSQL, MySQL, MongoDB, and Redis.

- **[Neon Proxy (`neondatabase/neon`)](https://github.com/neondatabase/neon)** [![GitHub stars](https://img.shields.io/github/stars/neondatabase/neon?style=social&color=white)](https://github.com/neondatabase/neon/stargazers)  
  Open-source serverless Postgres proxy written in Rust supporting SQL-over-HTTP for edge runtimes, SNI-based tenant routing, and integrated PgBouncer pooling.

- **[Vitess (`vitessio/vitess` - VTGate)](https://github.com/vitessio/vitess)** [![GitHub stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated open-source database clustering system featuring `VTGate`, a stateless proxy that pools MySQL connections, routes sharded queries, and shields backends from connection storms.

- **[ShardingSphere-Proxy (Apache ShardingSphere)](https://github.com/apache/shardingsphere)** [![GitHub stars](https://img.shields.io/github/stars/apache/shardingsphere?style=social&color=white)](https://github.com/apache/shardingsphere/stargazers)  
  Open-source distributed database proxy supporting PostgreSQL and MySQL wire protocols with connection pooling, data sharding, read/write splitting, and encryption.

- **[MySQL Router (`mysql/mysql-server`)](https://github.com/mysql/mysql-server)** [![GitHub stars](https://img.shields.io/github/stars/mysql/mysql-server?style=social&color=white)](https://github.com/mysql/mysql-server/stargazers)  
  Lightweight open-source middleware part of MySQL InnoDB Cluster providing transparent client connection routing, pooling, and failover across primary and replica nodes.

- **[Twemproxy (`twitter/twemproxy` / nutcracker)](https://github.com/twitter/twemproxy)** [![GitHub stars](https://img.shields.io/github/stars/twitter/twemproxy?style=social&color=white)](https://github.com/twitter/twemproxy/stargazers)  
  Fast, lightweight open-source proxy for Memcached and Redis protocols developed at Twitter to dramatically reduce open connection counts on backend cache servers.

- **[CloudNativePG](https://github.com/cloudnative-pg/cloudnative-pg)** [![GitHub stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers)  
  CNCF open-source Kubernetes operator for PostgreSQL featuring declarative, zero-downtime `Pooler` custom resources built on PgBouncer with automated TLS certificate rotation.

- **[Patroni](https://github.com/zalando/patroni)** [![GitHub stars](https://img.shields.io/github/stars/zalando/patroni?style=social&color=white)](https://github.com/zalando/patroni/stargazers)  
  High-availability PostgreSQL cluster manager frequently paired with HAProxy and PgBouncer to ensure pooled connections automatically follow the active primary node.

- **[HAProxy](https://github.com/haproxy/haproxy)** [![GitHub stars](https://img.shields.io/github/stars/haproxy/haproxy?style=social&color=white)](https://github.com/haproxy/haproxy/stargazers)  
  Industry-standard open-source TCP/HTTP load balancer and reverse proxy widely deployed in front of PgBouncer and ProxySQL clusters for health-checked database VIP routing.

- **[ProxySQL](https://github.com/sysown/proxysql)** [![GitHub stars](https://img.shields.io/github/stars/sysown/proxysql?style=social&color=white)](https://github.com/sysown/proxysql/stargazers)  
  High-performance, protocol-aware open-source proxy for MySQL, MariaDB, and Percona Server offering connection multiplexing, dynamic read/write splitting, query rewriting, and zero-downtime hostgroup failover.

- **[PgDog](https://github.com/pgdogdev/pgdog)** [![GitHub stars](https://img.shields.io/github/stars/pgdogdev/pgdog?style=social&color=white)](https://github.com/pgdogdev/pgdog/stargazers)  
  High-performance PostgreSQL transaction pooler, load balancer, and sharding proxy written in Rust, designed for high-concurrency serverless and microservice workloads.

- **[Readyset](https://github.com/readysettech/readyset)** [![GitHub stars](https://img.shields.io/github/stars/readysettech/readyset?style=social&color=white)](https://github.com/readysettech/readyset/stargazers)  
  Lightweight open-source SQL caching and connection proxy written in Rust that sits in front of PostgreSQL or MySQL, incrementally maintaining materialized query results at the edge.

- **[PgBouncer](https://github.com/pgbouncer/pgbouncer)** [![GitHub stars](https://img.shields.io/github/stars/pgbouncer/pgbouncer?style=social&color=white)](https://github.com/pgbouncer/pgbouncer/stargazers)  
  Flagship, ultra-lightweight open-source connection pooler for PostgreSQL written in C supporting session, transaction, and statement pooling modes with minimal memory overhead (~2KB per connection).

- **[Crunchy Postgres Operator (`CrunchyData/postgres-operator`)](https://github.com/CrunchyData/postgres-operator)** [![GitHub stars](https://img.shields.io/github/stars/CrunchyData/postgres-operator?style=social&color=white)](https://github.com/CrunchyData/postgres-operator/stargazers)  
  Open-source Kubernetes operator that automatically provisions, scales, and manages high-availability PgBouncer connection pooling sidecars and deployments alongside PostgreSQL clusters.

- **[PgCat](https://github.com/postgresml/pgcat)** [![GitHub stars](https://img.shields.io/github/stars/postgresml/pgcat?style=social&color=white)](https://github.com/postgresml/pgcat/stargazers)  
  High-performance, multi-threaded PostgreSQL connection pooler and proxy written in Rust featuring transaction pooling, read/write query splitting, sharding, and automatic replica failover.

- **[Odyssey (Yandex)](https://github.com/yandex/odyssey)** [![GitHub stars](https://img.shields.io/github/stars/yandex/odyssey?style=social&color=white)](https://github.com/yandex/odyssey/stargazers)  
  Advanced, multi-threaded PostgreSQL connection pooler and request router engineered in C for high-throughput production workloads with per-user/database routing and TLS support.

- **[mcrouter (Meta)](https://github.com/facebook/mcrouter)** [![GitHub stars](https://img.shields.io/github/stars/facebook/mcrouter?style=social&color=white)](https://github.com/facebook/mcrouter/stargazers)  
  Battle-tested open-source Memcached protocol router developed by Meta for pooling connections, sharding keys, and replicating traffic across distributed cache tiers.

- **[Supavisor (`supabase/supavisor`)](https://github.com/supabase/supavisor)** [![GitHub stars](https://img.shields.io/github/stars/supabase/supavisor?style=social&color=white)](https://github.com/supabase/supavisor/stargazers)  
  Modern, cloud-native, multi-tenant PostgreSQL connection pooler written in Elixir capable of multiplexing millions of concurrent client connections across distributed cluster nodes.

- **[Predixy](https://github.com/joyieldInc/predixy)** [![GitHub stars](https://img.shields.io/github/stars/joyieldInc/predixy?style=social&color=white)](https://github.com/joyieldInc/predixy/stargazers)  
  High-performance, multi-threaded open-source proxy for Redis Sentinel and Redis Cluster offering connection pooling, read/write splitting, and pipelining.

- **[MariaDB MaxScale](https://github.com/mariadb-corporation/MaxScale)** [![GitHub stars](https://img.shields.io/github/stars/mariadb-corporation/MaxScale?style=social&color=white)](https://github.com/mariadb-corporation/MaxScale/stargazers)  
  Intelligent open-source database proxy for MariaDB and MySQL providing connection pooling, transparent read/write splitting, firewall filtering, and automatic primary switchover.

- **[pgagroal](https://github.com/pgagroal/pgagroal)** [![GitHub stars](https://img.shields.io/github/stars/pgagroal/pgagroal?style=social&color=white)](https://github.com/pgagroal/pgagroal/stargazers)  
  High-performance, protocol-native PostgreSQL connection pooler written in C with zero-copy I/O, Prometheus metrics, and dynamic configuration reloads.

- **[pgpool-II](https://github.com/pgpool/pgpool2)** [![GitHub stars](https://img.shields.io/github/stars/pgpool/pgpool2?style=social&color=white)](https://github.com/pgpool/pgpool2/stargazers)  
  Comprehensive open-source PostgreSQL middleware providing connection pooling, automatic load balancing across read replicas, automated failover, and in-memory query caching.

- **[VIP-Manager](https://github.com/cybertec-postgresql/vip-manager)** [![GitHub stars](https://img.shields.io/github/stars/cybertec-postgresql/vip-manager?style=social&color=white)](https://github.com/cybertec-postgresql/vip-manager/stargazers)  
  Lightweight open-source utility managing Virtual IP addresses based on Patroni/etcd consensus state for seamless database proxy failover.

- **[pgbouncer_exporter (`prometheus-community/pgbouncer_exporter`)](https://github.com/prometheus-community/pgbouncer_exporter)** [![GitHub stars](https://img.shields.io/github/stars/prometheus-community/pgbouncer_exporter?style=social&color=white)](https://github.com/prometheus-community/pgbouncer_exporter/stargazers)  
  Official Prometheus exporter for monitoring PgBouncer active/waiting client counts, server pool saturation, query wait times, and transaction throughput.

## ⭐ Star History
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Database-Connection-Pooling&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Database-Connection-Pooling&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Edge Database Connection Pooling**! 🙏  
If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your team, serverless architects, DBAs, and SREs

☕ Want to support ongoing curation and open-source maintenance? You can [buy me a coffee via GitHub Sponsors](https://github.com/sponsors/ishandutta2007)!
