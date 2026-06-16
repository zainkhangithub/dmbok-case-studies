# Master Data Management
## Chapter 10: Reference and Master Data — DAMA-DMBOK2

### Case Study: OmniRetail Customer-Product Master Dataset
**Dataset:** OmniRetail Customer-Product Master Dataset (customer golden records, product master, supplier master, store/location master across a $30B retailer with 50M customers and 2M SKUs)
**Industry:** Retail
**Scenario:** OmniRetail is a $30B omnichannel retailer operating 2,500 stores, an e-commerce platform, and a marketplace. Their customer data is fragmented across POS, e-commerce, loyalty, mobile app, and call center systems — resulting in 80M records representing only 50M unique customers. Product data spans 2M SKUs from 15,000 suppliers with inconsistent categorization, duplicate items, and conflicting pricing. A failed personalization campaign that sent infant product promotions to pet owners exposed the urgency of MDM.

---

### Prompt 1: MDM Strategy and Roadmap

```
You are a DAMA-DMBOK2 master data management strategist for retail. Develop a comprehensive MDM strategy and roadmap for OmniRetail.

Context:
- OmniRetail Customer-Product Master Dataset: 50M customers, 2M SKUs, 15,000 suppliers, 2,500 stores
- Current state: 80M customer records across 7 systems with no golden record, 2M product SKUs with 12% estimated duplicates, supplier data in 4 separate procurement systems
- Business drivers: omnichannel personalization (failed campaign cost $2M in brand damage), inventory optimization (15% overstock due to duplicate SKUs), supplier consolidation (estimated $50M savings)
- Technology: SAP ERP, Salesforce CRM, Shopify e-commerce, Oracle POS, custom loyalty platform
- Budget: $25M over 3 years for MDM program

Deliverables:
1. MDM vision and business case:
   - MDM vision statement aligned with omnichannel retail strategy
   - Business case with ROI analysis:
     - Customer MDM: $15M annual value (personalization uplift, reduced marketing waste)
     - Product MDM: $20M annual value (inventory optimization, duplicate elimination)
     - Supplier MDM: $50M annual value (procurement consolidation, contract optimization)
   - Total 3-year NPV and payback period
   - Risk-adjusted business case with sensitivity analysis
   - Executive sponsorship and stakeholder alignment plan
2. MDM domain prioritization:
   - Domain assessment: customer, product, supplier, location, asset
   - Prioritization criteria: business impact, data quality, complexity, dependencies
   - Recommended sequence: Customer (Year 1) → Product (Year 1-2) → Supplier (Year 2-3)
   - Quick win identification for each domain
   - Cross-domain synergies and dependencies
3. MDM architecture strategy:
   - Architecture pattern selection per domain with rationale:
     - Customer: consolidation style (golden record hub)
     - Product: coexistence style (bidirectional sync with PIM)
     - Supplier: registry style (virtual master with links to source systems)
   - Technology platform evaluation criteria
   - Build vs. buy analysis for each domain
   - Cloud vs. on-premises deployment decision
4. MDM governance strategy:
   - MDM governance organization (data domain owners, stewards, custodians)
   - Decision rights framework for master data
   - Data quality standards for each master data domain
   - Change management approach for MDM adoption
   - Vendor and partner data governance
5. Implementation roadmap:
   - Phase 1 (Months 1-6): Foundation — platform selection, governance setup, customer MDM pilot
   - Phase 2 (Months 7-12): Customer MDM — golden record, 360-degree view, channel integration
   - Phase 3 (Months 13-18): Product MDM — PIM integration, category harmonization, SKU rationalization
   - Phase 4 (Months 19-24): Supplier MDM — vendor portal, procurement integration, compliance
   - Phase 5 (Months 25-36): Optimization — AI/ML matching, real-time sync, advanced analytics
   - Resource plan, budget allocation, and milestone gates

Include strategy documents, roadmap Gantt charts, business case models, and governance charter.
```

---

### Prompt 2: MDM Hub Implementation

```
You are a DAMA-DMBOK2 MDM implementation architect for retail. Design and implement the MDM hub for OmniRetail.

Context:
- OmniRetail Customer-Product Master Dataset: MDM strategy approved, now implementing the hub
- Platform selected: Informatica MDM (cloud deployment on AWS)
- Scope: customer golden record (Phase 1), product master (Phase 2)
- Source systems: SAP ERP, Salesforce CRM, Shopify e-commerce, Oracle POS, loyalty platform, mobile app, call center CRM
- Data volumes: 80M customer records to consolidate, expected 50M golden records, 2M product SKUs

Deliverables:
1. MDM hub architecture design:
   - Informatica MDM deployment architecture on AWS
   - Hub data model: base objects, cross-references, relationships, hierarchies
   - Integration architecture: source system connectors, batch and real-time interfaces
   - Data flow design: ingestion → staging → matching → merging → mastering → distribution
   - High availability and disaster recovery design
   - Performance architecture: expected throughput, latency requirements, scaling plan
2. Data model for master entities:
   - Customer master model:
     - Party (individual, organization, household)
     - Contact points (address, email, phone, social)
     - Identifiers (loyalty ID, e-commerce ID, POS ID, government IDs)
     - Preferences (channel, communication, privacy)
     - Relationships (household, employer, account)
   - Product master model:
     - Product (item, variant, bundle, kit)
     - Classification (category hierarchy, attributes, facets)
     - Pricing (list price, promotional, channel-specific)
     - Supplier relationships (primary, secondary, drop-ship)
     - Digital assets (images, descriptions, specifications)
3. Integration design:
   - Source-to-hub mappings for each of 7 source systems
   - Survivorship rules: which source wins for each attribute
   - Conflict resolution policies (most recent, most trusted, most complete)
   - Real-time integration for POS and e-commerce (event-driven)
   - Batch integration for ERP and legacy systems (nightly)
   - Hub-to-consuming system distribution design
4. Matching and merge configuration:
   - Match rules for customer entity (name, address, email, phone, loyalty ID)
   - Match threshold tuning (precision vs. recall targets)
   - Auto-merge rules for high-confidence matches
   - Manual review queue for borderline matches
   - Merge/unmerge procedures and audit trail
5. Testing and deployment:
   - Data migration testing strategy (80M records)
   - Match quality testing with known duplicates
   - Integration testing across all 7 source systems
   - Performance testing (batch load, real-time throughput)
   - User acceptance testing with business stewards
   - Phased deployment plan with rollback procedures

Include architecture diagrams, data models, integration specifications, and test plans.
```

---

### Prompt 3: Customer Golden Record Design

```
You are a DAMA-DMBOK2 MDM specialist focused on customer master data for retail. Design the customer golden record for OmniRetail.

Context:
- OmniRetail Customer-Product Master Dataset: 80M records across 7 systems representing 50M unique customers
- Customer touchpoints: in-store POS (35M records), e-commerce (20M accounts), loyalty program (15M members), mobile app (8M users), call center (12M records), social commerce (3M)
- Quality issues: 60% duplicate rate, 25% of addresses outdated, 15% of emails invalid, name standardization issues (Robert/Bob/Rob), household linkage missing
- Business need: unified customer 360 for personalization, marketing attribution, and lifetime value calculation

Deliverables:
1. Golden record data model:
   - Core customer entity attributes (150+ attributes across demographics, preferences, identifiers)
   - Address standardization model (USPS CASS certification, international address formats)
   - Communication preference model (channel, frequency, opt-in/opt-out, consent management)
   - Customer identifier cross-reference (mapping all system-specific IDs to golden ID)
   - Household and relationship model (family members, shared addresses, joint accounts)
   - Customer lifecycle status model (prospect, active, dormant, churned, winback)
2. Survivorship rules engine:
   - Attribute-level survivorship matrix:
     - Name: loyalty system (highest trust) → CRM → e-commerce → POS
     - Address: most recently validated → USPS-corrected → most recent entry
     - Email: most recently active (click/open) → most recently validated
     - Phone: most recently contacted → mobile preference → most recent entry
     - Date of birth: loyalty enrollment (verified) → CRM → any source
   - Conflict resolution for contradictory data
   - Confidence scoring for golden record attributes
   - Override rules for steward-validated data
3. Matching strategy:
   - Deterministic matching rules:
     - Exact match on loyalty ID, email, or phone
     - Exact match on name + address + DOB
   - Probabilistic matching rules:
     - Fuzzy name matching (Jaro-Winkler, Soundex, nickname tables)
     - Address similarity (apartment/suite normalization, ZIP+4 matching)
     - Household inference (same address, same last name)
   - Match scoring: 0-100 scale with auto-merge (>85), review (60-85), no-match (<60)
   - Cross-channel identity resolution (anonymous browsing → known customer)
4. Data quality rules for golden records:
   - Mandatory field validation (name, at least one contact point)
   - Address validation and geocoding (USPS CASS, international standards)
   - Email deliverability validation (syntax, domain, mailbox)
   - Phone number validation (format, carrier lookup, line type)
   - Age/DOB reasonableness checks
   - Deceased suppression and privacy compliance
5. Customer 360 view design:
   - Golden record API specification for consuming applications
   - Customer 360 dashboard layout (demographics, transactions, interactions, preferences)
   - Real-time profile enrichment from behavioral data
   - Privacy-compliant view (CCPA/GDPR attribute-level consent enforcement)
   - Customer segment integration (marketing segments derived from golden record)

Include data models, survivorship matrices, match rule specifications, and API designs.
```

---

### Prompt 4: Product Master Data Harmonization

```
You are a DAMA-DMBOK2 product data management specialist for retail. Design the product master data harmonization strategy for OmniRetail.

Context:
- OmniRetail Customer-Product Master Dataset: 2M SKUs from 15,000 suppliers across 50 product categories
- Product data sources: SAP Material Master (1.2M items), PIM system (800K items), e-commerce catalog (600K items), marketplace listings (400K items), supplier catalogs (raw feeds)
- Quality issues: 12% duplicate SKUs, inconsistent categorization (same item in 3 different categories), 30% of products missing required attributes, no standard product taxonomy
- Business impact: $15M annual overstock from duplicate SKUs, 20% of online searches return irrelevant results, 40% of supplier onboarding time spent on data cleansing

Deliverables:
1. Product taxonomy and classification:
   - Enterprise product taxonomy design (GS1 GPC-aligned):
     - Segment → Family → Class → Brick → Variant (5-level hierarchy)
     - 50 top-level categories with full decomposition
   - Attribute template per category (required, optional, conditional attributes)
   - Product type definitions (finished good, raw material, service, digital, bundle)
   - Cross-category attribute standardization (size, color, material, brand)
   - Taxonomy governance: change request process, periodic review
2. Product data model:
   - Core product entity (GTIN, internal SKU, UPC, description, brand, manufacturer)
   - Product variant model (size, color, style → parent-child relationships)
   - Product hierarchy (category, subcategory, class, product group)
   - Product relationship model (substitute, complement, accessory, replacement)
   - Digital content model (images, descriptions, specifications, videos)
   - Channel-specific attributes (e-commerce-only fields, POS-only fields)
3. SKU rationalization:
   - Duplicate detection strategy for 2M SKUs
   - Match rules: GTIN/UPC exact match, brand + description fuzzy match, image similarity
   - Duplicate merge rules: which source record becomes the survivor
   - Dormant SKU identification (no sales in 12 months) and retirement process
   - New SKU creation governance to prevent future duplicates
   - Expected outcome: 2M → 1.76M active SKUs (12% reduction)
4. Supplier data onboarding:
   - Supplier product data submission standards (GS1 GDSN alignment)
   - Automated validation rules for supplier submissions
   - Enrichment workflows: AI-assisted categorization, attribute extraction from descriptions
   - Supplier scorecard for data quality compliance
   - Self-service supplier portal for product data maintenance
5. Product data distribution:
   - E-commerce feed generation (structured data for search, SEO attributes)
   - POS system product data sync
   - Marketing and advertising product feeds (Google Shopping, social commerce)
   - Warehouse management system product data
   - Analytics-ready product dimension tables
   - Real-time product data API for omnichannel applications

Include taxonomy designs, data models, matching specifications, and integration architectures.
```

---

### Prompt 5: MDM Governance and Stewardship

```
You are a DAMA-DMBOK2 MDM governance specialist for retail. Design the MDM governance and stewardship program for OmniRetail.

Context:
- OmniRetail Customer-Product Master Dataset: MDM hub implemented for customer and product domains
- Organization: 2,500 stores, 8 business units (grocery, apparel, electronics, home, beauty, sporting, marketplace, services)
- Stakeholders: CMO (customer data), CPO (product data), VP Supply Chain (supplier data), CIO (technology), Legal/Privacy (compliance)
- Challenge: business units historically owned their own data with no cross-functional governance
- MDM platform: Informatica MDM with 50M customer golden records and 1.76M product masters

Deliverables:
1. MDM governance organization:
   - MDM executive council:
     - Composition: CDO (chair), CMO, CPO, VP Supply Chain, CIO, General Counsel
     - Charter: strategic direction, policy approval, dispute resolution, budget
     - Meeting cadence: quarterly strategic reviews, monthly operational briefings
   - Data domain councils:
     - Customer data council (marketing, sales, service, loyalty, privacy)
     - Product data council (merchandising, supply chain, e-commerce, stores)
     - Supplier data council (procurement, quality, compliance, finance)
   - Data stewardship network:
     - Domain data stewards (8 business units × 3 domains = 24 stewards)
     - Steward responsibilities: quality monitoring, issue resolution, policy enforcement
     - Steward tools and dashboards
     - Steward community of practice
2. Master data policies:
   - Golden record creation policy:
     - Authorized sources for new master records
     - Minimum data quality thresholds for record creation
     - Approval workflows by record type
   - Data modification policy:
     - Attribute-level change authority matrix
     - Bulk change approval process
     - Automated vs. manual change routing
   - Data retirement policy:
     - Criteria for record deactivation (customer: no activity in 3 years, product: no sales in 12 months)
     - Archival procedures and reactivation process
     - Regulatory retention compliance (CCPA, tax records)
3. Stewardship workflows:
   - Match review workflow:
     - Daily match review queue (60-85 confidence score records)
     - Steward decision: merge, link, reject, escalate
     - Decision audit trail and quality feedback loop
     - Target: <24 hours for match review decisions
   - Data quality issue workflow:
     - Issue detection → classification → assignment → resolution → verification
     - Severity levels and escalation paths
     - Root cause documentation and systemic fix requests
   - Master record change request workflow:
     - Self-service changes (address update, preference change)
     - Steward-approved changes (merge, split, reclassification)
     - Governance-approved changes (policy exceptions, bulk updates)
4. Data quality management for master data:
   - Quality rules by domain:
     - Customer: completeness (90%+), accuracy (95%+), uniqueness (99%+)
     - Product: completeness (95%+), categorization accuracy (98%+), image coverage (85%+)
   - Quality scorecards: entity-level, domain-level, enterprise-level
   - Quality trend monitoring and alerting
   - Quarterly quality audits with steward certification
   - Quality improvement plans for underperforming domains
5. MDM program measurement:
   - Operational metrics:
     - Golden record count and growth rate
     - Match rate and auto-merge rate
     - Steward productivity (decisions per day, queue aging)
     - System integration uptime and latency
   - Business value metrics:
     - Marketing campaign effectiveness (before/after MDM)
     - Inventory reduction from SKU rationalization
     - Supplier consolidation savings
     - Customer satisfaction improvement
   - Governance health metrics:
     - Policy compliance rate
     - Steward engagement and training completion
     - Issue resolution time
     - Data quality trend across dimensions

Include governance charter, RACI matrices, workflow diagrams, scorecard templates, and ROI tracking dashboards.
```
