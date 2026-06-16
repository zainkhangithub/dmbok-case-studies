# NoSQL Data Modeling
## Chapter 5: Data Modeling and Design — DAMA-DMBOK2

### Case Study: GameVerse Player Activity Dataset
**Dataset:** GameVerse Player Activity Dataset (player profiles, game sessions, in-game events, inventory items, social connections, leaderboards, purchase transactions, chat messages across a multiplayer gaming platform with 80 million registered players and 12 million daily active users)
**Industry:** Gaming / Entertainment
**Scenario:** GameVerse operates a multiplayer gaming platform with 80 million players generating 5 billion in-game events daily. The platform requires sub-10ms response times for player profiles, real-time leaderboards, flexible inventory systems (each game has different item schemas), and social graph queries. Traditional RDBMS cannot meet these requirements — NoSQL data modeling across document stores, key-value stores, wide-column stores, and graph databases is needed.

---

### Prompt 1: Design Document Store Data Model

```
You are a NoSQL data modeling expert specializing in document databases. Design a document store data model for GameVerse using MongoDB.

Context:
- GameVerse Player Activity Dataset: 80M players, highly variable game item schemas, nested player data
- Document store use cases: player profiles, game configurations, inventory management, match history
- Requirements: sub-10ms reads for player profile, flexible schema for different game types, efficient updates for inventory changes
- Platform: MongoDB Atlas (cloud-hosted)

Deliverables:
1. Document model design:
   a) Player Profile document:
      ```
      Design the complete document structure including:
      - Core player data (username, email, avatar, registration date)
      - Game-specific profiles (different stats per game)
      - Settings and preferences (nested, game-specific)
      - Achievement collection (embedded vs. referenced — analyze trade-off)
      - Social connections summary (friend count, guild membership)
      ```
      - Embedding vs. referencing decisions with justification
      - Document size management (16MB limit considerations)
   b) Game Session document:
      - Session metadata, participants, events timeline, outcomes
      - Time-series optimization for session events
   c) Player Inventory document:
      - Flexible item schema (different attributes per game and item type)
      - Schema validation rules for each game type
      - Inventory update patterns (add, remove, trade, use)
   d) Game Configuration document:
      - Game rules, maps, seasons, events as documents
      - Version management for game configurations
2. Schema design patterns:
   - Attribute pattern: handling variable item attributes across games
   - Bucket pattern: grouping time-series events for efficient storage
   - Computed pattern: pre-computing leaderboard standings
   - Extended reference pattern: denormalized player summaries in match documents
   - Polymorphic pattern: different game types with different schemas in same collection
3. Indexing strategy:
   - Single field indexes for primary lookups
   - Compound indexes for query patterns
   - Multi-key indexes for array fields (inventory items, achievements)
   - Text indexes for player/guild search
   - Geospatial indexes for location-based matchmaking
   - Wildcard indexes for flexible schema queries
4. Data consistency and transactions:
   - Multi-document transactions for item trades between players
   - Optimistic concurrency for inventory updates
   - Read/write concern configurations by use case
   - Consistency guarantees for purchase transactions
5. Performance optimization:
   - Working set analysis and memory sizing
   - Shard key selection for horizontal scaling
   - Read preference configuration (primary, secondary, nearest)
   - Change streams for real-time notifications

Include complete document schemas in JSON, MongoDB index definitions, and shard key analysis.
```

---

### Prompt 2: Design Key-Value and Wide-Column Models

```
You are a key-value and wide-column database modeling expert. Design data models for GameVerse's high-throughput, low-latency requirements.

Context:
- GameVerse Player Activity Dataset: 12 million DAU, 5 billion events/day, sub-millisecond latency requirements
- Key-value store (Redis): session management, caching, real-time leaderboards, rate limiting
- Wide-column store (Apache Cassandra): event logging, time-series data, player activity history
- These complement MongoDB (primary document store) for specific performance-critical use cases

Deliverables:
1. Redis data model design:
   a) Session management:
      - Key pattern: session:{session_id} → player data hash
      - TTL strategy for session expiration
      - Session lookup by player: player:sessions:{player_id} → set of session_ids
   b) Real-time leaderboard:
      - Sorted sets: leaderboard:{game_id}:{period} → player scores
      - Multi-dimensional leaderboards (by region, by level, by game mode)
      - Leaderboard pagination design
      - Near-real-time score update pipeline
   c) Rate limiting:
      - Sliding window rate limiter using sorted sets
      - Per-player, per-action rate limits
      - Key pattern: ratelimit:{player_id}:{action}
   d) Caching layer:
      - Cache-aside pattern for player profiles
      - Write-through for inventory changes
      - Cache invalidation strategies
      - Cache warming for popular data
   - Memory optimization: key naming, data structure selection, memory policies
2. Cassandra data model design:
   a) Player activity log:
      - Table: player_activity (player_id, activity_date, activity_time, event_type, event_data)
      - Partition key: (player_id, activity_date) — bounded partitions
      - Clustering key: activity_time DESC — most recent first
      - TTL: 365 days for detailed events, aggregated summaries retained permanently
   b) Game event stream:
      - Table: game_events (game_id, event_bucket, event_time, event_type, player_id, event_data)
      - Bucket strategy: hourly buckets to prevent unbounded partitions
      - Write optimization for 5 billion events/day throughput
   c) Player statistics:
      - Table: player_stats (player_id, game_id, stat_name, stat_value)
      - Counter columns for increment-only stats
      - Materialized views for different query patterns
   d) Match history:
      - Table: match_history_by_player (player_id, match_date, match_id, game_id, result, stats)
      - Table: match_history_by_game (game_id, match_date, match_id, participants, result)
      - Query-driven denormalization for both access patterns
3. Data modeling anti-patterns to avoid:
   - Redis: storing large objects, using KEYS command, ignoring memory limits
   - Cassandra: unbounded partitions, secondary indexes on high-cardinality columns, lightweight transactions overuse
4. Consistency and replication:
   - Redis: replication configuration, persistence (RDB/AOF) decisions
   - Cassandra: consistency level selection by operation (ONE, QUORUM, LOCAL_QUORUM)
   - Cross-datacenter replication strategy
5. Capacity planning:
   - Redis: memory calculations for 12M concurrent sessions
   - Cassandra: disk, memory, CPU sizing for 5B events/day
   - Growth projections and scaling triggers

Include Redis commands for each data structure, Cassandra CQL DDL, and capacity calculation spreadsheets.
```

---

### Prompt 3: Design Graph Database Model

```
You are a graph database modeling expert. Design a graph data model for GameVerse's social and relationship-heavy features.

Context:
- GameVerse Player Activity Dataset: social features include friends, guilds/clans, messaging, matchmaking, content sharing, player reputation
- Need to answer questions like: "find friends of friends who play the same game", "recommend guilds based on social connections", "detect cheating rings"
- Platform: Neo4j (graph database)
- 80 million player nodes, average 50 connections per player = 2 billion relationships

Deliverables:
1. Graph model design:
   - Node types (labels):
     - Player: properties (player_id, username, level, region, created_date, last_active)
     - Guild: properties (guild_id, name, game_id, created_date, member_count)
     - Game: properties (game_id, name, genre, release_date)
     - Match: properties (match_id, game_id, start_time, duration, mode)
     - Item: properties (item_id, name, type, rarity, game_id)
   - Relationship types:
     - FRIENDS_WITH (since, interaction_count, last_interaction)
     - MEMBER_OF (role: leader/officer/member, joined_date)
     - PLAYED (game, hours_played, skill_level)
     - PARTICIPATED_IN (match, result, score, team)
     - TRADED_WITH (item, timestamp, direction)
     - BLOCKED (reason, timestamp)
     - REPORTED (reason, timestamp, status)
2. Graph query patterns:
   a) Social recommendations:
      - "Players who your friends play with but you don't know yet"
      - Cypher query design and optimization
   b) Guild recommendations:
      - "Guilds that have multiple of your friends and play your preferred games"
      - Collaborative filtering on graph
   c) Matchmaking optimization:
      - "Find balanced teams considering skill level and social connections"
      - Graph-based team formation algorithm
   d) Fraud/cheat detection:
      - "Find clusters of players who frequently trade items and have similar play patterns"
      - Community detection algorithms (Louvain, Label Propagation)
   e) Influence analysis:
      - "Who are the most influential players in a game's community?"
      - PageRank and betweenness centrality calculations
3. Graph data modeling patterns:
   - Intermediate node pattern (for rich relationships like trades with multiple attributes)
   - Timeline tree pattern (for temporal social interactions)
   - Linked list pattern (for message threads)
   - Hyperedge pattern (for multi-player match relationships)
4. Performance optimization:
   - Index design for node lookups
   - Relationship direction optimization
   - Subgraph projection for analytics
   - Memory configuration for 2 billion relationships
   - Query plan analysis and optimization
5. Graph-relational integration:
   - Data synchronization between MongoDB and Neo4j
   - Which data lives in graph vs. document store
   - Consistency management between stores
   - Polyglot persistence architecture overview

Include Cypher queries, graph model diagrams, and performance benchmarks.
```

---

### Prompt 4: Design Multi-Model Data Architecture

```
You are a polyglot persistence architect. Design the multi-model data architecture showing how all database types work together for GameVerse.

Context:
- GameVerse Player Activity Dataset: using MongoDB (documents), Redis (cache/leaderboards), Cassandra (events), Neo4j (social graph)
- Need a cohesive architecture where data flows correctly between all four databases
- Consistency, synchronization, and operational management across database types are key challenges

Deliverables:
1. Multi-model architecture design:
   - Data domain to database mapping:
     | Domain | Primary Store | Secondary Store | Cache |
     | Player Profile | MongoDB | Neo4j (social graph) | Redis |
     | Game Events | Cassandra | MongoDB (aggregated) | - |
     | Inventory | MongoDB | - | Redis |
     | Social Graph | Neo4j | MongoDB (denormalized) | Redis |
     | Leaderboards | Redis | Cassandra (history) | - |
     | Match History | Cassandra | MongoDB (summaries) | Redis |
   - Data flow architecture between stores
   - Consistency model for each data domain
2. Data synchronization patterns:
   - MongoDB Change Streams → Kafka → Neo4j (social data sync)
   - MongoDB Change Streams → Redis (cache invalidation)
   - Cassandra → Kafka → MongoDB (event aggregation)
   - Redis → Cassandra (leaderboard snapshot persistence)
   - Sync failure handling and reconciliation
3. Unified data access layer:
   - API design that abstracts underlying database complexity
   - Query routing: which database to query for each use case
   - Fallback strategies: if one database is unavailable
   - Connection pooling and resource management across 4 databases
4. Operational management:
   - Monitoring across all database types (unified dashboard)
   - Backup and recovery strategy per database
   - Scaling strategy per database type
   - Disaster recovery with multi-database consistency
5. Data modeling governance for multi-model:
   - Model documentation standards across database types
   - Change management when schema changes affect multiple databases
   - Testing strategy for multi-database consistency
   - Data modeling skills requirements (team needs expertise across all 4 types)

Include architecture diagrams, data flow specifications, and operational runbooks.
```

---

### Prompt 5: Migrate and Evolve NoSQL Models

```
You are a NoSQL schema evolution specialist. Design schema evolution and migration strategies for GameVerse's NoSQL databases.

Context:
- GameVerse Player Activity Dataset: NoSQL schemas need to evolve as games are updated, new features launch, and player behavior changes
- Schema changes happen frequently: 2-3 game updates per month, each potentially changing data structures
- Unlike RDBMS, NoSQL databases handle schema changes differently — need specific strategies for each database type
- Zero downtime requirement: 12 million DAU cannot experience service interruptions

Deliverables:
1. MongoDB schema evolution:
   - Schema versioning strategy:
     - Version field in documents
     - Lazy migration pattern (migrate on read)
     - Eager migration pattern (background migration)
     - When to use each approach
   - Schema validation evolution:
     - Adding new required fields (with defaults)
     - Changing field types (dual-field strategy)
     - Restructuring embedded documents
     - Adding/removing array elements
   - Data migration tooling:
     - Migration script framework
     - Rollback capability for failed migrations
     - Migration testing in staging environment
     - Migration monitoring and progress tracking
2. Cassandra schema evolution:
   - Safe operations: ADD column, CREATE TABLE, CREATE INDEX
   - Unsafe operations: DROP column, ALTER type (workarounds)
   - Table evolution patterns:
     - Adding new query patterns (new denormalized table)
     - Backfilling new tables from existing data
     - Table retirement process
   - Compaction strategy during migrations
3. Redis data model evolution:
   - Key naming evolution (namespace changes)
   - Data structure migration (e.g., hash to sorted set)
   - Cache warming after schema changes
   - TTL adjustments for evolved keys
4. Neo4j graph evolution:
   - Adding new node labels and relationship types
   - Property additions and modifications
   - Relationship restructuring
   - Index evolution (native vs. full-text indexes)
   - Constraint changes (uniqueness, existence)
5. Cross-database coordinated evolution:
   - When a game update requires changes across MongoDB + Redis + Cassandra
   - Coordinated rollout strategy
   - Feature flags for gradual schema transition
   - Monitoring for schema version consistency across databases
   - Rollback orchestration across multiple databases

Include migration script examples, rollout procedures, and monitoring configurations for each database type.
```
