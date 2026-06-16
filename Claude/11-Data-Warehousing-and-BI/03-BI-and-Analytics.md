# BI and Analytics
## Chapter 11: Data Warehousing and Business Intelligence — DAMA-DMBOK2

### Case Study: HealthMetrics Population Health Dataset
**Dataset:** HealthMetrics Population Health Dataset (patient outcomes, hospital utilization, chronic disease prevalence, social determinants, health equity metrics across a state health department serving 12M residents)
**Industry:** Public Health
**Scenario:** HealthMetrics is the analytics division of a state health department responsible for monitoring the health of 12M residents across 82 counties. Their data spans 200 hospitals, 5,000 clinics, 50 insurers, vital records, environmental monitoring, and census data. Despite collecting vast amounts of data, public health officials rely on static PDF reports published quarterly — too late to detect disease outbreaks, allocate resources during emergencies, or measure the impact of health interventions. COVID-19 exposed critical gaps: it took 14 days to produce a county-level case dashboard that neighboring states had in 3 days.

---

### Prompt 1: BI Strategy and Tool Selection

```
You are a DAMA-DMBOK2 BI strategy consultant for public health. Develop a BI strategy and conduct tool selection for HealthMetrics.

Context:
- HealthMetrics Population Health Dataset: 200 hospitals, 5,000 clinics, 50 insurers, vital records, environmental data across 82 counties serving 12M residents
- Current state: SAS-based statistical reporting, manual Excel dashboards, quarterly PDF reports, no self-service capability
- Users: 50 epidemiologists, 82 county health officers, 200 program managers, 15 data scientists, state legislature, public
- Requirements: real-time disease surveillance, interactive public-facing dashboards, self-service for epidemiologists, statutory reporting, health equity analytics
- Constraints: state procurement process, HIPAA compliance, tight budget ($3M total for BI modernization), must support public transparency

Deliverables:
1. BI strategy and vision:
   - BI maturity assessment (current state: Level 1 — static reporting)
   - Target state: Level 4 — predictive and prescriptive analytics
   - BI vision: "Timely, actionable health intelligence for every community"
   - Strategic pillars:
     - Real-time surveillance: disease outbreaks detected in hours, not weeks
     - Self-service analytics: epidemiologists explore data without IT dependency
     - Public transparency: interactive dashboards for community health indicators
     - Health equity: analytics that surface disparities and guide interventions
     - Evidence-based policy: data-driven decision support for legislators
   - 3-year BI roadmap with milestones
2. BI tool evaluation:
   - Evaluation criteria (weighted):
     - HIPAA compliance and data security (20%)
     - Geospatial analytics capability (15%)
     - Public-facing dashboard capability (15%)
     - Self-service analytics (15%)
     - Statistical/ML integration (10%)
     - Cost and state procurement compatibility (10%)
     - Scalability and performance (10%)
     - Community/ecosystem (5%)
   - Tools evaluated:
     - Power BI (Microsoft): strength in enterprise BI, Azure integration
     - Tableau (Salesforce): strength in visualization, public-facing
     - Qlik Sense: strength in associative analytics, data integration
     - Looker (Google): strength in governed self-service, embedding
     - ESRI ArcGIS: strength in geospatial, public health mapping
   - Scoring matrix with rationale
   - Recommendation: primary BI tool + complementary tools
3. BI architecture design:
   - Architecture layers:
     - Data sources: EHR feeds, claims data, vital records, lab reports, environmental sensors
     - Data platform: data warehouse/lakehouse (cloud-based)
     - Semantic layer: curated data models for health analytics
     - BI presentation: dashboards, reports, self-service exploration
     - Distribution: internal portal, public website, legislative reports, CDC submissions
   - Security architecture: HIPAA-compliant data access, role-based dashboards, de-identified public views
   - Infrastructure: cloud hosting (FedRAMP compliant), high availability
4. Content strategy:
   - Dashboard taxonomy:
     - Executive dashboards: state health officer, governor's office
     - Operational dashboards: disease surveillance, hospital capacity, immunization rates
     - Analytical workbooks: epidemiological investigations, cohort studies
     - Public dashboards: community health indicators, health equity scorecards
     - Legislative reports: budget justification, program outcomes
   - Content development priorities (Phase 1 deliverables)
   - Content governance: review, approval, publication workflow
5. BI program governance:
   - BI center of excellence (CoE) design:
     - Team composition: BI developers, data engineers, visualization specialists
     - CoE services: dashboard development, training, standards enforcement
     - CoE operating model: centralized development with federated support
   - Standards and guidelines:
     - Visualization standards (color palette, chart type selection, accessibility)
     - Data definition standards (KPI definitions, calculation methods)
     - Performance standards (dashboard load time <5 seconds)
   - Training and adoption plan:
     - Self-service training for 50 epidemiologists
     - County health officer orientation (82 officers)
     - Public dashboard user feedback mechanisms

Include BI strategy document, tool evaluation matrix, architecture diagrams, and governance framework.
```

---

### Prompt 2: Self-Service Analytics Platform

```
You are a DAMA-DMBOK2 self-service analytics architect for public health. Design the self-service analytics platform for HealthMetrics.

Context:
- HealthMetrics Population Health Dataset: BI tool selected, now enabling self-service for 50 epidemiologists and 82 county health officers
- Self-service vision: epidemiologists can investigate disease clusters, analyze risk factors, and create visualizations without waiting for IT
- Data available: disease case data, hospital utilization, immunization records, birth/death records, census demographics, environmental data
- Challenges: users have strong statistical skills but varying technical skills, HIPAA data requires controlled access, analysis must be reproducible for public health publications
- Guardrails needed: prevent publication of small-number data (risk of patient identification), ensure consistent metric definitions

Deliverables:
1. Self-service analytics architecture:
   - Governed data layer:
     - Curated datasets: certified, documented, quality-assured datasets for self-service
     - Semantic model: business-friendly names, pre-defined relationships, calculated measures
     - Data dictionaries: field descriptions, valid values, data quality notes
     - Prepared datasets: pre-joined, pre-filtered datasets for common analysis patterns
   - Self-service tool configuration:
     - Workspace setup: personal workspaces for exploration, shared workspaces for collaboration
     - Data connection management: governed connections to approved data sources
     - Template library: pre-built report templates for common analyses
   - Sandbox environment: safe space for experimentation without affecting production
2. Data access and security:
   - Role-based data access:
     - State epidemiologist: access to all state-level data, identified data for investigations
     - County health officer: access to their county data, de-identified state data for comparison
     - Program manager: access to program-specific data (immunization, chronic disease, maternal health)
     - Public user: access to aggregated, de-identified community indicators
   - Small number suppression:
     - Automated suppression of cell values <5 (to prevent identification)
     - Complementary suppression for derived calculations
     - Suppression override for authorized disease investigators (with audit trail)
   - HIPAA-compliant self-service:
     - Identified data only in secure workspaces with DUA (data use agreement)
     - De-identified datasets for general analysis
     - Limited dataset option with appropriate safeguards
3. Epidemiological analysis capabilities:
   - Pre-built analysis patterns:
     - Disease surveillance: trend analysis, outbreak detection, case mapping
     - Cohort analysis: risk factor analysis, treatment outcome comparison
     - Spatial analysis: disease clustering, environmental exposure mapping
     - Time series: seasonal patterns, secular trends, interrupted time series
   - Statistical integration:
     - R/Python integration for advanced statistical analysis
     - Pre-built statistical functions: age-adjustment, confidence intervals, rate calculations
     - Regression analysis tools with visualization
   - Geospatial analysis:
     - County-level choropleth mapping
     - Census tract and ZIP code mapping for health equity
     - Point mapping for outbreak investigation (geocoded cases)
     - Spatial cluster detection (SaTScan integration)
4. Collaboration and knowledge sharing:
   - Analysis sharing:
     - Certified reports: reviewed, approved, publishable analyses
     - Working analyses: draft investigations shared with team
     - Discussion threads on shared analyses
   - Knowledge base:
     - Analysis methodology documentation
     - Best practices for public health visualization
     - FAQ and troubleshooting guides
   - Community of practice:
     - Monthly analytics workshop for epidemiologists
     - Peer review process for analysis quality
     - Annual analytics showcase and recognition
5. Adoption and training:
   - Training program:
     - Level 1: Dashboard consumer (2 hours) — navigating dashboards, applying filters, exporting data
     - Level 2: Self-service analyst (8 hours) — creating reports, building visualizations, using prepared datasets
     - Level 3: Advanced analyst (16 hours) — connecting data sources, statistical analysis, geospatial mapping
     - Level 4: Power user (24 hours) — R/Python integration, custom calculations, teaching others
   - Adoption metrics:
     - User activation rate (% of licensed users who log in monthly)
     - Content creation rate (new reports/dashboards per month)
     - Self-service ratio (self-service vs. IT-built reports)
     - Time-to-insight reduction (time from question to answer)
   - Ongoing support: help desk, office hours, embedded analytics champion program

Include platform architecture, security model, training curriculum, and adoption measurement plan.
```

---

### Prompt 3: Executive Dashboard Design

```
You are a DAMA-DMBOK2 BI visualization expert for public health. Design executive dashboards for HealthMetrics.

Context:
- HealthMetrics Population Health Dataset: self-service platform live, now need executive-level dashboards for state health officer, governor's office, and county health officers
- Executive dashboard requirements: at-a-glance health status, drill-down capability, exception-based alerting, mobile-friendly
- Key audiences: state health officer (overall state health), governor (health + budget + policy impact), county health officers (their county vs. state benchmarks)
- Visualization constraints: must be accessible (WCAG 2.1 AA), must be interpretable without training, must load in <5 seconds
- Data freshness: disease surveillance (daily), hospital utilization (daily), chronic disease (quarterly), social determinants (annual)

Deliverables:
1. State Health Officer dashboard:
   - Overview page: "Health of the State"
     - Health index scorecard: composite score across 10 key indicators
     - Trend sparklines for each indicator (12-month trend)
     - Geographic heatmap: county-level health performance
     - Alert ticker: active outbreaks, capacity warnings, emerging threats
   - Disease surveillance page:
     - Reportable disease case counts: daily, weekly, monthly views
     - Epidemic curves for active outbreaks
     - Lab-confirmed vs. suspected cases
     - Comparison to 5-year baseline (expected vs. observed)
   - Health equity page:
     - Disparity index across race/ethnicity, income, geography
     - Trend in health equity metrics
     - Community vulnerability index mapping
   - Resource utilization page:
     - Hospital bed occupancy (statewide and by hospital)
     - ICU capacity and ventilator availability
     - Public health workforce deployment
2. Governor's Health Dashboard:
   - Executive summary: 5 metrics that matter most
     - Life expectancy trend (up/down/flat)
     - Infant mortality rate vs. national average
     - Opioid overdose deaths (trailing 12 months)
     - Health insurance coverage rate
     - Public health emergency readiness score
   - Budget impact view:
     - Health program spending vs. outcomes
     - Cost per quality-adjusted life year (QALY) by program
     - Federal funding utilization rate
     - Return on investment for health interventions
   - Policy impact view:
     - Before/after metrics for recent legislation
     - Peer state comparison on key indicators
     - Projected impact of proposed interventions
3. County Health Officer dashboard:
   - My County overview:
     - County health profile: demographics, leading causes of death, health behaviors
     - County ranking among 82 counties (overall and by indicator)
     - County vs. state average comparison
     - Trend analysis for top 5 health priorities
   - Community health assessment:
     - Social determinants mapping: poverty rate, education, food deserts, housing
     - Environmental health: air quality, water quality, lead exposure
     - Healthcare access: provider-to-population ratio, insurance coverage, ER utilization
   - Outbreak response:
     - Active case map with timeline
     - Contact tracing metrics
     - Containment effectiveness measures
4. Dashboard design principles:
   - Visual design standards:
     - Color palette: accessible colors (colorblind-safe), consistent meaning (red=alert, green=on-track)
     - Chart type selection guide: when to use bar, line, map, KPI card, table
     - Layout: F-pattern reading flow, most important information top-left
     - Typography: readable at arm's length, clear hierarchy
   - Interaction design:
     - Drill-down paths: state → county → facility → time period
     - Filter controls: date range, geography, demographic, condition
     - Tooltips with context and definitions
     - Export: PDF for reports, CSV for data, PNG for presentations
   - Mobile optimization:
     - Responsive layouts for tablet and phone
     - Key metrics visible without scrolling
     - Touch-friendly filter controls
5. Dashboard operations:
   - Data refresh schedules:
     - Real-time: emergency alerts, hospital capacity
     - Daily: disease case counts, lab results
     - Weekly: aggregated health metrics
     - Monthly/quarterly: chronic disease, social determinants
   - Alerting and notifications:
     - Threshold-based alerts: metric exceeds 2σ from baseline
     - Trend alerts: sustained movement in negative direction
     - Alert routing: appropriate health officer notified
   - Dashboard governance:
     - KPI definitions document (calculation, source, refresh, owner)
     - Dashboard review cycle (monthly accuracy check)
     - User feedback collection and continuous improvement
     - Version control for dashboard designs

Include dashboard wireframes, KPI specifications, design guidelines, and operational procedures.
```

---

### Prompt 4: Advanced Analytics Integration

```
You are a DAMA-DMBOK2 advanced analytics architect for public health. Design the advanced analytics integration for HealthMetrics' BI platform.

Context:
- HealthMetrics Population Health Dataset: BI dashboards operational, now integrating predictive and prescriptive analytics
- Advanced analytics use cases: outbreak prediction, hospital readmission risk, resource allocation optimization, health intervention impact estimation
- Analytical talent: 15 data scientists (R/Python), 50 epidemiologists (SAS/Excel), 5 biostatisticians
- Data science platform: Databricks with MLflow, models need to feed predictions back into BI dashboards
- Key requirement: predictions must be explainable for public health policy decisions (no black boxes)

Deliverables:
1. Analytics maturity progression:
   - Current: descriptive (what happened) — static reports, historical trends
   - Target Level 2: diagnostic (why did it happen) — root cause analysis, correlation
   - Target Level 3: predictive (what will happen) — forecasting, risk scoring
   - Target Level 4: prescriptive (what should we do) — optimization, simulation
   - Maturity roadmap by use case:
     - Disease surveillance: descriptive → predictive (outbreak forecasting)
     - Hospital utilization: descriptive → prescriptive (resource optimization)
     - Chronic disease: diagnostic → predictive (population risk stratification)
     - Health equity: descriptive → prescriptive (intervention targeting)
2. Predictive analytics integration:
   - Outbreak prediction model:
     - Inputs: case counts, lab results, syndromic surveillance, weather, mobility data
     - Model: time series forecasting (ARIMA, Prophet, LSTM ensemble)
     - Output: 14-day forecast with confidence intervals
     - BI integration: forecast overlay on disease trend dashboard
   - Hospital readmission risk model:
     - Inputs: patient demographics, diagnoses, procedures, social determinants
     - Model: gradient boosting classifier with SHAP explainability
     - Output: patient-level risk score (low/medium/high)
     - BI integration: risk distribution dashboard, high-risk patient list
   - Population health risk stratification:
     - Inputs: claims data, demographics, social determinants, environmental data
     - Model: clustering (K-means) + classification (random forest)
     - Output: population segments with risk profiles
     - BI integration: risk segment analysis dashboard, geographic risk mapping
3. Prescriptive analytics integration:
   - Resource allocation optimization:
     - Problem: allocate $500M public health budget across 82 counties and 20 programs
     - Method: linear programming / multi-objective optimization
     - Constraints: minimum coverage per county, equity requirements, federal mandates
     - BI integration: scenario comparison dashboard, what-if analysis tool
   - Intervention impact simulation:
     - Problem: estimate health impact of proposed interventions (e.g., smoking ban, vaccine campaign)
     - Method: causal inference (difference-in-differences, synthetic control)
     - Output: estimated lives saved, QALYs gained, cost-effectiveness ratio
     - BI integration: policy impact simulator in executive dashboard
4. MLOps for public health:
   - Model deployment pipeline:
     - Model development in Databricks (R/Python)
     - Model validation: accuracy, fairness, bias testing
     - Model registry in MLflow with versioning
     - Automated deployment to scoring infrastructure
     - Prediction results written to analytics database for BI consumption
   - Model monitoring:
     - Prediction accuracy monitoring (predicted vs. actual outcomes)
     - Data drift detection (input distributions changing)
     - Model fairness monitoring (equitable predictions across demographics)
     - Automated retraining triggers
   - Model governance:
     - Model documentation requirements (purpose, methodology, limitations, bias assessment)
     - Clinical/epidemiological review before deployment
     - Public transparency: methodology published for scrutiny
5. Explainable AI for public health:
   - Explainability requirements:
     - Policy makers need to understand why a model makes recommendations
     - Public health interventions must be justifiable with evidence
     - Health equity: models must not perpetuate disparities
   - Explainability methods:
     - Global explanations: feature importance, partial dependence plots
     - Local explanations: SHAP values, LIME for individual predictions
     - Counterfactual explanations: "what would change the prediction?"
   - BI integration of explanations:
     - Feature importance charts alongside predictions
     - "Why this prediction?" drill-down for risk scores
     - Uncertainty visualization (confidence intervals, prediction ranges)

Include analytics architecture, model specifications, MLOps pipeline designs, and explainability frameworks.
```

---

### Prompt 5: BI Governance and Data Literacy

```
You are a DAMA-DMBOK2 BI governance and data literacy specialist for public health. Design the BI governance and data literacy program for HealthMetrics.

Context:
- HealthMetrics Population Health Dataset: BI platform operational with 300+ users, 50 dashboards, self-service enabled
- Governance challenges: 200+ self-service reports created by epidemiologists with inconsistent metrics, 15 definitions of "case rate," county reports contradicting state reports
- Data literacy gap: 82 county health officers range from data-savvy to "never opened a dashboard," legislature requests data but misinterprets visualizations
- Trust issue: media reported contradictory health statistics from different state reports, damaging public credibility
- Goal: consistent, trustworthy, accessible health intelligence for all stakeholders

Deliverables:
1. BI governance framework:
   - Content governance:
     - Content classification: certified (official), validated (reviewed), exploratory (personal)
     - Certification process: analyst creates → peer reviews → epidemiologist approves → certified
     - Publication rules: only certified content visible to external audiences
     - Retirement policy: unused dashboards decommissioned after 6 months
   - Metric governance:
     - Official metric catalog: every KPI with definition, formula, source, owner
     - Single definition enforcement: "case rate" = confirmed cases ÷ population × 100,000 (only one definition)
     - Metric change management: change request → impact analysis → stakeholder review → implementation
     - Metric versioning: old definition preserved for historical comparisons
   - Data governance integration:
     - Data quality indicators on dashboards (data freshness, completeness, known issues)
     - Data source documentation linked from every dashboard
     - Lineage visibility: "where does this number come from?" drill-through
2. Content lifecycle management:
   - Content development workflow:
     - Request → design → develop → test → review → certify → publish → maintain → retire
   - Content standards:
     - Naming conventions: [Domain] - [Subject] - [Type] (e.g., "Surveillance - Influenza - Weekly Dashboard")
     - Folder structure: by domain → by audience → by subject
     - Branding: consistent state health department branding on all public content
     - Accessibility: WCAG 2.1 AA compliance for all published content
   - Content catalog:
     - Searchable catalog of all BI content
     - Usage metrics: views, users, data source dependencies
     - Ownership and maintenance responsibility
     - Quality score based on standards compliance
3. Data literacy program:
   - Audience-specific literacy programs:
     - County health officers:
       - "Data for Decision Makers" workshop (4 hours): reading dashboards, interpreting trends, using filters
       - Monthly data briefing with guided analysis
       - Quick reference cards for key dashboards
     - Epidemiologists:
       - "Analytical Excellence" program (40 hours): statistical visualization, reproducible analysis, data quality assessment
       - Peer learning community with monthly case presentations
     - Legislature:
       - "Health Data Basics" briefing (1 hour): understanding health metrics, reading charts, common pitfalls
       - Quarterly health data briefing with Q&A
     - Public:
       - Dashboard tour videos and guided walkthroughs
       - "Understanding Health Data" public resource page
       - Community data ambassador program
4. Quality and trust:
   - Trust-building measures:
     - Consistent numbers: single source of truth for each metric
     - Transparency: methodology documentation published alongside data
     - Error correction: clear process for correcting and communicating data errors
     - Validation: cross-check with CDC/national data where possible
   - Quality monitoring for BI content:
     - Automated data freshness checks (alert if data is stale)
     - Cross-dashboard consistency checks (same metric = same number everywhere)
     - User-reported issue tracking and resolution
     - Monthly content quality audit
   - Public credibility:
     - Media liaison training for data interpretation
     - Pre-publication review for sensitive data releases
     - Standardized data release templates
5. BI program measurement:
   - Adoption metrics:
     - Monthly active users: 300 target (currently 120)
     - Self-service adoption: 60% of analyses done self-service (currently 10%)
     - Content utilization: average dashboard views per month
     - Mobile access rate: % of users accessing from mobile devices
   - Impact metrics:
     - Decision speed: time from data availability to public health action
     - Outbreak detection speed: time from first case to dashboard alert
     - Legislative engagement: data citations in policy documents
     - Public engagement: public dashboard views and interactions
   - Governance health metrics:
     - Content certification rate: % of published content that is certified
     - Metric consistency: % of reports using official metric definitions
     - Data literacy completion rate: % of target audience trained
     - Content freshness: % of dashboards with current data

Include governance charter, data literacy curriculum, quality checklist, and program measurement dashboard.
```
