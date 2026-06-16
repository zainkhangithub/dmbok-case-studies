# Data Science Process
## Chapter 14: Big Data and Data Science — DAMA-DMBOK2

### Case Study: RetailPredict Customer Churn Dataset
**Dataset:** RetailPredict Customer Churn Dataset (5M active subscribers with 200+ behavioral features, transaction history, support interactions, and demographic data for a subscription-based meal kit delivery service)
**Industry:** Subscription E-Commerce / Meal Kit Delivery
**Scenario:** RetailPredict MealBox is a $2B subscription meal kit company with 5M active subscribers. Monthly churn rate is 8% (industry average: 5%), costing $400M annually in lost revenue and $60M in acquisition costs to replace churners. The company has rich behavioral data (ordering patterns, recipe preferences, delivery feedback, app usage, support contacts) but no predictive churn model. The VP of Customer Success has secured a $5M budget to build an end-to-end data science program that predicts churn 30 days in advance with enough lead time for intervention, and designs personalized retention offers based on churn drivers.

---

### Prompt 1: Business Understanding and Problem Framing

```
You are a DAMA-DMBOK2 data science strategist. Frame the churn prediction problem and design the data science program for RetailPredict MealBox following CRISP-DM methodology.

Context:
- RetailPredict Customer Churn Dataset: 5M subscribers, 8% monthly churn, 200+ behavioral features
- Business objective: reduce churn from 8% to 5% within 12 months through predictive analytics and targeted intervention
- Available data: 3 years of subscriber history, order data, recipe browsing, delivery feedback, support tickets, app usage, demographics
- Current retention: reactive only (offer discount after cancellation request) — saves 10% of churners
- Target: proactive retention (predict churn 30 days early, intervene) — save 30-40% of at-risk subscribers
- Constraints: intervention budget limited ($50/subscriber for retention offers), model must be explainable (reasons for churn prediction)

Deliverables:
1. Business understanding:
   - Churn definition: subscriber who cancels or pauses >60 days, does not skip 4+ consecutive weeks
   - Business impact quantification:
     - Current churn: 400K subscribers/month × $120 avg monthly value = $48M monthly revenue loss
     - Target churn reduction: 3 percentage points × 5M × $120 = $18M monthly revenue recovered
     - Retention program ROI: $18M/month recovered vs $50M/year program cost = 4x+ ROI
   - Success metrics:
     - Primary: churn rate reduction (8% → 5%)
     - Secondary: retention offer acceptance rate (target: 40%), CLV improvement (target: 20%)
     - Model metrics: AUC-ROC >0.85, precision >70% at 30% recall, prediction horizon: 30 days
   - Stakeholder alignment:
     - VP Customer Success: owns retention program execution
     - VP Marketing: owns personalized offers and communication
     - VP Product: owns in-app experience improvements
     - CFO: owns budget approval for retention spend
2. Data science program design:
   - Team structure:
     - Data scientist (lead): model development, experimentation, analysis
     - ML engineer: productionization, pipeline development, monitoring
     - Data engineer: feature pipeline, data quality, infrastructure
     - Analytics engineer: dashboard, reporting, A/B testing framework
     - Domain expert (Customer Success): label validation, intervention design
   - Program phases:
     - Phase 1 (Months 1-3): EDA, feature engineering, baseline model
     - Phase 2 (Months 4-6): Advanced modeling, A/B testing, initial deployment
     - Phase 3 (Months 7-9): Personalization, intervention optimization, scale
     - Phase 4 (Months 10-12): Automation, continuous learning, maturity
   - Technical infrastructure:
     - Experiment platform: MLflow for experiment tracking, model registry
     - Feature store: Feast for offline/online feature serving
     - Training: Databricks (Spark) for large-scale feature engineering and training
     - Serving: SageMaker endpoints for real-time scoring
     - Monitoring: Evidently AI for data/model drift detection
3. Problem decomposition:
   - Prediction model: "Will this subscriber churn in the next 30 days?"
   - Explanation model: "Why is this subscriber likely to churn?" (top 3 drivers)
   - Intervention model: "What retention offer will be most effective for this subscriber?"
   - Timing model: "When is the optimal time to intervene?" (too early = waste, too late = ineffective)
   - Response: integrated system providing prediction + explanation + recommended intervention + timing
4. Ethical considerations:
   - Fairness: model should not discriminate based on protected attributes (race, gender, income)
   - Transparency: subscribers should understand why they receive offers (no manipulation)
   - Consent: data usage for ML must align with privacy policy and subscriber consent
   - Impact: retention offers should genuinely benefit subscribers (not just extract more value)
5. Risk assessment:
   - Data risks: label leakage (using cancellation signals as features), survivorship bias, cold start for new subscribers
   - Model risks: overfitting to historical patterns, concept drift (subscriber behavior changes post-COVID)
   - Business risks: model too aggressive (too many offers = margin erosion), model too conservative (miss churners)
   - Operational risks: serving latency, feature freshness, model staleness

Include project charter, stakeholder map, problem decomposition diagram, and risk register.
```

---

### Prompt 2: Data Understanding and Feature Engineering

```
You are a DAMA-DMBOK2 data scientist. Conduct data understanding and feature engineering for RetailPredict MealBox's churn prediction model.

Context:
- RetailPredict Customer Churn Dataset: 5M subscribers, 3 years of history, multiple data sources
- Data sources: subscription DB (orders, skips, pauses), app analytics (browsing, engagement), support (tickets, calls), delivery (feedback, issues), demographics (signup data, enriched)
- Label: churned within 30 days (binary target), historical churn rate: 8%
- Challenge: combine behavioral, transactional, and demographic data into predictive features

Deliverables:
1. Data inventory and exploration:
   - Subscription data (PostgreSQL):
     - Tables: subscribers, orders, order_items, skips, pauses, cancellations, plan_changes
     - Key fields: signup_date, plan_type (2/3/4 meals × 2/3/4 servings), subscription_price, delivery_day
     - Volume: 5M active + 8M historical subscribers, 500M order records
   - App engagement data (Amplitude/Snowflake):
     - Events: app_open, recipe_browse, recipe_favorite, recipe_rate, meal_customize, notification_click
     - Sessions: session_start, session_duration, pages_viewed, features_used
     - Volume: 2B events over 3 years
   - Support data (Zendesk):
     - Tickets: issue_type, severity, resolution, satisfaction_score, response_time
     - Calls: duration, reason, sentiment, resolution
     - Volume: 15M tickets, 5M calls
   - Delivery data (logistics platform):
     - Deliveries: delivery_date, delivery_status (on_time, late, missing_item, damaged)
     - Feedback: delivery_rating (1-5), specific feedback text
     - Issues: replacement_requests, refund_requests, delivery_complaints
   - Demographic data (signup + enriched):
     - Signup: age_range, household_size, dietary_preferences, cooking_skill_level
     - Enriched (third-party): income_range, home_ownership, urbanicity, presence_of_children
2. Exploratory data analysis:
   - Churn profile analysis:
     - Churn rate by: plan type, tenure, geography, demographics, delivery day
     - Pre-churn behavioral signals: ordering frequency decline, skip rate increase, app engagement drop
     - Churn triggers: delivery issues, price increase, competitor promotions, life events
   - Temporal patterns:
     - Churn seasonality: higher in January (New Year's resolution wears off), summer (travel)
     - Churn by tenure: highest in months 2-3 ("honeymoon period" ends), another peak at month 12 (annual renewal)
     - Day-of-week effects: churn decisions cluster on Sundays (next week's delivery deadline)
   - Cohort analysis:
     - Retention curves by signup cohort (monthly cohorts, 36 months)
     - Feature differences between retained vs churned within same cohort
     - Impact of product changes on subsequent cohort retention
3. Feature engineering:
   - Behavioral features (recency, frequency, monetary — RFM adapted):
     - Orders: orders_last_30d, orders_last_90d, avg_order_frequency, order_frequency_trend (slope)
     - Skips: skips_last_30d, skip_rate_30d, skip_streak (consecutive skips), skip_rate_trend
     - Engagement: app_sessions_last_7d, avg_session_duration, recipes_browsed_last_30d, engagement_trend
     - Customization: meals_customized_pct, recipe_diversity_score, diet_preference_changes
   - Satisfaction features:
     - Delivery: on_time_delivery_pct, avg_delivery_rating, delivery_issues_count_30d, refund_count_60d
     - Support: tickets_last_30d, avg_ticket_sentiment, unresolved_tickets, escalation_count
     - NPS: last_nps_score, nps_trend, survey_response_rate
   - Lifecycle features:
     - Tenure: days_since_signup, current_plan_duration, plan_changes_count
     - Value: total_spend, avg_order_value, ltv_to_date, recent_spend_vs_historical
     - Commitment: plan_type (weekly/biweekly), prepaid_vs_pay_as_you_go, loyalty_points
   - External features:
     - Competition: new_competitor_launched (binary), competitor_promo_active
     - Seasonality: month, season, holiday_proximity
     - Economic: inflation_index, grocery_price_index (makes meal kits relatively more/less expensive)
   - Interaction features:
     - Engagement × satisfaction: low engagement + low delivery rating = high churn risk
     - Tenure × behavior change: long-tenure + sudden behavior change = concerning signal
   - Feature count: ~200 raw features → ~350 after engineering (including interactions and aggregations)
4. Feature quality and selection:
   - Feature quality assessment:
     - Null rates: identify features with >30% missing (handle or exclude)
     - Leakage check: ensure no features derived from cancellation event itself
     - Temporal validity: all features use only data available at prediction time (no future information)
     - Distribution stability: check feature distributions are stable over time (no feature drift)
   - Feature selection methods:
     - Filter: mutual information, correlation with target
     - Wrapper: recursive feature elimination (RFE) with cross-validation
     - Embedded: L1 regularization (Lasso), tree-based feature importance
     - Domain: expert review to remove nonsensical features
   - Final feature set: top 80-120 features balancing predictive power and interpretability
5. Feature store implementation:
   - Offline features (Feast on Databricks):
     - Batch computation: daily feature calculation for all subscribers
     - Historical features: point-in-time correct feature retrieval for training (prevent leakage)
     - Storage: Delta Lake tables with date partitioning
   - Online features (Feast on Redis):
     - Real-time features: last order date, current skip streak, latest delivery status
     - Feature freshness SLA: most features <24 hours old, critical features <1 hour
   - Feature documentation:
     - Feature catalog: name, description, computation logic, source, owner, freshness SLA
     - Feature lineage: trace from raw data to engineered feature
     - Feature monitoring: distribution tracking, null rate tracking, staleness detection

Include EDA notebooks, feature engineering code (PySpark), feature importance analysis, and feature store configuration.
```

---

### Prompt 3: Model Development and Evaluation

```
You are a DAMA-DMBOK2 machine learning engineer. Develop and evaluate churn prediction models for RetailPredict MealBox.

Context:
- RetailPredict Customer Churn Dataset: 350 features engineered, 3 years of labeled data, 8% churn rate (imbalanced)
- Training data: 10M subscriber-month observations (800K positive/churned, 9.2M negative/retained)
- Evaluation requirement: temporal train/test split (no random split — prevent future data leakage)
- Model requirements: AUC-ROC >0.85, precision >70% at recall 30% (actionable top-decile), explainability required
- Experiment tracking: MLflow

Deliverables:
1. Experiment design:
   - Data splitting strategy:
     - Training: months 1-30 (2.5 years of subscriber-months)
     - Validation: months 31-33 (3 months, hyperparameter tuning)
     - Test: months 34-36 (3 months, final evaluation — never touched during development)
   - Cross-validation: TimeSeriesSplit with 5 folds on training data (expanding window)
   - Baseline models:
     - Naive baseline: predict churn = historical average (AUC = 0.50)
     - Rule baseline: skip_streak > 3 OR no_order_30d (recall ~20%, precision ~40%)
     - Simple logistic regression: benchmark for feature effectiveness
   - Class imbalance handling:
     - Option A: SMOTE oversampling of minority class
     - Option B: class weight adjustment (cost-sensitive learning)
     - Option C: focal loss for deep models
     - Option D: undersampling majority class with ensemble
     - Evaluation: compare all options, select best
2. Model development:
   - Model A — Gradient Boosted Trees (LightGBM):
     - Configuration: 1000 trees, max_depth 6, learning_rate 0.05, colsample 0.8
     - Hyperparameter search: Optuna with 100 trials, objective = AUC-ROC on validation
     - Training: distributed training on Spark (Databricks) for full dataset
     - Inference speed: <1ms per prediction (suitable for real-time)
   - Model B — XGBoost:
     - Configuration: similar to LightGBM for comparison
     - Additional: monotone constraints on key features (more skips = higher churn probability)
     - Training: GPU-accelerated (SageMaker training job)
   - Model C — Neural Network (TabNet):
     - Architecture: attention-based tabular model (inherent interpretability)
     - Configuration: N_d=64, N_a=64, N_steps=5, gamma=1.5
     - Training: PyTorch on GPU, batch size 4096, AdamW optimizer
   - Model D — Ensemble:
     - Stacking: LightGBM + XGBoost + TabNet → logistic regression meta-learner
     - Blending weights optimized on validation set
3. Model evaluation:
   - Discrimination metrics:
     - AUC-ROC: overall ranking ability
     - AUC-PR: performance on minority class (more informative for imbalanced data)
     - Precision-Recall curves at various thresholds
   - Business-relevant metrics:
     - Precision at top 10%: among subscribers flagged as highest risk, how many actually churn?
     - Recall at top 10%: of all churners, how many are in the top 10% risk score?
     - Lift: how much better than random at identifying churners?
     - Expected profit: (true positives × retention value) - (false positives × intervention cost)
   - Fairness metrics:
     - Equal opportunity: same true positive rate across demographic groups
     - Demographic parity: same positive prediction rate across groups
     - Calibration: predicted probability matches actual probability for all groups
   - Model comparison table:
     | Model | AUC-ROC | AUC-PR | Precision@10% | Recall@10% | Inference Time |
     | ...results from experiments... |
4. Model explainability:
   - Global explanations:
     - Feature importance: SHAP values (mean absolute SHAP per feature)
     - Partial dependence plots: relationship between key features and churn probability
     - Feature interaction analysis: top feature pairs with strongest interactions
   - Local explanations (per subscriber):
     - SHAP waterfall: top 5 factors driving this subscriber's churn prediction
     - Counterfactual explanations: "If this subscriber ordered 2 more times, churn probability would drop by X%"
     - Natural language explanation: template-based reason generation for customer success team
   - Business interpretation:
     - Translate model insights into actionable business intelligence:
       - "Subscribers who skip 3+ consecutive weeks have 5x churn risk"
       - "A delivery issue within 30 days of signup doubles churn probability"
       - "Subscribers who browse <3 recipes per week are 3x more likely to churn"
5. Model selection and documentation:
   - Selected model: LightGBM (best balance of performance, speed, and interpretability)
   - Model card:
     - Purpose: predict 30-day churn probability for active subscribers
     - Performance: AUC-ROC 0.87, precision 72% at recall 30%
     - Limitations: cold start for <2 week subscribers, performance degrades during promotional periods
     - Fairness: tested across age, gender, income — no significant disparities
     - Maintenance: monthly retraining, weekly monitoring
   - Reproducibility:
     - Training code versioned in Git (commit hash recorded)
     - Training data version recorded (Delta Lake time travel)
     - Random seeds fixed, environment reproducible (Docker)

Include MLflow experiment results, model comparison notebooks, SHAP analysis, and model card documentation.
```

---

### Prompt 4: Data Visualization and Storytelling

```
You are a DAMA-DMBOK2 data visualization specialist. Design the analytics and visualization layer for RetailPredict MealBox's churn prediction program.

Context:
- RetailPredict Customer Churn Dataset: model deployed, generating daily predictions for 5M subscribers
- Visualization needs: executive dashboards, customer success team operational views, marketing intervention targeting, data science model monitoring
- Tools: Tableau (enterprise BI), Streamlit (internal data science apps), Grafana (technical monitoring)
- Audiences: C-suite (strategic), Customer Success (operational), Marketing (tactical), Data Science (technical)

Deliverables:
1. Executive churn dashboard (Tableau):
   - Page 1 — Churn overview:
     - KPI tiles: current churn rate (trend vs last month/quarter/year), subscribers at risk (count and $), retention rate, intervention success rate
     - Churn trend: 12-month line chart with target line overlay
     - Churn by segment: bar chart showing churn rate by plan type, tenure cohort, geography
     - Revenue impact: waterfall chart showing revenue loss from churn vs recovery from retention
   - Page 2 — Retention program performance:
     - Intervention funnel: at-risk identified → contacted → offer accepted → retained (90 day confirmation)
     - ROI calculation: intervention cost vs retained revenue (monthly and cumulative)
     - Offer effectiveness: which retention offers work best (discount, free box, plan change, personal call)?
     - A/B test results: control vs treatment group retention rates
   - Page 3 — Churn drivers:
     - Feature importance visualization: top 10 churn drivers as horizontal bar chart
     - Driver trends: are the top churn drivers changing over time?
     - Actionable insights: each driver linked to potential business action
   - Design principles:
     - Clean, minimal design (tufte-inspired)
     - Color coding: red for negative trends, green for positive, grey for neutral
     - Progressive disclosure: summary → detail → drill-down
     - Mobile-responsive for executive phone viewing
2. Customer Success operational view (Streamlit):
   - At-risk subscriber list:
     - Sortable table: subscriber name, churn score, top 3 reasons, recommended action, last contact
     - Filters: risk tier (high/medium/low), intervention status, geography, plan type
     - Action buttons: assign to agent, send offer, schedule call, log interaction
   - Subscriber deep-dive:
     - Churn risk timeline: score trend over last 90 days
     - SHAP explanation: visual breakdown of why this subscriber is at risk
     - Behavioral history: order timeline, engagement trend, support interactions
     - Recommended interventions: personalized offer suggestions with expected success probability
     - Agent notes: previous interaction history and outcomes
   - Team performance:
     - Agent retention rate: which agents are most effective at saving at-risk subscribers?
     - Intervention timeliness: average time from prediction to first contact
     - Outcome tracking: interventions attempted vs successful
3. Marketing targeting dashboard (Tableau):
   - Campaign planning:
     - Audience builder: select subscribers by churn risk, segment, churn driver, offer eligibility
     - Audience size estimation: projected audience with real-time count
     - Expected ROI: predicted retention × LTV vs intervention cost
   - Campaign performance:
     - Real-time campaign metrics: sent, opened, clicked, offer accepted, retained
     - Attribution: did the campaign cause retention, or would they have stayed anyway?
     - Incrementality: treatment vs control group comparison
   - Personalization insights:
     - Offer affinity matrix: which subscriber segments respond to which offers?
     - Channel effectiveness: email vs push notification vs SMS vs phone call by segment
     - Timing optimization: best day/time to send retention communications
4. Data science monitoring dashboard (Grafana):
   - Model performance:
     - Real-time accuracy metrics: rolling AUC, precision, recall (with confidence intervals)
     - Calibration plot: predicted probability vs actual churn rate (updated weekly)
     - Threshold analysis: precision-recall tradeoff at current threshold
   - Data quality:
     - Feature completeness: null rates per feature, trending over time
     - Feature drift: distribution comparisons (current vs training) with KL-divergence
     - Data freshness: time since last feature computation per feature
   - Infrastructure:
     - Model serving latency: p50, p95, p99 (SLA: <100ms)
     - Throughput: predictions per second
     - Error rate: failed predictions / total requests
     - Resource utilization: CPU, memory, GPU for model serving
   - Alerts:
     - Model degradation: AUC drops >5% from baseline
     - Data drift: KL-divergence >0.1 on any top-20 feature
     - Latency spike: p99 > 500ms
     - Feature freshness: any feature >48 hours stale
5. Data storytelling for stakeholders:
   - Monthly churn insights report:
     - Narrative structure: situation → insight → recommendation → expected impact
     - Key findings: what changed this month? New churn drivers? Emerging patterns?
     - Visualization: annotated charts that tell a clear story
     - Recommendations: 3-5 actionable items with expected impact
   - Quarterly business review presentation:
     - Program ROI summary: investment vs return
     - Model performance trends: improving or degrading?
     - Strategic insights: subscriber behavior evolution, competitive dynamics
     - Roadmap: next quarter priorities
   - Ad-hoc analysis templates:
     - Cohort analysis template: compare any two cohorts on any metric
     - Root cause analysis template: investigate churn spike
     - What-if analysis template: model impact of price change, product change, etc.

Include Tableau workbook designs, Streamlit app code structure, Grafana dashboard JSON, and data storytelling templates.
```

---

### Prompt 5: Big Data Technologies and Infrastructure

```
You are a DAMA-DMBOK2 big data infrastructure specialist. Implement the data platform infrastructure for RetailPredict MealBox's data science program.

Context:
- RetailPredict Customer Churn Dataset: model and visualization ready, need production data platform
- Infrastructure needs: feature computation pipeline (daily for 5M subscribers), model training (monthly), real-time serving, monitoring
- Scale: 5M subscribers, 350 features, daily batch scoring + real-time event-triggered scoring
- Cloud: AWS (existing enterprise agreement), Databricks (data engineering), SageMaker (ML)
- Team: 2 data engineers, 1 ML engineer, 1 DevOps

Deliverables:
1. Data platform architecture:
   - Data lake (S3 + Delta Lake on Databricks):
     - Raw layer: ingestion from all source systems (PostgreSQL CDC, Amplitude events, Zendesk API, delivery API)
     - Curated layer: cleaned, joined, transformed data (subscriber 360 view)
     - Feature layer: computed features ready for ML consumption
     - Model layer: training datasets, model artifacts, predictions
   - Data ingestion:
     - CDC (Change Data Capture): Debezium for PostgreSQL → Kafka → Delta Lake
     - Event streaming: Amplitude events → Kinesis → Delta Lake
     - API ingestion: Zendesk, delivery APIs → Airflow-orchestrated batch pulls
     - Third-party: demographic data → monthly batch load
   - Processing (Databricks):
     - Daily feature pipeline: Spark jobs computing 350 features for all active subscribers
     - Weekly model retraining: automated training pipeline with MLflow integration
     - Ad-hoc analysis: interactive notebooks for data scientists
2. Feature pipeline implementation:
   - Airflow DAG: daily_feature_pipeline
     - Task 1: extract incremental data from all sources (Debezium CDC + API pulls)
     - Task 2: data quality checks (Great Expectations validation)
     - Task 3: feature computation (Databricks Spark job, ~45 minutes for 5M subscribers)
     - Task 4: feature validation (distribution checks, null rate checks)
     - Task 5: feature store load (Feast offline store: Delta Lake; online store: Redis)
     - Task 6: model scoring (batch prediction for all subscribers)
     - Task 7: results delivery (predictions to Customer Success CRM, dashboards)
   - Feature computation optimization:
     - Incremental computation: only recompute features for subscribers with new data
     - Caching: cache expensive aggregations (lifetime features don't change daily)
     - Parallelization: partition computation across Spark cluster
     - Monitoring: pipeline duration, data quality gates, resource utilization
3. Model serving infrastructure:
   - Batch scoring (primary):
     - Daily batch: score all 5M subscribers overnight
     - Output: subscriber_id, churn_score, top_3_reasons, recommended_intervention
     - Delivery: write to CRM (Salesforce), feature store, dashboard tables
   - Real-time scoring (event-triggered):
     - Trigger events: support ticket created, delivery issue, skip request, plan downgrade
     - Architecture: EventBridge → Lambda → SageMaker endpoint → CRM alert
     - Latency target: <5 seconds from trigger to CRM alert
     - Volume: ~50K event-triggered scorings per day
   - SageMaker endpoint:
     - Model: LightGBM served via SageMaker real-time endpoint
     - Instance: ml.c5.xlarge (single instance handles 1000 predictions/second)
     - Auto-scaling: 1-3 instances based on invocation rate
     - Model update: blue-green deployment for monthly model updates
4. MLOps automation:
   - Monthly retraining pipeline (SageMaker Pipelines):
     - Step 1: Collect latest 3 months of labeled data
     - Step 2: Feature engineering on training window
     - Step 3: Train LightGBM with hyperparameter optimization
     - Step 4: Evaluate on holdout set (must beat current production model by >0.5% AUC)
     - Step 5: If improved: register in MLflow, deploy to staging endpoint
     - Step 6: A/B test for 1 week (10% traffic)
     - Step 7: If A/B test positive: promote to production
   - Monitoring automation:
     - Model performance: Evidently AI weekly report comparing predictions vs outcomes
     - Data drift: automated PSI calculation for all features
     - Alerts: PagerDuty for critical issues, Slack for informational
5. Cost management:
   - Monthly cost budget: $30K (infrastructure + compute + storage)
   - Cost breakdown:
     - Databricks: $15K (daily feature pipeline, weekly training, ad-hoc analysis)
     - SageMaker: $5K (serving endpoint, training jobs)
     - S3/Delta Lake storage: $3K (raw + curated + features + models)
     - Redis (feature store online): $2K
     - Kafka/Kinesis (streaming): $3K
     - Monitoring/other: $2K
   - Optimization:
     - Databricks auto-scaling: scale down during off-hours
     - Spot instances: use for training jobs (70% savings)
     - S3 lifecycle: move old data to Glacier
     - Reserved capacity for always-on services

Include Airflow DAG code, Databricks notebooks, SageMaker pipeline definitions, and infrastructure Terraform.
```
