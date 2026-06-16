# MDM Architecture
## Chapter 10: Reference and Master Data — DAMA-DMBOK2

### Case Study: AutoParts Supplier Network Dataset
**Dataset:** AutoParts Supplier Network Dataset (supplier profiles, part catalogs, quality certifications, contract terms across an automotive parts distributor with 15,000 suppliers and 5M part numbers)
**Industry:** Automotive Distribution
**Scenario:** AutoParts Global is a $10B automotive parts distributor sourcing from 15,000 suppliers across 40 countries and distributing 5M unique part numbers to 50,000 repair shops and OEM dealerships. Their master data is fractured across 6 regional ERP systems, a global procurement platform, and 12 e-commerce storefronts. A single alternator part has 23 different part numbers across systems, pricing discrepancies of up to 40%, and conflicting fitment data causing a 15% return rate and $200M in annual warranty claims.

---

### Prompt 1: MDM Architecture Pattern Selection

```
You are a DAMA-DMBOK2 MDM architect for automotive distribution. Select and design the appropriate MDM architecture pattern for AutoParts Global.

Context:
- AutoParts Supplier Network Dataset: 15,000 suppliers, 5M part numbers, 50,000 customers across 6 regional ERPs
- Architecture patterns under consideration: registry, consolidation, coexistence, centralized, hybrid
- System landscape: SAP (NA, EU), Oracle EBS (APAC), Infor (LATAM, MEA, India), Salesforce CRM, Ariba procurement, 12 Magento e-commerce stores
- Business requirements: real-time part search across all systems, unified supplier view, consistent pricing, accurate fitment data
- Constraints: regional ERPs cannot be replaced (5-year contracts), business units resist ceding data ownership, 24/7 operations cannot tolerate downtime

Deliverables:
1. Architecture pattern analysis:
   - Registry style assessment:
     - Virtual master: indices and cross-references without physical data consolidation
     - Pros: minimal disruption, respects regional data ownership, fast implementation
     - Cons: no single version of truth, data quality remains distributed, limited golden record
     - Fit for AutoParts: suitable for supplier domain (regional ownership)
   - Consolidation style assessment:
     - Physical hub with merged golden records, read-only distribution
     - Pros: true golden record, centralized quality, single source of truth
     - Cons: one-way flow limits regional agility, complex initial data migration
     - Fit for AutoParts: suitable for product/part domain (need canonical part master)
   - Coexistence style assessment:
     - Bidirectional sync between hub and source systems
     - Pros: golden record with regional editing capability, harmonized yet distributed
     - Cons: complex synchronization, conflict resolution, highest implementation cost
     - Fit for AutoParts: potential for customer domain (regional sales + global accounts)
   - Pattern selection recommendation with decision rationale
2. Hybrid architecture design:
   - Domain-specific pattern assignment:
     - Product/Part master: consolidation (golden part record in hub)
     - Supplier master: registry with enrichment (federated with central cross-reference)
     - Customer master: coexistence (bidirectional sync for global accounts)
     - Location/warehouse master: centralized (single source for logistics)
   - Cross-domain integration architecture
   - Hub-and-spoke topology with regional nodes
   - Data flow patterns for each domain
3. Technology architecture requirements:
   - MDM platform capabilities required:
     - Multi-domain support (product, supplier, customer, location)
     - Hierarchical data management (product → category → fitment → vehicle)
     - Workflow engine for stewardship
     - Match and merge engine with configurable rules
     - API-first architecture for integration
   - Integration requirements:
     - Real-time: event-driven integration with e-commerce (product availability, pricing)
     - Near-real-time: supplier updates, customer changes
     - Batch: ERP synchronization, bulk data loads
   - Non-functional requirements: 99.9% availability, <500ms API response, global deployment
4. Data sovereignty and regional considerations:
   - EU data residency requirements (GDPR) for customer and supplier data
   - Regional data ownership model aligned with business unit autonomy
   - Cross-border data transfer mechanisms
   - Language and locale support (part descriptions in 12 languages)
   - Regional regulatory compliance (customs data, tax classification)
5. Architecture evaluation criteria:
   - Total cost of ownership comparison across patterns (5-year TCO)
   - Implementation timeline comparison
   - Risk assessment for each pattern
   - Change management complexity
   - Scalability to future acquisitions and new regions
   - Architecture decision record with final recommendation

Include architecture diagrams, decision matrices, TCO models, and implementation timelines.
```

---

### Prompt 2: Registry vs Consolidation vs Coexistence Evaluation

```
You are a DAMA-DMBOK2 MDM strategist for automotive distribution. Conduct a detailed evaluation of MDM implementation styles for AutoParts Global.

Context:
- AutoParts Supplier Network Dataset: hybrid pattern recommended, now need detailed evaluation for the part/product domain specifically
- Part data challenge: same alternator has 23 part numbers, OEM cross-references, aftermarket equivalents, and superseded parts
- Part data sources: manufacturer catalogs (TecDoc, ACES/PIES), OEM parts databases, internal catalogs per region
- Critical use case: a mechanic searches for "2019 Toyota Camry alternator" and needs to see all compatible parts with correct pricing from one unified catalog
- Data volume: 5M part numbers, 200M fitment records (part-to-vehicle compatibility), 50M cross-references

Deliverables:
1. Registry style deep evaluation for parts:
   - Architecture: federated search index across 6 regional part catalogs
   - Implementation approach:
     - Deploy search index (Elasticsearch) across all part catalogs
     - Build cross-reference table linking equivalent parts across systems
     - API layer providing unified search results from distributed sources
   - Advantages:
     - Fastest implementation (6-9 months)
     - No data migration required
     - Regional systems continue as-is
   - Disadvantages:
     - No golden part record — conflicting descriptions, specs persist
     - Fitment accuracy depends on individual system quality
     - Price harmonization requires real-time reconciliation
     - Cross-reference quality is only as good as the mapping effort
   - Cost estimate and timeline
2. Consolidation style deep evaluation for parts:
   - Architecture: central part master hub with golden records distributed to all systems
   - Implementation approach:
     - Build canonical part data model
     - Migrate and merge 5M parts into golden records (estimated 4.2M unique)
     - Distribute golden part data to all 6 ERPs and 12 e-commerce stores
     - Source systems consume part master (read-only for mastered attributes)
   - Advantages:
     - True golden part record with definitive fitment and pricing
     - Eliminates the 23-part-number-for-one-alternator problem
     - Centralized quality management
   - Disadvantages:
     - 18-24 month implementation
     - Complex data migration and mapping
     - Requires regional teams to adopt centralized part data
     - Change management challenge
   - Cost estimate and timeline
3. Coexistence style deep evaluation for parts:
   - Architecture: central hub with bidirectional sync to regional ERPs
   - Implementation approach:
     - Hub maintains golden record, regions can extend with local attributes
     - Bidirectional sync: hub pushes mastered attributes, regions push local enrichment
     - Conflict resolution rules for bidirectional updates
   - Advantages:
     - Golden record with regional flexibility
     - Regions can add local parts and attributes
     - Progressive adoption possible
   - Disadvantages:
     - Highest complexity (bidirectional sync, conflict resolution)
     - Most expensive implementation
     - Risk of data drift if sync fails
   - Cost estimate and timeline
4. Proof of concept design:
   - POC scope: 100,000 parts from top 3 product categories across 2 regions
   - Success criteria: part search accuracy >95%, price consistency >98%, fitment accuracy >99%
   - POC timeline: 12 weeks
   - POC evaluation methodology
   - Go/no-go criteria for full implementation
5. Recommendation and migration strategy:
   - Recommended approach with detailed rationale
   - Phased migration plan:
     - Phase 1: critical safety parts (brake pads, filters) — highest fitment accuracy requirement
     - Phase 2: high-volume parts (oil, batteries, belts) — highest revenue impact
     - Phase 3: full catalog (all 5M parts) — complete coverage
   - Risk mitigation for each phase
   - Change management and training plan
   - Success metrics and measurement plan

Include comparison matrices, architecture diagrams, POC plans, and migration strategies.
```

---

### Prompt 3: MDM Platform Implementation

```
You are a DAMA-DMBOK2 MDM platform engineer for automotive distribution. Implement the MDM platform for AutoParts Global.

Context:
- AutoParts Supplier Network Dataset: consolidation pattern selected for product/parts domain
- Platform selected: Informatica MDM (Multi-Domain) on Azure cloud
- Implementation scope: product/parts master (Phase 1), supplier master (Phase 2)
- Data migration: 5M part numbers from 6 ERPs, 15,000 supplier records from 4 procurement systems
- Integration: SAP (2 instances), Oracle EBS, Infor (3 instances), Ariba, Salesforce, 12 Magento stores

Deliverables:
1. Platform deployment architecture:
   - Azure infrastructure design:
     - MDM application servers (Azure VMs or AKS containers)
     - Database tier (Azure SQL Managed Instance for MDM repository)
     - Integration tier (Azure Integration Services, API Management)
     - Search tier (Elasticsearch for product search)
   - Environment strategy: development, QA, staging, production
   - Network architecture: hub-and-spoke with regional connectivity
   - Security architecture: Azure AD integration, data encryption, network segmentation
   - Disaster recovery: geo-redundant deployment, RPO <1 hour, RTO <4 hours
2. Part master data model implementation:
   - Base object: Part
     - Part ID (golden), OEM part number, aftermarket part numbers, UPC/GTIN
     - Description (multi-language), category, subcategory
     - Specifications (dimensions, weight, material, electrical specs)
     - Status (active, superseded, discontinued, recalled)
   - Relationship objects:
     - Part-to-vehicle fitment (year, make, model, engine, trim)
     - Part cross-references (OEM ↔ aftermarket ↔ private label)
     - Part supersession chain (old → new replacement)
     - Part-to-supplier (sourcing, cost, lead time)
   - Hierarchy: category → subcategory → product line → part group → part
   - Industry standard alignment: ACES (fitment) and PIES (product attributes) standards
3. Data migration execution:
   - Source system profiling and mapping:
     - SAP material master → MDM part model mapping
     - Oracle item master → MDM part model mapping
     - Infor item master → MDM part model mapping
     - Cross-reference file consolidation
   - Match and merge strategy:
     - Match on OEM part number (deterministic)
     - Match on cross-reference (transitive matching)
     - Match on description + category + specifications (probabilistic)
     - Expected result: 5M parts → 4.2M golden records
   - Migration waves: category by category, 500K parts per wave
   - Validation checkpoints per wave
4. Workflow and stewardship implementation:
   - New part introduction workflow:
     - Supplier submits part data → automated validation → quality score → auto-approve or route to steward
   - Part update workflow:
     - Fitment change → impact analysis → approval → propagation
   - Part discontinuation workflow:
     - Identify replacement → update cross-references → notify channels → deactivate
   - Steward dashboard: work queues, quality metrics, exception management
   - Role-based access: category managers, regional stewards, supplier data entry
5. Go-live and stabilization:
   - Cutover plan: phased go-live by region
   - Parallel run: MDM and legacy systems running simultaneously for 90 days
   - Data validation: automated reconciliation between MDM and source systems
   - User training: 200 users across 6 regions
   - Hypercare support: 24/7 for first 30 days, then standard SLA
   - Performance monitoring and optimization

Include deployment diagrams, data model schemas, migration scripts, and cutover plans.
```

---

### Prompt 4: MDM Integration with ERP/CRM

```
You are a DAMA-DMBOK2 integration architect for MDM systems. Design the MDM integration with ERP and CRM systems for AutoParts Global.

Context:
- AutoParts Supplier Network Dataset: MDM platform deployed on Azure, now integrating with 6 ERPs, 1 CRM, 1 procurement system, 12 e-commerce stores
- Integration challenge: each ERP has different data models, APIs, and update frequencies
- SAP (NA, EU): IDoc/RFC interfaces, SAP PI/PO middleware
- Oracle EBS (APAC): Oracle Integration Cloud, REST APIs
- Infor (LATAM, MEA, India): ION messaging, BOD interfaces
- Salesforce CRM: REST/Bulk API, Change Data Capture
- Critical requirement: part master changes must propagate to all systems within 4 hours, price changes within 1 hour

Deliverables:
1. Integration architecture design:
   - Integration topology: hub-and-spoke with MDM as hub
   - Integration middleware: Azure Integration Services (Logic Apps, Service Bus, API Management)
   - Message routing: content-based routing for domain-specific integration flows
   - Error handling: dead letter queues, retry policies, manual intervention workflows
   - Monitoring: end-to-end integration monitoring with alerting
   - Architecture diagram showing all systems and integration flows
2. ERP integration patterns:
   - SAP integration:
     - Outbound from MDM: IDoc MATMAS (material master) via SAP PI/PO
     - Inbound to MDM: RFC calls for material change notifications
     - Mapping: MDM part model → SAP material master fields
     - Delta detection and incremental sync
   - Oracle EBS integration:
     - Outbound: REST API calls to Oracle Item Master
     - Inbound: Oracle Integration Cloud webhooks for item changes
     - Mapping: MDM part model → Oracle item attributes
   - Infor integration:
     - Outbound: ION BOD (ItemMaster) messages via Infor ION
     - Inbound: ION event notifications for item updates
     - Mapping: MDM part model → Infor item structure
   - Conflict resolution for bidirectional flows
3. CRM and e-commerce integration:
   - Salesforce integration:
     - Product catalog sync: MDM → Salesforce Product2 and PricebookEntry
     - Customer account sync: Salesforce → MDM (for customer master)
     - Real-time sync via Salesforce Change Data Capture + Azure Service Bus
   - Magento e-commerce integration:
     - Product catalog API: MDM → Magento REST API (12 storefronts)
     - Fitment data sync: MDM → Magento custom product attributes
     - Pricing sync: MDM → Magento with regional pricing rules
     - Image and digital asset sync via CDN
   - Real-time inventory visibility across all channels
4. Data transformation and mapping:
   - Canonical data model: MDM-native model as integration standard
   - Transformation rules per target system:
     - Unit of measure conversion (metric ↔ imperial)
     - Currency conversion (pricing in local currency)
     - Language translation (descriptions in regional language)
     - Category mapping (MDM taxonomy → ERP-specific categories)
   - Mapping version control and change management
   - Data validation at transformation boundaries
5. Integration testing and operations:
   - Integration test strategy:
     - Unit tests per integration point
     - End-to-end tests: MDM → middleware → target system → validation
     - Volume tests: 100K part updates propagated to all systems
     - Failover tests: middleware outage, target system outage
   - Operational procedures:
     - Integration monitoring dashboard
     - Error investigation and resolution runbook
     - Replay and reprocessing procedures
     - SLA monitoring: 4-hour propagation compliance tracking
   - Integration DevOps: CI/CD for integration artifacts, environment management

Include integration architecture diagrams, mapping specifications, API contracts, and operational runbooks.
```

---

### Prompt 5: MDM Scalability and Performance

```
You are a DAMA-DMBOK2 MDM performance engineer for automotive distribution. Design the scalability and performance strategy for AutoParts Global's MDM platform.

Context:
- AutoParts Supplier Network Dataset: MDM platform operational with 4.2M golden part records, 15,000 suppliers, 500K customers
- Performance issues: batch matching of 50K new parts takes 8 hours (target: 2 hours), real-time part search averages 1.2 seconds (target: 200ms), monthly full cross-reference rebuild takes 3 days
- Growth projections: 2 acquisitions per year adding ~1M parts and 3,000 suppliers each, expected 10M parts within 3 years
- Usage patterns: 500 concurrent users, 2M API calls/day, peak during business hours (8AM-6PM across 6 time zones = 20 hours of peak)
- Infrastructure: Azure cloud, Informatica MDM, Azure SQL, Elasticsearch

Deliverables:
1. Performance assessment and benchmarking:
   - Current performance profiling:
     - Batch matching: CPU-bound bottleneck in comparison functions
     - Real-time search: database query latency + network hops
     - Cross-reference rebuild: full table scan on 200M fitment records
     - API throughput: connection pool exhaustion at 300 concurrent requests
   - Performance baselines for all critical operations
   - Bottleneck identification and root cause analysis
   - Industry benchmark comparison for MDM platforms of similar scale
   - Performance targets by operation type
2. Database optimization:
   - Azure SQL optimization:
     - Index strategy: covering indexes for search patterns, columnstore for analytics
     - Partitioning: part records by category, fitment by vehicle year
     - Query optimization: execution plan analysis for top 20 queries
     - Statistics maintenance and parameter sniffing mitigation
   - Elasticsearch optimization:
     - Index design: part search index with denormalized fitment data
     - Shard strategy: size-based sharding with routing by category
     - Query optimization: bool queries with filters, aggregation caching
     - Warm/cold tier for historical part data
   - Caching strategy:
     - Redis cache for hot part lookups (top 100K searched parts)
     - API response caching with TTL by data volatility
     - Application-level caching for reference data (categories, attributes)
3. Batch processing optimization:
   - Matching engine optimization:
     - Parallel processing: partition input into category-based chunks
     - Blocking optimization: reduce candidate pairs by 80%
     - Comparison function optimization: precomputed phonetic codes, vectorized string comparison
     - Target: 50K parts matched in 2 hours (4x improvement)
   - Cross-reference rebuild optimization:
     - Incremental rebuild: only reprocess changed records
     - Graph-based transitive closure with delta processing
     - Materialized views for pre-computed cross-references
     - Target: incremental rebuild in 4 hours, full rebuild in 24 hours
   - ETL pipeline optimization:
     - Parallel extraction from multiple source systems
     - Streaming transformations instead of batch staging
     - Checkpoint and restart capability for long-running jobs
4. API and real-time performance:
   - API gateway optimization:
     - Request routing and load balancing
     - Rate limiting per client and endpoint
     - Response compression and pagination
     - Connection pooling and keep-alive optimization
   - Part search API optimization:
     - Query decomposition: fitment filter → part search → price lookup
     - Async parallel execution of independent sub-queries
     - Result caching with cache invalidation on part updates
     - Target: P95 response time <200ms
   - Event-driven architecture for real-time updates:
     - Change data capture from MDM hub
     - Event streaming (Azure Event Hubs) for real-time propagation
     - Consumer-side event processing with idempotency
5. Scalability planning:
   - Horizontal scaling strategy:
     - Application tier: auto-scaling groups based on CPU/memory
     - Database tier: read replicas for search, write scaling via sharding
     - Search tier: Elasticsearch cluster scaling (add nodes as index grows)
   - Growth capacity planning:
     - 10M parts by Year 3: storage, compute, and network projections
     - 5M API calls/day by Year 3: throughput requirements
     - 1,000 concurrent users by Year 3: session management
   - Cost optimization:
     - Reserved instances for baseline, spot/burst for peaks
     - Storage tiering (hot/warm/cold for part data by activity)
     - Right-sizing compute resources based on utilization
   - Performance testing framework:
     - Load testing tools and scripts (JMeter, Gatling)
     - Performance regression testing in CI/CD pipeline
     - Chaos engineering for resilience testing

Include performance test results, optimization recommendations, capacity plans, and architecture evolution diagrams.
```
