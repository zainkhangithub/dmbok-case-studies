# Data Architecture Frameworks
## Chapter 4: Data Architecture — DAMA-DMBOK2

### Case Study: SmartCity IoT Sensor Dataset
**Dataset:** SmartCity IoT Sensor Dataset (traffic sensors, air quality monitors, energy grid meters, water flow sensors, surveillance cameras, citizen mobile app data, emergency response systems across a metropolitan area of 5 million residents with 2 million IoT devices)
**Industry:** Smart City / Government Technology
**Scenario:** SmartCity Metro is a metropolitan government implementing a smart city platform connecting 2 million IoT devices across transportation, utilities, public safety, and citizen services. The city needs a robust data architecture framework to manage diverse data types (streaming sensor data, video feeds, citizen records, GIS data) from multiple departments with different technology stacks, governance requirements, and stakeholder needs.

---

### Prompt 1: Apply TOGAF Framework to Smart City Data Architecture

```
You are a TOGAF-certified enterprise architect specializing in smart city data architecture. Apply the TOGAF Architecture Development Method (ADM) to design SmartCity Metro's data architecture.

Context:
- SmartCity IoT Sensor Dataset: 2 million IoT devices, 5 million residents, real-time streaming data
- Departments: Transportation (traffic, transit), Utilities (water, energy), Public Safety (police, fire, EMS), Citizen Services (permits, complaints, 311)
- Each department has its own IT systems, data silos, and budget
- Data volumes: 50TB daily from IoT sensors, 500TB video data monthly, 10M citizen interactions annually
- Need architecture framework that scales and enables cross-department data sharing

Deliverables:
1. TOGAF ADM application for SmartCity data architecture:
   - Preliminary Phase: architecture principles, governance structure, tools
   - Phase A: Architecture Vision
     - Data architecture vision aligned with SmartCity strategy
     - Stakeholder concerns and requirements
     - Scope and constraints
   - Phase B: Business Architecture
     - Business capabilities requiring data support
     - Cross-department data sharing scenarios
     - Value streams enabled by integrated data
   - Phase C: Information Systems Architecture (Data Architecture)
     - Conceptual data architecture
     - Logical data architecture
     - Data flow architecture
   - Phase D: Technology Architecture
     - IoT data platform technology stack
     - Cloud vs. edge computing architecture
     - Network architecture for IoT data
   - Phase E-H: Opportunities, migration planning, governance, change management
2. Architecture building blocks:
   - IoT Data Ingestion building block (edge gateway, protocol translation, stream processing)
   - Data Lake/Lakehouse building block (raw storage, processing, serving)
   - Real-time Analytics building block (streaming analytics, CEP, dashboards)
   - Data Sharing building block (APIs, data marketplace, open data portal)
   - Data Governance building block (metadata, quality, security, privacy)
3. Architecture repository:
   - Metamodel for smart city data architecture
   - Architecture content framework (artifacts, deliverables, building blocks)
   - Standards information base
   - Reference library
4. Architecture governance using TOGAF:
   - Architecture board structure adapted for government
   - Compliance assessment process for departmental projects
   - Architecture contract templates
   - Dispensation process for non-compliant solutions

Include TOGAF architecture diagrams (context, concept, logical) using standard notation.
```

---

### Prompt 2: Apply Zachman Framework to Data Architecture

```
You are a Zachman Framework specialist. Apply the Zachman Framework to create a comprehensive data architecture for SmartCity Metro.

Context:
- SmartCity IoT Sensor Dataset: multi-department, multi-technology smart city data landscape
- Zachman Framework provides structured approach to describe the enterprise from multiple perspectives
- Need to ensure all stakeholders (mayor, department heads, engineers, operators, citizens) have appropriate architectural views

Deliverables:
1. Zachman Framework matrix populated for SmartCity data:
   - Row 1 — Scope (Executive/Planner perspective):
     - What: Major data subject areas (Traffic, Environment, Energy, Water, Safety, Citizens)
     - How: High-level data processes (Collect, Analyze, Act, Report)
     - Where: Geographic scope and jurisdictions
     - Who: Stakeholder organizations and roles
     - When: Critical events and time horizons
     - Why: Strategic objectives and motivations
   - Row 2 — Business Model (Business Owner perspective):
     - What: Semantic data model (entities, relationships for each domain)
     - How: Business process models with data requirements
     - Where: Data location and distribution requirements
     - Who: Data ownership and stewardship model
     - When: Event-driven architecture triggers
     - Why: Business rules governing data use
   - Row 3 — System Model (Architect perspective):
     - What: Logical data model
     - How: Application architecture with data flows
     - Where: Network and distribution architecture
     - Who: User interface and access architecture
     - When: Processing schedules and triggers
     - Why: Rule engine and policy enforcement architecture
   - Row 4 — Technology Model (Engineer perspective):
     - What: Physical data model
     - How: Technology components and configurations
     - Where: Infrastructure deployment topology
     - Who: Security and access control mechanisms
     - When: Timing and scheduling configurations
     - Why: Rule implementation specifications
   - Row 5 — Detailed Representations (Technician perspective):
     - What: Database DDL, schema definitions
     - How: Program specifications and configurations
     - Where: Network configurations
     - Who: Access control lists and permissions
     - When: Job schedules and cron configurations
     - Why: Rule implementations in code
2. Cross-department data architecture alignment:
   - Common data entities shared across departments
   - Data sharing architecture enabling cross-silo analytics
   - Unified citizen view across all services
3. Framework governance:
   - How to use the framework for architecture reviews
   - Maintaining the framework as a living document
   - Training architects on Zachman application

Include populated framework matrices with specific SmartCity examples for each cell.
```

---

### Prompt 3: Design Data Mesh Architecture

```
You are a data mesh architecture specialist. Design a data mesh architecture for SmartCity Metro's decentralized department structure.

Context:
- SmartCity IoT Sensor Dataset: each department operates semi-autonomously with own budget, IT team, and data
- Centralized data team is a bottleneck: 6-month backlog for data requests
- Departments want self-service data capabilities while city needs cross-departmental analytics
- Data mesh principles align well with government departmental structure

Deliverables:
1. Data mesh architecture design:
   - Domain-oriented data ownership:
     - Transportation domain: traffic data products, transit data products
     - Utilities domain: energy data products, water data products
     - Public Safety domain: incident data products, emergency response data products
     - Citizen Services domain: resident data products, service request data products
     - Environment domain: air quality products, weather data products
   - Data as a product:
     - Data product specification template for smart city data
     - Data product quality SLAs
     - Data product discoverability requirements
     - Data product lifecycle management
   - Self-serve data platform:
     - Platform capabilities: storage, processing, cataloging, quality, security
     - Platform team responsibilities vs. domain team responsibilities
     - Self-service tools for domain teams (data pipeline builders, quality monitors)
     - Platform technology stack recommendations
   - Federated computational governance:
     - Global governance policies (security, privacy, interoperability)
     - Domain-level governance autonomy boundaries
     - Automated governance enforcement via platform
     - Cross-domain governance coordination
2. Data product catalog:
   - 15-20 data products defined with: owner, schema, SLA, access method, documentation
   - Inter-domain data product dependencies mapped
   - Open data products (publicly available)
   - Restricted data products (internal government only)
3. Platform architecture:
   - Infrastructure-as-code templates for domain data platforms
   - Shared services: data catalog, identity management, monitoring, alerting
   - Interoperability standards between domains
   - Cost allocation model (each domain pays for own infrastructure)
4. Migration from centralized to mesh:
   - Assessment of department readiness for data ownership
   - Incremental migration plan (start with 2 pilot domains)
   - Central team transition: from data team to platform team
   - Success criteria for mesh adoption

Include data product specifications, platform architecture diagrams, and migration timeline.
```

---

### Prompt 4: Develop Data Architecture Standards and Patterns

```
You are a data architecture patterns specialist. Develop a comprehensive catalog of architecture standards and patterns for SmartCity Metro.

Context:
- SmartCity IoT Sensor Dataset: diverse data types (streaming, batch, video, GIS, structured, unstructured)
- Multiple departments implementing solutions independently
- Need standardized patterns to ensure consistency, interoperability, and cost efficiency
- Patterns must support both cloud (Azure Government) and edge computing

Deliverables:
1. IoT data architecture patterns:
   a) Edge-to-Cloud Pattern:
      - Edge processing at sensor level (filtering, aggregation)
      - Gateway aggregation and protocol normalization
      - Cloud ingestion and storage
      - When to use: high-volume, low-latency sensor data
   b) Lambda Architecture Pattern:
      - Batch layer for historical analysis
      - Speed layer for real-time dashboards
      - Serving layer for unified queries
      - When to use: mixed real-time and historical analytics needs
   c) Kappa Architecture Pattern:
      - Stream-only processing with replayability
      - When to use: event-driven scenarios (traffic signals, emergency response)
   d) Digital Twin Pattern:
      - Virtual representation of physical city assets
      - Real-time synchronization with IoT sensors
      - Simulation and what-if analysis
      - When to use: infrastructure planning, traffic optimization
2. Data integration patterns:
   a) Event-Driven Integration: for real-time cross-department data sharing
   b) API-Based Integration: for citizen-facing services
   c) Data Virtualization: for federated queries across departments
   d) Bulk Transfer: for large dataset exchanges (GIS, census data)
   - Pattern selection guide based on use case characteristics
3. Data storage patterns:
   a) Time-Series Database: for sensor data (InfluxDB, TimescaleDB)
   b) Spatial Database: for GIS and location data (PostGIS)
   c) Document Store: for citizen records and service requests (MongoDB)
   d) Data Lake: for raw data consolidation (ADLS Gen2)
   e) Data Warehouse: for analytical reporting (Synapse, Snowflake)
   - Storage pattern selection matrix
4. Data security patterns:
   a) Zero-Trust Data Access: for cross-department data sharing
   b) Data Encryption Pipeline: for sensitive citizen data
   c) Anonymization Pipeline: for open data publication
   d) Audit Logging: for accountability and compliance
5. Pattern governance:
   - Pattern catalog management process
   - Pattern adoption tracking
   - Pattern evolution and retirement process
   - Pattern compliance verification

Include architecture diagrams, decision trees, and implementation guides for each pattern.
```
