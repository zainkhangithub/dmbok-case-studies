# Big Data Technologies
## Chapter 14: Big Data and Data Science — DAMA-DMBOK2

### Case Study: AdTech Clickstream Dataset
**Dataset:** AdTech Clickstream Dataset (50B daily events including ad impressions, clicks, conversions, page views, and user sessions across 500M unique users for a programmatic advertising platform)
**Industry:** Digital Advertising / AdTech
**Scenario:** AdTech Platform serves 50B daily events (impressions, clicks, conversions) across 500M unique users for 10,000 advertisers and 50,000 publishers. They must process bidding decisions in <10ms (real-time bidding/RTB), attribute conversions across 30-day lookback windows, detect click fraud in real-time, and provide next-day reporting to advertisers. Their current infrastructure costs $8M/month and cannot scale beyond current volume. With programmatic ad spending growing 25% annually, they need a 3x capacity increase within 18 months at no more than 20% cost increase. The VP of Engineering must redesign the big data technology stack.

---

### Prompt 1: Hadoop Ecosystem Modernization

```
You are a DAMA-DMBOK2 big data technology architect. Design the modernized big data technology ecosystem for AdTech Platform, transitioning from legacy Hadoop to modern cloud-native architecture.

Context:
- AdTech Clickstream Dataset: 50B events/day, 500M users, 10,000 advertisers, 50,000 publishers
- Current stack: Hadoop (HDFS, MapReduce, Hive, HBase), Kafka, Storm, Cassandra — self-managed on bare metal
- Problems: scaling ceiling, 72-hour recovery time, $8M/month opex, can't hire Hadoop talent
- Requirements: 150B events/day capacity (3x), <10ms RTB decisions, next-day reporting, click fraud detection (<1 second)
- Budget: $9.6M/month maximum (20% increase from current)

Deliverables:
1. Technology ecosystem assessment:
   - Current state analysis:
     - HDFS: 15PB storage, 200 nodes, aging hardware (5+ years), capacity at 85%
     - MapReduce/Hive: batch processing (8-hour overnight jobs), SQL-on-Hadoop for ad-hoc
     - HBase: user profile store (500M rows), real-time lookups for bidding
     - Storm: real-time event processing, unreliable exactly-once, high maintenance
     - Cassandra: event store (wide-column), 50 nodes, compaction issues at scale
     - Kafka: event streaming backbone, 30 brokers, approaching throughput ceiling
   - Pain point analysis:
     - Scaling: adding nodes takes weeks (hardware procurement), linear cost scaling
     - Reliability: HDFS recovery takes 72 hours (NameNode failover), Storm topology restarts lose data
     - Talent: can't hire MapReduce/Storm developers, team spending 60% time on operations
     - Cost: bare metal + data center lease + operations team = $8M/month
     - Agility: 6 months to deploy new analytical pipeline
   - Modernization drivers: scale (3x), reliability (99.99%), cost efficiency (elasticity), talent (industry-standard tools)
2. Target architecture design:
   - Streaming layer (replacing Storm + Kafka):
     - Apache Kafka on Confluent Cloud: managed Kafka, 50B events/day throughput
     - Apache Flink on AWS KDA: stateful stream processing (replacing Storm)
     - Use cases: real-time bidding features, click fraud detection, conversion attribution
   - Storage layer (replacing HDFS + Cassandra):
     - S3 + Apache Iceberg: data lakehouse (replacing HDFS for analytics)
     - Apache Druid: real-time OLAP (replacing Hive for interactive queries)
     - Redis Cluster: real-time user profiles (replacing HBase for RTB lookups)
     - ClickHouse: advertiser reporting (high-performance analytics)
   - Processing layer (replacing MapReduce):
     - Apache Spark on Databricks: batch and micro-batch processing
     - dbt: SQL-based transformation layer for analytics
     - Apache Airflow: workflow orchestration (replacing Oozie)
   - ML layer:
     - Feature store: Feast (real-time features for bidding models)
     - Model serving: Seldon Core on Kubernetes (RTB models)
     - Training: Spark ML + PyTorch on GPU instances
3. Real-time bidding (RTB) infrastructure:
   - Latency budget: 10ms total for bid decision
     - Network: 2ms
     - User profile lookup (Redis): 1ms
     - Feature computation: 2ms
     - Model inference: 3ms
     - Response formatting: 2ms
   - Architecture:
     - Bid request → API gateway → feature assembly (Redis + precomputed) → ML model → bid response
     - Horizontal scaling: 1000+ RTB servers handling 1M QPS (queries per second)
     - Data center placement: edge locations near ad exchanges for minimal network latency
   - User profile store:
     - Redis Cluster: 500M user profiles × 2KB = 1TB in-memory
     - Profile update: streaming from Flink (latest user behavior features)
     - Fallback: if Redis miss, serve bid with reduced features (graceful degradation)
4. Analytics and reporting stack:
   - Real-time analytics (Druid):
     - Pre-aggregated metrics: impressions, clicks, conversions by dimension (advertiser, publisher, campaign, geo, device, time)
     - Query latency: sub-second for common dashboard queries
     - Ingestion: Kafka → Druid real-time ingestion (seconds latency)
     - Retention: 90 days in Druid, older data in Iceberg for long-term analytics
   - Batch analytics (Spark + dbt + Iceberg):
     - Attribution modeling: 30-day multi-touch attribution (overnight batch job)
     - Audience analytics: user segmentation, lookalike modeling
     - Financial: revenue recognition, publisher payments, advertiser billing
   - Advertiser self-service (ClickHouse):
     - Custom reporting API: advertisers query their campaign data
     - Sub-second queries on pre-materialized views
     - Concurrent queries: support 10,000 advertisers querying simultaneously
5. Migration strategy:
   - Phase 1 (Months 1-3): Kafka migration (self-managed → Confluent Cloud), Flink pilot
   - Phase 2 (Months 4-6): Storage migration (HDFS → S3/Iceberg), Redis deployment (replacing HBase)
   - Phase 3 (Months 7-9): Processing migration (MapReduce → Spark), Druid deployment (replacing Hive)
   - Phase 4 (Months 10-12): Storm retirement (replaced by Flink), full decommission of old Hadoop
   - Phase 5 (Months 13-18): Optimization, scale testing to 150B events/day, cost tuning
   - Risk mitigation: run old and new in parallel during each phase, automated comparison tests

Include technology comparison matrices, architecture diagrams, migration timelines, and cost projections.
```

---

### Prompt 2: Apache Spark and Distributed Processing

```
You are a DAMA-DMBOK2 distributed processing specialist. Implement Apache Spark-based processing for AdTech Platform's analytics and ML pipelines.

Context:
- AdTech Clickstream Dataset: 50B events/day, transitioning from MapReduce to Spark
- Spark use cases: overnight batch analytics (attribution, billing), ML feature engineering, audience segmentation, historical backfill
- Platform: Databricks on AWS (managed Spark)
- Scale: process 50B events in <4 hour overnight window, support 50 concurrent data scientists

Deliverables:
1. Spark cluster design:
   - Databricks workspace configuration:
     - Production clusters: auto-scaling (min 50, max 500 nodes), i3.2xlarge (memory-optimized for joins)
     - Dev/test clusters: auto-terminating, smaller scale, spot instances
     - SQL warehouse: serverless SQL for ad-hoc queries (analysts and data scientists)
     - Job clusters: ephemeral clusters for scheduled jobs (cost-efficient)
   - Performance optimization:
     - Adaptive Query Execution (AQE): dynamic partition coalescing, skew join optimization
     - Dynamic allocation: scale workers based on stage requirements
     - Caching: persist frequently accessed DataFrames (user profiles, campaign metadata)
     - Broadcast joins: broadcast small tables (campaigns, advertisers) for map-side joins
2. Batch analytics pipelines:
   - Multi-touch attribution job:
     - Input: 30 days of user events (impressions, clicks, conversions) — 1.5T events
     - Processing: for each conversion, look back 30 days for all touchpoints by same user
     - Attribution models: last-click, first-click, linear, time-decay, data-driven (Shapley)
     - Output: per-campaign, per-publisher attribution credits
     - Runtime target: <3 hours for full 30-day attribution
   - Billing and settlement:
     - Aggregate billable events per advertiser (CPM, CPC, CPA pricing models)
     - Publisher payment calculation (revenue share)
     - Discrepancy detection: flag advertiser-reported vs platform-counted differences
   - Audience segmentation:
     - User clustering based on browsing behavior (K-means on user feature vectors)
     - Lookalike modeling: find users similar to advertisers' best customers
     - Segment refresh: daily update of all user segment memberships
3. ML feature engineering at scale:
   - Feature pipeline (daily):
     - User-level features: browsing history, click patterns, conversion propensity, interests
     - Campaign-level features: CTR, conversion rate, spend rate, pacing
     - Contextual features: time-of-day, day-of-week, device, geo aggregations
   - Feature computation patterns:
     - Window aggregations: count/sum/avg over 1/7/30 day windows per user
     - Session features: session count, avg session duration, pages per session
     - Categorical encoding: one-hot for top-100 sites, embedding for long-tail
   - Feature store integration:
     - Spark computes features → write to Feast offline store (Iceberg)
     - Feast materializes to online store (Redis) for real-time serving
4. Data quality in Spark pipelines:
   - Great Expectations integration:
     - Validate input data before processing (row counts, null rates, distributions)
     - Validate output data after processing (aggregation sanity, no data loss)
     - Alert and quarantine on quality failures
   - Idempotent processing:
     - All Spark jobs designed for safe re-run (overwrite partitions, not append)
     - Exactly-once semantics via Iceberg ACID transactions
   - Monitoring:
     - Spark UI for job performance analysis
     - Custom metrics: rows processed, duration, output size, quality scores
     - Alerting on job failure, SLA breach, data quality regression
5. Cost optimization for Spark:
   - Spot instances: use AWS spot for 80% of workers (70% cost savings, handle interruptions)
   - Cluster right-sizing: analyze utilization, reduce over-provisioned clusters
   - Data optimization: Iceberg compaction, Z-ORDER, predicate pushdown
   - Scheduling: stack batch jobs in off-peak hours (cheaper spot pricing)
   - Reserved capacity: reserved instances for min cluster size (guaranteed availability)

Include Spark job code (PySpark), Databricks workspace configuration, performance tuning settings, and cost analysis.
```

---

### Prompt 3: Apache Kafka and Stream Processing

```
You are a DAMA-DMBOK2 streaming technology specialist. Implement Kafka and Flink-based stream processing for AdTech Platform.

Context:
- AdTech Clickstream Dataset: 50B events/day streaming, transitioning from Storm to Flink
- Streaming use cases: real-time bidding features, click fraud detection, conversion attribution (streaming), campaign pacing
- Platform: Confluent Cloud (Kafka) + Amazon Kinesis Data Analytics for Flink (managed Flink)
- Requirements: <1 second processing latency, exactly-once semantics, 99.99% availability

Deliverables:
1. Kafka architecture for AdTech:
   - Topic design:
     - ad_impressions: 100 partitions, key=user_id, retention 7 days (hot path)
     - ad_clicks: 50 partitions, key=user_id, retention 7 days
     - ad_conversions: 20 partitions, key=user_id, retention 30 days
     - user_events: 200 partitions, key=user_id, retention 7 days (page views, sessions)
     - bid_requests: 500 partitions, key=auction_id, retention 1 day
     - fraud_alerts: 10 partitions, key=user_id, retention 30 days
   - Throughput sizing:
     - Total: 580K messages/second sustained (50B/day)
     - Peak: 2M messages/second (during prime advertising hours)
     - Message size: average 500 bytes (impression), 1KB (rich event)
   - Schema management:
     - Confluent Schema Registry: Avro schemas for all topics
     - Schema evolution: backward and forward compatible
     - Schema validation: producer-side validation before publish
2. Flink stream processing jobs:
   - Click fraud detection (real-time):
     - Input: ad_clicks stream
     - Processing:
       - Per-user velocity: clicks per minute, per hour (session window)
       - Device fingerprint analysis: same device clicking multiple ads rapidly
       - Bot pattern detection: regular intervals, impossible geography, known bot signatures
       - ML scoring: fraud probability from streaming features
     - Output: fraud_alerts topic + real-time block action (block further impressions to fraudulent user)
     - Latency target: <1 second from click to fraud determination
   - Streaming conversion attribution:
     - Input: ad_conversions + ad_impressions + ad_clicks
     - Processing:
       - On conversion: look up user's impression/click history (state store)
       - Apply attribution model (last-click for real-time, full multi-touch in batch)
       - Credit appropriate campaigns/publishers
     - Output: attribution_events topic → real-time reporting update
   - Campaign pacing:
     - Input: ad_impressions (spending events)
     - Processing:
       - Per-campaign spend tracking (event-time windows)
       - Budget pacing: compare actual spend rate vs ideal pacing
       - Alert if campaign spending too fast (will exhaust budget early) or too slow
     - Output: pacing_signals → bidding system (adjust bid prices to control spend rate)
3. State management:
   - State backends: RocksDB for large state (user profiles, attribution windows)
   - State size: 500M user states × 5KB average = 2.5TB total state
   - Checkpointing: incremental checkpoints to S3 every 60 seconds
   - State TTL: auto-expire state for users inactive >30 days
   - Rescaling: state redistribution when parallelism changes (auto-scaling)
4. Exactly-once processing:
   - Kafka → Flink → Kafka: exactly-once via Kafka transactions
   - Kafka → Flink → external sink: idempotent writes (deduplication keys)
   - Checkpoint alignment: barrier-based checkpointing for consistent snapshots
   - End-to-end exactly-once guarantee for financial calculations (billing, attribution)
5. Operational excellence:
   - Auto-scaling: scale Flink parallelism based on Kafka consumer lag
   - Monitoring: Flink metrics → Prometheus → Grafana (backpressure, latency, throughput)
   - Alerting: consumer lag >30 seconds, checkpoint failure, job restart
   - Deployment: savepoint-based upgrades (no data loss during deployment)
   - Disaster recovery: multi-AZ, automatic failover, <60 second recovery

Include Flink job code (Java/Scala), Kafka configuration, monitoring dashboards, and operational procedures.
```

---

### Prompt 4: NoSQL and Distributed Storage

```
You are a DAMA-DMBOK2 distributed storage specialist. Implement the NoSQL and distributed storage layer for AdTech Platform.

Context:
- AdTech Clickstream Dataset: multiple storage needs — real-time lookups, time-series events, OLAP analytics
- Storage technologies: Redis (real-time profiles), Apache Iceberg on S3 (lakehouse), Apache Druid (OLAP), ClickHouse (reporting)
- Requirements: Redis <1ms lookups, Druid sub-second analytics, Iceberg for petabyte-scale historical data
- Scale: 500M user profiles, 50B events/day, 10PB historical data

Deliverables:
1. Redis Cluster for real-time data:
   - Use case: RTB user profile lookups (<1ms), real-time feature serving, session state
   - Architecture:
     - Redis Cluster: 60 nodes (30 masters + 30 replicas), r6g.2xlarge
     - Memory: 1.5TB total cluster memory for 500M user profiles
     - Data model:
       - User profile: Hash — user:{id} → {interests, segments, recent_sites, device_type, geo}
       - User features: Hash — features:{id} → {click_rate_7d, conversion_rate_30d, spend_affinity}
       - Campaign budget: String — budget:{campaign_id} → remaining_budget (atomic decrement)
       - Frequency cap: Sorted Set — freq:{user_id}:{campaign_id} → timestamps of impressions shown
   - Operations:
     - Write path: Flink → Redis (streaming profile updates)
     - Read path: RTB server → Redis → bid decision (1ms budget)
     - TTL: user profiles expire after 90 days of inactivity
     - Persistence: RDB snapshots every 15 minutes (disaster recovery only, not primary durability)
2. Apache Iceberg data lakehouse:
   - Table design:
     - Raw events table: partitioned by date + event_type, sorted by user_id
     - Enriched events table: partitioned by date + advertiser_id, sorted by user_id
     - Attribution results table: partitioned by date + advertiser_id
     - User segments table: partitioned by date, bucketed by user_id
   - Iceberg advantages for AdTech:
     - Time travel: query data at any point in time (debugging, correction)
     - Schema evolution: add fields without rewriting historical data
     - Partition evolution: change partitioning without data rewrite
     - ACID transactions: concurrent reads/writes without corruption
   - Performance:
     - File format: Parquet with Zstandard compression (70% compression ratio)
     - File size: target 256MB per file (optimal for S3 reads)
     - Compaction: hourly compaction of small files from streaming writes
     - Metadata management: Iceberg catalog on AWS Glue
3. Apache Druid real-time OLAP:
   - Use case: sub-second analytics for real-time dashboards (campaign performance, fraud monitoring)
   - Architecture:
     - Cluster: 12 data nodes (historical), 6 middle managers (real-time), 3 query nodes
     - Ingestion: Kafka → Druid real-time ingestion (Supervisor spec)
     - Segments: hourly segments for recent data, daily segments for historical
   - Schema design:
     - Dimensions: advertiser_id, publisher_id, campaign_id, creative_id, geo_country, geo_city, device_type, os, browser
     - Metrics: impressions (count), clicks (count), conversions (count), revenue (sum), cost (sum)
     - Granularity: minute-level for real-time, hour-level for historical
   - Query patterns:
     - Dashboard: "Show me today's impressions, clicks, CTR by campaign" — <500ms
     - Ad-hoc: "Compare last week vs this week by geography for advertiser X" — <2 seconds
     - Top-N: "Top 10 publishers by revenue today" — <200ms
4. ClickHouse for advertiser reporting:
   - Use case: self-service reporting for 10,000 advertisers (custom queries, exports)
   - Architecture:
     - Cluster: 6 nodes (3 shards × 2 replicas), ReplicatedMergeTree engine
     - Storage: 500TB compressed (2PB uncompressed)
     - Ingestion: batch from Iceberg (nightly ETL), real-time from Kafka (summary metrics)
   - Table design:
     - campaign_events: ReplicatedMergeTree, ORDER BY (advertiser_id, date, campaign_id)
     - campaign_hourly: AggregatingMergeTree, pre-aggregated hourly metrics
     - advertiser_daily: SummingMergeTree, daily rollup for quick dashboard
   - Multi-tenant design:
     - Row-level security: advertiser sees only their data
     - Resource quotas: per-advertiser query limits (prevent one advertiser from impacting others)
     - Query routing: heavy queries to dedicated replica
5. Storage cost optimization:
   - Tiered storage strategy:
     - Hot (today): Redis (profiles) + Druid (real-time analytics) = expensive but fast
     - Warm (7-30 days): Iceberg on S3 Standard + Druid historical = balanced
     - Cold (30-365 days): Iceberg on S3 IA (Infrequent Access) = 40% cheaper
     - Archive (1-7 years): Iceberg on S3 Glacier = 80% cheaper
   - Lifecycle automation:
     - S3 lifecycle rules: automatic tier transitions based on age
     - Druid retention rules: deep storage after 90 days, delete after 365 days
     - Iceberg expiration: expire snapshots >30 days, remove orphan files
   - Cost model:
     - Storage: $2M/month (15PB across tiers)
     - Compute: $4M/month (all processing and serving)
     - Network: $1M/month (data transfer between services)
     - Target: <$9.6M/month total infrastructure

Include Redis schema designs, Iceberg table DDL, Druid ingestion specs, ClickHouse table engines, and cost analysis.
```

---

### Prompt 5: Data Platform Operations and Observability

```
You are a DAMA-DMBOK2 data platform operations specialist. Build the operations and observability layer for AdTech Platform's big data ecosystem.

Context:
- AdTech Clickstream Dataset: full technology stack deployed (Kafka, Flink, Spark, Redis, Druid, Iceberg, ClickHouse)
- SLA: 99.99% availability (4.3 minutes/month downtime max), <10ms RTB latency, next-day reporting accuracy
- Operations team: 4 platform engineers, 2 SRE, on-call rotation
- Challenge: complex distributed system with 1000+ services, containers, and data pipelines

Deliverables:
1. Observability stack:
   - Metrics (Prometheus + Thanos):
     - Infrastructure: CPU, memory, disk, network for all nodes
     - Application: Kafka throughput/lag, Flink backpressure/checkpoints, Spark job duration, Redis latency
     - Business: events processed/second, bid response time, attribution completeness, fraud detection rate
     - SLA tracking: availability, latency percentiles, data freshness
   - Logging (Fluent Bit + OpenSearch):
     - Structured logging from all applications (JSON format)
     - Log aggregation and correlation across distributed components
     - Log-based alerting for error patterns
     - Retention: 30 days hot, 1 year archive
   - Tracing (OpenTelemetry + Jaeger):
     - Distributed tracing across Kafka → Flink → Redis → Model → Response
     - Per-event tracing for latency debugging
     - Trace sampling: 1% for normal, 100% for high-latency events
   - Dashboards (Grafana):
     - SLA dashboard: real-time availability, latency, error rates
     - Platform health: component-level health indicators
     - Business metrics: revenue flow, event volume, advertiser activity
     - Cost dashboard: per-component cost tracking, trend, budget alerts
2. Alerting and incident management:
   - Alert hierarchy:
     - P1 (page immediately): RTB latency >10ms, Kafka cluster unavailable, data loss detected
     - P2 (page within 15 min): processing lag >5 minutes, single node failure, quality gate failure
     - P3 (next business hour): degraded performance, capacity warning (>80% utilized), non-critical job failure
     - P4 (next business day): cost anomaly, minor degradation, maintenance needed
   - Alert routing: PagerDuty (P1-P2), Slack channel (P3), email (P4)
   - Runbooks for top 20 incidents:
     - Kafka broker failure: automatic rebalance, verify topic availability
     - Flink job crash: automatic restart from checkpoint, verify lag caught up
     - Redis node failure: automatic failover to replica, verify latency
     - High RTB latency: identify bottleneck (Redis? Model? Network?), scale or failover
   - Post-incident review: blameless postmortem template, 5-why analysis, preventive action tracking
3. Data pipeline orchestration:
   - Airflow DAGs:
     - dag_daily_batch: overnight analytics (attribution, billing, reporting) — 4-hour window
     - dag_hourly_features: feature engineering refresh — every hour
     - dag_data_quality: scheduled profiling and quality checks — every 6 hours
     - dag_maintenance: compaction, cleanup, optimization — daily during quiet period
   - Pipeline monitoring:
     - DAG success/failure rates
     - Task duration trends (detect degradation before SLA breach)
     - Data freshness: time since last successful pipeline completion per output
     - Dependency tracking: visualize pipeline dependencies and critical path
4. Capacity planning:
   - Forecasting:
     - Traffic growth model: 25% annual growth in ad spending → event volume growth
     - Seasonal patterns: holiday shopping peaks (Black Friday = 3x normal)
     - New customer impact: each new major advertiser = X% volume increase
   - Capacity headroom:
     - Target: 50% headroom above current peak for all critical components
     - Auto-scaling validates: ensure auto-scaling policies tested at projected peak
     - Infrastructure reservation: reserved capacity for base load, spot/on-demand for burst
   - Regular reviews:
     - Monthly: utilization review, identify bottlenecks
     - Quarterly: capacity test (inject synthetic load to 150% of current peak)
     - Annual: technology review, upgrade planning, cost optimization
5. Disaster recovery and business continuity:
   - Recovery objectives:
     - RPO (Recovery Point Objective): <1 minute for streaming, <1 hour for batch
     - RTO (Recovery Time Objective): <5 minutes for real-time systems, <1 hour for batch
   - DR architecture:
     - Active-active: RTB processing in 2 regions simultaneously
     - Active-passive: batch processing and analytics failover in <1 hour
     - Data replication: Kafka MirrorMaker for cross-region replication, S3 cross-region for storage
   - DR testing:
     - Monthly: automated failover test for individual components
     - Quarterly: full regional failover test (controlled failover to DR region)
     - Annual: chaos engineering day (random failure injection, verify auto-recovery)
   - Backup strategy:
     - Redis: RDB snapshots to S3 every 15 minutes
     - Kafka: topic data replicated to secondary region
     - Iceberg/S3: cross-region replication with S3 RTC (Replication Time Control)
     - Configuration: infrastructure-as-code in Git (full rebuild capability)

Include Grafana dashboard JSON, PagerDuty integration setup, Airflow DAG code, and DR runbooks.
```
