# Data Operations Management
## Chapter 6: Data Storage and Operations — DAMA-DMBOK2

### Case Study: EnergyGrid Utility Metering Dataset
**Dataset:** EnergyGrid Utility Metering Dataset (smart meter readings, grid sensor data, outage reports, customer usage patterns, billing calculations, demand forecasts, renewable energy production across a utility serving 8 million customers with 12 million smart meters)
**Industry:** Energy / Utilities
**Scenario:** EnergyGrid is a major electric utility serving 8 million customers with 12 million smart meters generating readings every 15 minutes. The data operations team manages 1.5 billion meter readings daily, supporting real-time grid management, billing accuracy, demand response programs, and regulatory reporting. Operations challenges include data pipeline failures causing billing errors, inconsistent data quality from aging meters, and a 48-hour lag in detecting data anomalies.

---

### Prompt 1: Design DataOps Framework

```
You are a DAMA-DMBOK2 data operations expert. Design a comprehensive DataOps framework for EnergyGrid.

Context:
- EnergyGrid Utility Metering Dataset: 12M smart meters, 1.5B readings/day (every 15 minutes)
- 85 data pipelines (batch and streaming) managed by 12-person operations team
- Pipeline failure rate: 8% daily (causing billing errors and delayed reports)
- Mean time to detect data issues: 48 hours; mean time to resolve: 72 hours
- Regulatory requirement: meter data must be available within 4 hours for billing

Deliverables:
1. DataOps framework design:
   - DataOps principles for utility operations:
     - Automation-first approach
     - Continuous monitoring and quality assurance
     - Collaborative development and operations
     - Version control for all data artifacts
     - Environment management (dev, test, staging, prod)
   - DataOps organization model:
     - DataOps engineer roles and responsibilities
     - Data pipeline developer responsibilities
     - Data quality analyst responsibilities
     - On-call rotation and escalation model
2. Data pipeline operations:
   - Pipeline catalog: all 85 pipelines documented with dependencies, SLAs, owners
   - Pipeline monitoring: real-time health dashboard, alerting, trend analysis
   - Pipeline scheduling: dependency-aware orchestration (Airflow/Dagster)
   - Pipeline failure handling: automated retry, alerting, manual intervention procedures
   - Pipeline change management: version control, testing, deployment process
3. Data environment management:
   - Environment strategy: development, testing, staging, production
   - Data provisioning for non-production (synthetic meter data, subset strategies)
   - Configuration management across environments
   - Promotion process from dev to production
4. Incident management for data operations:
   - Incident classification: data pipeline failure, data quality issue, data security incident
   - Severity levels with response SLAs:
     - P1 (Critical): billing data pipeline failure → 15-minute response
     - P2 (High): data quality degradation affecting reports → 1-hour response
     - P3 (Medium): non-critical pipeline failure → 4-hour response
     - P4 (Low): performance degradation → next business day
   - Incident response procedures by type
   - Post-incident review process
5. DataOps metrics:
   - Pipeline reliability (failure rate, MTBF, MTTR)
   - Data freshness (time from meter reading to availability)
   - Data quality scores (completeness, accuracy of meter data)
   - Operational efficiency (automated vs. manual interventions)
   - Team performance (incidents per engineer, resolution time)

Include DataOps maturity assessment, pipeline catalog template, and incident response playbooks.
```

---

### Prompt 2: Implement Data Pipeline Automation

```
You are a data pipeline automation engineer. Design and implement automated data pipelines for EnergyGrid.

Context:
- EnergyGrid Utility Metering Dataset: 1.5B meter readings/day from 12M meters
- Current pipelines: mix of cron jobs, stored procedures, SSIS packages, and custom scripts — fragile and undocumented
- Target: fully automated, monitored, self-healing pipeline architecture
- Data flow: meters → head-end system → data lake → processing → data warehouse → billing/analytics

Deliverables:
1. Pipeline architecture:
   - Streaming pipeline (real-time meter data):
     - Meter → AMI head-end → Kafka → stream processing → real-time grid dashboard
     - 15-minute meter interval data processed in < 2 minutes
   - Batch pipeline (billing and analytics):
     - Daily aggregation of meter reads → validation → billing calculation → billing system
     - Monthly analytics: usage patterns, demand forecasts, regulatory reports
   - Pipeline orchestration:
     - Apache Airflow DAG design for batch pipelines
     - Dependency management between pipelines
     - Dynamic pipeline generation for new meter deployments
2. Pipeline automation features:
   - Self-healing: automatic retry with exponential backoff
   - Data validation gates at each pipeline stage:
     - Completeness: expected meter count vs. received
     - Timeliness: data received within expected window
     - Validity: readings within physical plausibility range
     - Consistency: no duplicate readings, no gaps
   - Automated alerting: PagerDuty integration for P1/P2
   - Automated scaling: handle daily peaks and seasonal variations
3. CI/CD for data pipelines:
   - Pipeline code version control (Git)
   - Automated testing: unit tests, integration tests, data quality tests
   - Deployment pipeline: build → test → deploy to staging → validate → promote to production
   - Rollback procedures for failed deployments
   - Feature flags for gradual pipeline rollouts
4. Data quality automation:
   - Great Expectations or similar: automated data quality checks
   - Quality rules for meter data (voltage range, consumption patterns, tamper detection)
   - Automated quality reporting and dashboards
   - Quality-gated pipeline progression (stop pipeline if quality below threshold)
5. Monitoring and observability:
   - Pipeline execution tracking (start, progress, completion, failure)
   - Data lineage tracking (from meter to final billing record)
   - Resource utilization monitoring (CPU, memory, I/O per pipeline)
   - Business metric monitoring (billing accuracy, data completeness)

Include Airflow DAG code, data quality rule specifications, and monitoring dashboard designs.
```

---

### Prompt 3: Manage Data Archival and Storage Optimization

```
You are a data storage optimization specialist for utilities. Design data archival and storage optimization for EnergyGrid.

Context:
- EnergyGrid Utility Metering Dataset: 15-minute interval data accumulating at 1.5B records/day
- Current storage: 3PB and growing 40% annually; storage costs $2.5M/year
- Regulatory retention: 7 years for billing data, 3 years for raw meter data, indefinite for aggregated consumption
- 90% of queries access data less than 90 days old
- No archival strategy: all data in hot storage (expensive SSD)

Deliverables:
1. Tiered storage architecture:
   - Hot tier (0-90 days): SSD storage for active queries, real-time analytics
   - Warm tier (90 days - 2 years): standard storage for ad-hoc queries, regulatory inquiries
   - Cold tier (2-7 years): compressed archive for regulatory compliance
   - Deep archive (7+ years): for permanent retention of aggregated data
   - Automated data movement policies between tiers
2. Data compression and optimization:
   - Columnar compression for time-series meter data (Parquet/ORC)
   - Expected compression ratio: 10:1 for meter reading data
   - Delta encoding for sequential meter readings
   - Partition strategy: by date and meter region
   - Storage format optimization per tier
3. Data lifecycle automation:
   - Automated tiering based on data age and access patterns
   - Automated purging after retention period expiration
   - Legal hold management (prevent deletion during disputes/audits)
   - Automated compliance reporting on data retention status
4. Cost optimization plan:
   - Current cost breakdown by data type and age
   - Projected cost with tiered storage (expected 60% reduction)
   - Cloud storage optimization (S3 storage classes, lifecycle policies)
   - Data deduplication opportunities
   - Backup storage optimization
5. Archive access management:
   - Query access to archived data (query performance expectations by tier)
   - Data restoration procedures (cold to hot for investigations)
   - Regulatory audit data retrieval process and SLAs
   - Self-service archive access for authorized users

Include storage cost projections, lifecycle policy configurations, and data movement architecture.
```

---

### Prompt 4: Build Operational Resilience

```
You are a data operations resilience engineer. Build operational resilience for EnergyGrid's data infrastructure.

Context:
- EnergyGrid Utility Metering Dataset: critical infrastructure — outages can affect grid operations and public safety
- NERC CIP compliance requirements for critical infrastructure data
- 99.99% availability target for grid operations data
- Recent events: ransomware attack on peer utility, hurricane season causing regional outages
- Cascading failure risk: data pipeline failure → billing errors → customer complaints → regulatory scrutiny

Deliverables:
1. Resilience architecture:
   - Multi-zone deployment for all critical data systems
   - Cross-region disaster recovery for grid operations data
   - Data replication architecture (synchronous for critical, asynchronous for analytics)
   - Network resilience (redundant paths, failover routing)
   - Air-gapped backup for ransomware protection
2. Disaster recovery plan:
   - DR scenarios: data center failure, ransomware, natural disaster, cyber attack
   - RPO/RTO targets by data system and scenario
   - Failover procedures (automated and manual)
   - Data validation post-failover
   - Communication plan during DR events
   - DR testing schedule (quarterly tabletop, annual full DR test)
3. Cybersecurity resilience:
   - NERC CIP compliance for data systems
   - Data encryption requirements (at rest, in transit, in processing)
   - Access control hardening
   - Intrusion detection for data systems
   - Ransomware recovery procedures (restore from air-gapped backup)
   - Incident response plan for cyber attacks on data infrastructure
4. Operational continuity:
   - Graceful degradation strategies:
     - If real-time pipeline fails: switch to batch processing
     - If primary database fails: failover to replica
     - If analytics is unavailable: pre-cached reports
   - Manual fallback procedures for automated processes
   - Communication templates for stakeholders during outages
5. Resilience testing and improvement:
   - Chaos engineering program for data infrastructure
   - Regular failover testing and drills
   - Resilience metrics: availability, recovery time, data loss
   - Post-incident improvement process
   - Annual resilience assessment and improvement plan

Include DR runbooks, failover procedures, and resilience testing frameworks.
```
