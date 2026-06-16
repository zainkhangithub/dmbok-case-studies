# Data Management Roles
## Chapter 16: Data Management Organization — DAMA-DMBOK2

### Case Study: StartupScale Growth Company Dataset
**Dataset:** StartupScale Growth Company Dataset (organizational growth data from a Series C fintech startup including headcount growth projections, role evolution timelines, team structure iterations, hiring velocity, and skill mix requirements as the company scales from 200 to 2,000 employees over 3 years)
**Industry:** FinTech / Growth-Stage Startup
**Scenario:** StartupScale is a Series C fintech startup ($150M raised, $50M ARR) that provides AI-powered lending decisions for community banks. The company has grown from 50 to 200 employees in 18 months and projects reaching 2,000 within 3 years post-IPO. Currently, all data responsibilities are handled by 5 people — 2 data engineers, 1 data scientist, and 2 "full-stack" analysts who do everything from pipeline building to compliance reporting. This worked at 50 people but is now breaking: ML models are degrading without monitoring, regulatory data requirements (Fair Lending, BSA/AML) aren't being met, data quality issues are causing bad lending decisions ($5M in losses last quarter), and the team is burning out (80-hour weeks). The VP of Engineering must design a data organization that scales from 5 to 50+ people over 3 years, defining which roles to hire first, how responsibilities evolve, and how to build structure without killing startup velocity.

---

### Prompt 1: Scaling Data Roles from Startup to Scale-up

```
You are a DAMA-DMBOK2 data organization scaling specialist. Design the data team scaling plan for StartupScale as it grows from startup to scale-up.

Context:
- StartupScale Growth Company Dataset: 5 data people today, need 50+ within 3 years
- Current pain points: ML model degradation, regulatory non-compliance, data quality causing losses, team burnout
- Growth phases: today (200 employees, 5 data) → Year 1 (500 employees, 15 data) → Year 2 (1,000, 30 data) → Year 3 (2,000, 50+ data)
- Budget: can afford to hire 10-15 data roles this year (Series C funding), more after profitability/IPO
- Culture: move fast, wear many hats, minimal hierarchy, engineering-first

Deliverables:
1. Current state role analysis:
   - Person 1: "Data Engineer" (actually does: pipelines, infrastructure, on-call, data modeling, some governance, vendor management)
   - Person 2: "Data Engineer" (actually does: ML data pipelines, feature engineering, data quality fixes, compliance data exports)
   - Person 3: "Data Scientist" (actually does: ML model development, model monitoring, A/B testing, research, some analytics)
   - Person 4: "Analyst" (actually does: business analytics, compliance reporting, dashboard building, ad-hoc SQL, stakeholder management)
   - Person 5: "Analyst" (actually does: financial analytics, investor reporting, product analytics, data catalog maintenance)
   - Problem analysis:
     - Too many responsibilities per person (no one does anything deeply)
     - No specialization = mediocre quality across everything
     - No redundancy = single points of failure (one person sick = ML models not monitored)
     - No governance = compliance gaps growing as regulatory scrutiny increases
     - Burnout trajectory = all 5 will leave within 12 months if nothing changes
2. Role evolution roadmap:
   - Phase 1: Year 1 (5 → 15 data people) — "Specialist Emergence":
     - Immediate hires (Month 1-3):
       - Data Engineering Manager: lead and organize the growing team (critical first hire)
       - Senior Data Engineer: own data platform, reduce bus factor
       - ML Engineer: own model operations, monitoring, deployment (separate from data scientist)
       - Compliance Data Analyst: dedicated regulatory reporting (Fair Lending, BSA/AML)
     - Month 4-6 hires:
       - 2 Data Engineers: pipeline development capacity
       - Analytics Engineer: dbt, data modeling, transform layer
       - Data Analyst: product analytics dedicated
     - Month 7-12 hires:
       - Data Scientist #2: expand ML capability
       - Data Quality Engineer: dedicated quality monitoring
       - Data Platform Engineer: infrastructure (Kubernetes, cloud, observability)
     - Role boundaries at 15 people:
       - Data engineering team (5): platform, pipelines, infrastructure
       - ML team (3): model development, deployment, monitoring
       - Analytics team (4): product analytics, business analytics, compliance, dashboards
       - Data quality (1): profiling, monitoring, rules
       - Management (2): engineering manager, CDAO-light (VP Data)
   - Phase 2: Year 2 (15 → 30 data people) — "Team Formation":
     - New roles introduced:
       - VP Data / Head of Data: senior leader, strategy, executive interface
       - Data Governance Lead: formal governance program (regulatory pressure increasing)
       - Data Architect: enterprise data model, platform architecture decisions
       - ML Platform Engineer: ML infrastructure (feature store, model registry, serving)
       - 3 additional Data Engineers: capacity for growing pipeline needs
       - 2 additional Data Scientists: more ML use cases
       - 2 additional Analysts: growing business analytics demand
       - Data Privacy Engineer: GDPR-like compliance, consent management
     - Team structure at 30:
       - Data Platform team (8): infrastructure, DevOps, reliability
       - Data Engineering team (7): pipelines, transformations, quality
       - ML/AI team (6): research, development, deployment, monitoring
       - Analytics team (6): product, business, compliance, self-service
       - Governance team (3): governance, privacy, compliance
   - Phase 3: Year 3 (30 → 50+ data people) — "Organizational Maturity":
     - Specialized sub-teams form within each area
     - Data mesh adoption: domain-aligned data teams
     - Center of excellence for cross-cutting concerns
3. First-hire prioritization framework:
   - Prioritization criteria:
     - Regulatory risk: does not hiring this role expose us to regulatory action?
     - Revenue risk: does not hiring this role put revenue at risk?
     - Retention risk: does not hiring this role cause existing team to leave?
     - Scalability: does this role enable the next 5 hires to be more effective?
   - Priority order (with justification):
     1. Data Engineering Manager: enables everyone else, reduces burnout, provides structure
     2. ML Engineer (MLOps): stops model degradation that's causing $5M losses
     3. Compliance Data Analyst: prevents regulatory action (existential risk for fintech)
     4. Senior Data Engineer: reduces platform bus factor, enables scaling
     5. Analytics Engineer: improves data quality for all downstream consumers
4. Role definition evolution:
   - How roles change as company grows:
     - "Data Engineer" at 5 people: generalist, does everything from infra to quality
     - "Data Engineer" at 15 people: specializes in either platform or pipeline (not both)
     - "Data Engineer" at 50 people: deep specialist (streaming expert, or Spark optimization, or specific domain)
   - Role splitting patterns:
     - Analyst → Product Analyst + Business Analyst + Compliance Analyst
     - Data Engineer → Platform Engineer + Pipeline Engineer + Quality Engineer
     - Data Scientist → Research Scientist + Applied Scientist + ML Engineer
   - When to split a role: when one person can't maintain quality across all responsibilities (typically at 3x growth)
5. Hiring strategy:
   - Build vs buy:
     - Build (grow internally): existing team members specialize as team grows (reward loyalty)
     - Buy (hire externally): bring in specialized expertise team doesn't have (ML ops, governance)
     - Strategy: promote existing generalists to lead their specialization, hire specialists under them
   - Candidate profile by stage:
     - At 15 people: hire versatile senior people (can handle ambiguity, build from scratch)
     - At 30 people: mix of senior (build new capabilities) and mid-level (scale existing)
     - At 50 people: full spectrum including junior (team is mature enough to train)
   - Startup-specific challenges:
     - Compete with FAANG compensation: offer equity, impact, growth, ownership
     - Role ambiguity: some candidates want clarity, some want flexibility (target the latter early)
     - Culture fit: must thrive in fast-paced, changing environment

Include hiring plan, role evolution timeline, organizational charts per phase, and job description templates.
```

---

### Prompt 2: Regulatory Data Roles for FinTech

```
You are a DAMA-DMBOK2 regulatory data organization specialist. Design the regulatory data management roles and responsibilities for StartupScale's fintech compliance needs.

Context:
- StartupScale Growth Company Dataset: AI-powered lending decisions, heavy regulatory requirements
- Regulations: Fair Lending (ECOA, HMDA), BSA/AML, TILA, FCRA, state-specific lending laws, model risk (SR 11-7)
- Current state: compliance data handled by overworked analysts, no dedicated compliance data team
- Risk: regulators examining AI lending decisions more closely, company approaching bank partnership audit

Deliverables:
1. Regulatory data role definitions:
   - Chief Data Officer / Head of Data Governance:
     - Regulatory accountability: designated responsible for data quality in regulatory submissions
     - Regulatory interface: works with compliance team, responds to regulatory data inquiries
     - Model governance: ensures ML models used in lending decisions are properly governed
   - Compliance Data Analyst (2-3 people):
     - HMDA reporting: prepare and submit Home Mortgage Disclosure Act data
     - Fair Lending analysis: disparate impact testing, adverse action notice data
     - BSA/AML: suspicious activity report data, transaction monitoring data quality
     - Regulatory exam support: data pulls and analysis for regulatory examinations
   - Model Risk Data Specialist:
     - Model validation data: prepare datasets for model validation (SR 11-7)
     - Model monitoring data: ongoing performance monitoring data for lending models
     - Bias testing data: demographic data analysis for fair lending compliance
     - Documentation: model data lineage, feature documentation, training data provenance
   - Data Privacy Engineer:
     - Consumer data rights: CCPA/CPRA compliance, right to delete/correct
     - Consent management: track and enforce consent for data usage
     - Data minimization: ensure only necessary data collected and retained
     - Third-party data governance: ensure external data sources comply with regulations
2. Compliance data processes:
   - Regulatory reporting process:
     - Data collection: gather required data from lending systems
     - Quality validation: verify data meets regulatory quality standards
     - Reconciliation: ensure reported numbers match internal records
     - Submission: prepare and submit regulatory reports
     - Audit trail: maintain complete evidence of data accuracy
   - Fair lending monitoring:
     - Regular analysis: monthly disparate impact analysis on lending decisions
     - Data requirements: demographic data, decision data, model inputs
     - Reporting: regular reports to compliance committee and Board
   - Model risk management data:
     - Training data documentation: what data trained the model? Quality? Recency? Bias?
     - Monitoring data: ongoing model performance metrics, drift detection data
     - Validation data: holdout sets for independent model validation
3. Regulatory examination preparedness:
   - Data readiness for examiners:
     - Can produce any customer's complete data history within 24 hours
     - Can demonstrate data lineage from source to lending decision
     - Can show model training data, validation results, monitoring metrics
     - Can produce adverse action notice data for any declined application
   - Pre-examination data preparation:
     - Quarterly mock examination data requests
     - Identify and remediate data gaps before real examination
     - Staff trained on regulatory data retrieval procedures
4. Scaling regulatory data capabilities:
   - At 15 people: 1 dedicated compliance analyst (minimum viable)
   - At 30 people: 3-person compliance data team (analyst, model risk, privacy)
   - At 50+ people: full regulatory data function (5+ people, separate from analytics)
   - Automation priority: automate repetitive regulatory data preparation (free people for analysis)
5. Regulatory role hiring criteria:
   - Must-have skills:
     - Financial services regulatory knowledge (specific regulations)
     - Data quality and validation experience
     - SQL and data analysis capabilities
     - Attention to detail and documentation discipline
   - Nice-to-have:
     - Previous regulatory examination experience
     - Model risk management background
     - Privacy engineering experience (CCPA, GDPR)

Include role descriptions, compliance data process maps, examination readiness checklist, and hiring criteria.
```

---

### Prompt 3: Data Team Operating Model

```
You are a DAMA-DMBOK2 data team operating model specialist. Design the day-to-day operating model for StartupScale's growing data team.

Context:
- StartupScale Growth Company Dataset: team growing from 5 to 15 people, need structured operating model without killing agility
- Challenge: balance startup speed with increasing need for reliability, quality, and governance
- Current: no formal processes, everything ad-hoc, hero culture (individuals saving the day)
- Target: sustainable operating model that scales without bureaucracy

Deliverables:
1. Team operating rhythm:
   - Daily:
     - Morning standup (15 min): blockers, priorities, coordination
     - On-call rotation: dedicated person handles data issues (not everyone all the time)
     - Pipeline monitoring: automated alerts, designated responder
   - Weekly:
     - Team planning: prioritize work for the week, balance new development vs maintenance
     - Data quality review: review DQ dashboard, address degradations
     - Cross-functional sync: data team + product + engineering alignment
   - Bi-weekly:
     - Sprint cycle: 2-week sprints for project work (agile)
     - Demo: show completed work to stakeholders (visibility)
   - Monthly:
     - Retrospective: what's working, what's not, what to change
     - Roadmap review: are we building the right things? Reprioritize if needed
     - Governance meeting: data policies, access requests, quality issues
   - Quarterly:
     - OKR planning: quarterly objectives aligned to company goals
     - Architecture review: are we building sustainably? Tech debt assessment
     - Skills review: team growth, learning priorities, hiring needs
2. Work management:
   - Work categorization:
     - Projects (60%): new pipelines, models, dashboards (planned, sprint-based)
     - Operations (25%): monitoring, incident response, maintenance, on-call
     - Governance (10%): documentation, quality rules, access management, compliance
     - Innovation (5%): experiments, learning, exploration (hackathon time)
   - Prioritization framework:
     - P0 (immediate): production incident, data loss, regulatory deadline
     - P1 (this sprint): committed deliverables, blocking dependencies
     - P2 (this quarter): important but not urgent, quality improvements
     - P3 (backlog): nice-to-have, future optimization
   - Capacity management:
     - Never plan 100% project work (leave 25% for ops, 10% for governance, 5% for innovation)
     - On-call doesn't carry project work that sprint (dedicated to reliability)
     - Protect deep work: no-meeting blocks for complex technical work
3. Stakeholder interaction model:
   - How teams request data work:
     - Self-service first: can they answer their question with existing data/dashboards?
     - Office hours: weekly slot where anyone can bring data questions (lightweight)
     - Formal request: for new pipelines, models, or significant analysis (goes into sprint planning)
     - Emergency: production impact = P0, bypass normal process
   - SLAs by request type:
     - Dashboard question: self-service or office hours (same day)
     - Ad-hoc analysis: 3-5 business days
     - New pipeline: 2-4 week sprint (depends on complexity)
     - New ML model: 4-8 week project
   - Communication channels:
     - Slack #data-questions: quick questions and self-service support
     - Jira: formal work requests and tracking
     - Weekly email: data team updates, new capabilities, known issues
4. Incident management:
   - On-call structure:
     - Primary on-call: rotates weekly, carries pager, first responder
     - Secondary on-call: backup if primary unavailable or escalation needed
     - Escalation: primary → secondary → data engineering manager → VP Engineering
   - Incident severity:
     - SEV1: complete data pipeline failure, no data flowing, revenue impacted
     - SEV2: partial failure, data delayed, specific dashboards broken
     - SEV3: data quality degradation, non-blocking, can wait for next business day
   - Response process:
     - Detect (automated monitoring) → alert → acknowledge → diagnose → fix → postmortem
     - SLA: SEV1 acknowledged in 15 min, resolved in 4 hours
     - Postmortem: required for all SEV1, optional for SEV2 (blameless, focus on prevention)
5. Documentation and knowledge management:
   - Documentation requirements:
     - Every pipeline: README with purpose, inputs, outputs, owner, monitoring
     - Every model: model card with purpose, training data, metrics, limitations
     - Every dashboard: data dictionary for all metrics displayed
     - Architecture: up-to-date architecture diagram (updated with every change)
   - Knowledge sharing:
     - Weekly "show and tell": team members present something they built or learned
     - Documented runbooks: step-by-step guides for common operational tasks
     - Onboarding guide: new data team members productive in <2 weeks

Include operating rhythm calendar, work management templates, SLA definitions, and incident response procedures.
```

---

### Prompt 4: Building Data Culture in Startups

```
You are a DAMA-DMBOK2 data culture specialist for startups. Design the data culture development program for StartupScale as it grows.

Context:
- StartupScale Growth Company Dataset: startup culture (move fast, break things) needs to evolve to include data responsibility
- Current culture: data is "IT's problem," product teams make decisions on gut + basic metrics, no data ownership
- Target culture: data-informed decisions, shared responsibility for data quality, data as product
- Challenge: instill governance and quality culture without creating bureaucratic overhead that slows innovation

Deliverables:
1. Data culture assessment:
   - Current cultural indicators:
     - Data-informed decisions: 30% of product decisions reference data (rest are intuition/opinion)
     - Data ownership: 0 business functions have designated data owners
     - Quality responsibility: only data team cares about quality (no upstream prevention)
     - Self-service: 5% of employees can access data without asking data team
     - Data literacy: 20% of employees comfortable with basic data analysis
   - Target cultural indicators (18 months):
     - Data-informed decisions: 80% reference data
     - Data ownership: every key dataset has business owner
     - Quality responsibility: upstream systems prevent quality issues at entry
     - Self-service: 40% of employees can access and analyze data independently
     - Data literacy: 60% comfortable with basic data analysis
2. Data literacy program:
   - Tier 1 — All employees (data consumers):
     - Understanding dashboards and metrics
     - Basic statistical concepts (correlation ≠ causation, sample size, significance)
     - How to request data and ask good questions
     - Data ethics and privacy basics
   - Tier 2 — Power users (product, marketing, operations):
     - SQL basics (query data independently)
     - Dashboard creation (Metabase/Looker self-service)
     - A/B testing interpretation
     - Data quality awareness (how to spot bad data)
   - Tier 3 — Technical staff (engineering, data, science):
     - Advanced SQL and data modeling
     - Data pipeline development
     - ML model evaluation
     - Data governance practices
   - Delivery: mix of workshops, online courses, lunch-and-learns, mentoring
3. Data ownership model:
   - Principle: the team that creates data owns its quality
   - Implementation:
     - Every API/service designates a "data owner" (engineer who's accountable)
     - Data contracts: producers commit to schema, quality, and SLA for their data
     - Quality feedback: downstream consumers can report quality issues to owners
     - Ownership registry: documented in data catalog (who owns what)
   - Incentives:
     - Quality metrics in team OKRs (upstream teams own their data quality scores)
     - Recognition for high-quality data producers
     - Escalation process for persistent quality issues (management visibility)
4. Data-informed decision making:
   - Decision framework:
     - For every significant decision: "What data supports this?" (make it standard question)
     - Decision log: document what data influenced the decision (for learning)
     - Counter-factual: "What would we decide with different data?" (challenge assumptions)
   - Enabling infrastructure:
     - Self-service analytics: everyone has access to key dashboards (no data hoarding)
     - Experimentation platform: easy A/B testing for product and marketing
     - Metrics definitions: single source of truth for key business metrics (no conflicting numbers)
   - Cultural practices:
     - "Data point" in every meeting: start team meetings with relevant data
     - Show-don't-tell: leaders model data-informed decision making
     - Celebrate learning from data (even when data contradicts assumptions)
5. Scaling culture with growth:
   - Culture preservation as team grows 10x:
     - Codify values: write down data culture principles before they're diluted by growth
     - Hiring for culture: include data culture fit in interview process
     - Onboarding: data culture introduction in first-week onboarding
     - Reinforcement: regular reinforcement through all-hands, newsletters, recognition
   - Avoiding common traps:
     - "Move fast and break data": speed is important but not at cost of data trust
     - "Data team's problem": data quality is everyone's responsibility (not just data team)
     - "Analysis paralysis": data-informed ≠ data-dependent (sometimes you decide with imperfect data)
     - "Vanity metrics": focus on actionable metrics, not feel-good numbers

Include data culture assessment tools, literacy program curriculum, ownership framework, and cultural practice guides.
```
