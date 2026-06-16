# Data Quality Framework
## Chapter 13: Data Quality — DAMA-DMBOK2

### Case Study: CRM360 Customer Data Dataset
**Dataset:** CRM360 Customer Data Dataset (8M customer records across Salesforce CRM, billing systems, support ticketing, marketing automation, and loyalty programs for a multi-channel telecommunications company)
**Industry:** Telecommunications
**Scenario:** CRM360 Telecom is a major telco with 8M customers across mobile, broadband, and TV services. Customer data is fragmented across 12 systems with alarming quality issues: 23% duplicate customer records, 15% invalid email addresses, 31% outdated mailing addresses, and inconsistent customer segmentation across channels. A recent churn prediction model failed because it was trained on dirty data, costing an estimated $45M in preventable churn. The CMO and CTO have jointly sponsored a data quality program with a $10M budget to establish an enterprise data quality framework aligned with DAMA-DMBOK2 principles.

---

### Prompt 1: Data Quality Framework Design

```
You are a DAMA-DMBOK2 data quality architect for telecommunications. Design a comprehensive data quality framework for CRM360 Telecom.

Context:
- CRM360 Customer Data Dataset: 8M customers, 12 source systems, severe quality issues
- Key quality problems: 23% duplicates, 15% invalid emails, 31% outdated addresses, inconsistent segmentation
- Business impact: $45M churn from bad ML model, $12M/year in returned mail, $8M/year in marketing waste
- Systems: Salesforce (CRM), SAP (billing), Zendesk (support), Marketo (marketing), custom loyalty platform
- Regulatory: TCPA compliance (telemarketing), GDPR (EU customers), CCPA (California customers)
- Budget: $10M over 2 years, team of 8 DQ professionals

Deliverables:
1. Data quality dimensions framework:
   - Core dimensions for CRM data:
     - Accuracy: data correctly represents real-world entity (e.g., name spelled correctly, correct address)
     - Completeness: all required data elements populated (e.g., every customer has email OR phone)
     - Consistency: data consistent across systems (e.g., customer name same in CRM and billing)
     - Timeliness: data current and updated within SLA (e.g., address updated within 30 days of move)
     - Uniqueness: each real-world entity represented once (e.g., no duplicate customer records)
     - Validity: data conforms to defined business rules and formats (e.g., email format, phone format)
   - Extended dimensions:
     - Integrity: referential integrity maintained (e.g., every order linked to valid customer)
     - Conformity: data conforms to standards (e.g., address formatted per USPS standards)
     - Precision: data granularity appropriate (e.g., revenue to 2 decimal places)
     - Relevance: data is applicable to the business need
   - Dimension-to-business mapping:
     - Churn prediction: requires accuracy (correct customer attributes), completeness (all behavioral signals), timeliness (recent usage data)
     - Marketing campaigns: requires validity (deliverable contact info), uniqueness (no duplicate sends), compliance (opt-in status)
     - Billing: requires accuracy (correct charges), consistency (plan matches usage), integrity (account linkage)
2. Data quality rules engine:
   - Rule categories:
     - Format rules: email regex, phone format (E.164), ZIP code format, date format
     - Range rules: age 18-120, account balance >= 0, plan price in valid range
     - Referential rules: customer_id exists in master, plan_id valid in product catalog
     - Cross-field rules: if country = US then ZIP format XXXXX, if status = active then last_activity < 90 days
     - Cross-system rules: CRM customer name = billing customer name, CRM email = marketing email
     - Statistical rules: monthly spend within 3 standard deviations of customer segment average
     - Temporal rules: contract_end_date > contract_start_date, last_payment_date <= today
   - Rule management:
     - Rule catalog: centralized repository of all DQ rules with metadata
     - Rule ownership: each rule assigned to a data steward
     - Rule lifecycle: draft → test → active → deprecated
     - Rule versioning: track changes to rules over time
     - Rule effectiveness metrics: false positive rate, detection rate
3. Data quality scoring methodology:
   - Record-level DQ score:
     - Calculate dimension scores for each record (0-100 per dimension)
     - Weighted composite score: accuracy (25%), completeness (20%), uniqueness (20%), validity (15%), timeliness (10%), consistency (10%)
     - Score thresholds: Excellent (>90), Good (>75), Fair (>60), Poor (<60)
   - Dataset-level DQ score:
     - Aggregate record scores with weighted average
     - Dimension-level summaries: % of records passing each dimension
     - Trend analysis: how DQ score changes over time
   - Enterprise DQ scorecard:
     - Roll-up scores by data domain, by system, by business unit
     - Comparison to targets and industry benchmarks
     - Executive dashboard with drill-down capability
4. Data quality organization:
   - DQ team structure:
     - DQ Program Manager: strategy, governance, stakeholder management
     - DQ Architects (2): framework design, tool configuration, rule development
     - DQ Analysts (3): profiling, monitoring, issue investigation, root cause analysis
     - DQ Engineers (2): pipeline development, automation, tool integration
   - Data steward network:
     - Domain stewards: responsible for DQ within their domain (customer, product, billing, network)
     - System stewards: responsible for DQ within their source system
     - Steward responsibilities: rule validation, issue triage, remediation prioritization
   - Governance integration:
     - DQ council: monthly meeting to review DQ metrics, prioritize remediation, approve standards
     - DQ escalation path: analyst → steward → DQ manager → CDO
5. DQ program roadmap:
   - Phase 1 (Months 1-4): Assessment and quick wins
     - Data profiling across all 12 systems
     - Address standardization and email validation
     - Duplicate detection and initial deduplication
   - Phase 2 (Months 5-10): Framework implementation
     - DQ rules engine deployment
     - Automated monitoring and alerting
     - Cross-system consistency checks
   - Phase 3 (Months 11-18): Optimization
     - ML-based anomaly detection
     - Predictive DQ (anticipate issues before they occur)
     - DQ integration into data pipelines (shift-left)
   - Phase 4 (Months 19-24): Maturity
     - Self-service DQ dashboards
     - DQ SLAs embedded in vendor contracts
     - Continuous improvement culture

Include DQ framework diagrams, rule specification templates, scoring algorithms, and organizational charts.
```

---

### Prompt 2: Data Quality Assessment Methodology

```
You are a DAMA-DMBOK2 data quality assessment specialist for telecommunications. Design and execute a comprehensive data quality assessment for CRM360 Telecom.

Context:
- CRM360 Customer Data Dataset: 8M customers across 12 systems, known quality issues but no systematic measurement
- Assessment scope: complete customer data ecosystem — Salesforce CRM (primary), SAP billing, Zendesk support, Marketo marketing, loyalty platform
- Assessment purpose: establish baseline DQ scores, identify root causes, prioritize remediation, build business case for ongoing investment
- Constraints: assessment must complete in 8 weeks, minimal disruption to production systems

Deliverables:
1. Assessment methodology design:
   - Assessment approach:
     - Phase 1 (Week 1-2): Stakeholder interviews and requirements gathering
     - Phase 2 (Week 3-4): Data profiling and automated assessment
     - Phase 3 (Week 5-6): Root cause analysis and impact assessment
     - Phase 4 (Week 7-8): Findings report and remediation roadmap
   - Assessment scope definition:
     - Critical Data Elements (CDEs) for customer domain:
       - Identity: customer_id, first_name, last_name, date_of_birth, SSN_last4
       - Contact: email, phone_mobile, phone_home, mailing_address (street, city, state, ZIP)
       - Account: account_number, account_status, plan_type, monthly_charge, contract_end_date
       - Behavioral: last_login, last_call, data_usage_gb, call_minutes, support_tickets
       - Segmentation: customer_segment, lifetime_value, churn_risk_score, NPS_score
     - Systems in scope: Salesforce, SAP, Zendesk, Marketo, loyalty DB
   - Assessment dimensions per CDE:
     - Accuracy: verified against authoritative sources (USPS for addresses, email validation services)
     - Completeness: null/blank analysis, mandatory field population rates
     - Consistency: cross-system comparison for shared CDEs
     - Validity: format compliance, business rule compliance
     - Uniqueness: duplicate detection across and within systems
     - Timeliness: data freshness analysis (last update timestamps)
2. Data profiling execution:
   - Column-level profiling for all CDEs:
     - Statistical profile: count, null count, distinct count, min, max, mean, median, standard deviation
     - Pattern analysis: most common patterns (e.g., phone: XXX-XXX-XXXX vs (XXX) XXX-XXXX)
     - Value frequency distribution: top 100 values, bottom 100 values
     - Outlier detection: values beyond expected ranges
     - Format analysis: regex pattern matching for standardized fields
   - Cross-column profiling:
     - Dependency analysis: functional dependencies between columns
     - Correlation analysis: unexpected correlations or lack thereof
     - Conditional profiling: profile subsets (e.g., profile by customer segment, by geography)
   - Cross-system profiling:
     - Record matching across systems: Salesforce ↔ SAP ↔ Marketo ↔ Zendesk ↔ loyalty
     - Field-level comparison: same customer, different values across systems
     - Orphan analysis: records in one system not found in another
   - Profiling tools and approach:
     - Informatica Data Quality for automated profiling
     - Python (pandas-profiling, great_expectations) for custom analysis
     - SQL-based profiling for database-specific checks
3. Root cause analysis:
   - Data entry issues:
     - No input validation on web forms (allows invalid emails, malformed addresses)
     - Customer service reps enter data under time pressure (abbreviated, misspelled)
     - Self-service portal allows incomplete profiles
   - System integration issues:
     - No master data management: each system creates its own customer record
     - Batch synchronization delays: CRM and billing out of sync for up to 24 hours
     - Failed integration jobs not detected for days
   - Process issues:
     - No address verification on account creation
     - No periodic data refresh (customer moves, changes phone, etc.)
     - No deduplication process during acquisitions or migrations
   - Data lifecycle issues:
     - No data retention policy: deceased customers, churned customers still active
     - No data quality SLAs in vendor contracts (third-party data feeds)
   - Root cause → impact → remediation mapping for each identified issue
4. Business impact quantification:
   - Financial impact of poor data quality:
     - Duplicate marketing sends: 23% duplicate rate × $2/send × 10 campaigns/year = $3.7M waste
     - Returned mail: 31% bad addresses × $0.50/piece × 5 mailings/year = $6.2M waste
     - Failed email campaigns: 15% invalid emails × reduced reach × lost conversion = $4.1M opportunity cost
     - Churn prediction failure: $45M in preventable churn attributed to bad training data
     - Customer service inefficiency: 20 minutes/call extra for duplicate resolution = $2.8M labor cost
   - Regulatory risk:
     - TCPA violations from duplicate/incorrect phone data: $500-$1,500 per violation
     - GDPR/CCPA non-compliance from inability to identify all customer records: potential fines
   - Total cost of poor data quality: estimated $60M+ annually
5. Assessment report and recommendations:
   - Executive summary: DQ scorecard across all dimensions
   - Detailed findings by CDE, by system, by dimension
   - Root cause analysis with evidence
   - Prioritized remediation roadmap:
     - Quick wins (1-3 months): email validation, address standardization, dedup top accounts
     - Medium-term (3-9 months): MDM implementation, real-time validation, cross-system sync
     - Long-term (9-18 months): preventive DQ (shift-left), predictive quality, culture change
   - Business case: investment vs expected savings/revenue recovery
   - Benchmark: compare CRM360 DQ scores to telecom industry benchmarks

Include profiling scripts, assessment scorecards, root cause fishbone diagrams, and business case calculations.
```

---

### Prompt 3: Data Profiling Implementation

```
You are a DAMA-DMBOK2 data profiling engineer for telecommunications. Implement a comprehensive data profiling solution for CRM360 Telecom.

Context:
- CRM360 Customer Data Dataset: 8M customer records across Salesforce, SAP, Zendesk, Marketo, loyalty DB
- Profiling needs: column profiling, cross-column analysis, cross-system comparison, pattern discovery, anomaly detection
- Technology: Informatica Data Quality (enterprise license), Python (pandas, great_expectations, ydata-profiling), SQL
- Scale: 8M records × 150+ attributes = 1.2B+ data points to profile
- Frequency: initial comprehensive profile, then daily incremental profiling for monitoring

Deliverables:
1. Profiling architecture and design:
   - Profiling infrastructure:
     - Informatica Data Quality: enterprise profiling for structured data across all systems
     - Python profiling: custom analysis, statistical modeling, visualization
     - SQL profiling: database-specific queries for performance-critical checks
     - Profiling data store: PostgreSQL to store profiling results history
     - Visualization: Grafana dashboards for profiling results and trends
   - Profiling pipeline:
     - Extract: connect to each source system (JDBC for databases, API for Salesforce/Zendesk/Marketo)
     - Profile: run column, cross-column, and cross-system profiles
     - Store: save profiling results with timestamps for trend analysis
     - Alert: notify stewards when profiling reveals anomalies
     - Report: generate profiling reports for stakeholders
   - Performance optimization:
     - Sampling strategy: full profile monthly, 10% sample daily for large tables
     - Incremental profiling: only profile new/changed records for daily runs
     - Parallel execution: profile multiple systems concurrently
     - Resource scheduling: run profiling during off-peak hours
2. Column-level profiling implementation:
   - String fields (name, email, address):
     - Length analysis: min, max, average, distribution
     - Pattern analysis: regex pattern extraction and frequency
     - Character set analysis: Unicode detection, special characters
     - Capitalization analysis: UPPER, lower, Title Case, mIxEd
     - Blank/null analysis: null, empty string, whitespace-only
     - Domain-specific validation:
       - Email: RFC 5322 compliance, disposable email detection, MX record verification
       - Phone: E.164 compliance, valid area code, mobile vs landline classification
       - Address: USPS CASS certification, deliverability scoring, ZIP+4 enrichment
       - Name: common misspelling detection, title/suffix extraction, multi-part name handling
   - Numeric fields (charges, usage, scores):
     - Descriptive statistics: mean, median, mode, std dev, skewness, kurtosis
     - Distribution analysis: histogram, percentile breakdown
     - Outlier detection: Z-score, IQR method, isolation forest
     - Zero/negative analysis: unexpected zeros or negatives
     - Precision analysis: decimal place consistency
   - Date fields (DOB, contract dates, last activity):
     - Range analysis: min/max dates, future date detection
     - Format consistency: mixed format detection
     - Business rule validation: contract_end > contract_start, DOB implies age 18-120
     - Freshness analysis: distribution of last_updated timestamps
     - Default value detection: common defaults (1900-01-01, 9999-12-31)
   - Categorical fields (status, segment, plan type):
     - Value frequency analysis with unexpected value detection
     - Cardinality analysis: expected vs actual distinct values
     - Code validity: values match reference data lists
     - Distribution analysis: expected vs actual segment distributions
3. Cross-column profiling:
   - Functional dependency analysis:
     - ZIP → city/state validation (does ZIP match city and state?)
     - Plan_type → expected charge range validation
     - Customer_segment → expected behavioral pattern validation
   - Correlation discovery:
     - Unexpected correlations: data_usage correlates with support_tickets?
     - Missing correlations: plan_type should correlate with monthly_charge but doesn't?
     - Temporal correlations: usage patterns vs time of day/week/month
   - Business rule validation:
     - If account_status = 'active' then last_activity < 90 days
     - If plan_type = 'prepaid' then balance >= 0
     - If contract_end_date < today then account_status IN ('expired', 'churned', 'renewed')
   - Composite key analysis:
     - Natural key uniqueness verification
     - Surrogate key integrity checks
4. Cross-system profiling:
   - Entity matching across systems:
     - Match Salesforce customers to SAP billing accounts (by account_number, name+address, email+phone)
     - Match CRM customers to Marketo contacts (by email, customer_id)
     - Match CRM customers to Zendesk users (by email, phone)
     - Match rates: expected 95%+, flag unmatched as potential data quality or integration issue
   - Field-level cross-system comparison:
     - For matched records, compare shared fields across systems
     - Discrepancy report: field, system1_value, system2_value, discrepancy_type
     - Discrepancy categorization: minor (formatting), moderate (value difference), critical (contradictory)
   - Timeliness comparison:
     - Compare last_updated timestamps across systems
     - Identify synchronization delays
     - Flag records where one system is significantly newer than another
5. Profiling automation and reporting:
   - Great Expectations implementation:
     - Expectation suites for each data source
     - Automated validation on data pipeline execution
     - Data docs: HTML profiling reports
     - Integration with Airflow for scheduled profiling
   - Profiling result storage and trending:
     - Store all profiling metrics in PostgreSQL with timestamps
     - Trend analysis: how does each metric change over time?
     - Anomaly alerting: statistical process control for profiling metrics
   - Reporting:
     - Automated weekly profiling digest email to stewards
     - Monthly profiling dashboard for DQ council
     - Ad-hoc profiling reports for specific investigations

Include Python profiling scripts, Great Expectations configuration, SQL profiling queries, and Grafana dashboard JSON.
```

---

### Prompt 4: Data Cleansing Implementation

```
You are a DAMA-DMBOK2 data cleansing engineer for telecommunications. Implement comprehensive data cleansing for CRM360 Telecom's customer data.

Context:
- CRM360 Customer Data Dataset: profiling completed, specific quality issues quantified
- Key issues to cleanse:
  - 1.84M duplicate customer records (23% of 8M)
  - 1.2M invalid email addresses (15%)
  - 2.48M outdated mailing addresses (31%)
  - 640K records with inconsistent names across systems
  - 400K records with missing mandatory fields
- Cleansing approach: batch remediation of existing data + real-time prevention for new data
- Risk: cleansing must not break downstream systems (billing, support, marketing) or lose valid data

Deliverables:
1. Data cleansing strategy:
   - Cleansing principles:
     - Non-destructive: always preserve original values before overwriting
     - Auditable: every change logged with reason, rule applied, timestamp, before/after values
     - Reversible: ability to rollback any cleansing action
     - Incremental: cleanse in priority order, validate each batch before proceeding
     - Safe: no cleansing action should break downstream systems
   - Cleansing priority order:
     - Priority 1: Deduplication (highest business impact — affects all downstream analytics)
     - Priority 2: Address standardization (marketing ROI, regulatory compliance)
     - Priority 3: Email validation (digital marketing effectiveness)
     - Priority 4: Name standardization (customer experience, cross-system consistency)
     - Priority 5: Missing data enrichment (analytics completeness)
   - Cleansing environment:
     - Staging environment: all cleansing tested in staging before production
     - Cleansing pipeline: extract → profile → cleanse → validate → load
     - Rollback capability: full backup before each cleansing batch
2. Deduplication implementation:
   - Duplicate detection:
     - Exact matching: account_number, email, SSN_last4 + DOB
     - Fuzzy matching: name similarity (Jaro-Winkler > 0.85) + address similarity (Levenshtein) + phone match
     - ML-based matching: trained classifier on manually verified duplicate/non-duplicate pairs
       - Features: name similarity, address similarity, phone match, email domain match, account age overlap
       - Training data: 10,000 manually labeled pairs (5,000 duplicate, 5,000 non-duplicate)
       - Model: gradient boosted classifier (XGBoost), threshold tuned for high precision (>99%)
     - Transitive closure: if A=B and B=C, then A=B=C (cluster all duplicates)
   - Duplicate resolution:
     - Survivorship rules:
       - Master record: most recently updated record becomes primary
       - Field-level survivorship: for each field, pick the most complete/accurate value
         - Name: prefer CRM (manually entered) over billing (auto-populated)
         - Email: prefer most recently validated email
         - Address: prefer USPS-verified address
         - Phone: prefer mobile number if available
       - Merge audit: document which record contributed which field values
     - Merge execution:
       - Create golden record with best-of-breed field values
       - Update all downstream system references (billing, support, marketing, loyalty)
       - Maintain merge history: which original records were merged into which golden record
       - Redirect old customer_ids to new golden customer_id
     - Duplicate prevention:
       - Real-time duplicate check on new customer creation (fuzzy match against existing)
       - Block creation if high-confidence duplicate found, suggest link instead
       - Queue for review if moderate-confidence match found
3. Address cleansing:
   - Address standardization:
     - USPS CASS certification: validate and standardize US addresses
     - Address parsing: decompose free-text addresses into components (street, apt, city, state, ZIP)
     - Abbreviation standardization: "St" → "Street", "Ave" → "Avenue", "Apt" → "Apartment"
     - Case normalization: consistent Title Case for addresses
   - Address validation and enrichment:
     - USPS Address Verification API: deliverability scoring
     - ZIP+4 enrichment: add precise delivery point
     - Geocoding: latitude/longitude assignment for location analytics
     - County/CBSA/DMA enrichment: geographic classification for marketing
   - Address update:
     - NCOA (National Change of Address): match against USPS move database (covers 18-month moves)
     - PCOA (Proprietary Change of Address): extended move detection (covers 48-month moves)
     - Deceased suppression: flag records for deceased individuals
     - Update process: batch monthly NCOA processing, update all systems
4. Email and phone cleansing:
   - Email validation:
     - Syntax validation: RFC 5322 compliance
     - Domain validation: MX record check, DNS resolution
     - Mailbox validation: SMTP verification (where allowed by provider)
     - Disposable email detection: block/flag temporary email services
     - Role-based email detection: info@, admin@, support@ flagged as non-personal
     - Email hygiene: remove duplicates, standardize domain (Gmail.com → gmail.com)
   - Phone validation:
     - Format standardization: convert all to E.164 format (+1XXXXXXXXXX)
     - Number type classification: mobile, landline, VoIP, toll-free
     - Active number verification: HLR lookup for mobile numbers
     - DNC (Do Not Call) list matching: flag numbers on federal/state DNC lists
     - TCPA compliance: document consent status for each phone number
   - Contact preference resolution:
     - Determine preferred contact channel per customer
     - Update opt-in/opt-out status across all systems
     - Document contact consent for regulatory compliance
5. Data enrichment for missing fields:
   - Internal enrichment:
     - Cross-system fill: if email missing in CRM but present in Marketo, copy to CRM
     - Derived fields: calculate customer tenure from contract start date, derive age from DOB
     - Behavioral enrichment: fill customer_segment based on usage patterns
   - External enrichment:
     - Demographic append: age, income range, household size from third-party data
     - Firmographic append: company size, industry, revenue for business customers
     - Social profile linking: LinkedIn, Twitter handles for B2B customers
   - Enrichment governance:
     - Consent verification: ensure enrichment complies with privacy regulations
     - Source attribution: document source of enriched data
     - Refresh schedule: re-enrich quarterly to maintain accuracy

Include deduplication algorithm specifications, address cleansing workflow, email validation pipeline code, and before/after quality metrics.
```

---

### Prompt 5: Data Quality Monitoring and Continuous Improvement

```
You are a DAMA-DMBOK2 data quality monitoring specialist for telecommunications. Implement ongoing data quality monitoring and continuous improvement for CRM360 Telecom.

Context:
- CRM360 Customer Data Dataset: initial cleansing completed, DQ scores improved from Poor (45) to Good (78)
- Monitoring needs: prevent quality degradation, detect new issues early, measure improvement trends
- Technology: Informatica DQ (rules engine), Great Expectations (pipeline validation), Grafana (dashboards), PagerDuty (alerting)
- Scale: 8M records, 50K new/updated records daily, 12 source systems
- Goal: maintain DQ score above 85 and achieve 95 within 12 months

Deliverables:
1. Real-time data quality monitoring:
   - Pipeline-integrated quality gates:
     - Pre-load validation: every batch/streaming data load validated before committing
     - Quality gate rules:
       - Row count check: within ±10% of expected (based on historical average)
       - Null rate check: critical fields null rate below threshold
       - Format validation: 100% of records pass format rules
       - Referential integrity: 100% of foreign keys resolve
       - Duplicate check: no new duplicates introduced
     - Gate actions:
       - Pass: data loaded normally
       - Warn: data loaded, alert sent to steward for review
       - Fail: data quarantined, pipeline halted, escalation triggered
   - Streaming quality monitoring:
     - Real-time DQ scoring for customer profile updates
     - Sliding window analysis: detect quality degradation trends within hours
     - Anomaly detection: ML-based detection of unusual data patterns
   - System health monitoring:
     - Integration pipeline success/failure rates
     - Data freshness: time since last successful sync for each system
     - Volume monitoring: unexpected spikes or drops in data volume
2. Data quality dashboards:
   - Executive dashboard (CDO/CMO):
     - Enterprise DQ score: single number with trend arrow
     - DQ score by dimension: accuracy, completeness, consistency, timeliness, uniqueness
     - DQ score by domain: customer identity, contact, account, behavioral
     - Business impact metrics: marketing waste reduction, churn prediction improvement, regulatory compliance
     - Monthly trend with targets
   - Operational dashboard (DQ team):
     - Real-time pipeline quality gate status (green/yellow/red per pipeline)
     - Issue queue: open DQ issues by priority, age, assignee
     - Rule performance: false positive rates, detection rates by rule
     - Profiling trends: key metrics with SPC control charts
   - Steward dashboard (domain stewards):
     - Domain-specific DQ score and trend
     - Curation backlog: issues assigned, resolved, aging
     - Top issues: most impactful DQ problems in their domain
     - Comparison: their domain vs other domains (healthy competition)
   - Self-service dashboard (business users):
     - Dataset quality scores visible in data catalog
     - Quality badges on reports and dashboards (data quality context for consumers)
     - "Report a quality issue" button with workflow
3. Alerting and incident management:
   - Alert tiers:
     - P1 (Critical): DQ issue affecting billing, regulatory reporting, or customer-facing systems
       - Response: immediate (within 15 minutes), auto-page on-call DQ engineer
       - Example: duplicate billing charges detected, TCPA-violating phone number used
     - P2 (High): DQ issue affecting analytics, marketing campaigns, or internal reporting
       - Response: within 2 hours, alert to DQ team Slack channel
       - Example: churn model input data quality drop below threshold
     - P3 (Medium): DQ degradation trend, non-critical data issues
       - Response: within 1 business day, email to data steward
       - Example: email validity rate dropped 2% this week
     - P4 (Low): minor quality variations within normal range
       - Response: next weekly review, logged for trend analysis
   - Incident management workflow:
     - Alert → triage → investigate → root cause → fix → verify → close
     - Post-incident review for P1/P2: document root cause, preventive measures
     - Knowledge base: catalog of past incidents and resolutions
4. Preventive data quality (shift-left):
   - Data quality at the source:
     - Input validation enhancement: real-time validation on all data entry points
       - Web forms: inline validation, address autocomplete, email verification
       - CRM: Salesforce validation rules, address verification on save
       - API: schema validation, business rule enforcement
       - Batch files: pre-load validation with reject/correct/accept workflow
     - Data quality training for data entry staff
     - DQ metrics included in data entry team KPIs
   - Pipeline quality engineering:
     - Great Expectations suites embedded in every data pipeline
     - dbt tests for data transformation validation
     - Schema evolution monitoring: detect and validate schema changes before they propagate
     - Data contracts: formal agreements between data producers and consumers on quality expectations
   - Vendor data quality SLAs:
     - DQ requirements in third-party data contracts
     - Incoming data quality scoring for all external feeds
     - Vendor scorecard: track vendor DQ performance over time
     - Penalty/incentive clauses based on DQ metrics
5. Continuous improvement program:
   - Root cause elimination:
     - Monthly root cause analysis of top 5 DQ issues
     - Fix at source rather than cleanse downstream (permanently resolve)
     - Root cause category tracking: input error, system bug, integration failure, process gap, data decay
   - DQ automation advancement:
     - ML-based anomaly detection: learn normal patterns, alert on deviations
     - Automated remediation: for well-understood issues, auto-fix with audit trail
     - Predictive quality: forecast quality degradation and intervene proactively
   - Culture and awareness:
     - Monthly "Data Quality Newsletter" with wins, issues, tips
     - Quarterly "Data Quality Town Hall" — CEO-sponsored
     - Annual DQ assessment: re-profile, re-score, measure improvement
     - "Clean Data Champion" recognition program
   - Maturity progression metrics:
     - Current: Level 3 (Defined) — standardized DQ processes and measurement
     - 6-month target: Level 4 (Managed) — quantitative management, predictive
     - 12-month target: Level 5 (Optimizing) — continuous improvement, innovation

Include monitoring architecture diagrams, Grafana dashboard JSON, Great Expectations configuration, alert routing rules, and improvement tracking templates.
```
