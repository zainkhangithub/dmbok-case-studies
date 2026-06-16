# Metadata Architecture
## Chapter 12: Metadata Management — DAMA-DMBOK2

### Case Study: CloudMigrate Legacy Systems Dataset
**Dataset:** CloudMigrate Legacy Systems Dataset (25 legacy systems including mainframe COBOL, Oracle Forms, MS Access databases, flat files, and custom applications being migrated to AWS cloud for a mid-size insurance company)
**Industry:** Insurance
**Scenario:** CloudMigrate Insurance is a 60-year-old mid-size insurer with $8B in premiums, migrating from 25 legacy systems (including a 40-year-old mainframe policy administration system) to a modern AWS cloud platform. The migration team discovered that metadata about legacy systems is scattered across retired employees' notes, undocumented COBOL copybooks, and tribal knowledge. Without comprehensive metadata architecture, the migration risks data loss, broken business logic, and regulatory non-compliance. The CIO has mandated building a metadata architecture that captures legacy system knowledge before migration and serves as the foundation for the new cloud platform.

---

### Prompt 1: Legacy Metadata Discovery and Harvesting

```
You are a DAMA-DMBOK2 metadata architect specializing in legacy system migration. Design a metadata discovery and harvesting strategy for CloudMigrate Insurance's legacy systems.

Context:
- CloudMigrate Legacy Systems Dataset: 25 legacy systems being migrated to AWS
- Key legacy systems:
  - IBM z/OS mainframe: COBOL policy administration (40 years, 2M+ lines of code, 500+ copybooks, VSAM/DB2)
  - Oracle 11g: claims management (15 years, 2,000+ tables, 500+ stored procedures)
  - MS Access databases: 35 departmental databases (actuarial models, underwriting rules)
  - Flat files: 200+ daily/weekly/monthly feed files (reinsurance, regulatory, third-party)
  - Custom VB6/VBA applications: 15 applications with embedded business logic
- Metadata challenges: no enterprise data dictionary, COBOL copybooks as de facto metadata, retired SMEs, undocumented transformations
- Migration target: AWS (RDS Aurora, S3, Glue, Redshift, Lambda)

Deliverables:
1. Legacy metadata discovery methodology:
   - Mainframe COBOL metadata extraction:
     - Copybook parsing: extract field names, data types, PIC clauses, REDEFINES, OCCURS
     - JCL analysis: extract job flows, dataset names, file layouts, step dependencies
     - DB2 catalog mining: tables, columns, indexes, views, stored procedures, referential integrity
     - VSAM catalog extraction: file definitions, key structures, record layouts
     - CICS transaction mapping: screen-to-program-to-data relationships
     - Program analysis: extract business rules from COBOL IF/EVALUATE statements
   - Oracle metadata extraction:
     - Data dictionary views: ALL_TABLES, ALL_TAB_COLUMNS, ALL_CONSTRAINTS, ALL_DEPENDENCIES
     - Stored procedure parsing: input/output parameters, SQL statements, business logic
     - Trigger analysis: data validation rules, derived field calculations
     - Materialized view definitions: aggregation logic, refresh schedules
   - MS Access metadata extraction:
     - Table/query/form/report definitions
     - VBA module analysis for embedded business rules
     - Macro extraction and documentation
     - Relationship diagrams extraction
   - Flat file metadata extraction:
     - File layout reverse engineering from sample data
     - Header/trailer record analysis
     - Delimiter and encoding detection
     - Frequency and volume profiling
   - Tribal knowledge capture:
     - Structured interview templates for remaining SMEs (15 identified)
     - Knowledge capture sessions: business rules, workarounds, undocumented processes
     - Video recording of SME walkthroughs for critical processes
     - Decision log for ambiguous or conflicting information
2. Metadata harvesting automation:
   - Automated tools configuration:
     - IBM DFSORT/ICETOOL for mainframe file analysis
     - Micro Focus Enterprise Analyzer for COBOL program analysis
     - AWS Schema Conversion Tool (SCT) for Oracle/DB2 schema extraction
     - Custom Python scripts for MS Access metadata extraction (pyodbc + mdbtools)
     - Apache Tika for flat file format detection
   - Harvesting pipeline:
     - Extract → normalize → validate → load into metadata repository
     - Conflict resolution: automated detection of duplicate/conflicting metadata
     - Quality scoring for harvested metadata (completeness, confidence level)
3. Legacy metadata repository:
   - Repository schema: systems, programs, files, fields, relationships, business rules, data flows
   - Cross-system field mapping: legacy field → canonical field → target field
   - Business rule catalog: 5,000+ rules extracted from code and SME interviews
   - Data flow documentation: system-to-system data movement maps
4. Migration metadata requirements:
   - Source-to-target mapping metadata for each of 25 systems
   - Transformation rule metadata (data type conversions, value mappings, business rule translations)
   - Data validation metadata (pre/post migration comparison rules)
   - Rollback metadata (reverse mapping for migration rollback scenarios)
5. Knowledge preservation plan:
   - Metadata documentation standards for all extracted knowledge
   - SME knowledge transfer schedule (prioritized by retirement dates)
   - Legacy system decommission checklist (metadata captured before shutdown)
   - Post-migration metadata archival strategy

Include extraction scripts, metadata schemas, interview templates, and harvesting pipeline designs.
```

---

### Prompt 2: Enterprise Metadata Repository Architecture

```
You are a DAMA-DMBOK2 metadata repository architect. Design the enterprise metadata repository architecture for CloudMigrate Insurance's new cloud platform.

Context:
- CloudMigrate Legacy Systems Dataset: migration to AWS in progress, legacy metadata harvested from 25 systems
- Target cloud platform: AWS (Aurora PostgreSQL, S3 data lake, Redshift warehouse, Glue ETL, Lambda, API Gateway)
- Metadata scope: technical, business, operational, lineage, governance metadata for both legacy (archival) and new cloud systems
- Integration needs: AWS Glue Data Catalog (technical), custom business glossary, operational monitoring, CI/CD pipeline metadata
- Users: 500 (data engineers, analysts, actuaries, compliance officers, business users)
- Requirements: search and discovery, lineage visualization, impact analysis, regulatory compliance documentation

Deliverables:
1. Metadata repository architecture:
   - Architecture pattern evaluation:
     - Centralized repository: single metadata store (pros: consistency; cons: bottleneck, single point of failure)
     - Federated repository: metadata stays in source tools with virtual integration (pros: no duplication; cons: complexity, latency)
     - Hybrid: centralized core metadata + federated extension (recommended for CloudMigrate)
   - Recommended architecture: Hybrid with AWS-native components:
     - Core repository: Amazon Neptune (graph database) for metadata relationships and lineage
     - Technical metadata: AWS Glue Data Catalog (native integration with all AWS services)
     - Search index: Amazon OpenSearch for full-text metadata search
     - Business metadata: Custom application on Aurora PostgreSQL (glossary, policies, ownership)
     - Operational metadata: Amazon Timestream (time-series operational metrics)
     - API layer: Amazon API Gateway + Lambda for metadata CRUD operations
     - UI: React-based data catalog portal (hosted on CloudFront/S3)
   - Metadata graph model (Neptune):
     - Node types: System, Database, Schema, Table, Column, Pipeline, Report, GlossaryTerm, Person, Policy, BusinessRule
     - Edge types: CONTAINS, DERIVES_FROM, FEEDS_INTO, OWNED_BY, GOVERNED_BY, DEFINED_AS, DEPENDS_ON
     - Properties: timestamps, quality scores, classification labels, regulatory flags
2. Metadata integration architecture:
   - AWS Glue Data Catalog integration:
     - Crawlers for S3, Aurora, Redshift automatic schema detection
     - Custom classifiers for insurance-specific file formats
     - Partition metadata management for S3 data lake
     - Glue Data Catalog → Neptune sync (EventBridge + Lambda)
   - ETL/Pipeline metadata integration:
     - Glue job metadata capture (input/output, transformations, run statistics)
     - Step Functions workflow metadata (orchestration lineage)
     - Lambda function metadata (event sources, outputs, dependencies)
     - CI/CD metadata (deployment history, code versions, configuration changes)
   - BI and reporting metadata:
     - QuickSight dataset and dashboard metadata
     - Embedded analytics metadata
     - Report-to-source lineage mapping
   - External system metadata:
     - Reinsurance partner data feed metadata
     - Regulatory reporting metadata (state filings, NAIC, statutory reports)
     - Third-party data provider metadata (credit bureaus, weather, demographics)
3. Metadata API design:
   - RESTful API endpoints:
     - /assets: CRUD for data assets (tables, files, reports)
     - /glossary: business term management
     - /lineage: lineage query and traversal
     - /search: full-text and faceted metadata search
     - /impact: impact analysis for change management
     - /quality: metadata quality scores and metrics
   - GraphQL API for flexible metadata queries
   - Event-driven metadata updates (EventBridge for metadata change events)
   - API authentication and authorization (Cognito + IAM)
4. Metadata storage and scalability:
   - Neptune sizing: instance types, storage capacity, read replicas
   - OpenSearch cluster design: index strategy, shard/replica configuration
   - Caching strategy: ElastiCache for frequently accessed metadata
   - Data retention: hot (current) / warm (1-year) / cold (archival legacy metadata)
   - Backup and disaster recovery for metadata repository
5. Metadata repository governance:
   - Access control: role-based metadata access (who can view/edit/approve)
   - Audit trail: all metadata changes logged with user, timestamp, before/after
   - Version control: metadata versioning for rollback capability
   - Metadata backup and recovery procedures
   - Repository health monitoring and alerting

Include architecture diagrams, Neptune graph schemas, API specifications, and deployment templates.
```

---

### Prompt 3: Metadata Standards and Interoperability

```
You are a DAMA-DMBOK2 metadata standards specialist. Implement metadata standards and ensure interoperability for CloudMigrate Insurance.

Context:
- CloudMigrate Legacy Systems Dataset: AWS cloud platform, Neptune-based metadata repository
- Industry standards needed: ACORD (insurance data standards), ISO 11179, Dublin Core, DCAT, W3C PROV
- Regulatory standards: NAIC (National Association of Insurance Commissioners), state insurance department requirements
- Integration challenge: metadata must be exchangeable with reinsurance partners, regulators, and industry bodies
- Current state: no formal metadata standards — ad hoc naming conventions, inconsistent data types

Deliverables:
1. Metadata standards framework:
   - Naming conventions:
     - Database objects: snake_case, domain prefix (plcy_*, clm_*, cust_*, fin_*)
     - Business glossary: Title Case, no abbreviations in display names
     - API fields: camelCase aligned with JSON conventions
     - File naming: {domain}_{entity}_{date}_{version}.{format}
     - Column naming rules: no abbreviations >6 chars, mandatory suffix for data type (_dt, _amt, _cd, _id, _nm, _desc)
   - Data type standards:
     - Date/time: ISO 8601 (YYYY-MM-DD, UTC timestamps)
     - Currency: ISO 4217 codes, decimal(19,4) for amounts
     - Country/state: ISO 3166 codes
     - Boolean: true/false (not Y/N, 1/0)
     - Identifiers: UUID v4 for surrogate keys
   - Documentation standards:
     - Minimum documentation requirements per asset type (table, file, API, report)
     - Description templates with required sections
     - Business rule documentation format (IF-THEN-ELSE structured text)
2. ACORD insurance data standards implementation:
   - ACORD data model mapping:
     - Policy domain: map legacy policy entities to ACORD Party, Policy, Coverage, Claim models
     - Claims domain: map claims entities to ACORD Claims Notification, Activity, Payment models
     - Billing domain: map billing entities to ACORD Billing, Payment, Commission models
   - ACORD XML/JSON schema metadata:
     - Schema registration and versioning
     - Message type metadata (ACORD AL3, XML, JSON)
     - Partner-specific schema variations documentation
   - ACORD code list management:
     - Master list of ACORD type codes used
     - Mapping between internal codes and ACORD codes
     - Version management as ACORD releases updates
3. ISO 11179 metadata registry implementation:
   - Data element registration:
     - Naming and identification: unique identifiers for all data elements
     - Definition: precise, unambiguous definitions following ISO 11179 rules
     - Classification: data element classification scheme
     - Representation: value domains, permissible values, data types
   - Metadata registry structure:
     - Administered items: data elements, value domains, conceptual domains
     - Registration authority: governance body and registration process
     - Registration status lifecycle: proposed → standard → superseded → retired
4. Semantic metadata and ontology:
   - Insurance domain ontology (OWL/RDF):
     - Core concepts: Policy, Claim, Coverage, Premium, Loss, Reserve, Party
     - Relationships: covers, insures, pays, reserves, underwrites
     - Alignment with industry ontologies (FIBO for financial concepts)
   - Linked metadata approach:
     - RDF representation of metadata in Neptune
     - SPARQL queries for semantic metadata search
     - Integration with external knowledge graphs
5. Metadata exchange and interoperability:
   - DCAT (Data Catalog Vocabulary) implementation for open metadata publishing
   - W3C PROV for provenance/lineage exchange
   - Metadata import/export formats: JSON-LD, RDF/XML, CSV
   - API-based metadata exchange with reinsurance partners
   - Regulatory metadata submission formats (NAIC, state-specific)

Include standards documents, ACORD mapping tables, ISO 11179 templates, and ontology specifications.
```

---

### Prompt 4: Data Catalog Implementation and User Experience

```
You are a DAMA-DMBOK2 data catalog specialist. Build a data catalog with exceptional user experience for CloudMigrate Insurance.

Context:
- CloudMigrate Legacy Systems Dataset: Neptune metadata repository, AWS Glue Data Catalog, OpenSearch index
- Users: 500 across 5 personas (data engineers, analysts, actuaries, compliance officers, business users)
- Key UX requirements: find data in <30 seconds, understand data without asking someone, request access self-service
- Competitive benchmark: users compare experience to Google search and Amazon shopping — expect similar ease of use
- Current data discovery: email the DBA, wait 3 days for a response, get a CSV dump

Deliverables:
1. Data catalog UX design:
   - Search experience:
     - Natural language search: "show me all policy data for Texas auto insurance"
     - Search autocomplete with type-ahead suggestions
     - Search result ranking: relevance (name match, description match) + popularity (query frequency, user ratings) + quality (metadata completeness, DQ score)
     - Search filters: domain, data type, freshness, quality score, certification status, PII flag
     - Saved searches and search history
     - "Did you mean?" suggestions for misspelled or ambiguous queries
   - Asset detail pages:
     - Overview tab: description, owner, domain, tags, quality score, certification badge
     - Schema tab: columns with descriptions, data types, sample values, statistics
     - Lineage tab: interactive upstream/downstream lineage graph
     - Quality tab: DQ scores, profiling results, anomaly alerts
     - Usage tab: query frequency, top users, common join patterns
     - Access tab: current permissions, request access button, approval status
     - Discussion tab: Q&A, tips, known issues (Stack Overflow-style)
   - Browse experience:
     - Domain catalog: organized by business domain (Policy, Claims, Billing, Actuarial, Finance)
     - Data marketplace: curated collections for common use cases ("New hire data starter kit")
     - Recently added, trending, and recommended datasets
     - Data lineage explorer: visual graph navigation
2. Persona-specific experiences:
   - Data engineer view:
     - Technical metadata focus: schemas, partitions, storage format, pipeline dependencies
     - Code snippets: auto-generated SQL/Python/Spark code to access the dataset
     - Pipeline lineage: full ETL dependency graph
     - Change log: schema changes, pipeline modifications, deployment history
   - Business analyst view:
     - Business metadata focus: glossary terms, business rules, report mappings
     - Preview: sample data with column descriptions inline
     - Related reports: dashboards and reports using this dataset
     - "Ask an expert" button: connect with data steward
   - Actuary view:
     - Statistical metadata: distribution profiles, historical trends, correlation analysis
     - Model inventory: ML/actuarial models using this dataset
     - Assumption documentation: key assumptions and limitations
   - Compliance officer view:
     - Regulatory metadata: classification, retention, privacy flags, regulatory report usage
     - Audit trail: who accessed data, when, for what purpose
     - Compliance certification status and history
3. Self-service access management:
   - Access request workflow:
     - Browse → find dataset → click "Request Access" → select access level (read/write/admin)
     - Auto-routing to data owner for approval
     - SLA: 24-hour response for standard requests, 4-hour for urgent
     - Auto-approval for pre-approved datasets (public/internal classification)
   - Access provisioning:
     - Approved → automatic IAM policy creation → user notified with connection details
     - Time-bound access: automatic expiration and renewal reminders
     - Access review: quarterly review of all access grants
4. Collaboration features:
   - Data asset ratings and reviews (1-5 stars + comments)
   - Bookmark/favorite datasets
   - Data asset collections (curated lists for projects/teams)
   - Notifications: subscribe to dataset changes, new data arrivals, quality alerts
   - Knowledge base: user-contributed tips, SQL recipes, common pitfalls
5. Catalog adoption strategy:
   - Onboarding flow: guided tour for first-time users
   - Embedded catalog: integrate search in Jupyter, SQL clients, QuickSight
   - Catalog API: allow teams to build custom integrations
   - Adoption metrics: daily active users, search success rate, access request volume
   - Feedback loop: in-app feedback, monthly user surveys, NPS tracking

Include wireframe mockups, user journey maps, search algorithm specifications, and React component designs.
```

---

### Prompt 5: Metadata Operations and Continuous Improvement

```
You are a DAMA-DMBOK2 metadata operations manager. Design the operational model for ongoing metadata management at CloudMigrate Insurance.

Context:
- CloudMigrate Legacy Systems Dataset: metadata platform deployed (Neptune, Glue Catalog, OpenSearch, data catalog UI)
- Migration status: 20 of 25 legacy systems migrated, 5 remaining in next 6 months
- Current metadata coverage: 70% of cloud assets cataloged, 40% with business descriptions, 55% with lineage
- Team: 3 metadata engineers, 15 data stewards (part-time), 1 metadata program manager
- Challenge: sustaining metadata quality and coverage as new data assets are created daily

Deliverables:
1. Metadata operations model:
   - Daily operations:
     - Automated metadata harvesting monitoring (scan success/failure alerts)
     - New data asset detection and triage (auto-cataloged → steward review queue)
     - Metadata quality score monitoring and alerting
     - User support: catalog questions, access issues, metadata corrections
   - Weekly operations:
     - Steward review sessions: clear metadata curation backlog
     - Metadata quality review: address top 10 quality issues
     - New glossary term proposals review and approval
     - Catalog usage analytics review
   - Monthly operations:
     - Metadata quality report to CDO
     - Steward performance review and recognition
     - Catalog user feedback review and feature prioritization
     - Metadata coverage gap analysis and remediation planning
   - Quarterly operations:
     - Business glossary certification cycle (stewards re-certify term definitions)
     - Metadata architecture review (capacity, performance, feature roadmap)
     - Regulatory metadata compliance audit
     - Metadata maturity assessment against DAMA-DMBOK2 framework
2. Metadata SLAs and KPIs:
   - SLAs:
     - New data asset cataloged within 24 hours of creation
     - Business description added within 5 business days of cataloging
     - Lineage documented within 10 business days of pipeline deployment
     - Metadata correction requests resolved within 48 hours
     - Access requests processed within 24 hours
   - KPIs:
     - Metadata completeness: % of assets with all mandatory metadata fields (target: 95%)
     - Metadata accuracy: % of metadata verified as correct in random audits (target: 98%)
     - Catalog adoption: monthly active users / total potential users (target: 80%)
     - Search success rate: % of searches resulting in dataset usage within 7 days (target: 60%)
     - Time to data: average time from data need identification to first query (target: <2 hours)
     - Steward response time: average time to resolve metadata curation tasks (target: <3 days)
3. Automated metadata lifecycle management:
   - Auto-detection of new data assets:
     - EventBridge rules for Glue Catalog changes, S3 object creation, RDS schema changes
     - Auto-catalog with technical metadata + classification
     - Auto-assign to data steward based on domain rules
     - Auto-notify steward of curation tasks
   - Stale metadata detection:
     - Flag assets not queried in 90 days as potentially deprecated
     - Flag metadata not updated in 180 days for re-certification
     - Flag orphaned assets (no owner, no steward, no usage)
     - Automated deprecation workflow for confirmed stale assets
   - Metadata archival:
     - Archive metadata for decommissioned legacy systems (retain for 7 years per regulatory)
     - Versioned metadata snapshots for point-in-time recovery
     - Archived metadata searchable but clearly marked as historical
4. Continuous improvement program:
   - Metadata maturity model progression:
     - Current: Level 2 (Managed) — reactive metadata management
     - 6-month target: Level 3 (Defined) — standardized processes, measured outcomes
     - 12-month target: Level 4 (Quantitatively Managed) — predictive, optimized
   - Improvement initiatives:
     - AI-assisted metadata enrichment (LLM-generated descriptions, auto-classification)
     - Metadata-as-code: manage metadata definitions in Git alongside data pipeline code
     - Self-service metadata curation: empower business users to contribute
     - Cross-enterprise metadata federation with parent company systems
   - Innovation roadmap:
     - Knowledge graph enhancement: semantic search, concept clustering
     - Natural language querying: "What data do we have about Florida homeowners claims?"
     - Automated data product creation based on metadata patterns
     - Metadata-driven data mesh implementation
5. Team development and scaling:
   - Metadata engineer skill development: graph databases, NLP, ontology engineering
   - Steward training program: quarterly training on new catalog features, metadata standards
   - Scaling plan: metrics-based triggers for team expansion
   - Community of practice: monthly metadata management community meeting

Include operational runbooks, SLA dashboards, automation scripts, and maturity assessment templates.
```
