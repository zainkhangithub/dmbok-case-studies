# Data Governance Metrics
## Chapter 3: Data Governance — DAMA-DMBOK2

### Case Study: RetailChain Inventory Dataset
**Dataset:** RetailChain Inventory Dataset (product SKUs, warehouse stock levels, store inventory counts, purchase orders, vendor shipments, demand forecasts, shrinkage records across 1,200 retail stores and 8 distribution centers)
**Industry:** Retail / Supply Chain
**Scenario:** RetailChain operates 1,200 stores with 8 distribution centers managing 150,000 SKUs. The data governance program was launched 18 months ago but struggles to demonstrate business value. Inventory accuracy is 82% (industry benchmark: 95%), resulting in $120M annual losses from stockouts, overstock, and shrinkage. Leadership demands quantifiable proof that data governance investments are delivering results.

---

### Prompt 1: Design Data Governance KPI Framework

```
You are a DAMA-DMBOK2 data governance metrics expert. Design a comprehensive KPI framework for RetailChain's data governance program.

Context:
- RetailChain Inventory Dataset: 150,000 SKUs, 1,200 stores, 8 DCs, 82% inventory accuracy
- Governance program: 18 months old, $3M annual investment, 15 FTEs
- Business pressure: prove governance ROI or face budget cuts
- Current metrics: only tracking data quality scores, no business value linkage
- $120M annual losses attributed to poor data quality (stockouts, overstock, shrinkage)

Deliverables:
1. Multi-layered KPI framework:
   - Strategic KPIs (for board/C-suite):
     - Data governance ROI (investment vs. quantified value delivered)
     - Business outcome improvement attributable to governance
     - Risk reduction metrics (compliance, operational)
     - Data maturity score progression
   - Tactical KPIs (for governance council):
     - Data quality scores by domain (product, inventory, supplier, customer)
     - Policy compliance rates across stores and DCs
     - Stewardship effectiveness metrics
     - Issue resolution velocity and backlog
   - Operational KPIs (for data stewards):
     - Daily data quality monitoring scores
     - Data issue volume, classification, and resolution
     - Data standard compliance by system and process
     - Stewardship activity completion rates
2. Business value KPIs:
   - Inventory accuracy improvement → dollar impact
   - Stockout reduction → revenue recovery
   - Overstock reduction → carrying cost savings
   - Shrinkage detection improvement → loss prevention
   - Supplier data quality → procurement efficiency
   - Product data quality → e-commerce conversion
3. Each KPI specification:
   - Name, ID, description
   - Business question it answers
   - Calculation formula with specific data sources
   - Baseline value, current value, target value
   - Measurement frequency and responsible owner
   - Visualization recommendation (gauge, trend, comparison)
4. KPI hierarchy and relationships:
   - How operational KPIs roll up to tactical and strategic
   - Leading vs. lagging indicator relationships
   - KPI dependencies and correlations
5. KPI governance:
   - KPI review and update cycle
   - KPI retirement criteria
   - Target-setting methodology
   - KPI data quality assurance

Include a complete KPI catalog with 30+ metrics, formulas, and target-setting rationale.
```

---

### Prompt 2: Build Data Governance Scorecard

```
You are a balanced scorecard expert for data governance. Build a comprehensive data governance scorecard for RetailChain.

Context:
- RetailChain Inventory Dataset: governance program needs structured performance reporting
- Audiences: board of directors (quarterly), executive team (monthly), governance council (bi-weekly), stewards (weekly)
- Need to balance: compliance metrics, quality metrics, value metrics, and culture metrics
- Multiple dimensions: by data domain, by geography (stores/DCs), by function, over time

Deliverables:
1. Balanced scorecard design:
   - Business Value perspective:
     - Revenue protected/recovered through data quality improvement
     - Cost savings from governance-enabled efficiency
     - Risk reduction value (compliance penalties avoided, operational risk reduced)
   - Stakeholder perspective:
     - Business user satisfaction with data quality and accessibility
     - Supplier satisfaction with data exchange processes
     - Executive confidence in data-driven decision making
   - Process perspective:
     - Data governance process efficiency (time to resolve issues, policy cycle time)
     - Data quality process maturity (automated vs. manual, proactive vs. reactive)
     - Integration maturity (governance embedded in business processes)
   - Capability perspective:
     - Governance team skills and capacity
     - Technology utilization and automation level
     - Data literacy across the organization
2. Scorecard views by audience:
   a) Board view: 5-7 strategic metrics with trend indicators
   b) Executive view: 12-15 metrics with drill-down to domain level
   c) Governance council view: 20+ metrics with root cause indicators
   d) Steward view: operational metrics by domain with actionable alerts
3. Scorecard calculation methodology:
   - Weighted composite scoring model
   - Color coding logic (red/yellow/green thresholds)
   - Trend indicators (improving, stable, declining)
   - Confidence levels for each metric
4. Scorecard operationalization:
   - Data sources for each metric
   - Automated data collection where possible
   - Manual data collection procedures where needed
   - Refresh frequency and data latency requirements
5. Scorecard communication:
   - Narrative interpretation guidelines (how to read and discuss the scorecard)
   - Action triggers (what actions are expected for each color status)
   - Improvement planning process linked to scorecard results
   - Scorecard presentation templates for each audience

Include visual mockups of scorecard designs for each audience level.
```

---

### Prompt 3: Quantify Data Governance Business Value

```
You are a data governance value quantification specialist. Create a comprehensive business value measurement methodology for RetailChain's governance program.

Context:
- RetailChain Inventory Dataset: 150,000 SKUs, 1,200 stores, known $120M annual losses from data quality issues
- Governance investment: $3M/year (people, tools, training)
- Need to prove: governance pays for itself and then some
- CFO requires standard financial analysis: ROI, NPV, payback period
- Challenge: attributing business improvements specifically to governance vs. other factors

Deliverables:
1. Value measurement methodology:
   - Direct value measurement:
     - Cost savings: reduced errors, eliminated rework, lowered operational costs
     - Revenue recovery: reduced stockouts, improved e-commerce conversion
     - Risk avoidance: compliance penalties avoided, fraud detection improvement
   - Indirect value measurement:
     - Decision quality improvement
     - Speed-to-insight improvement
     - Employee productivity gains
     - Customer satisfaction improvement
   - Attribution methodology: isolating governance contribution from other factors
2. Specific value calculations for RetailChain:
   a) Inventory accuracy improvement (82% → 95%):
      - Stockout revenue recovery: methodology and calculation
      - Overstock carrying cost reduction: methodology and calculation
      - Shrinkage detection improvement: methodology and calculation
      - Projected annual value: itemized and total
   b) Product data quality improvement:
      - E-commerce return rate reduction
      - Pricing error elimination
      - Planogram compliance improvement
   c) Supplier data quality improvement:
      - Procurement cycle time reduction
      - Invoice matching accuracy improvement
      - Vendor compliance improvement
3. Financial analysis:
   - 5-year cost-benefit model
   - ROI calculation with sensitivity analysis
   - NPV calculation at multiple discount rates
   - Payback period determination
   - Break-even analysis
4. Value tracking system:
   - Monthly value capture reporting
   - Value realization register (tracking each value item)
   - Before/after comparison methodology
   - Anecdotal evidence collection (qualitative value)
5. Value communication:
   - CFO-ready financial analysis presentation
   - Board value summary (1-page)
   - Department-specific value reports
   - Annual governance value report

Include complete financial models with realistic assumptions and sensitivity analysis.
```

---

### Prompt 4: Implement Governance Monitoring Dashboard

```
You are a data governance dashboard and reporting specialist. Implement a comprehensive governance monitoring dashboard for RetailChain.

Context:
- RetailChain Inventory Dataset: need real-time visibility into governance program health
- BI platform: Power BI (enterprise standard), with Snowflake as data platform
- Data sources: data quality tool (Informatica DQ), governance tool (Collibra), JIRA (issue tracking), ServiceNow (request management), HR system (steward roster)
- Audiences: CDO (daily), governance council (weekly), stewards (daily), business leaders (monthly)

Deliverables:
1. Dashboard architecture:
   - Data pipeline design: source systems → ETL → governance data mart → Power BI
   - Governance data model: metrics facts, dimension tables (domain, geography, time, role)
   - Refresh frequency: real-time for quality scores, daily for operational metrics, monthly for value metrics
   - Security model: role-based dashboard access
2. Dashboard pages design:
   a) Executive Summary:
      - Overall governance health score (composite)
      - Top 5 business value metrics
      - Critical alerts requiring attention
      - Maturity progression trend
   b) Data Quality Monitor:
      - Quality scores by domain (product, inventory, supplier, customer)
      - Quality trend over time with target lines
      - Quality by geography (store/DC heatmap)
      - Top quality issues with impact assessment
   c) Governance Operations:
      - Issue volume, resolution rate, aging
      - Policy compliance by function and geography
      - Stewardship activity tracker
      - Standard adoption progress
   d) Business Impact:
      - Inventory accuracy trend with financial impact
      - Stockout reduction with revenue recovery
      - Governance investment vs. value delivered
   e) Stewardship Performance:
      - Steward activity completion rates
      - Issue resolution by steward
      - Quality improvement by steward's domain
      - Training completion and certification status
3. Alert and notification system:
   - Critical quality threshold breach alerts
   - SLA violation notifications
   - Governance body meeting preparation reminders
   - Monthly report auto-generation and distribution
4. Self-service analytics:
   - Drill-down capabilities from summary to detail
   - Custom filtering by domain, geography, time period
   - Ad hoc analysis capabilities for governance analysts
   - Export and sharing functionality
5. Dashboard governance:
   - Dashboard change management process
   - Metric accuracy validation procedures
   - User feedback and improvement cycle
   - Dashboard adoption tracking

Include detailed Power BI page layouts, DAX measures for key calculations, and data model diagrams.
```

---

### Prompt 5: Benchmark and Mature Governance Program

```
You are a data governance maturity and benchmarking expert. Design a maturity advancement and benchmarking program for RetailChain.

Context:
- RetailChain Inventory Dataset: governance program at estimated maturity level 2.3 (of 5)
- Need to benchmark against retail industry peers and cross-industry leaders
- Goal: reach maturity level 3.5 within 2 years
- Must demonstrate continuous improvement trajectory to maintain executive support

Deliverables:
1. Maturity assessment framework:
   - Assessment dimensions (10 dimensions aligned with DAMA-DMBOK2):
     1. Governance leadership and organization
     2. Policy and standards maturity
     3. Data quality management
     4. Data architecture and modeling
     5. Metadata management
     6. Data security and privacy
     7. Data integration
     8. Reference and master data
     9. Analytics and BI
     10. Data culture and literacy
   - 5-level maturity scale for each dimension with detailed criteria
   - Assessment methodology: self-assessment + independent validation
   - Scoring rubric with evidence requirements
2. Benchmarking program:
   - Internal benchmarking: compare across stores, DCs, functions
   - Industry benchmarking methodology:
     - Retail industry governance benchmarks
     - Cross-industry governance benchmarks (financial services, healthcare)
   - Benchmark data sources: Gartner, Forrester, DAMA surveys, EDM Council DCAM
   - Benchmark report format and communication
3. Maturity improvement roadmap:
   - Current state: Level 2.3 detailed assessment by dimension
   - Target state: Level 3.5 requirements by dimension
   - Gap analysis by dimension
   - Improvement initiatives prioritized by:
     - Business impact
     - Effort and cost
     - Dependencies
     - Quick wins vs. long-term investments
4. Maturity-linked investment model:
   - Cost to advance each dimension by one maturity level
   - Expected value at each maturity level
   - Investment prioritization framework
   - Budget request justification by maturity target
5. Continuous improvement governance:
   - Annual maturity assessment cycle
   - Quarterly progress reviews
   - Course correction triggers and process
   - Best practice adoption from benchmarking insights

Include complete assessment questionnaires, scoring sheets, and improvement initiative cards.
```
