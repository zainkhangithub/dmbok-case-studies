# Data Warehouse Architecture
## Chapter 11: Data Warehousing and Business Intelligence — DAMA-DMBOK2

### Case Study: NationalBank Financial Reporting Dataset
**Dataset:** NationalBank Financial Reporting Dataset (GL entries, regulatory reports, risk calculations, customer profitability, branch performance across a national bank with $200B assets)
**Industry:** Banking
**Scenario:** NationalBank is a $200B national bank with 1,200 branches, 15M retail customers, and 500K commercial accounts. Their 15-year-old Teradata data warehouse processes 2B GL entries annually for regulatory reporting, but struggles with a 96-hour close cycle, inability to support real-time risk analytics, and escalating $8M annual licensing costs. A failed Federal Reserve stress test submission — attributed to data latency and reconciliation errors in the warehouse — has triggered an urgent modernization mandate from the board.

---

### Prompt 1: Kimball vs Inmon Evaluation

```
You are a DAMA-DMBOK2 data warehouse architect for banking. Evaluate Kimball vs Inmon methodologies for NationalBank's warehouse modernization.

Context:
- NationalBank Financial Reporting Dataset: 2B GL entries/year, 15M customers, regulatory reporting (Fed, OCC, FDIC)
- Current state: Teradata EDW using Inmon-style normalized enterprise model, 15 years of accumulated complexity
- Pain points: 96-hour month-end close, rigid schema changes take 3-6 months, business users can't self-serve, $8M/year Teradata costs
- Stakeholders: CFO (financial reporting), CRO (risk analytics), CMO (customer analytics), COO (branch performance)
- Modernization goals: reduce close cycle to 24 hours, enable self-service analytics, reduce cost by 50%, support real-time risk

Deliverables:
1. Inmon methodology assessment:
   - Current Inmon implementation analysis:
     - 3NF enterprise data model strengths (single version of truth, data integrity)
     - Weaknesses as experienced: query complexity, ETL rigidity, slow schema evolution
     - Technical debt accumulated over 15 years
   - Inmon modernization path:
     - Migrate 3NF model to cloud-native database (Snowflake, BigQuery)
     - Maintain enterprise model with improved ETL (ELT pattern)
     - Build dimensional data marts on top of 3NF foundation
   - Pros: preserves data integrity, regulatory audit trail, proven for banking
   - Cons: maintains complexity, doesn't fundamentally solve agility issues
   - Estimated cost and timeline
2. Kimball methodology assessment:
   - Dimensional modeling approach for banking:
     - Bus matrix: business processes × dimensions
     - Conformed dimensions: customer, account, product, branch, time, GL account
     - Fact tables: GL transactions, customer profitability, risk positions, branch performance
   - Kimball modernization path:
     - Design dimensional model from scratch using Kimball methodology
     - Implement star schemas on cloud platform
     - Business-process-oriented data marts with conformed dimensions
   - Pros: query performance, business user accessibility, iterative delivery
   - Cons: data redundancy, historical data migration complexity, regulatory audit concerns
   - Estimated cost and timeline
3. Hybrid approach design:
   - Recommended architecture: Inmon foundation + Kimball presentation layer
     - Layer 1: Raw/Landing zone (source system replicas)
     - Layer 2: Integration layer (3NF enterprise model for regulatory compliance)
     - Layer 3: Presentation layer (dimensional models for business consumption)
   - Design principles for the hybrid approach
   - Migration strategy from current state to hybrid
   - Technology stack recommendation
4. Regulatory compliance evaluation:
   - Fed/OCC examination requirements for data architecture
   - Audit trail preservation across methodologies
   - Data lineage requirements for regulatory reporting
   - BCBS 239 compliance implications of each approach
   - SOX compliance for financial reporting
5. Decision framework and recommendation:
   - Evaluation criteria with weighted scoring:
     - Regulatory compliance (25%), query performance (20%), agility (20%), cost (15%), risk (10%), self-service (10%)
   - Scoring for each methodology against criteria
   - Final recommendation with rationale
   - Implementation approach and timeline
   - Risk mitigation strategy

Include evaluation matrices, architecture diagrams, bus matrices, and migration roadmaps.
```

---

### Prompt 2: Modern Data Warehouse Design

```
You are a DAMA-DMBOK2 modern data warehouse architect for banking. Design a modern cloud data warehouse for NationalBank.

Context:
- NationalBank Financial Reporting Dataset: hybrid approach selected (Inmon integration + Kimball presentation)
- Cloud platform: Azure selected (existing Microsoft enterprise agreement)
- Technology: Azure Synapse Analytics (warehouse), Azure Data Lake Storage (lake), Azure Databricks (processing)
- Data volume: 2B GL entries/year, 500M customer transactions/year, 10 years of history required for regulatory
- Performance targets: 24-hour month-end close (from 96), sub-minute risk dashboard refresh, <10 second ad-hoc query response

Deliverables:
1. Modern data warehouse architecture:
   - Azure-based architecture layers:
     - Ingestion: Azure Data Factory (batch), Azure Event Hubs (streaming), CDC from core banking
     - Storage: ADLS Gen2 (data lake), Azure Synapse dedicated pools (warehouse), Synapse serverless (ad-hoc)
     - Processing: Azure Databricks (heavy ETL/ML), Synapse pipelines (orchestration)
     - Serving: Synapse serverless (BI queries), Azure Analysis Services (OLAP), Power BI (dashboards)
     - Governance: Microsoft Purview (catalog, lineage), Azure Key Vault (security)
   - Medallion architecture implementation:
     - Bronze: raw source data in Parquet/Delta format, immutable, full history
     - Silver: cleansed, conformed, 3NF enterprise model in Delta tables
     - Gold: dimensional models, aggregated, consumption-ready star schemas
   - Data partitioning and distribution strategy
   - Data retention and archival strategy (hot/warm/cold/archive)
2. Enterprise data model (Silver layer):
   - 3NF banking data model:
     - General Ledger: chart of accounts, GL entries, journal entries, trial balance
     - Customer: party, account, relationship, segment, lifecycle
     - Product: banking products, pricing, terms, features
     - Transaction: financial transactions, adjustments, reversals
     - Risk: credit risk, market risk, operational risk, liquidity risk
     - Branch: location, staffing, performance metrics
   - Temporal design: effective dating for all entities
   - Multi-currency support design
   - Regulatory entity mapping (FFIEC, call report entities)
3. Dimensional models (Gold layer):
   - Financial reporting star schemas:
     - Fact: GL balance (daily/monthly/quarterly), GL transaction
     - Dimensions: GL account, cost center, branch, time, product, currency
   - Customer analytics star schemas:
     - Fact: customer profitability (monthly), customer transaction, customer lifecycle event
     - Dimensions: customer, product, channel, branch, time, segment
   - Risk analytics star schemas:
     - Fact: risk position (daily), credit exposure, market risk, liquidity
     - Dimensions: counterparty, instrument, risk factor, time, portfolio
   - Branch performance star schemas:
     - Fact: branch daily summary, teller transaction, branch P&L
     - Dimensions: branch, employee, product, time, channel
4. Data pipeline design:
   - Batch pipeline: core banking → landing → bronze → silver → gold (nightly)
   - Month-end close pipeline: GL close → trial balance → regulatory aggregation → report generation
   - Near-real-time pipeline: transaction events → streaming ingest → real-time risk aggregation
   - Data quality checkpoints at each layer transition
   - Pipeline monitoring, alerting, and self-healing
5. Migration from Teradata:
   - Migration strategy: parallel run with phased cutover
   - DDL conversion: Teradata SQL → Synapse SQL/Delta Lake
   - ETL migration: Informatica/BTEQ → Azure Data Factory/Databricks
   - Historical data migration: 10 years of data (estimated 50TB)
   - Report migration: existing reports validated against new platform
   - Cutover plan: regulatory reports first, then analytics, then decommission

Include architecture diagrams, data models, pipeline designs, and migration plans.
```

---

### Prompt 3: Data Lakehouse Architecture

```
You are a DAMA-DMBOK2 data lakehouse architect for banking. Design the data lakehouse architecture for NationalBank.

Context:
- NationalBank Financial Reporting Dataset: modern DW design completed, now implementing lakehouse pattern for unified analytics
- Lakehouse vision: combine data lake flexibility (schema-on-read, ML workloads) with data warehouse reliability (ACID, schema enforcement, BI performance)
- Technology: Delta Lake on Azure Databricks, integrated with Azure Synapse Analytics
- Use cases: regulatory reporting (structured), fraud detection ML (semi-structured), customer sentiment (unstructured), real-time risk (streaming)
- Data sources: core banking (structured), digital channels (clickstream), call center (audio transcripts), social media (text), market data feeds (streaming)

Deliverables:
1. Lakehouse architecture design:
   - Unified storage architecture:
     - Delta Lake as unified storage format (ACID transactions, schema evolution, time travel)
     - ADLS Gen2 as underlying storage with hierarchical namespace
     - Folder structure: /raw/{source}/{date}/, /bronze/, /silver/, /gold/, /sandbox/
   - Compute architecture:
     - Databricks SQL warehouses for BI/reporting workloads
     - Databricks clusters for ETL/data engineering
     - Databricks ML Runtime for data science workloads
     - Synapse serverless for ad-hoc federated queries
   - Governance layer:
     - Unity Catalog for data access control and lineage
     - Data classification (PII, confidential, internal, public)
     - Row-level and column-level security for regulatory data
   - Multi-format support: Delta (structured), Parquet (analytical), JSON (semi-structured), text (unstructured)
2. Medallion architecture implementation:
   - Bronze layer design:
     - Raw ingestion from all sources in original format
     - Schema-on-read with schema registry for evolution tracking
     - Immutable append-only with soft deletes
     - Retention: indefinite for regulatory, 7 years for operational
     - Auto-optimization: OPTIMIZE, ZORDER, vacuum
   - Silver layer design:
     - Cleansed, validated, conformed data
     - Enterprise data model enforcement (3NF for banking entities)
     - Data quality rules applied with quality metrics logging
     - Slowly changing dimensions (Type 2) for customer and account
     - Deduplication and entity resolution
   - Gold layer design:
     - Business-domain-specific aggregations and star schemas
     - Pre-computed KPIs and metrics
     - Regulatory report data sets (call reports, stress tests)
     - ML feature store integration
     - Materialized views for high-frequency dashboards
3. Streaming and real-time integration:
   - Real-time ingestion architecture:
     - Azure Event Hubs for streaming data ingestion
     - Structured Streaming on Databricks for stream processing
     - Delta Live Tables for declarative streaming ETL
   - Real-time use cases:
     - Transaction fraud scoring (<100ms latency)
     - Real-time risk position aggregation (1-minute refresh)
     - ATM/branch cash management alerts
     - Customer digital journey tracking
   - Stream-batch unification: same Delta tables serve both batch and streaming consumers
4. Data science and ML integration:
   - Feature store design:
     - Customer features: demographics, behavioral, transactional aggregates
     - Account features: balance trends, utilization, risk indicators
     - Market features: rate curves, market indicators
   - ML workspace integration:
     - MLflow for experiment tracking and model registry
     - Model training on lakehouse data without data copies
     - Model serving with real-time and batch inference
   - Use cases: credit scoring, fraud detection, customer churn prediction, NLP on call transcripts
5. Lakehouse governance and operations:
   - Data quality framework:
     - Great Expectations integration for automated quality testing
     - Quality dashboards per layer and domain
     - Quality gates preventing bad data from progressing through layers
   - Cost management:
     - Compute cost allocation by business unit
     - Storage tiering and lifecycle management
     - Auto-scaling policies for cost optimization
     - Chargeback model design
   - Operational monitoring:
     - Pipeline monitoring and SLA tracking
     - Data freshness monitoring per table
     - Cluster utilization and performance monitoring
     - Incident management and escalation procedures

Include lakehouse architecture diagrams, Delta Lake configurations, streaming pipeline designs, and governance frameworks.
```

---

### Prompt 4: Data Warehouse Migration to Cloud

```
You are a DAMA-DMBOK2 data warehouse migration specialist for banking. Plan and execute the Teradata-to-cloud migration for NationalBank.

Context:
- NationalBank Financial Reporting Dataset: migrating from on-premises Teradata EDW to Azure Synapse/Databricks lakehouse
- Current Teradata: 50TB data, 3,000 tables, 15,000 views, 8,000 stored procedures, 2,500 ETL jobs (Informatica), 500 reports (Cognos)
- Migration constraints: zero downtime for regulatory reporting, parallel run required for 2 quarterly reporting cycles, regulatory approval needed before full cutover
- Timeline: 18-month migration window, phased approach required
- Risk: failed migration could trigger regulatory action (OCC/Fed examination finding)

Deliverables:
1. Migration assessment and planning:
   - Source system inventory:
     - Table catalog: 3,000 tables with row counts, sizes, access patterns
     - View dependency analysis: 15,000 views with underlying table references
     - Stored procedure analysis: 8,000 procedures with complexity scoring
     - ETL job inventory: 2,500 Informatica jobs with dependencies
     - Report inventory: 500 Cognos reports with data source mapping
   - Migration complexity assessment:
     - Teradata-specific SQL features requiring conversion (QUALIFY, SET tables, MERGE INTO)
     - BTEQ scripts requiring rewrite
     - Informatica-to-ADF/Databricks conversion complexity
     - Cognos-to-Power BI report migration
   - Migration wave planning (5 waves over 18 months)
2. Schema migration strategy:
   - Automated DDL conversion:
     - Teradata DDL → Delta Lake/Synapse DDL
     - Data type mapping (Teradata → Azure SQL/Delta)
     - Primary index → distribution/partition strategy
     - Secondary indexes → Synapse indexes/Delta ZORDER
   - Schema redesign opportunities:
     - Denormalization for cloud performance
     - Partitioning strategy redesign (date-based, business unit)
     - Archive table strategy (hot/warm/cold in ADLS tiers)
   - Schema validation: row count, column count, data type compatibility checks
3. Data migration execution:
   - Migration tooling:
     - Azure Database Migration Service for initial bulk load
     - Databricks for transformation and loading into Delta Lake
     - Custom scripts for incremental sync during parallel run
   - Bulk load strategy:
     - Full historical load: 50TB in 5 waves
     - Estimated duration: 72 hours per wave (10TB)
     - Network bandwidth: dedicated ExpressRoute 10Gbps
     - Compression and optimization during load
   - Incremental sync:
     - CDC from Teradata to Azure during parallel run period
     - Daily reconciliation between Teradata and Azure
     - Automated discrepancy detection and resolution
4. ETL and report migration:
   - ETL migration:
     - Informatica → Azure Data Factory: mapping and conversion
     - Complex transformations → Databricks notebooks
     - Job scheduling: Informatica scheduler → Azure Data Factory triggers + Databricks workflows
     - Testing: output comparison between old and new pipelines
   - Report migration:
     - Cognos → Power BI: report inventory and prioritization
     - Automated conversion where possible, manual rebuild for complex reports
     - Report validation: pixel-perfect comparison for regulatory reports
     - User acceptance testing with report consumers
5. Validation, cutover, and decommission:
   - Validation framework:
     - Data validation: row counts, checksums, sample record comparison
     - Query validation: top 100 queries run on both platforms, results compared
     - Report validation: all 500 reports validated against Teradata baseline
     - Performance validation: query performance meets or exceeds Teradata
   - Regulatory approval:
     - Migration impact assessment for regulators
     - Parallel run evidence package (2 quarterly cycles)
     - Regulatory examination preparation
   - Cutover execution:
     - Cutover weekend plan (48-hour window)
     - Rollback procedures at each checkpoint
     - Communication plan for all stakeholders
   - Teradata decommission:
     - 90-day post-cutover monitoring
     - Data archival from Teradata
     - License termination and cost savings realization

Include migration project plan, conversion scripts, validation frameworks, and cutover runbooks.
```

---

### Prompt 5: Data Warehouse Governance

```
You are a DAMA-DMBOK2 data warehouse governance specialist for banking. Design the data warehouse governance framework for NationalBank.

Context:
- NationalBank Financial Reporting Dataset: cloud lakehouse operational on Azure Synapse/Databricks
- Governance challenges: 200 analysts accessing the warehouse, 50 data engineers building pipelines, 15 data scientists running ML workloads, uncontrolled sandbox proliferation, data quality inconsistencies between reports
- Regulatory requirement: all data used in regulatory reports must have full lineage, quality attestation, and access controls
- Cost concern: Azure consumption costs growing 20% month-over-month with no chargeback model
- New concern: business units creating shadow data marts outside the governed warehouse

Deliverables:
1. Data warehouse governance framework:
   - Governance principles for the modern data warehouse:
     - Data as a product: each dataset has an owner, SLA, and quality metrics
     - Self-service within guardrails: enable analyst access with appropriate controls
     - Regulatory first: regulatory datasets have highest governance priority
     - Cost accountability: every query has a cost, every team has a budget
   - Governance organization:
     - DW governance council (CDO, CFO, CRO, CIO representatives)
     - Domain data product owners (finance, risk, customer, operations)
     - Data engineering standards committee
     - Data quality working group
   - Governance policies:
     - Data access policy (who can access what, approval workflows)
     - Data publishing policy (quality gates for promoting data to Gold layer)
     - Schema change policy (impact assessment, approval, versioning)
     - Sandbox policy (creation, retention, promotion to production)
2. Data access governance:
   - Role-based access control:
     - Roles: data engineer, data analyst, data scientist, report consumer, administrator
     - Permission matrix by role and data layer (Bronze: engineers only, Silver: engineers + analysts, Gold: all approved users)
     - Row-level security for regulatory data (branch managers see only their branch)
     - Column-level security for PII (analysts see masked SSN, risk team sees full)
   - Access request and approval workflow
   - Access certification: quarterly review and attestation
   - Privileged access management for production data
3. Data quality governance for the warehouse:
   - Quality gates between layers:
     - Bronze → Silver: completeness >99%, format validation, referential integrity
     - Silver → Gold: business rule validation, cross-source reconciliation, anomaly detection
     - Gold → Reports: regulatory reconciliation, materiality checks, authorized sign-off
   - Quality monitoring:
     - Automated quality checks on every pipeline run
     - Quality dashboard by domain and layer
     - Alerting for quality SLA breaches
     - Monthly quality reviews with domain owners
   - Regulatory data quality:
     - Lineage documentation for all regulatory report data elements
     - Quality attestation by data owners before regulatory submission
     - Reconciliation between source systems and warehouse
4. Cost governance:
   - Chargeback model:
     - Cost allocation by business unit (compute, storage, network)
     - Metering framework: Azure cost tags by team, project, domain
     - Monthly cost reports and trend analysis
     - Budget alerts and quota management
   - Cost optimization:
     - Query optimization reviews (top 100 most expensive queries)
     - Auto-suspend for idle compute resources
     - Storage lifecycle management (hot → cool → archive)
     - Reserved capacity planning vs. on-demand usage
   - Shadow IT prevention:
     - Self-service data mart provisioning (governed alternative to shadow marts)
     - Shadow data store detection and remediation
     - Incentives for using governed platform
5. Change management and evolution:
   - Schema change management:
     - Change request process with impact analysis
     - Backward compatibility requirements
     - Version control for all DDL and pipeline code (Git)
     - Automated regression testing for schema changes
   - Pipeline change management:
     - CI/CD pipeline for data engineering code
     - Environment promotion: dev → test → staging → production
     - Automated testing: unit tests, integration tests, data validation tests
   - Governance evolution:
     - Quarterly governance maturity assessment
     - Governance metrics dashboard
     - Continuous improvement program
     - Emerging technology governance (AI/ML data governance, real-time analytics governance)

Include governance charter, RACI matrices, access control matrices, cost dashboards, and change management procedures.
```
