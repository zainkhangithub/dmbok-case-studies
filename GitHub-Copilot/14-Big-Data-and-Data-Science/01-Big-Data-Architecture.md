# Big Data Architecture
## Chapter 14: Big Data and Data Science — DAMA-DMBOK2

### Case Study: SocialStream Real-Time Feed Dataset
**Dataset:** SocialStream Real-Time Feed Dataset (500M daily social media events including posts, comments, reactions, shares, and user interactions across 15 platforms for a global media intelligence company)
**Industry:** Media Intelligence / Social Analytics
**Scenario:** SocialStream Analytics is a media intelligence company serving 2,000 enterprise clients (brands, agencies, governments) with real-time social media monitoring across 15 platforms (X/Twitter, Facebook, Instagram, TikTok, Reddit, YouTube, etc.) in 50 languages. They ingest 500M social events daily (60TB raw data/day) and must deliver real-time sentiment analysis, trend detection, crisis alerts, and competitive intelligence dashboards to clients within seconds of content being posted. Their current Hadoop-based architecture cannot scale beyond 200M events/day, has 15-minute processing latency (vs <30 seconds required), and costs $4M/month in cloud infrastructure. The CTO must redesign the big data architecture to handle 10x scale at 50% lower cost while achieving near-real-time processing.

---

### Prompt 1: Big Data Architecture Assessment and Design

```
You are a DAMA-DMBOK2 big data architect. Design a modern big data architecture for SocialStream Analytics' real-time social media intelligence platform.

Context:
- SocialStream Real-Time Feed Dataset: 500M events/day (peak: 2B during major events), 60TB raw/day, 15 platforms, 50 languages
- Current architecture: Hadoop HDFS + MapReduce + Hive (batch), some Spark, Elasticsearch (search), PostgreSQL (metadata)
- Pain points: 15-minute latency (need <30 seconds), can't scale beyond 200M/day, $4M/month infrastructure, operational complexity
- Requirements: real-time processing (<30 seconds), 10x scale (5B events/day headroom), 50% cost reduction, multi-tenant (2,000 clients)
- Data types: text (posts, comments), images (with text extraction), video metadata, user profiles, engagement metrics, geolocation
- Processing needs: NLP (sentiment, entity extraction, topic classification), trend detection, anomaly detection, summarization

Deliverables:
1. Architecture assessment and pattern selection:
   - Current architecture analysis:
     - Hadoop/MapReduce bottlenecks: batch-only processing, high latency, resource inefficiency
     - Elasticsearch limitations: index bloat, query performance degradation at scale
     - Cost drivers: over-provisioned clusters, storage duplication, license costs
   - Architecture pattern evaluation:
     - Lambda architecture: batch + speed layers (pros: completeness; cons: code duplication, complexity)
     - Kappa architecture: streaming-only (pros: simplicity; cons: reprocessing challenges)
     - Lakehouse architecture: unified batch + streaming on data lake (pros: best of both; cons: newer, fewer patterns)
     - Recommendation: Kappa-inspired lakehouse architecture
       - Primary: streaming processing for real-time (Kafka + Flink)
       - Storage: object storage with Delta Lake (unified batch/streaming)
       - Serving: purpose-built serving layers (search, analytics, ML)
       - Batch: reprocessing uses same streaming code on historical data
   - Technology selection:
     - Ingestion: Apache Kafka (event streaming) + custom API connectors
     - Stream processing: Apache Flink (stateful streaming, exactly-once semantics)
     - Storage: S3 + Delta Lake (Databricks) for unified data lake
     - Search/serving: OpenSearch (real-time search), ClickHouse (analytics), Redis (caching)
     - ML serving: Ray Serve (NLP model serving at scale)
     - Orchestration: Kubernetes (compute), Terraform (infrastructure)
2. Real-time ingestion architecture:
   - Social platform connectors:
     - Official APIs: Twitter Firehose, Meta Graph API, Reddit Pushshift, YouTube Data API
     - Web scraping (where permitted): headless browsers for platforms without streaming APIs
     - Partner feeds: news wire services, blog aggregators
     - Rate limit management: per-platform throttling, credential rotation, backpressure handling
   - Kafka cluster design:
     - Topic strategy: one topic per platform × content type (e.g., twitter.posts, reddit.comments)
     - Partitioning: by client_id for multi-tenant isolation, or by content_hash for load distribution
     - Replication: factor 3 for durability, min.insync.replicas = 2
     - Retention: 7 days in Kafka (hot), then offload to S3/Delta Lake
     - Capacity: 60TB/day throughput, 500K messages/second sustained, 5M/second peak
   - Schema management:
     - Confluent Schema Registry: Avro schemas for all event types
     - Schema evolution: backward-compatible changes without breaking consumers
     - Data contract: producer guarantees on schema, quality, and freshness
3. Stream processing design (Apache Flink):
   - Processing pipeline stages:
     - Stage 1 — Enrichment: language detection, deduplication, author resolution, geolocation
     - Stage 2 — NLP: sentiment analysis, entity extraction, topic classification, toxicity scoring
     - Stage 3 — Aggregation: real-time metrics (volume, sentiment, trends) per client/topic/brand
     - Stage 4 — Detection: anomaly detection (viral content, crisis signals, competitor spikes)
     - Stage 5 — Routing: deliver processed events to per-client output streams
   - Flink configuration:
     - Exactly-once semantics with Kafka transactions
     - Event time processing with watermarks (handle 5-minute late arrivals)
     - State backend: RocksDB for large state (per-client aggregations)
     - Checkpointing: incremental checkpoints every 60 seconds
     - Parallelism: auto-scaling based on Kafka consumer lag
   - Multi-tenant processing:
     - Client-specific processing rules: each client has custom keyword lists, brand names, competitors
     - Rule engine: client configurations stored in Redis, hot-reloaded without pipeline restart
     - Isolation: per-client resource quotas, no noisy neighbor effects
     - Output routing: filtered events delivered to per-client Kafka topics
4. Storage and serving layer:
   - Data lakehouse (Delta Lake on S3):
     - Bronze: raw events (all 60TB/day), partitioned by date/platform
     - Silver: enriched events (NLP-processed, deduplicated), partitioned by date/client
     - Gold: aggregated metrics (hourly/daily rollups by client/topic/brand/sentiment)
     - Retention: Bronze 30 days, Silver 1 year, Gold 5 years
   - Search serving (OpenSearch):
     - Real-time full-text search across all processed social content
     - Index strategy: time-based indices (daily rollover), per-client index aliases
     - Hot-warm-cold: 7 days hot (SSD), 30 days warm (HDD), 1 year cold (S3 snapshots)
     - Query performance: <500ms for full-text search across 30-day window
   - Analytics serving (ClickHouse):
     - Pre-aggregated metrics for dashboard queries
     - Columnar storage: fast aggregation (counts, averages, percentiles)
     - Materialized views: automatically update aggregates as data arrives
     - Query performance: <1 second for dashboard analytics queries
   - Caching (Redis):
     - Hot data: current trending topics, active client sessions, recent alerts
     - TTL-based expiration aligned with dashboard refresh rates
5. Cost optimization:
   - Cost model comparison:
     - Current: $4M/month (Hadoop cluster, Elasticsearch, PostgreSQL, compute)
     - Target: $2M/month (50% reduction) while handling 10x more data
   - Cost optimization strategies:
     - Compute: Kubernetes spot instances for non-critical processing (60% savings)
     - Storage: S3 lifecycle policies (hot → warm → glacier), compression (Zstandard), deduplication
     - Processing: Flink efficiency vs MapReduce (10x throughput per core)
     - Right-sizing: auto-scaling based on actual load vs permanent over-provisioning
     - Data tiering: process only what's needed in real-time, batch the rest
   - Architecture implementation roadmap

Include architecture diagrams, Kafka topic designs, Flink job DAGs, cost comparison models, and migration plan.
```

---

### Prompt 2: Lambda/Kappa Architecture Implementation

```
You are a DAMA-DMBOK2 big data architect. Implement the streaming-first (Kappa-inspired) architecture with batch reprocessing for SocialStream Analytics.

Context:
- SocialStream Real-Time Feed Dataset: Kappa-inspired lakehouse architecture selected
- Implementation scope: Kafka cluster, Flink processing pipeline, Delta Lake storage, serving layers
- Cloud platform: AWS (selected for cost and ecosystem)
- Team: 8 data engineers, 4 ML engineers, 2 DevOps/SRE

Deliverables:
1. Kafka cluster implementation:
   - Cluster topology: 3 AZ deployment for high availability
   - Broker configuration: 15 brokers, i3en.2xlarge (NVMe for log performance)
   - Topic architecture with partition strategy and consumer group design
   - Monitoring: Kafka metrics → Prometheus → Grafana dashboards
   - Operations: automated topic management, partition rebalancing, upgrade procedures
2. Flink processing pipeline implementation:
   - Job graph design: source (Kafka) → operators (enrich, NLP, aggregate, detect) → sinks (multiple)
   - NLP integration: gRPC calls to GPU-served models (Ray Serve cluster)
   - State management: per-client state for aggregations, windowed state for trend detection
   - Error handling: dead letter queues, retry policies, alerting on processing failures
   - Deployment: Flink on Kubernetes (native mode), auto-scaling based on backpressure
3. Delta Lake implementation:
   - Table design: bronze/silver/gold with schema evolution support
   - Streaming writes: Flink → Delta Lake connector with exactly-once guarantees
   - Compaction and optimization: Z-ORDER, OPTIMIZE, VACUUM scheduling
   - Time travel: enable point-in-time queries for debugging and reprocessing
4. Batch reprocessing capability:
   - Use case: algorithm improvement requires reprocessing historical data with new NLP model
   - Approach: same Flink job code, different source (Delta Lake instead of Kafka), same sinks
   - Scheduling: Airflow-orchestrated reprocessing jobs during off-peak
   - Backfill: process historical data without affecting real-time pipeline
5. End-to-end latency optimization:
   - Target: <30 seconds from social post → client dashboard update
   - Latency budget: ingestion (5s) + processing (15s) + serving update (5s) + dashboard refresh (5s)
   - Optimization techniques: pipeline parallelism, async I/O, batch windowing, connection pooling
   - Monitoring: distributed tracing (Jaeger) for per-event latency tracking

Include infrastructure-as-code (Terraform), Flink job configurations, Delta Lake table schemas, and monitoring dashboards.
```

---

### Prompt 3: Data Science Lifecycle (CRISP-DM)

```
You are a DAMA-DMBOK2 data science process specialist. Implement the end-to-end data science lifecycle using CRISP-DM for SocialStream Analytics.

Context:
- SocialStream Real-Time Feed Dataset: big data architecture operational, NLP models need improvement
- Data science use case: build a multilingual real-time crisis detection model that identifies brand crises from social media within 2 minutes of first signal
- Current crisis detection: rule-based (keyword matching), misses 40% of crises, 30% false positive rate
- Target: ML-based crisis detection — detect 95% of crises within 2 minutes, <5% false positive rate
- Historical data available: 3 years of social data, 500 labeled crisis events, 10,000 non-crisis events
- Team: 4 ML engineers, 2 data scientists, 1 MLOps engineer

Deliverables:
1. Business understanding (CRISP-DM Phase 1):
   - Business objectives: detect brand crises in real-time to enable client response within the "golden hour"
   - Success criteria: 95% recall, <5% FPR, <2 minute detection latency, 50 language coverage
   - Data science problem formulation: binary time-series classification with streaming inference
   - Risk assessment: false positives erode client trust, false negatives cause client churn
   - Project plan: 16-week development cycle from prototype to production
2. Data understanding (CRISP-DM Phase 2):
   - Data inventory: 3 years × 500M events/day = 500B+ events available
   - Crisis event catalog: 500 labeled crises across industries (recall, scandal, security breach, executive misconduct, product failure)
   - Feature exploration: volume spikes, sentiment shifts, influencer amplification, hashtag emergence, cross-platform spread
   - Data quality assessment: label quality (inter-annotator agreement), data completeness, temporal coverage
   - EDA findings: crisis signatures in data (volume doubling time, sentiment velocity, network spread patterns)
3. Data preparation (CRISP-DM Phase 3):
   - Training dataset construction: crisis windows (2-hour pre/post first signal) + matched non-crisis windows
   - Feature engineering:
     - Volume features: message rate, rate acceleration, deviation from baseline
     - Sentiment features: average sentiment, sentiment velocity, negative spike detection
     - Network features: unique authors, influencer participation, cross-platform spread rate
     - Content features: new keyword emergence, entity co-occurrence, emotional intensity
     - Temporal features: time-of-day, day-of-week, recency-weighted metrics
   - Data augmentation: synthetic minority oversampling for rare crisis types
   - Train/validation/test split: temporal split (not random) to prevent data leakage
4. Modeling (CRISP-DM Phase 4):
   - Model architecture evaluation:
     - Approach 1: gradient boosted trees on engineered features (XGBoost/LightGBM)
     - Approach 2: LSTM/Transformer on sequential social events
     - Approach 3: ensemble combining feature-based and sequence models
   - Experiment tracking: MLflow for all experiments
   - Hyperparameter optimization: Optuna with early stopping
   - Model evaluation: precision, recall, F1, detection latency, false positive rate
   - Model selection: best model on held-out temporal test set
5. Evaluation and deployment (CRISP-DM Phases 5-6):
   - Offline evaluation: retrospective crisis detection on historical data
   - Online evaluation: shadow mode (run alongside current system, compare detections)
   - A/B testing: 10% of clients on new model, 90% on current, measure client satisfaction
   - Production deployment: Flink integration, real-time inference at 500M events/day
   - Monitoring: model performance drift, data drift, concept drift detection
   - Retraining strategy: monthly retrain with latest crisis events

Include experiment notebooks, feature engineering code, model training scripts, evaluation reports, and deployment configurations.
```

---

### Prompt 4: Machine Learning Model Development and Deployment

```
You are a DAMA-DMBOK2 ML engineering specialist. Build and deploy production ML models for SocialStream Analytics' crisis detection system.

Context:
- SocialStream Real-Time Feed Dataset: CRISP-DM process completed, ensemble model selected (XGBoost + Transformer)
- Production requirements: 500M events/day inference, <5 second per-event latency, 99.9% availability
- Model serving: must support 50 languages, model versioning, A/B testing, graceful degradation
- MLOps requirements: automated retraining pipeline, model monitoring, drift detection, CI/CD for ML
- Infrastructure: AWS (SageMaker, EKS, S3, Lambda)

Deliverables:
1. Model architecture for production:
   - Multi-model ensemble:
     - Model A — Feature-based (XGBoost): fast inference on pre-computed features
     - Model B — Language model (multilingual BERT fine-tuned): deep text understanding
     - Model C — Time-series (LSTM): temporal pattern detection
     - Ensemble logic: weighted voting with dynamic weight adjustment based on confidence
   - Multilingual support:
     - Multilingual BERT handles 50 languages natively
     - Feature-based model uses language-agnostic features (volume, sentiment scores, network metrics)
     - Language-specific fine-tuning for top 10 languages
   - Model versioning:
     - Semantic versioning: major.minor.patch (breaking change, improvement, bugfix)
     - Model registry: MLflow Model Registry with stage transitions (staging → production → archived)
     - Rollback capability: instant rollback to previous version on performance degradation
2. ML pipeline (training):
   - Automated retraining pipeline (SageMaker Pipelines):
     - Data collection: aggregate new labeled crisis events monthly
     - Feature engineering: compute features on new training data
     - Training: retrain all 3 models with expanded dataset
     - Evaluation: compare new model vs current production model on holdout set
     - Promotion gate: new model must be statistically significantly better (p<0.05)
     - Deployment: if gate passes, promote to production via canary deployment
   - Feature store (SageMaker Feature Store):
     - Real-time features: latest volume, sentiment, network metrics per brand (updated every 5 seconds)
     - Batch features: historical baselines, seasonal patterns, brand-specific thresholds
     - Feature versioning: track feature computation logic changes
3. Model serving infrastructure:
   - Ray Serve deployment on EKS:
     - GPU serving: multilingual BERT on g4dn.xlarge instances (auto-scaling 2-20 instances)
     - CPU serving: XGBoost and LSTM on c5.4xlarge instances (auto-scaling 4-40 instances)
     - Batching: dynamic batching for GPU efficiency (batch size 32-128, max wait 100ms)
     - Load balancing: intelligent routing based on model latency and queue depth
   - Inference pipeline:
     - Input: social event arrives from Flink
     - Step 1: feature lookup (Redis) + feature computation
     - Step 2: parallel inference across all 3 models
     - Step 3: ensemble combination and confidence scoring
     - Step 4: threshold decision (alert if confidence > threshold, configurable per client)
     - Step 5: result written to Kafka (alerts topic) and ClickHouse (metrics)
   - Latency optimization:
     - Feature pre-computation: features ready before model inference
     - Model quantization: INT8 quantization for BERT (2x speedup, <1% accuracy loss)
     - ONNX Runtime: optimized inference runtime for XGBoost and LSTM
     - Connection pooling and gRPC for inter-service communication
4. Model monitoring and drift detection:
   - Performance monitoring:
     - Real-time accuracy tracking: compare predictions to confirmed crisis outcomes
     - Precision/recall dashboards: weekly rolling metrics
     - Latency monitoring: p50, p95, p99 inference latency
     - Throughput monitoring: inferences/second, queue depth
   - Data drift detection:
     - Feature distribution monitoring: KL-divergence, PSI (Population Stability Index)
     - Input data quality: null rates, value distributions, volume patterns
     - Alert on significant distribution shift (potential model degradation)
   - Concept drift detection:
     - Prediction confidence trends: decreasing confidence indicates concept drift
     - Performance metric trends: degrading precision/recall over time
     - New crisis pattern detection: types of crises not seen in training data
   - Automated response:
     - Minor drift: alert data science team, schedule accelerated retraining
     - Major drift: activate fallback model, trigger emergency retraining
     - Model failure: graceful degradation to rule-based system
5. MLOps CI/CD:
   - ML code CI/CD:
     - Git repository: model code, feature engineering, training pipelines
     - Unit tests: feature computation tests, model input/output validation
     - Integration tests: end-to-end pipeline test on sample data
     - Model tests: performance regression tests (new model must beat baseline)
   - Deployment automation:
     - Canary deployment: 5% traffic → 20% → 50% → 100% (2-hour intervals)
     - Automated rollback: if error rate increases >10% during canary, auto-rollback
     - Blue-green deployment for model infrastructure updates
   - Governance:
     - Model card: document model purpose, limitations, fairness evaluation
     - Bias testing: verify crisis detection doesn't systematically miss specific demographics/languages
     - Explainability: SHAP values for feature importance, attention visualization for BERT

Include MLflow configuration, SageMaker pipeline code, Ray Serve deployment manifests, and monitoring dashboard designs.
```

---

### Prompt 5: Big Data Technologies Ecosystem

```
You are a DAMA-DMBOK2 big data technology specialist. Implement the complete big data technology ecosystem for SocialStream Analytics.

Context:
- SocialStream Real-Time Feed Dataset: architecture designed, now implementing the full technology stack
- Stack: Kafka (streaming), Flink (processing), Delta Lake/S3 (storage), OpenSearch (search), ClickHouse (analytics), Ray (ML), Kubernetes (orchestration)
- Team: 8 data engineers need operational runbooks, monitoring, and cost management for the ecosystem
- Scale: 60TB/day ingestion, 500M events/day processing, 2,000 concurrent client queries

Deliverables:
1. Kafka ecosystem implementation:
   - Kafka cluster: MSK (Managed Streaming for Kafka) on AWS
     - 15 brokers across 3 AZs, m5.4xlarge instances
     - Configuration: 500 topics, 10,000 partitions total, replication factor 3
     - Throughput: 1M messages/second sustained, 5M/second burst
   - Kafka Connect: managed connectors for social platform APIs
   - Schema Registry: Avro schemas for all event types, compatibility enforcement
   - Kafka Streams: lightweight processing for simple transformations
   - KSQL: SQL-based stream processing for ad-hoc analysis
   - Monitoring: Cruise Control for rebalancing, Kafka metrics → CloudWatch → alerts
2. Apache Flink at scale:
   - Flink on Kubernetes (native):
     - JobManager: high availability (2 standby), automatic failover
     - TaskManagers: auto-scaling 20-200 based on Kafka consumer lag
     - State backend: RocksDB with incremental checkpointing to S3
     - Resource management: fine-grained slot sharing, memory management
   - Production job management:
     - 15 Flink jobs (one per platform) + 5 aggregation jobs + 3 detection jobs
     - Savepoint management: scheduled savepoints for upgrades and debugging
     - Exactly-once semantics: Kafka transactions + 2PC sinks
     - Backpressure handling: monitoring and auto-scaling policies
   - Operational runbooks:
     - Job restart procedures, checkpoint recovery, state migration
     - Scaling procedures, topic partition increase, consumer group management
     - Incident response: late events, processing lag, sink failures
3. Storage ecosystem:
   - S3 + Delta Lake:
     - Bucket strategy: one bucket per tier (bronze, silver, gold), lifecycle policies
     - Delta Lake: ACID transactions, time travel, schema evolution
     - Partitioning: date/hour for bronze, date/client for silver, date/metric for gold
     - Optimization: Z-ORDER on frequently queried columns, auto-compaction
     - Cost: S3 Intelligent-Tiering for automatic cost optimization
   - OpenSearch:
     - Cluster: 20 data nodes (r5.2xlarge), 3 master nodes, 2 coordinating nodes
     - Index management: daily indices, ISM policies for hot→warm→cold→delete
     - Ingestion: Flink → OpenSearch sink with backpressure-aware batching
     - Performance: <500ms search latency at 10K queries/second
   - ClickHouse:
     - Cluster: 6 nodes (ReplicatedMergeTree), 3 shards × 2 replicas
     - Table design: metrics tables with Aggregating/SummingMergeTree engines
     - Materialized views: pre-aggregated dashboards for instant queries
     - Performance: <1 second for dashboard queries, 100K inserts/second
4. ML infrastructure (Ray):
   - Ray cluster on EKS:
     - Head node: r5.2xlarge (Ray GCS, dashboard)
     - GPU workers: g4dn.xlarge (NLP inference), auto-scaling 2-20
     - CPU workers: c5.2xlarge (feature-based inference), auto-scaling 4-40
   - Ray Serve configuration:
     - Deployment graphs: multi-model ensemble as deployment graph
     - Auto-scaling: QPS-based scaling with warm-up
     - Health checks: model liveness probes, readiness probes
     - A/B testing: traffic splitting between model versions
   - Integration: Flink → gRPC → Ray Serve → results back to Flink
5. Operations and cost management:
   - Kubernetes cluster management:
     - EKS cluster: 100+ nodes across 3 AZs
     - Node groups: general (m5), memory (r5), GPU (g4dn), compute (c5)
     - Auto-scaling: Karpenter for intelligent node provisioning
     - Cost optimization: spot instances for Flink workers (70% savings), reserved for databases
   - Monitoring stack:
     - Metrics: Prometheus + Thanos (long-term) + Grafana
     - Logging: Fluent Bit → OpenSearch (centralized logs)
     - Tracing: OpenTelemetry → Jaeger (distributed tracing)
     - Alerting: Grafana alerts → PagerDuty → Slack
   - Cost management:
     - Monthly cost target: <$2M (50% reduction from $4M)
     - Cost allocation: per-client cost attribution using Kubernetes labels
     - Spot instance management: interruption handling, capacity planning
     - Reserved capacity: 1-year reserved instances for baseline load
     - Usage optimization: identify and eliminate underutilized resources

Include Terraform IaC, Kubernetes manifests, operational runbooks, monitoring dashboards, and cost optimization reports.
```
