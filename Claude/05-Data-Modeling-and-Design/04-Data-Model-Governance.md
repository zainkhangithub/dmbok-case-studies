# Data Model Governance
## Chapter 5: Data Modeling and Design — DAMA-DMBOK2

### Case Study: TechCorp Product Catalog Dataset
**Dataset:** TechCorp Product Catalog Dataset (product specifications, pricing tiers, component hierarchies, compatibility matrices, customer configurations, SKU mappings, regional variants across a technology company with 50,000 products and 200 product lines)
**Industry:** Technology / Manufacturing
**Scenario:** TechCorp manufactures enterprise technology products with 50,000 SKUs across 200 product lines. Product data models are managed by individual product teams with no enterprise governance, leading to 15 different product data models across divisions, incompatible product hierarchies, and $45M annually in order configuration errors. Enterprise model governance is needed to standardize product data representation while allowing product-line flexibility.

---

### Prompt 1: Establish Model Governance Program

```
You are a DAMA-DMBOK2 data model governance expert. Establish a comprehensive model governance program for TechCorp.

Context:
- TechCorp Product Catalog Dataset: 50,000 SKUs, 200 product lines, 15 incompatible product data models
- $45M/year in order errors from model inconsistencies (wrong configurations, incompatible components, pricing mismatches)
- 8 development teams creating models independently with different tools and standards
- No enterprise data model exists; each ERP instance (SAP, Oracle) has its own product model

Deliverables:
1. Model governance framework:
   - Governance scope: conceptual, logical, and physical models across all systems
   - Governance objectives: consistency, reusability, quality, agility
   - Governance principles aligned with DAMA-DMBOK2
   - Model lifecycle stages: plan, design, review, approve, implement, maintain, retire
   - Governance roles: Model Governance Board, Enterprise Data Modeler, Domain Modelers, Model Reviewers
2. Modeling standards:
   - Naming conventions: entities, attributes, relationships, constraints
   - Modeling methodology: which notation (IE, UML, IDEF1X), which normal form targets
   - Tool standards: approved modeling tools (ERwin, PowerDesigner, dbt)
   - Documentation standards: what must be documented for every model
   - Pattern library: reusable modeling patterns for common product data scenarios
3. Enterprise reference model:
   - Core product entities that must be consistent across all divisions:
     - Product, Product Family, Product Line, Component, Configuration Rule, Price List
   - Standard attributes and domains for core entities
   - Extension mechanism for division-specific attributes
   - Reference model as "contract" between divisions
4. Model review and approval process:
   - Review triggers: new model, model change, model migration
   - Review criteria: standards compliance, reference model alignment, quality checks
   - Review levels: self-review, peer review, governance board review
   - Approval workflow with SLAs
   - Exception and waiver process
5. Model repository management:
   - Central model repository design
   - Model versioning and change tracking
   - Model search and reuse capabilities
   - Model lineage (conceptual → logical → physical traceability)

Include governance charter, standards documents, and review checklists.
```

---

### Prompt 2: Manage Model Versioning and Change Control

```
You are a model change management specialist. Design model versioning and change control processes for TechCorp.

Context:
- TechCorp Product Catalog Dataset: models change frequently due to new products, acquisitions, and system upgrades
- Average 50 model change requests per month across all product lines
- No version control for models; changes are made directly with no history
- Model changes often break downstream systems (ETL pipelines, reports, APIs)

Deliverables:
1. Model versioning strategy:
   - Version numbering scheme: major.minor.patch with clear criteria for each
   - Major version: structural changes (new entities, relationship changes, breaking changes)
   - Minor version: additive changes (new attributes, new optional relationships)
   - Patch version: corrections (name fixes, definition updates, constraint adjustments)
   - Branching strategy for parallel model development
2. Model change request process:
   - Change request template: requestor, justification, proposed changes, impact assessment
   - Impact analysis methodology:
     - Upstream impact: source systems affected
     - Downstream impact: consuming systems, reports, APIs affected
     - Cross-domain impact: related models in other domains
     - Data migration impact: existing data compatibility
   - Change classification: emergency, standard, planned
   - Approval workflow by classification and impact level
3. Model change implementation:
   - Pre-implementation checklist
   - Model update procedures in modeling tool
   - Physical schema migration generation
   - Downstream notification and coordination
   - Implementation validation
   - Rollback procedures for failed changes
4. Model deprecation and retirement:
   - Deprecation announcement process and timeline
   - Migration guidance for consumers of deprecated models
   - Sunset period with dual-model support
   - Retirement validation (no remaining consumers)
   - Archive requirements for retired models
5. Change analytics:
   - Change volume and trend tracking
   - Change success/failure rate
   - Change lead time (request to deployment)
   - Change-related incidents tracking
   - Model stability metrics by domain

Include change request templates, impact analysis worksheets, and version control workflow diagrams.
```

---

### Prompt 3: Enforce Modeling Standards Across Teams

```
You are a data modeling standards enforcement specialist. Design standards enforcement for TechCorp's distributed modeling teams.

Context:
- TechCorp Product Catalog Dataset: 8 modeling teams across divisions, each with different habits
- Current compliance with naming conventions: ~30% (measured by audit)
- Teams resist standards as "slowing them down"
- Need automated enforcement where possible, cultural change where not

Deliverables:
1. Automated standards enforcement:
   - Modeling tool configurations:
     - Naming convention templates and validation rules
     - Required metadata fields enforcement
     - Data type domain restrictions
     - Relationship naming and cardinality validation
   - CI/CD pipeline model validation:
     - Pre-commit hooks for DDL standards checking
     - Automated model review in pull requests
     - Model quality gates in deployment pipeline
     - Standards compliance scoring in build reports
2. Standards compliance monitoring:
   - Automated scanning of all production models for standards compliance
   - Compliance dashboard by team, domain, and standard category
   - Trend tracking: compliance improvement over time
   - Non-compliance hotspot identification
3. Standards adoption strategy:
   - Phase 1: Education and awareness (training, documentation, examples)
   - Phase 2: Tooling support (make standards the easy path)
   - Phase 3: Soft enforcement (compliance reporting, team comparisons)
   - Phase 4: Hard enforcement (quality gates block non-compliant deployments)
   - Phase 5: Culture (standards as team identity, pride in compliance)
4. Standards exception management:
   - Exception request process
   - Valid exception categories (performance optimization, legacy system constraints, vendor requirements)
   - Exception documentation requirements
   - Exception review and expiration
5. Standards evolution:
   - Feedback collection from modeling teams
   - Quarterly standards review and update
   - New pattern addition process
   - Standards retirement process
   - Industry standards alignment review

Include automated validation configurations, compliance dashboard designs, and training curricula.
```

---

### Prompt 4: Build Model Reuse and Pattern Library

```
You are a data modeling patterns specialist. Build a comprehensive model reuse and pattern library for TechCorp.

Context:
- TechCorp Product Catalog Dataset: common data patterns repeated across 200 product lines but modeled differently each time
- Common patterns: product hierarchy, pricing rules, configuration constraints, customer-product relationships
- Reuse would reduce modeling time by estimated 40% and improve consistency

Deliverables:
1. Pattern library design:
   - Pattern categories:
     - Product patterns (hierarchy, classification, variant, bundle)
     - Pricing patterns (tiered, volume, contract, promotional)
     - Configuration patterns (compatibility, constraint, option, dependency)
     - Party patterns (customer, partner, supplier, contact)
     - Document patterns (specification, manual, certification)
   - For each pattern:
     - Pattern name and description
     - Problem statement (when to use this pattern)
     - Solution (entity-relationship design with attributes)
     - Variations (common customizations)
     - Implementation notes (physical design considerations)
     - Examples from TechCorp domains
2. Enterprise reusable components:
   - Standard entity templates (pre-built entities ready for instantiation):
     - Address (postal, email, phone — polymorphic)
     - Note/Comment (attachable to any entity)
     - Audit Trail (standard change tracking)
     - Attachment/Document (file management)
     - Status History (state machine tracking)
   - Standard data types and domains:
     - Money (amount + currency)
     - Quantity (value + unit of measure)
     - Date Range (start + end with temporal semantics)
     - Code/Reference (standardized lookup pattern)
3. Pattern application guide:
   - Decision tree: which pattern fits my scenario?
   - Pattern composition: combining patterns for complex scenarios
   - Pattern customization guidelines (what can be changed, what must be preserved)
   - Anti-patterns: common modeling mistakes to avoid
4. Pattern governance:
   - Pattern submission process (propose a new pattern)
   - Pattern review and approval
   - Pattern versioning and evolution
   - Pattern usage tracking (which teams use which patterns)
   - Pattern effectiveness measurement
5. Pattern distribution:
   - Modeling tool integration (patterns available in tool palette)
   - Pattern documentation portal
   - Pattern training workshops
   - Pattern community of practice

Include complete pattern specifications with diagrams, usage examples, and implementation guides.
```

---

### Prompt 5: Measure Model Quality and Governance Effectiveness

```
You are a data model quality measurement expert. Design metrics and measurement for TechCorp's model governance program.

Context:
- TechCorp Product Catalog Dataset: governance program operational for 1 year
- Need to demonstrate value of governance investment ($2M/year)
- Target: reduce $45M order configuration errors by improving model consistency
- Must show both governance process metrics and model quality outcomes

Deliverables:
1. Model quality metrics:
   - Structural quality:
     - Normalization compliance score
     - Naming convention compliance rate
     - Documentation completeness (% of entities/attributes with definitions)
     - Referential integrity completeness
     - Pattern usage rate (% of models using standard patterns)
   - Semantic quality:
     - Business term alignment (model terms match business glossary)
     - Cross-model consistency (same entity modeled consistently across divisions)
     - Reference model compliance (% alignment with enterprise reference model)
   - Operational quality:
     - Model change success rate
     - Schema migration failure rate
     - Model-related incident count
     - Downstream impact from model changes
2. Governance process metrics:
   - Review turnaround time (request to decision)
   - Review throughput (reviews completed per month)
   - Approval rate (first-time approval vs. rework)
   - Exception/waiver rate
   - Standards compliance trend
   - Model reuse rate (pattern library adoption)
3. Business impact metrics:
   - Order configuration error reduction ($45M baseline)
   - Cross-system data consistency improvement
   - Model development time reduction (reuse impact)
   - Data integration cost reduction (consistent models = easier integration)
4. Model governance maturity assessment:
   - Maturity model for data modeling practice:
     - Level 1: Ad Hoc (no standards, individual modeler discretion)
     - Level 2: Managed (standards exist, partial compliance)
     - Level 3: Defined (standards enforced, consistent process)
     - Level 4: Measured (metrics-driven improvement)
     - Level 5: Optimized (automated governance, continuous improvement)
   - Current state assessment
   - Target state and roadmap
5. Reporting and communication:
   - Monthly model quality dashboard
   - Quarterly governance effectiveness report
   - Annual model governance program review
   - Model governance ROI calculation

Include metric specifications, dashboard designs, and maturity assessment questionnaires.
```
