# Records Management

## Chapter 9: Document and Content Management — DAMA-DMBOK2

---

### Case Study

**Dataset:** GovAgency Regulatory Records Dataset

**Industry:** Government / Regulatory

**Scenario:** GovAgency is a federal regulatory agency responsible for overseeing a critical industry sector. The GovAgency Regulatory Records Dataset encompasses regulatory filings submitted by regulated entities, inspection reports from field operations, enforcement actions and penalty records, public comment submissions on proposed regulations, Freedom of Information Act (FOIA) requests and responses, internal policy memoranda, administrative hearing records, and inter-agency correspondence. The agency processes approximately 500,000 regulatory filings annually, conducts 50,000 inspections, manages 10,000 FOIA requests per year, and maintains records dating back 40+ years. The agency must comply with the Federal Records Act, NARA (National Archives and Records Administration) regulations, the Presidential and Federal Records Act Amendments, and Executive Order 14028 on cybersecurity for electronic records. A recent Inspector General audit found significant deficiencies in records management practices, including records stored in unauthorized personal drives, inconsistent retention application, and failure to capture electronic communications as federal records.

---

### Prompt 1 — Records Retention Schedule

```
GitHub Copilot, you are a records retention specialist advising GovAgency, a federal
regulatory agency managing the GovAgency Regulatory Records Dataset —
regulatory filings, inspection reports, enforcement actions, public comments,
and FOIA requests. A recent IG audit found deficiencies in retention practices.

Design a comprehensive records retention schedule for GovAgency.

Deliver the following:

1. **Retention Schedule Framework**: Design the master records retention
   schedule framework for GovAgency aligned with NARA GRS (General Records
   Schedules) and agency-specific schedules. Define the schedule structure:
   record series identification (grouping records by function and activity
   rather than format), retention period assignment (temporary with specific
   retention periods vs. permanent records transferred to NARA), retention
   triggers (date of creation, date of event, date of supersession, date of
   case closure), and disposition instructions (destroy, transfer to NARA,
   transfer to Federal Records Center). Create at least 30 record series
   covering all record types in the GovAgency dataset with specific retention
   periods and NARA authority references.

2. **Regulatory Records Retention**: Define retention rules for GovAgency's
   core regulatory records. Specify retention for: regulatory filings
   (annual filings retained for 10 years after supersession, licensing
   applications retained for life of license plus 6 years), inspection
   reports (retained for 7 years after inspection date, permanently if
   leading to enforcement action), enforcement actions (permanently retained
   as records of agency action), penalty assessments and collections
   (retained for 10 years after case closure), and consent decrees
   (permanently retained). Include rationale for each retention period
   based on statutory requirements, litigation risk, and administrative need.

3. **Electronic Communications Records Management**: Design the records
   management approach for electronic communications — a specific IG
   finding area. Define which electronic communications are federal records
   (policy decisions, regulatory guidance, stakeholder interactions vs.
   transitory communications), capture methods for different communication
   channels (email capture to records system, text message archiving,
   instant messaging retention, social media records, video conference
   recording policies), automated classification of communications as
   records vs. non-records, and retention alignment with the corresponding
   record series. Address NARA Bulletin 2015-04 (Capstone approach for
   email) and its implementation for GovAgency.

4. **Retention Schedule Governance**: Design the governance framework for
   maintaining and enforcing the retention schedule. Define the Records
   Management Officer role and authority, records liaison officers in each
   program office, retention schedule review and update procedures (annual
   review, triggered review when regulations change), new record series
   creation approval process, NARA coordination procedures for schedule
   changes, and training program for all employees on retention obligations.
   Include a compliance monitoring program with periodic audits and
   corrective action tracking.

5. **Legacy Records Remediation**: Design a remediation plan for GovAgency's
   existing records deficiencies identified by the IG audit. Address: records
   stored on unauthorized personal drives (inventory, classification,
   migration to approved records systems), inconsistent retention application
   (retrospective retention schedule application to existing records),
   unmanaged electronic records (email archives, shared drive content,
   database records without records management controls), and physical
   records backlogs (prioritized scanning and digitization of high-value
   physical records). Include a 24-month remediation timeline with
   milestones, resource requirements, and IG audit response commitments.
```

---

### Prompt 2 — Electronic Records Management

```
GitHub Copilot, you are an electronic records management architect for GovAgency,
a federal regulatory agency managing the GovAgency Regulatory Records
Dataset. The agency must transition to fully electronic records management
per NARA M-23-07 (transition to electronic recordkeeping) and implement
systems to manage records across all digital platforms.

Design an electronic records management system for GovAgency.

Deliver the following:

1. **ERMS Architecture**: Design the electronic records management system
   (ERMS) architecture for GovAgency. Specify the ERMS platform selection
   criteria (DoD 5015.2 certified, FedRAMP authorized, NARA-compliant),
   system architecture (centralized records repository with federated
   capture from source systems), integration with existing agency systems
   (email system, case management, inspection management, FOIA processing,
   document management), records capture mechanisms (auto-classification,
   drag-and-drop filing, print-to-record, email capture), and user
   interface design for government workers (simplified filing, search,
   and retrieval). Include architecture diagram descriptions and
   infrastructure requirements.

2. **Records Capture and Declaration**: Design the records capture and
   declaration processes for all record types in the GovAgency dataset.
   Specify automated capture: email records (Capstone implementation with
   automated capture of designated officials' email), regulatory filings
   (auto-captured from filing submission systems), inspection reports
   (auto-captured from inspection management system), enforcement records
   (auto-captured from case management system), and public comments (auto-
   captured from rulemaking management system). Define manual capture
   procedures for informal records: meeting notes, working papers, and
   inter-agency correspondence. Include records declaration workflows,
   metadata assignment procedures, and quality checks for captured records.

3. **Records Storage and Preservation**: Design the storage and preservation
   strategy for GovAgency's electronic records. Specify storage tiers:
   active records (online storage with fast retrieval for records in
   current use), semi-active records (near-line storage for records past
   active use but within retention period), and permanent records (archival
   storage with format migration planning for NARA transfer). Define
   preservation strategies: file format standards (PDF/A for documents,
   TIFF for images, XML for structured data), format migration planning
   (migrating records to new formats as technology evolves), fixity
   checking (automated integrity verification of stored records), and
   disaster recovery (geographically distributed backup with verified
   recovery procedures).

4. **Records Search and Retrieval**: Design the search and retrieval
   capabilities for the ERMS. Specify search functionality: full-text
   search across all electronic records (OCR for scanned documents),
   metadata search with faceted filtering (by record series, office,
   date range, classification, status), advanced search for FOIA
   processing (search for responsive records across all systems by
   topic, person, date, and keyword), saved search templates for common
   retrieval patterns, and federated search across records in ERMS and
   records still in source systems during migration. Include search
   performance targets and relevance tuning for regulatory domain.

5. **NARA Transfer Preparation**: Design the process for preparing permanent
   records for transfer to NARA. Specify transfer format requirements
   (NARA Bulletin 2014-04 format guidance), metadata requirements for
   transfer (NARA Minimum Metadata Requirements), transfer package
   preparation (record grouping, manifest creation, validation checks),
   transfer scheduling (coordinating with NARA transfer schedules),
   legal transfer procedures (documenting chain of custody), and post-
   transfer verification (confirming NARA receipt and acceptance).
   Include a NARA transfer readiness assessment for GovAgency's existing
   permanent records.
```

---

### Prompt 3 — Records Classification and Indexing

```
GitHub Copilot, you are a records classification specialist for GovAgency, a federal
regulatory agency managing the GovAgency Regulatory Records Dataset with
40+ years of records across regulatory filings, inspections, enforcement
actions, and public comments.

Design a comprehensive records classification and indexing system.

Deliver the following:

1. **Records Classification Scheme**: Design a records classification scheme
   for GovAgency based on the functional classification approach recommended
   by NARA. Define classification based on agency functions: regulatory
   oversight (filings, compliance monitoring, inspections), enforcement
   (investigations, hearings, penalties, consent decrees), rulemaking
   (proposed rules, public comments, final rules, guidance documents),
   adjudication (administrative hearings, appeals, decisions), public
   information (FOIA responses, public records, press releases, reports
   to Congress), and agency administration (HR, finance, IT, facilities).
   For each function, define sub-functions and record types with at least
   4 levels of classification hierarchy. Include a classification code
   system for systematic identification.

2. **Automated Classification Implementation**: Design automated classification
   capabilities for GovAgency's records. Specify NLP/ML-based classification
   for incoming records: regulatory filing type identification (based on
   form type, filer identification, subject matter), inspection report
   categorization (by inspection type, facility type, finding severity),
   public comment topic classification (for rulemaking management),
   correspondence classification (constituent inquiry, congressional
   inquiry, inter-agency, media), and email classification (record vs.
   non-record, record series assignment). Include training data preparation
   using historical classified records, model accuracy targets (>90%
   classification accuracy with human review for uncertain classifications),
   and continuous learning from human corrections.

3. **Indexing Strategy**: Design the comprehensive indexing strategy for
   GovAgency's records. Define indexing approaches: metadata indexing
   (standardized metadata fields for each record type — creator, date,
   subject, record series, retention, classification, access level),
   full-text indexing (content indexing for search and retrieval), entity
   indexing (extracting and indexing regulated entities, individuals,
   facilities, and geographic locations mentioned in records), and
   relationship indexing (linking related records across series — inspection
   report linked to enforcement action linked to penalty assessment).
   Include controlled vocabularies for key index fields, indexing quality
   standards, and indexing backlog management for historical records.

4. **File Plan Development**: Develop the file plan that implements the
   classification scheme in GovAgency's electronic systems. Define file
   plan components: folder structure aligned with classification scheme,
   naming conventions for folders and files, metadata inheritance rules
   (child records inherit parent folder metadata), file plan distribution
   (program-office-specific views of the enterprise file plan), and file
   plan maintenance procedures (adding new folders for new programs or
   regulations, archiving inactive folders, merging folders during
   reorganizations). Include a file plan implementation guide for each
   major program office.

5. **Classification Quality and Compliance**: Design the quality management
   program for records classification. Define quality metrics: classification
   accuracy (percentage of records correctly classified verified through
   sampling), metadata completeness (percentage of required metadata fields
   populated), indexing consistency (inter-classifier agreement for manual
   classification), and timeliness (time from record creation to
   classification). Specify quality monitoring procedures: automated quality
   checks (missing metadata detection, classification anomaly identification),
   periodic classification audits (stratified random sampling across program
   offices), quality reporting to Records Management Officer, and corrective
   action procedures for classification deficiencies.
```

---

### Prompt 4 — FOIA Response Process

```
GitHub Copilot, you are a FOIA process architect for GovAgency, a federal regulatory
agency that processes 10,000 FOIA requests per year across the GovAgency
Regulatory Records Dataset. The agency must improve FOIA response times,
reduce backlog, and enhance compliance with DOJ guidance and court requirements.

Design an optimized FOIA response process.

Deliver the following:

1. **FOIA Process Architecture**: Design the end-to-end FOIA process for
   GovAgency. Define process stages: request receipt and acknowledgment
   (multi-channel intake — web portal, email, mail, with automated
   acknowledgment within 5 business days), request analysis and scope
   determination (perfection of vague requests, fee category determination,
   fee estimation), search and collection (identifying responsive records
   across all agency record repositories), review and redaction (line-by-
   line review applying FOIA exemptions, segregation of exempt and non-
   exempt material), quality review (supervisory review of redaction
   decisions), response preparation and delivery (determination letter,
   responsive records, fee assessment, appeal rights notification), and
   appeal processing. Include process flow diagrams, role assignments,
   and timeline targets for each stage (20 business days for simple
   requests per statute).

2. **FOIA Technology Platform**: Design the technology platform for FOIA
   processing. Specify FOIA case management system (tracking requests from
   intake through final response with statutory deadline monitoring),
   search and collection tools (federated search across ERMS, email
   archives, databases, shared drives to locate responsive records),
   review and redaction tools (document review platform with exemption
   coding, redaction application, and privilege logging), automated
   processing tools (duplicate detection, near-duplicate identification,
   technology-assisted review for large-volume requests), and public
   access portal (FOIA.gov integration, online request submission, request
   status tracking, FOIA reading room for proactively disclosed records).

3. **Exemption Application Framework**: Design a framework for consistent
   application of FOIA exemptions across GovAgency. Create exemption
   guides for each applicable exemption: (b)(4) confidential business
   information (submitter notification procedures, foreseeable harm
   analysis), (b)(5) deliberative process and attorney-client privilege
   (distinguishing pre-decisional from post-decisional records), (b)(6)
   and (b)(7)(C) personal privacy (balancing public interest against
   privacy), (b)(7)(A) law enforcement — interference with proceedings,
   (b)(7)(E) law enforcement techniques and procedures, and (b)(3)
   statutory exemptions relevant to the agency's regulatory domain. Include
   decision trees, sample redaction patterns, and foreseeable harm analysis
   templates for each exemption.

4. **FOIA Backlog Reduction Strategy**: Design a strategy to reduce
   GovAgency's FOIA processing backlog. Specify backlog analysis (categorize
   pending requests by complexity, age, and estimated processing effort),
   triage and prioritization (simple requests fast-tracked, complex requests
   scheduled with milestone tracking, expedited processing for qualifying
   requests), resource optimization (cross-training program officers in
   FOIA review, temporary staffing for backlog surge, contractor support
   for document collection), process efficiency improvements (batch
   processing of similar requests, proactive disclosure of frequently
   requested records, automated processing for routine requests), and
   backlog metrics tracking with monthly reporting to agency leadership.

5. **FOIA Compliance and Reporting**: Design the compliance and reporting
   framework for FOIA operations. Specify statutory compliance monitoring
   (tracking compliance with 20-business-day response deadline, 10-day
   extension usage, fee waiver decisions), DOJ guidance compliance (annual
   FOIA report preparation per DOJ guidelines, Chief FOIA Officer Report
   requirements, proactive disclosure assessments), FOIA metrics dashboard
   (request volume trends, processing times by complexity, exemption usage
   patterns, appeal rates, litigation rates), and continuous improvement
   program (quarterly process reviews, requester feedback analysis,
   best practice adoption from other agencies, FOIA advisory committee
   recommendations implementation).
```

---

### Prompt 5 — Records Disposition and Archival

```
GitHub Copilot, you are a records disposition and archival specialist for GovAgency,
a federal regulatory agency managing the GovAgency Regulatory Records Dataset
with 40+ years of records including both temporary records due for destruction
and permanent records requiring transfer to the National Archives.

Design comprehensive records disposition and archival processes.

Deliver the following:

1. **Disposition Program Design**: Design the comprehensive records disposition
   program for GovAgency. Define the disposition workflow: disposition
   eligibility review (automated identification of records reaching retention
   expiry), pre-disposition checks (litigation hold verification, ongoing
   investigation check, FOIA request check, congressional inquiry check),
   disposition approval workflow (records liaison review → program office
   approval → Records Management Officer authorization), disposition
   execution (secure destruction for temporary records, transfer preparation
   for permanent records), and disposition documentation (destruction
   certificates, transfer records, disposition log entries). Include annual
   disposition calendar and metrics for disposition program effectiveness.

2. **Secure Destruction Procedures**: Design secure destruction procedures
   for temporary records. Specify destruction methods by media type:
   electronic records (NIST SP 800-88 compliant sanitization — clear, purge,
   or destroy based on media type and data sensitivity), paper records
   (cross-cut shredding to DIN 66399 Level P-4 minimum, witnessed
   destruction for sensitive records), removable media (degaussing for
   magnetic media, physical destruction for optical and flash media), and
   cloud-hosted records (cryptographic erasure, provider destruction
   certification). Include destruction verification procedures, destruction
   certificate templates, and vendor management requirements for contracted
   destruction services.

3. **Archival Preparation and Transfer**: Design the archival preparation
   and transfer process for permanent records destined for NARA. Specify
   the process: permanent records identification (reviewing records series
   scheduled as permanent, verifying that records meet permanent retention
   criteria), archival processing (arrangement and description of permanent
   records per NARA standards, finding aid preparation), format conversion
   (converting records to NARA-approved archival formats — PDF/A, TIFF,
   CSV, XML), transfer package assembly (records files, metadata files,
   manifest, transfer request documentation), and NARA coordination
   (scheduling transfer, resolving NARA questions, documenting legal
   custody transfer). Include timelines aligned with NARA transfer schedules.

4. **Digital Preservation Strategy**: Design the long-term digital
   preservation strategy for GovAgency's electronic records. Specify
   preservation strategies: format management (maintaining records in
   open, non-proprietary formats; migrating from obsolete formats before
   they become unreadable), fixity management (checksums for all preserved
   records with periodic verification), metadata preservation (maintaining
   all contextual metadata throughout preservation period), technology
   migration planning (regular assessment of technology obsolescence risks,
   planned migration cycles), and preservation storage (geographically
   distributed storage with environmental controls, multiple copies on
   different storage technologies). Include a digital preservation risk
   assessment and mitigation plan.

5. **Disposition Compliance and Auditing**: Design the compliance and
   auditing framework for records disposition. Specify compliance monitoring:
   automated alerts for overdue dispositions (records past retention with
   no disposition action), unauthorized destruction detection (monitoring
   for records deleted outside the disposition workflow), disposition backlog
   tracking (records eligible for disposition but not yet processed),
   and NARA compliance verification (confirming transfers meet NARA
   requirements). Define audit procedures: annual disposition audit
   (sampling disposition actions for proper authorization and documentation),
   special audits triggered by IG findings, and NARA evaluation preparation.
   Include metrics: disposition completion rate, average time from eligibility
   to disposition, destruction verification rate, and NARA transfer
   acceptance rate.
```

---

## Summary

This module covers records management as a critical capability within the DAMA-DMBOK2 document and content management knowledge area. Through the GovAgency case study, practitioners learn to design, implement, and govern records management programs in a federal regulatory environment with strict compliance requirements. The prompts cover retention schedules, electronic records management, classification, FOIA processing, and disposition — addressing the full records management lifecycle.

---

## Key Concepts

- Records retention schedule design and governance
- Electronic records management systems (ERMS)
- Federal Records Act and NARA compliance
- Records classification and indexing
- FOIA request processing and compliance
- Records disposition and secure destruction
- Digital preservation for long-term archival

---

## References

- DAMA-DMBOK2, Chapter 9: Document and Content Management
- Federal Records Act (44 U.S.C. Chapter 31)
- NARA Regulations (36 CFR Chapter XII)
- NARA GRS (General Records Schedules)
- Freedom of Information Act (5 U.S.C. § 552)
- NIST SP 800-88: Guidelines for Media Sanitization
