# Awesome-Edge-Database-Connection-Pooling

# Top Edge Database Connection Pooling Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Serverless & Edge Connection Pooling, Transaction-Mode Multiplexing, Read/Write Splitting, Query Caching Proxies & Zero-Downtime Failover*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Database Connection Pooling**. These proxies and connection multiplexers solve the connection-exhaustion bottleneck of serverless functions, edge workers, and high-concurrency microservices—maintaining warm regional database connection pools, multiplexing thousands of ephemeral client sessions over a few persistent TCP/TLS sockets, splitting read/write traffic, and accelerating edge-to-origin queries.

**Examples** include Cloudflare Hyperdrive, PgBouncer (Managed/Cloud), Amazon RDS Proxy, Supabase Supavisor, Neon Connection Pooler, PlanetScale, Prisma Accelerate, ScaleGrid, ProxySQL (Enterprise), and Heimdall Data (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-tenant Postgres connection poolers (Supavisor, PgBouncer, PgCat, Odyssey), MySQL/MariaDB proxies (ProxySQL, Vitess VTGate, MaxScale), Redis/Memcached poolers (Twemproxy, Predixy), and protocol-aware SQL accelerators — ideal for backend engineers, serverless architects, DBAs, and SREs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Hyperdrive](https://cloudflare.com)**  
  Globally distributed database connector and connection pooler that turns regional PostgreSQL and MySQL databases into fast, globally accessible databases from Cloudflare Workers with edge query caching.

- **[Amazon RDS Proxy](https://amazon.com)**  
  Fully managed, highly available database proxy for Amazon RDS and Aurora that pools and shares database connections, reduces failover times by up to 66%, and enforces IAM authentication.

- **[Supabase Supavisor (Managed Cloud Pooler)](https://supabase.com)**  
  Cloud-native, multi-tenant PostgreSQL connection pooler built into Supabase handling millions of concurrent serverless and edge connections via IPv4/IPv6 transaction mode.

- **[Neon Connection Pooler](https://neon.tech)**  
  Managed PgBouncer-powered connection pooling built into Neon serverless Postgres supporting up to 10,000+ concurrent pooled connections alongside instant compute autoscaling.

- **[PlanetScale (VTGate Serverless Driver & Pooler)](https://planetscale.com)**  
  Cloud-native MySQL platform powered by Vitess providing built-in connection pooling, HTTP/Fetch serverless drivers for edge runtimes, and zero-downtime shard routing.

- **[Prisma Accelerate](https://prisma.io)**  
  Global database connection pooler and managed edge query cache enabling serverless and edge applications to maintain warm database pools across global regions.

- **[ScaleGrid (Managed Connection Pooling)](https://scalegrid.io)**  
  Multi-cloud Database-as-a-Service (DBaaS) platform featuring integrated PgBouncer and ProxySQL connection pooling, automated failovers, and high-availability clusters.

- **[Heimdall Data](https://heimdalldata.com)**  
  Database proxy platform offering intelligent connection pooling, automated read/write splitting, SQL query caching into Redis/Hazelcast, and Active Directory authentication.

- **[Crunchy Bridge (Managed PgBouncer)](https://crunchydata.com)**  
  Managed cloud PostgreSQL service offering built-in transaction and session connection pooling, automated failover, and multi-region read replicas.

- **[Aiven for PostgreSQL & MySQL (Built-in Pooler)](https://aiven.io)**  
  Managed open-source data cloud providing configurable per-service PgBouncer connection pools, private networking, and automated zero-downtime upgrades.

## Open-Source GitHub Projects

- **[PgBouncer](https://github.com)**  
  Flagship, ultra-lightweight open-source connection pooler for PostgreSQL written in C supporting session, transaction, and statement pooling modes with minimal memory overhead (~2KB per connection).

- **[Supavisor (`supabase/supavisor`)](https://github.com)**  
  Modern, cloud-native, multi-tenant PostgreSQL connection pooler written in Elixir capable of multiplexing millions of concurrent client connections across distributed cluster nodes.

- **[PgCat](https://github.com)**  
  High-performance, multi-threaded PostgreSQL connection pooler and proxy written in Rust featuring transaction pooling, read/write query splitting, sharding, and automatic replica failover.

- **[Odyssey (Yandex)](https://github.com)**  
  Advanced, multi-threaded PostgreSQL connection pooler and request router engineered in C for high-throughput production workloads with per-user/database routing and TLS support.

- **[pgpool-II](https://github.com)**  
  Comprehensive open-source PostgreSQL middleware providing connection pooling, automatic load balancing across read replicas, automated failover, and in-memory query caching.

- **[ProxySQL](https://github.com)**  
  High-performance, protocol-aware open-source proxy for MySQL, MariaDB, and Percona Server offering connection multiplexing, dynamic read/write splitting, query rewriting, and zero-downtime hostgroup failover.

- **[Vitess (`vitessio/vitess` - VTGate)](https://github.com)**  
  CNCF graduated open-source database clustering system featuring `VTGate`, a stateless proxy that pools MySQL connections, routes sharded queries, and shields backends from connection storms.

- **[MariaDB MaxScale](https://github.com)**  
  Intelligent open-source database proxy for MariaDB and MySQL providing connection pooling, transparent read/write splitting, firewall filtering, and automatic primary switchover.

- **[MySQL Router](https://github.com)**  
  Lightweight open-source middleware part of MySQL InnoDB Cluster providing transparent client connection routing, pooling, and failover across primary and replica nodes.

- **[Readyset](https://github.com)**  
  Lightweight open-source SQL caching and connection proxy written in Rust that sits in front of PostgreSQL or MySQL, incrementally maintaining materialized query results at the edge.

- **[ShardingSphere-Proxy (Apache ShardingSphere)](https://github.com)**  
  Open-source distributed database proxy supporting PostgreSQL and MySQL wire protocols with connection pooling, data sharding, read/write splitting, and encryption.

- **[Twemproxy (`twitter/twemproxy` / nutcracker)](https://github.com)**  
  Fast, lightweight open-source proxy for Memcached and Redis protocols developed at Twitter to dramatically reduce open connection counts on backend cache servers.

- **[Predixy](https://github.com)**  
  High-performance, multi-threaded open-source proxy for Redis Sentinel and Redis Cluster offering connection pooling, read/write splitting, and pipelining.

- **[mcrouter (Meta)](https://github.com)**  
  Battle-tested open-source Memcached protocol router developed by Meta for pooling connections, sharding keys, and replicating traffic across distributed cache tiers.

- **[Envoy Proxy (Postgres & MySQL Network Filters)](https://github.com)**  
  CNCF graduated cloud-native edge and service proxy featuring L4 TCP connection pooling, TLS termination, and wire-protocol inspection filters for PostgreSQL, MySQL, MongoDB, and Redis.

- **[HAProxy](https://github.com)**  
  Industry-standard open-source TCP/HTTP load balancer and reverse proxy widely deployed in front of PgBouncer and ProxySQL clusters for health-checked database VIP routing.

- **[Crunchy Postgres Operator (`CrunchyData/postgres-operator`)](https://github.com)**  
  Open-source Kubernetes operator that automatically provisions, scales, and manages high-availability PgBouncer connection pooling sidecars and deployments alongside PostgreSQL clusters.

- **[CloudNativePG](https://github.com)**  
  CNCF open-source Kubernetes operator for PostgreSQL featuring declarative, zero-downtime `Pooler` custom resources built on PgBouncer with automated TLS certificate rotation.

- **[Neon Proxy (`neondatabase/neon`)](https://github.com)**  
  Open-source serverless Postgres proxy written in Rust supporting SQL-over-HTTP for edge runtimes, SNI-based tenant routing, and integrated PgBouncer pooling.

- **[pg_exporter & pgbouncer_exporter (`prometheus-community/pgbouncer_exporter`)](https://github.com)**  
  Official Prometheus exporter for monitoring PgBouncer active/waiting client counts, server pool saturation, query wait times, and transaction throughput.

### Additional Strong Open-Source Options

- **[VIP-Manager](https://github.com)** — Lightweight open-source utility managing Virtual IP addresses based on Patroni/etcd consensus state for seamless database proxy failover.
- **[Patroni](https://github.com)** — High-availability PostgreSQL cluster manager frequently paired with HAProxy and PgBouncer to ensure pooled connections automatically follow the active primary node.
