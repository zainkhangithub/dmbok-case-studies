# Database Management
## Chapter 6: Data Storage and Operations — DAMA-DMBOK2

### Case Study: eShop Order Management Dataset
**Dataset:** eShop Order Management Dataset (customer orders, product inventory, payment transactions, shipping records, return requests, vendor fulfillment data across an e-commerce platform processing 500,000 orders daily)
**Industry:** E-Commerce
**Scenario:** eShop is a mid-size e-commerce platform processing 500,000 daily orders with 50 million registered customers. The database infrastructure includes PostgreSQL clusters, MongoDB for product catalogs, and Redis for caching. Database management challenges include replication lag during peak sales, growing storage costs, inconsistent backup practices, and a recent 4-hour outage due to an unplanned schema change. A comprehensive database management program is needed.

---

### Prompt 1: Design Database Management Framework

```
You are a DAMA-DMBOK2 database management expert. Design a comprehensive database management framework for eShop's multi-database environment.

Context:
- eShop Order Management Dataset: 500K orders/day, 50M customers, PostgreSQL + MongoDB + Redis
- Recent 4-hour outage from unplanned schema change cost $2.5M in lost revenue
- 8 DBAs managing 45 database instances across production, staging, and development
- No standardized database management practices, runbooks, or operational procedures

Deliverables:
1. Database management framework covering:
   - Database provisioning and configuration standards
   - Change management process (preventing unplanned schema changes)
   - Monitoring and alerting standards (metrics, thresholds, escalation)
   - Backup and recovery procedures (RPO/RTO targets by database)
   - Security management (access control, encryption, auditing)
   - Capacity planning and scaling procedures
   - Incident management and root cause analysis
   - Documentation and knowledge management
2. Database inventory and classification:
   - All 45 instances cataloged: purpose, technology, size, criticality, SLA, owner
   - Criticality tiers: Tier 1 (order processing — 99.99%), Tier 2 (analytics — 99.9%), Tier 3 (dev/test — 99%)
   - Technology-specific management standards per database type
3. Operational runbooks for each database type:
   - PostgreSQL: health checks, vacuum management, replication monitoring, failover procedures
   - MongoDB: replica set management, sharding operations, compaction, index management
   - Redis: memory management, persistence configuration, cluster operations
4. DBA team operating model:
   - On-call rotation and escalation procedures
   - Skill matrix and cross-training plan
   - Automation priorities to reduce manual DBA workload
   - Vendor support engagement procedures
5. Database management KPIs:
   - Availability by tier, MTTR, MTBF
   - Change success rate, backup success rate
   - Performance metrics (query latency, connection utilization)
   - Capacity utilization and forecast accuracy

Include operational runbooks, monitoring configurations, and incident response procedures.
```

---

### Prompt 2: Implement Backup, Recovery, and High Availability

```
You are a database reliability engineer. Implement comprehensive backup, recovery, and high availability for eShop.

Context:
- eShop Order Management Dataset: revenue-critical databases with strict availability requirements
- Current backup: nightly pg_dump to local disk — no offsite copies, no point-in-time recovery capability
- RPO targets: order database (5 minutes), product catalog (1 hour), analytics (24 hours)
- RTO targets: order database (15 minutes), product catalog (30 minutes), analytics (4 hours)
- Cloud: AWS deployment with multi-AZ capability

Deliverables:
1. Backup strategy design:
   - PostgreSQL backup strategy:
     - Continuous WAL archiving for point-in-time recovery
     - Daily base backups via pg_basebackup
     - Backup retention: 30 days local, 1 year S3, 7 years Glacier
     - Backup encryption and integrity verification
   - MongoDB backup strategy:
     - Ops Manager continuous backup or Atlas backup
     - Snapshot-based backups with oplog for PITR
     - Consistent backups across sharded cluster
   - Redis backup strategy:
     - RDB snapshots + AOF for persistence
     - Backup frequency aligned with data volatility
   - Cross-database backup coordination
   - Backup monitoring and alerting
2. Recovery procedures:
   - PostgreSQL PITR restoration procedure (step-by-step)
   - MongoDB point-in-time restoration procedure
   - Full database rebuild procedure
   - Partial recovery (single table/collection)
   - Recovery testing schedule and methodology
   - Recovery drill program (quarterly recovery exercises)
3. High availability architecture:
   - PostgreSQL: streaming replication with automatic failover (Patroni/pg_auto_failover)
   - MongoDB: replica set configuration with automatic elections
   - Redis: Sentinel for HA, cluster mode for scalability
   - Load balancing and connection routing
   - Multi-AZ deployment for each database type
4. Disaster recovery:
   - Cross-region DR strategy (primary: us-east-1, DR: us-west-2)
   - DR failover procedures and automation
   - DR testing cadence and scope
   - Data consistency validation post-failover
5. Operational automation:
   - Automated backup verification (restore and validate daily)
   - Automated failover testing in non-production
   - Self-healing for common failure scenarios
   - Chaos engineering for database resilience testing

Include detailed runbook procedures, architecture diagrams, and DR test plans.
```

---

### Prompt 3: Optimize Database Operations

```
You are a database operations optimization specialist. Design optimized database operations for eShop.

Context:
- eShop Order Management Dataset: growing data volumes (10TB PostgreSQL, 5TB MongoDB, 500GB Redis)
- Peak traffic during flash sales: 10x normal load, causing replication lag and timeouts
- Storage costs growing 40% annually with no data lifecycle management
- DBA team spending 70% of time on reactive firefighting instead of proactive optimization

Deliverables:
1. Performance optimization program:
   - PostgreSQL optimization:
     - Query performance analysis (pg_stat_statements top queries)
     - Index optimization (unused indexes, missing indexes, bloated indexes)
     - Connection pooling optimization (PgBouncer tuning)
     - Vacuum and autovacuum tuning for high-write tables
     - Table partitioning for order history (time-based)
   - MongoDB optimization:
     - Query profiler analysis and slow query remediation
     - Index optimization (compound indexes, covered queries)
     - Shard key optimization for even distribution
     - WiredTiger cache configuration
   - Redis optimization:
     - Memory analysis and key expiration optimization
     - Pipeline usage for batch operations
     - Data structure optimization (hash vs. string for small objects)
2. Capacity management:
   - Capacity forecasting model (growth projections by database)
   - Scaling triggers and thresholds
   - Horizontal vs. vertical scaling decision framework
   - Storage tiering strategy (hot SSD → warm EBS → cold S3)
   - Cost optimization (reserved instances, right-sizing, compression)
3. Peak traffic management:
   - Pre-sale capacity preparation checklist
   - Read replica scaling for query offloading
   - Connection limit management during peaks
   - Circuit breaker patterns for database protection
   - Post-peak analysis and improvement cycle
4. Automation and self-service:
   - Database provisioning automation (Terraform/CloudFormation)
   - Self-service database for development teams (guardrails + autonomy)
   - Automated performance regression detection
   - ChatOps for common DBA operations
5. Observability:
   - Unified database monitoring dashboard (Grafana + Prometheus)
   - Custom metrics for business-critical queries
   - Anomaly detection for performance degradation
   - SLA reporting automation

Include performance tuning scripts, monitoring configurations, and capacity planning models.
```

---

### Prompt 4: Manage Database Technology Evolution

```
You are a database technology strategy specialist. Design a database technology evolution roadmap for eShop.

Context:
- eShop Order Management Dataset: current stack (PostgreSQL 13, MongoDB 5.0, Redis 6) needs modernization
- Evaluating: PostgreSQL 16 upgrade, MongoDB 7 features, Redis 7, potential move to managed services (RDS, Atlas, ElastiCache)
- Considering new technologies: Elasticsearch for product search, ClickHouse for analytics, CockroachDB for global distribution
- Budget pressure: reduce database operations cost by 30% while improving capability

Deliverables:
1. Technology assessment framework:
   - Current technology health assessment (version currency, support status, feature gaps)
   - Upgrade impact analysis for each database
   - New technology evaluation criteria (performance, cost, operational complexity, team skills, vendor viability)
   - Total cost of ownership comparison: self-managed vs. managed services
2. Upgrade roadmap:
   - PostgreSQL 13 → 16: new features leverage (logical replication improvements, JSON improvements), migration plan, testing strategy
   - MongoDB 5.0 → 7.0: queryable encryption, time series improvements, migration plan
   - Redis 6 → 7: Redis Functions, ACL improvements, migration plan
   - Risk assessment and rollback plans for each upgrade
3. Managed services evaluation:
   - Amazon RDS PostgreSQL vs. self-managed: cost, performance, operations comparison
   - MongoDB Atlas vs. self-managed: feature comparison, cost analysis
   - Amazon ElastiCache vs. self-managed Redis: operational benefit analysis
   - Migration plan to managed services (if recommended)
4. New technology evaluation:
   a) Elasticsearch for product search:
      - Use case analysis, architecture design, cost projection
      - Integration with existing product catalog (MongoDB)
   b) ClickHouse for analytics:
      - Replacing analytical queries on PostgreSQL
      - Cost and performance comparison
   c) CockroachDB for global distribution:
      - Feasibility for global order processing
      - Comparison with PostgreSQL + read replicas
5. Technology roadmap (3-year):
   - Year 1: Upgrades, managed services migration, Elasticsearch addition
   - Year 2: Analytics modernization, global distribution evaluation
   - Year 3: Next-generation capabilities, serverless database evaluation

Include evaluation matrices, cost comparisons, and migration timelines.
```
