# Reference Data Management
## Chapter 10: Reference and Master Data — DAMA-DMBOK2

### Case Study: GlobalTrade Country-Currency-Codes Dataset
**Dataset:** GlobalTrade Country-Currency-Codes Dataset (ISO country codes, currency codes, exchange rates, trade classification codes, customs tariff codes across international trade operations handling $500B annually)
**Industry:** International Trade/Finance
**Scenario:** GlobalTrade is a multinational trade finance platform processing $500B in annual cross-border transactions across 195 countries. Their reference data landscape is fragmented — 47 systems maintain independent copies of country codes, currency codes, and trade classification codes with inconsistent formats, stale exchange rates, and conflicting customs tariff interpretations. A recent $12M settlement error was traced to mismatched currency codes between trading and settlement systems.

---

### Prompt 1: Reference Data Governance Framework

```
You are a DAMA-DMBOK2 reference data management specialist for international trade. Design a comprehensive reference data governance framework for GlobalTrade.

Context:
- GlobalTrade Country-Currency-Codes Dataset: ISO country codes, currency codes, exchange rates, trade classification codes, customs tariff codes
- 47 systems maintain independent copies of reference data with no single source of truth
- Reference data includes: ISO 3166 country codes (195 countries), ISO 4217 currency codes (180 currencies), HS tariff codes (5,300+ headings), SWIFT BIC codes, UN/LOCODE port codes
- Recent $12M settlement error caused by mismatched currency codes between trading and settlement systems
- Regulatory bodies (WTO, customs authorities) frequently update classification codes — average 200+ code changes per quarter
- Current update lag: 3-15 days depending on system, causing compliance violations

Deliverables:
1. Reference data governance operating model:
   - Reference data governance council charter and composition
   - Reference data steward roles for each domain (country, currency, trade classification, tariff)
   - Decision rights matrix: who can create, modify, retire, and distribute reference codes
   - Escalation paths for conflicting code interpretations across jurisdictions
   - SLA framework: code update propagation within 4 hours for critical changes
2. Reference data domain taxonomy:
   - Domain classification: static reference data (country codes) vs. semi-dynamic (tariff codes) vs. dynamic (exchange rates)
   - Authoritative source mapping for each domain (ISO, WTO, national customs authorities)
   - Cross-domain dependency mapping (country → currency → exchange rate → tariff zone)
   - Version management requirements by domain
   - Temporal validity rules (effective dates, expiration dates, historical preservation)
3. Reference data policies and standards:
   - Code format standards (ISO compliance, internal extensions)
   - Naming conventions for custom reference codes
   - Lifecycle policies: creation, activation, deprecation, retirement
   - Cross-reference policies for mapping between code systems (HS to national tariff codes)
   - Data retention policies for historical reference data
4. Compliance and regulatory alignment:
   - WTO trade classification compliance requirements
   - Customs authority code synchronization procedures
   - Sanctions list integration (OFAC, EU, UN sanctions)
   - Audit trail requirements for code changes affecting trade compliance
   - Regulatory reporting reference data requirements
5. Governance metrics and KPIs:
   - Reference data currency: % of codes updated within SLA
   - Propagation latency: time from authoritative source change to all-system update
   - Code consistency: % of systems with matching reference values
   - Error rate: trade errors attributable to reference data issues
   - Compliance score: % adherence to external standard updates

Include governance charter, RACI matrix, policy templates, and KPI dashboards.
```

---

### Prompt 2: Reference Data Quality Management

```
You are a DAMA-DMBOK2 data quality specialist for reference data in international trade. Design a reference data quality management program for GlobalTrade.

Context:
- GlobalTrade Country-Currency-Codes Dataset: 47 systems with independent reference data copies
- Known quality issues: 23% of currency code mappings have discrepancies across systems, 8% of tariff codes are outdated by >30 days, 15% of country-currency mappings lack effective date tracking
- Exchange rate feeds come from 5 different providers with varying refresh intervals (real-time to daily)
- Trade classification codes have regional variants that are inconsistently mapped
- $12M settlement error and 340 compliance citations in last 12 months traced to reference data quality

Deliverables:
1. Reference data quality dimensions and rules:
   - Completeness rules: all mandatory attributes populated for each reference code
   - Accuracy rules: validation against authoritative external sources (ISO, WTO)
   - Consistency rules: cross-system matching for all 47 consuming systems
   - Timeliness rules: propagation SLAs by data criticality tier
   - Uniqueness rules: no duplicate codes within or across domains
   - Validity rules: format compliance, value range checks, referential integrity
2. Quality assessment methodology:
   - Baseline quality assessment across all 47 systems
   - Automated quality scoring for each reference data domain
   - Cross-system reconciliation process (golden source vs. copies)
   - Quality trend analysis and degradation alerting
   - Impact analysis linking quality issues to financial and compliance outcomes
3. Quality remediation processes:
   - Automated correction workflows for detectable discrepancies
   - Manual review queues for ambiguous quality issues
   - Root cause analysis framework for systemic quality failures
   - Remediation prioritization based on business impact
   - Post-remediation verification and sign-off
4. Exchange rate quality management:
   - Multi-provider rate reconciliation (5 feeds → golden rate)
   - Stale rate detection and escalation
   - Rate anomaly detection (unusual spread, missing currencies)
   - Historical rate accuracy validation
   - Rate source failover procedures
5. Quality monitoring and reporting:
   - Real-time quality dashboard for reference data
   - Daily quality scorecards by domain and system
   - Monthly quality trend reports for governance council
   - Quality incident management integration
   - Annual quality assessment and improvement planning

Include quality rule catalogs, assessment templates, remediation workflows, and dashboard designs.
```

---

### Prompt 3: Code Table Management and Distribution

```
You are a DAMA-DMBOK2 reference data architect for international trade. Design a code table management and distribution system for GlobalTrade.

Context:
- GlobalTrade Country-Currency-Codes Dataset: need centralized management and distribution of reference codes to 47 systems
- Current state: each system maintains its own code tables, updated manually via spreadsheets and email notifications
- Code types: ISO 3166 country codes (alpha-2, alpha-3, numeric), ISO 4217 currency codes, HS tariff codes (6-digit international + 4-digit national extensions), SWIFT BIC codes, UN/LOCODE, Incoterms
- Volume: ~500,000 total reference codes across all domains, ~200 changes per quarter
- Distribution requirements: some systems need real-time updates (trading), others batch (reporting)

Deliverables:
1. Reference data hub architecture:
   - Centralized code table repository design (schema, storage, APIs)
   - Code table data model: code value, description, effective/expiry dates, status, source authority, version
   - Multi-language support for code descriptions (English, French, Spanish, Arabic, Chinese)
   - Hierarchical code support (HS tariff codes: chapter → heading → subheading → national)
   - Cross-reference mapping tables (ISO country → customs authority country code)
2. Code lifecycle management:
   - Code creation workflow: request, review, approve, activate
   - Code modification process: change request, impact analysis, approval, propagation
   - Code deprecation: sunset notification, grace period, retirement
   - Code merge/split handling (country splits, currency unions)
   - Emergency code updates (sanctions, new countries, currency redenomination)
3. Distribution architecture:
   - Real-time distribution: event-driven push via message queue for trading systems
   - Near-real-time: API-based pull with polling for settlement systems
   - Batch distribution: scheduled file extracts for legacy systems
   - Subscription model: systems subscribe to specific code domains
   - Distribution confirmation and acknowledgment tracking
4. Version control and temporal management:
   - Point-in-time code table snapshots for audit and historical queries
   - Bi-temporal modeling: valid time (business effective) and transaction time (system recorded)
   - Version comparison and change delta generation
   - Historical code lookups for trade date-based processing
   - Rollback capabilities for erroneous code updates
5. Integration patterns for consuming systems:
   - REST API design for code lookups and bulk downloads
   - Event notification design (code change events)
   - Cache management guidelines for consuming systems
   - Fallback procedures when reference data hub is unavailable
   - Migration playbook for onboarding systems from local to centralized codes

Include API specifications, data models, distribution architecture diagrams, and migration playbooks.
```

---

### Prompt 4: Reference Data Integration Across Systems

```
You are a DAMA-DMBOK2 integration architect specializing in reference data. Design the reference data integration strategy for GlobalTrade's 47 systems.

Context:
- GlobalTrade Country-Currency-Codes Dataset: centralized reference data hub being implemented, need to integrate with 47 consuming systems
- System landscape: 12 trading platforms, 8 settlement systems, 6 compliance systems, 5 risk engines, 4 reporting systems, 12 regional operations systems
- Technology mix: Java microservices, .NET monoliths, COBOL mainframes, SAP, Oracle EBS, custom Python services
- Integration challenges: mainframe systems only accept fixed-width files, some systems have hardcoded code values, 3 systems have no API capability
- Timeline: 18-month migration from distributed to centralized reference data

Deliverables:
1. Integration assessment and strategy:
   - System-by-system integration capability assessment (API, file, message, database)
   - Reference data consumption pattern analysis for each system
   - Integration complexity scoring and prioritization
   - Phased migration plan: quick wins (API-ready systems) → moderate (message-capable) → complex (mainframe/hardcoded)
   - Risk assessment for each integration pathway
2. Integration pattern catalog:
   - Pattern 1: Real-time API integration (RESTful with caching)
   - Pattern 2: Event-driven push (Kafka/MQ for near-real-time consumers)
   - Pattern 3: Batch file distribution (scheduled extracts for legacy systems)
   - Pattern 4: Database replication (for systems requiring local reference tables)
   - Pattern 5: Adapter/proxy for systems with hardcoded values (translation layer)
   - Selection criteria matrix for each pattern
3. Mainframe and legacy integration:
   - COBOL copybook generation from centralized reference data
   - Fixed-width file format specifications
   - Mainframe job scheduling integration
   - VSAM file update procedures
   - Legacy system testing strategy for reference data updates
4. Mapping and translation services:
   - Cross-system code mapping service design
   - Format translation rules (alpha-2 ↔ alpha-3 ↔ numeric country codes)
   - Custom code extension management (internal codes mapped to standard codes)
   - Semantic mapping for systems using different code semantics
   - Mapping validation and reconciliation procedures
5. Integration testing and validation:
   - Integration test framework for reference data distribution
   - End-to-end reconciliation process (hub → distribution → consuming system)
   - Regression testing for code updates across all systems
   - Performance testing for high-volume code lookups
   - Failover and disaster recovery testing for reference data services

Include integration architecture diagrams, pattern decision trees, and migration runbooks.
```

---

### Prompt 5: Reference Data Change Management

```
You are a DAMA-DMBOK2 change management specialist for reference data. Design a reference data change management process for GlobalTrade.

Context:
- GlobalTrade Country-Currency-Codes Dataset: centralized hub managing ~500,000 codes distributed to 47 systems
- Change drivers: regulatory updates (WTO, customs authorities), geopolitical events (sanctions, country changes), business needs (new trade corridors, product lines), standard body updates (ISO revisions)
- Change volume: ~200 routine changes per quarter, plus 5-10 urgent/emergency changes per quarter
- Impact: a single tariff code change can affect thousands of active trades; a currency code change can impact settlement across multiple systems
- Recent failures: South Sudan country code addition took 45 days to propagate to all systems; Russia sanctions required emergency updates across 47 systems in 72 hours

Deliverables:
1. Change management framework:
   - Change classification: routine, significant, urgent, emergency
   - Change request template with impact assessment
   - Change approval workflow by classification level
   - Change calendar and blackout periods (quarter-end, regulatory deadlines)
   - Change advisory board composition and meeting cadence
2. Impact analysis methodology:
   - Automated impact analysis: which systems, processes, and trades are affected
   - Downstream dependency mapping for each code domain
   - Financial impact estimation for code changes
   - Compliance impact assessment (regulatory reporting, sanctions)
   - User notification and training impact assessment
3. Change execution procedures:
   - Routine changes: automated validation → auto-approve → scheduled propagation
   - Significant changes: impact analysis → stakeholder review → staged rollout → validation
   - Urgent changes: expedited review → parallel testing → rapid deployment → post-deployment validation
   - Emergency changes: immediate deployment authority → concurrent documentation → retrospective review
   - Rollback procedures for each change type
4. Communication and notification:
   - Stakeholder notification matrix by change type and impact
   - Advance notification schedules (30/14/7/1 day for planned changes)
   - Emergency notification protocol (SMS, email, Slack, phone tree)
   - Post-change confirmation and feedback collection
   - External stakeholder communication (trading partners, regulators)
5. Change tracking and lessons learned:
   - Change log with full audit trail
   - Change success metrics (propagation time, error rate, rollback rate)
   - Post-change review process for significant/emergency changes
   - Lessons learned repository and process improvement
   - Annual change management effectiveness review

Include change request templates, impact analysis worksheets, communication templates, and change calendar.
```
