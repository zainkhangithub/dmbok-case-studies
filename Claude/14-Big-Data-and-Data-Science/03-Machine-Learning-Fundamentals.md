# Machine Learning Fundamentals
## Chapter 14: Big Data and Data Science — DAMA-DMBOK2

### Case Study: FraudWatch Transaction Anomaly Dataset
**Dataset:** FraudWatch Transaction Anomaly Dataset (2B annual credit card transactions, 50M cardholders, real-time authorization data, merchant information, and historical fraud patterns for a top-5 US card issuer)
**Industry:** Financial Services / Payment Card Issuing
**Scenario:** FraudWatch Bank is a top-5 US credit card issuer processing 2B transactions annually ($800B in volume) for 50M cardholders. Annual fraud losses are $450M (industry average), but their current rule-based fraud detection system has a 60% detection rate with a 3% false positive rate — meaning 40% of fraud goes undetected while 60M legitimate transactions are declined annually, causing $120M in lost revenue from customer friction and $30M in call center costs for false decline disputes. The Chief Risk Officer has mandated an ML-based fraud detection system that achieves 95% detection rate with <0.5% false positive rate, processing each transaction in <100ms for real-time authorization decisions.

---

### Prompt 1: ML Problem Formulation for Fraud Detection

```
You are a DAMA-DMBOK2 machine learning specialist for financial fraud. Formulate the ML problem and design the model development approach for FraudWatch Bank.

Context:
- FraudWatch Transaction Anomaly Dataset: 2B transactions/year, 50M cardholders, $450M annual fraud losses
- Current system: 5,000+ rules, 60% detection rate, 3% FPR (false positive rate)
- Target: 95% detection rate, <0.5% FPR, <100ms latency per transaction
- Extreme class imbalance: fraud rate ~0.1% (1 in 1,000 transactions)
- Real-time requirement: model must score during payment authorization (network allows 150ms total)
- Regulatory: must be explainable for dispute resolution, Fair Lending Act compliance, SR 11-7 model risk

Deliverables:
1. Problem formulation:
   - Framing options:
     - Binary classification: fraud (1) vs legitimate (0) per transaction
     - Anomaly detection: identify transactions deviating from cardholder's normal behavior
     - Sequence modeling: detect fraudulent transaction sequences (rapid succession, escalating amounts)
     - Recommendation: hybrid approach (classification + anomaly + sequence)
   - Label definition:
     - Confirmed fraud: chargebacks with fraud reason codes (most reliable, 45-day delay)
     - Reported fraud: cardholder reported unauthorized (faster, some false reports)
     - Detected fraud: caught by current system (biased toward current detection patterns)
     - Label strategy: use confirmed chargebacks as ground truth, account for reporting delay in evaluation
   - Prediction point: at authorization time (before transaction is approved/declined)
   - Decision framework: model score → threshold → authorize/decline/challenge (3D Secure)
2. Data landscape for fraud ML:
   - Transaction features:
     - Transaction attributes: amount, merchant category (MCC), merchant country, channel (card present/not present), entry mode (chip/swipe/online)
     - Temporal: time of day, day of week, days since last transaction, time since card issued
     - Geographic: distance from home, distance from last transaction, new merchant country
   - Cardholder profile features:
     - Behavioral baseline: average spend, typical merchants, typical times, typical geography
     - Velocity: transaction count last 1h/24h/7d, amount last 1h/24h/7d, unique merchants last 24h
     - Deviation: current transaction amount vs average, current merchant vs typical, current location vs typical
   - Merchant features:
     - Merchant risk score: historical fraud rate at this merchant
     - Merchant category risk: MCC-level fraud rate
     - Merchant age: new merchants are higher risk
   - Network/graph features:
     - Shared attributes: other cards used at same merchant, same device, same IP
     - Compromise indicators: merchant recently had data breach, card used at known compromised terminal
   - External features:
     - Dark web monitoring: card number appearing on dark web markets
     - Known fraud patterns: current attack vectors (e.g., card-not-present after chip compromise)
3. Class imbalance strategies:
   - Training data strategies:
     - Undersampling majority: random undersampling 10:1 ratio (vs 1000:1 natural)
     - SMOTE for minority: generate synthetic fraud examples (caution: can create unrealistic patterns)
     - Cost-sensitive learning: assign fraud class weight 100x (reflect actual cost asymmetry)
     - Ensemble of undersampled models: balanced random forest / EasyEnsemble
     - Focal loss: for neural network approaches (down-weight easy negatives)
   - Evaluation strategy:
     - Never use accuracy (99.9% by predicting all legitimate)
     - Primary: Area Under Precision-Recall Curve (AU-PRC)
     - Business metric: dollar amount of fraud detected / total fraud dollar amount
     - Operational metric: FPR at fixed TPR (e.g., FPR when TPR = 95%)
     - Cost-based metric: (fraud caught × fraud cost) - (false declines × decline cost)
4. Model architecture design:
   - Ensemble of specialized models:
     - Model 1 — Transaction scorer (LightGBM): per-transaction features, fast inference
     - Model 2 — Behavioral anomaly (autoencoder): deviation from cardholder norm
     - Model 3 — Sequence model (LSTM): temporal transaction patterns
     - Model 4 — Graph features (GNN): network-level compromise detection
     - Ensemble: meta-learner combining all model scores into final fraud probability
   - Latency budget allocation (total: 100ms):
     - Feature computation: 30ms
     - Model 1 (LightGBM): 5ms
     - Model 2 (autoencoder): 10ms
     - Model 3 (LSTM): 15ms
     - Model 4 (graph features): 20ms
     - Ensemble + decision: 5ms
     - Network overhead: 15ms
5. Model risk management (SR 11-7):
   - Model validation requirements:
     - Conceptual soundness: documented rationale for model design choices
     - Developmental evidence: training methodology, performance metrics, alternative approaches
     - Outcomes analysis: backtesting on historical data, out-of-time validation
   - Ongoing monitoring:
     - Model performance tracking: monthly detection rate, FPR, precision
     - Population stability: PSI monitoring for input feature distributions
     - Outcome testing: compare model predictions to actual fraud outcomes (with lag)
   - Governance:
     - Model inventory registration
     - Annual model validation by independent team
     - Model change management: any material change requires re-validation

Include problem formulation document, feature taxonomy, class imbalance analysis, latency budget allocation, and SR 11-7 documentation templates.
```

---

### Prompt 2: Feature Engineering for Real-Time Fraud Detection

```
You are a DAMA-DMBOK2 ML feature engineer for fraud detection. Design and implement the real-time feature engineering pipeline for FraudWatch Bank.

Context:
- FraudWatch Transaction Anomaly Dataset: 2B transactions/year, must compute features in <30ms per transaction
- Feature categories: transaction-level, cardholder profile, velocity, deviation, merchant risk, network/graph
- Real-time challenge: velocity features require aggregation across recent transactions (counts, sums over time windows)
- Infrastructure: Kafka (transaction stream), Redis (feature store), Flink (stream processing), Spark (batch features)

Deliverables:
1. Real-time feature computation architecture:
   - Feature categories by computation method:
     - Immediate (0ms): transaction attributes (amount, MCC, channel) — already in transaction message
     - Lookup (5ms): cardholder profile, merchant risk score — pre-computed, Redis lookup
     - Streaming aggregate (15ms): velocity features (count/sum in time windows) — Flink stateful computation
     - Derived (5ms): deviation features (current vs profile) — computed from immediate + lookup features
   - Architecture:
     - Transaction arrives → Kafka → Flink enrichment job → Redis write → Model service reads from Redis
     - Parallel: feature computation and model inference overlap where possible
2. Velocity feature engineering:
   - Time-windowed aggregations (computed by Flink, stored in Redis):
     - Transaction count: last 1 hour, 6 hours, 24 hours, 7 days, 30 days
     - Transaction amount sum: last 1 hour, 6 hours, 24 hours, 7 days, 30 days
     - Unique merchant count: last 24 hours, 7 days
     - Unique country count: last 24 hours, 7 days
     - Declined transaction count: last 1 hour, 24 hours
     - Card-not-present count: last 24 hours
   - Flink implementation:
     - Keyed state: per-cardholder state in RocksDB
     - Sliding windows: event-time-based with watermarks
     - State cleanup: expire state for inactive cardholders (>90 days)
     - Exactly-once: checkpoint-based fault tolerance
3. Behavioral deviation features:
   - Cardholder profile (batch-computed daily, stored in Redis):
     - Average transaction amount (90-day rolling)
     - Typical transaction hour distribution (24-bucket histogram)
     - Typical merchant categories (top 10 MCCs by frequency)
     - Typical geographic region (home state, most frequent cities)
     - Transaction frequency baseline (transactions per day average)
   - Deviation computation (real-time):
     - Amount deviation: (current_amount - avg_amount) / std_amount (z-score)
     - Time deviation: how unusual is this hour for this cardholder? (probability from histogram)
     - Merchant deviation: has cardholder used this MCC before? First time at this merchant?
     - Location deviation: distance from home, distance from previous transaction
     - Velocity deviation: current velocity vs baseline (is activity elevated?)
4. Graph and network features:
   - Pre-computed graph features (batch, updated hourly):
     - Merchant compromise score: % of cards used at this merchant in last 30 days that later had fraud
     - Shared device score: how many distinct cards used from same device/IP recently?
     - Card-merchant affinity: is this an established relationship or new?
   - Near-real-time network signals:
     - Rapid cross-merchant pattern: same card at 5+ merchants in 1 hour (cloned card)
     - Surge detection: multiple cards at same merchant with similar patterns (compromised merchant)
     - Geographic impossibility: transactions in two distant cities within impossible travel time
5. Feature store design (Redis):
   - Key structure: cardholder_id → feature_hash_map
   - Feature freshness: velocity features updated on every transaction, profile features updated daily
   - Memory optimization: only store active cardholders (50M × 2KB = 100GB Redis cluster)
   - High availability: Redis Cluster with 6 nodes (3 master + 3 replica), cross-AZ
   - TTL management: features expire after 90 days of inactivity

Include Flink job code, Redis schema design, feature computation benchmarks, and feature freshness monitoring.
```

---

### Prompt 3: Model Training and Evaluation

```
You are a DAMA-DMBOK2 ML model developer for fraud detection. Train and evaluate the fraud detection model ensemble for FraudWatch Bank.

Context:
- FraudWatch Transaction Anomaly Dataset: features implemented, training data prepared
- Training data: 2 years of labeled transactions (4B records, 4M confirmed fraud cases)
- Models to train: LightGBM (transaction scorer), autoencoder (anomaly), LSTM (sequence), ensemble
- Evaluation: must demonstrate 95% detection rate at <0.5% FPR
- Compute: Databricks (Spark for data prep), SageMaker (model training), GPU instances for deep learning

Deliverables:
1. Training data preparation:
   - Label engineering: confirmed fraud (chargeback with fraud reason code) lagged by 45 days
   - Sample strategy: 2 years training, 3 months validation (temporal), 3 months test (temporal)
   - Fraud type stratification: ensure all fraud types represented (card-not-present, counterfeit, lost/stolen, account takeover)
   - Feature computation: point-in-time correct features (no future information leakage)
   - Data quality checks: null rates, distribution validation, feature-label correlation sanity check
2. Individual model training:
   - LightGBM transaction scorer:
     - Features: all 200+ features, scale_pos_weight = 100
     - Hyperparameters: Optuna search (200 trials), optimizing F1 at target threshold
     - Training: Databricks distributed LightGBM, 4-hour training job
     - Expected: AUC-ROC ~0.98, AU-PRC ~0.70
   - Autoencoder anomaly detector:
     - Architecture: 200 → 128 → 64 → 32 → 64 → 128 → 200 (symmetric)
     - Training: on legitimate transactions only (learn normal behavior)
     - Scoring: reconstruction error as anomaly score
     - Expected: catches novel fraud patterns not seen in labeled training data
   - LSTM sequence model:
     - Architecture: sequence of last 20 transactions → LSTM (128 units) → dense → fraud probability
     - Features per timestep: amount, MCC, time_delta, channel, location (embedded)
     - Training: PyTorch, GPU-accelerated, teacher forcing
     - Expected: catches sequential patterns (testing followed by escalation)
3. Ensemble design and training:
   - Stacking architecture:
     - Level 0: LightGBM score, autoencoder anomaly score, LSTM sequence score
     - Level 1: logistic regression meta-learner (simple, interpretable combination)
     - Level 1 training: use validation set predictions as features, fraud labels as target
   - Dynamic ensemble:
     - Weight adjustment based on fraud type: LSTM dominates for sequential fraud, autoencoder for novel patterns
     - Confidence calibration: Platt scaling for probability calibration
4. Comprehensive evaluation:
   - Performance at operating point:
     - TPR (detection rate) = 95%: what is the FPR? (target: <0.5%)
     - FPR = 0.5%: what is the TPR? (hope: >95%)
     - Dollar-weighted metrics: % of fraud dollars detected, % of legitimate dollars declined
   - Segment analysis:
     - Performance by fraud type: CNP, counterfeit, lost/stolen, ATO
     - Performance by transaction channel: online, in-store, mobile
     - Performance by amount: small (<$50), medium ($50-500), large (>$500)
     - Performance by cardholder tenure: new (<6 months), established (6m-3y), long-term (>3y)
   - Fairness analysis:
     - Detection rate equity: same detection rate across demographic segments
     - False positive equity: same false decline rate across demographics
     - Disparate impact testing per Equal Credit Opportunity Act
5. Business impact projection:
   - Fraud detection improvement: 60% → 95% detection = $158M additional fraud prevented
   - False decline reduction: 3% → 0.5% FPR = $100M additional legitimate revenue
   - Call center savings: fewer false decline disputes = $25M savings
   - Total impact: $283M annual benefit from model improvement
   - Implementation cost: $15M (one-time) + $5M/year (operations)

Include training notebooks, evaluation reports, fairness analysis, and business impact calculation.
```

---

### Prompt 4: Data Visualization for Fraud Analytics

```
You are a DAMA-DMBOK2 fraud analytics visualization specialist. Design the fraud detection analytics and visualization layer for FraudWatch Bank.

Context:
- FraudWatch Transaction Anomaly Dataset: ML models deployed, generating real-time fraud scores
- Visualization audiences: fraud operations team (real-time monitoring), risk management (strategic), compliance (regulatory), cardholders (self-service)
- Tools: Tableau (strategic dashboards), custom React app (operations), Grafana (model monitoring)

Deliverables:
1. Fraud operations real-time dashboard:
   - Live fraud monitoring:
     - Real-time transaction map: geographic visualization of high-score transactions
     - Alert queue: prioritized list of flagged transactions for analyst review
     - Fraud ring detection: network visualization of connected suspicious transactions
     - Volume and score distribution: live histogram of fraud scores across all transactions
   - Case management:
     - Case detail view: transaction details, cardholder history, model explanation (SHAP)
     - Analyst decision: approve, decline, escalate, block card
     - Outcome tracking: was the decision correct? (feedback for model)
2. Strategic risk dashboard:
   - Fraud trend analysis:
     - Fraud rate by type, channel, geography (monthly trends)
     - Loss severity: average fraud amount trends
     - Detection effectiveness: detection rate over time
   - Model performance:
     - ROC curve with operating point highlighted
     - Precision-recall over time
     - False positive impact: declined legitimate transactions trend
   - Competitive benchmarking:
     - Industry fraud rate comparison
     - Detection rate vs industry
3. Regulatory compliance visualization:
   - Fair lending compliance:
     - False positive rates by demographic segment
     - Detection rates by demographic segment
     - Statistical significance testing results
   - Model governance:
     - Model validation status, last validation date
     - Performance vs. approved thresholds
     - Change log: model updates and their impacts
4. Cardholder self-service:
   - Mobile app fraud alerts:
     - Push notification with transaction details for high-risk transactions
     - "Was this you?" confirmation interface
     - Real-time card freeze/unfreeze
   - Transaction security dashboard:
     - Security score for recent transactions
     - Spending pattern summary
     - Alerts and recommendations
5. Model explainability visualization:
   - Per-transaction explanation:
     - SHAP waterfall chart: top factors contributing to fraud score
     - Comparison to normal behavior: this transaction vs typical
     - Similar historical cases: previously confirmed fraud with similar patterns
   - Aggregate insight visualization:
     - Feature importance trends over time (are fraud patterns changing?)
     - Emerging fraud pattern detection and visualization
     - Geographic fraud hotspot evolution

Include dashboard wireframes, real-time visualization architecture, and React component designs for operations UI.
```

---

### Prompt 5: Big Data Technologies for Fraud Detection

```
You are a DAMA-DMBOK2 big data technology specialist for fraud detection. Implement the production big data infrastructure for FraudWatch Bank's ML-based fraud detection system.

Context:
- FraudWatch Transaction Anomaly Dataset: models trained and validated, ready for production deployment
- Production requirements: 2B transactions/year (6.3M/day, 250K/hour peak), <100ms scoring latency, 99.99% availability
- Technology stack: Kafka (streaming), Flink (feature computation), Redis (feature store), SageMaker (model serving), Kubernetes (orchestration)
- Regulatory: PCI-DSS (card data security), SOX (financial controls), OCC heightened standards (large bank)
- Team: 6 ML engineers, 4 platform engineers, 2 SRE

Deliverables:
1. Production infrastructure architecture:
   - Transaction flow:
     - Card network (Visa/MC) → Authorization gateway → Kafka → Flink (features) → Model service → Decision engine → Authorization response
     - End-to-end latency budget: 100ms (within 150ms network SLA)
   - High availability:
     - Multi-AZ deployment: active-active in 2 AWS regions
     - Failover: automatic regional failover in <30 seconds
     - Degradation: if ML unavailable, fall back to rule-based system (never decline all transactions)
   - Scalability:
     - Horizontal scaling: all components auto-scale based on transaction volume
     - Peak handling: Black Friday/Cyber Monday (3x normal volume)
     - Capacity planning: quarterly load testing and capacity review
2. Kafka + Flink streaming infrastructure:
   - Kafka cluster:
     - 3 AZ deployment, 9 brokers, dedicated for fraud pipeline
     - Topics: raw_transactions, enriched_transactions, fraud_scores, fraud_alerts, model_feedback
     - Throughput: 10K messages/second sustained, 50K peak
     - Retention: 7 days (fraud investigation window)
   - Flink feature computation:
     - Job: transaction → feature enrichment → feature store update → model request trigger
     - Parallelism: auto-scaled based on Kafka lag (target: <5 second lag)
     - State: per-cardholder velocity state in RocksDB (50M active cardholders)
     - Checkpointing: every 30 seconds, incremental to S3
     - Recovery: automatic restart from latest checkpoint on failure (<60 second recovery)
3. Model serving at scale:
   - SageMaker multi-model endpoint:
     - LightGBM: CPU inference, auto-scaling 5-50 instances based on invocation rate
     - Autoencoder + LSTM: GPU inference, auto-scaling 2-10 instances
     - Ensemble logic: Lambda function combining model outputs
   - Latency optimization:
     - Model compilation: SageMaker Neo for optimized inference
     - Connection pooling: persistent connections between Flink and model endpoint
     - Batching: micro-batch 5-10 transactions for GPU model efficiency
     - Caching: cache model results for retry scenarios (Redis, 5-minute TTL)
   - Canary deployment:
     - New model versions deployed to 5% traffic for 24 hours
     - Automated comparison: new model performance vs production model
     - Automatic promotion if performance is equal or better
     - Automatic rollback if FPR increases >0.1% or detection drops >1%
4. Security and compliance:
   - PCI-DSS compliance:
     - Network segmentation: fraud processing in isolated VPC
     - Encryption: TLS 1.3 in transit, AES-256 at rest for all card data
     - Tokenization: PAN (card number) tokenized before feature computation
     - Access control: MFA required, principle of least privilege, quarterly access review
     - Logging: all access to cardholder data logged and monitored
   - Model governance:
     - Model inventory: all models registered with risk rating
     - Annual validation: independent model validation team review
     - Change control: all model changes through formal change management
     - Documentation: model cards, validation reports, performance monitoring evidence
   - Audit trail:
     - Every decision logged: transaction, model scores, threshold, decision, timestamp
     - Immutable storage: decision logs cannot be modified (S3 Object Lock)
     - Retention: 7 years for regulatory compliance
     - Queryable: analysts can retrieve any historical decision for dispute resolution
5. Monitoring and operations:
   - Real-time monitoring (Grafana):
     - Transaction throughput: volume, latency distribution, error rate
     - Model performance: fraud score distribution, alert rate, detection rate (with lag)
     - Infrastructure: CPU/memory/GPU utilization, Kafka lag, Redis hit rate
     - SLA compliance: % of transactions scored within 100ms
   - Alerting:
     - P1: scoring latency >100ms, error rate >0.1%, model endpoint down
     - P2: Kafka lag >30 seconds, feature store miss rate >5%
     - P3: model drift detected, performance degradation trending
   - Incident response:
     - Runbook: model serving failure → automatic rule-based fallback → page SRE → restore ML
     - Disaster recovery: tested quarterly, RTO <5 minutes, RPO <1 minute
   - Capacity planning:
     - Monthly: review utilization trends, forecast growth
     - Quarterly: load test at 3x current volume
     - Annual: infrastructure review and technology refresh planning

Include AWS architecture diagrams, Kubernetes manifests, Flink job configurations, SageMaker endpoint setup, and PCI-DSS compliance documentation.
```
