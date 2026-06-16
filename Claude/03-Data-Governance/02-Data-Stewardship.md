# Data Stewardship
## Chapter 3: Data Governance — DAMA-DMBOK2

### Case Study: UniSystem Student Records Dataset
**Dataset:** UniSystem Student Records Dataset (student demographics, enrollment records, academic transcripts, financial aid data, course catalogs, faculty assignments, research grant data across a university system with 12 campuses and 250,000 students)
**Industry:** Higher Education
**Scenario:** UniSystem is a state university system with 12 campuses serving 250,000 students. Each campus has evolved its own data management practices, resulting in inconsistent student records, duplicate enrollments, financial aid discrepancies, and inability to track students transferring between campuses. A new system-wide data stewardship program is needed to ensure data quality and consistency across all campuses.

---

### Prompt 1: Design University Data Stewardship Model

```
You are a DAMA-DMBOK2 data stewardship expert with higher education experience. Design a comprehensive data stewardship model for UniSystem.

Context:
- UniSystem Student Records Dataset: 250,000 students, 12 campuses, academic and administrative data
- Each campus has its own SIS (Student Information System) — mix of Banner, PeopleSoft, and Workday Student
- 8% duplicate student records across campuses
- Financial aid disbursement errors averaging $2.3M annually due to data inconsistencies
- FERPA compliance requirements for student data protection
- No formal data stewardship roles exist at any campus

Deliverables:
1. Data stewardship organizational model:
   - System-level Chief Data Steward (reporting to System VP)
   - Campus-level Data Stewards (one per campus, senior administrators)
   - Domain Data Stewards for:
     a) Student Academic Records
     b) Financial Aid and Student Accounts
     c) Human Resources and Faculty
     d) Research and Grants
     e) Institutional Research and Reporting
   - Department-level Data Coordinators (operational data quality)
   - Role definitions, authority levels, and time commitments for each role
2. Stewardship governance structure:
   - System Data Governance Council (monthly, strategic decisions)
   - Campus Data Stewardship Committees (bi-weekly, campus-level coordination)
   - Domain Working Groups (weekly, data quality and standards)
   - Interaction model between system, campus, and domain levels
3. Stewardship scope and responsibilities:
   - Data definition and business glossary ownership
   - Data quality rule definition and monitoring
   - Data access authorization and FERPA compliance
   - Cross-campus data standard harmonization
   - Data issue resolution and escalation
4. Stewardship activation plan:
   - Month 1-2: Executive sponsorship, role definition, candidate identification
   - Month 3-4: Steward selection, training, charter signing
   - Month 5-6: First domain priority projects, quick wins
   - Month 7-12: Full operationalization across all campuses
5. Faculty and staff engagement strategy:
   - Addressing resistance ("this isn't my job" mentality)
   - Incentive structures (service recognition, workload credit)
   - Communication plan for each stakeholder group
   - Stewardship as part of shared governance culture

Include charter templates, role descriptions, and stewardship agreement documents.
```

---

### Prompt 2: Implement Cross-Campus Data Standards

```
You are a data standards specialist for higher education. Implement cross-campus data standards through the stewardship program at UniSystem.

Context:
- UniSystem Student Records Dataset: 12 campuses with different SIS platforms and data definitions
- Same data element has different definitions: "enrollment status" has 15 variations across campuses
- Race/ethnicity coding differs from IPEDS requirements on 4 campuses
- GPA calculation methods vary across 3 different formulas
- Transfer credit evaluation is manual and inconsistent

Deliverables:
1. Business glossary development:
   - Enterprise business glossary with 500+ terms covering all student data domains
   - For each term: definition, synonyms, valid values, data source, steward, last reviewed date
   - Cross-walk tables mapping campus-specific terms to enterprise standard terms
   - Glossary governance process (new term requests, definition changes, retirement)
2. Critical data element standardization:
   - Student identifier: universal student ID strategy across 12 campuses
   - Enrollment status: unified definition with valid values
   - Race/ethnicity: IPEDS-compliant coding with crosswalk from legacy codes
   - GPA: standardized calculation formula with exceptions documented
   - Degree/program codes: unified CIP code mapping
   - Address standardization format
3. Data standard implementation per campus:
   - Standard adoption assessment for each campus
   - Gap analysis: current definitions vs. enterprise standards
   - System configuration changes required per SIS platform
   - Data migration/conversion plan for historical records
   - Validation rules to enforce standards going forward
4. Reference data management:
   - Controlled vocabulary governance for all code tables
   - Code table change management process
   - Cross-reference tables between campus-specific and enterprise codes
   - Automated synchronization of reference data across campuses
5. Standards compliance monitoring:
   - Automated data standard compliance checks
   - Monthly compliance scorecard by campus
   - Non-compliance escalation process
   - Annual standards review and update cycle

Include specific data element definitions, crosswalk tables, and compliance report templates.
```

---

### Prompt 3: Build Data Quality Stewardship Workflow

```
You are a data quality stewardship specialist. Build data quality stewardship workflows for UniSystem.

Context:
- UniSystem Student Records Dataset: known quality issues including 8% duplicates, financial aid errors, inconsistent records
- Data stewards are now assigned but have no standardized workflows for quality management
- Need practical, repeatable processes that stewards can execute alongside their primary roles
- Quality issues impact IPEDS reporting, accreditation, and financial aid compliance

Deliverables:
1. Data quality issue management workflow:
   - Issue identification channels (automated monitoring, user reporting, audit findings)
   - Issue logging: standardized template with severity, impact, affected campus(es)
   - Issue triage: classification by type, priority, and complexity
   - Investigation process: root cause analysis methodology
   - Resolution workflow: fix, verify, close
   - Escalation paths: campus steward → domain steward → system governance council
2. Proactive data quality stewardship:
   - Data quality rule library for student records (100+ rules):
     - Validity rules (date formats, code values, required fields)
     - Completeness rules (minimum data requirements by process)
     - Consistency rules (cross-field, cross-system)
     - Uniqueness rules (duplicate detection criteria)
   - Data profiling cadence by domain
   - Data quality scorecard design for stewards
3. Critical quality projects:
   a) Duplicate student resolution:
      - Matching algorithm design (SSN, name, DOB, email combinations)
      - Merge/purge decision rules
      - Golden record selection criteria
      - Steward review and approval workflow
   b) Financial aid data reconciliation:
      - Data validation between FAFSA, institutional records, and disbursements
      - Error pattern analysis and prevention rules
      - Monthly reconciliation process
   c) IPEDS reporting data quality:
      - Pre-submission quality checks
      - Common IPEDS error prevention rules
      - Historical data correction process
4. Stewardship time management:
   - Suggested weekly stewardship activity schedule (4-6 hours/week)
   - Prioritization framework for competing quality issues
   - Delegation guidelines for data coordinators
5. Tools and automation:
   - Stewardship workbench requirements
   - Automated quality monitoring alerts
   - Self-service quality dashboards
   - Quality issue tracking system requirements

Include workflow diagrams, decision trees, and data quality rule specifications.
```

---

### Prompt 4: Manage Data Access and FERPA Compliance

```
You are a FERPA compliance and data access governance specialist. Design a stewardship-driven data access and FERPA compliance program for UniSystem.

Context:
- UniSystem Student Records Dataset: 250,000 student records with FERPA-protected education records
- FERPA violations identified in last audit: 14 incidents of unauthorized access, 6 improper disclosures
- Each campus has its own access control practices; no system-wide access governance
- New analytics initiatives require broader data access while maintaining FERPA compliance
- Solomon Amendment, Clery Act, and state open records laws create additional complexity

Deliverables:
1. FERPA-aligned data access governance:
   - Data classification scheme for education records:
     - Directory information (FERPA-defined, with student opt-out)
     - Protected education records
     - Sensitive/restricted records (disciplinary, disability, counseling)
   - Legitimate educational interest definition and verification process
   - Access authorization workflow: request → steward review → approval → provisioning
   - Annual access review and recertification process
2. Role-based access control (RBAC) design:
   - Standard roles for higher education:
     - Faculty (own students only)
     - Academic advisors (assigned advisees)
     - Financial aid officers (assigned caseload)
     - Registrar staff (full academic record access)
     - Institutional researchers (de-identified aggregate data)
     - Campus administrators (campus-level data)
     - System administrators (system-level data)
   - Data element access matrix by role
   - Cross-campus access policies for system staff
3. Stewardship responsibilities for access management:
   - Data steward as access authorizer (not IT)
   - Exception request handling process
   - Access audit review responsibilities
   - FERPA violation investigation and remediation
4. Analytics access framework:
   - De-identification standards for research and analytics datasets
   - Data use agreement template for researchers
   - Sandbox environment with de-identified data
   - Steward approval process for analytical data access
5. Compliance monitoring and reporting:
   - Automated access logging and monitoring
   - Quarterly FERPA compliance report
   - Annual FERPA compliance audit
   - FERPA training requirements by role
   - Incident response plan for FERPA violations

Include access control matrices, data use agreement templates, and audit checklists.
```

---

### Prompt 5: Measure Stewardship Effectiveness

```
You are a data stewardship measurement expert. Design a comprehensive stewardship effectiveness measurement program for UniSystem.

Context:
- UniSystem Student Records Dataset: stewardship program operational for 9 months
- 60 data stewards appointed across 12 campuses
- Need to demonstrate value to university leadership to sustain funding
- Some stewards are highly engaged; others have not participated since training
- Board of Regents expects annual report on data governance effectiveness

Deliverables:
1. Stewardship activity metrics:
   - Data quality issues identified and resolved per steward
   - Business glossary terms defined and maintained
   - Data standards compliance improvements
   - Access review completion rates
   - Stewardship meeting attendance and participation
   - Time invested in stewardship activities
2. Stewardship outcome metrics:
   - Duplicate record reduction rate (target: 8% → 2%)
   - Financial aid error reduction (target: $2.3M → $500K)
   - FERPA violation reduction (target: 20 → 0)
   - IPEDS reporting accuracy improvement
   - Student satisfaction with data accuracy
   - Time savings from improved data quality
3. Stewardship health assessment:
   - Steward engagement score (activity-based, not self-reported)
   - Stewardship coverage by data domain and campus
   - Stewardship maturity by domain
   - Stewardship sustainability indicators (burnout risk, succession planning)
4. Campus comparison and benchmarking:
   - Campus stewardship performance comparison dashboard
   - Best practice identification and sharing mechanism
   - Peer learning programs between campuses
   - National benchmarking (EDUCAUSE, NACUBO data governance surveys)
5. Reporting and communication:
   - Board of Regents annual data governance report template
   - Campus president quarterly briefing template
   - Steward monthly activity summary
   - Recognition program for outstanding stewardship
   - Annual stewardship conference/workshop plan

Include dashboard designs, report templates, and ROI calculations specific to higher education.
```
