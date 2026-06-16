# Metadata Repository Management
## Chapter 12: Metadata Management — DAMA-DMBOK2

### Case Study: EnterpriseCatalog Data Asset Dataset
**Dataset:** EnterpriseCatalog Data Asset Dataset (15,000+ data assets including databases, data lakes, APIs, reports, ML models, and streaming topics across a global pharmaceutical company with operations in 60 countries)
**Industry:** Pharmaceutical / Life Sciences
**Scenario:** EnterpriseCatalog Pharma is a top-10 global pharmaceutical company with $45B annual revenue, operating across drug discovery, clinical trials, manufacturing, and commercial operations in 60 countries. They have 15,000+ data assets spread across on-premise data centers and 3 cloud providers (AWS, Azure, GCP). After a failed FDA inspection where the company could not demonstrate data lineage for a drug safety signal, and a $2B acquisition where data asset valuation was impossible due to lack of cataloging, the CEO has mandated a comprehensive data catalog as a strategic enterprise asset. The goal: every data asset findable, understandable, and trustworthy within 18 months.

---

### Prompt 1: Data Catalog Strategy and Requirements

```
You are a DAMA-DMBOK2 data catalog strategist for pharmaceuticals. Develop the data catalog strategy and requirements for EnterpriseCatalog Pharma.

Context:
- EnterpriseCatalog Data Asset Dataset: 15,000+ data assets, 3 cloud providers + on-premise, 60 countries
- Regulatory environment: FDA 21 CFR Part 11, EU GxP, EMA requirements, GDPR, HIPAA (US operations)
- Business drivers: failed FDA inspection (data lineage gaps), impossible M&A data valuation, analyst productivity (70% time finding data)
- Current tools: Informatica (partial catalog, 20% coverage), SharePoint lists (manual tracking), tribal knowledge
- Stakeholders: R&D (drug discovery scientists), Clinical (trial data managers), Manufacturing (quality engineers), Commercial (marketing analysts), IT (data engineers), Compliance (regulatory affairs)
- Budget: $8M over 18 months, 25-person program team

Deliverables:
1. Current state assessment:
   - Data asset inventory analysis:
     - R&D: 3,000+ datasets (genomics, proteomics, compound libraries, assay results, lab notebooks)
     - Clinical: 4,000+ datasets (EDC systems, CDMS, safety databases, regulatory submissions)
     - Manufacturing: 2,500+ datasets (MES, LIMS, batch records, quality control, supply chain)
     - Commercial: 3,000+ datasets (CRM, sales, marketing, market access, real-world evidence)
     - Corporate: 2,500+ datasets (finance, HR, legal, procurement, IT operations)
   - Tool landscape assessment:
     - Informatica: 3,000 assets cataloged (mostly IT-managed databases), limited business metadata
     - SharePoint: 50+ spreadsheets tracking data assets by department (inconsistent, outdated)
     - Tribal knowledge: estimated 40% of critical data knowledge exists only in people's heads
   - Pain point quantification:
     - Analyst productivity loss: $25M/year in wasted effort finding and understanding data
     - Regulatory risk: $500M+ potential FDA/EMA enforcement actions
     - M&A inefficiency: 6-month data due diligence process could be reduced to 6 weeks
     - Data duplication: estimated 30% redundant data across systems ($5M/year in storage waste)
2. Catalog vision and strategy:
   - Vision: "Every EnterpriseCatalog data asset is findable in 30 seconds, understandable in 5 minutes, and trustable through verified lineage and quality scores"
   - Strategic pillars:
     - Findability: Google-like search across all 15,000+ assets
     - Understanding: business context, glossary integration, sample data preview
     - Trust: quality scores, lineage, certification, usage patterns
     - Compliance: regulatory metadata, audit trails, privacy classifications
     - Collaboration: ratings, reviews, Q&A, knowledge sharing
   - Catalog scope definition:
     - In scope: databases, data lakes, APIs, reports, ML models, streaming topics, files, documents
     - Phase 1 priority: regulated data (clinical, manufacturing quality), high-value analytics data
     - Phase 2: R&D scientific data, commercial data, corporate data
     - Out of scope (initially): email, chat, desktop files
3. Persona-based requirements:
   - Drug discovery scientist: find relevant genomic/proteomic datasets, understand experimental context, access data in Jupyter
   - Clinical data manager: find trial datasets, verify regulatory compliance metadata, trace lineage for FDA submissions
   - Quality engineer: find manufacturing quality data, understand specifications, access SPC data
   - Marketing analyst: find sales/market data, understand definitions, build BI dashboards
   - Data engineer: find technical metadata, understand schemas, trace pipeline dependencies
   - Compliance officer: find regulated data, verify classifications, generate audit reports
   - Requirements matrix: persona × feature × priority (must-have/should-have/nice-to-have)
4. Success metrics and KPIs:
   - Findability: time to find data reduced from 4 hours to 30 seconds
   - Coverage: 100% of regulated data assets, 90% of all data assets cataloged
   - Adoption: 80% monthly active users among target personas
   - Quality: 95% of cataloged assets have complete mandatory metadata
   - Compliance: 100% of FDA-relevant datasets with verified lineage
   - NPS: catalog user satisfaction score >60
5. Implementation roadmap:
   - Phase 1 (Months 1-6): Platform deployment, clinical + manufacturing data (regulatory priority)
   - Phase 2 (Months 7-12): R&D + commercial data, advanced features (lineage, quality scores)
   - Phase 3 (Months 13-18): Full coverage, AI-assisted features, self-service access management
   - Risk assessment and mitigation plan
   - Change management and adoption strategy

Include stakeholder analysis, requirements traceability matrix, roadmap Gantt chart, and business case with NPV calculation.
```

---

### Prompt 2: Data Catalog Platform Design and Architecture

```
You are a DAMA-DMBOK2 data catalog architect for pharma. Design the data catalog platform architecture for EnterpriseCatalog Pharma.

Context:
- EnterpriseCatalog Data Asset Dataset: multi-cloud (AWS, Azure, GCP) + on-premise, 15,000+ assets
- Regulatory: must support FDA 21 CFR Part 11 (audit trails, electronic signatures), EU GxP (validated systems)
- Selected platform: Collibra Data Intelligence Cloud (enterprise catalog) + cloud-native integrations
- Integration targets: Snowflake (analytics warehouse), AWS S3/Redshift (R&D data lake), Azure Synapse (clinical), GCP BigQuery (genomics), SAP (ERP), Veeva (clinical/commercial), on-premise Oracle/SQL Server
- Security: SSO via Okta, role-based access, data classification-driven visibility, PHI/PII masking in previews

Deliverables:
1. Platform architecture:
   - Collibra Data Intelligence Cloud configuration:
     - Operating model: business glossary, data catalog, data lineage, data quality, reference data, policy manager
     - Community structure: one community per business function (R&D, Clinical, Manufacturing, Commercial, Corporate)
     - Domain structure: aligned with DAMA knowledge areas within each community
     - Asset model: custom asset types for pharma (Study, Compound, Assay, Batch, Indication, Therapeutic Area)
   - Integration architecture:
     - Collibra Connect: automated scanning of all data sources
       - Snowflake scanner: schemas, tables, views, stored procedures, usage statistics
       - AWS scanner: S3 buckets/objects, Redshift clusters, Glue catalogs, RDS instances
       - Azure scanner: Synapse workspaces, Blob storage, SQL databases
       - GCP scanner: BigQuery datasets, Cloud Storage buckets
       - SAP scanner: ABAP dictionary, BW objects, HANA tables
       - Veeva scanner: Vault objects, CRM objects
       - On-premise scanner: Oracle/SQL Server via JDBC edge connectors
     - Scanning schedule: real-time CDC for critical sources, nightly for standard, weekly for archives
   - Data lineage integration:
     - Collibra Lineage: automated lineage from Snowflake SQL, Informatica, dbt
     - Custom lineage ingestion API for Python/Spark pipelines
     - Manual lineage for legacy systems and manual processes
   - Security architecture:
     - Okta SSO integration with SCIM provisioning
     - RBAC: catalog roles (viewer, contributor, curator, admin) × data classification
     - Column-level security: mask PHI/PII in data previews based on user role
     - Audit trail: all catalog actions logged for FDA 21 CFR Part 11 compliance
2. Data asset model for pharma:
   - Custom Collibra asset types:
     - Study: clinical trial metadata (protocol, phase, indication, status, sites)
     - Compound: drug compound information (molecule, target, mechanism, pipeline stage)
     - Assay: experimental assay metadata (type, protocol, instrumentation, parameters)
     - Manufacturing Batch: batch record metadata (product, site, date, status, specifications)
     - Regulatory Submission: submission metadata (type, agency, status, datasets included)
   - Relationships:
     - Study → uses → Dataset, Study → evaluates → Compound
     - Compound → tested_by → Assay, Compound → manufactured_as → Batch
     - Dataset → included_in → Regulatory Submission
     - Report → derived_from → Dataset → sourced_from → System
   - Pharma-specific metadata attributes:
     - GxP classification: GxP-regulated / non-GxP
     - Data integrity tier: critical / important / standard (per ALCOA+ framework)
     - Retention period: aligned with regulatory requirements (FDA: 2 years post-approval minimum)
     - Privacy classification: public / internal / confidential / restricted / PHI / PII
3. Multi-cloud metadata federation:
   - Cross-cloud search: unified search across all cloud and on-premise assets
   - Cloud-specific metadata enrichment:
     - AWS: cost allocation tags, S3 lifecycle policies, IAM policies
     - Azure: resource group, subscription, cost center tags
     - GCP: labels, IAM bindings, data residency
   - Hybrid lineage: trace data flows across clouds and on-premise systems
   - Cost metadata: storage and compute costs per dataset across all clouds
4. Regulatory compliance features:
   - FDA 21 CFR Part 11 compliance:
     - Electronic audit trail: immutable log of all metadata changes
     - Electronic signatures: approval workflows with digital signature
     - System validation: IQ/OQ/PQ documentation for Collibra deployment
     - Access control: validated user management with periodic review
   - GDPR/HIPAA compliance:
     - Automated PII/PHI detection in data previews
     - Privacy impact assessment integration
     - Data subject access request (DSAR) support via catalog search
     - Cross-border data transfer documentation
5. Deployment and validation:
   - Collibra SaaS deployment with private link connectivity
   - GxP system validation (GAMP 5 Category 4):
     - Validation plan, requirements specification, design specification
     - IQ: installation verification, configuration verification
     - OQ: functional testing against requirements
     - PQ: end-to-end workflow testing with real pharma metadata
   - Edge connector deployment for on-premise systems
   - Performance testing: search response <2 seconds for 15,000+ assets

Include architecture diagrams, Collibra asset model configurations, validation protocol outlines, and security matrix.
```

---

### Prompt 3: Data Asset Cataloging and Enrichment

```
You are a DAMA-DMBOK2 data cataloging specialist for pharma. Design the data asset cataloging and enrichment process for EnterpriseCatalog Pharma.

Context:
- EnterpriseCatalog Data Asset Dataset: Collibra deployed, connectors configured for all 15,000+ assets
- Challenge: automated scanning captures technical metadata, but business metadata (descriptions, owners, quality scores, regulatory classifications) must be curated
- Target: 100% of regulated assets enriched within 6 months, 90% of all assets within 12 months
- Resources: 15 part-time data stewards (one per major domain), 3 full-time catalog curators, AI-assisted enrichment tools

Deliverables:
1. Cataloging methodology:
   - Automated cataloging (technical metadata):
     - Schema scanning: tables, columns, data types, constraints, indexes
     - Data profiling: row counts, null percentages, distinct values, min/max, patterns
     - Usage analytics: query frequency, user access patterns, last access timestamp
     - Relationship detection: foreign key inference, join pattern analysis
     - Schedule: nightly incremental scans, weekly full scans, real-time for critical sources
   - Semi-automated cataloging (AI-assisted):
     - Column description generation: LLM-based description from column name, data type, sample values, and table context
     - Business domain classification: ML classifier assigns domain (clinical, manufacturing, commercial, R&D, corporate)
     - Sensitivity detection: PII/PHI classifier using pattern matching + NER models
     - Owner suggestion: infer likely owner from query patterns and organizational structure
     - Confidence scoring: each AI suggestion scored; high confidence auto-applied, low confidence queued for review
   - Manual cataloging (business metadata):
     - Data steward curation workflow: review AI suggestions, add business descriptions, assign owners, classify regulatory status
     - Priority-based curation: regulated data first, then high-usage, then remaining
     - Curation templates: pre-filled forms with AI suggestions for steward review
     - Batch curation: stewards can apply metadata to groups of related assets simultaneously
2. Pharma-specific enrichment:
   - GxP classification workflow:
     - Decision tree: Is data used in regulated process? → Is it a GxP system? → Classification level
     - Automated pre-classification based on source system GxP status
     - Steward validation and sign-off (electronic signature)
   - ALCOA+ data integrity tagging:
     - Attributable: who generated/modified the data (audit trail linkage)
     - Legible: data format and readability assessment
     - Contemporaneous: timestamp verification
     - Original: source system identification, copy tracking
     - Accurate: data quality score linkage
     - Complete/Consistent/Enduring/Available: additional integrity attributes
   - Regulatory submission linkage:
     - Map datasets to regulatory submissions (NDA, BLA, MAA, IND)
     - Tag datasets required for annual reports, PSUR, DSUR
     - Identify datasets subject to FDA inspection scope
   - Study-dataset linkage:
     - Map clinical datasets to study protocols and CRFs
     - CDISC compliance tagging (CDASH, SDTM, ADaM)
     - Dataset versioning aligned with database lock/unlock cycles
3. Data quality integration:
   - Quality score calculation:
     - Completeness score: % of non-null values for required fields
     - Accuracy score: % of values passing validation rules
     - Timeliness score: data freshness relative to SLA
     - Consistency score: cross-source consistency checks
     - Overall DQ score: weighted composite (displayed as badge in catalog)
   - Quality trend tracking: historical DQ scores to show improvement/degradation
   - Quality alerts: automated notification when DQ score drops below threshold
   - Quality-based trust tiers: Gold (>90), Silver (>75), Bronze (>60), Uncertified (<60)
4. Data asset lifecycle management:
   - Asset lifecycle stages: Draft → Active → Deprecated → Archived → Deleted
   - Lifecycle automation:
     - New assets auto-detected and set to Draft
     - Assets with usage and complete metadata promoted to Active
     - Assets with no usage for 180 days flagged for deprecation review
     - Deprecated assets archived after 90-day notice period
   - Retention management:
     - Regulatory retention rules applied automatically based on classification
     - Retention countdown and expiration alerts
     - Legal hold support for litigation-relevant data
5. Catalog enrichment metrics and reporting:
   - Enrichment progress dashboard:
     - Assets cataloged vs total, by domain, by division, by regulatory status
     - Metadata completeness heat map
     - AI suggestion acceptance rate (track to improve ML models)
     - Steward curation velocity and backlog
   - Monthly enrichment report for CDO:
     - Coverage progress against targets
     - Top gaps and remediation plans
     - ROI metrics: time saved in data discovery, compliance audit readiness

Include cataloging workflow diagrams, AI model specifications, GxP classification decision trees, and dashboard mockups.
```

---

### Prompt 4: Catalog Search, Discovery, and User Experience

```
You are a DAMA-DMBOK2 data discovery UX specialist for pharma. Design the search, discovery, and user experience for EnterpriseCatalog Pharma's data catalog.

Context:
- EnterpriseCatalog Data Asset Dataset: Collibra catalog with 15,000+ enriched data assets
- Users: 3,000+ across 6 personas (scientists, clinical data managers, quality engineers, marketing analysts, data engineers, compliance officers)
- UX benchmark: users expect Google-quality search and Amazon-quality browsing
- Key challenge: pharma-specific search needs — search by compound name, study ID, therapeutic area, manufacturing site, or regulatory submission type
- Accessibility: must support users across 60 countries, multiple languages, varying technical skill levels

Deliverables:
1. Search engine design:
   - Natural language search:
     - Query understanding: parse natural language queries into structured search
     - Example queries and expected results:
       - "phase 3 oncology trial data" → clinical datasets for Phase III oncology studies
       - "metformin batch quality data from Dublin plant" → manufacturing QC data for metformin at Dublin site
       - "patient adverse event data for submission NDA-123456" → safety datasets linked to specific NDA
     - Synonym handling: "AE" = "adverse event", "API" = "active pharmaceutical ingredient" (context-aware)
     - Acronym expansion: configurable acronym dictionary for pharma terminology
   - Search ranking algorithm:
     - Relevance score: text match (title 10x, description 5x, column names 3x, tags 2x, glossary terms 2x)
     - Quality score boost: Gold-certified assets ranked higher
     - Popularity score: frequently queried assets ranked higher
     - Recency boost: recently updated assets ranked higher
     - Regulatory boost: GxP-regulated assets highlighted with badge
   - Search features:
     - Autocomplete with type-ahead (powered by Elasticsearch completion suggester)
     - Faceted filtering: domain, data type, quality tier, GxP status, therapeutic area, study phase
     - Saved searches with email/Slack alerts for new matching assets
     - Search history and personalized suggestions
     - "Related datasets" recommendations based on lineage and usage patterns
2. Browse and navigation:
   - Domain-based browsing:
     - Drug Discovery: compounds → targets → assays → datasets
     - Clinical Development: therapeutic areas → studies → phases → datasets
     - Manufacturing: sites → products → processes → quality datasets
     - Commercial: markets → brands → channels → analytics datasets
   - Study-centric navigation:
     - Study overview page: protocol summary, datasets, team, timeline, status
     - Drill down: study → domains (safety, efficacy, PK) → datasets → tables → columns
     - Cross-study search: find datasets across multiple studies for meta-analysis
   - Compound-centric navigation:
     - Compound pipeline view: discovery → preclinical → Phase I/II/III → approval
     - Data available at each pipeline stage
     - Cross-compound comparison capabilities
   - Data marketplace:
     - Curated collections: "Clinical Data Science Starter Kit", "Manufacturing Analytics Essentials"
     - Featured datasets: monthly highlights by domain stewards
     - New arrivals: recently added or significantly updated datasets
3. Asset detail experience:
   - Overview tab:
     - Business description, technical description, owner, steward
     - Quality score badge, GxP classification, privacy classification
     - Tags: therapeutic area, compound, study, manufacturing site
     - Quick actions: request access, bookmark, share, report issue
   - Schema tab (for structured data):
     - Column list with descriptions, data types, sample values
     - CDISC variable mapping (for clinical data)
     - Column-level quality scores and profiling statistics
     - Clickable columns linking to glossary terms
   - Preview tab:
     - Sample data display (with PHI/PII masking based on user role)
     - Data profile visualization: distributions, patterns, outliers
     - Row count, file size, last refresh timestamp
   - Lineage tab:
     - Interactive lineage graph: source systems → ETL → warehouse → reports
     - Column-level lineage drill-down
     - Impact analysis: "What breaks if this table changes?"
   - Compliance tab:
     - GxP classification with rationale
     - ALCOA+ assessment results
     - Linked regulatory submissions
     - Retention policy and schedule
     - Audit trail: who accessed, when, from where
   - Community tab:
     - Ratings and reviews from users
     - Q&A: ask questions about the dataset, get answers from stewards
     - Usage tips and best practices
     - Related publications and analyses
4. Collaboration and social features:
   - Data asset comments and discussions (threaded, @mentioning)
   - Dataset ratings (1-5 stars) with mandatory comment for low ratings
   - Knowledge sharing: "How I used this dataset" stories
   - Expert directory: find subject matter experts for each domain/dataset
   - Notifications: new datasets in followed domains, quality changes, access grant approvals
5. Mobile and accessibility:
   - Responsive web design for tablet/mobile access
   - Accessibility: WCAG 2.1 AA compliance
   - Internationalization: UI in top 5 company languages (English, German, Japanese, Chinese, Spanish)
   - Offline capability: bookmarked dataset details available offline
   - Slack/Teams integration: search catalog from messaging apps

Include wireframes for key screens, search algorithm pseudocode, Elasticsearch query templates, and user journey maps.
```

---

### Prompt 5: Catalog Operations and Continuous Improvement

```
You are a DAMA-DMBOK2 catalog operations manager for pharma. Design the operational model for sustaining and improving EnterpriseCatalog Pharma's data catalog.

Context:
- EnterpriseCatalog Data Asset Dataset: catalog launched, 12,000 of 15,000 assets cataloged, 2,000 active users
- Remaining challenges: metadata staleness (20% of descriptions outdated within 6 months), uneven adoption across divisions (R&D 85%, Manufacturing 40%), steward burnout
- Operational team: 2 catalog platform engineers, 3 catalog curators, 15 part-time domain stewards, 1 program manager
- Growth: 500+ new data assets created monthly, 2 acquisitions planned (each adding 2,000+ assets)

Deliverables:
1. Catalog operations model:
   - Daily operations:
     - Scan monitoring: verify all connector scans completed successfully
     - New asset triage: auto-classify and route new assets to appropriate stewards
     - User support: handle catalog access issues, search problems, metadata corrections
     - Quality monitoring: check metadata quality score dashboards for anomalies
   - Weekly operations:
     - Steward standup: review curation backlog, prioritize enrichment tasks
     - AI suggestion review: approve/reject auto-generated metadata suggestions
     - Adoption monitoring: track user engagement metrics, identify drop-off points
     - Data asset lifecycle: process deprecation requests, archive expired assets
   - Monthly operations:
     - Catalog health report: coverage, quality, adoption, performance metrics
     - Steward performance recognition: highlight top contributors
     - User feedback review: analyze feedback, prioritize feature requests
     - Scanning configuration review: add new sources, adjust schedules
   - Quarterly operations:
     - Business glossary certification cycle
     - Catalog UX review: usability testing with representative users
     - Regulatory compliance audit: verify GxP metadata completeness
     - Capacity planning: storage, performance, licensing review
2. Stewardship sustainability model:
   - Steward workload management:
     - Maximum 4 hours/week per steward (protect from burnout)
     - AI assistance: auto-generate 80% of metadata, stewards validate 20%
     - Batch operations: tools for bulk metadata updates
     - Delegation: stewards can assign tasks to domain experts
   - Steward recognition and incentives:
     - Quarterly "Data Steward Excellence" awards
     - Stewardship contributions included in performance reviews
     - Annual steward conference: best practices sharing, networking
     - Certification program: Collibra-certified steward badge
   - Steward succession planning:
     - Minimum 2 stewards per domain (primary + backup)
     - Steward onboarding playbook (2-week ramp-up program)
     - Knowledge transfer checklist for steward transitions
3. Catalog quality management:
   - Metadata quality SLAs:
     - New assets: technical metadata within 24 hours (automated), business metadata within 10 business days
     - Existing assets: annual certification of all business metadata
     - Corrections: metadata issues resolved within 48 hours of report
   - Staleness prevention:
     - Automated staleness detection: flag assets with descriptions >6 months old
     - Usage-triggered review: when an asset's usage pattern changes significantly
     - Schema change-triggered review: when underlying schema changes, flag for metadata update
     - Certification expiration: business metadata requires annual re-certification
   - Quality gamification:
     - Domain leaderboard: metadata quality score competition between domains
     - Monthly "Quality Champion" recognition
     - Quality improvement challenges: themed sprints (e.g., "March Completeness Month")
4. M&A integration playbook:
   - Acquisition data asset integration process:
     - Phase 1 (Due diligence): catalog acquired company's data assets using automated scanning
     - Phase 2 (Day 1): critical data assets integrated into catalog with basic metadata
     - Phase 3 (First 90 days): full cataloging with business metadata, lineage, quality scores
     - Phase 4 (First year): harmonized metadata standards, unified glossary
   - Accelerated cataloging for acquisitions: pre-built scanning templates, automated enrichment
   - Lessons learned from previous acquisitions
5. Continuous improvement roadmap:
   - Near-term improvements (next 6 months):
     - LLM-powered natural language search enhancement
     - Automated data product creation from catalog metadata
     - Manufacturing division adoption campaign
     - Data marketplace with curated collections
   - Medium-term improvements (6-18 months):
     - Data mesh integration: catalog as the registry for data products
     - Automated compliance monitoring: continuous GxP metadata verification
     - Cross-catalog federation: connect with partner/CRO catalogs
     - Advanced analytics: catalog usage patterns to optimize data strategy
   - Long-term vision (18-36 months):
     - AI-first catalog: conversational interface ("Hey catalog, find me...")
     - Predictive metadata: anticipate metadata needs based on user behavior
     - Self-healing metadata: automatically detect and correct metadata drift
     - Industry catalog network: share reference metadata with pharma industry peers

Include operational runbooks, steward playbooks, M&A integration checklists, and improvement backlog prioritization.
```
