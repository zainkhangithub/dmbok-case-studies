# Data Marts
## Chapter 11: Data Warehousing and Business Intelligence — DAMA-DMBOK2

### Case Study: HRAnalytics Workforce Dataset
**Dataset:** HRAnalytics Workforce Dataset (employee records, compensation, performance reviews, talent acquisition, training records, attrition data across a 75,000-employee multinational corporation)
**Industry:** Human Resources
**Scenario:** GlobalCorp is a 75,000-employee multinational operating in 45 countries across manufacturing, technology, and services divisions. Their HR data resides in 8 different HRIS platforms (legacy from acquisitions), 3 payroll systems, 2 learning management systems, and a custom talent management application. The CHRO cannot answer basic questions like "What is our voluntary attrition rate by division?" or "How does our compensation compare to market?" because there is no unified view of workforce data. A recent board request for workforce analytics to support a $2B acquisition due diligence took 6 weeks of manual data gathering.

---

### Prompt 1: Data Mart Strategy and Design

```
You are a DAMA-DMBOK2 data mart architect for human resources. Design a data mart strategy for GlobalCorp's HR analytics program.

Context:
- HRAnalytics Workforce Dataset: 75,000 employees across 8 HRIS systems, 3 payroll systems, 2 LMS, 1 talent management
- HR analytics maturity: Level 1 (operational reporting, basic headcount reports)
- Target: Level 3 (predictive analytics, workforce planning, talent optimization)
- Key stakeholders: CHRO, division HR VPs, compensation team, talent acquisition, L&D, diversity & inclusion
- Enterprise data warehouse exists (Snowflake), but no HR-specific data mart
- Budget: $2M for HR analytics data mart

Deliverables:
1. Data mart strategy:
   - Independent vs. dependent data mart decision:
     - Recommendation: dependent data marts sourced from enterprise DW
     - Rationale: consistent employee master, regulatory compliance, cross-functional analysis
     - Exception: real-time talent acquisition mart (direct source for time-sensitive recruiting)
   - HR analytics domain decomposition:
     - Workforce demographics and composition
     - Compensation and total rewards
     - Talent acquisition and onboarding
     - Performance management and development
     - Learning and capability
     - Attrition and retention
     - Workforce planning and forecasting
     - Diversity, equity, and inclusion (DEI)
   - Mart delivery prioritization:
     - Phase 1: Workforce demographics + Attrition (highest CHRO priority)
     - Phase 2: Compensation + Talent acquisition
     - Phase 3: Performance + Learning
     - Phase 4: DEI + Workforce planning
   - Cross-mart integration through conformed dimensions
2. Workforce analytics data model:
   - Conformed dimensions for all HR marts:
     - dim_employee: employee ID, name, hire date, tenure, generation, employment status
     - dim_organization: division → business unit → department → team hierarchy
     - dim_position: job family → job function → job title → level/grade
     - dim_location: country → region → city → site → building
     - dim_date: calendar and fiscal date with HR-specific attributes (review period, enrollment period)
     - dim_compensation_band: grade, band, range (min/mid/max)
   - Workforce composition fact table:
     - fact_headcount_snapshot (monthly):
       - Grain: one row per employee per month
       - Measures: FTE, headcount, tenure_months, age, span_of_control
     - Semi-additive handling: headcount at point-in-time, not summable across time
   - Attrition fact table:
     - fact_attrition_event (transaction):
       - Grain: one row per termination
       - Measures: tenure at termination, final salary, severance, reason code
       - Dimensions: voluntary/involuntary, regrettable/non-regrettable, resignation reason
3. Data integration approach:
   - Employee master data consolidation:
     - Golden employee record from 8 HRIS systems
     - Employee ID cross-reference table
     - SCD Type 2 for organizational changes, promotions, transfers
   - Source system mapping:
     - Workday (NA/EU) → workforce demographics, compensation
     - SAP SuccessFactors (APAC) → performance, learning
     - ADP (payroll) → earnings, deductions, tax
     - Greenhouse (ATS) → talent acquisition pipeline
     - Cornerstone (LMS) → training completions, certifications
   - Data quality rules:
     - Employee count reconciliation across all sources
     - Compensation data validation (range checks, currency conversion)
     - Hire date and termination date consistency
     - Organizational hierarchy integrity
4. Security and compliance:
   - Data classification:
     - Confidential: compensation, performance ratings, disciplinary records
     - Sensitive: employee demographics, contact information
     - Internal: headcount, organizational structure
     - Restricted: DEI metrics (aggregate only, no individual identification)
   - Access control:
     - CHRO/HR VP: all data, all divisions
     - Division HR: their division only, anonymized cross-division benchmarks
     - Manager: direct reports + aggregate team metrics
     - Employee: own data only (self-service HR portal)
   - Regulatory compliance:
     - GDPR: EU employee data processing, right to erasure, data portability
     - Country-specific labor laws (France CNIL, Germany Betriebsrat consultation)
     - Equal pay reporting requirements (US, UK, EU Pay Transparency Directive)
5. Analytics capability design:
   - Standard HR metrics catalog:
     - Headcount: total, FTE, contingent, by any dimension
     - Attrition: voluntary, involuntary, regrettable, by tenure band, by performance quartile
     - Time-to-fill: requisition open to offer accepted
     - Compensation: compa-ratio, market ratio, pay equity ratio
     - Learning: hours per employee, certification rates, skill gap coverage
     - DEI: representation, promotion parity, pay equity
   - Reporting templates:
     - Monthly workforce report for CHRO
     - Quarterly board workforce update
     - Annual compensation benchmark report
     - Annual DEI progress report
   - Self-service analytics for HR business partners

Include data mart strategy document, data models, integration architecture, and security matrix.
```

---

### Prompt 2: HR Analytics Mart Implementation

```
You are a DAMA-DMBOK2 data mart implementation specialist for HR. Implement the HR analytics data mart for GlobalCorp.

Context:
- HRAnalytics Workforce Dataset: strategy approved, Phase 1 — workforce demographics + attrition mart
- Technology: Snowflake (data warehouse), dbt (transformation), Airflow (orchestration), Power BI (visualization)
- Data sources: Workday (NA/EU: 40K employees), SAP SuccessFactors (APAC: 20K), Oracle HCM (LATAM: 10K), ADP (payroll: all), Greenhouse (recruiting)
- Timeline: 16-week implementation sprint
- Key deliverable: CHRO needs monthly workforce dashboard for next board meeting (12 weeks)

Deliverables:
1. Technical implementation:
   - Snowflake schema implementation:
     - Database: HR_ANALYTICS
     - Schemas: RAW (source replicas), STAGING (cleansed), ANALYTICS (star schemas)
     - Virtual warehouses: ETL_WH (loading), ANALYTICS_WH (BI queries), sized for workload
   - dbt project structure:
     - models/staging/: source-specific staging models (stg_workday_employees, stg_sf_employees)
     - models/intermediate/: consolidated employee model, deduplication, SCD processing
     - models/marts/hr/: final star schema models (fact_headcount, dim_employee, dim_org)
     - tests/: data quality tests (uniqueness, not-null, referential integrity, accepted values)
   - Airflow DAG design:
     - Daily incremental load: extract from sources → stage → transform → load → test → alert
     - Monthly full refresh for reconciliation
     - Dependency management between staging and mart layers
2. Employee golden record:
   - Consolidation from 3 HRIS systems:
     - Matching logic: employee ID cross-reference → name+DOB match → email match
     - Survivorship rules:
       - Primary HRIS (employee's home system) wins for most attributes
       - Payroll system wins for compensation
       - Most recent update wins for contact information
     - SCD Type 2 implementation:
       - Track changes: department, position, manager, location, compensation band
       - Effective dating with is_current flag
       - History preservation for tenure and career path analysis
   - Data quality validation:
     - Employee count: sum across marts = sum across sources
     - No orphan records: every employee has valid org, position, location
     - Date logic: hire_date < termination_date, no future hire dates without approval
3. Fact table implementation:
   - fact_headcount_monthly:
     - dbt model with monthly snapshot logic
     - Jinja macros for month-end employee status determination
     - Semi-additive measure handling (don't sum headcount across months)
     - Incremental model: only process current and prior month
   - fact_attrition:
     - Event-based fact: one row per termination
     - Attrition type classification (voluntary, involuntary, retirement, deceased)
     - Regrettable flag based on performance rating and criticality
     - Annualized attrition rate calculation
     - Survival analysis support (tenure at termination)
   - fact_movement:
     - Hire, transfer, promotion, demotion, termination events
     - Internal mobility tracking
     - Time-in-position calculation
4. Power BI implementation:
   - Data model: import mode from Snowflake ANALYTICS schema
   - Report pages:
     - Workforce Overview: headcount, FTE, contingent, by division/location/job family
     - Attrition Analysis: attrition rate trends, voluntary vs. involuntary, by dimension, flight risk
     - Organizational Health: span of control, layers, manager-to-IC ratio
     - Workforce Demographics: age distribution, tenure distribution, generation mix
   - Row-level security: division-based filtering using Power BI RLS
   - Scheduled refresh: daily at 6 AM
   - Mobile layout for executive access
5. Testing and go-live:
   - Data validation:
     - Headcount reconciliation: mart vs. each source HRIS
     - Attrition rate validation: mart vs. manually calculated from source
     - Compensation total: mart vs. payroll system totals
     - Historical validation: spot-check 12 months of historical data
   - User acceptance testing:
     - CHRO review with pre-prepared questions and expected answers
     - HR VP review per division
     - Compare new dashboard numbers to existing manual reports
   - Go-live plan:
     - Soft launch: CHRO and HR leadership (2 weeks)
     - Controlled release: HR business partners (2 weeks)
     - General availability: all HR users
   - Hypercare: 30 days of enhanced support, daily data quality checks

Include dbt model code, Airflow DAGs, Power BI report designs, and test case specifications.
```

---

### Prompt 3: Mart-to-Warehouse Integration

```
You are a DAMA-DMBOK2 data integration specialist for HR data marts. Design the mart-to-warehouse integration for GlobalCorp.

Context:
- HRAnalytics Workforce Dataset: HR data mart operational in Snowflake, now need to integrate with enterprise data warehouse for cross-functional analytics
- Integration use cases: employee cost allocation to business operations, sales performance vs. compensation, R&D headcount vs. patent output, customer satisfaction vs. employee engagement
- Enterprise DW contains: financial data (GL, AP, AR), sales data (CRM), operations data (manufacturing, supply chain), customer data (support, NPS)
- Challenge: HR data is highly sensitive but needed for cross-functional analysis with proper controls
- Technical: both HR mart and enterprise DW in same Snowflake account but different databases

Deliverables:
1. Integration architecture:
   - Snowflake cross-database integration:
     - Shared dimensions: dim_employee, dim_organization, dim_location referenced across databases
     - Secure views: HR mart exposes controlled views to enterprise DW consumers
     - Data sharing: Snowflake Secure Data Sharing for controlled cross-database access
   - Integration patterns:
     - Pattern 1: Conformed dimension sharing (employee dimension used in finance, sales marts)
     - Pattern 2: Aggregate fact sharing (HR provides headcount by org, not individual records)
     - Pattern 3: Secure join (finance queries join on employee dimension with column masking)
   - Data flow: HR sources → HR staging → HR mart → integration views → enterprise DW consumers
2. Cross-functional analytics models:
   - People cost allocation:
     - HR compensation data + Finance cost center data
     - Employee cost per department, project, product line
     - Fully loaded cost (salary + benefits + overhead)
     - Budget vs. actual headcount and cost analysis
   - Sales workforce effectiveness:
     - HR employee data + CRM sales data
     - Revenue per sales rep, quota attainment by tenure, ramp time analysis
     - Attrition impact on pipeline coverage
     - Compensation ROI (commission paid vs. revenue generated)
   - R&D productivity:
     - HR R&D headcount + Patent/product release data
     - Innovation metrics: patents per R&D employee, time-to-market
     - Skill mix analysis: technology expertise vs. project needs
   - Customer-employee linkage:
     - HR engagement data + Customer NPS data
     - Service quality vs. employee satisfaction correlation
     - Impact of attrition on customer satisfaction
3. Data sensitivity management:
   - Sensitivity classification for cross-functional use:
     - Individual-level: available only within HR mart (full PII, compensation, performance)
     - Aggregate-level: available to enterprise DW (headcount by org, average salary by grade)
     - Derived-level: available broadly (turnover rate, diversity index, engagement score)
   - Dynamic data masking:
     - Compensation: masked to salary band for non-HR users
     - Employee name: masked for analytics (replaced with anonymized ID)
     - Performance rating: not shared outside HR (only aggregate distributions)
   - Snowflake security implementation:
     - Column-level masking policies
     - Row access policies (users see only authorized organizational units)
     - Secure views with built-in access controls
     - Access audit logging
4. Conformed dimension management:
   - Employee dimension as enterprise conformed dimension:
     - HR mart owns the golden employee record
     - Enterprise DW consumes a secure, masked version
     - Sync frequency: daily
     - Change notification: CDC events for employee changes affecting other marts
   - Organization dimension:
     - HR-maintained org hierarchy shared enterprise-wide
     - Finance cost center mapping to HR org structure
     - Reconciliation: every cost center maps to an HR org node
   - Dimension versioning and synchronization:
     - Version control for dimension changes
     - Backward compatibility for historical analyses
     - Change impact notification to downstream consumers
5. Governance for cross-functional data:
   - Data sharing agreements:
     - HR-Finance data sharing agreement (what data, for what purpose, access controls)
     - HR-Sales data sharing agreement
     - Template for new cross-functional data sharing
   - Privacy impact assessments:
     - Assessment for each cross-functional use case
     - Works council notification (EU requirements)
     - Employee consent requirements where applicable
   - Monitoring and compliance:
     - Access log analysis: who accessed what HR data from enterprise DW
     - Quarterly access review and certification
     - Anomaly detection: unusual access patterns flagged for review

Include integration architecture diagrams, secure view definitions, masking policies, and data sharing agreements.
```

---

### Prompt 4: Self-Service Mart Provisioning

```
You are a DAMA-DMBOK2 self-service data mart specialist for HR. Design a self-service mart provisioning capability for GlobalCorp.

Context:
- HRAnalytics Workforce Dataset: core HR data mart and enterprise integration operational, now HR analysts and business partners want to create their own analytical datasets
- Self-service demand: 20 HR business partners want custom views (e.g., "compensation analysis for engineering in APAC"), 5 HR COEs want specialized marts (talent acquisition funnel, DEI deep-dive, learning ROI)
- Problem: without governed self-service, teams create shadow data in Excel with different numbers
- Technology: Snowflake (data platform), dbt Cloud (transformation), Power BI (visualization)
- Guardrails needed: self-service cannot compromise data security or produce inconsistent metrics

Deliverables:
1. Self-service mart architecture:
   - Layered data model:
     - Foundation layer: governed HR mart (IT-managed, certified, trusted)
     - Curated layer: domain-specific views pre-built for common needs (compensation analysis, attrition analysis)
     - Self-service layer: user-created datasets derived from foundation and curated layers
     - Sandbox layer: experimental area for prototyping
   - Technology enablement:
     - Snowflake zero-copy clones for instant sandbox creation
     - dbt Cloud IDE for SQL-savvy HR analysts to create models
     - Power BI datasets with composite models for self-service enrichment
   - Guardrails:
     - Self-service models can only reference foundation/curated layers (no direct source access)
     - Metric definitions locked: cannot redefine headcount, attrition rate, compa-ratio
     - PII access controlled: self-service datasets inherit security policies
2. Self-service provisioning workflow:
   - Request types:
     - Quick view: filtered/aggregated view of existing mart (automated, <1 hour)
     - Custom dataset: new transformation or combination (reviewed, <5 days)
     - New data mart: significant new analytical domain (governed, 4-8 weeks)
   - Provisioning process:
     - Self-service portal: user submits request with business justification
     - Automated provisioning for quick views (template-based)
     - Light review for custom datasets (data steward approval)
     - Full governance for new marts (architecture review, security assessment)
   - Snowflake resource provisioning:
     - Auto-provisioned schemas per team/project
     - Right-sized virtual warehouses with cost limits
     - Storage quotas and retention policies
     - Auto-suspend for inactive resources
3. Curated dataset catalog:
   - Pre-built analytical datasets for common HR questions:
     - Compensation analysis dataset: compa-ratios, market benchmarks, pay equity metrics by any dimension
     - Attrition risk dataset: employee features, risk scores, historical patterns
     - Talent pipeline dataset: requisitions, candidates, funnel metrics, time-to-fill
     - DEI metrics dataset: representation, promotion rates, pay equity by demographic group
     - Learning effectiveness dataset: training completion, skill assessments, certification status
   - Dataset documentation:
     - Business description and intended use
     - Data dictionary with field descriptions
     - Refresh schedule and data freshness
     - Known limitations and caveats
     - Sample queries and analysis patterns
4. Governance for self-service:
   - Content governance:
     - Self-service content tagging: personal, team-shared, department-published
     - Promotion path: personal → team → certified (with review at each stage)
     - Expiration policy: personal datasets expire after 90 days of inactivity
     - Certified content: quarterly review and re-certification
   - Quality governance:
     - Automated quality checks on self-service datasets
     - Metric consistency validation: warn if self-service metric differs from certified definition
     - Data lineage tracking for all self-service content
   - Cost governance:
     - Per-team compute budgets with alerts at 80% utilization
     - Storage costs attributed to dataset owners
     - Monthly cost reports for HR finance review
     - Optimization recommendations for expensive queries
5. Training and enablement:
   - Self-service training program:
     - Level 1 "Dashboard Consumer": navigate pre-built dashboards (2 hours)
     - Level 2 "Self-Service Analyst": create reports from curated datasets (8 hours)
     - Level 3 "Data Explorer": write SQL, create custom datasets in Snowflake (16 hours)
     - Level 4 "Analytics Engineer": build dbt models, create new curated datasets (24 hours)
   - Support model:
     - Tier 1: self-help documentation, video tutorials, FAQ
     - Tier 2: analytics community Slack channel (peer support)
     - Tier 3: analytics CoE office hours (weekly, 2 hours)
     - Tier 4: dedicated support for complex analytical projects
   - Adoption metrics:
     - Self-service adoption rate: % of HR data consumers using self-service
     - Shadow data reduction: tracking Excel-based reporting decline
     - Time-to-insight: request to answer measurement
     - User satisfaction: quarterly survey

Include self-service architecture diagrams, provisioning workflows, dataset catalog designs, and training plans.
```

---

### Prompt 5: Data Mart Lifecycle Management

```
You are a DAMA-DMBOK2 data mart lifecycle management specialist for HR. Design the data mart lifecycle management program for GlobalCorp.

Context:
- HRAnalytics Workforce Dataset: HR data mart ecosystem growing — 1 core mart, 5 domain marts, 20+ self-service datasets, 50+ Power BI reports
- Lifecycle challenges: some marts have no active users, reports reference deprecated data models, ETL jobs run for decommissioned datasets, Snowflake costs growing 15% monthly
- Regulatory requirement: GDPR requires data minimization — don't store data longer than needed, don't process data without purpose
- Technical debt: 3 legacy data extracts still running despite replacement by new mart, 2 mart versions coexist causing confusion
- Need: formal lifecycle management to optimize resources, ensure compliance, and maintain trust

Deliverables:
1. Data mart lifecycle framework:
   - Lifecycle stages:
     - Propose: business case, scope, feasibility assessment
     - Design: data model, integration, security, performance design
     - Build: implementation, testing, documentation
     - Deploy: production release, user onboarding, monitoring setup
     - Operate: ongoing maintenance, quality monitoring, user support
     - Optimize: performance tuning, cost optimization, feature enhancement
     - Retire: sunset planning, data archival, resource decommission
   - Stage gate criteria:
     - Propose → Design: business case approved, sponsor identified, budget allocated
     - Design → Build: data model reviewed, security approved, test plan created
     - Build → Deploy: all tests passed, documentation complete, training delivered
     - Operate → Retire: usage below threshold for 6 months, replacement available
   - Roles: mart owner, mart developer, mart steward, mart consumer
2. Mart operations management:
   - SLA framework:
     - Availability: 99.5% during business hours
     - Data freshness: daily refresh completed by 6 AM local time
     - Query performance: P95 <10 seconds for standard queries
     - Issue resolution: critical <4 hours, high <1 business day, medium <3 business days
   - Monitoring:
     - ETL pipeline monitoring: job status, duration, row counts, quality checks
     - Query performance monitoring: slow query detection, resource utilization
     - Data quality monitoring: daily quality scorecards, anomaly detection
     - Usage monitoring: active users, query frequency, report views
   - Incident management:
     - Data quality incident: detection → assessment → communication → fix → root cause → prevention
     - Pipeline failure: alerting → diagnosis → manual intervention → automated recovery
     - Performance degradation: detection → analysis → optimization → verification
3. Cost management and optimization:
   - Cost attribution:
     - Snowflake compute costs allocated by mart/team (warehouse-level tagging)
     - Storage costs allocated by mart (schema-level measurement)
     - Power BI costs allocated by workspace
     - Total cost per mart and cost per active user
   - Optimization opportunities:
     - Unused mart detection: marts with zero queries in 90 days
     - Underutilized reports: reports viewed <5 times per month
     - Query optimization: top 50 most expensive queries reviewed monthly
     - Storage optimization: historical data archival, unused table cleanup
     - Compute optimization: right-sizing warehouses, auto-suspend tuning
   - Cost optimization targets: reduce Snowflake cost growth from 15% to 5% monthly
4. Retirement and decommission:
   - Retirement criteria:
     - No active users for 6 months
     - Replaced by newer mart or report
     - Data no longer relevant or available
     - Regulatory requirement to delete
   - Retirement process:
     - Identification: automated usage analysis flags candidates
     - Notification: mart owner and consumers notified of planned retirement
     - Grace period: 90 days for consumers to migrate to alternatives
     - Archival: final snapshot archived to cold storage with metadata
     - Decommission: ETL jobs stopped, compute resources released, schemas dropped
     - Documentation: retirement record with reason, date, and data disposition
   - Current backlog:
     - 3 legacy data extracts to decommission (estimated $50K/year savings)
     - 2 duplicate mart versions to consolidate
     - 15 unused self-service datasets to clean up
5. Continuous improvement:
   - Mart health scorecards:
     - Data quality score (completeness, accuracy, freshness)
     - Usage score (active users, query frequency, business value)
     - Cost efficiency score (cost per query, cost per user)
     - Technical health score (performance, reliability, maintenance burden)
   - Quarterly mart review:
     - Review all marts against health scorecards
     - Prioritize optimization and retirement actions
     - Plan enhancements based on business feedback
     - Update roadmap for new mart development
   - Annual portfolio assessment:
     - Strategic alignment: do our marts serve current business priorities?
     - Technology assessment: are we on current platform versions?
     - Skills assessment: does the team have needed capabilities?
     - Budget planning: next year's mart portfolio investment plan

Include lifecycle templates, cost dashboards, retirement checklists, and health scorecards.
```
