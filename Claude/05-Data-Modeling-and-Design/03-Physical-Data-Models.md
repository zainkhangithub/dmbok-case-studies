# Physical Data Models
## Chapter 5: Data Modeling and Design — DAMA-DMBOK2

### Case Study: AirRoute Flight Operations Dataset
**Dataset:** AirRoute Flight Operations Dataset (flight schedules, aircraft fleet data, crew assignments, passenger bookings, baggage tracking, maintenance records, fuel consumption, weather data, air traffic control communications across an airline operating 2,500 daily flights)
**Industry:** Aviation / Airlines
**Scenario:** AirRoute Airlines operates 2,500 daily flights with a fleet of 350 aircraft. The airline is migrating from a legacy mainframe-based reservation and operations system to a modern cloud-native platform. Physical data models must be designed to support high-throughput booking transactions, real-time flight operations, crew scheduling optimization, and predictive maintenance — all with strict performance SLAs (booking response < 200ms, flight status updates < 5 seconds).

---

### Prompt 1: Design Physical Database Schema

```
You are a DAMA-DMBOK2 physical database design expert. Design the physical database schema for AirRoute Airlines' core operational systems.

Context:
- AirRoute Flight Operations Dataset: 2,500 daily flights, 350 aircraft, 45 million passengers/year
- Target platform: PostgreSQL for transactional, Snowflake for analytical, Redis for caching
- Performance requirements: booking transactions < 200ms, flight status < 5 seconds, seat inventory real-time
- Availability: 99.99% uptime for booking, 99.999% for flight operations
- Data volumes: 500M bookings/year, 900K flights/year, 2B baggage events/year

Deliverables:
1. Physical schema design for transactional database (PostgreSQL):
   a) Flight Operations schema:
      - flight_schedule (flight_id, route_id, aircraft_id, departure_dt, arrival_dt, status, gate...)
      - route (route_id, origin_airport, dest_airport, distance_nm, flight_time_min...)
      - aircraft (aircraft_id, registration, type_id, config_id, status, last_maintenance_dt...)
      - crew_assignment (assignment_id, flight_id, crew_member_id, role, duty_start, duty_end...)
      - Complete DDL with data types, constraints, defaults, check clauses
   b) Booking/Reservation schema:
      - booking (booking_id, pnr, created_dt, status, channel, total_amount...)
      - passenger (passenger_id, booking_id, first_name, last_name, passport_no, frequent_flyer_id...)
      - ticket (ticket_id, booking_id, passenger_id, fare_class, price, tax...)
      - segment (segment_id, ticket_id, flight_id, seat_id, boarding_seq...)
      - seat_inventory (flight_id, fare_class, available_seats, sold_seats, blocked_seats...)
   c) Baggage schema:
      - baggage_tag (tag_id, passenger_id, flight_id, weight, dimensions, status...)
      - baggage_event (event_id, tag_id, location, event_type, timestamp, device_id...)
2. Indexing strategy:
   - Primary indexes for all tables
   - Secondary indexes based on query patterns:
     - Flight lookup by date + route
     - Booking lookup by PNR
     - Passenger lookup by name + flight
     - Seat availability by flight + fare class
   - Partial indexes for active records only
   - Expression indexes for computed lookups
   - Estimated index sizes and maintenance overhead
3. Partitioning strategy:
   - flight_schedule: range partition by departure_date (monthly)
   - booking: range partition by created_date (quarterly)
   - baggage_event: range partition by event_date (daily, auto-drop after 90 days)
   - Partition maintenance automation
4. Physical storage optimization:
   - Tablespace allocation by I/O profile
   - TOAST configuration for large text/JSON columns
   - Fill factor tuning for high-update tables
   - Compression for historical partitions
5. Data type optimization:
   - UUID vs. BIGSERIAL for primary keys (with analysis)
   - TIMESTAMPTZ for all timestamps (timezone handling)
   - NUMERIC vs. INTEGER for financial calculations
   - JSONB for flexible attributes (ancillary services, preferences)
   - ENUM types for status fields

Include complete DDL scripts, index creation scripts, and partition management procedures.
```

---

### Prompt 2: Optimize for Query Performance

```
You are a database performance optimization expert. Design query-optimized physical models for AirRoute's critical workloads.

Context:
- AirRoute Flight Operations Dataset: critical query patterns with strict SLAs
- Top queries: seat availability search (200ms SLA), flight status lookup (100ms SLA), connection search (500ms SLA), passenger check-in (300ms SLA)
- Peak load: 50,000 concurrent booking sessions, 10,000 queries/second
- Current prototype shows 800ms for seat availability search — 4x too slow

Deliverables:
1. Query pattern analysis and optimization:
   a) Seat availability search:
      - Query: given origin, destination, date range, passenger count → available flights with prices
      - Current bottleneck analysis: table scan on flight_schedule, join to seat_inventory, fare calculation
      - Optimized design:
        - Materialized view: available_flights_mv (pre-joined, pre-aggregated)
        - Covering index for common search patterns
        - Redis cache layer for popular routes
        - Query rewrite recommendations
   b) Flight status lookup:
      - Query: given flight number or PNR → current flight status, gate, delays
      - Optimized design: in-memory cache with pub/sub invalidation
   c) Connection search:
      - Query: given origin, destination, date → all viable connections (1 or 2 stops)
      - Graph-based approach vs. relational approach comparison
      - Pre-computed connection table design
   d) Passenger check-in:
      - Query: update seat assignment, generate boarding pass, update inventory
      - Optimistic concurrency control design
      - Transaction isolation level selection
2. Materialized view strategy:
   - Materialized views identified for performance-critical queries
   - Refresh strategy: incremental vs. full refresh, timing
   - Stale data tolerance by use case
   - Storage overhead vs. performance gain analysis
3. Caching architecture:
   - Redis data model for frequently accessed data:
     - Flight schedule cache (key design, TTL, invalidation)
     - Seat inventory cache (real-time consistency requirements)
     - Fare cache (price change propagation)
   - Cache-aside vs. write-through vs. write-behind patterns
   - Cache warming strategy for schedule changes
   - Cache hit rate targets and monitoring
4. Read replica strategy:
   - Read replicas for reporting and analytics queries
   - Replication lag tolerance by use case
   - Query routing logic (write → primary, read → replica)
   - Replica scaling for peak periods
5. Query monitoring and tuning:
   - Slow query detection and alerting configuration
   - Query plan analysis methodology
   - Index usage monitoring and unused index cleanup
   - Performance regression detection in deployment pipeline

Include EXPLAIN ANALYZE examples for optimized queries and performance benchmarks.
```

---

### Prompt 3: Design for Data Integrity and Concurrency

```
You are a database concurrency and integrity expert. Design data integrity and concurrency controls for AirRoute's booking system.

Context:
- AirRoute Flight Operations Dataset: booking system must handle 50,000 concurrent sessions
- Critical integrity requirement: never oversell seats (double-booking prevention)
- Concurrency scenarios: simultaneous bookings for last seat, concurrent check-in and rebooking, parallel inventory updates
- Must maintain ACID properties while achieving 200ms response time

Deliverables:
1. Seat inventory concurrency control:
   - Problem statement: 100 users simultaneously trying to book the last 5 seats on a flight
   - Solution design:
     - Optimistic locking with version numbers
     - Pessimistic locking scope (row-level on seat_inventory)
     - Reservation hold pattern (temporary seat hold with expiration)
   - Implementation:
     - SELECT ... FOR UPDATE SKIP LOCKED pattern for seat selection
     - Advisory locks for inventory aggregation
     - Deadlock prevention strategies
   - Performance testing: verify 200ms SLA under contention
2. Transaction design patterns:
   - Booking transaction boundary:
     - What's in the transaction (seat hold, pricing, payment authorization)
     - What's outside (email notification, loyalty points, partner notifications)
     - Saga pattern for distributed booking (flight + hotel + car)
   - Check-in transaction:
     - Seat assignment update
     - Boarding pass generation
     - Inventory adjustment
     - Baggage tag creation
   - Transaction timeout and cleanup procedures
3. Referential integrity implementation:
   - Foreign key constraints with appropriate ON DELETE/UPDATE actions
   - Deferred constraints for complex multi-table inserts
   - Application-level integrity checks for cross-database relationships
   - Orphan record detection and cleanup procedures
4. Data consistency across systems:
   - Eventual consistency model for non-critical data (loyalty, notifications)
   - Strong consistency requirements for financial data
   - Consistency monitoring and reconciliation
   - Conflict resolution strategies for concurrent updates
5. Audit and recovery:
   - Audit trail design for all booking changes
   - Point-in-time recovery capability
   - Transaction replay capability
   - Data corruption detection and repair procedures

Include transaction flow diagrams, concurrency test scenarios, and integrity constraint specifications.
```

---

### Prompt 4: Implement Physical Model for Analytics

```
You are a data warehouse physical design expert. Design the analytical physical data model for AirRoute in Snowflake.

Context:
- AirRoute Flight Operations Dataset: need analytical model in Snowflake for BI, revenue management, and operations analytics
- Key analytical workloads: revenue analysis, route profitability, on-time performance, crew utilization, maintenance forecasting
- Data volumes: 5 years of history, 500M bookings, 4.5M flights, 10B baggage events
- Users: 500 analysts and data scientists with self-service analytics needs

Deliverables:
1. Snowflake physical schema design:
   - Dimensional model (star/snowflake schemas):
     a) Revenue Analysis star:
        - Fact: booking_fact (booking_id, revenue, taxes, ancillaries, fare_class, channel, timestamps)
        - Dimensions: dim_route, dim_date, dim_time, dim_passenger, dim_channel, dim_fare_class
     b) Flight Operations star:
        - Fact: flight_operation_fact (flight_id, scheduled_dept, actual_dept, delay_minutes, fuel_consumed, pax_count)
        - Dimensions: dim_aircraft, dim_route, dim_date, dim_crew, dim_weather
     c) Baggage Operations star:
        - Fact: baggage_event_fact (event_id, tag_id, event_type, timestamp, location)
        - Dimensions: dim_flight, dim_airport, dim_date, dim_event_type
   - Snowflake-specific optimizations:
     - Clustering keys for each fact table
     - Micro-partition optimization
     - Search optimization service configuration
2. Snowflake warehouse sizing:
   - Warehouse configurations by workload:
     - ETL warehouse (XL, multi-cluster, auto-suspend)
     - BI query warehouse (Medium, auto-scale)
     - Data science warehouse (Large, longer timeout)
     - Ad hoc warehouse (Small, auto-suspend aggressive)
   - Resource monitor configuration
   - Cost management strategy
3. Data loading design:
   - Batch loading from PostgreSQL (nightly full/incremental)
   - Streaming updates via Snowpipe (real-time flight operations)
   - Historical data loading (5-year backfill strategy)
   - Data validation post-load procedures
4. Performance optimization:
   - Clustering key selection based on query patterns
   - Materialized views for common aggregations
   - Result caching strategy
   - Query profile analysis methodology
5. Access control and governance:
   - Role hierarchy design for 500 users
   - Row-level security for multi-division access
   - Column-level masking for PII (passenger SSN, passport, payment)
   - Data sharing configuration for partner airlines

Include complete Snowflake DDL, warehouse configurations, and Snowpipe setup scripts.
```

---

### Prompt 5: Manage Physical Model Lifecycle

```
You are a database schema lifecycle management expert. Design the physical model lifecycle management process for AirRoute Airlines.

Context:
- AirRoute Flight Operations Dataset: physical models across PostgreSQL (operational), Snowflake (analytical), Redis (cache), MongoDB (document)
- 25 developers making schema changes across environments (dev, test, staging, production)
- Need controlled schema evolution without downtime (zero-downtime deployment requirement)
- Current approach: manual DDL scripts, no version control, no automated migration

Deliverables:
1. Schema version control strategy:
   - Migration tool selection: Flyway vs. Liquibase vs. custom (with recommendation)
   - Migration naming conventions and organization
   - Branching strategy for schema changes (aligned with Git flow)
   - Migration code review process
2. Zero-downtime schema migration patterns:
   - Additive changes (add column, add table): safe patterns
   - Destructive changes (drop column, rename): expand-contract pattern
   - Data type changes: dual-write pattern
   - Large data migrations: online migration with background processing
   - Index creation: CREATE INDEX CONCURRENTLY
   - Each pattern with: implementation steps, rollback plan, validation checks
3. Environment management:
   - Dev → Test → Staging → Production promotion process
   - Environment parity requirements
   - Test data management for non-production environments
   - Schema drift detection and remediation
4. Cross-platform schema coordination:
   - Keeping PostgreSQL and Snowflake schemas in sync
   - Change propagation workflow (operational change → analytical model update)
   - Redis cache schema versioning
   - MongoDB schema validation evolution
5. Schema documentation and metadata:
   - Auto-generated schema documentation
   - Data dictionary synchronization with physical model
   - Change log and release notes
   - Impact analysis for schema changes (affected queries, reports, applications)
   - Schema compliance monitoring (naming conventions, standards adherence)

Include migration script examples, CI/CD pipeline configurations, and schema documentation automation.
```
