# Data Matching and Linking
## Chapter 10: Reference and Master Data — DAMA-DMBOK2

### Case Study: PatientLink Cross-Hospital Records Dataset
**Dataset:** PatientLink Cross-Hospital Records Dataset (patient demographics, medical records, insurance IDs across a health information network connecting 200 hospitals with 50M patient records)
**Industry:** Healthcare / Health Information Network
**Scenario:** PatientLink operates a regional health information network (HIN) connecting 200 hospitals, 5,000 clinics, and 50 insurance payers. With 50M patient records across participating facilities and no universal patient identifier, the network faces critical patient matching challenges — an estimated 8% duplicate rate within facilities and 15% cross-facility matching failure rate. A recent medication error caused by a failed cross-hospital match (patient received contraindicated drugs prescribed at two different hospitals) has made patient matching a patient safety priority.

---

### Prompt 1: Matching Algorithm Design

```
You are a DAMA-DMBOK2 entity resolution specialist for healthcare. Design a comprehensive matching algorithm for PatientLink's health information network.

Context:
- PatientLink Cross-Hospital Records Dataset: 50M patient records across 200 hospitals and 5,000 clinics
- No universal patient identifier — matching relies on demographics (name, DOB, SSN partial, address, phone, email)
- Data quality varies dramatically: large academic hospitals have 95% complete demographics, rural clinics have 60%
- Critical matching challenges: common names (50,000 patients named "Maria Garcia"), name changes (marriage, legal), transient populations, newborns with minimal identifiers
- Regulatory constraints: HIPAA limits data sharing for matching purposes, state-specific patient consent requirements
- Patient safety requirement: false positive (wrong match) is more dangerous than false negative (missed match)

Deliverables:
1. Matching algorithm architecture:
   - Multi-pass matching strategy:
     - Pass 1: Deterministic — exact match on SSN/MRN cross-reference, insurance ID
     - Pass 2: Deterministic — exact match on name + DOB + gender
     - Pass 3: Probabilistic — weighted scoring on demographic attributes
     - Pass 4: Referential — address/phone/email linkage
     - Pass 5: Relationship — household/family member inference
   - Blocking strategy to reduce comparison space:
     - Soundex + DOB blocking, ZIP + DOB blocking, phone blocking
     - Expected comparison reduction: 50M × 50M → manageable candidate pairs
   - Algorithm selection rationale (Fellegi-Sunter vs. ML-based vs. hybrid)
2. Attribute comparison functions:
   - Name matching:
     - First name: Jaro-Winkler similarity + nickname table (Robert↔Bob, William↔Bill)
     - Last name: Jaro-Winkler + phonetic encoding (Soundex, NYSIIS, Metaphone)
     - Name transposition detection (first/last swapped)
     - Hyphenated and multi-part name handling
     - Cultural name pattern handling (Hispanic dual surnames, Asian name order)
   - Date of birth:
     - Exact match, transposition detection (MM/DD vs. DD/MM), partial match (year + month)
     - Estimated DOB handling for newborns and elderly patients
   - Address matching:
     - USPS standardization, apartment/suite normalization
     - Address history comparison (previous addresses)
   - Phone/email:
     - Format normalization, carrier change detection
     - Shared phone detection (household, facility phones)
3. Scoring and threshold design:
   - Attribute weight calculation using m-probabilities and u-probabilities
   - Agreement/disagreement weight matrix for each attribute pair
   - Composite score calculation methodology
   - Threshold setting: match (>0.85), possible match (0.60-0.85), non-match (<0.60)
   - Threshold calibration using labeled training data
   - Threshold adjustment for different use cases (treatment vs. billing vs. research)
4. Special population handling:
   - Newborn matching (mother-baby linkage, minimal demographics)
   - Trauma/John Doe patients (unknown demographics)
   - Transgender patients (name and gender changes)
   - Homeless/transient patients (no stable address)
   - Elderly patients (common name + DOB combinations, institutional addresses)
   - Twins (same DOB, same address, similar names)
5. Algorithm performance requirements:
   - Accuracy targets: precision >99.5% (patient safety), recall >95% (care coordination)
   - Throughput: process 100,000 match requests per hour
   - Latency: real-time matching <200ms for point-of-care lookups
   - Batch matching: nightly full cross-match of new/changed records
   - Scalability: linear performance to 100M records

Include algorithm specifications, comparison function details, scoring formulas, and performance benchmarks.
```

---

### Prompt 2: Probabilistic Matching Implementation

```
You are a DAMA-DMBOK2 probabilistic matching engineer for healthcare. Implement the probabilistic matching system for PatientLink.

Context:
- PatientLink Cross-Hospital Records Dataset: matching algorithm designed, now implementing the probabilistic matching engine
- Technology platform: Apache Spark for batch matching, custom Java service for real-time matching, PostgreSQL for match results
- Training data: 100,000 manually reviewed match pairs (labeled true matches and non-matches) from 5 pilot hospitals
- Production requirements: nightly batch matching of 200,000 new/changed records, real-time matching at 500 requests/second
- Compliance: all matching operations must be auditable, PHI access logging required

Deliverables:
1. Probabilistic model training:
   - Fellegi-Sunter model parameter estimation:
     - m-probability calculation for each attribute (P(agree|true match))
     - u-probability calculation for each attribute (P(agree|non-match))
     - Weight calculation: log2(m/u) for agreement, log2((1-m)/(1-u)) for disagreement
   - Training data preparation and validation
   - Model validation using held-out test set (precision, recall, F1)
   - Cross-validation across hospital pairs to ensure generalizability
   - Model retraining schedule and drift detection
2. Matching engine implementation:
   - Blocking implementation:
     - Multi-key blocking (Soundex-DOB, ZIP-DOB, phone-last4)
     - Canopy clustering for fuzzy blocking
     - Block size monitoring and optimization
   - Comparison engine:
     - Parallel attribute comparison across candidate pairs
     - String similarity computation (Jaro-Winkler, edit distance, phonetic)
     - Null handling strategy (missing values → partial weight)
   - Score aggregation:
     - Weighted sum of attribute-level agreement/disagreement weights
     - Score normalization to 0-100 scale
     - Threshold application for match/possible/non-match classification
3. Real-time matching service:
   - API design for point-of-care matching:
     - Input: patient demographics from registration
     - Output: ranked candidate matches with confidence scores
     - Response time: <200ms for top-10 candidates
   - Caching strategy for frequently matched patients
   - Index optimization for real-time lookups
   - Failover and degraded mode operation
   - Concurrent request handling (500 req/sec target)
4. Batch matching pipeline:
   - Spark-based nightly matching job:
     - New record ingestion from 200 hospitals
     - Incremental matching (new records vs. existing master)
     - Full re-match scheduling (quarterly)
   - Match result persistence and history
   - Match cluster management (groups of records representing same patient)
   - Performance optimization: partitioning, caching, broadcast variables
5. Match result management:
   - Match result data model:
     - Match pair (record A, record B, score, classification, timestamp)
     - Match cluster (group ID, member records, master record selection)
     - Match decision audit trail (auto-matched, reviewed, overridden)
   - Match result APIs for consuming systems
   - Match statistics and monitoring dashboards
   - Match quality trending and alert thresholds

Include implementation code samples, API specifications, Spark job configurations, and monitoring dashboards.
```

---

### Prompt 3: Entity Resolution at Scale

```
You are a DAMA-DMBOK2 entity resolution architect for healthcare. Design and implement entity resolution at scale for PatientLink's 50M patient records.

Context:
- PatientLink Cross-Hospital Records Dataset: probabilistic matching engine built, now need to resolve entities across the full 50M record corpus
- Challenge: 50M records → theoretical 1.25 × 10^15 pairwise comparisons without blocking
- Current match results: 5M match pairs identified, forming approximately 45M unique patient entities from 50M records
- Entity resolution complexity: transitive closure (A matches B, B matches C → A, B, C are same entity), but some chains are false (A≈B and B≈C but A≠C)
- Performance requirement: nightly incremental resolution of 200K new/changed records within 4-hour batch window

Deliverables:
1. Entity resolution strategy:
   - Graph-based entity resolution approach:
     - Match pairs as edges, records as nodes in a match graph
     - Connected component detection for entity cluster identification
     - Edge weight thresholds for cluster splitting (break weak links)
   - Transitive closure management:
     - Chain-breaking rules for long transitive chains (>5 hops)
     - Cluster coherence scoring (all members must have minimum pairwise similarity)
     - Split detection for over-merged clusters
   - Master record selection within each entity cluster:
     - Survivorship rules for attribute-level best value selection
     - Source reliability ranking (academic hospital > rural clinic for data quality)
     - Recency-weighted attribute selection
2. Scalable resolution architecture:
   - Graph processing framework:
     - Apache Spark GraphX for large-scale graph operations
     - Incremental graph updates for nightly processing
     - Graph partitioning strategy for distributed processing
   - Resolution pipeline:
     - Step 1: Ingest new match pairs from matching engine
     - Step 2: Update match graph with new edges
     - Step 3: Recompute connected components (incremental)
     - Step 4: Apply cluster quality rules (split oversized/incoherent clusters)
     - Step 5: Select/update master records
     - Step 6: Publish resolved entities to consuming systems
   - Performance optimization: 200K records resolved within 4-hour window
3. Entity lifecycle management:
   - Entity creation: new patient with no matches → new entity
   - Entity merge: two entities discovered to be same person → merge with audit trail
   - Entity split: incorrectly merged entity → split with record reassignment
   - Entity update: new information improves existing entity
   - Entity deactivation: deceased, test records, duplicate cleanup
   - Full entity history and provenance tracking
4. Cross-facility identity management:
   - Enterprise Master Patient Index (EMPI) design
   - Cross-reference table: facility MRN → EMPI ID mapping
   - Real-time EMPI lookup for patient registration
   - EMPI assignment for new patients (create vs. link decision)
   - EMPI merge notification to all participating facilities
   - EMPI statistics: entities per facility, cross-facility link rates
5. Quality assurance for entity resolution:
   - Resolution quality metrics:
     - Cluster purity: % of clusters containing only true-match records
     - Cluster completeness: % of true matches found and clustered together
     - Over-merge rate: % of clusters incorrectly combining different patients
     - Under-merge rate: % of same-patient records in different clusters
   - Quality monitoring: daily quality sampling and scoring
   - Periodic quality audits with clinical review
   - Resolution model tuning based on quality feedback
   - Benchmarking against known truth datasets

Include architecture diagrams, graph processing code, EMPI design specifications, and quality metrics dashboards.
```

---

### Prompt 4: Match Review and Stewardship Workflow

```
You are a DAMA-DMBOK2 data stewardship specialist for healthcare. Design the match review and stewardship workflow for PatientLink.

Context:
- PatientLink Cross-Hospital Records Dataset: matching engine produces ~2,000 possible matches daily (score 0.60-0.85) requiring human review
- Stewardship team: 15 data stewards across 5 regional offices, each handling patient matching review
- Review requirements: HIPAA-compliant access to minimum necessary PHI for matching decisions, clinical context for complex matches
- Patient safety: incorrect merge (false positive) can lead to medication errors; missed match (false negative) can lead to duplicate testing and missed allergy alerts
- Current backlog: 12,000 unreviewed possible matches, growing by 500 net per week

Deliverables:
1. Stewardship workflow design:
   - Review queue management:
     - Priority scoring: clinical risk (medications, allergies) > financial (billing) > administrative
     - Queue assignment: round-robin with specialty routing (pediatric matches to pediatric-trained stewards)
     - Workload balancing across 15 stewards
     - Aging alerts: escalation at 24h, 48h, 72h for unreviewed matches
   - Review interface design:
     - Side-by-side record comparison with highlighted differences
     - Match score breakdown by attribute
     - Historical context: previous reviews for same records
     - Clinical context: relevant clinical data for safety-critical decisions
   - Decision options: confirm match, reject match, defer (request additional information), escalate (complex case)
2. Decision support tools:
   - Automated evidence gathering:
     - Insurance ID cross-reference
     - Historical encounter overlap analysis
     - Address timeline visualization
     - Phone/email sharing analysis
   - Risk scoring for match decisions:
     - High-risk flags: different gender, >2 year DOB difference, active allergies/medications
     - Low-risk indicators: same insurance, overlapping encounters, shared household
   - Similar case lookup: show steward outcomes of similar past matches
   - Decision confidence scoring based on available evidence
3. Quality assurance for steward decisions:
   - Inter-rater reliability testing:
     - Monthly blind review of 100 cases by multiple stewards
     - Agreement rate tracking and calibration training
   - Decision audit sampling:
     - 5% random audit of steward decisions by senior reviewer
     - 100% audit of high-risk decisions (active medications, pediatric)
   - Feedback loop: clinical incident reports linked back to match decisions
   - Steward performance metrics:
     - Accuracy rate (audit-verified decisions)
     - Throughput (decisions per hour)
     - Consistency (agreement with peer stewards)
     - Queue aging (time to decision)
4. Backlog reduction strategy:
   - Machine learning-assisted triage:
     - Train ML model on historical steward decisions (100K+ reviewed pairs)
     - Auto-resolve high-confidence cases (model confidence >95%)
     - Route medium-confidence to steward review
     - Flag low-confidence for senior review
   - Threshold optimization: adjust match/non-match thresholds to reduce possible-match zone
   - Batch review tools for common patterns (same address, same insurance)
   - Temporary staffing plan to clear 12,000 backlog in 60 days
5. HIPAA compliance for stewardship:
   - Minimum necessary PHI access for matching decisions
   - Role-based access: stewards see demographics only, clinical context on-demand with justification
   - Access audit logging for all PHI views during matching review
   - Break-the-glass procedure for accessing full clinical record
   - Regular HIPAA training and compliance certification for stewards
   - De-identification of match review data for quality analysis and training

Include workflow diagrams, UI mockups, decision trees, and compliance checklists.
```

---

### Prompt 5: Matching Quality Measurement

```
You are a DAMA-DMBOK2 matching quality analyst for healthcare. Design a comprehensive matching quality measurement program for PatientLink.

Context:
- PatientLink Cross-Hospital Records Dataset: matching system operational for 6 months, processing 200K records nightly
- Current metrics: 92% auto-match rate, 4% possible-match rate, 4% non-match rate; but no validated accuracy metrics
- Regulatory interest: ONC (Office of the National Coordinator) requiring patient matching accuracy reporting for health information exchanges
- Clinical incidents: 3 medication errors and 12 duplicate test orders traced to matching failures in last 6 months
- Need: comprehensive quality measurement framework to validate matching performance and guide improvement

Deliverables:
1. Matching quality framework:
   - Quality dimensions for patient matching:
     - Precision (positive predictive value): % of declared matches that are true matches
     - Recall (sensitivity): % of true matches that are correctly identified
     - F1 score: harmonic mean of precision and recall
     - False positive rate: % of non-matches incorrectly declared as matches
     - False negative rate: % of true matches incorrectly declared as non-matches
   - Quality targets by use case:
     - Clinical care coordination: precision >99.5%, recall >95%
     - Billing/claims: precision >98%, recall >90%
     - Research/analytics: precision >95%, recall >85%
   - Quality measurement methodology (gold standard creation, sampling, statistical significance)
2. Gold standard dataset creation:
   - Manual review methodology:
     - Random stratified sampling from match results (matched, possible, non-matched)
     - Dual-review process (two independent reviewers + adjudication)
     - Sample size calculation for statistical confidence (±1% margin, 95% confidence)
   - Gold standard composition:
     - 5,000 true match pairs (confirmed by clinical review)
     - 5,000 true non-match pairs (confirmed different patients)
     - 2,000 edge cases (difficult decisions with clinical context)
   - Gold standard maintenance: quarterly refresh with new samples
   - Gold standard bias analysis and mitigation
3. Continuous quality monitoring:
   - Daily matching quality indicators:
     - Match rate trends (sudden changes indicate data or algorithm issues)
     - Score distribution analysis (shifts in score histogram)
     - Blocking effectiveness (candidate pair generation vs. true match coverage)
     - Attribute comparison result patterns
   - Weekly quality reports:
     - Steward decision analysis (confirm rate, reject rate, escalation rate)
     - False positive detection from clinical incident reports
     - False negative detection from duplicate detection in clinical systems
   - Monthly quality assessment:
     - Gold standard re-evaluation (precision, recall on fresh sample)
     - Quality by hospital (which facilities have matching challenges)
     - Quality by demographic (are certain populations under-served by matching)
4. Root cause analysis for matching failures:
   - False positive analysis:
     - Common false positive patterns (twins, common name + DOB combinations)
     - System-specific data quality issues causing false matches
     - Algorithm weaknesses exposed by specific demographics
   - False negative analysis:
     - Data quality root causes (missing SSN, outdated address, name changes)
     - Algorithm gaps (cultural name patterns, homeless populations)
     - Blocking failures (true matches not appearing as candidates)
   - Remediation recommendations for each root cause
   - Expected quality improvement from remediation actions
5. Quality improvement program:
   - Algorithm tuning cycle:
     - Quarterly weight recalibration using updated gold standard
     - Threshold optimization based on precision/recall targets
     - New comparison function evaluation
   - Data quality improvement:
     - Hospital-specific data quality improvement plans
     - Registration process improvements to capture better demographics
     - Data standardization initiatives at source
   - Matching technology evolution:
     - ML model evaluation for matching (gradient boosting, neural networks)
     - Active learning integration (steward decisions improve model)
     - External data enrichment evaluation (credit bureau, voter rolls)
   - Industry benchmarking:
     - Comparison with published matching accuracy benchmarks
     - Participation in ONC patient matching challenge
     - Peer health information exchange quality comparison

Include quality dashboards, gold standard methodology, root cause analysis templates, and improvement roadmaps.
```
