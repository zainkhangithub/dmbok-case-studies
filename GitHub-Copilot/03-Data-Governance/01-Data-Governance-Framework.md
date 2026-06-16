# Data Governance Framework
## Chapter 3: Data Governance — DAMA-DMBOK2

### Case Study: PharmaCo Clinical Trials Dataset
**Dataset:** PharmaCo Clinical Trials Dataset (trial protocols, patient enrollment data, adverse event reports, lab results, regulatory submissions, site performance metrics across 200+ active clinical trials in 40 countries)
**Industry:** Pharmaceutical / Life Sciences
**Scenario:** PharmaCo is a global pharmaceutical company running 200+ clinical trials across 40 countries. Data governance gaps have led to FDA warning letters, delayed drug approvals due to data integrity issues, and $50M in remediation costs. The company needs a comprehensive data governance framework that ensures data integrity across the drug development lifecycle while enabling faster time-to-market.

---

### Prompt 1: Design Enterprise Data Governance Framework

```
You are a DAMA-DMBOK2 data governance expert specializing in pharmaceutical and life sciences. Design a comprehensive enterprise data governance framework for PharmaCo.

Context:
- PharmaCo Clinical Trials Dataset: 200+ active trials, 40 countries, 150,000+ enrolled patients
- Data types: clinical data (EDC), lab data (LIMS), safety data (pharmacovigilance), regulatory submissions (eCTD), manufacturing data (MES)
- Recent FDA warning letter citing data integrity failures in 3 clinical trials
- 21 CFR Part 11 compliance gaps identified in electronic records
- Current state: siloed governance by therapeutic area, no enterprise-level framework

Deliverables:
1. Enterprise data governance framework design:
   - Vision, mission, and objectives aligned with PharmaCo's drug development strategy
   - Governance scope: all data across drug discovery, development, manufacturing, and commercialization
   - Framework components:
     a) Organizational structure (governance bodies, roles, reporting lines)
     b) Policy framework (data policies, standards, procedures, guidelines)
     c) Process framework (data management processes mapped to DAMA wheel)
     d) Technology framework (governance tools, metadata management, data quality)
     e) Metrics framework (KPIs, scorecards, maturity assessment)
2. Governance operating model:
   - Three-tier governance structure:
     - Tier 1: Enterprise Data Governance Council (strategic direction)
     - Tier 2: Data Domain Governance Boards (domain-level decisions)
     - Tier 3: Data Stewardship Working Groups (operational execution)
   - Charter templates for each governance body
   - Meeting cadence, agenda templates, decision rights
3. Data governance policies (10-15 policies):
   - Data ownership and accountability policy
   - Data quality management policy
   - Data classification and handling policy
   - Data retention and disposition policy
   - Data access and sharing policy
   - Regulatory data integrity policy (21 CFR Part 11)
   - Each policy with: purpose, scope, policy statements, roles, enforcement, exceptions
4. Regulatory alignment:
   - FDA data integrity guidance alignment matrix
   - EMA data governance expectations mapping
   - ICH E6(R2) GCP data governance requirements
   - 21 CFR Part 11 compliance framework
5. Implementation roadmap:
   - Phase 1 (Q1-Q2): Framework foundation, critical policies, governance bodies
   - Phase 2 (Q3-Q4): Domain governance activation, tool implementation
   - Phase 3 (Year 2): Full operationalization, maturity advancement
   - Quick wins for the first 90 days

Include governance framework diagrams and organizational structure charts.
```

---

### Prompt 2: Establish Data Stewardship Program

```
You are a DAMA-DMBOK2 data stewardship expert. Establish a comprehensive data stewardship program for PharmaCo.

Context:
- PharmaCo Clinical Trials Dataset: complex data landscape across R&D, manufacturing, and commercial
- No formal data stewardship roles exist; data management is "everyone's and no one's" responsibility
- Key data domains: clinical data, safety data, regulatory data, manufacturing data, commercial/market data, reference data
- 15,000 employees globally; need to embed stewardship without creating bureaucracy

Deliverables:
1. Data stewardship model design:
   - Stewardship role hierarchy:
     - Executive Data Sponsor (VP+): strategic accountability
     - Data Domain Owner (Director): domain-level authority and decisions
     - Data Steward (Manager/SME): day-to-day data quality and standards
     - Data Custodian (IT): technical data management and security
   - Role descriptions with specific responsibilities, authority, and time commitment
   - Qualification criteria and selection process for each role
2. Domain stewardship activation:
   - Clinical Data Domain: stewardship structure, key data elements, quality expectations
   - Safety Data Domain: pharmacovigilance data stewardship requirements
   - Regulatory Data Domain: submission data integrity stewardship
   - Manufacturing Data Domain: batch record and quality data stewardship
   - Reference Data Domain: code lists, terminologies, controlled vocabularies
3. Stewardship processes and workflows:
   - Data issue identification, logging, and resolution workflow
   - Data standard definition and enforcement process
   - Data change management process (new data elements, retired elements)
   - Cross-domain data conflict resolution process
   - Stewardship activity tracking and reporting
4. Stewardship enablement:
   - Training curriculum for each stewardship role
   - Stewardship community of practice design
   - Stewardship tools and technology requirements
   - Knowledge base and collaboration platform
5. Stewardship performance management:
   - KPIs for stewardship effectiveness
   - Stewardship balanced scorecard
   - Recognition and incentive program
   - Annual stewardship maturity assessment

Include stewardship charter templates and role description documents.
```

---

### Prompt 3: Create Data Policies and Standards

```
You are a data governance policy specialist for the pharmaceutical industry. Create a comprehensive data policies and standards library for PharmaCo.

Context:
- PharmaCo Clinical Trials Dataset: regulated data subject to FDA, EMA, PMDA, and other regulatory authorities
- No centralized data policy framework; policies are department-level and inconsistent
- FDA warning letter specifically cited lack of documented data integrity procedures
- Need policies that satisfy regulatory requirements while enabling operational efficiency

Deliverables:
1. Data policy hierarchy and framework:
   - Level 1: Enterprise Data Governance Charter (board-approved)
   - Level 2: Data Policies (executive-approved, mandatory)
   - Level 3: Data Standards (governance council-approved, mandatory)
   - Level 4: Data Procedures (domain-level, operational)
   - Level 5: Data Guidelines (recommended best practices)
   - Policy lifecycle management process (creation, review, approval, publication, retirement)
2. Core data policies (complete policy documents):
   a) Data Integrity Policy:
      - ALCOA+ principles (Attributable, Legible, Contemporaneous, Original, Accurate + Complete, Consistent, Enduring, Available)
      - Electronic record requirements (21 CFR Part 11)
      - Audit trail requirements
      - Data correction and amendment procedures
   b) Data Classification Policy:
      - Classification scheme: Public, Internal, Confidential, Restricted
      - Handling requirements by classification level
      - Regulatory data classification overlays
   c) Data Quality Policy:
      - Quality dimensions and standards by data domain
      - Quality measurement and reporting requirements
      - Quality issue escalation and remediation
3. Data standards library:
   - Naming conventions for data elements
   - Data format standards (dates, codes, identifiers)
   - Clinical data standards (CDISC SDTM, ADaM)
   - Controlled terminology management standard
   - Metadata documentation standard
4. Regulatory-specific standards:
   - FDA data integrity compliance standard
   - EMA data governance expectations standard
   - ICH E6(R2) data management standard
   - Computer system validation data requirements
5. Standards governance:
   - Standards development process
   - Standards compliance monitoring
   - Waiver and exception process
   - Standards review and update cycle

Provide complete policy documents with all sections filled in, not templates.
```

---

### Prompt 4: Design Data Governance Organization

```
You are a DAMA-DMBOK2 organizational design expert. Design the data governance organizational structure for PharmaCo.

Context:
- PharmaCo Clinical Trials Dataset: enterprise-wide data governance needed across R&D, Manufacturing, Commercial, and Corporate functions
- Company structure: 4 therapeutic areas, 3 geographic regions, matrix organization
- Existing roles: CIO, VP of IT for each division, no CDO or data governance office
- Budget approved for data governance organization build-out
- 15,000 employees; data governance must serve all divisions without being seen as bureaucratic overhead

Deliverables:
1. Organizational design options analysis:
   - Option A: Centralized model — enterprise data governance office with full authority
   - Option B: Federated model — divisional governance with enterprise coordination
   - Option C: Hybrid model — centralized standards/policies with federated execution
   - For each: pros, cons, resource requirements, risk profile, cultural fit assessment
   - Recommendation with detailed justification
2. Governance organization structure (recommended model):
   - Chief Data Officer role: scope, authority, reporting line, mandate
   - Enterprise Data Governance Office: team composition, roles, headcount plan
   - Division/Therapeutic Area data governance leads
   - Regional data governance coordinators
   - Org chart with reporting lines and interaction model
3. Governance bodies design:
   - Executive Data Governance Council:
     - Composition, charter, decision authority, meeting cadence
     - Relationship to existing governance (IT governance, compliance committee)
   - Data Domain Governance Boards (one per domain):
     - Composition, charter, scope, decision authority
   - Data Quality Working Groups
   - Data Architecture Review Board
4. Interaction and coordination model:
   - How governance bodies interact with each other
   - How governance connects with project/program management
   - How governance integrates with regulatory affairs
   - Escalation paths and conflict resolution
5. Staffing and capability build:
   - Recruitment plan: 15-20 governance roles over 18 months
   - Job descriptions for all roles
   - Internal mobility and development paths
   - External recruitment strategy for specialized roles
   - Budget and cost justification

Include organizational charts, RACI matrices, and governance body interaction diagrams.
```

---

### Prompt 5: Define Data Governance Metrics and Maturity

```
You are a data governance measurement expert aligned with DAMA-DMBOK2. Design a metrics and maturity assessment framework for PharmaCo's data governance program.

Context:
- PharmaCo Clinical Trials Dataset: governance program in place for 12 months
- Board expects quarterly reporting on governance effectiveness
- FDA requires demonstrable data integrity improvements
- Need to show progression from ad hoc to managed data governance
- Peer pharmaceutical companies are at maturity level 2-3; PharmaCo estimated at level 1

Deliverables:
1. Data governance metrics framework:
   - Leading indicators (predict future governance health):
     - Policy awareness and training completion rates
     - Stewardship role fill rate and activity levels
     - Governance meeting attendance and decision throughput
     - Data issue submission rates (more = better awareness)
   - Lagging indicators (measure governance outcomes):
     - Data quality scores by domain
     - Regulatory finding reduction rate
     - Time-to-resolution for data issues
     - Business value delivered through governed data
   - Each metric: definition, formula, data source, target, owner, frequency
2. Data governance balanced scorecard:
   - Stakeholder perspective: regulatory compliance, business satisfaction
   - Process perspective: governance process efficiency, policy compliance
   - Capability perspective: stewardship maturity, tool utilization
   - Innovation perspective: new governance capabilities, automation
3. Maturity assessment model:
   - 5-level maturity model customized for pharmaceutical data governance
   - Level 1: Initial/Ad Hoc — characteristics, indicators
   - Level 2: Repeatable — characteristics, indicators
   - Level 3: Defined — characteristics, indicators
   - Level 4: Managed — characteristics, indicators
   - Level 5: Optimized — characteristics, indicators
   - Assessment questionnaire (50+ questions across all governance dimensions)
   - Scoring methodology and calibration guidelines
4. Assessment execution plan:
   - Self-assessment process for each division
   - Independent assessment methodology
   - Peer benchmarking approach (against other pharma companies)
   - Results communication and action planning
5. Maturity improvement roadmap:
   - Gap analysis: current state (Level 1) to target state (Level 3 in 2 years)
   - Prioritized improvement initiatives by governance dimension
   - Quick wins for each governance area
   - Investment required for each maturity level advancement
   - Risk factors and dependencies

Include assessment questionnaires, scoring templates, and dashboard mockup descriptions.
```
