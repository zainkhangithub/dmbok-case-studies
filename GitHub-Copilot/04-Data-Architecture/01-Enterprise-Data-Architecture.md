# Enterprise Data Architecture
## Chapter 4: Data Architecture — DAMA-DMBOK2

### Case Study: MegaBank Enterprise Financial Dataset
**Dataset:** MegaBank Enterprise Financial Dataset (core banking transactions, loan originations, credit card processing, wealth management portfolios, trade finance, treasury operations, risk positions across a $500B global bank with 40 million customers)
**Industry:** Financial Services / Banking
**Scenario:** MegaBank is a $500B global bank operating across retail, commercial, investment banking, and wealth management. The bank's data architecture has grown organically over 30 years — 400+ applications, 150+ databases, 50+ data marts with no unified architecture. Regulatory pressure (BCBS 239), digital transformation demands, and competitive threats from neobanks require a complete enterprise data architecture transformation.

---

### Prompt 1: Assess Current State Data Architecture

```
You are a DAMA-DMBOK2 enterprise data architect specializing in banking. Conduct a comprehensive current-state data architecture assessment for MegaBank.

Context:
- MegaBank Enterprise Financial Dataset: retail banking, commercial lending, investment banking, wealth management, treasury
- Current landscape: 400+ applications, 150+ databases, 50+ data marts, 15-year-old Teradata EDW
- Integration: 2,000+ point-to-point interfaces, no ESB or canonical data model
- Known issues: 72-hour lag for consolidated risk reporting (BCBS 239 requires near-real-time), 40% data redundancy across systems
- Acquisitions: 5 banks acquired in last 10 years, systems never fully integrated

Deliverables:
1. Data architecture landscape assessment:
   - Application portfolio with data classification for all 400+ systems
   - Database technology inventory (RDBMS, NoSQL, mainframe, files)
   - Data flow mapping: critical data flows across business lines
   - Integration architecture assessment (point-to-point, ETL, API, files)
   - Data storage footprint and cost analysis
2. Architecture pain points analysis:
   - Data redundancy quantification (estimated 40% redundancy → storage and consistency cost)
   - Integration complexity scoring (2,000+ interfaces → fragility and maintenance cost)
   - Data latency analysis by business process (72-hour risk reporting lag → regulatory risk)
   - Data inconsistency impact (different sources of truth for same data → conflicting reports)
   - Technical debt assessment and remediation cost estimate
3. Regulatory architecture gaps:
   - BCBS 239 architecture requirements vs. current capabilities
   - Resolution planning (living will) data architecture requirements
   - Stress testing data infrastructure assessment
   - AML/KYC data architecture requirements
   - SOX reporting data infrastructure assessment
4. Architecture maturity assessment:
   - Data architecture maturity across 8 dimensions (using DAMA framework)
   - Comparison to industry benchmarks
   - Maturity improvement priorities
5. Target state requirements gathering:
   - Business capability requirements for next 5 years
   - Regulatory requirement trajectory
   - Technology trend assessment (cloud, real-time, AI/ML)
   - Architecture principle requirements from stakeholders

Include architecture diagrams, system inventory spreadsheets, and data flow maps.
```

---

### Prompt 2: Design Target State Enterprise Data Architecture

```
You are a chief data architect for a global bank. Design the target state enterprise data architecture for MegaBank.

Context:
- MegaBank Enterprise Financial Dataset: all banking products and operations
- Target state must support: real-time risk reporting, customer 360, digital banking, AI/ML, open banking APIs
- Cloud strategy approved: hybrid cloud (AWS primary, Azure secondary, on-prem for core banking)
- Budget: $150M over 5 years for data architecture transformation
- Must be designed for regulatory compliance (BCBS 239, SOX, AML)

Deliverables:
1. Enterprise data architecture blueprint:
   - Conceptual architecture with all layers:
     - Source systems layer (core banking, channels, market data)
     - Ingestion layer (batch, streaming, CDC, API)
     - Storage layer (data lake, data warehouse, operational data store)
     - Processing layer (batch processing, stream processing, ML pipelines)
     - Serving layer (APIs, BI, self-service analytics, reporting)
     - Consumption layer (applications, dashboards, models, regulatory reports)
   - Architecture principles (12-15 principles with rationale)
   - Architecture patterns catalog (event-driven, CQRS, data mesh, data products)
2. Data platform design:
   - Data lakehouse architecture using medallion pattern:
     - Bronze: raw ingestion, immutable, all sources
     - Silver: cleansed, conformed, enterprise data model
     - Gold: business-specific, aggregated, consumption-ready
   - Real-time data platform:
     - Event streaming architecture (Kafka-based)
     - Real-time risk aggregation pipeline
     - Fraud detection streaming pipeline
   - Analytical data platform:
     - Data warehouse design (Snowflake/Databricks)
     - Data mart patterns for business lines
     - Self-service analytics sandbox
3. Enterprise data model:
   - Canonical data model for banking:
     - Party (customer, counterparty, employee)
     - Account (deposit, loan, card, investment)
     - Product (banking products and services)
     - Transaction (financial transactions)
     - Agreement (contracts, terms)
     - Risk (positions, exposures, limits)
   - Domain relationships and cardinalities
   - Extensibility framework for new business lines
4. Integration architecture:
   - Event-driven architecture replacing point-to-point interfaces
   - API gateway design for internal and external APIs
   - Data virtualization layer for federated queries
   - Master data hub integration pattern
5. Technology stack recommendations:
   - Evaluation matrices for key technology decisions
   - Reference architecture for each technology component
   - Vendor-neutral patterns with specific product recommendations
   - Cost model by technology component

Include architecture diagrams at conceptual, logical, and physical levels.
```

---

### Prompt 3: Create Data Architecture Governance

```
You are a data architecture governance specialist for financial services. Create a data architecture governance framework for MegaBank.

Context:
- MegaBank Enterprise Financial Dataset: target state architecture defined, now need governance to ensure compliance
- Historical problem: "architecture by accident" — teams build without reference to enterprise architecture
- 200+ project teams potentially creating new data stores, APIs, and interfaces
- Need to govern without becoming a bottleneck (average project approval: target 5 business days)

Deliverables:
1. Architecture governance framework:
   - Architecture Review Board (ARB) charter:
     - Composition (chief architect, domain architects, security, business representatives)
     - Decision authority (approve, conditional approve, reject, exempt)
     - Meeting cadence and review process
     - SLA: 5-day turnaround for standard reviews, 2-day for expedited
   - Architecture standards catalog:
     - Technology standards (approved, emerging, retiring, prohibited)
     - Pattern standards (approved architecture patterns)
     - Data standards (naming, modeling, integration)
     - Security standards (encryption, access, audit)
2. Architecture compliance process:
   - Project intake assessment:
     - Architecture impact classification (high/medium/low/exempt)
     - Required documentation by classification
     - Fast-track process for low-impact changes
   - Architecture review workflow:
     - Self-service compliance checklist for project teams
     - Automated compliance scanning for standard technology checks
     - Manual review for complex architectural decisions
     - Post-implementation architecture validation
3. Architecture decision management:
   - Architecture Decision Record (ADR) template and process
   - Decision authority matrix (who decides what)
   - Decision escalation path
   - ADR repository and searchability
4. Technical debt management:
   - Technical debt identification and quantification
   - Debt registry with business impact scoring
   - Debt reduction prioritization framework
   - Annual technical debt budget allocation
5. Architecture evolution governance:
   - Architecture roadmap governance (quarterly review and update)
   - Emerging technology evaluation process
   - Architecture principles review cycle
   - Innovation sandbox governance (experimentation within guardrails)

Include ARB charter, review templates, ADR templates, and compliance checklists.
```

---

### Prompt 4: Implement Data Architecture Roadmap

```
You are a data architecture transformation program leader. Create a detailed implementation roadmap for MegaBank's enterprise data architecture.

Context:
- MegaBank Enterprise Financial Dataset: $150M 5-year transformation approved
- Regulatory deadline: BCBS 239 compliance for risk data aggregation within 18 months
- Business priority: customer 360 for digital banking within 12 months
- Technology: AWS primary cloud, Snowflake data platform, Kafka streaming, Collibra governance
- Current state: 400+ applications, 2,000+ point-to-point interfaces to rationalize

Deliverables:
1. Architecture transformation roadmap:
   - Year 1: Foundation and Quick Wins
     - Q1: Cloud data platform setup, Kafka cluster deployment, first CDC pipelines
     - Q2: Risk data aggregation pipeline (BCBS 239 critical path)
     - Q3: Customer 360 data hub (retail banking first)
     - Q4: Regulatory reporting modernization (SOX, AML)
   - Year 2: Scale and Integrate
     - Q1-Q2: Extend to commercial and investment banking
     - Q3-Q4: Open banking API platform, real-time fraud detection
   - Year 3: Optimize and Innovate
     - AI/ML platform, data products, advanced analytics
   - Year 4-5: Transform and Lead
     - Legacy decommissioning, full cloud migration, data mesh evolution
2. BCBS 239 compliance sprint plan:
   - Risk data architecture requirements
   - Risk data aggregation capability design
   - Risk reporting infrastructure
   - Data quality framework for risk data
   - Validation and testing plan
   - Regulatory submission readiness checklist
3. Migration strategy:
   - Application rationalization: 400+ → 200 target
   - Interface rationalization: 2,000+ → event-driven architecture
   - Database migration priorities (what moves to cloud first)
   - Parallel run requirements for critical systems
   - Rollback and contingency planning
4. Resource and budget plan:
   - Year 1 detailed budget: $40M allocation across workstreams
   - Team composition: 50 architects/engineers + vendor partners
   - Skills development plan for existing staff
   - Vendor engagement strategy
5. Risk management:
   - Architecture transformation risks (25+ risks identified)
   - Regulatory timeline risk mitigation
   - Business continuity during transformation
   - Data quality risk during migration
   - Dependency management across workstreams

Include Gantt charts, resource allocation plans, and risk registers.
```
