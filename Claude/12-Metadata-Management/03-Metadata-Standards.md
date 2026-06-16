# Metadata Standards
## Chapter 12: Metadata Management — DAMA-DMBOK2

### Case Study: ResearchLib Academic Publications Dataset
**Dataset:** ResearchLib Academic Publications Dataset (12M academic papers, 500K authors, 50K journals, citation networks, research grants, and institutional affiliations for a national research library consortium)
**Industry:** Academic / Research Libraries
**Scenario:** ResearchLib is a consortium of 200 university libraries managing a unified digital repository of 12M academic publications. Researchers complain they cannot find relevant papers across institutions because metadata is inconsistent — different cataloging standards (MARC, Dublin Core, DataCite), varying quality of keyword assignments, and no cross-institutional authority control for author names. A $15M federal grant has been awarded to build a standards-based metadata infrastructure that enables seamless cross-institutional discovery, supports FAIR data principles (Findable, Accessible, Interoperable, Reusable), and integrates with global research networks like ORCID and CrossRef.

---

### Prompt 1: Metadata Standards Assessment and Selection

```
You are a DAMA-DMBOK2 metadata standards specialist for academic research. Assess and select metadata standards for the ResearchLib consortium.

Context:
- ResearchLib Academic Publications Dataset: 12M papers, 500K authors, 50K journals, 200 member institutions
- Current metadata chaos: 40% use MARC21, 30% use Dublin Core, 20% use custom schemas, 10% use DataCite
- Interoperability requirements: FAIR principles compliance, integration with ORCID, CrossRef, DOI, OpenAIRE
- Content types: journal articles, conference papers, theses, datasets, software, multimedia, preprints
- Multilingual requirements: publications in 45 languages, metadata in English + original language

Deliverables:
1. Metadata standards landscape analysis:
   - Standards evaluation matrix:
     - Dublin Core (DC): simplicity, broad adoption, limited expressiveness
     - Dublin Core Application Profiles (DCAP): customizable, maintains interoperability
     - MARC21/MARCXML: rich bibliographic description, complex, library-centric
     - DataCite: research data focused, DOI integration, limited for publications
     - Schema.org: web-native, search engine optimization, growing academic adoption
     - MODS (Metadata Object Description Schema): balance of richness and simplicity
     - PREMIS: preservation metadata
     - METS: structural metadata for complex digital objects
   - Evaluation criteria:
     - Expressiveness: can it describe all content types adequately?
     - Interoperability: industry adoption, crosswalk availability
     - FAIR alignment: how well does it support Findable, Accessible, Interoperable, Reusable?
     - Tool support: available editors, validators, converters
     - Community support: active development, documentation, training resources
     - Extensibility: can it be extended for domain-specific needs?
   - Scoring and recommendation for each content type
2. Recommended metadata standards framework:
   - Core descriptive metadata: Dublin Core Qualified (15 core elements + qualifiers)
   - Extended bibliographic: MODS for rich bibliographic description
   - Research data: DataCite for datasets and software
   - Preservation: PREMIS for long-term preservation metadata
   - Structural: METS for complex multi-part objects
   - Rights: Creative Commons vocabulary + ODRL (Open Digital Rights Language)
   - Authority control: VIAF, ORCID, ISNI for persons; ROR for institutions
   - Subject classification: LCSH, MeSH, DDC + domain-specific vocabularies
   - Web visibility: Schema.org for search engine discoverability
3. FAIR principles metadata mapping:
   - Findable:
     - F1: Globally unique persistent identifiers (DOI, Handle, ARK)
     - F2: Rich metadata using selected standards
     - F3: Metadata includes identifier of described resource
     - F4: Metadata registered in searchable resource (OAI-PMH, ResourceSync)
   - Accessible:
     - A1: Standardized retrieval protocol (HTTP, OAI-PMH, SPARQL)
     - A2: Metadata accessible even when data is restricted/removed
   - Interoperable:
     - I1: Formal, accessible language (RDF, XML, JSON-LD)
     - I2: FAIR vocabularies (controlled vocabularies, ontologies)
     - I3: Qualified references to related resources (citations, versions, supplements)
   - Reusable:
     - R1: Rich metadata with usage license, provenance, domain-relevant attributes
     - Implementation checklist for each FAIR sub-principle
4. Metadata crosswalk design:
   - MARC21 ↔ Dublin Core crosswalk (bidirectional mapping)
   - Dublin Core ↔ DataCite crosswalk
   - Dublin Core ↔ Schema.org crosswalk
   - MODS ↔ Dublin Core crosswalk
   - Crosswalk loss analysis: what metadata is lost in each conversion?
   - Automated crosswalk implementation (XSLT transformations, Python scripts)
5. Standards governance:
   - Standards adoption roadmap for 200 institutions (phased migration)
   - Standards compliance validation rules and tools
   - Local extension guidelines (how to extend standards without breaking interoperability)
   - Standards update management (tracking and adopting new standard versions)
   - Training program for catalogers and metadata librarians

Include evaluation matrices, crosswalk mapping tables, FAIR assessment checklists, and XSLT transformation examples.
```

---

### Prompt 2: Controlled Vocabularies and Authority Control

```
You are a DAMA-DMBOK2 controlled vocabulary specialist. Design and implement controlled vocabularies and authority control for ResearchLib.

Context:
- ResearchLib Academic Publications Dataset: 12M papers across all academic disciplines, 200 institutions
- Author name problem: "J. Smith" matches 4,000+ authors; Chinese/Korean name romanization inconsistencies; name changes (marriage, gender transition)
- Subject keyword problem: same concept tagged differently ("machine learning" vs "ML" vs "statistical learning" vs "automated learning")
- Institutional affiliation problem: university name variations, department restructuring, mergers

Deliverables:
1. Authority control framework:
   - Person authority control:
     - ORCID integration: mandate ORCID for all affiliated researchers
     - VIAF (Virtual International Authority File) alignment for historical authors
     - ISNI integration for cross-system identification
     - Name variant management: preferred name, alternative names, former names
     - Automated name disambiguation using co-author networks, affiliation, and publication patterns
     - Multilingual name handling: original script, romanized forms, display preferences
   - Institutional authority control:
     - ROR (Research Organization Registry) as canonical institution identifier
     - Historical institution tracking: mergers, name changes, closures
     - Departmental hierarchy: university → college → department → lab/center
     - Affiliation history: track researcher movement between institutions
   - Journal/conference authority control:
     - ISSN/eISSN as canonical journal identifiers
     - Journal name variations and abbreviation management
     - Conference series identification and tracking
     - Predatory journal/conference flagging
2. Subject vocabulary management:
   - Multi-vocabulary approach:
     - General: Library of Congress Subject Headings (LCSH) — broad coverage
     - Medical: Medical Subject Headings (MeSH) — biomedical precision
     - Computing: ACM Computing Classification System — CS/IT specificity
     - Physics: Physics and Astronomy Classification Scheme (PACS)
     - Custom: ResearchLib Thesaurus — local terms not covered by standard vocabularies
   - Vocabulary harmonization:
     - Cross-vocabulary concept mapping (SKOS — Simple Knowledge Organization System)
     - Equivalence mappings: "Machine Learning" (LCSH) ≡ "Artificial Intelligence — Machine Learning" (ACM CCS)
     - Hierarchical browsing: broader/narrower term navigation across vocabularies
     - Automated subject suggestion using ML classifiers trained on full-text
   - Vocabulary maintenance:
     - New term proposal workflow (researchers propose, librarians review)
     - Deprecated term management (redirect searches from old to new terms)
     - Vocabulary version control and change history
3. Automated authority control:
   - ML-based author disambiguation:
     - Features: co-author network, citation patterns, institutional affiliation, topic similarity, email domain
     - Training data: manually verified author clusters from 3 pilot institutions
     - Model: graph neural network on co-authorship/citation graph
     - Confidence scoring: high (auto-merge), medium (human review), low (keep separate)
   - Automated subject classification:
     - Multi-label classifier trained on title + abstract + references
     - Ensemble: BERT-based text classifier + citation network analysis + keyword extraction
     - Confidence threshold: auto-assign above 85%, suggest for review 60-85%, manual below 60%
   - Automated institutional normalization:
     - Fuzzy matching against ROR database
     - Email domain → institution mapping
     - Affiliation string parsing (NER for institution, department, country)
4. Linked data and semantic web:
   - RDF representation of authority data
   - SPARQL endpoint for authority queries
   - Integration with Wikidata for entity enrichment
   - Linked Open Data publication of authority files
5. Implementation and migration:
   - Retrospective authority control for 12M existing records (prioritized by citation count)
   - Batch processing pipeline for authority matching
   - Quality metrics: authority control coverage, disambiguation accuracy, subject assignment recall
   - Staff training for authority maintenance workflows

Include SKOS vocabulary definitions, disambiguation model architecture, authority matching algorithms, and migration scripts.
```

---

### Prompt 3: ISO 11179 Metadata Registry Implementation

```
You are a DAMA-DMBOK2 metadata registry specialist. Implement an ISO 11179-compliant metadata registry for ResearchLib.

Context:
- ResearchLib Academic Publications Dataset: standards selected, authority control designed
- ISO 11179 requirement: federal grant mandates ISO 11179 compliance for all metadata element definitions
- Registry scope: all metadata elements used across 200 institutions, all content types, all standards
- Integration: registry must feed data catalog, OAI-PMH provider, institutional repositories, and search interfaces
- Scale: estimated 2,000+ registered data elements, 500+ value domains, 50+ classification schemes

Deliverables:
1. ISO 11179 metamodel implementation:
   - Part 3 — Registry metamodel:
     - Administered items: data elements, value domains, conceptual domains, data element concepts, object classes, properties
     - Registration authority: ResearchLib Metadata Governance Board
     - Registration status lifecycle: Candidate → Recorded → Qualified → Standard → Preferred → Superseded → Retired
     - Identification: unique identifier scheme (namespace:version:element_id)
   - Part 4 — Formulation of data definitions:
     - Definition rules: precise, concise, unambiguous, non-circular, stated as descriptive phrase
     - Template: "{Object Class} {Property} {Representation Term}" (e.g., "Publication Title Text")
     - Definition quality checklist and validation rules
   - Part 5 — Naming and identification:
     - Naming convention: {Object Class}_{Property}_{Representation Term}
     - Synonymous names, context-specific names, abbreviation rules
     - Unique identifier assignment algorithm
   - Part 6 — Registration:
     - Registration workflow: proposal → review → vote → registration → publication
     - Submitting organization tracking
     - Version management for registered items
2. Registry platform implementation:
   - Technology stack:
     - Backend: Python/Django REST API with PostgreSQL
     - Frontend: React-based registry browser and editor
     - Search: Elasticsearch for registry search
     - API: REST + GraphQL for programmatic access
     - Export: ISO 11179 XML, JSON, CSV, RDF/SKOS
   - Core registry features:
     - Data element registration and management
     - Value domain management (enumerated and described)
     - Classification scheme management
     - Relationship management (is-a, has-a, related-to, derived-from)
     - Version history and change tracking
     - Workflow engine for registration lifecycle
   - Integration features:
     - Catalog integration: registered elements feed data catalog field descriptions
     - Validation: registered value domains used for data validation rules
     - Reporting: registered elements mapped to regulatory reporting requirements
     - API: external systems query registry for metadata definitions
3. Data element registration for ResearchLib:
   - Core publication elements (50+):
     - Title, Creator, Subject, Description, Publisher, Date, Type, Format, Identifier, Language, Rights...
     - Each with full ISO 11179 registration: definition, representation, value domain, classification
   - Extended elements by content type:
     - Journal article: journal title, volume, issue, pages, DOI, ISSN, peer review status
     - Dataset: spatial coverage, temporal coverage, methodology, instrument, license
     - Thesis: degree, institution, advisor, committee, defense date
   - Administrative elements:
     - Accession number, cataloging date, modification date, status, holding institution
4. Value domain management:
   - Enumerated value domains:
     - Publication type codes (article, book, thesis, dataset, software, etc.)
     - Language codes (ISO 639-3)
     - Country codes (ISO 3166-1)
     - License types (CC-BY, CC-BY-SA, CC-BY-NC, etc.)
     - Access status (open, embargoed, restricted, closed)
   - Described value domains:
     - Date formats (ISO 8601 profiles)
     - Identifier formats (DOI, ORCID, ISSN, ISBN patterns)
     - Text constraints (character limits, encoding, markup rules)
   - Value domain governance: change control, versioning, deprecation
5. Registry governance and operations:
   - Governance board: composition, meeting cadence, decision process
   - Element proposal process for new data elements from member institutions
   - Harmonization process for overlapping elements across institutions
   - Quality assurance: periodic review of registered elements for accuracy and relevance
   - Training: registry contributor and consumer training programs

Include ISO 11179 XML examples, Django model definitions, API specifications, and registration workflow diagrams.
```

---

### Prompt 4: Metadata Repository Management

```
You are a DAMA-DMBOK2 metadata repository manager. Design and implement the operational metadata repository for ResearchLib.

Context:
- ResearchLib Academic Publications Dataset: ISO 11179 registry built, standards selected, authority control operational
- Repository scope: unified metadata store for 12M publications, serving search, discovery, OAI-PMH, linked data, and analytics
- Architecture: Apache Solr (search), PostgreSQL (structured metadata), Apache Jena (RDF/linked data), Redis (caching)
- Performance requirements: search response <500ms, OAI-PMH harvest <1 hour for full catalog, real-time metadata updates
- Data feeds: 200 institutional repositories via OAI-PMH, CrossRef, ORCID, Unpaywall, Dimensions

Deliverables:
1. Repository architecture and data model:
   - Core metadata store (PostgreSQL):
     - Publication entity: all Dublin Core + MODS elements
     - Person entity: authority-controlled author records
     - Organization entity: ROR-linked institutional records
     - Journal entity: ISSN-linked journal records
     - Subject entity: multi-vocabulary subject assignments
     - Relationship tables: authorship, affiliation, citation, version, supplement
   - Search index (Solr):
     - Index schema: searchable fields, facet fields, sort fields, highlight fields
     - Multilingual analysis: language-specific tokenizers, stemming, synonyms
     - Relevance ranking: field boosting, citation-based authority scoring, recency
   - Linked data store (Apache Jena/Fuseki):
     - RDF graph: publications, persons, organizations, subjects as linked data
     - Named graphs: one per institution for provenance tracking
     - SPARQL endpoint for federated queries
   - Cache layer (Redis):
     - Frequently accessed records, search results, aggregation counts
     - Cache invalidation strategy on metadata updates
2. Metadata ingestion pipeline:
   - OAI-PMH harvester:
     - Harvest from 200 institutional repositories (incremental, based on datestamp)
     - Metadata format negotiation: prefer MODS, fallback to DC
     - Set-based selective harvesting for new/updated records
     - Error handling: retry logic, dead letter queue, institutional notification
   - CrossRef integration:
     - DOI-based metadata enrichment (citation counts, references, Crossmark status)
     - Event data: social media mentions, Wikipedia citations, policy documents
   - ORCID integration:
     - Author profile synchronization
     - Publication claim verification
     - Affiliation history updates
   - Unpaywall integration:
     - Open access status enrichment (gold, green, bronze, hybrid, closed)
     - Full-text URL linking for OA publications
   - Ingestion pipeline:
     - Apache Airflow orchestration: scheduling, monitoring, alerting
     - Metadata normalization: standardize dates, names, identifiers
     - Deduplication: identify and merge duplicate publications across institutions
     - Quality scoring: automated metadata quality assessment for each ingested record
3. Metadata quality management:
   - Quality dimensions for bibliographic metadata:
     - Completeness: mandatory fields populated (title, creator, date, type, identifier)
     - Accuracy: DOI resolves correctly, ORCID matches author, dates are valid
     - Consistency: same publication has consistent metadata across institutional copies
     - Timeliness: metadata updated within 30 days of publication changes
   - Quality scoring algorithm:
     - Element-level scores: each metadata field scored 0-100
     - Record-level score: weighted average of element scores
     - Institutional score: average record quality per institution
     - Overall catalog score: aggregate quality metric
   - Quality improvement workflows:
     - Automated corrections: standardize date formats, normalize names, resolve DOIs
     - Institutional notifications: monthly quality reports with improvement suggestions
     - Crowdsourced corrections: allow researchers to flag and correct their publication metadata
4. Repository performance optimization:
   - Solr optimization:
     - Index partitioning by publication year
     - Warming queries for common searches
     - Distributed search across Solr shards
   - PostgreSQL optimization:
     - Materialized views for common aggregations
     - Partitioning by institution and publication year
     - Connection pooling (PgBouncer)
   - Batch vs real-time processing:
     - Real-time: individual record updates, search index refresh
     - Batch: bulk harvesting, deduplication runs, quality scoring
5. Repository monitoring and operations:
   - Health monitoring: ingestion pipeline status, search latency, storage utilization
   - Alerting: harvest failures, quality score drops, performance degradation
   - Capacity planning: growth projections, storage and compute scaling
   - Disaster recovery: backup strategy, failover procedures, RTO/RPO targets
   - Operational runbooks for common scenarios

Include data model diagrams, Solr schema, Airflow DAG definitions, and monitoring dashboard specifications.
```

---

### Prompt 5: Data Lineage for Metadata

```
You are a DAMA-DMBOK2 data lineage specialist for metadata environments. Implement metadata lineage tracking for ResearchLib.

Context:
- ResearchLib Academic Publications Dataset: metadata flows from 200 institutional repositories through harvesting, normalization, enrichment, and publishing
- Lineage requirement: track the origin, transformations, and usage of every metadata element for every publication
- Regulatory driver: federal grant requires demonstrable provenance for all metadata to ensure research integrity
- Use cases: identify metadata quality issues back to source, verify metadata enrichment accuracy, audit metadata changes

Deliverables:
1. Metadata lineage model:
   - Lineage scope for metadata-about-data:
     - Source lineage: which institution/system originated each metadata element?
     - Transformation lineage: what normalization, enrichment, or corrections were applied?
     - Aggregation lineage: how were duplicate records merged? Which values were preferred?
     - Usage lineage: which search results, reports, or APIs consumed the metadata?
   - Granularity levels:
     - Record-level: entire publication record provenance
     - Element-level: individual metadata field provenance (e.g., this title came from Institution A, this abstract from CrossRef)
     - Value-level: specific value changes over time (audit trail)
   - Lineage metadata model:
     - Entity: metadata record, metadata element, metadata value
     - Activity: harvest, normalize, enrich, merge, correct, publish
     - Agent: system (OAI-PMH harvester, CrossRef API), person (cataloger, researcher)
     - Derivation: element-level source tracking
     - W3C PROV-O ontology alignment
2. Provenance tracking implementation:
   - W3C PROV-O based provenance graph:
     - prov:Entity → metadata records and elements
     - prov:Activity → processing steps (harvest, normalize, enrich, merge)
     - prov:Agent → systems and people performing activities
     - prov:wasDerivedFrom → source-to-target element mapping
     - prov:wasGeneratedBy → activity that created the metadata
     - prov:wasAttributedTo → agent responsible
   - Provenance capture points:
     - Harvest: record source institution, harvest timestamp, protocol, raw response
     - Normalization: record original value, normalized value, normalization rule applied
     - Enrichment: record enrichment source (CrossRef, ORCID), original value, enriched value
     - Deduplication: record all duplicate candidates, merge decision, surviving record
     - Manual correction: record corrector identity, original value, corrected value, justification
   - Provenance storage:
     - Apache Jena named graphs for RDF provenance data
     - PostgreSQL audit tables for relational provenance
     - Provenance API for programmatic access
3. Lineage visualization:
   - Publication metadata lineage view:
     - Interactive graph showing a single publication's metadata journey from source to catalog
     - Element-level drill-down: click any field to see its complete provenance chain
     - Timeline view: metadata changes over time for a publication
   - Institutional lineage view:
     - Aggregate view of all metadata flowing from one institution
     - Quality impact analysis: how do normalization/enrichment steps change quality scores?
   - Pipeline lineage view:
     - End-to-end pipeline visualization: sources → harvesting → processing → catalog → consumers
     - Processing step statistics: records processed, errors, transformations applied
4. Lineage-based quality assurance:
   - Root cause analysis: trace quality issues back to originating institution or processing step
   - Enrichment accuracy audit: verify CrossRef/ORCID enrichment against manual verification sample
   - Deduplication audit: review merge decisions for accuracy, enable unmerge if incorrect
   - Provenance-based trust scoring: metadata from well-maintained sources scores higher
5. Compliance and reporting:
   - Federal grant compliance: provenance reports demonstrating metadata traceability
   - Research integrity: ability to trace any published metadata back to authoritative source
   - Audit readiness: on-demand provenance reports for any publication or metadata element
   - Annual provenance completeness assessment and gap remediation

Include W3C PROV-O RDF examples, provenance graph visualizations, API specifications, and audit report templates.
```
