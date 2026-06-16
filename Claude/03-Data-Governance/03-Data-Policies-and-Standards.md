# Data Policies and Standards
## Chapter 3: Data Governance — DAMA-DMBOK2

### Case Study: GovData Census Dataset
**Dataset:** GovData Census Dataset (population demographics, household records, geographic boundaries, economic indicators, housing data, employment statistics across a national census bureau serving 330 million citizens)
**Industry:** Government / Public Sector
**Scenario:** GovData is the national census and statistics bureau responsible for collecting, managing, and disseminating data about 330 million citizens. The bureau's data informs $1.5 trillion in annual federal funding allocations. Inconsistent data policies across 50 regional offices have led to data quality issues affecting congressional apportionment accuracy and federal fund distribution. A unified data policy and standards framework is urgently needed.

---

### Prompt 1: Design Enterprise Data Policy Framework

```
You are a DAMA-DMBOK2 data policy expert specializing in government data management. Design a comprehensive data policy framework for GovData, the national census bureau.

Context:
- GovData Census Dataset: 330 million citizen records, 50 regional offices, household and demographic data
- Federal mandates: Title 13 (Census Act), Paperwork Reduction Act, Evidence-Based Policymaking Act, Federal Data Strategy
- Current state: 50 regional offices each with local policies; 200+ conflicting data handling procedures
- Data informs $1.5 trillion in federal funding allocations — accuracy is mission-critical
- OMB Circular A-130 requires agencies to establish data governance policies

Deliverables:
1. Data policy framework architecture:
   - Policy hierarchy: Federal law → Agency directive → Bureau policy → Standard → Procedure → Guideline
   - Policy inventory covering all DAMA-DMBOK2 knowledge areas
   - Policy lifecycle: drafting, review, public comment, approval, publication, review cycle
   - Policy governance: who creates, approves, enforces, and updates policies
   - Inter-agency policy alignment (OMB, NIST, other statistical agencies)
2. Core data policies (complete policy documents):
   a) Data Collection Policy:
      - Statistical methodology standards
      - Respondent burden minimization
      - Data collection mode standards (online, mail, in-person, phone)
      - Quality assurance for field operations
   b) Data Confidentiality Policy:
      - Title 13 confidentiality requirements
      - Disclosure avoidance methodology
      - Sworn employee/agent provisions
      - Penalty framework for violations
   c) Data Dissemination Policy:
      - Open data requirements (OPEN Government Data Act)
      - Statistical product release standards
      - Pre-release access restrictions
      - Data format and accessibility standards (Section 508)
   d) Data Quality Policy:
      - Information Quality Act compliance
      - Quality dimensions for census data
      - Pre-dissemination review requirements
      - Error correction and revision policy
3. Policy implementation plan:
   - Training program for 50,000+ census workers
   - Policy compliance monitoring system
   - Regional office policy adoption timeline
   - Exception and waiver process
4. Policy effectiveness measurement:
   - Compliance metrics by regional office
   - Policy awareness assessment
   - Policy impact on data quality outcomes
   - Stakeholder satisfaction with policy framework

Include complete policy document text for each core policy, not just outlines.
```

---

### Prompt 2: Develop Data Standards Program

```
You are a data standards specialist for government statistical agencies. Develop a comprehensive data standards program for GovData.

Context:
- GovData Census Dataset: demographic, economic, housing data with strict accuracy requirements
- Standards challenges: race/ethnicity categories evolving (OMB Directive 15 revision), geographic coding inconsistencies, household relationship definitions vary across surveys
- Must align with international standards (UN Statistical Commission, OECD)
- Federal Data Strategy requires standardized data documentation

Deliverables:
1. Data standards governance:
   - Standards development process (proposal, review, pilot, adoption, maintenance)
   - Standards body structure (who participates, voting process, appeals)
   - Standards compliance enforcement mechanisms
   - Standards harmonization with other federal agencies (BLS, BEA, NCHS)
2. Classification standards:
   - Race and ethnicity classification (aligned with OMB Directive 15 revision)
   - Industry classification (NAICS alignment)
   - Occupation classification (SOC alignment)
   - Geographic classification (FIPS, Census geographic hierarchy)
   - Household and family relationship classification
   - Each with: definition, valid values, coding rules, crosswalks from previous versions
3. Data documentation standards:
   - Metadata requirements for every data product
   - Data dictionary standards (element name, definition, format, valid values, source)
   - Statistical methodology documentation requirements
   - Data provenance and lineage documentation
   - Machine-readable metadata formats (JSON-LD, DCAT)
4. Data quality standards:
   - Accuracy standards with acceptable error margins by data product
   - Coverage standards (census vs. sample, response rates)
   - Timeliness standards (release schedules, vintage management)
   - Comparability standards (temporal, geographic, cross-survey)
   - Transparency standards (methodology publication, confidence intervals)
5. Technical standards:
   - Data format standards (CSV, JSON, API specifications)
   - API design standards for data dissemination
   - Data file naming conventions
   - Geographic data standards (shapefiles, GeoJSON)
   - Accessibility standards (508 compliance for data products)

Include detailed classification codebooks and data dictionary templates.
```

---

### Prompt 3: Implement Data Sharing Policies

```
You are a government data sharing policy expert. Implement comprehensive data sharing policies and agreements for GovData.

Context:
- GovData Census Dataset: highly confidential data protected by Title 13 with severe criminal penalties for disclosure
- Sharing needs: inter-agency statistical use, academic research, state/local government planning, public data products
- Current challenges: inconsistent MOUs across agencies, 18-month average for research data access approvals, frustrated stakeholders
- Evidence-Based Policymaking Act requires increased data sharing for evidence building
- Confidentiality breaches would destroy public trust and future census participation

Deliverables:
1. Data sharing policy framework:
   - Sharing tier classification:
     - Tier 1: Public use data (fully anonymized, open access)
     - Tier 2: Restricted use data (de-identified, approved researchers)
     - Tier 3: Confidential data (Title 13 protected, sworn agents only)
     - Tier 4: Administrative records (inter-agency exchange under statute)
   - Sharing principles: legal authority, purpose limitation, minimization, security, accountability
   - Prohibited sharing categories with rationale
2. Data sharing agreement templates:
   a) Inter-agency data sharing agreement (for statistical purposes)
   b) Research data center access agreement (for academic researchers)
   c) State/local government data sharing agreement
   d) International data exchange agreement (UN, OECD)
   - Each agreement covers: purpose, data elements, use restrictions, security requirements, audit rights, termination, penalties
3. Data sharing approval process:
   - Streamlined review workflow (target: 90 days from application to access)
   - Disclosure review board composition and procedures
   - Risk assessment methodology for sharing decisions
   - Appeal process for denied requests
4. Technical data sharing infrastructure:
   - Secure research data center specifications
   - Secure Remote Access system for researchers
   - Output disclosure review process (ensuring research outputs don't reveal confidential data)
   - Public API design for Tier 1 data products
5. Sharing program metrics and oversight:
   - Number and types of sharing agreements
   - Application processing time tracking
   - Sharing compliance monitoring
   - Periodic review of active agreements
   - Annual report to Congress on data sharing activities

Include specific agreement templates with all clauses ready for legal review.
```

---

### Prompt 4: Enforce Policy Compliance

```
You are a data governance compliance enforcement specialist. Design a policy compliance enforcement program for GovData.

Context:
- GovData Census Dataset: strict legal protections (Title 13 — up to 5 years imprisonment for violations)
- Recent internal audit found: 35% of regional offices non-compliant with at least one core data policy, 12 security policy violations, 45 data handling procedure deviations
- 50 regional offices with varying compliance cultures
- Need balanced approach: enforcement without creating fear-based culture that discourages reporting

Deliverables:
1. Compliance monitoring program:
   - Automated compliance monitoring:
     - System access logging and anomaly detection
     - Data handling procedure adherence tracking
     - Policy certification tracking (who has read/acknowledged)
   - Manual compliance reviews:
     - Regional office compliance audits (annual cycle for all 50 offices)
     - Unannounced spot checks (risk-based selection)
     - Self-assessment program with verification
2. Compliance enforcement framework:
   - Severity classification:
     - Level 1 (Critical): Title 13 confidentiality breach — immediate escalation, law enforcement
     - Level 2 (Major): Data quality policy violation affecting published data — corrective action required
     - Level 3 (Moderate): Procedural non-compliance — coaching and remediation plan
     - Level 4 (Minor): Administrative non-compliance — documented warning
   - Investigation procedures by severity level
   - Progressive discipline framework
   - Remediation planning requirements
3. Compliance culture building:
   - "Just culture" approach (distinguish between willful violations and honest mistakes)
   - Compliance incentive program for regional offices
   - Compliance champion network across offices
   - Anonymous reporting mechanism for concerns
4. Corrective action management:
   - Corrective Action Plan (CAP) template
   - CAP tracking and follow-up process
   - Root cause analysis requirements
   - Systemic issue identification and policy updates
5. Compliance reporting:
   - Monthly compliance dashboard for bureau leadership
   - Quarterly compliance report to Department
   - Annual compliance report to Congress
   - Inspector General coordination

Include compliance audit checklists, investigation procedure documents, and CAP templates.
```

---

### Prompt 5: Evolve Policies Through Continuous Improvement

```
You are a data governance policy evolution specialist. Design a continuous improvement process for GovData's data policies and standards.

Context:
- GovData Census Dataset: policy framework has been in place for 2 years
- Emerging challenges: differential privacy for census disclosure avoidance, AI/ML in census operations, real-time data collection via mobile, multi-modal census response
- Stakeholder feedback indicates some policies are outdated or overly burdensome
- Need to balance stability (stakeholders rely on consistent policies) with agility (respond to changing landscape)

Deliverables:
1. Policy review and update lifecycle:
   - Scheduled review cycle: annual for core policies, biennial for standards, quarterly for procedures
   - Trigger-based review: events that force immediate policy review
     - New legislation or executive orders
     - Technology changes (AI adoption, cloud migration)
     - Major incidents or audit findings
     - Stakeholder petitions
   - Review methodology: impact assessment, stakeholder consultation, pilot testing
2. Stakeholder feedback integration:
   - Policy feedback portal for employees and external stakeholders
   - Annual policy survey to regional offices
   - Focus groups with data users and researchers
   - Congressional and OMB feedback channels
   - Feedback analysis and prioritization process
3. Emerging technology policy development:
   a) AI/ML Policy for Census Operations:
      - Acceptable use of AI in data collection, editing, imputation
      - Algorithmic transparency requirements
      - Human oversight requirements
      - Bias assessment for AI-driven census operations
   b) Differential Privacy Policy:
      - Privacy budget allocation methodology
      - Accuracy-privacy trade-off governance
      - Stakeholder communication about noise injection
      - Policy for future disclosure avoidance methods
   c) Real-Time Data Policy:
      - Continuous data collection policy frameworks
      - Real-time quality assurance requirements
      - Immediate release vs. embargo policies
4. Policy harmonization with peer agencies:
   - Federal statistical agency policy harmonization initiative
   - International standards alignment review
   - Cross-agency policy conflict resolution
5. Policy effectiveness measurement:
   - Policy compliance trends over time
   - Policy burden assessment (time/cost of compliance)
   - Policy impact on data quality and operational efficiency
   - Stakeholder satisfaction with policy framework

Include specific draft policies for AI/ML use and differential privacy.
```
