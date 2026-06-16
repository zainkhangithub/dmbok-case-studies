# Logical Data Models
## Chapter 5: Data Modeling and Design — DAMA-DMBOK2

### Case Study: EduPlatform Online Learning Dataset
**Dataset:** EduPlatform Online Learning Dataset (student profiles, course catalogs, learning modules, assessment results, discussion forums, instructor evaluations, learning path progressions, certificates across an online education platform with 5 million learners and 50,000 courses)
**Industry:** EdTech / Online Education
**Scenario:** EduPlatform is an online education platform serving 5 million learners with 50,000 courses from 2,000 content partners. The platform is evolving from simple course delivery to adaptive learning, skills-based credentialing, and enterprise training solutions. A comprehensive logical data model is needed to normalize the complex relationships between learners, content, assessments, credentials, and learning paths while supporting analytics for personalized recommendations.

---

### Prompt 1: Design Normalized Logical Data Model

```
You are a DAMA-DMBOK2 data modeling expert. Design a comprehensive normalized logical data model for EduPlatform.

Context:
- EduPlatform Online Learning Dataset: 5 million learners, 50,000 courses, 2,000 content partners
- Current model is denormalized application database causing update anomalies and data inconsistency
- Must support: course delivery, adaptive learning, skill tracking, enterprise training, content marketplace
- Target: Third Normal Form (3NF) with appropriate exceptions for known access patterns

Deliverables:
1. Logical data model (3NF) covering all subject areas:
   a) Learner Domain:
      - Learner, Learner Profile, Learner Preference, Learner Skill, Learner Goal
      - Enterprise Learner (employer, department, role, training requirements)
      - Learner Authentication, Learner Session
   b) Content Domain:
      - Course, Module, Lesson, Content Asset (video, document, quiz, interactive)
      - Content Version, Content Localization (multi-language)
      - Content Partner, Content License, Content Pricing
   c) Learning Activity Domain:
      - Enrollment, Module Progress, Lesson Completion, Time Spent
      - Assessment, Assessment Question, Assessment Response, Score
      - Discussion Post, Peer Review, Collaboration Activity
   d) Credential Domain:
      - Certificate, Badge, Micro-credential, Skill Certification
      - Learning Path, Learning Path Step, Skill Requirement
      - Credential Verification, Credential Sharing
   e) Instructor Domain:
      - Instructor, Instructor Qualification, Course Assignment
      - Office Hours, Grading Assignment, Feedback
   f) Analytics Domain:
      - Learning Event (xAPI-aligned), Engagement Metric, Completion Metric
      - Recommendation, A/B Test Assignment, Experiment Result
2. Normalization documentation:
   - For each entity: functional dependencies identified
   - 1NF: repeating groups eliminated (document what was denormalized)
   - 2NF: partial dependencies removed
   - 3NF: transitive dependencies removed
   - Exceptions to 3NF with justification (performance-critical tables)
3. Key design decisions:
   - Surrogate keys vs. natural keys strategy
   - Handling of temporal data (course versions, price changes, skill evolution)
   - Polymorphism handling (different content types, assessment types)
   - Multi-tenancy design (enterprise customers with isolated data)
4. Referential integrity rules:
   - Foreign key relationships with cascade/restrict rules
   - Mandatory vs. optional relationships
   - Self-referencing relationships (prerequisites, content hierarchy)
   - Cross-domain relationships with business rules
5. Data type specifications:
   - Standard data types for common attributes
   - Domain-specific types (duration, score, percentage, URL)
   - Enumeration/lookup values definition
   - Null handling policies by attribute

Include complete entity-relationship diagrams with attributes, keys, and relationships.
```

---

### Prompt 2: Model Complex Business Rules

```
You are a logical data modeling specialist. Model complex business rules within EduPlatform's logical data model.

Context:
- EduPlatform Online Learning Dataset: business logic is currently embedded in application code, making it inconsistent and hard to maintain
- Complex rules: prerequisite chains, adaptive learning paths, grading policies, refund eligibility, credential requirements
- Need to represent business rules within the data model for consistency enforcement

Deliverables:
1. Prerequisite and dependency modeling:
   - Course prerequisite chains (A requires B, B requires C)
   - Co-requisite courses (must be taken together)
   - Circular dependency detection and prevention
   - Skill-based prerequisites (not course-based but skill-level-based)
   - Model representation: prerequisite relationship entities with type and enforcement level
2. Adaptive learning path modeling:
   - Learning path as a directed acyclic graph
   - Branching rules based on assessment performance
   - Personalized path modifications based on prior knowledge
   - Path completion tracking (percentage, milestones)
   - Model: Learning Path Node, Path Branch, Branch Condition, Path Progress
3. Assessment and grading model:
   - Multiple grading policies (percentage, letter grade, pass/fail, competency-based)
   - Weighted scoring across multiple assessments
   - Grade calculation rules as data (not just code)
   - Academic integrity: proctoring, time limits, attempt limits as model constraints
   - Model: Grading Policy, Assessment Weight, Grade Scale, Grade Threshold
4. Credential and skill modeling:
   - Skill taxonomy (hierarchical, multi-dimensional)
   - Skill level definitions (beginner, intermediate, advanced, expert)
   - Credential requirements as data (must complete X courses, score Y on assessment, etc.)
   - Credential expiration and renewal rules
   - Skill-to-course mapping (which courses contribute to which skills)
   - Model: Skill Taxonomy, Skill Level, Credential Requirement, Requirement Rule
5. Business rule enforcement strategy:
   - Which rules are enforced in the data model (constraints, triggers)
   - Which rules are enforced in application logic (complex calculations)
   - Which rules are informational only (soft constraints)
   - Rule metadata: rule ID, description, enforcement mechanism, owner, effective dates

Include detailed entity specifications with constraints, check clauses, and trigger logic.
```

---

### Prompt 3: Design for Analytical Workloads

```
You are a data model designer for analytics. Extend EduPlatform's logical model to support analytical and ML workloads.

Context:
- EduPlatform Online Learning Dataset: 5 million learners generating billions of learning events (xAPI)
- Analytics needs: learning analytics dashboards, recommendation engine, churn prediction, content effectiveness, A/B testing
- Need analytical model alongside operational model (not replacing it)

Deliverables:
1. Analytical data model design:
   - Learning event fact model (xAPI-aligned):
     - Fact: Learning Event (actor, verb, object, result, context, timestamp)
     - Dimensions: Learner, Course, Module, Time, Device, Location, Content Type
     - Measures: duration, score, completion_flag, engagement_score
   - Enrollment and completion fact model:
     - Fact: Enrollment Lifecycle (enrolled, started, progressed, completed, dropped)
     - Dimensions: Learner, Course, Time, Source (organic, recommended, enterprise), Payment
   - Assessment fact model:
     - Fact: Assessment Attempt (questions answered, score, time taken)
     - Dimensions: Assessment, Question, Learner, Time, Proctoring Method
   - Engagement fact model:
     - Fact: Daily Engagement (sessions, time spent, content consumed, interactions)
     - Dimensions: Learner, Date, Platform (web, mobile, API)
2. Feature store model for ML:
   - Learner features: engagement patterns, learning velocity, skill progression, social activity
   - Course features: difficulty, engagement rates, completion rates, rating trends
   - Interaction features: content preference, time-of-day patterns, device patterns
   - Feature computation specifications (aggregation windows, update frequency)
3. A/B testing data model:
   - Experiment definition: hypothesis, variants, allocation rules, success metrics
   - Variant assignment tracking
   - Metric collection aligned with experiment
   - Statistical significance tracking
4. Recommendation system data model:
   - User-item interaction matrix representation
   - Content similarity scores storage
   - Collaborative filtering data structures
   - Context-aware recommendation features
5. Operational-to-analytical data mapping:
   - Mapping from 3NF operational model to analytical model
   - Transformation rules for each analytical entity
   - Data freshness requirements by analytical use case
   - Privacy considerations for analytical data (anonymization, aggregation rules)

Include star schema diagrams, feature specifications, and transformation mapping documents.
```

---

### Prompt 4: Handle Model Complexity and Patterns

```
You are an advanced data modeling patterns specialist. Apply advanced modeling patterns to solve complex design challenges in EduPlatform's model.

Context:
- EduPlatform Online Learning Dataset: complex scenarios requiring advanced modeling techniques
- Challenges: multi-language content, versioned content, temporal pricing, hierarchical skills, polymorphic content types
- Need proven patterns that balance theoretical correctness with practical implementation

Deliverables:
1. Temporal data modeling patterns:
   - Slowly Changing Dimensions for learner data:
     - Type 1: overwrite (current email, phone)
     - Type 2: history tracking (name changes, employer changes)
     - Type 6: hybrid (current + history for skills and certifications)
   - Bi-temporal modeling for content pricing:
     - Transaction time (when price was recorded in system)
     - Valid time (when price was effective in reality)
     - Implementation pattern with date range columns
   - Event sourcing for learning activities:
     - Immutable event log
     - State derivation from events
     - Event replay capability
2. Hierarchy and taxonomy patterns:
   - Adjacency list for skill taxonomy (parent-child relationships)
   - Nested set model for fast hierarchical queries on course categories
   - Closure table for complex prerequisite chains
   - Comparison: when to use each pattern with performance trade-offs
3. Polymorphism patterns:
   - Content type polymorphism (video, document, quiz, interactive, live session):
     - Option A: Single table inheritance (one table, nullable columns)
     - Option B: Class table inheritance (base table + type tables)
     - Option C: Concrete table inheritance (separate tables per type)
     - Recommendation with justification for EduPlatform
   - Assessment type polymorphism (MCQ, essay, coding challenge, project):
     - Chosen pattern with implementation details
4. Multi-tenancy patterns:
   - Shared database, shared schema (row-level security with tenant_id)
   - Shared database, separate schema
   - Separate database per tenant
   - Recommendation for EduPlatform enterprise customers with justification
5. Localization pattern:
   - Multi-language content storage design
   - Translation management model
   - Locale-specific formatting rules
   - Fallback language chain

Include pattern diagrams, comparison matrices, and implementation specifications.
```

---

### Prompt 5: Review and Assure Model Quality

```
You are a data model quality assurance expert. Design and execute a model quality review for EduPlatform's logical data model.

Context:
- EduPlatform Online Learning Dataset: logical model completed, needs quality assurance before physical implementation
- Model contains 120+ entities, 300+ relationships, 2,000+ attributes
- Must validate: correctness, completeness, consistency, standards compliance, implementability

Deliverables:
1. Model quality review methodology:
   - Review dimensions:
     - Correctness: model accurately represents business requirements
     - Completeness: all required entities, attributes, relationships present
     - Consistency: no contradictions, naming follows conventions
     - Normalization: appropriate normal form achieved
     - Standards: compliance with organizational modeling standards
     - Implementability: model can be physically implemented efficiently
   - Review process: self-review checklist → peer review → formal review board
2. Automated quality checks:
   - Naming convention compliance check (entities, attributes, relationships)
   - Orphan entity detection (entities with no relationships)
   - Missing primary key detection
   - Circular relationship detection
   - Duplicate attribute detection across entities
   - Data type consistency check (same attribute type across entities)
   - Null handling policy compliance
3. Manual quality review:
   - Entity review checklist:
     - Has clear definition? Has appropriate primary key? All attributes belong to this entity?
     - No repeating groups? No partial dependencies? No transitive dependencies?
   - Relationship review checklist:
     - Has clear business meaning? Correct cardinality? Proper optionality?
     - Foreign key properly defined? Referential integrity rules specified?
   - Attribute review checklist:
     - Has clear definition? Correct data type? Appropriate constraints?
     - Default value specified? Null handling documented?
4. Stakeholder validation:
   - Business user validation sessions (can they find their data in the model?)
   - Developer validation sessions (can they implement this efficiently?)
   - DBA validation sessions (can they physically implement and tune this?)
   - Analytics team validation (can they derive required insights?)
5. Quality metrics and reporting:
   - Model quality scorecard (score by dimension)
   - Defect log with severity and resolution tracking
   - Quality trend analysis (improvement over review iterations)
   - Sign-off criteria for proceeding to physical design

Include quality checklists, defect tracking templates, and review board procedures.
```
