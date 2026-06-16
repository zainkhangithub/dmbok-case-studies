# Data Quality Assessment
## Chapter 13: Data Quality — DAMA-DMBOK2

### Case Study: SupplyNet Vendor Records Dataset
**Dataset:** SupplyNet Vendor Records Dataset (45,000 vendor records across procurement, accounts payable, quality management, and compliance systems for a global aerospace and defense manufacturer)
**Industry:** Aerospace & Defense Manufacturing
**Scenario:** SupplyNet Aerospace is a $30B global defense contractor with 45,000 vendors across 80 countries supplying 500,000+ parts for military and commercial aircraft. A recent DoD audit found that 18% of vendor records contained inaccurate CAGE codes (Commercial and Government Entity), 12% had expired certifications (AS9100, NADCAP, ITAR), and 8% were duplicate records leading to split purchase orders and lost volume discounts. The quality issues contributed to a $120M cost overrun on a major fighter jet program due to parts sourced from unverified vendors. The VP of Supply Chain has mandated a data quality assessment to establish baseline metrics and a remediation roadmap before the next DoD compliance review in 9 months.

---

### Prompt 1: Vendor Data Quality Assessment Planning

```
You are a DAMA-DMBOK2 data quality assessor for aerospace supply chain. Plan a comprehensive vendor data quality assessment for SupplyNet Aerospace.

Context:
- SupplyNet Vendor Records Dataset: 45,000 vendors, 80 countries, 500,000+ parts
- Systems: SAP SRM (procurement), SAP FI/AP (accounts payable), TrackWise (quality management), RSA Archer (compliance/risk)
- Known issues: 18% inaccurate CAGE codes, 12% expired certifications, 8% duplicates
- Regulatory: DFARS (Defense Federal Acquisition Regulation Supplement), ITAR (International Traffic in Arms Regulations), CMMC (Cybersecurity Maturity Model Certification)
- Assessment timeline: 8 weeks, team of 4 DQ analysts + 2 procurement SMEs
- Assessment output: baseline DQ scorecard, root cause analysis, remediation roadmap for DoD audit readiness

Deliverables:
1. Assessment scope and Critical Data Elements:
   - Vendor identity CDEs:
     - CAGE code (Commercial and Government Entity), DUNS number, legal name, trade name
     - Tax ID (EIN/TIN), country of incorporation, SAM.gov registration status
     - Parent company, ultimate parent company, ownership structure
   - Vendor contact CDEs:
     - Primary contact name, title, email, phone
     - Remittance address, shipping address, physical location
     - Emergency contact for critical/sole-source vendors
   - Vendor qualification CDEs:
     - AS9100 certification status and expiry date
     - NADCAP accreditation (special processes: welding, heat treating, NDT)
     - ITAR registration status and expiry
     - CMMC level and assessment date
     - ISO 9001/14001/45001 certifications
     - Small business classification (SDB, WOSB, HUBZone, SDVOSB, 8(a))
   - Vendor performance CDEs:
     - On-time delivery rate, quality rejection rate, lead time accuracy
     - Corrective action status (SCAR/CAPA open, closed, overdue)
     - Financial health indicators (D&B rating, payment terms compliance)
   - Vendor commercial CDEs:
     - Contract numbers, pricing agreements, volume commitments
     - Payment terms, banking details, currency
     - Insurance certificates and expiry dates
2. Assessment methodology for defense supply chain:
   - Data profiling approach:
     - Automated profiling: SAP data extraction + Python profiling (pandas, ydata-profiling)
     - Validation against authoritative sources:
       - CAGE codes: validate against DLA (Defense Logistics Agency) CAGE database
       - DUNS: validate against D&B database
       - SAM.gov: validate active registration and exclusion list check
       - ITAR: validate against DDTC registration database
       - Certifications: validate against certification body databases
     - Cross-system comparison: SAP SRM vs SAP FI vs TrackWise vs RSA Archer
   - Manual verification sampling:
     - Stratified random sample: 500 vendors (proportional by criticality tier, country, commodity)
     - Manual verification: call/email vendors to confirm accuracy of key data elements
     - Use manual verification results to estimate population-level accuracy
   - Assessment dimensions:
     - Accuracy: data matches authoritative external sources
     - Completeness: all required CDEs populated for each vendor
     - Currency: certifications and contact information up to date
     - Consistency: same vendor data consistent across all 4 systems
     - Uniqueness: no duplicate vendor records
     - Validity: data conforms to expected formats and business rules
     - Compliance: data meets DFARS/ITAR/CMMC regulatory requirements
3. Risk-based assessment prioritization:
   - Vendor criticality tiers:
     - Tier 1 (Critical/Sole Source): 500 vendors — full CDE assessment, 100% external validation
     - Tier 2 (Strategic): 2,000 vendors — full CDE assessment, sample-based external validation
     - Tier 3 (Preferred): 8,000 vendors — key CDE assessment, automated validation only
     - Tier 4 (Transactional): 34,500 vendors — automated profiling and flagging only
   - Regulatory risk assessment:
     - ITAR compliance risk: vendors handling controlled items without current ITAR registration
     - CMMC risk: vendors accessing CUI (Controlled Unclassified Information) without adequate cybersecurity
     - Sanctioned entity risk: vendors potentially on OFAC SDN list or entity list
     - Counterfeit parts risk: vendors without adequate quality certifications
4. Assessment tools and execution plan:
   - Week 1-2: Data extraction from all 4 systems, automated profiling setup
   - Week 3-4: Automated profiling execution, external validation API integration
   - Week 5-6: Manual sample verification, cross-system reconciliation
   - Week 7: Root cause analysis, impact quantification
   - Week 8: Report preparation, remediation roadmap, presentation to VP Supply Chain
   - Resource allocation: 4 DQ analysts × 8 weeks, 2 procurement SMEs × 4 weeks (part-time)
5. Assessment deliverable specifications:
   - Baseline DQ scorecard:
     - Overall vendor data quality score
     - Scores by dimension (accuracy, completeness, currency, consistency, uniqueness, validity, compliance)
     - Scores by vendor tier (Tier 1-4)
     - Scores by data domain (identity, contact, qualification, performance, commercial)
     - Scores by system (SAP SRM, SAP FI, TrackWise, RSA Archer)
   - Risk register: DQ-related risks with likelihood, impact, and mitigation recommendations
   - Remediation roadmap with estimated effort, cost, and timeline
   - DoD audit readiness gap analysis

Include assessment project plan, CDE validation rules, sampling methodology, and scorecard templates.
```

---

### Prompt 2: Vendor Data Profiling and Analysis

```
You are a DAMA-DMBOK2 data profiling specialist for aerospace supply chain. Execute comprehensive vendor data profiling for SupplyNet Aerospace.

Context:
- SupplyNet Vendor Records Dataset: 45,000 vendors extracted from SAP SRM, SAP FI, TrackWise, RSA Archer
- Profiling tools: Python (pandas, ydata-profiling, recordlinkage library), SAP data extraction via RFC/BAPI
- External validation APIs: SAM.gov API, DLA CAGE API, D&B Direct+, DDTC ITAR database
- Profiling objectives: quantify quality issues, discover unknown issues, establish baseline metrics

Deliverables:
1. Column-level profiling for vendor identity:
   - CAGE code analysis:
     - Format validation: 5-character alphanumeric pattern compliance
     - External validation: match against DLA CAGE code database
     - Results categorization: valid, invalid format, valid format but not in DLA database, expired CAGE
     - Null analysis: vendors without CAGE codes who should have them (defense contract recipients)
   - DUNS number analysis:
     - Format validation: 9-digit numeric
     - D&B verification: active vs inactive, headquarters vs branch
     - Cross-reference: DUNS → parent company hierarchy verification
   - Legal name analysis:
     - Standardization issues: abbreviations (Inc vs Inc. vs Incorporated), case inconsistencies
     - Name variation detection: same company with different name spellings
     - Trade name vs legal name: ensure both captured and correctly linked
   - Tax ID analysis:
     - Format validation: EIN format (XX-XXXXXXX), international tax ID formats
     - Uniqueness: multiple vendors with same Tax ID (potential duplicates or related entities)
     - Missing Tax ID: vendors without tax identification (payment risk)
   - SAM.gov registration validation:
     - Active registration status verification
     - Exclusion list check: is vendor debarred or suspended?
     - Registration expiry: vendors with expired SAM registration
     - NAICS code verification: vendor NAICS aligns with supplied commodity
2. Certification and compliance profiling:
   - AS9100 certification analysis:
     - Certificate number validation against registrar databases
     - Expiry date analysis: expired, expiring within 90 days, current, not applicable
     - Scope verification: certification scope covers supplied products/services
     - Gap analysis: vendors supplying aerospace parts without AS9100
   - NADCAP accreditation analysis:
     - Accreditation verification against PRI (Performance Review Institute) database
     - Special process coverage: does vendor have NADCAP for processes they perform?
     - Expiry and renewal status
   - ITAR registration analysis:
     - DDTC registration verification
     - Registration expiry analysis
     - Gap analysis: vendors handling defense articles without ITAR registration
     - Foreign vendor analysis: ITAR implications for international vendors
   - CMMC assessment:
     - Current CMMC level vs required level (based on contract requirements)
     - Assessment date and validity
     - Gap analysis: vendors accessing CUI without adequate CMMC level
   - Small business classification validation:
     - SBA certification verification
     - Classification consistency: same vendor classified differently in different contracts
     - Compliance impact: small business subcontracting plan adherence
3. Duplicate detection profiling:
   - Duplicate detection approach:
     - Exact key matching: same CAGE code, same DUNS, same Tax ID
     - Fuzzy name matching: Jaro-Winkler similarity on legal name + address proximity
     - Network-based detection: vendors with same contact person, same bank account, same phone/fax
   - Duplicate cluster analysis:
     - Cluster size distribution: how many duplicate groups, how large are they?
     - Duplicate reasons: mergers/acquisitions, name changes, department-level vs company-level records
     - Impact analysis: purchase volume across duplicate records (lost volume discount quantification)
   - Related entity detection:
     - Parent-subsidiary relationships not captured in master data
     - Affiliated companies with separate vendor records
     - DBE (Disadvantaged Business Enterprise) front company indicators
4. Cross-system reconciliation:
   - System-of-record analysis:
     - Which system has the most accurate data for each CDE?
     - Conflict resolution: when systems disagree, which is correct?
   - Reconciliation findings:
     - Vendors in SAP SRM but not in TrackWise (procurement knows them, quality doesn't)
     - Vendors in RSA Archer but not in SAP (compliance risk tracked but no procurement relationship)
     - Field-level discrepancies: contact info differs between systems for same vendor
   - Synchronization gap analysis:
     - Update latency: how long until a change in one system reaches others?
     - Missing integration: which system pairs have no synchronization?
5. Profiling report and findings:
   - Statistical summary for all CDEs with quality scores
   - Top 10 unexpected findings (patterns discovered through profiling)
   - Data quality heat map: CDE × dimension × quality score
   - Comparison to defense industry benchmarks (if available)
   - Priority issues requiring immediate remediation for DoD audit

Include Python profiling scripts, SAP extraction queries, API integration code, and profiling result visualizations.
```

---

### Prompt 3: Data Quality Rules and Validation

```
You are a DAMA-DMBOK2 data quality rules engineer for aerospace. Design and implement data quality rules and validation for SupplyNet Aerospace vendor data.

Context:
- SupplyNet Vendor Records Dataset: profiling completed, issues quantified, now implementing preventive and detective DQ rules
- Rules engine: Informatica Data Quality (enterprise), Great Expectations (pipeline), SAP data validation (transactional)
- Rule count: estimated 300+ rules across all CDEs and dimensions
- Integration points: SAP SRM (data entry), ETL pipelines (integration), reporting layer (consumption)

Deliverables:
1. Data quality rule catalog design:
   - Rule taxonomy:
     - Validity rules: format, range, pattern, code table compliance
     - Completeness rules: mandatory field population, conditional completeness
     - Consistency rules: cross-field, cross-system, temporal consistency
     - Accuracy rules: external reference validation
     - Uniqueness rules: duplicate detection, key uniqueness
     - Timeliness rules: data freshness, certification currency
     - Compliance rules: regulatory requirement adherence
   - Rule specification template:
     - Rule ID, name, description, dimension, severity (critical/major/minor)
     - Data element(s), system(s), validation logic (pseudocode and SQL)
     - Expected pass rate, actual pass rate (from profiling)
     - Remediation action: auto-correct, quarantine, alert, or log
     - Rule owner (data steward), effective date, review date
   - Rule governance:
     - Rule proposal → review → test → approve → deploy → monitor → retire
     - Rule change control: versioning, change justification, impact analysis
     - Rule effectiveness review: quarterly false positive/negative analysis
2. Critical validation rules implementation:
   - CAGE code rules:
     - VLD-CAGE-001: CAGE code format = 5 alphanumeric characters [A-Z0-9]{5}
     - ACC-CAGE-001: CAGE code exists in DLA database (API validation)
     - CUR-CAGE-001: CAGE code status = Active in DLA database
     - CMP-CAGE-001: All vendors with defense contracts must have CAGE code
   - Certification rules:
     - CUR-CERT-001: AS9100 expiry_date > today for active aerospace vendors
     - CUR-CERT-002: NADCAP expiry_date > today for special process vendors
     - CUR-CERT-003: ITAR registration_date is current for defense article vendors
     - CMP-CERT-001: Vendor tier 1-2 must have all applicable certifications populated
     - CON-CERT-001: Certification status in TrackWise matches SAP SRM
   - Compliance rules:
     - CPL-SAM-001: Active SAM.gov registration for all government contract vendors
     - CPL-OFAC-001: Vendor not on OFAC SDN list or Entity List
     - CPL-ITAR-001: Foreign vendors handling defense articles have required export licenses
     - CPL-CMMC-001: Vendors accessing CUI have CMMC level ≥ required level
   - Financial rules:
     - VLD-BANK-001: Bank account number format valid for country
     - UNQ-TAX-001: Tax ID unique per vendor (flag shared Tax IDs for investigation)
     - CON-PAY-001: Payment terms consistent between SAP SRM and SAP FI
3. Cross-system consistency rules:
   - Identity consistency:
     - CON-NAME-001: Legal name in SAP SRM = SAP FI = TrackWise = RSA Archer
     - CON-ADDR-001: Remittance address in SAP SRM = SAP FI
     - CON-CAGE-001: CAGE code in SAP SRM = TrackWise = RSA Archer
   - Status consistency:
     - CON-STAT-001: If vendor blocked in SAP SRM, should be flagged in TrackWise and RSA Archer
     - CON-STAT-002: If vendor on approved supplier list in TrackWise, should be active in SAP SRM
   - Temporal consistency:
     - TMP-CERT-001: Certification updated in TrackWise within 30 days of actual renewal
     - TMP-RISK-001: Risk assessment in RSA Archer updated within 90 days for Tier 1-2 vendors
4. Real-time validation in SAP:
   - SAP SRM validation rules (triggered on data entry):
     - Mandatory field checks before vendor creation/update
     - CAGE code format validation on entry
     - Address standardization (SAP Address Cleanse add-on)
     - Duplicate check: fuzzy match against existing vendors before creation
     - Blocked vendor check: alert if creating PO for blocked/suspended vendor
   - SAP workflow integration:
     - Vendor creation: validation → steward approval → activation
     - Vendor update: validation → change logged → notification to downstream systems
     - Certification expiry: automated notification 90/60/30 days before expiry
5. Rule monitoring and effectiveness:
   - Rule execution monitoring:
     - Dashboard: rule execution results by rule, by system, by time period
     - Pass/fail rates trending: detect improving or degrading quality
     - False positive tracking: rules that flag too many valid records
   - Rule effectiveness metrics:
     - Detection rate: what % of actual issues does the rule catch?
     - False positive rate: what % of flagged records are actually correct?
     - Coverage: what % of data is covered by rules?
   - Rule optimization:
     - Tune thresholds based on false positive analysis
     - Retire ineffective rules
     - Propose new rules based on emerging quality patterns
   - Regulatory mapping: which rules satisfy which regulatory requirements (DFARS, ITAR, CMMC)

Include rule specifications in tabular format, SQL implementations, SAP configuration guides, and monitoring dashboard designs.
```

---

### Prompt 4: Vendor Data Cleansing and Remediation

```
You are a DAMA-DMBOK2 data cleansing specialist for aerospace. Implement vendor data cleansing and remediation for SupplyNet Aerospace.

Context:
- SupplyNet Vendor Records Dataset: profiling and rules complete, specific issues quantified
- Remediation scope: 8,100 inaccurate CAGE codes, 5,400 expired certifications, 3,600 duplicate records, 6,000+ records with cross-system inconsistencies
- Timeline: 6 months to remediate critical issues before DoD audit
- Risk: cleansing errors could disrupt $30B supply chain (wrong vendor blocked, valid vendor deactivated)

Deliverables:
1. Remediation prioritization and planning:
   - Risk-based prioritization:
     - Priority 1 (Weeks 1-8): ITAR/OFAC compliance issues (regulatory violation risk)
     - Priority 2 (Weeks 3-12): Tier 1 vendor data remediation (operational risk to major programs)
     - Priority 3 (Weeks 8-20): Duplicate resolution and consolidation (cost/efficiency)
     - Priority 4 (Weeks 12-24): Certification updates and cross-system synchronization
   - Remediation approach per issue type:
     - Automated fix: clear rules, no ambiguity (e.g., format standardization, case normalization)
     - Semi-automated: automated suggestion, human verification (e.g., CAGE code correction, address update)
     - Manual: requires investigation (e.g., duplicate resolution for complex cases, certification verification)
   - Remediation governance:
     - Change approval workflow: analyst proposes → steward reviews → approver signs off
     - Batch size limits: maximum 500 records per remediation batch
     - Validation checkpoints: verify no downstream impact after each batch
     - Rollback procedures: ability to reverse any batch within 24 hours
2. CAGE code remediation:
   - Automated CAGE correction:
     - DLA CAGE database lookup: match vendor name + address to correct CAGE code
     - Confidence scoring: high (exact name+address match), medium (fuzzy match), low (multiple candidates)
     - Auto-apply: high confidence corrections (estimated 60% of issues)
     - Review queue: medium/low confidence for analyst verification
   - Manual CAGE remediation:
     - Contact vendor for CAGE code verification (for remaining 40%)
     - DLA CAGE request: for vendors without CAGE codes who need them
     - CAGE code change tracking: historical CAGE changes documented
   - CAGE maintenance automation:
     - Monthly DLA CAGE database sync: detect expired, changed, or new CAGE codes
     - Automated notification to procurement when vendor CAGE changes
3. Certification remediation:
   - Expired certification triage:
     - Contact vendor for updated certification documentation
     - Automated workflow: email vendor → 15-day response window → escalate to buyer → vendor hold if no response
     - Interim risk assessment: is vendor still producing parts? What's the quality risk?
   - Certification database enrichment:
     - Integrate with certification body APIs (ANAB for AS9100, PRI for NADCAP)
     - Automated certification status monitoring
     - Alert pipeline: certification expiring in 90/60/30 days → notify vendor and buyer
   - Compliance remediation tracking:
     - Dashboard: certification remediation progress by vendor tier, certification type
     - Risk reduction tracking: how many vendors moved from non-compliant to compliant
4. Duplicate vendor resolution:
   - Duplicate cluster review:
     - Present duplicate clusters to procurement analysts with match evidence
     - Analyst decision: merge, link (parent-subsidiary), or confirm as separate entities
     - For merges: determine surviving record, migrate PO history, update contracts
   - Merge execution:
     - SAP vendor master merge: consolidate vendor numbers, redirect references
     - Financial reconciliation: combine payment history, adjust open balances
     - Quality history preservation: retain quality records from all merged records
     - Contract alignment: update pricing agreements to reflect consolidated volume
   - Post-merge validation:
     - Verify no orphaned POs, invoices, or quality records
     - Confirm downstream reports reflect consolidated vendor data
     - Validate spend analytics accuracy post-merge
   - Duplicate prevention:
     - Real-time duplicate check on vendor creation (SAP workflow)
     - Mandatory duplicate review for vendor reactivation requests
     - Quarterly proactive duplicate scan
5. Cross-system synchronization remediation:
   - Data reconciliation:
     - Establish system of record for each CDE
     - Build reconciliation rules: which system wins when values conflict
     - One-time synchronization: align all systems to system-of-record values
   - Ongoing synchronization:
     - SAP SRM → SAP FI: real-time replication for financial CDEs
     - SAP SRM → TrackWise: daily sync for qualification CDEs
     - TrackWise → RSA Archer: daily sync for compliance CDEs
     - Synchronization monitoring: alert on sync failures or delays
   - Vendor data hub concept:
     - Evaluate vendor MDM solution for long-term single source of truth
     - Hub-spoke vs registry model evaluation
     - Integration architecture for vendor MDM

Include remediation workflow diagrams, CAGE correction algorithms, certification monitoring architecture, and progress tracking dashboards.
```

---

### Prompt 5: Ongoing Vendor Data Quality Monitoring

```
You are a DAMA-DMBOK2 data quality monitoring specialist for aerospace. Implement ongoing vendor data quality monitoring for SupplyNet Aerospace.

Context:
- SupplyNet Vendor Records Dataset: remediation in progress, quality improving, need sustainable monitoring
- Monitoring objectives: prevent quality regression, detect new issues early, demonstrate compliance to DoD auditors
- Infrastructure: Informatica DQ (rules engine), Python monitoring scripts, Power BI dashboards, ServiceNow (issue tracking)
- Continuous monitoring requirement: DFARS mandates ongoing vendor data integrity for defense contracts

Deliverables:
1. Continuous monitoring architecture:
   - Monitoring layers:
     - Layer 1 — Transactional: real-time validation on every vendor create/update in SAP
     - Layer 2 — Integration: daily validation of cross-system synchronization
     - Layer 3 — Periodic: weekly/monthly comprehensive profiling and scoring
     - Layer 4 — External: monthly validation against external authoritative sources
   - Monitoring pipeline:
     - Data extraction → rule execution → scoring → alerting → issue creation → remediation tracking
     - Technology: Airflow orchestration, Informatica DQ rules, Python scoring, Power BI reporting, ServiceNow ticketing
   - External source monitoring:
     - Daily SAM.gov exclusion list check (detect newly debarred/suspended vendors)
     - Monthly CAGE code status verification
     - Quarterly ITAR registration verification
     - Annual CMMC assessment validation
     - OFAC SDN list screening on every new vendor and quarterly for existing
2. Vendor DQ scorecard:
   - Individual vendor quality score:
     - Identity score: CAGE accuracy, DUNS validity, name standardization
     - Contact score: address deliverability, email validity, phone reachability
     - Qualification score: certification currency, compliance status, risk assessment recency
     - Performance score: data from quality metrics (on-time, defect rate, SCAR closure)
     - Commercial score: contract validity, payment data accuracy, insurance currency
     - Composite vendor DQ score: weighted average of all domain scores
   - Portfolio-level scorecard:
     - Overall vendor base quality score and trend
     - Score distribution: % of vendors in each quality tier
     - Improvement velocity: rate of quality score improvement
     - Risk exposure: $ value of spend with low-quality vendor data
   - Regulatory compliance scorecard:
     - DFARS compliance rate: % of defense vendors meeting all data requirements
     - ITAR compliance rate: % of defense article vendors with valid registration
     - CMMC compliance rate: % of CUI-handling vendors with adequate cybersecurity level
     - Small business compliance: accuracy of small business classification data
3. Automated issue detection and remediation:
   - Proactive monitoring rules:
     - Certification approaching expiry (90/60/30 day alerts)
     - SAM.gov registration approaching expiry
     - Vendor inactive for >12 months (potential data staleness)
     - New vendor created without mandatory certifications
     - Vendor data changed without proper approval workflow
   - Issue lifecycle:
     - Detection → auto-create ServiceNow ticket → assign to steward → investigation → remediation → verification → close
     - SLA by severity: critical (24 hours), high (3 business days), medium (10 business days), low (30 business days)
     - Escalation: auto-escalate overdue issues to manager, then VP
   - Automated remediation:
     - Auto-update CAGE code status from DLA feed
     - Auto-flag vendors newly added to SAM exclusion list
     - Auto-notify vendors of approaching certification expiry
     - Auto-block PO creation for vendors with critical DQ issues
4. DoD audit readiness reporting:
   - Audit-ready reports:
     - Vendor data quality certification: quarterly report demonstrating data integrity
     - DFARS compliance report: vendor-by-vendor compliance status for all active defense contracts
     - Data lineage for vendor qualification decisions: trace vendor approval from data entry to qualification decision
     - Corrective action tracking: all DQ issues identified, remediated, and validated
   - Audit trail:
     - Complete history of every vendor data change (who, what, when, why)
     - Rule execution history (which rules ran, results, exceptions)
     - Remediation history (issues found, actions taken, validation results)
   - Continuous audit approach:
     - Always-on monitoring replaces point-in-time audit preparation
     - Dashboards accessible to DoD auditors (read-only portal)
     - Automated report generation for common audit requests
5. Quality improvement metrics and reporting:
   - Monthly quality metrics report:
     - DQ score trends by dimension, by vendor tier, by system
     - Issue volume trends: new issues, resolved, backlog
     - Root cause distribution: why are issues occurring?
     - Prevention effectiveness: are fewer issues being created?
   - Quarterly executive review:
     - Business impact of DQ improvements (cost savings, risk reduction, compliance)
     - Program status vs roadmap
     - Investment vs return analysis
     - Next quarter priorities and resource needs
   - Annual DQ maturity assessment:
     - DAMA-DMBOK2 DQ maturity model self-assessment
     - Year-over-year improvement tracking
     - Benchmark against defense industry peers
     - Maturity improvement roadmap update

Include monitoring architecture diagrams, Power BI dashboard designs, ServiceNow workflow configurations, and audit report templates.
```
