# Data Integration Architecture

## Chapter 8: Data Integration and Interoperability — DAMA-DMBOK2

---

### Case Study

**Dataset:** HealthHub Multi-Hospital Dataset

**Industry:** Healthcare

**Scenario:** HealthHub is a healthcare network of 20 hospitals migrating to a unified data platform. The HealthHub Multi-Hospital Dataset encompasses patient records from multiple EHR systems (Epic, Cerner, Meditech), laboratory information systems, pharmacy dispensing systems, radiology PACS, billing and claims data, and clinical research databases. Each hospital was independently acquired over 15 years and operates its own technology stack with different patient identifiers, coding standards, and data formats. The network processes 2 million patient encounters annually and must achieve a unified patient view while maintaining clinical data integrity, meeting HIPAA requirements, and supporting value-based care analytics. The current integration relies on 150+ HL7 v2 interfaces that are fragile, poorly documented, and maintained by a shrinking pool of interface engineers.

---

### Prompt 1 — Integration Architecture Design

```
GitHub Copilot, you are a healthcare data integration architect designing the target
integration architecture for HealthHub, a 20-hospital health network managing
the HealthHub Multi-Hospital Dataset — patient records, lab systems, pharmacy,
radiology, and billing data. The network is migrating from 150+ legacy HL7 v2
interfaces to a modern, scalable integration platform.

Design a comprehensive data integration architecture for HealthHub.

Deliver the following:

1. **Target Architecture Blueprint**: Design a modern integration architecture
   for HealthHub that replaces the legacy point-to-point interfaces. Define the
   architecture components: integration platform (middleware/ESB), master patient
   index (MPI) for cross-hospital patient matching, clinical data repository
   (CDR) as the unified data store, real-time event streaming for clinical events,
   batch processing for analytics and reporting, and API layer for application
   access. Include architecture diagram descriptions showing data flows from
   source systems (EHRs, lab, pharmacy, radiology, billing) through the
   integration layer to consuming systems (analytics, population health, quality
   reporting, clinical research). Address the heterogeneous source landscape
   (Epic, Cerner, Meditech with different interfaces and capabilities).

2. **Integration Pattern Catalog**: Define the integration patterns applicable
   to each HealthHub data flow. Catalog patterns including: message-based
   integration (HL7 FHIR messaging for clinical events), event-driven integration
   (real-time ADT notifications, lab result alerts), request-reply integration
   (patient demographic queries), batch file integration (claims data, regulatory
   reporting), data replication (database-level replication for disaster recovery),
   and API-based integration (FHIR REST APIs for application access). For each
   pattern, specify when to use it, technology options, performance characteristics,
   error handling approach, and example HealthHub data flows that use the pattern.

3. **Master Patient Index Design**: Design the enterprise master patient index
   (EMPI) for HealthHub. Define the matching algorithm strategy (deterministic
   matching on MRN crosswalks + probabilistic matching on demographics), matching
   attributes and weights (name, DOB, SSN, address, phone, gender), match
   threshold configuration, duplicate resolution workflow (automated merge vs.
   manual review), unmerge procedures for false positives, golden record
   construction rules, and integration with each hospital's registration system.
   Include estimated match rates and false positive/negative targets based on
   healthcare EMPI benchmarks.

4. **Data Standardization Layer**: Design the data standardization layer that
   normalizes clinical data from 20 hospitals into a unified format. Address
   terminology standardization (mapping local codes to standard terminologies —
   ICD-10, SNOMED CT, LOINC, RxNorm, CPT), unit of measure standardization
   (lab values from different analyzers with different units), date/time
   normalization (timezone handling across hospital locations), provider
   identification standardization (NPI-based provider master), and facility/
   department code harmonization. Include mapping table management procedures
   and new code onboarding workflows.

5. **Migration Strategy**: Create a phased migration strategy from the current
   150+ HL7 v2 interfaces to the target architecture. Define migration waves
   (grouping hospitals by technology stack, complexity, and business priority),
   parallel running periods (old and new integrations running simultaneously
   with data reconciliation), interface-by-interface cutover criteria (data
   quality metrics, performance benchmarks, clinical user acceptance), rollback
   procedures, and decommissioning plan for legacy interfaces. Include a
   24-month timeline with milestones and risk mitigation strategies for each
   migration wave.
```

---

### Prompt 2 — Hub-and-Spoke vs. ESB Evaluation

```
GitHub Copilot, you are a healthcare integration platform architect evaluating
integration topologies for HealthHub, a 20-hospital network with the
HealthHub Multi-Hospital Dataset. The network must select between hub-and-
spoke, ESB, and modern event-driven architectures to replace 150+ legacy
point-to-point interfaces.

Conduct a comprehensive integration topology evaluation for HealthHub.

Deliver the following:

1. **Topology Comparison Analysis**: Perform a detailed comparison of
   integration topologies for HealthHub. Evaluate: (a) Hub-and-spoke with
   centralized integration engine, (b) Enterprise Service Bus (ESB) with
   distributed processing, (c) Event-driven architecture with streaming
   platform, (d) Hybrid mesh architecture combining ESB + events + APIs.
   For each topology, analyze: scalability to 20 hospitals and growing,
   fault tolerance and single point of failure risks, latency characteristics
   for clinical data (lab results, medication orders must flow in <2 minutes),
   operational complexity, total cost of ownership, and alignment with
   healthcare industry trends.

2. **Healthcare-Specific Requirements Assessment**: Map HealthHub's
   healthcare-specific integration requirements to topology capabilities.
   Address HL7 FHIR compatibility, clinical workflow support (order-result
   cycles, ADT event processing, medication reconciliation), regulatory
   requirements (HIPAA audit trail, Meaningful Use data exchange, CMS
   interoperability rule compliance), clinical data integrity requirements
   (guaranteed delivery for clinical messages, no data loss tolerance),
   and disaster recovery requirements (clinical data must be available within
   15 minutes of failover). Score each topology against these requirements.

3. **Platform Vendor Evaluation**: Evaluate candidate integration platforms
   for HealthHub. Assess at least 4 platforms: healthcare-specific engines
   (Rhapsody, Mirth Connect/NextGen Connect), general ESB platforms
   (MuleSoft, WSO2), cloud-native integration (Azure Health Data Services,
   Google Cloud Healthcare API, AWS HealthLake), and event streaming
   (Confluent/Kafka). For each platform, evaluate healthcare protocol
   support (HL7 v2, FHIR, DICOM, X12), clinical workflow capabilities,
   scalability, vendor viability, reference customers in healthcare, and
   3-year TCO estimate for a 20-hospital deployment.

4. **Architecture Decision Record**: Create a formal Architecture Decision
   Record (ADR) for the topology selection. Include decision context (current
   state, business drivers, technical constraints), decision criteria with
   weightings (based on HealthHub's priorities), evaluation scoring for each
   topology option, selected architecture with detailed rationale, trade-offs
   accepted, risks of the selected approach, and conditions that would trigger
   re-evaluation of the decision. Format as a referenceable governance artifact.

5. **Implementation Architecture for Selected Topology**: Design the detailed
   implementation architecture for the recommended topology. Specify component
   deployment (server sizing, cluster configuration, geographic distribution
   across hospital locations), connectivity architecture (network requirements,
   VPN configurations, firewall rules for hospital connections), high-availability
   design (active-passive vs. active-active, failover automation, data
   replication between integration nodes), monitoring and management
   infrastructure, and environment strategy (development, test, staging,
   production with data masking for non-production environments).
```

---

### Prompt 3 — Real-Time vs. Batch Integration

```
GitHub Copilot, you are a data integration strategy consultant advising HealthHub,
a 20-hospital network managing the HealthHub Multi-Hospital Dataset. The
network must determine the optimal mix of real-time and batch integration
for different clinical, operational, and analytical data flows.

Design the real-time vs. batch integration strategy for HealthHub.

Deliver the following:

1. **Data Flow Classification**: Classify every major data flow in the
   HealthHub environment by latency requirement. Create a comprehensive
   matrix with columns for data flow, source system, target system, data
   volume, current latency, required latency, integration pattern (real-time
   event, near-real-time micro-batch, batch), and business justification
   for the latency requirement. Cover at least 30 data flows including:
   ADT events, lab results, medication orders, radiology reports, vital
   signs, clinical notes, claims submissions, quality measure reporting,
   supply chain orders, financial GL postings, and research data extracts.

2. **Real-Time Integration Design**: Design the real-time integration
   architecture for latency-critical data flows. Specify the event streaming
   platform (Apache Kafka, Confluent, Azure Event Hubs), event schema design
   for clinical events (FHIR-based event payloads), event routing and
   filtering logic (routing lab results to ordering physician's system,
   routing critical values to alerting system), guaranteed delivery mechanisms
   (exactly-once semantics for medication orders), and consumer group design
   for multiple subscribers to clinical events. Include capacity planning for
   real-time volume (peak message throughput during morning lab result
   delivery).

3. **Batch Integration Design**: Design the batch integration architecture
   for high-volume, latency-tolerant data flows. Specify batch scheduling
   framework (coordinating overnight batch windows across 20 hospitals with
   different time zones), batch pipeline design for analytics data (full
   load vs. incremental, change data capture vs. timestamp-based delta),
   batch error handling and restart/recovery procedures, batch SLA management
   (all financial data loaded by 6 AM for morning reports), and batch
   monitoring dashboards. Address the challenge of coordinating batch
   dependencies across hospitals.

4. **Micro-Batch and Streaming Hybrid**: Design hybrid integration patterns
   for data flows that need better than batch latency but don't require
   true real-time. Specify micro-batch architectures (processing every 5-15
   minutes) for scenarios like near-real-time clinical dashboards, medication
   reconciliation across hospitals, and patient flow monitoring. Design
   Lambda or Kappa architecture variants for combining streaming and batch
   views of the same data. Address the complexity management challenges of
   hybrid approaches.

5. **Integration SLA Framework**: Create an SLA framework for all HealthHub
   integration data flows. Define SLA tiers with latency targets (Tier 1:
   <1 minute for critical clinical data, Tier 2: <15 minutes for clinical
   operational data, Tier 3: <4 hours for business operational data, Tier 4:
   next business day for analytics and reporting), availability targets
   (99.99% for Tier 1, 99.9% for Tier 2-3, 99% for Tier 4), data completeness
   targets, and escalation procedures for SLA breaches. Include SLA monitoring
   dashboards and monthly SLA reporting templates.
```

---

### Prompt 4 — Integration Governance

```
GitHub Copilot, you are a data integration governance specialist for HealthHub,
a 20-hospital health network managing the HealthHub Multi-Hospital Dataset.
With the migration to a new integration platform and the complexity of
healthcare data flows, the network needs robust governance to ensure
integration quality, consistency, and sustainability.

Design an integration governance framework for HealthHub.

Deliver the following:

1. **Integration Governance Framework**: Design a comprehensive governance
   framework for data integration at HealthHub. Define governance pillars:
   architecture governance (standards compliance, pattern adherence, technology
   approval), data governance integration (data quality standards, master data
   management alignment, metadata management), operational governance (SLA
   management, incident management, change management), and security governance
   (HIPAA compliance, access control, audit trail requirements). Include a
   governance organization structure with an Integration Governance Board
   charter, roles and responsibilities, and decision-making authority matrix.

2. **Integration Standards and Patterns Library**: Create a standards and
   patterns library for HealthHub integration development. Define coding
   standards for integration development (naming conventions, error handling
   patterns, logging standards), approved integration patterns with reference
   implementations, healthcare-specific standards (HL7 FHIR profiles for
   HealthHub, terminology mapping standards, patient matching rules), and
   prohibited patterns (anti-patterns to avoid such as point-to-point
   connections, hard-coded mappings, unmonitored interfaces). Include a
   pattern review and approval process for new integration approaches.

3. **Change Management for Integrations**: Design the change management
   process for integration modifications. Define change categories (standard
   changes with pre-approved procedures, normal changes requiring review,
   emergency changes with expedited approval), change impact assessment
   methodology (evaluating downstream effects of source system changes,
   mapping table updates, volume changes), change approval workflow
   (requestor → integration team review → clinical stakeholder review →
   technical review board), testing requirements by change category, and
   deployment procedures (maintenance windows, rolling deployments for
   non-disruptive changes).

4. **Integration Metadata Management**: Design the metadata management
   framework for HealthHub's integration environment. Specify metadata to
   capture: technical metadata (source/target schemas, transformation rules,
   mapping tables, interface specifications), operational metadata (execution
   history, performance metrics, error logs, data volumes), business metadata
   (data owner, data steward, business purpose, regulatory requirements),
   and lineage metadata (complete data lineage from source system through
   integration layer to consuming application). Design the integration
   catalog that makes this metadata searchable and accessible to developers,
   analysts, and governance teams.

5. **Integration Quality Management**: Design the quality management program
   for HealthHub's data integrations. Define quality dimensions for
   integrations (data accuracy, completeness, timeliness, consistency,
   conformity to standards), quality metrics with measurement methodology,
   quality monitoring dashboards with hospital-by-hospital and data-domain-
   by-data-domain views, quality issue escalation and resolution procedures,
   and continuous quality improvement processes. Include quarterly quality
   reviews with clinical stakeholders and an annual integration quality
   maturity assessment.
```

---

### Prompt 5 — Integration Testing

```
GitHub Copilot, you are a healthcare integration testing specialist for HealthHub,
a 20-hospital network managing the HealthHub Multi-Hospital Dataset. With
patient safety implications, integration testing in healthcare requires
extraordinary rigor to ensure clinical data flows correctly and completely.

Design a comprehensive integration testing program for HealthHub.

Deliver the following:

1. **Integration Testing Strategy**: Design a multi-level integration testing
   strategy for HealthHub. Define testing levels: component testing (individual
   interface testing with synthetic HL7/FHIR messages), integration testing
   (end-to-end testing across connected systems), system testing (full
   platform testing under realistic conditions), clinical workflow testing
   (scenario-based testing following clinical care pathways — admission to
   discharge), performance testing (volume and stress testing simulating
   20-hospital message volumes), and regression testing (automated regression
   suites for existing interfaces when changes are deployed). Include testing
   responsibilities, environment requirements, and entry/exit criteria for each level.

2. **Clinical Scenario Test Cases**: Develop detailed test cases for critical
   clinical workflows that span multiple systems and interfaces. Create test
   scenarios for: (a) Patient admission through discharge (ADT → orders → lab
   results → pharmacy → billing → discharge summary), (b) Emergency department
   patient transfer between hospitals (cross-hospital ADT, clinical document
   sharing, medication reconciliation), (c) Lab order-result cycle (order
   placement → specimen collection → analyzer result → review → patient chart
   update), (d) Medication ordering and dispensing (CPOE order → pharmacy
   verification → dispense → administration documentation), and (e) Radiology
   workflow (order → scheduling → image acquisition → reading → report → chart
   update). For each scenario, specify test steps, test data, expected results,
   and pass/fail criteria.

3. **Test Data Management for Healthcare**: Design the test data strategy for
   integration testing. Address HIPAA requirements for test data (no production
   PHI in test environments), synthetic patient generation (creating realistic
   but fictional patient records, clinical histories, lab results), HL7/FHIR
   message generation tools (automated generation of test messages covering
   edge cases), test data management for longitudinal testing (maintaining
   consistent synthetic patients across test cycles), and test data refresh
   procedures. Include a synthetic patient library with at least 10 patient
   profiles covering diverse clinical scenarios.

4. **Automated Testing Framework**: Design the automated testing framework for
   HealthHub integration testing. Specify test automation tools for healthcare
   integrations (Postman/Newman for FHIR API testing, custom HL7 message
   validators, database comparison tools), CI/CD integration for running
   automated tests on every integration change, regression test suite
   architecture (organized by interface, clinical workflow, and data domain),
   test result reporting and trending, and integration with defect tracking.
   Include target test automation coverage (80% automated for regression,
   60% automated for integration tests).

5. **Go-Live Testing and Validation**: Design the go-live testing procedures
   for each hospital migration wave. Specify pre-go-live validation
   activities (interface verification testing, data migration validation,
   clinical workflow walk-throughs), go-live day testing (real-time monitoring,
   rapid issue triage, clinical user verification checkpoints), and post-go-
   live stabilization (enhanced monitoring for 30 days, clinical data
   reconciliation between old and new systems, issue tracking and resolution
   SLAs). Include go-live readiness assessment criteria, go/no-go decision
   framework, and rollback procedures with clinical impact assessment.
```

---

## Summary

This module covers data integration architecture as a core capability within the DAMA-DMBOK2 framework. Through the HealthHub case study, practitioners learn to design, evaluate, govern, and test integration architectures in a complex healthcare environment where data integration directly impacts patient safety and clinical outcomes. The prompts cover architecture design, topology evaluation, real-time vs. batch strategy, governance, and testing.

---

## Key Concepts

- Healthcare data integration architecture
- Enterprise master patient index (EMPI)
- Hub-and-spoke vs. ESB vs. event-driven topologies
- Real-time, batch, and hybrid integration patterns
- Integration governance and standards
- Clinical workflow integration testing
- HL7 FHIR and healthcare interoperability

---

## References

- DAMA-DMBOK2, Chapter 8: Data Integration and Interoperability
- HL7 FHIR Standard (R4)
- ONC Interoperability Standards Advisory
- HIMSS Integration and Interoperability Resources
- Healthcare Information Exchange: Architecture and Standards
