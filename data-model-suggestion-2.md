# Data Model Suggestion 2: Event-Sourced / Audit-First (CQRS)

> Project: Business Process Automation · Created: 2026-05-12

## Philosophy

The event-sourced model treats every state change in the system as an immutable, append-only event. Rather than storing the "current state" of a workflow execution or process instance in mutable rows, the system records the full sequence of events that produced that state. Current state is reconstructed by replaying events, and purpose-built read models (materialised views) are maintained for efficient querying. This is the Command Query Responsibility Segregation (CQRS) pattern.

This is precisely how Camunda 8's Zeebe engine works internally: every process state transition is appended to a partitioned event log, and the current state is reconstructed by replaying events into an internal key-value store. Temporal's durable execution model uses the same principle -- every workflow step is persisted as an event in an Event History, and if a worker crashes, Temporal replays the event history on a new worker to resume from exactly where it left off. The approach is also foundational to process mining, where the IEEE 1849 XES standard defines event streams as the canonical representation of process behaviour.

An event-sourced BPA platform has a natural advantage in three areas that competitors struggle with: (1) complete audit trails are a side effect of the architecture rather than a bolt-on feature; (2) process mining is trivial because the event store IS the event log; and (3) temporal queries ("what was the state of this process instance at 3pm last Tuesday?") are answered by replaying events up to a point in time rather than requiring bi-temporal tables.

**Best for:** Organisations requiring immutable audit trails, full temporal queryability, built-in process mining capability, and AI-native adaptive optimisation based on historical event patterns.

**Trade-offs:**
- (+) Complete, immutable audit trail is intrinsic to the architecture -- not an afterthought
- (+) Process mining is free: the event store IS the XES-compatible event log
- (+) Temporal queries ("state at time T") are trivial via event replay
- (+) Event replay enables exact reproduction of any past state for debugging or compliance
- (+) Natural fit for AI-driven pattern detection across historical event sequences
- (-) Read performance depends on materialised view freshness; eventual consistency for read models
- (-) Event schema evolution requires careful versioning (upcasting) to avoid breaking replay
- (-) Higher storage requirements than mutable-state models (all events are retained)
- (-) More complex to implement correctly; requires understanding of event sourcing patterns
- (-) Ad-hoc queries against current state require read models, not direct table queries

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| BPMN 2.0 (ISO/IEC 19510:2013) | Process definitions stored in a command-side table; process execution modelled as a stream of BPMN lifecycle events (instance.created, task.activated, gateway.evaluated, etc.) |
| DMN 1.3 (OMG) | Decision evaluations emitted as `decision.evaluated` events with input/output snapshots |
| IEEE 1849-2023 (XES) | The event store is natively XES-compatible; each event maps directly to an XES event entry with concept:name, lifecycle:transition, time:timestamp, and org:resource |
| CloudEvents v1.0 (CNCF) | All events in the store conform to CloudEvents envelope (specversion, type, source, id, time, data) enabling direct export to external event buses |
| Temporal Durable Execution | Architecture mirrors Temporal's event history pattern for fault-tolerant workflow replay |
| GDPR (EU 2016/679) | Crypto-shredding for PII: personal data encrypted with per-subject keys; key deletion achieves "right to erasure" without mutating the immutable log |

---

## Event Store (Write Side)

```sql
-- ============================================================
-- IMMUTABLE EVENT STORE
-- This is the single source of truth for the entire system.
-- All other tables are derived (materialised) read models.
-- ============================================================

CREATE TABLE events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    stream_id       UUID NOT NULL,                       -- aggregate root ID (workflow, process instance, agent, etc.)
    stream_type     TEXT NOT NULL,                       -- workflow_execution, process_instance, ai_agent_execution, credential, etc.
    event_type      TEXT NOT NULL,                       -- e.g., "workflow.execution.started", "process.task.completed"
    event_version   INTEGER NOT NULL DEFAULT 1,          -- schema version for upcasting
    sequence_number BIGINT NOT NULL,                     -- per-stream ordering
    tenant_id       UUID NOT NULL,
    
    -- CloudEvents-compatible envelope
    ce_source       TEXT NOT NULL,                       -- CloudEvents: source (e.g., "/tenants/{id}/workflows/{id}")
    ce_type         TEXT NOT NULL,                       -- CloudEvents: type (same as event_type)
    ce_time         TIMESTAMPTZ NOT NULL DEFAULT now(),  -- CloudEvents: time
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    
    -- Event payload
    data            JSONB NOT NULL,                      -- event-specific payload
    metadata        JSONB NOT NULL DEFAULT '{}',         -- correlation IDs, causation chain, user/agent identity
    
    -- Crypto-shredding support (GDPR)
    encryption_key_id TEXT,                              -- reference to per-subject encryption key; NULL = unencrypted
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    UNIQUE (stream_id, sequence_number)
);

-- Append-only enforcement: no UPDATE or DELETE via trigger
-- (Application layer also enforces, but defence-in-depth)

-- Partitioned by month for scalable storage and retention
-- In production, use: PARTITION BY RANGE (created_at)

CREATE INDEX idx_events_stream ON events(stream_id, sequence_number);
CREATE INDEX idx_events_type ON events(event_type, created_at);
CREATE INDEX idx_events_tenant ON events(tenant_id, created_at);
CREATE INDEX idx_events_ce_type ON events(ce_type, ce_time);

-- ============================================================
-- EVENT STREAM METADATA
-- Tracks known aggregate roots and their current version
-- ============================================================

CREATE TABLE event_streams (
    stream_id       UUID PRIMARY KEY,
    stream_type     TEXT NOT NULL,
    tenant_id       UUID NOT NULL,
    current_version BIGINT NOT NULL DEFAULT 0,           -- last sequence_number; used for optimistic concurrency
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_event_streams_tenant ON event_streams(tenant_id, stream_type);

-- ============================================================
-- SNAPSHOTS
-- Periodic state snapshots to avoid replaying full history
-- ============================================================

CREATE TABLE snapshots (
    stream_id       UUID NOT NULL REFERENCES event_streams(stream_id),
    version         BIGINT NOT NULL,                     -- sequence_number at snapshot time
    state           JSONB NOT NULL,                      -- serialised aggregate state
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, version)
);
```

### Example Event Types and Payloads

```sql
-- Example: Workflow execution started
-- event_type: 'workflow.execution.started'
-- data: {
--   "workflow_id": "...",
--   "workflow_version": 3,
--   "trigger_type": "webhook",
--   "trigger_data": { "body": {...}, "headers": {...} }
-- }

-- Example: Node execution completed
-- event_type: 'workflow.node.completed'
-- data: {
--   "node_id": "...",
--   "node_type": "action",
--   "connector_slug": "slack",
--   "action_key": "send_message",
--   "input": { "channel": "#ops", "text": "Invoice approved" },
--   "output": { "ts": "1234567890.123456", "ok": true },
--   "duration_ms": 342
-- }

-- Example: BPMN process token moved
-- event_type: 'process.token.moved'
-- data: {
--   "from_element": "review-task",
--   "to_element": "approval-gateway",
--   "variables_changed": { "approved": true, "reviewer": "jane@acme.com" }
-- }

-- Example: AI agent reasoning step
-- event_type: 'agent.reasoning.step'
-- data: {
--   "step_number": 3,
--   "step_type": "action",
--   "thought": "The invoice amount exceeds the auto-approval threshold. I need to check the PO.",
--   "tool_call": { "connector": "sap", "action": "get_purchase_order", "input": {"po_number": "PO-2026-1234"} },
--   "tool_result": { "amount": 45000, "status": "approved", "vendor": "Acme Corp" },
--   "tokens_used": 847
-- }

-- Example: Credential rotated (GDPR-relevant)
-- event_type: 'credential.rotated'
-- data: {
--   "connector_slug": "salesforce",
--   "auth_type": "oauth2",
--   "reason": "token_expired"
-- }
-- encryption_key_id: 'key-tenant-abc-cred-xyz'  -- encrypted; deletable for GDPR
```

---

## Command-Side Tables (Definitions & Configuration)

```sql
-- ============================================================
-- COMMAND-SIDE TABLES
-- These are mutable configuration tables, NOT derived from events.
-- They store definitions, templates, and settings that are
-- referenced when processing commands.
-- ============================================================

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free',
    settings        JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    display_name    TEXT NOT NULL,
    password_hash   TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tenant_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            TEXT NOT NULL DEFAULT 'viewer',
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, user_id)
);

CREATE TABLE workflow_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',
    current_version INTEGER NOT NULL DEFAULT 1,
    trigger_type    TEXT NOT NULL,
    trigger_config  JSONB NOT NULL DEFAULT '{}',
    definition      JSONB NOT NULL,                     -- full node graph (nodes + edges)
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE process_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,
    name            TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    bpmn_xml        TEXT NOT NULL,
    dmn_xml         TEXT,                                -- optional linked DMN definition
    deployed_by     UUID NOT NULL REFERENCES users(id),
    deployed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, key, version)
);

CREATE TABLE connector_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug            TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    auth_type       TEXT NOT NULL,
    openapi_spec    TEXT,
    config_schema   JSONB NOT NULL DEFAULT '{}',
    category        TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE connector_actions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    connector_id    UUID NOT NULL REFERENCES connector_definitions(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,
    name            TEXT NOT NULL,
    input_schema    JSONB NOT NULL DEFAULT '{}',
    output_schema   JSONB NOT NULL DEFAULT '{}',
    action_type     TEXT NOT NULL DEFAULT 'action',
    UNIQUE (connector_id, key)
);

CREATE TABLE credentials (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    connector_id    UUID NOT NULL REFERENCES connector_definitions(id),
    name            TEXT NOT NULL,
    encrypted_data  BYTEA NOT NULL,
    created_by      UUID NOT NULL REFERENCES users(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ai_agent_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    model_provider  TEXT NOT NULL,
    model_name      TEXT NOT NULL,
    system_prompt   TEXT NOT NULL,
    temperature     NUMERIC(3,2) NOT NULL DEFAULT 0.7,
    tools           UUID[],
    policy_guardrails JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Encryption key registry for crypto-shredding (GDPR)
CREATE TABLE encryption_keys (
    key_id          TEXT PRIMARY KEY,                    -- e.g., "key-tenant-abc-user-xyz"
    subject_type    TEXT NOT NULL,                       -- user, credential, tenant
    subject_id      UUID NOT NULL,
    encrypted_key   BYTEA NOT NULL,                     -- the data encryption key, wrapped by a master key
    is_active       BOOLEAN NOT NULL DEFAULT true,      -- set to false for "right to erasure"
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    deleted_at      TIMESTAMPTZ                          -- when key was shredded
);

CREATE INDEX idx_encryption_keys_subject ON encryption_keys(subject_type, subject_id);
```

---

## Read Models (Query Side — Materialised from Events)

```sql
-- ============================================================
-- READ MODELS (MATERIALISED PROJECTIONS)
-- These tables are rebuilt from the event store.
-- They can be dropped and reconstructed at any time.
-- They are optimised for specific query patterns.
-- ============================================================

-- ── Current Workflow Execution State ──────────────────────

CREATE TABLE rm_workflow_executions (
    execution_id    UUID PRIMARY KEY,
    workflow_id     UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    workflow_name   TEXT NOT NULL,
    status          TEXT NOT NULL,                       -- running, completed, failed, cancelled
    trigger_type    TEXT NOT NULL,
    node_count      INTEGER NOT NULL DEFAULT 0,
    nodes_completed INTEGER NOT NULL DEFAULT 0,
    nodes_failed    INTEGER NOT NULL DEFAULT 0,
    current_node    TEXT,                                -- name of currently executing node
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    duration_ms     BIGINT,
    error_message   TEXT,
    last_event_at   TIMESTAMPTZ NOT NULL,               -- for staleness detection
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()   -- when this projection was last updated
);

CREATE INDEX idx_rm_wf_exec_tenant_status ON rm_workflow_executions(tenant_id, status);
CREATE INDEX idx_rm_wf_exec_workflow ON rm_workflow_executions(workflow_id);
CREATE INDEX idx_rm_wf_exec_started ON rm_workflow_executions(started_at DESC);

-- ── Current Process Instance State ───────────────────────

CREATE TABLE rm_process_instances (
    instance_id     UUID PRIMARY KEY,
    definition_id   UUID NOT NULL,
    definition_key  TEXT NOT NULL,
    tenant_id       UUID NOT NULL,
    business_key    TEXT,
    status          TEXT NOT NULL,
    active_elements TEXT[] NOT NULL DEFAULT '{}',        -- BPMN element IDs with active tokens
    variables       JSONB NOT NULL DEFAULT '{}',
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    duration_ms     BIGINT,
    incident_count  INTEGER NOT NULL DEFAULT 0,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_proc_inst_tenant_status ON rm_process_instances(tenant_id, status);
CREATE INDEX idx_rm_proc_inst_definition ON rm_process_instances(definition_id);
CREATE INDEX idx_rm_proc_inst_business_key ON rm_process_instances(tenant_id, business_key);

-- ── Open User Tasks ──────────────────────────────────────

CREATE TABLE rm_open_tasks (
    task_id         UUID PRIMARY KEY,
    instance_id     UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    task_name       TEXT NOT NULL,
    assignee_id     UUID,
    candidate_group TEXT,
    priority        INTEGER NOT NULL DEFAULT 50,
    due_date        TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_open_tasks_assignee ON rm_open_tasks(assignee_id);
CREATE INDEX idx_rm_open_tasks_tenant ON rm_open_tasks(tenant_id);

-- ── AI Agent Execution Summary ───────────────────────────

CREATE TABLE rm_agent_executions (
    execution_id    UUID PRIMARY KEY,
    agent_id        UUID NOT NULL,
    agent_name      TEXT NOT NULL,
    tenant_id       UUID NOT NULL,
    status          TEXT NOT NULL,
    goal            TEXT NOT NULL,
    step_count      INTEGER NOT NULL DEFAULT 0,
    tool_calls      INTEGER NOT NULL DEFAULT 0,
    total_tokens    INTEGER NOT NULL DEFAULT 0,
    total_cost_usd  NUMERIC(10,6) NOT NULL DEFAULT 0,
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    duration_ms     BIGINT,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_agent_exec_tenant ON rm_agent_executions(tenant_id);
CREATE INDEX idx_rm_agent_exec_agent ON rm_agent_executions(agent_id);

-- ── Process Mining View (XES-Compatible) ─────────────────
-- This read model transforms raw events into XES-structured
-- traces for process mining analysis.

CREATE TABLE rm_mining_traces (
    trace_id        UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    log_source      TEXT NOT NULL,                       -- "workflow" or "bpmn_process"
    source_id       UUID NOT NULL,                       -- workflow_id or definition_id
    case_id         TEXT NOT NULL,                       -- stream_id cast as case identifier
    tenant_id       UUID NOT NULL,
    started_at      TIMESTAMPTZ NOT NULL,
    completed_at    TIMESTAMPTZ,
    variant_hash    TEXT,                                -- hash of activity sequence for variant grouping
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_mining_traces_source ON rm_mining_traces(source_id);
CREATE INDEX idx_rm_mining_traces_variant ON rm_mining_traces(variant_hash);

CREATE TABLE rm_mining_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trace_id        UUID NOT NULL REFERENCES rm_mining_traces(trace_id) ON DELETE CASCADE,
    activity_name   TEXT NOT NULL,                       -- XES concept:name
    lifecycle       TEXT NOT NULL DEFAULT 'complete',    -- XES lifecycle:transition
    resource        TEXT,                                -- XES org:resource
    timestamp       TIMESTAMPTZ NOT NULL,                -- XES time:timestamp
    attributes      JSONB NOT NULL DEFAULT '{}',
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_mining_events_trace ON rm_mining_events(trace_id);
CREATE INDEX idx_rm_mining_events_activity ON rm_mining_events(activity_name);
CREATE INDEX idx_rm_mining_events_timestamp ON rm_mining_events(timestamp);

-- ── Workflow Performance Dashboard ───────────────────────

CREATE TABLE rm_workflow_stats (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL,
    tenant_id       UUID NOT NULL,
    period_start    TIMESTAMPTZ NOT NULL,                -- hourly or daily bucket
    period_type     TEXT NOT NULL,                       -- hourly, daily, weekly
    total_runs      INTEGER NOT NULL DEFAULT 0,
    successful_runs INTEGER NOT NULL DEFAULT 0,
    failed_runs     INTEGER NOT NULL DEFAULT 0,
    avg_duration_ms BIGINT,
    p50_duration_ms BIGINT,
    p95_duration_ms BIGINT,
    p99_duration_ms BIGINT,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_rm_wf_stats_period ON rm_workflow_stats(workflow_id, period_start, period_type);

-- ── Active Timers & SLAs ─────────────────────────────────

CREATE TABLE rm_active_timers (
    timer_id        UUID PRIMARY KEY,
    stream_id       UUID NOT NULL,                       -- process instance or workflow execution
    stream_type     TEXT NOT NULL,
    tenant_id       UUID NOT NULL,
    timer_type      TEXT NOT NULL,
    fire_at         TIMESTAMPTZ NOT NULL,
    projected_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_rm_active_timers_fire ON rm_active_timers(fire_at);
```

---

## Projection Infrastructure

```sql
-- ============================================================
-- PROJECTION TRACKING
-- Tracks the last-processed event for each read model projector
-- so projections can be resumed after restart.
-- ============================================================

CREATE TABLE projection_checkpoints (
    projector_name  TEXT PRIMARY KEY,                    -- e.g., "rm_workflow_executions", "rm_mining_traces"
    last_event_id   UUID NOT NULL,
    last_event_time TIMESTAMPTZ NOT NULL,
    events_behind   BIGINT NOT NULL DEFAULT 0,          -- lag indicator
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ============================================================
-- DEAD LETTER QUEUE
-- Events that failed projection processing
-- ============================================================

CREATE TABLE projection_dead_letters (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    projector_name  TEXT NOT NULL,
    event_id        UUID NOT NULL,
    error_message   TEXT NOT NULL,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Example Queries

### Reconstruct process instance state at a specific point in time

```sql
-- "What was the state of process instance X at 3pm on May 10th?"
SELECT
    e.event_type,
    e.ce_time,
    e.data
FROM events e
WHERE e.stream_id = '550e8400-e29b-41d4-a716-446655440000'
  AND e.stream_type = 'process_instance'
  AND e.ce_time <= '2026-05-10T15:00:00Z'
ORDER BY e.sequence_number ASC;
```

### Process mining: extract XES-compatible event log

```sql
-- Direct XES-compatible export from the event store
SELECT
    e.stream_id AS "case:concept:name",
    e.data->>'activity_name' AS "concept:name",
    e.data->>'lifecycle' AS "lifecycle:transition",
    e.metadata->>'user_email' AS "org:resource",
    e.ce_time AS "time:timestamp"
FROM events e
WHERE e.stream_type = 'process_instance'
  AND e.event_type IN ('process.task.started', 'process.task.completed')
  AND e.tenant_id = '...'
  AND e.ce_time BETWEEN '2026-01-01' AND '2026-05-01'
ORDER BY e.stream_id, e.sequence_number;
```

### AI agent cost analysis across all executions

```sql
-- Total AI agent cost per agent definition over the last 30 days
SELECT
    rm.agent_name,
    COUNT(*) AS total_executions,
    SUM(rm.total_tokens) AS total_tokens,
    SUM(rm.total_cost_usd) AS total_cost,
    AVG(rm.duration_ms) AS avg_duration_ms
FROM rm_agent_executions rm
WHERE rm.tenant_id = '...'
  AND rm.started_at >= now() - INTERVAL '30 days'
GROUP BY rm.agent_name
ORDER BY total_cost DESC;
```

### Optimistic concurrency check for appending events

```sql
-- Append a new event with optimistic concurrency control
-- The INSERT fails if another writer has incremented current_version
BEGIN;

UPDATE event_streams
SET current_version = current_version + 1, updated_at = now()
WHERE stream_id = '...'
  AND current_version = 42;  -- expected version

-- If UPDATE affected 0 rows, abort (concurrent modification)

INSERT INTO events (stream_id, stream_type, event_type, sequence_number, tenant_id,
                    ce_source, ce_type, ce_time, data, metadata)
VALUES ('...', 'workflow_execution', 'workflow.node.completed', 43, '...',
        '/tenants/.../workflows/...', 'workflow.node.completed', now(),
        '{"node_id": "...", "output": {...}}', '{"user_id": "...", "correlation_id": "..."}');

COMMIT;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Event Store (Write) | 3 | events, event_streams, snapshots |
| Command-Side Definitions | 10 | tenants, users, memberships, workflow_definitions, process_definitions, connector_definitions, connector_actions, credentials, ai_agent_definitions, encryption_keys |
| Read Models (Projections) | 9 | rm_workflow_executions, rm_process_instances, rm_open_tasks, rm_agent_executions, rm_mining_traces, rm_mining_events, rm_workflow_stats, rm_active_timers |
| Projection Infrastructure | 2 | projection_checkpoints, projection_dead_letters |
| **Total** | **24** | Read models are disposable and can be rebuilt from the event store |

---

## Key Design Decisions

1. **Single event store table with stream partitioning.** All domain events -- workflow executions, BPMN process instances, AI agent reasoning, credential changes -- share one `events` table, partitioned by `stream_id` and `sequence_number`. This simplifies the write path to a single append operation and enables cross-domain event correlation (e.g., "which workflow execution triggered this AI agent execution?") via the `metadata` JSONB field.

2. **CloudEvents envelope on every event.** Each event carries standard CloudEvents attributes (`ce_source`, `ce_type`, `ce_time`, `ce_specversion`) as first-class columns. This means events can be exported to AWS EventBridge, Azure Event Grid, or Google Cloud Eventarc without transformation, and external systems can subscribe to the BPA platform's event stream using standard CloudEvents tooling.

3. **Crypto-shredding for GDPR compliance.** Personal data in event payloads is encrypted with per-subject keys stored in the `encryption_keys` table. To exercise the "right to erasure," the platform deletes the encryption key rather than mutating the immutable event log. Events referencing deleted keys become permanently unreadable while the event stream's structural integrity (ordering, causation chains) is preserved.

4. **Snapshots for replay performance.** The `snapshots` table stores periodic aggregate state snapshots. To reconstruct current state, the system loads the latest snapshot and replays only events after that point, avoiding full-history replay for long-running process instances.

5. **Disposable read models.** Every `rm_*` table can be dropped and rebuilt by replaying events from the `events` table through the corresponding projector. The `projection_checkpoints` table tracks where each projector left off, enabling incremental catch-up after restarts. This makes it safe to add new read models (e.g., a new dashboard view) retroactively -- they are populated by replaying historical events.

6. **Native process mining from the event store.** The `rm_mining_traces` and `rm_mining_events` read models transform raw domain events into XES-compatible structure (case ID, activity name, lifecycle transition, resource, timestamp). Process mining algorithms can run directly against these tables without ETL. The `variant_hash` column enables fast variant analysis (grouping traces by their activity sequence).

7. **Event versioning for schema evolution.** The `events.event_version` column tracks the schema version of each event's `data` payload. When the event schema evolves (e.g., adding a field to `workflow.node.completed`), the projector includes an upcasting function that transforms old events to the current schema during replay, avoiding the need to rewrite historical events.

8. **Optimistic concurrency control.** The `event_streams.current_version` column enables optimistic locking: a writer reads the current version, performs its domain logic, and appends the event with `sequence_number = current_version + 1`. If another writer has appended in between, the UPDATE affects zero rows and the transaction is aborted. This provides strong consistency on the write side without pessimistic locks.

9. **Projection dead letter queue.** Events that fail projection processing (e.g., a malformed event payload) are captured in `projection_dead_letters` rather than blocking the entire projection pipeline. This ensures read models stay up-to-date even when individual events have issues, while providing operators with a queue to investigate and replay failed projections.

10. **Lower table count than normalised model.** At 24 tables (versus 44+ in the normalised model), the event-sourced schema has significantly less DDL complexity. The trade-off is that querying current state requires well-maintained read models rather than direct table access.
