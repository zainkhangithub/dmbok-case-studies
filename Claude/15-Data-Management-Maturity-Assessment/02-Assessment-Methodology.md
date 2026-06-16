# Assessment Methodology
## Chapter 15: Data Management Maturity Assessment — DAMA-DMBOK2

### Case Study: BankReady Regulatory Readiness Dataset
**Dataset:** BankReady Regulatory Readiness Dataset (regulatory compliance data from a mid-size bank including BCBS 239 compliance scores, data lineage coverage, critical data element inventories, data quality metrics for regulatory reports, and audit findings across 15 business lines)
**Industry:** Banking / Financial Services
**Scenario:** BankReady National Bank is a $200B-asset regional bank that received an MRA (Matter Requiring Attention) from the OCC regarding data management deficiencies in regulatory reporting. Specifically, the OCC found: (1) inability to demonstrate data lineage from source to regulatory report, (2) lack of critical data element identification and quality monitoring, (3) insufficient data governance over regulatory data, and (4) no formal data management maturity framework. The bank has 12 months to remediate before the MRA escalates to a Consent Order (public enforcement action). The Chief Data Officer must implement a formal maturity assessment methodology, demonstrate current state clearly, and show a credible improvement path — all while maintaining BAU operations and preparing for the next OCC examination.

---

### Prompt 1: Regulatory-Driven Assessment Framework

```
You are a DAMA-DMBOK2 regulatory maturity assessment specialist. Design the assessment methodology for BankReady National Bank's OCC remediation.

Context:
- BankReady Regulatory Readiness Dataset: $200B bank, OCC MRA received, 12-month remediation timeline
- OCC requirements: BCBS 239 alignment (timeliness, accuracy, completeness, adaptability of risk data aggregation)
- Bank structure: 15 business lines, 200 regulatory reports, 5,000 critical data elements identified
- Assessment needs: demonstrate current state, show gap to regulatory expectations, prove improvement path
- Regulatory expectations: clear maturity framework, evidence-based assessment, quantified gaps, funded improvement plan

Deliverables:
1. Regulatory maturity framework:
   - BCBS 239 alignment (14 principles mapped to maturity levels):
     - Principle 1 — Governance: Board and senior management oversight of data management
     - Principle 2 — Data architecture and IT infrastructure: systems support risk data aggregation
     - Principle 3 — Accuracy and integrity: data is accurate, reliable, complete
     - Principle 4 — Completeness: all material risk data captured
     - Principle 5 — Timeliness: data available within required timeframes
     - Principle 6 — Adaptability: systems can produce ad-hoc reports under stress
     - Principles 7-14: report-specific principles for risk reporting
   - Maturity levels (aligned to OCC expectations):
     - Level 1 — Non-compliant: significant gaps, manual processes, no documentation
     - Level 2 — Partially compliant: some controls, inconsistent execution, limited documentation
     - Level 3 — Substantially compliant: controls in place, documented, monitored (OCC minimum)
     - Level 4 — Fully compliant: robust controls, measured, continuously improved
     - Level 5 — Leading practice: automated, predictive, industry-leading
   - Assessment scope:
     - Data governance (enterprise and regulatory data)
     - Data lineage (source-to-report)
     - Critical data elements (identification, quality, monitoring)
     - Data quality (measurement, remediation, reporting)
     - Architecture (systems supporting regulatory reporting)
     - Reporting (accuracy, timeliness, completeness of regulatory submissions)
2. Assessment methodology:
   - Phase 1 — Scoping (Weeks 1-2):
     - Identify all regulatory reports in scope (200 reports, prioritize top 50 by materiality)
     - Map reports to source systems and data flows
     - Identify business line owners and data stewards
     - Establish assessment workstreams and assign assessors
   - Phase 2 — Current state assessment (Weeks 3-8):
     - Governance assessment: policies, roles, committees, escalation procedures
     - Lineage assessment: document data flows for top 50 reports, identify undocumented gaps
     - CDE assessment: inventory critical data elements, verify quality rules exist
     - Quality assessment: current DQ metrics, remediation processes, SLA compliance
     - Architecture assessment: systems supporting regulatory reporting, automation level
   - Phase 3 — Gap analysis (Weeks 9-10):
     - Map current state to BCBS 239 principles and OCC expectations
     - Identify specific gaps per principle, per business line
     - Quantify gaps: number of CDEs without quality rules, reports without lineage, etc.
     - Prioritize gaps by regulatory risk and remediation effort
   - Phase 4 — Remediation planning (Weeks 11-12):
     - Develop remediation roadmap aligned to 12-month OCC timeline
     - Estimate effort and cost per gap
     - Define quick wins (demonstrate progress for interim OCC discussions)
     - Resource plan: staff, consultants, technology investments
3. Evidence collection framework:
   - Documentation evidence:
     - Data governance charter and policies (existence, currency, Board approval)
     - Data quality standards and procedures (documented, specific to regulatory data)
     - Data lineage documentation (technical and business lineage for top 50 reports)
     - Incident management records (data issues identified, triaged, resolved)
   - Technical evidence:
     - Data lineage tools: demonstrate automated lineage from source to report
     - Data quality tools: show profiling results, monitoring dashboards, DQ scores
     - Reconciliation: demonstrate data reconciliation between source and regulatory report
     - Audit trail: show who changed data, when, why (for regulatory submissions)
   - Operational evidence:
     - Stewardship meeting minutes (data governance bodies active and functioning)
     - Issue resolution logs (data issues resolved within SLAs)
     - Training records (staff trained on data management responsibilities)
     - Attestation: business line heads attesting to data accuracy in submissions
4. Assessment scoring for regulators:
   - Scoring criteria (per principle, per business line):
     - Design effectiveness: are controls designed to achieve the objective? (1-5)
     - Operating effectiveness: are controls consistently executed as designed? (1-5)
     - Sustainability: will controls continue without heroic effort? (1-5)
     - Composite score: weighted average (design 30%, operating 40%, sustainability 30%)
   - Evidence quality rating:
     - Strong: automated, consistent, independently verifiable
     - Moderate: documented, generally consistent, some manual elements
     - Weak: informal, inconsistent, dependent on individual knowledge
   - Confidence level:
     - High: strong evidence across multiple sources, validated
     - Medium: moderate evidence, partially validated
     - Low: limited evidence, self-reported, not independently verified
5. OCC examination preparation:
   - Examination-ready documentation package:
     - Maturity assessment report: methodology, findings, gaps, remediation plan
     - Progress tracking: improvement metrics, milestone completion, risk reduction
     - Board reporting: CDO reports to Board on data management (evidence of oversight)
     - Sustainability evidence: this isn't a one-time fix but an ongoing program
   - Mock examination:
     - Conduct internal mock OCC exam 3 months before actual exam
     - Simulate examiner questions: "Show me lineage for Report X", "How do you monitor quality of CDE Y?"
     - Identify weaknesses in preparation, address before actual examination

Include BCBS 239 mapping matrix, assessment questionnaires, scoring rubrics, evidence templates, and examination preparation checklist.
```

---

### Prompt 2: Assessment Execution and Data Lineage

```
You are a DAMA-DMBOK2 data lineage assessment specialist. Execute the data lineage assessment and build the lineage documentation for BankReady's regulatory reports.

Context:
- BankReady Regulatory Readiness Dataset: OCC specifically cited lack of data lineage as deficiency
- Scope: 200 regulatory reports, top 50 prioritized, ~5,000 critical data elements
- Current state: lineage exists informally (tribal knowledge), no automated tool, documented for only 10 reports
- Target: complete documented lineage (source-to-report) for top 50 reports within 6 months
- Systems: 30+ source systems (core banking, trading, risk, treasury, GL), 5 data warehouses, 10 reporting tools

Deliverables:
1. Lineage assessment methodology:
   - Lineage dimensions:
     - Business lineage: business definitions and transformations (what happens to data conceptually)
     - Technical lineage: system-to-system data flow with transformations (how data physically moves)
     - Operational lineage: who runs the process, when, what controls exist (governance perspective)
   - Assessment approach per report:
     - Start from regulatory report (output)
     - Trace backward: report → reporting tool → data warehouse → ETL → source systems
     - Document at each hop: transformation rules, aggregations, filters, timing
     - Identify gaps: where lineage is unclear, undocumented, or broken
   - Prioritization:
     - Tier 1 (20 reports): highest regulatory risk (call reports, liquidity, capital)
     - Tier 2 (15 reports): high risk (stress testing, market risk, credit risk)
     - Tier 3 (15 reports): moderate risk (AML/BSA, consumer compliance)
2. Lineage documentation for priority reports:
   - For each of top 50 reports, document:
     - Report metadata: name, regulation, frequency, submission deadline, owner, reviewer
     - Critical data elements: which CDEs flow into this report?
     - Source systems: where do the CDEs originate?
     - Data flow: source → staging → warehouse → mart → report (each hop documented)
     - Transformations: business rules applied at each stage (aggregation, calculation, filtering)
     - Controls: reconciliation points, validation checks, approval gates
     - Timing: when does each stage run? SLA for each step?
   - Documentation format:
     - Visual: data flow diagrams (Visio/draw.io format)
     - Tabular: lineage registry (CDE → source → transformations → report)
     - Narrative: business description of end-to-end flow for non-technical stakeholders
3. Gap identification in lineage:
   - Common gaps found:
     - Undocumented transformations: Excel-based calculations between warehouse and report (no audit trail)
     - Manual adjustments: "topside adjustments" with no documented business rule
     - Cross-system reconciliation gaps: data doesn't reconcile between source and report
     - Timing issues: source data updated after report already submitted
     - Ownership gaps: no one accountable for data quality at intermediate points
   - Impact assessment per gap:
     - Regulatory risk: could this gap cause inaccurate regulatory reporting?
     - Frequency: how often does data flow through this gap?
     - Detectability: would errors at this gap be caught downstream?
4. Lineage technology recommendations:
   - Tool evaluation:
     - Automated lineage scanners: Informatica EDC, Collibra Lineage, Alation, Ataccama
     - Evaluation criteria: source connectivity, transformation parsing, visualization, API integration
     - POC scope: test top tool on 5 representative reports
   - Implementation approach:
     - Phase 1: automated scanning of database-to-database ETL lineage
     - Phase 2: manual documentation of Excel and manual process lineage
     - Phase 3: integration with data catalog for self-service lineage queries
     - Phase 4: real-time lineage monitoring (detect lineage breaks)
5. Lineage governance going forward:
   - Lineage maintenance process:
     - Any change to report logic or data flow requires lineage update
     - Change management: lineage impact assessment for system changes
     - Validation: quarterly reconciliation of documented lineage vs actual data flows
   - Lineage quality metrics:
     - Coverage: % of CDEs with documented source-to-report lineage
     - Accuracy: % of documented lineage validated against actual system behavior
     - Currency: % of lineage documentation updated within last 6 months

Include lineage documentation templates, gap analysis findings, tool evaluation matrix, and lineage governance procedures.
```

---

### Prompt 3: Critical Data Element Assessment

```
You are a DAMA-DMBOK2 critical data element specialist. Conduct the CDE identification and quality assessment for BankReady's regulatory data.

Context:
- BankReady Regulatory Readiness Dataset: OCC cited inadequate CDE identification and quality monitoring
- Current state: informal CDE list (2,000 elements), no quality rules for 80%, no automated monitoring
- Target: formal CDE inventory (complete), quality rules for 100% of CDEs, automated monitoring for top tier
- Regulatory expectation: bank must know which data elements are critical to regulatory reporting and actively manage their quality

Deliverables:
1. CDE identification methodology:
   - Criticality criteria:
     - Regulatory impact: element used in regulatory submission? (highest criticality)
     - Financial materiality: error in this element causes material financial misstatement?
     - Decision impact: used in critical business decisions (risk limits, capital allocation)?
     - Customer impact: error causes customer harm (wrong rate, incorrect balance)?
   - Criticality tiering:
     - Tier 1 (Critical): used in multiple regulatory reports, material financial impact, no tolerance for error
     - Tier 2 (Important): used in regulatory reports, moderate impact, low error tolerance
     - Tier 3 (Standard): used in business processes, manageable impact, standard quality requirements
   - Identification process:
     - Top-down: start from regulatory reports, identify all input data elements
     - Bottom-up: survey business lines for their critical data elements
     - Reconcile: merge top-down and bottom-up, eliminate duplicates, resolve conflicts
     - Validate: business line heads approve CDE classification for their domain
2. CDE inventory creation:
   - CDE attributes to document:
     - Identity: element name, business definition, synonyms, business glossary reference
     - Location: source system(s), database, table, column, technical data type
     - Ownership: data owner (business), data steward, technical owner
     - Lineage: source of truth, downstream consumption (which reports use this CDE)
     - Quality: quality rules, current quality score, SLA, monitoring frequency
     - Classification: criticality tier, regulatory relevance, sensitivity (PII, confidential)
   - Expected inventory size:
     - Tier 1: ~500 CDEs (used directly in regulatory reports)
     - Tier 2: ~1,500 CDEs (supporting regulatory processes)
     - Tier 3: ~3,000 CDEs (important business data)
     - Total: ~5,000 CDEs (manageable with proper tooling)
3. CDE quality rule definition:
   - Quality dimensions for each CDE:
     - Completeness: what % of records must have this element populated? (threshold)
     - Accuracy: does the value match reality? (validation rules, cross-reference checks)
     - Timeliness: how current must the data be? (max age threshold)
     - Uniqueness: for identifiers, are there duplicates? (uniqueness rule)
     - Validity: does the value conform to expected format, range, domain? (validation rules)
     - Consistency: does the value agree across systems? (cross-system reconciliation)
   - Rule documentation template:
     - Rule ID, CDE name, quality dimension, rule description, threshold, measurement frequency
     - Example: "CDE-001 | Customer_ID | Uniqueness | No duplicate Customer_IDs within active customer table | 100% unique | Daily"
   - Rule sourcing:
     - Business rules: from business SMEs (what constitutes correct data)
     - Regulatory rules: from regulation text (what regulators expect)
     - Historical rules: from past data issues (prevent recurrence)
4. Automated quality monitoring:
   - Monitoring architecture:
     - Data quality platform: Ataccama / Informatica DQ / Great Expectations
     - Schedule: Tier 1 CDEs monitored daily, Tier 2 weekly, Tier 3 monthly
     - Execution: quality rules executed against source systems and downstream stores
     - Results: DQ scores stored, trended, alerted on threshold breach
   - Alert and remediation:
     - Green: score meets or exceeds threshold (no action)
     - Yellow: score approaching threshold (warning to steward)
     - Red: score below threshold (alert to steward + escalation if regulatory CDE)
     - Remediation workflow: issue created, assigned, root cause analyzed, fixed, verified
   - Reporting:
     - CDE quality scorecard: executive view of quality across all CDEs
     - Trend analysis: quality improving or degrading over time?
     - Regulatory report readiness: are all CDEs for Report X meeting quality SLAs?
5. OCC evidence package for CDE management:
   - Demonstrate to examiners:
     - Complete CDE inventory with business definitions and ownership
     - Quality rules for all Tier 1 CDEs with evidence of monitoring
     - Issue management: CDEs with quality issues have documented remediation plans
     - Governance: CDEs reviewed and approved by data governance committee
     - Sustainability: this is ongoing, not a one-time exercise (scheduled reviews, continuous monitoring)

Include CDE inventory template, quality rule library, monitoring dashboard design, and OCC evidence package structure.
```

---

### Prompt 4: Maturity Improvement Implementation

```
You are a DAMA-DMBOK2 maturity improvement implementation specialist. Execute the improvement plan to address BankReady's OCC MRA findings within 12 months.

Context:
- BankReady Regulatory Readiness Dataset: assessment complete, gaps identified, 12-month MRA remediation timeline
- Key gaps: data lineage (40% documented), CDE quality monitoring (20% automated), governance (policies exist but inconsistent execution)
- Budget: $25M approved for remediation
- Team: CDO office (15 people), 5 external consultants, business line cooperation required
- OCC timeline: interim progress review at 6 months, final examination at 12 months

Deliverables:
1. 12-month implementation roadmap:
   - Months 1-3 (Foundation + Quick Wins):
     - Governance: establish enterprise data governance council, appoint stewards for all 15 business lines
     - Lineage: complete lineage documentation for top 20 reports (Tier 1)
     - CDE: finalize Tier 1 CDE inventory (500 elements), begin quality rule definition
     - Technology: procure and deploy data lineage tool (Informatica EDC) and DQ platform
     - Quick win: automated DQ monitoring for top 50 CDEs (show OCC immediate progress)
   - Months 4-6 (Build + Demonstrate):
     - Lineage: complete lineage for reports 21-50, begin automated lineage scanning
     - CDE: quality rules defined for all 500 Tier 1 CDEs, automated monitoring operational
     - Governance: all policies reviewed and updated, stewardship meetings operational
     - Prepare for OCC interim review: evidence package, progress metrics, remaining plan
   - Months 7-9 (Expand + Mature):
     - Lineage: automated lineage for 80% of database-to-database flows
     - CDE: extend to Tier 2 CDEs (1,500 elements with quality rules)
     - Governance: quarterly data quality reporting to Board, issue escalation working
     - Process: change management includes data lineage impact assessment
   - Months 10-12 (Sustain + Prepare):
     - Lineage: manual lineage documented for remaining gaps (Excel processes, manual adjustments)
     - CDE: all tiers monitored, quality trends positive, remediation processes proven
     - Examination prep: mock exam, evidence compilation, stakeholder preparation
     - Sustainability: demonstrate ongoing operating model, not just project remediation
2. Governance implementation:
   - Enterprise Data Governance Council:
     - Members: CDO (chair), 15 business line data officers, CRO representative, compliance representative
     - Cadence: monthly meetings (minimum)
     - Decisions: data policy approval, CDE classification disputes, quality issue escalation
     - Evidence: minutes, attendance records, decision logs (for OCC examination)
   - Data stewardship network:
     - 45 stewards (3 per business line): business data steward, technical steward, quality steward
     - Responsibilities: CDE oversight, quality issue triage, lineage validation, change impact assessment
     - Operating rhythm: weekly steward huddles, monthly cross-BL steward forum
   - Policy framework:
     - 10 core data policies: governance, quality, security, lineage, CDE management, etc.
     - Standards: detailed standards under each policy (e.g., DQ measurement standards)
     - Procedures: step-by-step procedures for common activities (DQ issue remediation, lineage update)
3. Technology implementation:
   - Data lineage platform (Informatica EDC):
     - Phase 1 (Months 1-2): deploy, connect to top 10 source systems and data warehouses
     - Phase 2 (Months 3-4): automated scanning, parse ETL jobs, build initial lineage graph
     - Phase 3 (Months 5-6): manual lineage addition for gaps, business lineage layer
     - Phase 4 (Months 7-12): operationalize — integrate with change management, real-time monitoring
   - Data quality platform:
     - Phase 1 (Months 1-2): deploy, define rules for top 50 CDEs
     - Phase 2 (Months 3-4): expand to 500 Tier 1 CDEs, dashboards operational
     - Phase 3 (Months 5-8): automated remediation workflows, trend analysis
     - Phase 4 (Months 9-12): extend to Tier 2, predictive quality alerts
4. Measurement and reporting:
   - Progress metrics (tracked weekly):
     - Lineage coverage: % of top 50 reports with complete source-to-report lineage
     - CDE monitoring: % of Tier 1 CDEs with automated quality monitoring
     - Quality scores: average DQ score across monitored CDEs (target: >95%)
     - Governance adoption: stewardship meeting cadence adherence, issue resolution time
     - Incident reduction: regulatory data issues per month (trending down)
   - Board reporting:
     - Monthly CDO report to Board (1-page executive summary)
     - Quarterly detailed progress report (metrics, risks, budget, timeline)
     - Evidence of Board oversight for OCC (Board minutes referencing data management)
5. Sustainability beyond remediation:
   - Operating model:
     - Ongoing governance: not project-based but embedded in BAU operations
     - Continuous monitoring: automated DQ and lineage monitoring running perpetually
     - Periodic assessment: annual maturity reassessment to track ongoing improvement
   - Cultural change:
     - Business line accountability: BL heads own their data quality (in performance objectives)
     - Data management as career: career paths for data professionals in the bank
     - Training: annual data management training for all staff handling regulatory data

Include project plan (MS Project format), RACI matrix, technology deployment plan, and OCC evidence package template.
```

---

### Prompt 5: Capability Assessment and Benchmarking

```
You are a DAMA-DMBOK2 capability assessment specialist. Design the capability assessment framework and benchmarking program for BankReady's ongoing maturity management.

Context:
- BankReady Regulatory Readiness Dataset: MRA remediation in progress, need sustainable ongoing assessment capability
- Objective: move from one-time remediation to continuous capability management
- Benchmarking: OCC expects the bank to understand how it compares to peers and what "good" looks like
- Ongoing assessment: annual formal assessment + continuous monitoring indicators

Deliverables:
1. Capability assessment framework:
   - Capability definition:
     - Each DAMA knowledge area decomposed into specific capabilities
     - Example: Data Governance → (policy management, stewardship, issue management, compliance monitoring, decision-making)
     - Example: Data Quality → (profiling, rule definition, monitoring, remediation, root cause analysis, reporting)
     - Total: ~70 capabilities across 11 knowledge areas
   - Assessment for each capability:
     - Capability maturity: Level 1-5 (using defined rubric)
     - Capability importance: how critical is this capability to the bank's regulatory obligations?
     - Capability gap: maturity level vs target level (gap = required improvement)
     - Capability trend: improving, stable, or degrading?
   - Target setting:
     - Regulatory minimum: Level 3 for all capabilities related to regulatory reporting
     - Risk-based target: higher targets for capabilities protecting against major risks
     - Aspirational target: Level 4-5 for capabilities that provide competitive advantage
2. Peer benchmarking methodology:
   - Benchmark data sources:
     - OCC examination findings (published MRAs and consent orders for peer banks)
     - Industry surveys (ABA Data Management Survey, EDM Council DCAM benchmarks)
     - Peer bank CDO network (informal benchmarking conversations, anonymized sharing)
     - Vendor benchmarks (tool vendors share anonymized maturity data from clients)
   - Peer group definition:
     - Asset size peers: banks $100B-$300B in assets (similar complexity)
     - Regulatory peers: banks under same regulatory framework (OCC-supervised national banks)
     - Geographic peers: banks operating in similar markets
   - Benchmark metrics:
     - Maturity level by knowledge area vs peer median
     - Investment (data management spend as % of revenue) vs peer median
     - Staffing (data management FTEs per $B in assets) vs peer median
     - Technology (tool coverage, automation level) vs peer median
     - Outcomes (data incidents, regulatory findings, customer complaints) vs peer median
3. Annual assessment process:
   - Assessment preparation (1 month):
     - Update assessment criteria based on regulatory changes
     - Collect evidence from continuous monitoring (pre-populate scores where possible)
     - Identify assessment team and schedule
   - Assessment execution (2 months):
     - Full assessment of all 15 business lines across all knowledge areas
     - Evidence-based scoring with documentation
     - Calibration across assessors for consistency
   - Analysis and reporting (1 month):
     - Gap analysis: current state vs target state by capability
     - Trend analysis: year-over-year improvement (or regression)
     - Benchmark comparison: vs peer banks where data available
     - Recommendations: prioritized improvement actions for next year
4. Assessment governance:
   - Assessment independence:
     - Internal audit oversight of assessment methodology and execution
     - External validation: independent firm reviews assessment annually (for OCC credibility)
     - Assessor qualifications: trained, experienced, calibrated (no self-assessment of own area)
   - Quality assurance:
     - Inter-rater reliability: 10% of assessments done by 2 independent assessors
     - Evidence quality threshold: minimum evidence standard for each maturity level
     - Outlier review: any score significantly different from continuous indicators requires investigation
5. Reporting and action planning:
   - Annual maturity report:
     - Executive summary: overall maturity score, key improvements, remaining gaps
     - Detail section: per-knowledge-area, per-business-line breakdown
     - Benchmark section: peer comparison, industry positioning
     - Roadmap section: prioritized improvement plan for next year
   - Board reporting:
     - Annual Board presentation on data management maturity
     - Year-over-year trend (show continuous improvement)
     - Investment justification: link investment to maturity improvement to risk reduction
   - Regulatory reporting:
     - Include maturity assessment results in regulatory examination packages
     - Demonstrate improvement trend, sustained governance, ongoing investment
     - Address any remaining gaps with credible remediation timeline

Include capability taxonomy, benchmarking methodology, annual assessment calendar, and Board reporting template.
```
