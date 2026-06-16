# Conceptual Data Models
## Chapter 5: Data Modeling and Design — DAMA-DMBOK2

### Case Study: HospitalNet Patient Care Dataset
**Dataset:** HospitalNet Patient Care Dataset (patient demographics, encounters, diagnoses, procedures, medications, care plans, provider schedules, bed management, billing across a 12-hospital health system treating 2 million patients annually)
**Industry:** Healthcare
**Scenario:** HospitalNet is a 12-hospital health system implementing a unified Electronic Health Record (EHR). Each hospital currently uses different clinical systems with incompatible data models. A conceptual data model is needed to establish a common understanding of patient care data across all stakeholders — clinicians, administrators, IT, and compliance — before any technical implementation begins.

---

### Prompt 1: Develop Enterprise Conceptual Data Model

```
You are a DAMA-DMBOK2 data modeling expert specializing in healthcare. Develop an enterprise conceptual data model for HospitalNet.

Context:
- HospitalNet Patient Care Dataset: 12 hospitals, 2 million patients/year, patient demographics through billing
- Stakeholders: Chief Medical Officer, Chief Nursing Officer, CIO, CFO, compliance, clinical informatics
- No common data language exists; "encounter" means different things to ED, inpatient, and outpatient
- Model must be understood by non-technical clinical leadership

Deliverables:
1. Enterprise conceptual data model:
   - Major subject areas identified and defined:
     - Patient (demographics, contacts, insurance, advance directives)
     - Provider (physicians, nurses, allied health, credentials, schedules)
     - Encounter (emergency, inpatient, outpatient, telehealth, home health)
     - Clinical (diagnoses, procedures, observations, medications, allergies, immunizations)
     - Order (lab orders, radiology orders, medication orders, referrals)
     - Result (lab results, imaging results, pathology results)
     - Care Plan (goals, interventions, assessments, care team)
     - Facility (hospitals, departments, units, beds, rooms, equipment)
     - Financial (charges, claims, payments, contracts, authorization)
     - Reference (code sets, terminologies, formularies, protocols)
   - Entity-relationship diagram (conceptual level — no attributes, just entities and relationships)
   - Relationship descriptions with cardinality and business rules
2. Subject area narratives:
   - For each subject area: business description, key concepts, stakeholder perspectives
   - Cross-reference to clinical workflows (admission, treatment, discharge, billing)
   - Data ownership mapping to organizational roles
3. Business glossary alignment:
   - Key term definitions agreed across all 12 hospitals
   - Disambiguation of terms with multiple meanings (encounter, visit, episode, case)
   - Terminology mapping to HL7 FHIR resources
   - Mapping to ICD-10, CPT, SNOMED-CT, LOINC, RxNorm
4. Conceptual model validation:
   - Walkthrough sessions design for each stakeholder group
   - Validation scenarios: trace a patient through the model from ED arrival to discharge to billing
   - Gap identification checklist
   - Sign-off process and governance
5. Model usage and governance:
   - How the conceptual model guides logical and physical design
   - Conceptual model change management process
   - Version control and evolution strategy
   - Relationship to HL7 FHIR information model

Include entity-relationship diagrams, subject area maps, and stakeholder validation scripts.
```

---

### Prompt 2: Facilitate Business-Driven Data Modeling

```
You are a business analysis and data modeling facilitator. Design and execute business-driven conceptual data modeling sessions for HospitalNet.

Context:
- HospitalNet Patient Care Dataset: need buy-in from clinical, financial, and operational leaders
- Previous IT-driven modeling efforts failed because clinicians couldn't relate to technical diagrams
- Must bridge the gap between clinical workflows and data structures
- 12 hospitals with different cultures and processes that need harmonization

Deliverables:
1. Facilitation methodology:
   - Workshop design for conceptual data modeling:
     - Workshop 1: Subject area identification (half-day with C-suite and department heads)
     - Workshop 2-5: Subject area deep dives (full-day each, domain experts)
     - Workshop 6: Cross-domain integration review (full-day, cross-functional)
     - Workshop 7: Validation and sign-off (half-day with governance board)
   - For each workshop: objectives, participants, agenda, activities, deliverables
   - Facilitation techniques for non-technical stakeholders (card sorting, scenario walkthroughs, sticky notes, whiteboarding)
2. Clinical workflow to data model mapping:
   a) Emergency Department workflow:
      - Patient arrives → triage → assessment → treatment → disposition
      - Data created/consumed at each step → entities and relationships
   b) Inpatient admission workflow:
      - Admission → care planning → daily rounds → procedures → discharge planning → discharge
      - Data entities required at each stage
   c) Surgical workflow:
      - Pre-op → scheduling → anesthesia → surgery → recovery → post-op
      - Surgical-specific data entities
   d) Medication management workflow:
      - Prescribing → pharmacy review → dispensing → administration → monitoring
      - Medication data lifecycle
3. Cross-hospital harmonization:
   - Process to identify and resolve conceptual model differences between hospitals
   - Consensus-building methodology for disagreements
   - "80/20" approach: core model (universal) + extensions (hospital-specific)
   - Documentation of resolved vs. deferred harmonization decisions
4. Stakeholder engagement artifacts:
   - Visual model representations (infographics, not just ER diagrams)
   - "Day in the life" data stories for each clinical role
   - Interactive model exploration tools
   - Feedback collection and incorporation process
5. Model quality assurance:
   - Completeness check: all clinical, operational, and financial domains covered
   - Consistency check: no conflicting definitions or relationships
   - Validation against HL7 FHIR and industry reference models
   - Peer review by external healthcare data modeling expert

Include workshop agendas, facilitation guides, and visual model templates.
```

---

### Prompt 3: Create Subject Area Models

```
You are a healthcare data modeling specialist. Create detailed subject area models for the three most critical domains in HospitalNet's conceptual model.

Context:
- HospitalNet Patient Care Dataset: need detailed conceptual models for Patient, Clinical, and Encounter domains
- These three domains have the most cross-hospital inconsistency
- Models must support: patient matching across hospitals, clinical decision support, quality reporting, population health analytics

Deliverables:
1. Patient Subject Area Model:
   - Entities: Person, Patient, Patient Contact, Patient Insurance, Patient Consent, Patient Identifier, Patient Relationship
   - Entity definitions with business context
   - Relationships with cardinality and business rules
   - Patient matching conceptual requirements:
     - Multiple identifiers per patient (MRN by hospital, SSN, insurance IDs)
     - Name variations, address changes over time
     - Merge/unmerge scenarios for duplicate patients
   - Patient privacy conceptual requirements:
     - Consent tracking model
     - Break-the-glass emergency access concept
     - Sensitive data segmentation (behavioral health, HIV, substance abuse)
2. Clinical Subject Area Model:
   - Entities: Problem, Diagnosis, Procedure, Observation, Medication, Allergy, Immunization, Vital Signs, Clinical Document
   - Temporal aspects: how clinical data evolves over time (problem onset, resolution, medication start/stop)
   - Terminology model: how coded clinical data links to terminologies (ICD-10, SNOMED-CT, LOINC, CPT)
   - Clinical decision support data requirements
   - Quality measure data requirements (CMS eCQMs)
3. Encounter Subject Area Model:
   - Entities: Encounter, Episode of Care, Visit, Admission, Transfer, Discharge, Appointment, Location Assignment
   - Encounter types modeled: emergency, inpatient, outpatient, observation, telehealth
   - Episode of care concept: grouping related encounters
   - Temporal model: encounter timeline, overlapping encounters, concurrent services
   - Financial encounter linkage: how clinical encounters connect to billing
4. Cross-domain relationships:
   - Patient ↔ Encounter relationships (with history)
   - Encounter ↔ Clinical relationships (encounter-based clinical documentation)
   - Clinical ↔ Clinical relationships (problem-medication, diagnosis-procedure)
   - Cascade impact analysis: how changes in one domain affect others
5. Reference model alignment:
   - Mapping to HL7 FHIR resource model
   - Mapping to OMOP Common Data Model (for analytics)
   - Gaps between HospitalNet model and industry reference models
   - Extension strategy for HospitalNet-specific requirements

Include entity-relationship diagrams for each subject area and cross-domain integration diagrams.
```

---

### Prompt 4: Validate Conceptual Model Against Use Cases

```
You are a data model validation specialist. Validate HospitalNet's conceptual data model against critical business use cases.

Context:
- HospitalNet Patient Care Dataset: conceptual model completed, needs validation before logical modeling begins
- Critical use cases to validate: patient matching, clinical decision support, quality reporting, population health, revenue cycle
- Validation must prove the model can support current operations AND future strategic initiatives

Deliverables:
1. Use case validation methodology:
   - Trace-through technique: walk each use case through the model
   - For each use case: identify entities involved, relationships traversed, data required, gaps found
   - Scoring: fully supported, partially supported (gap identified), not supported (model change required)
2. Use case validations:
   a) Patient Matching and Master Patient Index:
      - Scenario: patient presents at Hospital A, has records at Hospitals B and C
      - Model trace: identify all relevant entities and relationships
      - Gap analysis: what's missing to support reliable patient matching?
   b) Clinical Decision Support:
      - Scenario: drug-drug interaction alert during medication ordering
      - Model trace: medication, allergy, problem entities and relationships
      - Gap analysis: does the model support real-time clinical alerts?
   c) Quality Reporting (CMS eCQMs):
      - Scenario: calculate 30-day readmission rate
      - Model trace: encounter, diagnosis, discharge, readmission entities
      - Gap analysis: can the model support measure calculation?
   d) Population Health Analytics:
      - Scenario: identify diabetic patients with HbA1c > 9 who missed follow-up
      - Model trace: patient, diagnosis, lab result, encounter entities
      - Gap analysis: support for population-level queries?
   e) Revenue Cycle:
      - Scenario: trace a patient encounter from registration through final payment
      - Model trace: encounter, charge, claim, payment entities
      - Gap analysis: support for denial management and appeals?
3. Gap remediation:
   - Prioritized list of model gaps discovered during validation
   - Recommended model changes for each gap
   - Impact assessment of each change on other model areas
   - Governance process for approving model changes
4. Validation report:
   - Executive summary of validation results
   - Detailed findings by use case
   - Model change recommendations
   - Confidence assessment for proceeding to logical modeling
5. Future-proofing assessment:
   - Can the model support AI/ML clinical applications?
   - Can the model support precision medicine?
   - Can the model support interoperability (TEFCA, FHIR APIs)?
   - Can the model support value-based care models?

Include validation matrices, gap analysis tables, and model change requests.
```

---

### Prompt 5: Govern Conceptual Model Evolution

```
You are a data model governance specialist. Design the governance framework for HospitalNet's conceptual data model.

Context:
- HospitalNet Patient Care Dataset: conceptual model is foundational; all downstream designs depend on it
- Healthcare is constantly evolving: new regulations, new care models, new technologies
- 12 hospitals may request model changes independently
- Need controlled evolution without bureaucratic paralysis

Deliverables:
1. Conceptual model governance framework:
   - Model ownership and stewardship:
     - Enterprise data model owner (Chief Data Officer)
     - Subject area model stewards (clinical informaticist for clinical, registrar for patient, CFO delegate for financial)
     - Model change request authority by steward
   - Model change management process:
     - Change request submission (template with business justification)
     - Impact assessment (affected subject areas, downstream models, systems)
     - Review and approval (model review board)
     - Implementation (update model, communicate changes)
     - Version management (major.minor versioning)
2. Model review board:
   - Composition: model owner, subject area stewards, enterprise architect, clinical informatics lead
   - Meeting cadence: monthly for regular changes, ad hoc for urgent
   - Decision criteria: business necessity, model consistency, standards compliance, implementation feasibility
   - Voting and quorum rules
3. Model quality standards:
   - Naming conventions for entities and relationships
   - Definition quality criteria (clear, unambiguous, agreed-upon)
   - Completeness requirements (all entities must have definitions, all relationships must have cardinality)
   - Consistency rules (no redundant entities, no circular relationships)
   - Alignment requirements with industry standards (HL7 FHIR, OMOP)
4. Model communication and access:
   - Model repository (tool selection: ERwin, PowerDesigner, or web-based)
   - Model visualization for different audiences
   - Model training curriculum for new stakeholders
   - Model impact notification process for changes
5. Model lifecycle management:
   - Conceptual → logical → physical traceability
   - Regular validation against business reality (annual refresh)
   - Retirement process for deprecated model elements
   - Historical version maintenance and access

Include governance charter, change request templates, and review board operating procedures.
```
