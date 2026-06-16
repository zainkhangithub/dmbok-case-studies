# Data Lifecycle Management
## Chapter 1: Data Management — DAMA-DMBOK2

### Case Study: TelcoStream Subscriber Dataset
**Dataset:** TelcoStream Subscriber Dataset (subscriber profiles, call detail records, billing transactions, network usage logs, service orders, customer interactions across 28 million subscribers)
**Industry:** Telecommunications
**Scenario:** TelcoStream is a major telecom provider with 28 million subscribers generating 2TB of data daily. Data moves through creation (onboarding), active use (billing, network management), archival (regulatory retention), and destruction — but no formalized lifecycle management exists. This leads to 40% storage cost overruns, compliance risks with data retention regulations, and inability to leverage historical data for churn prediction.

---

### Prompt 1: Map the End-to-End Data Lifecycle

```
You are a DAMA-DMBOK2 data lifecycle management expert. Map the complete data lifecycle for TelcoStream's subscriber data environment.

Context:
- TelcoStream Subscriber Dataset: 28 million subscribers, 2TB daily data generation
- Data types: subscriber profiles, CDRs (call detail records), billing transactions, network usage, service orders, customer interactions
- Current systems: Amdocs CRM, Oracle BRM (billing), Hadoop data lake, Teradata EDW
- No formal lifecycle stages defined; data accumulates indefinitely
- Storage costs growing 35% year-over-year

Deliverables:
1. Data lifecycle stage definitions for telecom context:
   - Plan: data requirements identification and design
   - Create/Acquire: subscriber onboarding, CDR generation, network event capture
   - Store: active storage, warm storage, cold storage, archive
   - Use: operational use, analytical use, reporting, AI/ML
   - Share: inter-department sharing, regulatory sharing, partner data exchange
   - Maintain: quality monitoring, enrichment, correction
   - Archive: regulatory retention, long-term storage
   - Dispose: secure deletion, de-identification
2. Lifecycle mapping for each data domain:
   - Subscriber profile data lifecycle (creation to deletion after churn + retention period)
   - CDR lifecycle (real-time capture to 7-year regulatory archive)
   - Billing data lifecycle (transaction to financial close to archive)
   - Network usage data lifecycle (real-time to aggregated to purged)
3. Lifecycle governance model:
   - Policies for each lifecycle transition
   - Approval workflows for lifecycle stage changes
   - Automated lifecycle management rules
4. Technology mapping:
   - Which systems support which lifecycle stages
   - Data movement patterns between systems
   - Automation opportunities for lifecycle transitions
5. Current state gap analysis:
   - Where data "leaks" out of managed lifecycle
   - Stages where no governance exists
   - Compliance gaps by data domain

Include data flow diagrams for each major data domain showing lifecycle progression.
```

---

### Prompt 2: Design Data Retention and Disposition Policy

```
You are a data lifecycle management specialist with telecom regulatory expertise. Design a comprehensive data retention and disposition framework for TelcoStream.

Context:
- TelcoStream Subscriber Dataset: 28 million subscribers across multiple jurisdictions
- Regulatory requirements: FCC (US), GDPR (EU operations), local telecom regulations in 15 countries
- Current state: no retention schedule; data kept indefinitely; 8PB of data, 60% estimated past useful life
- Legal holds required for ongoing litigation
- Customer right-to-deletion requests increasing 200% year-over-year

Deliverables:
1. Data retention schedule covering all data domains:
   | Data Domain | Retention Period | Regulatory Basis | Disposition Method |
   For: subscriber profiles, CDRs, billing records, network logs, customer interactions, contracts, complaint records
2. Multi-jurisdiction retention matrix:
   - US FCC requirements
   - EU GDPR requirements (right to erasure, storage limitation)
   - Country-specific telecom regulations for all 15 operating countries
   - Conflict resolution when jurisdictions have different requirements
3. Disposition process design:
   - Secure deletion procedures for each storage platform
   - Certificate of destruction workflow
   - Legal hold management process
   - Disposition approval chain
4. GDPR right-to-erasure implementation:
   - End-to-end process for handling deletion requests within 30-day window
   - Technical approach for deleting across distributed systems
   - Exceptions and documentation requirements
   - Audit trail for demonstrating compliance
5. Storage optimization plan:
   - Tiered storage strategy (hot/warm/cold/archive)
   - Expected cost savings from implementing retention policies
   - Data compression and deduplication opportunities
   - Migration plan for 8PB of existing data to tiered storage

Provide specific cost projections for storage savings and a phased implementation timeline.
```

---

### Prompt 3: Implement Automated Lifecycle Management

```
You are a data engineering architect specializing in data lifecycle automation. Design an automated lifecycle management system for TelcoStream.

Context:
- TelcoStream Subscriber Dataset: 2TB daily ingest, 8PB total, 28 million subscribers
- Tech stack: Amdocs CRM, Oracle BRM, Hadoop (HDFS), Teradata, AWS S3 (expanding cloud footprint)
- Manual lifecycle management is unsustainable at current data volumes
- Need automated classification, tiering, retention enforcement, and disposition

Deliverables:
1. Automated lifecycle management architecture:
   - Data classification engine: auto-classify incoming data by domain, sensitivity, and retention tier
   - Policy engine: rule-based lifecycle management aligned with retention schedule
   - Orchestration layer: workflow automation for lifecycle transitions
   - Monitoring and alerting: real-time lifecycle compliance monitoring
2. Technical implementation specifications:
   - Apache Atlas or similar for metadata-driven lifecycle management
   - Automated tiering rules: when and how data moves between hot/warm/cold/archive
   - Disposition automation: scheduled batch deletion with pre-deletion validation
   - Legal hold integration: automated hold placement and release
3. Data pipeline modifications:
   - Lifecycle metadata injection at point of data creation
   - CDR pipeline: real-time ingestion → 90-day hot → 1-year warm → 7-year cold → dispose
   - Billing pipeline: active → financial close → 7-year archive → dispose
   - Subscriber profile: active → churn + 2-year retention → anonymize → dispose
4. Cloud lifecycle integration:
   - AWS S3 lifecycle policies aligned with retention schedule
   - Glacier integration for long-term archive
   - Cross-platform lifecycle consistency (on-prem Hadoop + cloud S3)
5. Testing and validation plan:
   - Lifecycle rule testing framework
   - Disposition validation (confirming data is truly deleted)
   - Compliance audit automation
   - Rollback procedures for incorrect lifecycle actions

Include architecture diagrams, technology stack recommendations, and implementation effort estimates.
```

---

### Prompt 4: Manage Data Lifecycle Compliance

```
You are a regulatory compliance expert specializing in telecom data management aligned with DAMA-DMBOK2. Design a lifecycle compliance management program for TelcoStream.

Context:
- TelcoStream Subscriber Dataset: operating in 15 countries with varying data regulations
- Recent audit found: 2.3PB of data past retention period, 450 unprocessed deletion requests, 12 regulatory citations
- GDPR DPA investigation pending for failure to implement storage limitation principle
- Need to demonstrate compliance across all lifecycle stages

Deliverables:
1. Lifecycle compliance framework:
   - Compliance requirements matrix by jurisdiction and data domain
   - Control objectives for each lifecycle stage
   - Evidence collection requirements for auditors
   - Compliance monitoring KPIs and thresholds
2. Regulatory gap remediation plan:
   - Prioritized action plan for the 2.3PB of over-retained data
   - 30-day sprint plan to clear 450 deletion request backlog
   - Response plan for pending GDPR DPA investigation
   - Remediation timeline and resource requirements
3. Ongoing compliance monitoring:
   - Automated compliance checks at each lifecycle transition
   - Monthly compliance dashboard for each jurisdiction
   - Quarterly compliance certification process
   - Annual compliance audit program
4. Incident management for lifecycle violations:
   - Detection mechanisms for retention violations
   - Incident classification and severity rating
   - Response procedures and escalation paths
   - Root cause analysis and corrective action process
5. Compliance reporting:
   - Regulatory authority reporting templates
   - Board-level compliance summary dashboard
   - Detailed compliance metrics by country, domain, and lifecycle stage
   - Trend analysis showing compliance improvement trajectory

Provide specific action items with owners, deadlines, and success criteria for the remediation plan.
```

---

### Prompt 5: Optimize Data Lifecycle for Business Value

```
You are a DAMA-DMBOK2 consultant specializing in extracting business value from data lifecycle management. Design a value optimization strategy for TelcoStream.

Context:
- TelcoStream Subscriber Dataset: 28 million subscribers, rich historical data across all lifecycle stages
- Business priorities: reduce churn (currently 2.1% monthly), improve ARPU, launch new data products
- Data in archive/cold stages contains valuable patterns but is currently inaccessible for analytics
- Data science team needs historical CDR and interaction data for ML models

Deliverables:
1. Value-driven lifecycle management framework:
   - Identify data assets at each lifecycle stage with unrealized business value
   - Value assessment methodology: score each data domain by analytical potential, monetization opportunity, and competitive advantage
   - Cost-value optimization: balance storage costs against analytical value
2. Analytics-ready lifecycle design:
   - Modify lifecycle policies to preserve analytical value while managing costs
   - Create "analytical archive" tier: compressed, queryable, cost-effective
   - Real-time and batch access patterns for each lifecycle stage
   - Feature store integration: extract ML features before data disposition
3. Data monetization opportunities:
   - Anonymized network analytics products
   - Location intelligence offerings (aggregated, privacy-compliant)
   - Benchmarking data products for industry
   - Partner data exchange frameworks
4. Churn prediction data pipeline:
   - Historical data requirements for ML model training
   - Lifecycle-aware feature engineering (using data age and lifecycle stage as features)
   - Real-time scoring pipeline using active lifecycle data
   - Model retraining schedule aligned with data lifecycle
5. Lifecycle ROI measurement:
   - Cost savings from storage optimization
   - Revenue generated from data products
   - Business value of analytics enabled by lifecycle management
   - Total lifecycle management program ROI calculation

Include specific revenue projections and cost savings estimates with assumptions clearly stated.
```
