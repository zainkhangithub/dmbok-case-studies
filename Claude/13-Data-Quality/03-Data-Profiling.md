# Data Profiling
## Chapter 13: Data Quality — DAMA-DMBOK2

### Case Study: MigrationPro Legacy ERP Dataset
**Dataset:** MigrationPro Legacy ERP Dataset (15-year-old Oracle EBS with 4,000+ custom tables, 25M customer records, 180M transaction records, and 500+ custom reports being migrated to SAP S/4HANA for a $5B consumer goods company)
**Industry:** Consumer Packaged Goods (CPG)
**Scenario:** MigrationPro Foods is a $5B CPG company operating in 30 countries with 200 brands. Their 15-year-old Oracle E-Business Suite (EBS) has accumulated massive technical debt — 4,000+ custom tables beyond standard Oracle EBS, undocumented data transformations, and significant data quality issues hidden by compensating application logic. Before migrating to SAP S/4HANA (a $200M program), the CIO mandates comprehensive data profiling to understand what's actually in the legacy system, identify data quality risks that could derail migration, and determine which data is worth migrating versus archiving. Previous migration attempts at two subsidiaries failed due to "data surprises" discovered too late, costing $15M in delays.

---

### Prompt 1: Data Profiling Strategy for ERP Migration

```
You are a DAMA-DMBOK2 data profiling specialist for ERP migration. Design the data profiling strategy for MigrationPro Foods' Oracle EBS to SAP S/4HANA migration.

Context:
- MigrationPro Legacy ERP Dataset: Oracle EBS R12, 15 years of data, 4,000+ custom tables, 25M customers, 180M transactions
- Migration target: SAP S/4HANA (greenfield implementation with selective data migration)
- Profiling objectives: understand data landscape, assess quality risks, determine migration scope, identify archival candidates
- Timeline: 12-week profiling phase before migration design begins
- Systems: Oracle EBS (core ERP), Oracle BI Publisher (reporting), custom Oracle APEX applications, 50+ interfacing systems
- Data volumes: 12TB total database, growing 2TB/year

Deliverables:
1. Profiling scope and approach:
   - Profiling tiers:
     - Tier 1 (Comprehensive): Core ERP modules being migrated — AR, AP, GL, INV, OM, PO, HR, MFG
       - All standard and custom tables profiled
       - Column-level statistics for all fields
       - Cross-table relationship analysis
       - Business rule discovery
     - Tier 2 (Targeted): Supporting modules — Projects, Fixed Assets, Cash Management, Quality
       - Key transaction and master data tables profiled
       - Relationship mapping to Tier 1 tables
     - Tier 3 (Discovery): Custom tables and interfaces
       - Existence cataloging: what's there, row counts, last update dates
       - Selective deep profiling based on migration relevance
     - Tier 4 (Archival candidates): Historical/inactive data
       - Volume analysis, last access dates, retention requirements
   - Profiling approach by data category:
     - Master data (customers, vendors, items, GL accounts): full profiling, migration candidate
     - Transactional data (orders, invoices, payments, journal entries): selective profiling, partial migration
     - Reference data (lookups, codes, calendars): full profiling, must migrate
     - Configuration data (setups, profiles, flexfields): document, recreate in SAP
     - Historical data (closed periods, completed transactions): archive candidate profiling
2. Profiling tool selection and configuration:
   - Primary profiling tool: Informatica Data Quality (enterprise license)
     - Configuration: connect to Oracle EBS production replica
     - Automated column profiling for all tables
     - Relationship discovery
     - Data quality rules for common patterns
   - Secondary tools:
     - Python (pandas, ydata-profiling): custom analysis, statistical modeling, visualization
     - Oracle SQL: database-specific profiling (optimizer statistics, execution plans)
     - Great Expectations: automated expectation generation from profiling results
   - Profiling infrastructure:
     - Dedicated profiling server: Oracle replica for read-only access (no production impact)
     - Profiling results database: PostgreSQL for storing all profiling metrics
     - Visualization: Jupyter notebooks for analysis, Power BI for stakeholder dashboards
3. Oracle EBS-specific profiling considerations:
   - Flexfield analysis:
     - Descriptive flexfields (DFF): profile all ATTRIBUTE1-15 columns across key tables
     - Key flexfields (KFF): profile segment combinations (Chart of Accounts, Item Categories)
     - Document usage patterns: which flexfields are actively used vs empty
   - Multi-org complexity:
     - Profile by operating unit: quality may vary significantly across OUs/countries
     - OU-specific customizations: different business rules per country
     - Intercompany data: profile IC transactions and balances
   - Oracle EBS-specific data patterns:
     - WHO columns (CREATED_BY, CREATION_DATE, LAST_UPDATED_BY, LAST_UPDATE_DATE)
     - Status columns: profile lifecycle states (open/closed/cancelled)
     - Oracle concurrent program data: identify orphaned request data
     - Soft-deleted records: ENABLED_FLAG = 'N', END_DATE_ACTIVE populated
   - Custom table analysis:
     - Identify which custom tables have standard EBS equivalents
     - Profile custom table relationships to standard tables
     - Assess migration options: map to SAP, Z-table, archive, or discard
4. Migration-specific profiling outputs:
   - Data migration fit-gap analysis:
     - Source field → SAP target field mapping feasibility
     - Data type compatibility (Oracle → SAP HANA data type mapping)
     - Value domain mapping: Oracle lookup codes → SAP domain values
     - Truncation risk: Oracle field lengths vs SAP field lengths
   - Data volume planning:
     - Volume by table, by year, by status (active/closed/cancelled)
     - Migration volume estimates: what moves, what's archived, what's discarded
     - Historical data cutoff recommendation (e.g., migrate 5 years, archive 10 years, purge 15+)
   - Data cleansing requirements:
     - Issues that must be fixed before migration (blocker issues)
     - Issues that can be fixed during migration (transformation rules)
     - Issues that will be resolved by SAP S/4HANA's design (eliminated by new data model)
5. Profiling execution plan:
   - Week 1-2: Setup, connect tools, extract metadata (table list, column definitions, row counts)
   - Week 3-5: Tier 1 comprehensive profiling (core ERP modules)
   - Week 6-7: Tier 2 targeted profiling (supporting modules)
   - Week 8-9: Tier 3 discovery profiling (custom tables, interfaces)
   - Week 10: Tier 4 archival candidate analysis
   - Week 11: Cross-system relationship analysis and findings synthesis
   - Week 12: Report preparation, stakeholder presentations, migration design input
   - Resource plan: 3 profiling analysts, 1 Oracle EBS SME, 1 SAP migration SME

Include profiling project plan, Oracle EBS table inventory template, profiling rule configurations, and migration assessment framework.
```

---

### Prompt 2: Master Data Profiling

```
You are a DAMA-DMBOK2 data profiling analyst for ERP migration. Execute comprehensive master data profiling for MigrationPro Foods' customer, vendor, item, and GL master data.

Context:
- MigrationPro Legacy ERP Dataset: Oracle EBS R12
- Master data volumes:
  - Customers (HZ_PARTIES/HZ_CUST_ACCOUNTS): 25M party records, 8M customer accounts
  - Vendors (AP_SUPPLIERS/AP_SUPPLIER_SITES): 120K vendors, 350K vendor sites
  - Items (MTL_SYSTEM_ITEMS_B): 500K items across 15 inventory organizations
  - GL Accounts (GL_CODE_COMBINATIONS): 85K code combinations, 12-segment chart of accounts
- Migration challenge: SAP S/4HANA Business Partner (BP) model merges customers and vendors

Deliverables:
1. Customer master profiling (TCA model):
   - HZ_PARTIES profiling:
     - Party types distribution: Organization, Person, Group (expected for CPG: B2B retailers + B2C consumers)
     - Party name analysis: standardization issues, abbreviations, special characters, duplicates
     - Party status: Active vs inactive parties, party status distribution
     - Address analysis (HZ_LOCATIONS + HZ_PARTY_SITES): completeness, validity, duplicate addresses
     - Contact points (HZ_CONTACT_POINTS): email validity, phone format, primary contact designation
   - HZ_CUST_ACCOUNTS profiling:
     - Account number uniqueness and format analysis
     - Account status: active, inactive, suspended — distribution and activity for inactive accounts
     - Account hierarchy: parent-child relationships, depth analysis
     - Profile class distribution and payment terms analysis
   - Duplicate analysis:
     - Potential duplicate parties: fuzzy name + address matching
     - Duplicate quantification: estimated duplicate rate with confidence levels
     - Duplicate impact: orders/invoices spread across duplicate records
   - Migration relevance:
     - Active customers (ordered in last 3 years): migrate fully
     - Dormant customers (3-7 years inactive): migrate header, archive transactions
     - Inactive customers (7+ years): archive only
     - Volume by category for migration planning
2. Item master profiling:
   - MTL_SYSTEM_ITEMS_B analysis:
     - Item status: active, inactive, obsolete — distribution by inventory org
     - Item type: finished goods, raw materials, packaging, MRO — distribution
     - Category assignment: item categories completeness and consistency across orgs
     - UOM analysis: primary UOM distribution, conversion factor validity
     - Item attribute completeness: weight, volume, shelf life, lead time — null rates
   - Cross-organization consistency:
     - Items shared across inventory orgs: are attributes consistent?
     - Org-specific customizations: different descriptions, categories, or attributes by org
     - Master org alignment: is the master org the source of truth?
   - Item-customer relationships:
     - Sales catalog assignments: which items available to which customers?
     - Pricing: list prices, customer-specific pricing, currency issues
     - Item substitution and cross-reference data
   - Migration implications:
     - SAP material type mapping: Oracle item type → SAP material type
     - SAP plant assignment: Oracle inventory org → SAP plant mapping
     - Attribute mapping feasibility: Oracle flexfields → SAP characteristics
3. Vendor master profiling:
   - AP_SUPPLIERS analysis:
     - Vendor name standardization issues
     - Tax ID completeness and format validity
     - Vendor type distribution (trade, employee, one-time)
     - Inactive vendor percentage (never used, inactive for 3+ years)
   - AP_SUPPLIER_SITES analysis:
     - Site purpose: pay, purchasing, RFQ — distribution
     - Address quality: completeness, format, country-specific validation
     - Payment method: check, EFT, wire — distribution and completeness of banking details
     - Tax withholding setup completeness
   - Customer-vendor overlap:
     - Vendors who are also customers (important for SAP BP merge)
     - Name/address matching between HZ_PARTIES and AP_SUPPLIERS
     - Conflict potential: same entity as both customer and vendor in SAP BP
4. GL account profiling:
   - GL_CODE_COMBINATIONS analysis:
     - Segment structure: 12 segments — purpose and value set analysis per segment
     - Active combinations: enabled vs disabled, used in current period vs historical only
     - Natural account analysis: distribution across asset, liability, equity, revenue, expense
     - Segment value completeness: all required segments populated
   - Account usage analysis:
     - Accounts with journal entries in last fiscal year (active)
     - Accounts last used 1-3 years ago (candidates for inactivation)
     - Accounts never posted to (setup errors or future-use)
     - Average journal entries per account (identify over-used generic accounts)
   - Chart of Accounts migration implications:
     - SAP CoA design requirements (fewer segments, different structure)
     - Mapping complexity: 12 Oracle segments → SAP CoA + profit center + cost center + WBS
     - Historical balance migration: aggregate or detail level?
5. Cross-entity relationship profiling:
   - Customer-to-order-to-item relationships: completeness of transaction chains
   - Vendor-to-PO-to-item relationships: procurement data integrity
   - Item-to-BOM-to-routing relationships: manufacturing data completeness
   - GL integration: subledger-to-GL posting integrity (AR, AP, INV agree with GL)
   - Inter-entity duplicates: customers who are also vendors, items with multiple master records

Include Oracle SQL profiling queries, statistical analysis results, data quality scorecards per master data domain, and migration readiness assessment.
```

---

### Prompt 3: Transactional Data Profiling

```
You are a DAMA-DMBOK2 data profiling analyst for ERP migration. Profile transactional data for MigrationPro Foods' Oracle EBS migration.

Context:
- MigrationPro Legacy ERP Dataset: 180M transaction records across AR, AP, GL, OM, PO, INV modules
- Transaction data volumes:
  - Sales Orders (OE_ORDER_HEADERS_ALL): 45M orders over 15 years
  - Purchase Orders (PO_HEADERS_ALL): 12M POs
  - AP Invoices (AP_INVOICES_ALL): 30M invoices
  - AR Invoices (RA_CUSTOMER_TRX_ALL): 50M invoices
  - GL Journal Entries (GL_JE_HEADERS/LINES): 500M journal lines
  - Inventory Transactions (MTL_MATERIAL_TRANSACTIONS): 800M records
- Migration decision: migrate open/recent transactions, archive historical, transform to SAP format

Deliverables:
1. Order-to-cash (OTC) profiling:
   - Sales order profiling (OE_ORDER_HEADERS_ALL, OE_ORDER_LINES_ALL):
     - Order status distribution: booked, entered, closed, cancelled — by year
     - Open orders: how many orders are still open/active? Age analysis of open orders
     - Order type distribution: standard, return, internal
     - Order volume trends: orders per month/year (for volume estimation in SAP)
     - Line-level analysis: average lines per order, item concentration, pricing validity
     - Order-to-invoice linkage: % of orders with matching invoices
   - AR invoice profiling (RA_CUSTOMER_TRX_ALL):
     - Invoice status: open (unpaid), closed, credit memo, void
     - Aging analysis: open AR by aging bucket (current, 30, 60, 90, 120+)
     - Invoice type distribution: standard, credit, debit, deposit
     - Payment application: % of invoices with full/partial payment
     - Cross-reference integrity: every invoice links to valid customer and order
   - Receipts profiling (AR_CASH_RECEIPTS_ALL):
     - Receipt method distribution: check, EFT, credit card, cash
     - Unapplied receipts: amount and age of unmatched payments
     - On-account receipts: customer prepayments not applied
   - Migration decisions:
     - Open AR: must migrate (customers still owe money)
     - Closed AR (last 7 years): migrate for historical analysis and audit
     - Closed AR (7+ years): archive per retention policy
     - Open orders: migrate all, convert to SAP sales orders
2. Procure-to-pay (PTP) profiling:
   - Purchase order profiling (PO_HEADERS_ALL, PO_LINES_ALL):
     - PO status: approved, open, closed, cancelled — by year
     - Open POs: active POs with pending deliveries/invoices
     - PO type: standard, blanket, planned, contract
     - Three-way match analysis: PO → receipt → invoice match rates
     - PO change history: average revisions per PO, change reasons
   - AP invoice profiling (AP_INVOICES_ALL):
     - Invoice status: validated, approved, paid, cancelled, on hold
     - Holds analysis: type of holds, duration, resolution patterns
     - Duplicate invoice detection: same vendor + amount + date
     - Payment terms compliance: invoices paid within terms vs late
     - Prepayments and advances: outstanding prepayment balances
   - Payments profiling (AP_CHECKS_ALL):
     - Payment method distribution: check, EFT, wire, virtual card
     - Void/stopped payments: frequency and reasons
     - Payment run patterns: frequency, volume, amount
   - Migration decisions:
     - Open POs: migrate to SAP, convert to SAP PO format
     - Unpaid AP: must migrate (company still owes)
     - Paid AP (last 7 years): migrate for audit trail
     - Historical (7+ years): archive
3. General ledger profiling:
   - Journal entry profiling (GL_JE_HEADERS, GL_JE_LINES):
     - Source distribution: subledger (AR, AP, INV, FA) vs manual entries
     - Manual journal analysis: volume, users, patterns (month-end concentration)
     - Recurring journals: frequency, amount consistency
     - Statistical journal patterns: unusual amounts, round numbers, threshold patterns
     - Reversing entries: proper reversal patterns
   - Balance integrity:
     - Trial balance: debits = credits for every period
     - Subledger-to-GL reconciliation: AR/AP subledger totals match GL control accounts
     - Intercompany elimination: IC balances net to zero
     - Foreign currency: revaluation completeness, unrealized gain/loss patterns
   - Period analysis:
     - Posting patterns by period: concentration at month-end/quarter-end/year-end
     - Adjustment journals: post-close entries, audit adjustments
     - Open periods: improperly closed historical periods
   - Migration decision:
     - Open period balances: must migrate (current year activity)
     - Summary balances (historical): migrate period-end balances for 10 years
     - Detail journals (historical): archive, accessible on demand
4. Inventory and manufacturing profiling:
   - Inventory transactions (MTL_MATERIAL_TRANSACTIONS):
     - Transaction type distribution: receipt, issue, transfer, adjustment, cycle count
     - Volume trends: transactions per day/month by warehouse
     - Quantity integrity: negative on-hand analysis
     - Lot/serial control: completeness of lot/serial tracking
     - Costing integrity: standard cost vs actual cost variances
   - On-hand inventory (MTL_ONHAND_QUANTITIES):
     - Inventory value distribution by org, category, subinventory
     - Zero quantity/zero value items
     - Negative on-hand instances (data integrity issues)
     - Slow-moving/obsolete inventory identification
   - BOM and routing profiling:
     - BOM completeness: finished goods without BOMs
     - BOM depth: average levels, deepest BOMs
     - Routing steps: average operations, capacity calculations
     - Phantom assemblies and sub-assemblies
5. Data volume and archival analysis:
   - Data growth analysis:
     - Growth rate by module: records/year, TB/year
     - Active vs inactive data ratio (current year vs historical)
     - Data retention requirements by type (regulatory, business, operational)
   - Archival recommendation:
     - Migrate (active): open transactions, recent master data, current balances
     - Migrate (reference): last 5-7 years of closed transactions for analysis
     - Archive (accessible): 7-15 years for audit/legal retrieval
     - Purge (removable): 15+ years with no retention requirement
   - Volume estimates for SAP S/4HANA:
     - Estimated migrated data volume per module
     - SAP HANA memory requirements based on migrated data
     - Data load time estimates for cutover planning

Include Oracle SQL profiling queries, volume analysis charts, data flow diagrams, and migration/archive decision matrices.
```

---

### Prompt 4: Data Quality Profiling and Issue Discovery

```
You are a DAMA-DMBOK2 data quality profiling specialist. Discover and document hidden data quality issues in MigrationPro Foods' Oracle EBS.

Context:
- MigrationPro Legacy ERP Dataset: master and transactional profiling completed, now focusing on DQ issue discovery
- Known risk: previous migration attempts at subsidiaries failed due to undiscovered data quality issues
- Focus areas: business rule violations, referential integrity issues, temporal inconsistencies, orphaned data
- Goal: discover ALL significant DQ issues before migration design, preventing costly mid-migration surprises

Deliverables:
1. Business rule violation discovery:
   - Implicit business rules (not enforced by database constraints):
     - Orders with delivery dates before order dates
     - Invoices with amounts exceeding PO amounts beyond tolerance
     - Customers with credit limits but credit holds never applied
     - Items with negative standard costs
     - Vendors with active POs but "inactive" status
     - GL accounts with impossible balance combinations (negative asset, positive contra-asset)
   - Compensating logic discovery:
     - Application code that handles bad data (null checks, default substitution)
     - Reports that filter out bad records silently
     - Interfaces that skip records with errors (error logs as quality indicators)
     - Custom validation programs that correct data on-the-fly
   - Business rule documentation:
     - Catalog all discovered implicit rules
     - Classify: must enforce in SAP, nice-to-have, not applicable to new model
     - Identify rules that will be handled differently in SAP (system-enforced vs custom)
2. Referential integrity issues:
   - Foreign key analysis (not all enforced at DB level in Oracle EBS):
     - Orders referencing non-existent customers
     - Invoice lines referencing non-existent items
     - PO lines referencing non-existent vendors
     - GL journal lines with invalid account combinations
     - Inventory transactions with invalid organization references
   - Orphaned record detection:
     - Header records without lines (empty orders, invoices with no lines)
     - Lines without headers (orphaned after parent deletion)
     - Transactions without valid master data references
     - Workflow records for non-existent documents
   - Integrity impact assessment:
     - Which integrity issues will block SAP migration? (SAP enforces FK constraints)
     - Which can be corrected automatically (re-link to correct master data)?
     - Which require manual investigation and business decision?
3. Temporal inconsistency profiling:
   - Date logic violations:
     - Ship date before order entry date
     - Payment date before invoice date
     - Approval date after completion date
     - Start date > end date for any date range pair
     - Future dates in historical fields (CREATION_DATE in the future)
   - Sequence violations:
     - Documents numbered out of sequence
     - Period posting dates inconsistent with document dates
     - Approval timestamps out of expected workflow sequence
   - Temporal data gaps:
     - Missing dates in mandatory date fields (NULL dates requiring values)
     - Default dates used as placeholders (01-JAN-1900, 31-DEC-9999)
     - Timezone inconsistencies in multi-country data
4. Data anomaly detection:
   - Statistical anomalies:
     - Benford's Law analysis on financial amounts (detect manipulation patterns)
     - Outlier detection: transactions 3+ standard deviations from mean
     - Round number analysis: unusual concentration of round numbers (indicative of estimates/placeholders)
     - Duplicate amount patterns: same amount appearing suspiciously often
   - Pattern anomalies:
     - Sudden changes in data quality over time (what changed? system upgrade? process change?)
     - Seasonal patterns vs. actual data (inventory should follow seasonal demand)
     - User-specific quality issues (certain data entry users have higher error rates)
   - Structural anomalies:
     - Tables with unexpected row counts (much larger/smaller than expected)
     - Columns that are 100% NULL (unused fields, misconfigured features)
     - Columns with single value (constant columns providing no information)
     - Tables with no recent updates (potentially orphaned/abandoned)
5. DQ issue catalog and migration risk assessment:
   - Issue catalog format:
     - Issue ID, description, affected tables/columns, record count impacted
     - Severity: migration blocker, migration risk, migration nuisance, non-issue
     - Root cause (if determinable)
     - Recommended remediation: fix before migration, fix during migration, accept in SAP, archive
     - Effort estimate for remediation
   - Migration risk matrix:
     - High risk issues: could cause migration failure if not resolved
     - Medium risk issues: could cause data loss or post-migration problems
     - Low risk issues: cosmetic or edge cases
   - Summary report:
     - Total issues found: count by severity, by module, by data category
     - Top 20 critical issues requiring immediate attention
     - Estimated remediation effort (person-weeks)
     - Recommendation: proceed with migration, delay for remediation, or redesign approach

Include discovery SQL queries, anomaly detection Python scripts, issue catalog spreadsheet format, and migration risk assessment templates.
```

---

### Prompt 5: Profiling Automation and Continuous Monitoring

```
You are a DAMA-DMBOK2 data profiling automation engineer. Build automated profiling and continuous monitoring for MigrationPro Foods' ongoing data quality management.

Context:
- MigrationPro Legacy ERP Dataset: comprehensive profiling completed, issues cataloged, remediation in progress
- Need: ongoing profiling to prevent new issues during 18-month migration program + post-migration monitoring in SAP
- Technology: Great Expectations (pipeline profiling), Python (custom analysis), Airflow (orchestration), Grafana (monitoring)
- Scope: profile legacy Oracle EBS (until decommission) AND new SAP S/4HANA (as data loads begin)

Deliverables:
1. Automated profiling pipeline design:
   - Profiling pipeline architecture:
     - Data sources: Oracle EBS (JDBC), SAP HANA (ODBC), staging area (S3/Parquet)
     - Profiling engine: Great Expectations (rules-based) + Python (statistical analysis)
     - Orchestration: Apache Airflow DAGs for scheduling and dependency management
     - Results storage: PostgreSQL (profiling metrics), Elasticsearch (full profiling results)
     - Visualization: Grafana (real-time dashboards), Jupyter (ad-hoc analysis)
     - Alerting: PagerDuty (critical), Slack (informational), email (reports)
   - Profiling frequency:
     - Real-time: data validation on each ETL pipeline run
     - Daily: key metric profiling (row counts, null rates, value distributions for CDEs)
     - Weekly: comprehensive column profiling for all migration-scope tables
     - Monthly: full statistical profiling with anomaly detection
     - Ad-hoc: on-demand deep profiling for investigation
2. Great Expectations implementation:
   - Expectation suites by domain:
     - Customer master expectations:
       - expect_column_values_to_not_be_null(column='PARTY_NAME')
       - expect_column_values_to_match_regex(column='EMAIL_ADDRESS', regex=email_pattern)
       - expect_column_values_to_be_between(column='CREDIT_LIMIT', min=0, max=10000000)
       - expect_column_pair_values_A_to_be_greater_than_B(column_A='ACCOUNT_ESTABLISHED_DATE', column_B='PARTY_CREATION_DATE') ... negate
       - expect_compound_columns_to_be_unique(column_list=['PARTY_NAME', 'ADDRESS1', 'POSTAL_CODE'])
     - Order expectations:
       - expect_column_values_to_be_in_set(column='ORDER_STATUS', value_set=['ENTERED','BOOKED','CLOSED','CANCELLED'])
       - expect_column_values_to_not_be_null(column='ORDERED_DATE')
       - expect_column_pair_values_A_to_be_greater_than_B(column_A='REQUEST_DATE', column_B='ORDERED_DATE')
     - Financial expectations:
       - expect_table_row_count_to_be_between(min=180M, max=220M) — GL stability check
       - expect_column_values_to_be_between(column='ENTERED_DR', min=0)
       - expect_multicolumn_sum_to_equal(column_list=['ENTERED_DR','ENTERED_CR'], sum=0) — per journal
   - Checkpoint configuration:
     - Pre-migration staging validation: validate data in staging before SAP load
     - Post-migration validation: verify data in SAP matches source
     - Ongoing Oracle monitoring: detect quality changes in source during migration
   - Data docs generation:
     - Automated HTML reports after each profiling run
     - Historical comparison: this run vs last run, this month vs last month
     - Team notification: send profiling results summary to stakeholders
3. Statistical monitoring and anomaly detection:
   - Time-series profiling metrics:
     - Row count trends: detect unexpected volume changes (data loads, purges, duplications)
     - Null rate trends: detect increasing incompleteness
     - Distinct value trends: detect cardinality changes (new codes, consolidation)
     - Distribution stability: KL-divergence or KS-test comparing current vs historical distributions
   - Anomaly detection models:
     - Isolation Forest for multi-dimensional anomaly detection
     - ARIMA/Prophet for time-series metric anomaly detection
     - Z-score alerting for individual metric deviations
   - Alerting thresholds:
     - Warning: metric deviates >2σ from 30-day rolling mean
     - Critical: metric deviates >3σ or crosses absolute threshold
     - Emergency: metric indicates data loss or corruption (row count drops >10%)
4. Migration-specific monitoring:
   - Pre-migration quality gates:
     - Data must pass all expectations before migration load is triggered
     - Automated go/no-go decision for each migration object
     - Failed gate: quarantine data, notify migration team, await resolution
   - During-migration monitoring:
     - Source-to-target reconciliation: row counts, sum amounts, hash comparisons
     - Transformation validation: verify business rules applied correctly
     - Reject/error monitoring: track rejected records, investigate root causes
   - Post-migration validation:
     - SAP data profiling: verify data in SAP meets quality standards
     - Regression testing: business scenarios produce expected results with migrated data
     - User acceptance: business users validate key data sets
5. Profiling operations and sustainability:
   - Airflow DAG design:
     - dag_profiling_daily: lightweight CDEs, 5-minute runtime
     - dag_profiling_weekly: full column profiling, 2-hour runtime
     - dag_profiling_monthly: statistical analysis + anomaly detection, 8-hour runtime
     - dag_migration_validation: per-load validation, triggered by ETL completion
   - Profiling results management:
     - Results retention: 2 years of profiling history for trend analysis
     - Results API: programmatic access for downstream tools and dashboards
     - Results archival: monthly snapshots for long-term comparison
   - Team operations:
     - Daily: review alerts, investigate anomalies, update expectations
     - Weekly: profiling results review meeting (15 minutes)
     - Monthly: expectations tuning (reduce false positives, add new checks)
     - Quarterly: full profiling strategy review and optimization

Include Airflow DAG code, Great Expectations configuration YAML, Python anomaly detection scripts, and Grafana dashboard JSON.
```
