# Database Performance Tuning
## Chapter 6: Data Storage and Operations — DAMA-DMBOK2

### Case Study: TradeDesk Stock Market Dataset
**Dataset:** TradeDesk Stock Market Dataset (real-time market quotes, trade executions, order book data, position calculations, risk metrics, regulatory trade reports, historical price data across a trading firm processing 500 million trades daily)
**Industry:** Financial Services / Capital Markets
**Scenario:** TradeDesk is an electronic trading firm processing 500 million trades daily with microsecond-level latency requirements. The firm's databases must support real-time order matching, position calculation, risk monitoring, and post-trade regulatory reporting. Performance degradation during market volatility (10x normal volume) has caused missed trades worth $15M. Database performance tuning is a competitive differentiator — every millisecond matters.

---

### Prompt 1: Conduct Performance Assessment and Baseline

```
You are a high-performance database tuning expert for capital markets. Conduct a comprehensive performance assessment for TradeDesk.

Context:
- TradeDesk Stock Market Dataset: 500M trades/day, microsecond-level latency requirements
- Database stack: kdb+ (tick data), PostgreSQL (positions and risk), Redis (order cache), Oracle (regulatory reporting)
- Performance issues: position calculation latency spikes from 5ms to 500ms during volatility, risk aggregation exceeding 30-second regulatory window, historical query timeouts
- Hardware: bare-metal servers, NVMe SSDs, 1TB RAM per server, 100Gbps network

Deliverables:
1. Performance baseline methodology:
   - Latency profiling at each database layer:
     - kdb+: tick capture latency, query latency by table size
     - PostgreSQL: transaction latency, query latency by complexity
     - Redis: command latency, pipeline latency
     - Oracle: report generation time, batch processing speed
   - Throughput measurement:
     - Maximum sustainable throughput per database
     - Throughput degradation curve under increasing load
     - Bottleneck identification (CPU, memory, I/O, network, locks)
   - Percentile analysis: p50, p95, p99, p99.9, p99.99 for critical operations
2. Performance hotspot analysis:
   - kdb+ hotspots:
     - Tick data ingestion bottlenecks during market open/close
     - Historical query performance for backtesting
     - Memory management for intraday data
   - PostgreSQL hotspots:
     - Position calculation lock contention
     - Risk aggregation query execution plans
     - Connection management under peak load
   - Redis hotspots:
     - Memory fragmentation during volatile markets
     - Key expiration storms
     - Cluster slot distribution analysis
3. Benchmark suite design:
   - Synthetic benchmark scenarios:
     - Normal market: 500M trades/day baseline
     - Volatile market: 5B trades/day (10x) stress test
     - Market open/close: burst throughput testing
     - End-of-day processing: batch performance
   - Benchmark automation (repeatable, comparable results)
   - Baseline documentation for future comparison
4. Performance anti-patterns identified:
   - Inefficient queries with optimization opportunities
   - Suboptimal data structures and access patterns
   - Configuration misalignments with workload characteristics
   - Architecture-level performance issues
5. Performance improvement roadmap:
   - Quick wins (< 1 week implementation, > 50% improvement)
   - Medium-term improvements (1-3 months)
   - Long-term architectural changes (3-12 months)
   - Expected impact of each improvement (latency reduction, throughput increase)

Include profiling scripts, benchmark specifications, and performance baseline reports.
```

---

### Prompt 2: Optimize Query Performance

```
You are a query optimization specialist for trading systems. Optimize critical queries for TradeDesk's trading databases.

Context:
- TradeDesk Stock Market Dataset: real-time position calculation, risk aggregation, and regulatory reporting
- Critical queries:
  1. Real-time position calculation: aggregate trades by account, instrument → net position (target: < 5ms)
  2. Risk metric calculation: VaR, Greeks across all positions (target: < 30 seconds for full portfolio)
  3. Trade surveillance: pattern detection across historical trades (target: < 60 seconds for day scan)
  4. Regulatory reporting: T+1 trade reports (target: < 2 hours for 500M trade batch)

Deliverables:
1. Position calculation optimization (PostgreSQL):
   - Current query analysis with EXPLAIN (ANALYZE, BUFFERS, TIMING)
   - Optimization techniques:
     - Materialized view for running positions (incremental refresh)
     - Partial indexes on active positions only
     - Table partitioning by account group
     - Parallel query execution configuration
     - Custom aggregate functions for position netting
   - Before/after: target 500ms → 5ms
2. Risk calculation optimization (kdb+ / PostgreSQL):
   - VaR calculation optimization:
     - Pre-computed risk factors storage
     - Vectorized calculation in kdb+
     - Parallel processing across instrument groups
     - Incremental VaR update (delta approach vs. full recalculation)
   - Greeks calculation optimization:
     - Batch pricing optimization
     - Caching of intermediate results
     - GPU acceleration feasibility assessment
   - Before/after: target 5 minutes → 30 seconds
3. Historical query optimization (kdb+):
   - Tick data query optimization:
     - Partition strategy (by date, then by symbol)
     - Map-reduce pattern for cross-day queries
     - Memory-mapped file optimization
     - Attribute setting (sorted, parted, grouped, unique)
   - Backtesting query patterns:
     - Window function optimization
     - Time-series join optimization (as-of join, window join)
     - Parallel query execution across partitions
4. Batch processing optimization (Oracle):
   - Regulatory report generation:
     - Parallel DML for batch inserts
     - Direct-path insert for large volumes
     - Partition-wise joins for date-range queries
     - Materialized views for pre-aggregation
     - Result caching for repeated sub-queries
   - Before/after: target 6 hours → 2 hours
5. Cross-database query optimization:
   - Optimal data placement: which queries should run on which database
   - Data co-location strategies (minimize cross-database joins)
   - Query routing based on latency requirements
   - Cache strategy for cross-database result sets

Include optimized query code, execution plan comparisons, and benchmark results.
```

---

### Prompt 3: Tune Database Configuration for Trading Workloads

```
You are a database configuration tuning specialist for high-frequency trading environments. Tune all database configurations for TradeDesk.

Context:
- TradeDesk Stock Market Dataset: bare-metal servers, 1TB RAM, 96 cores, NVMe SSDs per database server
- Current configurations are largely defaults — never systematically tuned for trading workloads
- Workload characteristics: extreme write throughput (market hours), heavy read (risk/analytics), mixed (position updates)
- OS: Linux with RHEL 8, kernel tuned for low-latency networking

Deliverables:
1. PostgreSQL configuration tuning:
   - Memory configuration:
     - shared_buffers: calculation based on 1TB RAM
     - effective_cache_size: OS cache consideration
     - work_mem: per-query memory for sorts and joins
     - maintenance_work_mem: for vacuum and index builds
     - huge_pages: configuration for 1TB RAM
   - Write performance:
     - WAL configuration (wal_buffers, max_wal_size, wal_compression)
     - Checkpoint tuning (checkpoint_completion_target, checkpoint_timeout)
     - Synchronous commit trade-offs for different tables
   - Concurrency:
     - max_connections with PgBouncer pooling
     - max_parallel_workers configurations
     - Lock management tuning
   - Autovacuum tuning for high-write trading tables
2. kdb+ configuration tuning:
   - Memory allocation for real-time and historical databases
   - Thread configuration for parallel query execution
   - Disk I/O optimization for historical data access
   - Network configuration for tick plant
   - Garbage collection tuning for low-latency
3. Redis configuration tuning:
   - maxmemory and eviction policy selection
   - Active defragmentation configuration
   - IO threading configuration
   - Persistence configuration (RDB/AOF trade-offs for trading)
   - TCP backlog and timeout configuration
4. OS and hardware optimization:
   - Linux kernel tuning:
     - vm.swappiness, vm.dirty_ratio, vm.dirty_background_ratio
     - Transparent Huge Pages configuration
     - CPU governor: performance mode
     - I/O scheduler selection for NVMe
     - Network stack tuning (TCP buffers, kernel bypass options)
   - NUMA optimization: CPU and memory affinity for database processes
   - NVMe optimization: queue depth, I/O patterns
5. Configuration management:
   - Configuration as code (version controlled)
   - Configuration validation before deployment
   - Performance regression testing after configuration changes
   - Configuration drift detection
   - Emergency configuration change procedures

Include specific parameter values with justification, configuration files, and validation test plans.
```

---

### Prompt 4: Implement Performance Monitoring and Alerting

```
You are a database observability engineer for trading systems. Implement comprehensive performance monitoring and alerting for TradeDesk.

Context:
- TradeDesk Stock Market Dataset: performance monitoring is life-or-death for a trading firm
- Current monitoring: basic Nagios checks for disk space and connectivity — no query-level monitoring
- Need: real-time performance visibility, anomaly detection, capacity forecasting, SLA tracking
- Regulatory requirement: demonstrate database performance for trade reporting obligations

Deliverables:
1. Monitoring architecture:
   - Metrics collection:
     - Database-level metrics (CPU, memory, I/O, connections, replication)
     - Query-level metrics (latency distribution, throughput, error rate)
     - Business-level metrics (position calculation time, risk computation time)
     - Infrastructure metrics (server health, network latency, disk performance)
   - Technology stack: Prometheus + Grafana + custom exporters
   - Collection frequency: 1-second for critical, 15-second for standard, 1-minute for capacity
2. Dashboard design:
   a) Trading Floor Dashboard (real-time, on big screen):
      - Overall database health (green/yellow/red)
      - Position calculation latency (real-time gauge)
      - Trade ingestion rate (current vs. capacity)
      - Active alerts
   b) DBA Operations Dashboard:
      - Per-database health metrics
      - Top queries by resource consumption
      - Lock contention visualization
      - Replication lag monitoring
   c) Capacity Planning Dashboard:
      - Resource utilization trends (7-day, 30-day, 90-day)
      - Growth projections
      - Headroom analysis
      - Cost per transaction trend
   d) SLA Compliance Dashboard:
      - Latency SLA compliance (% within target)
      - Availability metrics
      - Incident impact tracking
      - Monthly SLA report
3. Alerting design:
   - Alert hierarchy:
     - P1 (Trading halt risk): position calculation > 100ms → PagerDuty + auto-escalation
     - P2 (Degradation): query latency > 2x baseline → alert DBA team
     - P3 (Warning): resource utilization > 70% → ticket created
     - P4 (Info): anomaly detected → logged for review
   - Alert fatigue prevention: correlation, deduplication, suppression rules
   - Runbook links in every alert
4. Anomaly detection:
   - ML-based anomaly detection for query latency patterns
   - Seasonal awareness (market open/close patterns, end-of-month)
   - Correlation detection (spike in one metric predicts another)
   - Proactive alerting (predict failures before they happen)
5. Performance reporting:
   - Daily performance summary (automated email)
   - Weekly performance review meeting prep
   - Monthly SLA compliance report
   - Quarterly capacity planning report
   - Post-incident performance analysis

Include Prometheus configurations, Grafana dashboard JSON, and alert rule specifications.
```
