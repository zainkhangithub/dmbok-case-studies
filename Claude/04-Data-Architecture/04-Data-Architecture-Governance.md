# Data Architecture Governance
## Chapter 4: Data Architecture — DAMA-DMBOK2

### Case Study: InsureCorp Policy Management Dataset
**Dataset:** InsureCorp Policy Management Dataset (insurance policies, claims records, underwriting data, actuarial models, agent/broker records, customer profiles, reinsurance treaties across a multi-line insurer with 20 million policyholders)
**Industry:** Insurance
**Scenario:** InsureCorp is a multi-line insurer (auto, home, life, commercial) with 20 million policyholders. The company's data architecture has evolved through 15 years of acquisitions and product launches, creating a fragmented landscape of 200+ applications. An enterprise data architecture initiative was launched, but without proper governance, project teams continue to create shadow data stores and ungoverned integrations. Architecture governance is needed to enforce standards while enabling innovation.

---

### Prompt 1: Establish Architecture Governance Framework

```
You are a DAMA-DMBOK2 data architecture governance expert for insurance. Establish a comprehensive architecture governance framework for InsureCorp.

Context:
- InsureCorp Policy Management Dataset: 20M policyholders, auto/home/life/commercial lines, 200+ applications
- Problems: 45 shadow databases discovered, 300+ ungoverned interfaces, 12 projects bypassed architecture review last quarter
- Architecture team: 8 enterprise architects, 20 solution architects across business lines
- Need governance that's effective but not bureaucratic (current perception: "architecture police")

Deliverables:
1. Architecture governance operating model:
   - Architecture Review Board (ARB):
     - Charter: purpose, scope, authority, membership, escalation
     - Review types: full review, light review, exemption, advisory
     - Decision categories: approve, approve with conditions, defer, reject
     - SLA by review type: full (10 days), light (3 days), advisory (1 day)
   - Architecture governance roles:
     - Chief Architect: authority, responsibilities, decision rights
     - Domain architects (by line of business): responsibilities, review authority
     - Solution architects (project-embedded): compliance responsibilities
   - Architecture governance process:
     - Project intake and architecture impact assessment
     - Architecture review request and documentation
     - Review execution and decision recording
     - Post-implementation compliance verification
     - Non-compliance remediation process
2. Architecture standards management:
   - Technology standards register:
     - Approved technologies (current strategic platforms)
     - Emerging technologies (approved for pilot/innovation)
     - Containment technologies (no new deployments, maintain existing)
     - Prohibited technologies (must migrate away)
   - Architecture pattern library:
     - Approved integration patterns
     - Data storage patterns by use case
     - Security architecture patterns
     - Cloud architecture patterns
   - Standards lifecycle: proposal, evaluation, adoption, review, retirement
3. Compliance and enforcement:
   - Self-service compliance assessment tool
   - Architecture compliance scoring for projects
   - Non-compliance consequences and escalation
   - Technical debt tagging for approved exceptions
   - Shadow IT/data detection and remediation process
4. Architecture decision management:
   - ADR (Architecture Decision Record) process
   - Decision authority matrix
   - Decision impact classification
   - Decision audit trail and traceability
5. Governance effectiveness measurement:
   - Architecture compliance rate by business line
   - Review turnaround time vs. SLA
   - Shadow data store detection rate
   - Technical debt trajectory
   - Project team satisfaction with governance process

Include ARB charter, compliance checklists, and governance process workflow diagrams.
```

---

### Prompt 2: Manage Architecture Standards Compliance

```
You are an architecture compliance specialist for insurance. Design and implement architecture standards compliance management for InsureCorp.

Context:
- InsureCorp Policy Management Dataset: architecture standards published but poorly enforced
- Compliance rate: estimated 55% (45 shadow databases, 300+ ungoverned interfaces are evidence)
- Project teams say standards are hard to find, hard to understand, and too rigid
- Need automated compliance checking where possible, streamlined manual review where not

Deliverables:
1. Architecture standards compliance program:
   - Standards accessibility improvement:
     - Self-service standards portal with search and navigation
     - Standards documented as "patterns" with examples, not just rules
     - Decision trees: "which standard applies to my situation?"
     - FAQ and common compliance questions
   - Compliance assessment process:
     - Automated compliance scanning:
       - Infrastructure-as-code compliance (Terraform/CloudFormation policy checks)
       - Database technology compliance (automated inventory scanning)
       - API standards compliance (OpenAPI linting, security scanning)
       - Data model compliance (naming conventions, normalization rules)
     - Manual compliance assessment:
       - Architecture review checklist by solution type
       - Peer review process for solution architectures
       - Reference architecture conformance assessment
2. Shadow data store remediation:
   - Discovery program:
     - Automated discovery tools (network scanning, database discovery)
     - Self-disclosure amnesty program
     - Department-by-department inventory review
   - Assessment and disposition:
     - Risk assessment for each shadow store
     - Disposition options: adopt (bring into governance), migrate (move to approved platform), retire (decommission)
     - Prioritized remediation plan by risk level
   - Prevention controls:
     - Database provisioning controls (centralized provisioning only)
     - Cloud resource governance (landing zone policies)
     - Vendor procurement controls (IT review for data-related purchases)
3. Interface rationalization:
   - Interface inventory and classification (300+ interfaces)
   - Criticality and risk assessment for each interface
   - Rationalization targets: consolidate, standardize, or retire
   - Migration to approved integration patterns (API, event-driven, managed ETL)
4. Compliance reporting:
   - Monthly compliance dashboard by business line
   - Quarterly compliance report to CIO
   - Non-compliance trend analysis
   - Remediation progress tracking
5. Continuous compliance improvement:
   - Standards feedback loop from project teams
   - Quarterly standards relevance review
   - Emerging technology evaluation and standards updates
   - Industry benchmarking for insurance data architecture standards

Include compliance scanning tool configurations, remediation plan templates, and reporting dashboards.
```

---

### Prompt 3: Govern Architecture Evolution

```
You are a data architecture evolution governance specialist. Design governance for InsureCorp's ongoing architecture evolution.

Context:
- InsureCorp Policy Management Dataset: architecture must evolve to support InsurTech partnerships, usage-based insurance, AI/ML underwriting, and embedded insurance
- Current architecture is being modernized but governance must ensure controlled evolution, not chaos
- Technology landscape changing rapidly: cloud-native, microservices, event-driven, ML platforms
- Competitive pressure: InsurTech startups move in weeks, InsureCorp takes months for architecture changes

Deliverables:
1. Architecture evolution governance:
   - Architecture roadmap governance:
     - Annual architecture strategy review process
     - Quarterly roadmap update cycle
     - Architecture vision validation against business strategy
     - Technology radar maintenance process (assess, trial, adopt, hold)
   - Innovation governance:
     - Architecture sandbox program (controlled experimentation)
     - Innovation-to-production graduation criteria
     - Emerging technology evaluation framework
     - InsurTech partnership architecture requirements
2. Architecture change management:
   - Change classification:
     - Minor changes: configuration, tuning (domain architect approval)
     - Moderate changes: new integrations, component additions (ARB light review)
     - Major changes: new platforms, architectural shifts (ARB full review + CIO approval)
     - Transformational changes: paradigm shifts (board-level decision)
   - Change impact assessment methodology
   - Change scheduling and coordination
   - Change communication to affected teams
3. Technical debt governance:
   - Technical debt identification and quantification:
     - Automated technical debt scanning (code quality, outdated dependencies, deprecated APIs)
     - Manual debt assessment (architectural misalignment, pattern violations)
   - Debt management:
     - Debt registry with business impact scoring
     - Annual debt reduction budget (10-15% of IT budget recommended)
     - Debt reduction prioritization framework
     - Debt prevention mechanisms (architecture reviews, coding standards)
4. Architecture retirement governance:
   - System retirement decision framework
   - Data migration governance for system retirements
   - Retirement timeline and stakeholder communication
   - Post-retirement validation (no orphaned data or broken integrations)
5. Architecture performance management:
   - Architecture fitness functions (automated architecture quality checks)
   - Architecture health metrics (coupling, cohesion, complexity)
   - Architecture cost efficiency tracking
   - Architecture agility measurement (time to implement architectural changes)

Include technology radar templates, change management workflows, and fitness function specifications.
```

---

### Prompt 4: Integrate Architecture Governance with Enterprise Governance

```
You are an enterprise governance integration specialist. Integrate data architecture governance with InsureCorp's broader enterprise governance.

Context:
- InsureCorp Policy Management Dataset: data architecture governance must align with IT governance (COBIT), project governance (PMO), risk governance (ERM), and regulatory governance (NAIC, state DOI)
- Architecture decisions have IT budget, risk, compliance, and strategic implications
- Multiple governance bodies exist; need coordination, not additional silos
- Insurance regulators (NAIC) increasingly focused on technology risk and data management

Deliverables:
1. Governance integration model:
   - Architecture governance ↔ IT governance (COBIT) alignment:
     - Shared decision rights and escalation paths
     - Architecture investment governance aligned with IT portfolio management
     - Architecture standards as input to IT procurement governance
   - Architecture governance ↔ Project governance (PMO) alignment:
     - Architecture gates in project lifecycle
     - Architecture deliverables in project methodology
     - Architecture resource allocation through PMO
   - Architecture governance ↔ Risk governance (ERM) alignment:
     - Architecture risk identification feeding into enterprise risk register
     - Technology risk assessments informed by architecture analysis
     - Architecture resilience requirements from risk appetite
   - Architecture governance ↔ Regulatory governance alignment:
     - NAIC ORSA (Own Risk and Solvency Assessment) data architecture requirements
     - State DOI market conduct examination readiness
     - Model governance for AI/ML in underwriting and claims
2. Unified governance calendar:
   - Coordinated meeting schedules avoiding conflicts
   - Shared reporting cycles
   - Joint governance events (annual strategy sessions)
3. Governance information flow:
   - What information flows between governance bodies
   - Shared governance dashboards and reporting
   - Escalation paths across governance domains
4. Governance efficiency:
   - Eliminating duplicate governance activities
   - Single governance intake for projects
   - Consolidated compliance assessment
   - Streamlined escalation process
5. Governance maturity improvement:
   - Integrated governance maturity assessment
   - Joint improvement initiatives
   - Governance best practice sharing
   - External benchmarking against peer insurers

Include governance interaction diagrams, calendar templates, and integrated reporting frameworks.
```
