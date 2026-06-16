# Data Lineage
## Chapter 12: Metadata Management — DAMA-DMBOK2

### Case Study: RegBank Regulatory Reporting Dataset
**Dataset:** RegBank Regulatory Reporting Dataset (CCAR/DFAST stress testing, Basel III capital calculations, FR Y-14 submissions, Call Reports, and AML/BSA transaction monitoring across a $500B systemically important financial institution)
**Industry:** Banking / Financial Services
**Scenario:** RegBank is a $500B globally systemically important bank (G-SIB) that failed its most recent CCAR (Comprehensive Capital Analysis and Review) stress test due to inability to demonstrate end-to-end data lineage for key risk metrics. The Federal Reserve's MRA (Matter Requiring Attention) specifically cited: "The institution cannot trace capital calculation inputs from source systems through transformations to final regulatory reports with sufficient granularity." With a $50M remediation budget and 12-month deadline, the Chief Data Officer must implement enterprise data lineage that satisfies BCBS 239 principles and Federal Reserve supervisory expectations.

---

### Prompt 1: Regulatory Data Lineage Requirements and Architecture

```
You are a DAMA-DMBOK2 data lineage architect specializing in banking regulatory compliance. Design the data lineage architecture for RegBank's regulatory reporting remediation.

Context:
- RegBank Regulatory Reporting Dataset: $500B G-SIB, failed CCAR stress test due to lineage gaps
- Regulatory reports: CCAR/DFAST (quarterly), FR Y-14A/Q/M (monthly/quarterly), Call Reports (quarterly), Basel III capital ratios (daily), LCR/NSFR (daily), AML/BSA (real-time)
- Data landscape: 200+ source systems, 50+ ETL pipelines (Informatica, Ab Initio, Python), 3 data warehouses (Teradata, Snowflake, Oracle), 500+ downstream reports
- Current lineage: documented in 2,000+ pages of Word documents (manual, 60% outdated), Informatica lineage (30% of pipelines only)
- BCBS 239 requirements: Principle 3 (Accuracy and Integrity), Principle 4 (Completeness), Principle 6 (Adaptability) — all require demonstrable lineage
- Federal Reserve MRA: 12-month remediation deadline, quarterly progress reviews

Deliverables:
1. Regulatory lineage requirements analysis:
   - BCBS 239 lineage requirements mapping:
     - Principle 3 (Accuracy/Integrity): lineage must prove data hasn't been corrupted through transformations
     - Principle 4 (Completeness): lineage must cover all risk data aggregation paths without gaps
     - Principle 5 (Timeliness): lineage must show data delivery times at each processing step
     - Principle 6 (Adaptability): lineage must enable rapid impact analysis for ad-hoc stress scenarios
   - Federal Reserve supervisory expectations:
     - End-to-end traceability: source system → calculation engine → regulatory report field
     - Transformation transparency: every business rule, aggregation, and adjustment documented
     - Manual adjustment tracking: all manual overrides with justification and approval
     - Reconciliation lineage: prove numbers tie across reports and to general ledger
   - Report-specific lineage requirements:
     - CCAR/DFAST: trace stressed loss projections from loan-level data through models to capital impact
     - FR Y-14A: trace Schedule A (domestic) data from loan origination systems through aggregation
     - Basel III RWA: trace risk-weighted asset calculations from exposure data through risk models
     - Call Report: trace every line item from GL through adjustments to reported value
   - Lineage granularity requirements:
     - System-level: mandatory for all regulatory reports (100% coverage)
     - Table-level: mandatory for all regulatory data flows (100% coverage)
     - Column-level: mandatory for Critical Data Elements (CDEs) in regulatory reports
     - Value-level: required for manual adjustments and reconciliation breaks
2. Data lineage architecture:
   - Lineage platform selection:
     - Evaluation of: Informatica EDC, Collibra Lineage, Alation, Ataccama, MANTA, custom-built
     - Recommendation: MANTA (automated lineage) + Collibra (governance/catalog) integration
     - Rationale: MANTA's SQL/ETL parsing covers Ab Initio, Informatica, stored procedures; Collibra provides business context
   - Architecture layers:
     - Lineage harvesting layer: automated extraction from ETL tools, databases, scripts
     - Lineage storage layer: graph database for lineage relationships (Neo4j)
     - Lineage enrichment layer: business context overlay (owners, business rules, regulatory mappings)
     - Lineage visualization layer: interactive explorer for analysts and examiners
     - Lineage API layer: programmatic access for downstream tools
   - Integration architecture:
     - MANTA → parse SQL, Ab Initio graphs, Informatica mappings, Python scripts
     - MANTA → Neo4j (lineage graph storage)
     - Neo4j → Collibra (enriched lineage with business context)
     - Collibra → regulatory report portal (examiner-ready views)
3. Critical Data Element (CDE) lineage:
   - CDE identification:
     - Regulatory report field inventory: 5,000+ fields across all regulatory reports
     - CDE classification: which fields are critical (material to capital calculations, risk metrics)
     - Expected CDE count: ~500 CDEs requiring column-level lineage
   - CDE lineage documentation requirements:
     - Source system and field (authoritative source)
     - All intermediate transformations with business rule descriptions
     - Aggregation logic (how individual records become reported numbers)
     - Adjustment tracking (manual overrides, late-breaking adjustments)
     - Reconciliation points (where numbers are validated against control totals)
   - CDE lineage template for regulatory examination
4. Manual adjustment lineage:
   - Top-side adjustment tracking:
     - What was adjusted, by whom, when, why, approved by whom
     - Pre-adjustment and post-adjustment values
     - Linkage to underlying supporting documentation
     - Regulatory classification of adjustment (methodology, data correction, model overlay)
   - Workflow integration:
     - Adjustment request → justification → review → approval → application → audit trail
     - Segregation of duties: requester ≠ approver
     - Materiality thresholds: additional approval for adjustments above threshold
5. Remediation program plan:
   - Phase 1 (Months 1-3): MANTA deployment, scan CCAR/DFAST pipelines (highest regulatory priority)
   - Phase 2 (Months 4-6): FR Y-14 and Basel III lineage, CDE documentation
   - Phase 3 (Months 7-9): Call Report and remaining regulatory reports, manual adjustment workflow
   - Phase 4 (Months 10-12): Reconciliation lineage, examiner portal, sustainability model
   - Monthly deliverables for Fed quarterly progress reviews
   - Staffing: 15 lineage analysts, 5 engineers, 3 regulatory SMEs, 1 program director

Include lineage architecture diagrams, CDE inventory templates, regulatory mapping matrices, and program timeline.
```

---

### Prompt 2: Automated Lineage Harvesting and Parsing

```
You are a DAMA-DMBOK2 automated lineage engineer for banking. Implement automated lineage harvesting across RegBank's data landscape.

Context:
- RegBank Regulatory Reporting Dataset: 200+ source systems, diverse ETL technologies
- ETL technologies: Informatica PowerCenter (40% of pipelines), Ab Initio (30%), stored procedures (15%), Python/PySpark (10%), manual spreadsheets (5%)
- Databases: Teradata (risk warehouse), Snowflake (analytics), Oracle (core banking), SQL Server (departmental), DB2 (mainframe)
- Lineage tool: MANTA selected for automated SQL/ETL parsing
- Target: 100% system-level lineage, 100% table-level lineage, column-level lineage for all CDEs
- Challenge: Ab Initio graphs are proprietary format, Python scripts have no standardized lineage, 5% manual Excel processes

Deliverables:
1. MANTA deployment and configuration:
   - Scanner configuration for each technology:
     - Informatica PowerCenter:
       - Connect to Informatica repository database
       - Parse mappings, workflows, sessions, source/target definitions
       - Extract transformation logic from expressions, lookups, aggregators
       - Handle reusable transformations and mapplets
     - Ab Initio:
       - Parse .mp (graph) files from GDE repository
       - Extract component connectivity (input/output ports)
       - Parse DML (Data Manipulation Language) for transform logic
       - Handle parameterized graphs and subgraphs
     - Database stored procedures:
       - SQL parser for Teradata SQL, Oracle PL/SQL, SQL Server T-SQL, DB2 SQL
       - Extract table-level and column-level lineage from SQL statements
       - Handle dynamic SQL, temp tables, CTEs, window functions
       - Parse views, materialized views, and functions
     - Python/PySpark:
       - Static code analysis for pandas/PySpark DataFrame operations
       - OpenLineage integration for runtime lineage capture
       - Spark SQL parsing for SQL operations within PySpark
     - Manual Excel processes:
       - Document as manual lineage nodes with input/output specifications
       - Flag for automation prioritization
   - Scanning schedule and automation:
     - CI/CD integration: trigger lineage scan on deployment of new ETL code
     - Nightly incremental scan for database schema changes
     - Weekly full scan for comprehensive lineage refresh
     - Change detection: alert when lineage changes between scans
2. Lineage graph construction:
   - Neo4j graph model:
     - Nodes: System, Database, Schema, Table, Column, Pipeline, Transformation, Report, ReportField
     - Edges: FEEDS_INTO, DERIVES_FROM, TRANSFORMS, AGGREGATES, FILTERS, JOINS, UNIONS
     - Properties: transformation_rule, business_rule_id, data_type_conversion, aggregation_method
   - Multi-hop lineage traversal:
     - Forward lineage: "What downstream reports are affected by this source table?"
     - Backward lineage: "What source systems feed this regulatory report field?"
     - Full path: complete transformation chain from source to target
   - Lineage graph quality:
     - Completeness scoring: % of known pipelines with automated lineage
     - Gap identification: lineage breaks where automated parsing couldn't resolve connections
     - Confidence scoring: automated lineage vs manually documented lineage
3. Column-level lineage for CDEs:
   - CDE lineage extraction methodology:
     - Parse SQL/ETL to trace individual column transformations
     - Handle column aliasing, CASE statements, type conversions
     - Track aggregation functions (SUM, AVG, COUNT) with grouping columns
     - Document business rule application at each transformation step
   - Complex transformation handling:
     - Multi-source joins: document join conditions and which source provides which columns
     - Conditional logic: document branching paths (IF/CASE) in lineage
     - Lookup transformations: document lookup tables and match criteria
     - Pivot/unpivot operations: document restructuring logic
   - CDE lineage documentation:
     - For each CDE: source_system.source_table.source_column → [transformation chain] → report.report_field
     - Business rule annotations at each transformation step
     - Data type transformations documented
     - Aggregation boundaries clearly marked
4. Lineage for regulatory reconciliation:
   - GL-to-report reconciliation lineage:
     - Trace from General Ledger balances to regulatory report line items
     - Document all adjustments between GL and regulatory reporting (GAAP to regulatory accounting)
     - Identify and document reconciliation control points
   - Cross-report reconciliation:
     - CCAR ↔ Call Report reconciliation: same data, different report formats
     - FR Y-14 ↔ internal risk reports: consistency verification
     - Basel III ↔ financial statements: capital ratio consistency
   - Break resolution lineage:
     - When reconciliation breaks occur, lineage enables root cause analysis
     - Trace break to specific transformation or data quality issue
     - Document resolution and adjustment in lineage
5. Lineage maintenance and sustainability:
   - CI/CD lineage: automatically update lineage when ETL code changes are deployed
   - Lineage drift detection: alert when actual data flow differs from documented lineage
   - Lineage ownership: assign lineage segments to responsible teams
   - Lineage review cadence: quarterly review of automated lineage accuracy
   - Lineage gap remediation: prioritized backlog for manual lineage documentation

Include MANTA configuration templates, Neo4j Cypher queries, CDE lineage examples, and reconciliation lineage diagrams.
```

---

### Prompt 3: Lineage Visualization and Impact Analysis

```
You are a DAMA-DMBOK2 data lineage visualization specialist for banking. Build lineage visualization and impact analysis capabilities for RegBank.

Context:
- RegBank Regulatory Reporting Dataset: automated lineage harvested (MANTA), stored in Neo4j graph database
- Users: regulatory reporting team (30), risk analysts (50), data engineers (40), senior management (15), Federal Reserve examiners (external)
- Visualization needs: interactive lineage exploration, impact analysis for change management, examiner-ready presentations
- Scale: 200+ systems, 50,000+ tables, 500,000+ columns, 500 CDEs with full column-level lineage

Deliverables:
1. Interactive lineage explorer:
   - Multi-level exploration:
     - Landscape view: high-level system interconnection map (200+ systems as nodes)
     - System view: tables and data flows within/between systems
     - Table view: column-level lineage for individual tables
     - Column view: single column complete upstream/downstream trace
   - Navigation features:
     - Zoom in/out: seamlessly transition between levels
     - Filter by: regulatory report, data domain, pipeline, time window
     - Search: find any asset in the lineage graph and center view on it
     - Path highlighting: highlight specific lineage paths (e.g., "show me the path from loan origination to CCAR Schedule A")
   - Visualization capabilities:
     - Directed graph layout (left-to-right flow)
     - Transformation node expansion (click to see business rules)
     - Color coding: by data quality score, by data domain, by regulatory scope
     - Temporal overlay: show data freshness at each stage
     - Annotation: add notes to lineage nodes for examiner context
   - Technology: D3.js-based custom visualization embedded in Collibra
2. Regulatory examiner portal:
   - Pre-built regulatory lineage views:
     - CCAR/DFAST lineage: end-to-end flow from source to stress test results
     - FR Y-14 lineage: Schedule A through Q data flows
     - Basel III lineage: RWA calculation input tracing
     - Call Report lineage: every line item traced to source
   - Examiner-friendly features:
     - Non-technical descriptions of transformations (business language, not SQL)
     - One-click lineage PDF export for examination documentation
     - Comparison view: lineage changes between quarterly submissions
     - CDE detail drill-down: click any report field to see full provenance
     - Manual adjustment highlighting: clearly show all top-side adjustments
   - Examination preparation:
     - Pre-packaged lineage documentation for common examiner questions
     - Lineage walkthrough guides for regulatory team to present to examiners
     - FAQ: common examiner questions with lineage-based answers
3. Impact analysis engine:
   - Forward impact analysis:
     - "If I change table X column Y, what is affected?"
     - Downstream dependency graph with affected reports, dashboards, and regulatory filings
     - Affected stakeholder notification list
     - Estimated remediation effort based on number of affected objects
   - Backward root cause analysis:
     - "Why does this regulatory report number look wrong?"
     - Trace backward through transformations to identify potential error sources
     - Data quality overlay: highlight lineage nodes with recent quality issues
     - Change history overlay: show recent modifications along the lineage path
   - What-if analysis:
     - Simulate source system retirement: what reports lose data?
     - Simulate schema change: what transformations break?
     - Simulate new regulatory requirement: what data is available? what's missing?
   - Change management integration:
     - Mandatory impact analysis before any production change (linked to change management tool)
     - Impact report included in change approval workflow
     - Post-change lineage validation: verify lineage is still accurate after deployment
4. Lineage dashboards and reporting:
   - Lineage coverage dashboard:
     - System-level coverage: % of systems with lineage (target: 100%)
     - Table-level coverage: % of tables in lineage graph (target: 100% for regulatory paths)
     - Column-level coverage: % of CDEs with column lineage (target: 100%)
     - Gap heatmap: highlight areas with lineage gaps by domain and system
   - Lineage quality dashboard:
     - Automated vs manual lineage ratio
     - Lineage age: how recently was lineage verified
     - Lineage confidence score distribution
     - Lineage break count and resolution trend
   - Regulatory lineage status:
     - Per-report lineage completeness scorecard
     - MRA remediation progress tracker
     - Examiner finding response status
5. Lineage for data quality root cause:
   - DQ-lineage integration:
     - When data quality issue detected, automatically highlight lineage path
     - Identify which transformation step likely introduced the issue
     - Historical correlation: which pipeline stages have highest error rates
   - Automated root cause suggestions:
     - Pattern matching: similar issues in the past traced to specific root causes
     - Data freshness analysis: was the issue caused by stale data at a specific stage?
     - Volume analysis: was the issue caused by unexpected data volume changes?

Include visualization wireframes, Neo4j Cypher queries for impact analysis, examiner portal mockups, and dashboard specifications.
```

---

### Prompt 4: Lineage Governance and Operational Model

```
You are a DAMA-DMBOK2 data lineage governance specialist for banking. Establish the lineage governance and operational model for RegBank.

Context:
- RegBank Regulatory Reporting Dataset: lineage platform deployed (MANTA + Neo4j + Collibra), visualization operational
- Governance challenge: who owns lineage accuracy? Who updates lineage when pipelines change? How to prevent lineage decay?
- Regulatory expectation: lineage must be demonstrably accurate and current for every regulatory examination
- Team: 5 lineage engineers, 10 lineage analysts (mapped to regulatory reports), 30 pipeline developers who should maintain lineage

Deliverables:
1. Lineage ownership model:
   - RACI matrix for lineage management:
     - Pipeline developer: Responsible for accurate lineage for their pipelines
     - Data engineer: Accountable for lineage infrastructure and automation
     - Lineage analyst: Consulted for lineage documentation quality and regulatory alignment
     - Data steward: Informed of lineage changes in their domain
     - Regulatory reporting lead: Accountable for regulatory report lineage completeness
   - Lineage segment ownership:
     - Source system lineage: owned by source system team
     - Transformation lineage: owned by ETL/pipeline development team
     - Report lineage: owned by regulatory reporting team
     - Cross-segment coordination: lineage program office
   - Lineage accountability:
     - Lineage accuracy included in team KPIs and performance reviews
     - Lineage quality metrics reported to CRO and CDO monthly
     - Lineage failures linked to risk event reporting
2. Lineage change management:
   - Pre-change lineage requirements:
     - Every production change request must include lineage impact analysis
     - Schema changes: updated lineage documentation before deployment
     - New pipelines: lineage documentation required as deployment gate
     - Pipeline decommission: lineage updated to reflect retirement
   - CI/CD lineage integration:
     - Pre-deployment gate: MANTA scan of new/changed code for lineage extraction
     - Automated lineage comparison: diff between current and new lineage
     - Lineage review: lineage analyst approves lineage changes before deployment
     - Post-deployment validation: verify lineage scan matches expected changes
   - Manual lineage change process:
     - For processes not covered by automation (Excel, email, manual processes)
     - Change request form → lineage analyst documentation → review → approval → update
     - Quarterly audit of manual lineage documentation accuracy
3. Lineage quality assurance:
   - Automated lineage quality checks:
     - Completeness: are there gaps in the lineage graph (disconnected nodes)?
     - Freshness: has lineage been scanned/verified in the last 30 days?
     - Accuracy: does automated lineage match actual data flow (validated by data reconciliation)?
     - Consistency: does lineage tell the same story from different starting points?
   - Periodic lineage audit:
     - Monthly: random sample of 10 CDEs — trace lineage manually and compare to automated
     - Quarterly: comprehensive lineage review for one regulatory report (rotating)
     - Annual: full lineage audit for CCAR/DFAST (highest regulatory scrutiny)
   - Lineage accuracy metrics:
     - % of lineage paths validated as accurate (target: 98%)
     - Average lineage age (time since last verification) (target: <30 days)
     - Lineage gap count and trend (target: zero gaps for regulatory reports)
     - Mean time to lineage update after pipeline change (target: <24 hours)
4. Regulatory examination readiness:
   - Examination preparation checklist:
     - Verify all regulatory report lineage is current (scanned within 30 days)
     - Review and update CDE lineage documentation
     - Prepare lineage walkthrough presentations for each report in scope
     - Brief examination team on lineage tools and navigation
     - Stage examiner portal with current data
   - Examiner response SLA:
     - Lineage question from examiner answered within 4 business hours
     - Lineage documentation request fulfilled within 1 business day
     - Deep-dive lineage analysis completed within 3 business days
   - Post-examination lineage improvement:
     - Document all examiner lineage findings and questions
     - Develop remediation plan for any lineage gaps identified
     - Incorporate examiner feedback into lineage standards
5. Lineage program sustainability:
   - Knowledge management:
     - Lineage analyst training program (4-week onboarding)
     - Lineage documentation standards and templates
     - Lineage best practices wiki
     - Cross-training: every lineage analyst covers 2+ regulatory reports
   - Technology roadmap:
     - Year 1: full regulatory lineage coverage (current)
     - Year 2: extend to non-regulatory analytics lineage
     - Year 3: real-time lineage capture, ML-based anomaly detection
     - Ongoing: tool upgrades, scanner expansion for new technologies
   - Budget and staffing:
     - Annual lineage program budget: $8M (people, tools, infrastructure)
     - Staffing model: ratio of 1 lineage analyst per 2 regulatory reports
     - Tool licensing: annual renewal and upgrade planning
     - Training budget: certifications, conferences, continuing education

Include RACI matrices, change management workflows, quality assurance checklists, and examination readiness templates.
```

---

### Prompt 5: Enterprise Data Lineage Expansion and Advanced Capabilities

```
You are a DAMA-DMBOK2 enterprise data lineage strategist for banking. Expand RegBank's lineage capabilities beyond regulatory reporting to enterprise-wide coverage with advanced features.

Context:
- RegBank Regulatory Reporting Dataset: regulatory lineage program successful — 100% CDE coverage, passed Fed examination
- Expansion demand: business units want lineage for customer analytics, fraud detection, pricing models, and operational reporting
- Advanced requirements: real-time lineage for streaming data, ML model lineage, cross-entity lineage (post-merger), cloud migration lineage
- Current coverage: 30% of enterprise data flows (100% regulatory, 0% non-regulatory)
- Target: 80% enterprise lineage coverage within 18 months

Deliverables:
1. Enterprise lineage expansion strategy:
   - Prioritization framework:
     - Tier 1 (completed): regulatory reporting — CCAR, FR Y-14, Basel III, Call Reports
     - Tier 2 (next 6 months): risk management (credit risk models, market risk VaR, operational risk), finance (management reporting, profitability analytics)
     - Tier 3 (months 7-12): customer analytics (360-degree customer view, CRM, marketing), fraud/AML (transaction monitoring, suspicious activity reporting)
     - Tier 4 (months 13-18): operations (branch analytics, contact center, digital banking), HR/procurement/other support functions
   - Lineage standards for non-regulatory data:
     - Tier 2: column-level lineage for key metrics, system-level for supporting data
     - Tier 3: table-level lineage with column-level for critical business KPIs
     - Tier 4: system-level lineage (automated scanning, minimal manual documentation)
   - Business case for enterprise lineage:
     - Faster impact analysis: reduce change assessment from 2 weeks to 2 hours
     - Data quality improvement: lineage-enabled root cause reduces DQ issues by 40%
     - Development efficiency: developers find source data 70% faster with lineage
     - Merger integration: lineage maps enable 50% faster system consolidation
2. Real-time lineage for streaming data:
   - Streaming data landscape:
     - Kafka topics: 500+ topics for real-time transaction processing, fraud detection, pricing
     - Streaming ETL: Kafka Streams, Flink, Spark Structured Streaming
     - Event-driven architecture: microservices producing/consuming events
   - Real-time lineage capture:
     - Kafka schema registry integration: capture topic schemas and evolution
     - OpenLineage for Flink/Spark Streaming: emit lineage events in real-time
     - Microservice lineage: service mesh metadata (Istio/Envoy) for API-level lineage
     - Consumer group tracking: which applications consume which topics
   - Streaming lineage visualization:
     - Real-time lineage dashboard: live data flow visualization
     - Latency overlay: processing time at each stage
     - Volume overlay: message throughput at each stage
     - Error rate overlay: failure rates at each processing step
3. ML model lineage:
   - Model lineage scope:
     - Training data lineage: what data was used to train the model (data version, features, labels)
     - Feature engineering lineage: how features were derived from raw data
     - Model version lineage: model training parameters, hyperparameters, metrics
     - Prediction lineage: for each prediction, which model version and input data were used
     - Model deployment lineage: where is the model deployed, what version, when updated
   - MLflow + MANTA integration:
     - MLflow tracking: capture experiment runs, model versions, metrics
     - MANTA: parse feature engineering SQL/Python for column-level lineage to features
     - Integration: link MLflow model artifacts to MANTA-discovered data lineage
   - Model risk management (SR 11-7):
     - Lineage documentation for model validation
     - Input data completeness and accuracy verification via lineage
     - Model change impact analysis: when input data changes, which models are affected?
4. Cross-entity lineage for merger integration:
   - Post-merger data landscape:
     - RegBank: 200+ systems, Teradata/Snowflake/Oracle
     - Acquired bank: 80+ systems, Azure SQL/Databricks/SAP
     - Overlapping data domains: customer, account, transaction, risk, finance
   - Cross-entity lineage mapping:
     - Identify overlapping data flows between entities
     - Map equivalent concepts: RegBank "customer" ↔ acquired bank "client"
     - Document data consolidation decisions: which source becomes the golden record?
     - Lineage for data migration: source (legacy) → transformation → target (consolidated)
   - Integration lineage governance:
     - Joint lineage standards for merged entity
     - Lineage tool consolidation plan
     - Cross-entity lineage team structure
5. Cloud migration lineage:
   - Migration lineage tracking:
     - Pre-migration: document existing on-premise data flows (source of truth)
     - During migration: track data movement from on-premise to cloud
     - Post-migration: verify cloud lineage matches pre-migration expectations
     - Decommission: update lineage to remove retired on-premise systems
   - Cloud-native lineage:
     - Snowflake: ACCESS_HISTORY for query-level lineage, OBJECT_DEPENDENCIES for schema lineage
     - Databricks: Unity Catalog lineage for table/column-level tracking
     - AWS: Glue Data Catalog lineage, CloudTrail for API-level lineage
   - Hybrid lineage (on-premise ↔ cloud):
     - Cross-environment lineage stitching
     - Network/VPN boundaries in lineage visualization
     - Latency and cost overlay for cross-environment data flows

Include expansion roadmap, streaming lineage architecture, ML model lineage framework, and merger integration lineage playbook.
```
