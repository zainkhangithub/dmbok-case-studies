# Data Flow Design
## Chapter 4: Data Architecture — DAMA-DMBOK2

### Case Study: LogiTrack Shipping & Logistics Dataset
**Dataset:** LogiTrack Shipping & Logistics Dataset (shipment records, tracking events, carrier data, route optimization, warehouse operations, customs declarations, customer delivery preferences across a global logistics company handling 15 million packages daily)
**Industry:** Logistics / Supply Chain
**Scenario:** LogiTrack is a global logistics company processing 15 million packages daily across 180 countries. Data flows through origin pickup, sorting, transit, customs, last-mile delivery, and proof-of-delivery. Current data flows are undocumented, resulting in tracking gaps (8% of packages lose visibility mid-transit), delayed customs clearances, and inability to provide real-time ETAs. A comprehensive data flow redesign is needed for operational efficiency and customer experience improvement.

---

### Prompt 1: Map Current State Data Flows

```
You are a DAMA-DMBOK2 data flow architect specializing in logistics. Map the complete current-state data flows for LogiTrack.

Context:
- LogiTrack Shipping & Logistics Dataset: 15 million packages/day, 180 countries, origin-to-delivery tracking
- Systems: WMS (3 different platforms), TMS (2 platforms), customs broker system, carrier APIs (200+ carriers), customer portal, mobile driver apps, IoT tracking devices
- Known issues: 8% tracking gap rate, 12-hour average delay in customs data exchange, 3 different shipment ID formats across regions

Deliverables:
1. End-to-end data flow mapping:
   - Shipment lifecycle data flow: booking → pickup → sort → transit → customs → delivery → POD
   - At each stage: data created, data consumed, data transformed, systems involved
   - Data latency at each flow point (real-time, minutes, hours, batch)
   - Data volume and velocity at each flow point
2. System-to-system data flow inventory:
   - Source system → target system → data elements → frequency → mechanism (API, file, DB link, manual)
   - Integration technology at each flow (REST API, EDI, SFTP, message queue, manual entry)
   - Data transformation rules applied at each flow
   - Error handling and retry mechanisms (or lack thereof)
3. Data flow gap analysis:
   - Where tracking visibility is lost (the 8% gap root cause analysis)
   - Data latency bottlenecks (12-hour customs delay investigation)
   - Data format inconsistencies across regions (3 ID format problem)
   - Single points of failure in data flows
   - Undocumented or manual data flows
4. Cross-border data flow complexities:
   - Data flows for international shipments (additional customs, compliance steps)
   - Country-specific data requirements (pre-arrival declarations, tax calculations)
   - Data sovereignty constraints (where data can be processed/stored)
5. Data flow quality assessment:
   - Reliability metrics for each data flow (uptime, error rate, data loss rate)
   - Performance metrics (throughput, latency)
   - Data quality at each flow point (completeness, accuracy, timeliness)
   - Cost of current data flow operations

Include detailed data flow diagrams (DFDs) at context, level 0, and level 1 for each major process.
```

---

### Prompt 2: Design Target State Data Flows

```
You are a data flow design architect for logistics. Design the target state data flow architecture for LogiTrack.

Context:
- LogiTrack Shipping & Logistics Dataset: redesigning data flows for real-time visibility, zero tracking gaps, and automated customs processing
- Target state requirements: real-time tracking (< 30 second latency), 99.99% tracking continuity, automated customs pre-clearance, predictive ETA within 15-minute accuracy
- Technology direction: event-driven architecture, cloud-native, API-first design
- Must support 15M packages/day with 3x growth projected over 5 years

Deliverables:
1. Target state data flow architecture:
   - Event-driven data flow design:
     - Event taxonomy: 50+ shipment events defined (booked, picked_up, sorted, departed, arrived, customs_submitted, customs_cleared, out_for_delivery, delivered, etc.)
     - Event schema standardization (CloudEvents specification)
     - Event routing and choreography patterns
     - Event sourcing for complete shipment history
   - Real-time tracking data flow:
     - IoT device → edge processing → event stream → tracking service → customer notification
     - < 30 second end-to-end latency design
     - Tracking gap elimination through redundant data sources
   - Customs data flow automation:
     - Pre-arrival customs declaration auto-generation
     - Customs authority API integration (CBP, EU customs, etc.)
     - Document digitization and classification pipeline
     - Automated duty/tax calculation data flow
2. Data flow patterns for logistics:
   - Hub-and-spoke pattern: central event bus connecting all systems
   - Saga pattern: long-running shipment lifecycle as a distributed transaction
   - CQRS pattern: separate read/write models for tracking queries vs. operational updates
   - Outbox pattern: reliable event publishing from transactional systems
3. Data flow specifications:
   - API contracts for each major data flow (OpenAPI specifications)
   - Event schemas for each event type (JSON Schema/Avro)
   - Data transformation rules at each integration point
   - Error handling and dead letter queue patterns
4. Scalability and resilience:
   - Data flow capacity planning for 45M packages/day (3x growth)
   - Multi-region data flow deployment for global coverage
   - Disaster recovery for data flows (RPO and RTO targets)
   - Circuit breaker and bulkhead patterns for resilient data flows
5. Migration from current to target data flows:
   - Phased migration plan (strangler fig pattern for legacy replacement)
   - Parallel run strategy for critical data flows
   - Data flow testing and validation approach
   - Rollback procedures for each migration phase

Include data flow architecture diagrams, event schema definitions, and API specifications.
```

---

### Prompt 3: Implement Real-Time Data Streaming

```
You are a real-time data streaming architect. Design and implement real-time data streaming for LogiTrack's package tracking system.

Context:
- LogiTrack Shipping & Logistics Dataset: 15M packages daily, each generating 10-15 tracking events = 150-225M events/day
- Current: batch processing with 4-hour update cycles
- Target: real-time streaming with < 30 second latency
- Sources: IoT GPS devices, scanner guns, mobile apps, carrier APIs, customs systems
- Consumers: customer tracking portal, operations dashboard, predictive analytics, customs automation

Deliverables:
1. Streaming architecture design:
   - Event ingestion layer:
     - IoT device data ingestion (MQTT → Kafka bridge)
     - Scanner/mobile app event ingestion (REST → Kafka)
     - Carrier API polling and webhook ingestion
     - Event validation and enrichment at ingestion
   - Stream processing layer:
     - Real-time event correlation (linking events to shipments)
     - Tracking gap detection (expected event not received within threshold)
     - ETA prediction pipeline (ML model scoring on event streams)
     - Customs pre-clearance trigger processing
   - Event distribution layer:
     - Customer notification service (push, SMS, email triggers)
     - Operations alerting (exception-based alerts)
     - Analytics streaming (real-time dashboards)
     - Event replay capability for debugging and analytics
2. Technology stack specifications:
   - Apache Kafka: cluster sizing for 225M events/day
   - Apache Flink or Kafka Streams: stream processing specifications
   - Schema Registry: event schema management
   - Kafka Connect: source and sink connector configurations
   - Monitoring: Kafka monitoring and alerting setup
3. Data streaming governance:
   - Event schema evolution strategy (backward/forward compatibility)
   - Event quality monitoring (completeness, timeliness, accuracy)
   - Consumer group management and access control
   - Event retention policies (how long events stay in topics)
4. Edge computing integration:
   - Edge processing at sorting facilities (local event processing)
   - Edge-to-cloud data synchronization
   - Offline capability for areas with poor connectivity
   - Edge device management and monitoring
5. Operational excellence:
   - Streaming pipeline monitoring and alerting
   - Capacity planning and auto-scaling
   - Disaster recovery for streaming infrastructure
   - Performance testing methodology (load testing 225M events/day)

Include Kafka topic designs, Flink job specifications, and monitoring dashboard designs.
```

---

### Prompt 4: Govern and Optimize Data Flows

```
You are a data flow governance and optimization specialist. Design governance and continuous optimization for LogiTrack's data flows.

Context:
- LogiTrack Shipping & Logistics Dataset: redesigned data flows now operational for 6 months
- 500+ data flows across the enterprise
- Need to govern new data flow creation, monitor existing flows, and optimize performance
- Data flow issues still cause 2% tracking gaps (improved from 8% but target is <0.1%)

Deliverables:
1. Data flow governance framework:
   - Data flow catalog: registry of all 500+ data flows with metadata
     - Source, target, data elements, frequency, SLA, owner, criticality
   - Data flow lifecycle management:
     - Proposal and design review process
     - Implementation and testing standards
     - Deployment and monitoring requirements
     - Retirement and decommissioning process
   - Data flow change management:
     - Impact analysis for flow changes
     - Version control for flow configurations
     - Approval workflow for flow modifications
2. Data flow monitoring and SLA management:
   - SLA definition for each data flow:
     - Availability target (99.9%, 99.99%)
     - Latency target (real-time, near-real-time, batch)
     - Throughput target (events/second, records/hour)
     - Data quality target (completeness, accuracy)
   - Monitoring dashboard:
     - Real-time flow health indicators
     - SLA compliance tracking
     - Error rate and pattern analysis
     - Capacity utilization and trending
   - Alerting and incident management:
     - Automated alerts for SLA breaches
     - Incident response procedures by severity
     - Root cause analysis templates
3. Data flow optimization:
   - Performance optimization:
     - Bottleneck identification methodology
     - Latency reduction techniques
     - Throughput optimization strategies
     - Resource utilization optimization
   - Cost optimization:
     - Data flow cost allocation model
     - Optimization opportunities (compression, filtering, batching)
     - Cloud cost management for streaming infrastructure
   - Quality optimization:
     - Root cause analysis for remaining 2% tracking gap
     - Data quality injection points in data flows
     - Automated quality remediation at flow level
4. Data flow documentation:
   - Automated data lineage from flow metadata
   - Flow dependency mapping and impact analysis
   - Flow documentation standards and templates
   - Self-updating documentation from flow metadata
5. Continuous improvement:
   - Monthly data flow performance review process
   - Quarterly architecture review for flow optimization
   - Technology refresh assessment
   - Innovation pipeline for new flow capabilities

Include data flow catalog templates, SLA definition frameworks, and optimization playbooks.
```
