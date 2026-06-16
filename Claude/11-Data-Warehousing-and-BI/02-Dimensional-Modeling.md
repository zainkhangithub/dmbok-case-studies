# Dimensional Modeling
## Chapter 11: Data Warehousing and Business Intelligence — DAMA-DMBOK2

### Case Study: SalesForce CRM Analytics Dataset
**Dataset:** SalesForce CRM Analytics Dataset (sales pipeline, customer interactions, revenue forecasts, territory management, partner channel data across a B2B SaaS company with 50,000 accounts)
**Industry:** B2B SaaS
**Scenario:** CloudPlatform Inc. is a $2B B2B SaaS company selling enterprise software to 50,000 accounts through direct sales, inside sales, and 200 channel partners. Their Salesforce CRM contains 5 years of pipeline data (2M opportunities), 50M activity records, and complex revenue attribution across multi-touch sales cycles averaging 9 months. The VP of Sales cannot get consistent pipeline forecasts — three different reports show three different numbers — because dimensional modeling was never applied to CRM data, resulting in overlapping fact tables and inconsistent dimension hierarchies.

---

### Prompt 1: Star Schema Design

```
You are a DAMA-DMBOK2 dimensional modeling specialist for B2B SaaS. Design star schemas for CloudPlatform's CRM analytics.

Context:
- SalesForce CRM Analytics Dataset: 50,000 accounts, 2M opportunities, 50M activities, 200 channel partners
- Business processes to model: sales pipeline management, revenue forecasting, customer engagement, partner performance
- Current problems: 3 different pipeline reports with 3 different numbers, no standard definition of "qualified opportunity" or "won deal"
- Grain decisions needed: opportunity snapshot (daily), activity (individual event), revenue (monthly recognized), partner (quarterly performance)
- Sales cycle: average 9 months, multi-stakeholder, multiple product lines, hybrid pricing (subscription + usage + services)

Deliverables:
1. Enterprise bus matrix:
   - Business processes identified:
     - Pipeline management (opportunity lifecycle)
     - Revenue recognition (booking to revenue)
     - Customer engagement (activities and interactions)
     - Partner channel management (deal registration, referral, co-sell)
     - Forecasting (commit, best case, pipeline)
   - Conformed dimensions across all processes:
     - Date/Time, Account, Contact, Opportunity, Product, Sales Rep, Territory, Partner, Campaign
   - Bus matrix showing process × dimension intersections
   - Priority order for implementation
2. Sales pipeline star schema:
   - Fact table: fact_pipeline_snapshot (daily snapshot grain)
     - Grain: one row per opportunity per day
     - Measures: amount, weighted amount, expected revenue, days in stage, probability
     - Degenerate dimensions: opportunity ID, snapshot date
   - Fact table: fact_pipeline_event (transaction grain)
     - Grain: one row per pipeline stage change
     - Measures: amount change, stage duration, probability change
   - Key dimensions:
     - dim_opportunity: opportunity attributes, current stage, type, source
     - dim_account: account hierarchy (parent/child), industry, segment, tier, geography
     - dim_product: product line, SKU, pricing model (subscription/usage/services)
     - dim_sales_rep: rep hierarchy (rep → manager → VP → CRO), team, role
     - dim_territory: territory hierarchy (territory → region → area → global)
     - dim_date: calendar hierarchy, fiscal periods, quarter boundaries
   - Schema diagram with relationships
3. Revenue star schema:
   - Fact table: fact_revenue (monthly grain)
     - Grain: one row per account per product per month
     - Measures: ARR, MRR, new booking, expansion, contraction, churn, net retention
   - Fact table: fact_booking (transaction grain)
     - Grain: one row per deal closed
     - Measures: TCV, ACV, discount %, services amount, implementation fee
   - Revenue-specific dimensions:
     - dim_revenue_type: new, expansion, renewal, contraction, churn
     - dim_contract: term length, billing frequency, payment terms
     - dim_pricing_model: subscription tiers, usage-based, hybrid
   - Revenue recognition rules modeled as dimension attributes
4. Customer engagement star schema:
   - Fact table: fact_activity (transaction grain)
     - Grain: one row per activity (email, call, meeting, demo)
     - Measures: duration, attendee count, follow-up flag, sentiment score
   - Fact table: fact_engagement_score (periodic snapshot)
     - Grain: one row per account per week
     - Measures: engagement score, activity count, response rate, days since last touch
   - Engagement dimensions:
     - dim_activity_type: email, call, meeting, demo, webinar, event
     - dim_channel: inbound, outbound, digital, in-person, partner-assisted
     - dim_campaign: campaign hierarchy, campaign type, campaign status
5. Physical design considerations:
   - Indexing strategy for each fact and dimension table
   - Partitioning: fact tables by date (monthly partitions)
   - Aggregation tables: weekly/monthly pipeline summaries
   - Materialized views for common join patterns
   - Query performance optimization for typical BI queries
   - Estimated storage and growth projections

Include star schema diagrams, DDL scripts, sample queries, and physical design specifications.
```

---

### Prompt 2: Slowly Changing Dimensions

```
You are a DAMA-DMBOK2 dimensional modeling expert for B2B SaaS. Design the slowly changing dimension strategy for CloudPlatform's CRM analytics warehouse.

Context:
- SalesForce CRM Analytics Dataset: dimensions change frequently in a dynamic sales environment
- Account dimension: accounts change segment (SMB→Mid-Market→Enterprise), industry reclassification, parent company changes (M&A), territory reassignment
- Sales rep dimension: reps change territories quarterly, get promoted, change teams, leave the company
- Product dimension: pricing changes, new products launched, products bundled/unbundled, products sunset
- Territory dimension: territories realigned annually, regions merged/split, new geographies added
- Critical requirement: year-over-year pipeline comparison must show "what territory was this account in THEN vs NOW"

Deliverables:
1. SCD type classification by dimension:
   - Account dimension SCD analysis:
     - Type 1 (overwrite): phone number, email, website — no history needed
     - Type 2 (new row): segment, territory assignment, parent company — full history required
     - Type 3 (new column): industry — keep previous and current
     - Type 6 (hybrid 1+2+3): account tier — current value everywhere + historical tracking
   - Sales rep dimension SCD analysis:
     - Type 1: personal details
     - Type 2: territory, team, manager — track historical assignment for quota attribution
     - Employment status: active/inactive with effective dates
   - Product dimension SCD analysis:
     - Type 2: pricing tier changes, product name changes
     - Type 1: description updates, minor attribute changes
   - Territory dimension SCD analysis:
     - Type 2: full history (annual territory realignment must be trackable)
   - Decision rationale for each SCD type selection
2. Type 2 SCD implementation:
   - Surrogate key strategy:
     - Auto-incrementing surrogate keys for all dimensions
     - Natural key preservation for cross-system reference
     - Surrogate key lookup patterns for ETL
   - Effective dating:
     - effective_date, expiry_date, is_current_flag for each versioned row
     - Date handling for simultaneous changes
     - Gap-free date coverage validation
   - ETL design for Type 2 processing:
     - Change detection: hash comparison on tracked columns
     - Insert new row + expire old row (atomic operation)
     - Batch processing for bulk changes (territory realignment: 50K accounts)
     - Error handling for retroactive changes
3. Mini-dimension and outrigger patterns:
   - Account demographics mini-dimension:
     - Rapidly changing attributes: engagement score, health score, activity level
     - Mini-dimension design: score bands → small dimension with fixed rows
     - Fact table reference to both main dimension and mini-dimension
   - Sales rep performance outrigger:
     - Quarterly quota, attainment %, rank — changes every quarter
     - Outrigger connected to main sales rep dimension
   - Design trade-offs: storage, query complexity, ETL complexity
4. Point-in-time and as-of reporting:
   - Historical comparison queries:
     - "Show pipeline by territory as-of Q1 last year vs Q1 this year"
     - "Show account count by segment over last 8 quarters"
     - "Show rep performance before and after territory change"
   - Query patterns for point-in-time joins:
     - Fact date between dimension effective_date and expiry_date
     - Performance optimization for range joins
     - View layer to simplify point-in-time queries for business users
   - Snapshot fact tables for simplified historical analysis
5. Testing and validation:
   - SCD processing validation:
     - Row count validation (expected new versions per load)
     - Effective date continuity checks (no gaps, no overlaps)
     - Surrogate key integrity validation
     - Natural key → current surrogate key mapping validation
   - Historical accuracy testing:
     - Point-in-time query validation against source system historical data
     - Regression testing for SCD ETL changes
     - Edge case testing: same-day changes, retroactive corrections, batch realignments
   - Performance testing:
     - Point-in-time join performance on large fact tables
     - SCD processing time for bulk changes (territory realignment)
     - Query performance impact of Type 2 dimension growth

Include SCD design specifications, ETL logic diagrams, SQL examples, and test cases.
```

---

### Prompt 3: Complex Fact Table Design

```
You are a DAMA-DMBOK2 dimensional modeling expert for B2B SaaS. Design complex fact tables for CloudPlatform's CRM analytics.

Context:
- SalesForce CRM Analytics Dataset: need to model complex business processes with multiple fact types
- Challenges: multi-product deals with split attribution, recurring revenue with expansion/contraction, multi-touch marketing attribution, partner co-sell commission splitting
- Revenue complexity: $2B annual revenue across subscription ($1.4B), usage-based ($400M), and services ($200M) with complex recognition rules
- Pipeline complexity: opportunities can have multiple products, multiple line items, installment schedules, and mid-deal changes

Deliverables:
1. Transaction fact table design:
   - fact_opportunity_line_item:
     - Grain: one row per line item per opportunity
     - Measures: quantity, unit price, total price, discount %, net amount, ARR impact
     - Multi-product opportunity handling: bridge table for opportunity-to-product
     - Line item lifecycle tracking: created, modified, won, lost amounts
   - fact_booking:
     - Grain: one row per closed deal
     - Measures: TCV, ACV, ARR, discount, implementation services, split amounts
     - Attribution: primary rep, overlay rep, partner, SDR — with allocation percentages
     - Revenue allocation fact (allocating booking across revenue recognition periods)
   - Design patterns for multi-valued dimensions (multiple reps per deal)
2. Periodic snapshot fact tables:
   - fact_pipeline_weekly_snapshot:
     - Grain: one row per opportunity per week
     - Measures: amount, weighted amount, stage, probability, age, velocity
     - Semi-additive measures handling (amount is semi-additive across time)
     - Pipeline coverage ratio calculation (pipeline ÷ quota)
   - fact_arr_monthly_snapshot:
     - Grain: one row per account per product per month
     - Measures: starting ARR, new, expansion, contraction, churn, ending ARR
     - Net revenue retention calculation design
     - Cohort analysis support (month of acquisition as analysis dimension)
   - Snapshot management: ETL process, storage optimization, query patterns
3. Accumulating snapshot fact tables:
   - fact_sales_cycle:
     - Grain: one row per opportunity (evolves over lifecycle)
     - Milestone dates: created, qualified, demo, proposal, negotiation, closed
     - Milestone durations: days between each stage
     - Date dimension role-playing: created_date_key, qualified_date_key, closed_date_key
     - Lag measures: time to qualify, time to demo, total cycle length
   - fact_customer_lifecycle:
     - Grain: one row per customer (evolves over lifecycle)
     - Milestones: first touch, qualified lead, first deal, expansion, renewal, churn
     - Lifetime value accumulation
   - Update patterns and ETL design for accumulating snapshots
4. Factless fact tables:
   - fact_quota_assignment:
     - Grain: one row per rep per territory per quarter
     - Tracking: which reps are assigned to which territories for which quarters
     - Used for: coverage analysis, quota vs. pipeline comparison
   - fact_campaign_target:
     - Grain: one row per account per campaign
     - Tracking: which accounts were targeted by which campaigns
     - Used for: campaign effectiveness analysis (targeted vs. responded)
   - fact_product_eligibility:
     - Grain: one row per account per product
     - Tracking: which accounts are eligible for which products
     - Used for: whitespace analysis, cross-sell opportunity identification
5. Aggregate fact tables and OLAP design:
   - Pre-aggregated fact tables:
     - fact_pipeline_monthly_summary: by territory, segment, product line
     - fact_revenue_quarterly_summary: by region, product, channel
     - fact_activity_weekly_summary: by rep, account tier, activity type
   - Aggregation navigation design (aggregate-aware queries)
   - Materialized view strategy for common aggregations
   - OLAP cube design for pipeline and revenue analysis
   - Performance comparison: detail queries vs. aggregate queries

Include fact table DDL, ETL logic, sample queries for each fact type, and performance analysis.
```

---

### Prompt 4: Conformed Dimensions Across Business Areas

```
You are a DAMA-DMBOK2 dimensional modeling expert for B2B SaaS. Design conformed dimensions that work across all business areas for CloudPlatform.

Context:
- SalesForce CRM Analytics Dataset: multiple business areas need shared dimensional views
- Business areas: sales (pipeline, quota), marketing (campaigns, leads), customer success (health, retention), finance (revenue, billing), partner channel (deal registration, commissions)
- Dimension conflict examples: marketing defines "customer" as anyone with an account, sales defines it as accounts with active opportunities, customer success defines it as accounts with active subscriptions
- Hierarchy conflicts: sales territories vs marketing regions vs customer success pods vs finance reporting units
- Data sources: Salesforce (sales), Marketo (marketing), Gainsight (customer success), NetSuite (finance), PartnerStack (channel)

Deliverables:
1. Conformed customer/account dimension:
   - Universal account definition resolving business area conflicts:
     - Account types: prospect, customer, former customer, partner, competitor
     - Each business area's view derived via status flags and filters
   - Account hierarchy:
     - Legal hierarchy: ultimate parent → parent → subsidiary → division
     - Sales hierarchy: named account → territory → region → area
     - Customer success hierarchy: portfolio → pod → CSM assignment
     - Financial hierarchy: billing entity → revenue entity
   - Account attributes by business area:
     - Sales: segment, tier, territory, rep assignment, pipeline value
     - Marketing: persona, engagement score, lead source, MQL/SQL status
     - CS: health score, NPS, adoption score, renewal date, risk level
     - Finance: ARR, billing terms, payment status, credit limit
   - Conformed account ID strategy across all source systems
2. Conformed date/time dimension:
   - Calendar hierarchy: day → week → month → quarter → year
   - Fiscal calendar: fiscal month, fiscal quarter, fiscal year (non-calendar fiscal year Feb-Jan)
   - Sales-specific attributes: quota period, forecast week, pipeline snapshot date
   - Marketing-specific attributes: campaign season, event calendar, planning period
   - Finance-specific attributes: close period, accrual period, billing cycle
   - Relative date attributes: days ago, weeks ago, trailing 12 months flag
   - Holiday and business day indicators
3. Conformed product dimension:
   - Universal product model:
     - Product hierarchy: product family → product line → product → edition → add-on
     - Pricing model attributes: subscription, usage-based, one-time, hybrid
     - Product lifecycle: beta, GA, mature, end-of-sale, end-of-life
   - Business area product views:
     - Sales: sellable products, price books, discount schedules
     - Marketing: product messaging, competitive positioning
     - CS: implemented products, adoption metrics, feature utilization
     - Finance: revenue recognition rules, billing SKUs
   - Product mapping across systems (Salesforce product ↔ NetSuite item ↔ product catalog)
4. Conformed geography dimension:
   - Geographic hierarchy: country → state/province → metro area → postal code
   - Sales territory overlay (geography → territory mapping, many-to-many)
   - Marketing region overlay (geography → marketing region)
   - Compliance region (GDPR, CCPA jurisdiction mapping)
   - Currency and timezone association
   - Multi-use: account location, contact location, partner location
5. Dimension conformance governance:
   - Conformed dimension management process:
     - Change request: any business area can propose changes
     - Impact analysis: changes assessed across all consuming business areas
     - Approval: cross-functional dimensional modeling committee
     - Implementation: coordinated release across all data marts
   - Dimension versioning and release management
   - Business glossary integration (dimension attributes mapped to business terms)
   - Conformance testing: automated checks that all marts use conformed dimensions
   - Conflict resolution process when business areas disagree on definitions

Include conformed dimension specifications, hierarchy diagrams, cross-reference tables, and governance procedures.
```

---

### Prompt 5: Dimensional Model Testing and Validation

```
You are a DAMA-DMBOK2 data warehouse testing specialist for B2B SaaS. Design the dimensional model testing and validation framework for CloudPlatform.

Context:
- SalesForce CRM Analytics Dataset: star schemas and conformed dimensions designed, now need comprehensive testing
- Testing scope: 12 fact tables, 15 dimension tables, 5 aggregate tables, 50+ ETL pipelines
- Validation requirements: numbers must match Salesforce CRM (source of truth for pipeline), NetSuite (source of truth for revenue), business users have zero tolerance for discrepancies
- Historical issue: a $50M pipeline discrepancy between warehouse and Salesforce was not detected for 3 months, causing a loss of trust
- Testing cadence: daily automated validation, weekly business review, monthly full reconciliation

Deliverables:
1. Data model testing framework:
   - Structural testing:
     - Primary key uniqueness for all fact and dimension tables
     - Foreign key referential integrity (every fact FK exists in dimension)
     - Not-null constraints on required columns
     - Data type validation (amounts are numeric, dates are valid, codes are valid)
     - Grain verification: no duplicate rows at declared grain
   - Content testing:
     - Record count reconciliation: source → staging → warehouse
     - Amount reconciliation: sum of pipeline in Salesforce = sum in fact table
     - Dimension completeness: all source records represented in dimensions
     - Historical data accuracy: spot-check historical snapshots against source backups
   - Relationship testing:
     - Dimension hierarchy integrity (child → parent is many-to-one)
     - Conformed dimension consistency across fact tables
     - Bridge table completeness for many-to-many relationships
2. ETL pipeline testing:
   - Unit testing per pipeline:
     - Transformation correctness: input → expected output for each rule
     - SCD processing: Type 2 creates new row, Type 1 overwrites, hybrid works correctly
     - Null handling: missing values processed per specification
     - Edge cases: duplicate source records, late-arriving data, retroactive changes
   - Integration testing:
     - End-to-end pipeline: source extract → transform → load → validate
     - Cross-pipeline dependency testing (dimension load before fact load)
     - Error handling: pipeline behavior on bad data, partial failures
     - Recovery testing: restart from checkpoint after failure
   - Performance testing:
     - Pipeline execution time within SLA (nightly window)
     - Incremental load performance (daily deltas)
     - Full refresh performance (initial load or recovery)
3. Business rule validation:
   - Pipeline business rules:
     - Opportunity amount = sum of line item amounts
     - Weighted pipeline = amount × probability
     - Pipeline coverage = pipeline ÷ quota
     - Stage-to-stage conversion rates
   - Revenue business rules:
     - Ending ARR = starting ARR + new + expansion - contraction - churn
     - Net revenue retention = ending ARR from existing customers ÷ starting ARR
     - Revenue recognition aligned with ASC 606 rules
   - Attribution business rules:
     - Multi-touch attribution percentages sum to 100%
     - Partner commission calculations match contractual terms
   - Each rule validated daily with automated tests
4. Reconciliation framework:
   - Source-to-warehouse reconciliation:
     - Daily: pipeline total in Salesforce vs. fact_pipeline_snapshot
     - Daily: revenue in NetSuite vs. fact_revenue
     - Weekly: activity counts in Salesforce vs. fact_activity
     - Monthly: full cross-system reconciliation (all measures, all dimensions)
   - Reconciliation break resolution:
     - Automated break detection and classification
     - Break investigation workflow (data quality issue vs. ETL bug vs. timing)
     - Break resolution tracking and root cause documentation
     - Acceptable variance thresholds (<0.01% for financial, <1% for operational)
   - Reconciliation dashboard: daily status, trend analysis, break aging
5. Ongoing validation and monitoring:
   - Automated daily validation suite:
     - 200+ automated test cases run after each ETL cycle
     - Test result dashboard with pass/fail/warning status
     - Alerting for critical test failures (pipeline blocking)
     - Historical test result trending
   - User acceptance testing process:
     - Business user validation checklist for new models
     - Report comparison: new model vs. legacy report output
     - Sign-off process for production release
   - Continuous improvement:
     - Test coverage metrics (% of tables, % of columns, % of business rules)
     - False positive reduction (test tuning)
     - New test case creation from production incidents
     - Quarterly test suite review and optimization

Include test case catalogs, reconciliation templates, automated test scripts, and validation dashboards.
```
