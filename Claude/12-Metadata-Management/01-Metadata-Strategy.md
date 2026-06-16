# Metadata Strategy
## Chapter 12: Metadata Management — DAMA-DMBOK2

### Case Study: DataLakeHouse Multi-Source Analytics Dataset
**Dataset:** DataLakeHouse Multi-Source Analytics Dataset (600+ source systems, 50TB daily ingestion across ERP, CRM, IoT, social media, and third-party feeds for a Fortune 200 conglomerate)
**Industry:** Diversified Conglomerate (Manufacturing, Retail, Financial Services)
**Scenario:** DataLakeHouse Corp is a Fortune 200 conglomerate operating across 3 business divisions (manufacturing, retail, financial services) in 40 countries. They recently invested $120M in a cloud data lakehouse platform consolidating data from 600+ source systems. However, 18 months post-launch, adoption is at only 12% — business users cannot find, understand, or trust the data. A recent board audit revealed that 65% of analyst time is spent searching for data rather than analyzing it. The CDO has been tasked with implementing a comprehensive metadata strategy to unlock the lakehouse investment.

---

### Prompt 1: Metadata Strategy Assessment and Vision

```
You are a DAMA-DMBOK2 metadata management strategist. Develop a comprehensive metadata strategy assessment and vision for DataLakeHouse Corp.

Context:
- DataLakeHouse Multi-Source Analytics Dataset: 600+ source systems, 50TB daily ingestion, 3 divisions (manufacturing, retail, financial services), 40 countries
- Current state: cloud lakehouse platform (Databricks on Azure), $120M investment, 12% adoption rate
- Problem: 65% of analyst time spent searching for data; no enterprise data catalog; metadata scattered across tribal knowledge, spreadsheets, and disconnected tools
- Stakeholders: CDO (sponsor), CIO (technology), divisional CDAOs (3), 2,000+ data consumers (analysts, data scientists, engineers)
- Existing metadata sources: Databricks Unity Catalog (technical metadata only), Informatica (ETL lineage for 30% of pipelines), Confluence wiki (business glossary attempt — 200 entries, 80% stale)

Deliverables:
1. Current state metadata assessment:
   - Inventory of existing metadata assets across all divisions
   - Metadata maturity scoring using DAMA-DMBOK2 metadata maturity model
   - Gap analysis across metadata types: business, technical, operational, process
   - Pain point documentation with business impact quantification
   - Stakeholder metadata needs analysis by persona (executive, analyst, data scientist, engineer, steward)
2. Metadata strategy vision and objectives:
   - Vision statement aligned with enterprise data strategy
   - Strategic objectives (findability, understandability, trustworthiness, compliance)
   - Success metrics and KPIs:
     - Data discovery time reduction (target: 65% → 15% of analyst time)
     - Catalog adoption rate (target: 80% of data consumers)
     - Business glossary coverage (target: 95% of critical data elements)
     - Data lineage coverage (target: 100% of regulatory reporting pipelines)
   - 3-year metadata strategy roadmap with quarterly milestones
3. Metadata governance framework:
   - Metadata ownership model (who creates, maintains, approves metadata)
   - Metadata quality standards and SLAs
   - Metadata lifecycle management (creation, maintenance, retirement)
   - Cross-divisional metadata harmonization approach
   - Metadata change management process
4. Metadata architecture principles:
   - Federated vs centralized metadata management evaluation
   - Active metadata management approach (automated metadata harvesting)
   - Metadata integration patterns across 600+ sources
   - Metadata API strategy for programmatic access
5. Business case and ROI:
   - Cost of poor metadata (analyst productivity loss, compliance risk, decision errors)
   - Investment requirements (technology, people, process)
   - Expected ROI over 3 years
   - Quick wins for first 90 days
   - Risk assessment and mitigation plan

Provide the complete strategy document with executive summary, detailed analysis, and implementation roadmap.
```

---

### Prompt 2: Metadata Taxonomy and Classification Design

```
You are a DAMA-DMBOK2 metadata architect. Design a comprehensive metadata taxonomy and classification system for DataLakeHouse Corp.

Context:
- DataLakeHouse Multi-Source Analytics Dataset: 600+ source systems across manufacturing, retail, and financial services divisions
- Metadata types needed: business metadata, technical metadata, operational metadata, process metadata, social/usage metadata
- Scale: 50,000+ data assets (tables, files, APIs, reports), 500,000+ columns/fields, 10,000+ ETL jobs, 5,000+ reports/dashboards
- Cross-divisional challenge: same concepts have different names (e.g., "customer" means different things in retail vs financial services)
- Regulatory requirements: BCBS 239 (financial services), FDA 21 CFR Part 11 (manufacturing/pharma), GDPR (all divisions)

Deliverables:
1. Enterprise metadata taxonomy:
   - Business metadata categories:
     - Business glossary terms (definitions, synonyms, related terms, context)
     - Data domains (customer, product, finance, operations, risk, compliance)
     - Business rules (validation rules, derivation logic, transformation rules)
     - Data ownership (domain owners, stewards, custodians per division)
     - Business context (use cases, business processes, regulatory mappings)
   - Technical metadata categories:
     - Schema metadata (databases, schemas, tables, columns, data types, constraints)
     - Storage metadata (file formats, partitioning, compression, location)
     - Pipeline metadata (ETL/ELT jobs, schedules, dependencies, SLAs)
     - API metadata (endpoints, schemas, versioning, rate limits)
     - Infrastructure metadata (clusters, storage accounts, compute resources)
   - Operational metadata categories:
     - Execution metadata (job runs, durations, row counts, error logs)
     - Data quality metadata (profiling results, DQ scores, anomaly flags)
     - Performance metadata (query patterns, latency, resource utilization)
     - Access metadata (who accessed what, when, frequency)
     - Cost metadata (storage costs, compute costs per dataset/pipeline)
   - Process metadata categories:
     - Data lineage (source-to-target mappings, transformation logic)
     - Impact analysis (downstream dependencies, change impact)
     - Audit trail (who changed metadata, when, what changed)
     - Workflow metadata (approval chains, review cycles, certification status)
2. Cross-divisional concept harmonization:
   - Canonical concept mapping across divisions (e.g., "customer" → retail customer, banking client, manufacturing account)
   - Synonym and homonym resolution framework
   - Hierarchical classification: enterprise → division → domain → subdomain → entity
   - Concept relationship mapping (is-a, has-a, related-to, derived-from)
3. Metadata tagging standards:
   - Mandatory tags for all data assets (owner, classification, PII flag, retention, quality tier)
   - Domain-specific tags (regulatory scope, business criticality, refresh frequency)
   - Auto-tagging rules using ML-based classification
   - Tag governance: who can create/modify tags, approval workflows
4. Metadata classification for regulatory compliance:
   - GDPR: personal data identification tags, legal basis, retention period, cross-border transfer flags
   - BCBS 239: critical data element identification, aggregation capability tags, reporting timeliness
   - FDA 21 CFR Part 11: electronic record classification, signature requirements, audit trail tags
5. Implementation specifications:
   - Metadata model (ER diagram for the metadata repository itself)
   - Taxonomy encoding standards (URIs, namespaces, controlled vocabularies)
   - Taxonomy versioning and evolution strategy
   - Mapping to industry standards (Dublin Core, ISO 11179, DCAT, Schema.org)

Include complete taxonomy hierarchies, relationship diagrams, and tagging templates.
```

---

### Prompt 3: Metadata Platform Implementation

```
You are a DAMA-DMBOK2 metadata platform engineer. Design and implement a metadata management platform for DataLakeHouse Corp.

Context:
- DataLakeHouse Multi-Source Analytics Dataset: Databricks on Azure, 600+ sources, 50TB daily ingestion
- Existing tools: Databricks Unity Catalog (technical metadata), Informatica (partial ETL lineage), Azure Purview (licensed but not deployed)
- Scale requirements: 50,000+ data assets, 500,000+ columns, 10,000+ pipelines, 2,000+ users across 40 countries
- Integration needs: automated metadata harvesting from all sources, real-time lineage capture, search and discovery UX
- Budget: $5M for Year 1 implementation

Deliverables:
1. Platform architecture design:
   - Core platform: Microsoft Purview as enterprise metadata hub:
     - Data Map: automated scanning of all 600+ sources
     - Data Catalog: business-friendly discovery interface
     - Data Estate Insights: metadata analytics and health monitoring
     - Data Governance: policies, classifications, access management
   - Integration architecture:
     - Databricks Unity Catalog ↔ Purview bidirectional sync (technical metadata)
     - Informatica ↔ Purview lineage integration
     - Custom scanners for legacy systems not supported by Purview
     - Azure Data Factory ↔ Purview automatic lineage capture
   - Metadata graph model:
     - Apache Atlas-based type system in Purview
     - Custom entity types for business-specific metadata
     - Relationship types: lineage, containment, semantic, ownership
   - API layer: Purview REST APIs + Apache Atlas APIs for programmatic access
2. Automated metadata harvesting:
   - Source system scanning configuration:
     - Azure SQL/Synapse: full schema + stored procedure scanning
     - Databricks: Unity Catalog sync (tables, views, notebooks, ML models)
     - SAP ERP: ABAP dictionary extraction for manufacturing
     - Salesforce: object/field metadata extraction for retail
     - APIs: OpenAPI spec ingestion for third-party feeds
   - Scanning schedules: real-time CDC for critical sources, daily for standard, weekly for archival
   - Incremental scanning strategy (detect only changes)
   - Quality checks on harvested metadata (completeness, accuracy validation)
3. Business glossary implementation:
   - Glossary structure: enterprise terms → division terms → domain terms
   - Term lifecycle workflow: draft → review → approved → published → deprecated
   - Crowdsourced enrichment: allow business users to propose terms, add context
   - AI-assisted glossary: auto-suggest definitions using column names, data patterns, existing documentation
   - Glossary-to-asset linking: automatic and manual association of terms to data assets
4. Search and discovery UX:
   - Google-like search across all metadata types
   - Faceted navigation: by domain, division, data type, owner, quality score, certification status
   - Data asset profiles: automated statistics, sample data preview, quality scores, usage patterns
   - Recommendations engine: "analysts who used this dataset also used..."
   - Data shopping cart: request access to datasets from discovery interface
5. Deployment plan:
   - Phase 1 (Months 1-3): Purview deployment, scanning top 50 critical sources, business glossary migration
   - Phase 2 (Months 4-6): Full source scanning, lineage integration, search UX launch
   - Phase 3 (Months 7-9): AI-assisted enrichment, recommendations, advanced analytics
   - Phase 4 (Months 10-12): Cross-divisional harmonization, regulatory metadata, maturity optimization
   - Resource plan: team composition, vendor support, training

Include architecture diagrams, integration patterns, API specifications, and deployment runbooks.
```

---

### Prompt 4: Business Glossary and Data Dictionary Development

```
You are a DAMA-DMBOK2 metadata content specialist. Build a comprehensive business glossary and data dictionary for DataLakeHouse Corp.

Context:
- DataLakeHouse Multi-Source Analytics Dataset: 3 divisions (manufacturing, retail, financial services), cross-divisional analytics
- Current state: 200 stale glossary entries in Confluence, inconsistent terminology across divisions
- Critical data domains: Customer, Product, Finance, Risk, Operations, Compliance
- Target: 2,000+ business terms, 5,000+ data element definitions within 6 months
- Key challenge: "Customer" is defined differently across all 3 divisions; "Revenue" has 7 different calculation methods

Deliverables:
1. Business glossary framework:
   - Glossary entry template:
     - Term name, definition (business-friendly, <100 words)
     - Synonyms, abbreviations, acronyms
     - Domain classification, division applicability
     - Related terms (broader, narrower, related, see-also)
     - Business rules associated with the term
     - Authoritative source system(s)
     - Data steward (owner of the definition)
     - Regulatory relevance (GDPR, BCBS 239, FDA)
     - Example values, acceptable ranges
     - Version history, last certified date
   - Glossary governance:
     - Term proposal workflow (anyone can propose, stewards review, governance council approves)
     - Conflict resolution process for cross-divisional term disputes
     - Annual certification cycle for all terms
     - Glossary quality metrics (coverage, staleness, usage, disputes)
2. Cross-divisional term harmonization:
   - "Customer" harmonization:
     - Enterprise definition: "Any individual or organization that has or has had a direct business relationship with DataLakeHouse Corp"
     - Retail: "A person who has made at least one purchase" → maps to enterprise "Retail Customer"
     - Financial Services: "An account holder or authorized user" → maps to enterprise "Financial Client"
     - Manufacturing: "A business entity receiving manufactured goods" → maps to enterprise "Commercial Account"
     - Canonical mapping rules and transformation logic
   - "Revenue" harmonization:
     - 7 calculation methods documented with precise definitions
     - Enterprise standard: gross revenue, net revenue, recognized revenue
     - Division-specific variants mapped to enterprise standards
     - Reconciliation rules between variants
   - Complete harmonization for top 50 critical business terms across all divisions
3. Data dictionary for critical domains:
   - Customer domain (200+ elements):
     - Customer ID, name components, contact information, demographics
     - Segmentation attributes, lifecycle status, risk scores
     - Source system mapping, transformation rules, quality rules
   - Finance domain (300+ elements):
     - GL account structure, transaction attributes, reporting dimensions
     - Currency, exchange rate, fiscal calendar attributes
     - Regulatory reporting field mappings
   - Product domain (150+ elements):
     - Product hierarchy, attributes, pricing, lifecycle
     - Division-specific product attributes
4. Automated glossary enrichment:
   - ML-based term suggestion from column names and data patterns
   - Auto-linking glossary terms to data assets based on naming patterns
   - Usage-based term prioritization (most queried datasets get glossary priority)
   - NLP-based definition quality scoring
5. Adoption and engagement plan:
   - Glossary ambassador program (1 champion per department)
   - Gamification: leaderboard for contributions, badges for curation
   - Integration points: embed glossary in BI tools, SQL editors, data science notebooks
   - Training program: "Data Literacy 101" using the glossary as the foundation
   - Monthly "Term of the Month" campaign to drive awareness

Provide complete glossary entries for the top 100 critical terms, harmonization mappings, and data dictionary templates.
```

---

### Prompt 5: Data Lineage Implementation

```
You are a DAMA-DMBOK2 data lineage architect. Implement end-to-end data lineage tracking for DataLakeHouse Corp.

Context:
- DataLakeHouse Multi-Source Analytics Dataset: 600+ sources → lakehouse (Bronze/Silver/Gold) → 5,000+ reports/dashboards
- Pipeline technologies: Azure Data Factory (batch), Databricks (Spark transformations), Informatica (legacy ETL), custom Python scripts
- Regulatory requirement: BCBS 239 mandates complete lineage for all regulatory reports (financial services division)
- Business requirement: impact analysis for schema changes, root cause analysis for data quality issues
- Current lineage coverage: 30% (Informatica-managed pipelines only), 0% for Databricks transformations and custom scripts

Deliverables:
1. Lineage architecture design:
   - Multi-level lineage model:
     - Level 1 — System lineage: source system → landing → processing → consumption (coarse-grained)
     - Level 2 — Dataset lineage: table/file → transformation → table/file (medium-grained)
     - Level 3 — Column lineage: column → expression/function → column (fine-grained)
     - Level 4 — Value lineage: specific record/value tracing for regulatory audit
   - Lineage capture methods:
     - Automated: ADF lineage via Purview integration (native)
     - Automated: Databricks Spark lineage via OpenLineage/Marquez integration
     - Automated: Informatica lineage via Purview connector
     - Semi-automated: SQL parsing for stored procedures and views (SQLGlot/SQLLineage)
     - Manual: annotation-based lineage for custom Python scripts (OpenLineage SDK)
   - Lineage storage: Microsoft Purview Data Map (Apache Atlas graph model)
   - Lineage visualization: Purview lineage viewer + custom Power BI dashboards for executives
2. OpenLineage integration implementation:
   - Databricks integration:
     - OpenLineage Spark listener configuration for all Databricks jobs
     - Column-level lineage extraction from Spark query plans
     - Notebook-level lineage tracking (input datasets → notebook → output datasets)
     - ML model lineage: training data → feature engineering → model → predictions
   - Azure Data Factory integration:
     - Native Purview integration for pipeline lineage
     - Custom activity lineage via OpenLineage events
     - Parameterized pipeline lineage resolution
   - Custom Python script lineage:
     - OpenLineage Python SDK integration
     - Decorator-based lineage annotation for data processing functions
     - Pandas/PySpark operation lineage capture
   - Legacy Informatica lineage migration to Purview
3. Regulatory lineage for BCBS 239:
   - Critical data element (CDE) tracing:
     - Identify all CDEs in regulatory reports (Call Reports, FR Y-14, CCAR/DFAST)
     - Trace each CDE from report field → aggregation → source system → authoritative source
     - Document all transformations, business rules, and manual adjustments
   - Lineage certification workflow:
     - Quarterly lineage review and certification by data stewards
     - Automated lineage completeness scoring (target: 100% for regulatory reports)
     - Lineage gap detection and remediation workflow
   - Regulatory examination readiness:
     - On-demand lineage reports for examiner requests
     - Lineage documentation templates aligned with regulatory expectations
     - Change impact analysis for regulatory report modifications
4. Impact analysis and change management:
   - Forward lineage: "If I change this source column, what reports/dashboards are affected?"
   - Backward lineage: "Where does this report number come from?"
   - What-if analysis: simulate schema change impact before implementation
   - Automated notification: alert downstream consumers when upstream changes are planned
   - Change approval workflow integrated with lineage impact assessment
5. Lineage quality and monitoring:
   - Lineage completeness metrics:
     - Percentage of data assets with lineage (target: 95%)
     - Column-level lineage coverage (target: 80% for Gold layer)
     - Regulatory report lineage coverage (target: 100%)
   - Lineage freshness: detect stale lineage (pipeline changed but lineage not updated)
   - Lineage accuracy validation: periodic sampling to verify lineage correctness
   - Lineage dashboards: coverage heatmaps by domain, division, regulatory scope
   - Automated lineage drift detection: alert when actual data flow diverges from documented lineage

Include lineage architecture diagrams, OpenLineage integration code samples, regulatory lineage templates, and monitoring dashboard designs.
```

---

### Prompt 6: Metadata Quality and Active Metadata Management

```
You are a DAMA-DMBOK2 active metadata management specialist. Implement metadata quality management and active metadata capabilities for DataLakeHouse Corp.

Context:
- DataLakeHouse Multi-Source Analytics Dataset: metadata platform deployed (Microsoft Purview), business glossary in progress
- Current challenges: metadata staleness (30% of catalog entries outdated within 3 months), low curation participation, metadata silos between tools
- Goal: transition from passive metadata catalog to active metadata management — metadata that drives automation, recommendations, and self-service
- Scale: 50,000+ data assets, 2,000+ users, 10,000+ pipelines

Deliverables:
1. Metadata quality framework:
   - Metadata quality dimensions (mirroring data quality dimensions):
     - Completeness: percentage of metadata fields populated (target: 90% for mandatory fields)
     - Accuracy: metadata correctly describes the data asset (target: 95%)
     - Timeliness: metadata updated within SLA of underlying data changes (target: 24 hours)
     - Consistency: metadata consistent across tools and contexts (target: 98%)
     - Uniqueness: no duplicate or conflicting metadata entries (target: 99%)
   - Metadata quality rules:
     - Every data asset must have: owner, description, classification, domain, quality score
     - Every table must have: column descriptions for >80% of columns
     - Every pipeline must have: lineage, SLA, error handling documentation
     - Every glossary term must be: reviewed within last 12 months
   - Metadata quality scoring:
     - Asset-level metadata quality score (0-100)
     - Domain-level metadata quality score
     - Division-level metadata quality score
     - Enterprise metadata quality index
   - Metadata quality monitoring:
     - Daily automated quality scans
     - Metadata quality dashboards by domain/division
     - Metadata quality alerts for SLA breaches
     - Monthly metadata quality review with stewards
2. Active metadata management capabilities:
   - Automated metadata enrichment:
     - ML-based column classification (PII detection, data type inference, business domain classification)
     - Auto-generated descriptions using LLM analysis of column names, data patterns, and usage context
     - Auto-tagging based on data profiling results
     - Relationship discovery: automatically detect joins, foreign keys, semantic relationships
   - Usage-driven metadata:
     - Query log analysis: most queried tables, popular joins, common filters
     - User behavior tracking: who uses what data, how often, for what purpose
     - Dataset popularity scoring and trending
     - "Data consumers also used" recommendation engine
   - Metadata-driven automation:
     - Auto-generated data quality rules based on profiling metadata
     - Access policy recommendations based on classification metadata
     - Pipeline optimization suggestions based on operational metadata
     - Schema change impact notifications based on lineage metadata
3. Metadata observability:
   - Metadata freshness monitoring: detect when metadata drifts from actual data
   - Metadata coverage tracking: identify data assets with missing or incomplete metadata
   - Metadata usage analytics: which metadata is actually consumed, which is ignored
   - Metadata ROI measurement: correlation between metadata quality and data usage/trust
4. Crowdsourced metadata curation:
   - In-context curation: allow users to enrich metadata while using data (in BI tools, SQL editors)
   - Rating and review system: users rate data asset quality, usefulness, documentation
   - Knowledge graph: capture tribal knowledge as structured metadata (tips, caveats, known issues)
   - Gamification: curation points, badges, leaderboards
   - Curator SLA: respond to metadata questions within 48 hours
5. Metadata analytics and reporting:
   - Metadata health dashboard: completeness, accuracy, timeliness scores across the estate
   - Data asset lifecycle analytics: creation, growth, usage, deprecation trends
   - Metadata ROI report: time saved in data discovery, compliance audit time reduction
   - Stewardship performance: metadata curation activity by steward, domain, division
   - Executive metadata scorecard: monthly summary for CDO and CDAO stakeholders

Include metadata quality rule specifications, active metadata architecture, ML model recommendations, and dashboard mockup designs.
```
