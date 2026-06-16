# Ethical Data Use
## Chapter 2: Data Handling Ethics — DAMA-DMBOK2

### Case Study: CreditScore Consumer Financial Dataset
**Dataset:** CreditScore Consumer Financial Dataset (credit applications, payment histories, income data, employment records, public records, inquiry logs, credit scores for 120 million consumer credit files)
**Industry:** Financial Services / Credit Bureau
**Scenario:** CreditScore Analytics is a credit bureau maintaining 120 million consumer credit files. The company is expanding into alternative credit scoring using non-traditional data (utility payments, rent, social media activity, mobile phone usage). Ethical concerns have emerged around fairness, transparency, and potential discrimination in AI-driven credit decisions that affect consumers' access to housing, employment, and financial services.

---

### Prompt 1: Establish Ethical Data Use Principles for Credit Scoring

```
You are a DAMA-DMBOK2 data ethics expert specializing in financial services. Establish ethical data use principles for CreditScore Analytics' expansion into alternative credit scoring.

Context:
- CreditScore Consumer Financial Dataset: 120 million credit files with traditional data (payment history, credit utilization, account age)
- Proposed alternative data sources: utility payments, rent payments, bank account transactions, mobile phone usage patterns, social media activity
- Regulatory framework: Fair Credit Reporting Act (FCRA), Equal Credit Opportunity Act (ECOA), CFPB guidance on alternative data
- Concerns: 53 million US adults are "credit invisible" or have thin files; alternative data could help or harm them

Deliverables:
1. Ethical use principles for alternative credit data:
   - Principle 1: Inclusion — alternative data should expand access, not create new barriers
   - Principle 2: Accuracy — alternative data must meet or exceed traditional data quality standards
   - Principle 3: Transparency — consumers must understand what data affects their scores
   - Principle 4: Fairness — no disparate impact on protected classes
   - Principle 5: Consent — meaningful consent for non-traditional data sources
   - Principle 6: Contestability — consumers can dispute and correct all data
   - Each principle with: definition, implementation requirements, measurement criteria, violation indicators
2. Data source ethical evaluation framework:
   - Scoring matrix for evaluating each potential data source against ethical principles
   - Applied evaluations:
     a) Utility payments: ethical assessment
     b) Rent payments: ethical assessment
     c) Bank transactions: ethical assessment
     d) Mobile phone usage: ethical assessment
     e) Social media activity: ethical assessment
   - Go/no-go recommendations with conditions
3. Ethical guardrails:
   - Data that should never be used in credit scoring (with rationale)
   - Maximum weight alternative data can have in scoring models
   - Consumer opt-in/opt-out architecture
   - Sunset provisions for data source usage
4. Stakeholder impact analysis:
   - Impact on credit-invisible populations
   - Impact on protected classes (race, age, gender, disability)
   - Impact on low-income consumers
   - Impact on immigrants and new residents

Include a decision framework for evaluating future alternative data sources.
```

---

### Prompt 2: Design Fair and Transparent Scoring Models

```
You are an AI fairness researcher specializing in credit scoring. Design fair and transparent credit scoring models for CreditScore Analytics.

Context:
- CreditScore Consumer Financial Dataset: 120 million credit files with traditional + proposed alternative data
- Current ML model: gradient boosted trees with 500+ features, performs well but is a black box
- Regulatory requirement: ECOA adverse action notices must explain why credit was denied
- Analysis shows current model has 15% higher denial rate for minority zip codes after controlling for income

Deliverables:
1. Fair model development framework:
   - Fairness-aware feature selection:
     - Proxy variable detection (features correlated with protected attributes)
     - Feature importance analysis for potential discriminatory features
     - Feature inclusion/exclusion criteria based on ethical assessment
   - Model architecture recommendations:
     - Interpretable model alternatives (logistic regression, scorecards, GAMs)
     - Trade-off analysis: accuracy vs. interpretability vs. fairness
     - Ensemble approaches maintaining interpretability
2. Bias testing methodology:
   - Pre-deployment bias testing protocol
   - Fairness metrics: demographic parity, equalized odds, predictive parity
   - Intersectional fairness analysis (race × gender × age)
   - Statistical significance testing for disparate impact
   - Bias testing across the full score distribution (not just approve/deny threshold)
3. Model explainability implementation:
   - SHAP/LIME implementation for individual score explanations
   - Adverse action reason code generation from ML models
   - Consumer-friendly explanation templates
   - Model documentation for regulatory examination
4. Ongoing fairness monitoring:
   - Real-time fairness dashboard tracking disparate impact metrics
   - Model drift detection with fairness implications
   - Automated alerts when fairness thresholds are breached
   - Quarterly fairness report for regulators and board
5. Remediation procedures:
   - Action plan when bias is detected in production
   - Model retraining with fairness constraints
   - Consumer remediation for affected individuals
   - Regulatory notification requirements

Include specific code-level specifications for fairness testing pipelines and monitoring dashboards.
```

---

### Prompt 3: Implement Consumer Data Rights and Transparency

```
You are a consumer data rights specialist. Implement a comprehensive consumer transparency and rights program for CreditScore Analytics.

Context:
- CreditScore Consumer Financial Dataset: 120 million consumers' credit data
- FCRA requires: free annual credit report, dispute resolution, adverse action notices, opt-out rights
- Growing consumer demand for real-time access and control over credit data
- CFPB rulemaking on open banking (Section 1033) will require data portability
- Current dispute resolution takes 30+ days; consumer satisfaction: 2.3/5

Deliverables:
1. Consumer transparency portal:
   - Real-time credit file access (all data elements and their sources)
   - Score factor explanation (top 5 factors helping and hurting the score)
   - Data source attribution (which creditors/sources provided what data)
   - Historical score trend with factor decomposition
   - Alternative data contribution visibility
2. Enhanced dispute resolution system:
   - AI-assisted dispute intake and classification
   - Automated investigation workflow for common dispute types
   - Direct creditor/furnisher integration for rapid resolution
   - Target: resolution within 15 days (vs. current 30)
   - Consumer communication throughout the process
3. Consumer consent and control center:
   - Granular consent management for alternative data sources
   - Data sharing authorization management
   - Credit freeze/thaw self-service
   - Marketing opt-out controls
   - Data deletion request handling (within FCRA constraints)
4. Section 1033 readiness (data portability):
   - API design for authorized third-party data access
   - Consumer authentication and authorization (OAuth 2.0 / FDX standards)
   - Data format standardization
   - Rate limiting and security controls
   - Third-party vetting and monitoring
5. Consumer education program:
   - Credit literacy resources
   - Understanding credit scores (interactive tools)
   - Alternative data education
   - Rights awareness campaigns
   - Multilingual and accessibility compliance

Include API specifications and portal wireframe descriptions.
```

---

### Prompt 4: Govern Third-Party Data Sharing Ethics

```
You are a data ethics governance expert. Design an ethical governance framework for CreditScore Analytics' data sharing with third parties.

Context:
- CreditScore Consumer Financial Dataset: 120 million credit files shared with 10,000+ creditors, employers, landlords, insurers, and fintech companies
- Permissible purpose requirements under FCRA govern who can access credit data
- Emerging issue: fintech companies using credit data for purposes beyond original permissible purpose
- Data broker partnerships create ethical concerns about data aggregation and profiling
- 500+ monthly unauthorized access attempts detected

Deliverables:
1. Ethical data sharing governance framework:
   - Permissible purpose enforcement beyond FCRA minimums
   - Enhanced due diligence for new data recipients
   - Ongoing monitoring of data usage by recipients
   - Ethical use attestation requirements for all data recipients
2. Data recipient classification and controls:
   - Tier 1 (traditional creditors): standard access with audit rights
   - Tier 2 (employers/landlords): limited data, enhanced consent requirements
   - Tier 3 (fintech/insurtech): additional ethical review, use case restrictions
   - Tier 4 (data aggregators/brokers): heightened scrutiny, specific prohibitions
   - Access controls and data element restrictions by tier
3. Secondary use prevention:
   - Technical controls preventing data repurposing
   - Contractual restrictions with enforcement mechanisms
   - Audit program for data recipient usage verification
   - Penalty framework for unauthorized secondary use
4. Ethical partnership evaluation:
   - Due diligence questionnaire for potential data partners
   - Ethical risk scoring model for partnerships
   - Annual partnership ethical review process
   - Termination criteria for unethical data use
5. Consumer protection mechanisms:
   - Consumer notification when data is accessed (real-time alerts)
   - Easy mechanism to report suspected misuse
   - Investigation process for consumer complaints about data misuse
   - Remediation and enforcement actions for confirmed violations

Include specific contractual language templates and audit checklists.
```

---

### Prompt 5: Build Ethical AI Governance for Credit Decisions

```
You are an AI governance specialist for financial services. Build an ethical AI governance program for CreditScore Analytics' credit decisioning models.

Context:
- CreditScore Consumer Financial Dataset: training and scoring data for AI models affecting 120 million consumers
- AI applications: credit scoring, fraud detection, identity verification, income estimation, credit limit recommendations
- Regulatory landscape: CFPB, OCC, Fed, state AGs increasingly focused on algorithmic accountability
- EU AI Act classifies credit scoring as "high-risk AI" requiring conformity assessment
- Company plans to expand into 15 international markets

Deliverables:
1. AI governance framework for credit decisioning:
   - AI risk classification aligned with EU AI Act and US regulatory expectations
   - Governance structure: AI ethics committee, model risk management, first/second/third line of defense
   - Model lifecycle governance: development, validation, deployment, monitoring, retirement
   - Documentation standards (model cards, datasheets for datasets)
2. Model risk management enhanced for ethics:
   - SR 11-7 compliance with ethical dimensions
   - Model validation incorporating fairness and ethical review
   - Challenger model requirements
   - Model inventory with ethical risk ratings
3. Human oversight requirements:
   - Human-in-the-loop requirements by decision type and impact
   - Override capabilities and documentation
   - Escalation thresholds for automated decisions
   - Consumer appeal process for AI-driven decisions
4. Algorithmic accountability reporting:
   - Annual algorithmic impact assessment for each model
   - Public transparency report on AI use in credit decisions
   - Regulatory examination readiness documentation
   - Third-party audit facilitation
5. International AI governance adaptation:
   - EU AI Act conformity assessment preparation
   - UK AI governance framework alignment
   - Brazil AI regulation readiness
   - India AI governance guidelines compliance
   - Harmonized global AI governance standard for CreditScore Analytics

Include model governance policy documents and assessment templates ready for implementation.
```
