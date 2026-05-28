# Data Model Suggestion 1: Entity-Centric Normalized Relational

> Project: Business Process Automation · Created: 2026-05-12

## Philosophy

The entity-centric normalized relational model follows the classical approach of database design: every domain concept receives its own table, relationships are modelled with foreign keys and junction tables, and data integrity is enforced at the database level through constraints, unique indexes, and referential integrity. This is the architecture used by Camunda Platform 7 (with its `ACT_RU_*`, `ACT_HI_*`, `ACT_GE_*`, and `ACT_ID_*` table families), Flowable, and jBPM -- all mature BPMN engines with decade-long production track records.

The core principle is that the database schema is the authoritative description of the domain. Every entity -- process definitions, workflow instances, tasks, connectors, credentials, event logs, AI agent traces -- has a dedicated table with typed columns, explicit constraints, and clear foreign-key relationships. This makes the schema self-documenting, enables powerful ad-hoc SQL queries across the full domain, and provides the strongest guarantees for data consistency in regulated environments where audit evidence must be SQL-queryable.

This approach works best when the domain is well-understood and relatively stable, when complex cross-entity queries are frequent (e.g., "find all running instances of process X where task Y is assigned to user Z in tenant T and has been waiting more than 48 hours"), and when regulatory environments demand schema-level enforcement of data integrity constraints.

**Best for:** Regulated enterprises requiring maximum data integrity, audit-grade query flexibility, and BPMN-standards alignment with well-understood domain boundaries.

**Trade-offs:**
- (+) Strongest data integrity guarantees via database-level constraints
- (+) Rich ad-hoc querying across all entities without application-level joins
- (+) Self-documenting schema; new developers can understand the domain from the DDL
- (+) Proven architecture (Camunda 7, Flowable, jBPM) with 15+ years of production evidence
- (-) High table count (80+) increases migration complexity and deployment overhead
- (-) Schema changes require DDL migrations for every new field or concept
- (-) Multi-jurisdiction or plugin-specific fields do not fit neatly into fixed column schemas
- (-) Write-heavy workloads (high-frequency event logging) may bottleneck on foreign-key constraint checking

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| BPMN 2.0 (ISO/IEC 19510:2013) | Process definitions stored as BPMN XML in `process_definitions.bpmn_xml`; flow elements parsed into `process_elements` table for queryable metadata |
| DMN 1.3 (OMG) | Decision definitions stored in `decision_definitions` table; decision tables linked to process elements via foreign key |
| CMMN 1.1 (OMG) | Case definitions stored in `case_definitions`; case file items and sentries modelled as separate tables |
| IEEE 1849-2023 (XES) | Event log tables (`event_logs`, `event_traces`, `event_entries`) follow DB-XES relational mapping for process mining compatibility |
| CloudEvents v1.0 (CNCF) | External events ingested via `cloud_events` table with standard CloudEvents attributes as typed columns |
| OpenAPI 3.2 | Connector definitions reference OpenAPI specs stored in `connector_definitions.openapi_spec` |
| OAuth 2.0 (RFC 6749) | Credential management tables store encrypted OAuth tokens with refresh lifecycle |
| OIDC (OpenID Connect Core 1.0) | Platform user authentication via `identity_providers` and `user_sessions` tables |
| GDPR (EU 2016/679) | Data retention policies table; PII audit columns; soft-delete with configurable retention |

---

## Core Platform Tables

### Multi-Tenancy & Identity

```sql
-- ============================================================
-- TENANCY & IDENTITY
-- ============================================================

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free',        -- free, team, enterprise
    settings        JSONB NOT NULL DEFAULT '{}',
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email           TEXT NOT NULL UNIQUE,
    display_name    TEXT NOT NULL,
    password_hash   TEXT,                                -- NULL if SSO-only
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tenant_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            TEXT NOT NULL DEFAULT 'viewer',      -- owner, admin, editor, viewer
    invited_by      UUID REFERENCES users(id),
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, user_id)
);

CREATE INDEX idx_tenant_memberships_tenant ON tenant_memberships(tenant_id);
CREATE INDEX idx_tenant_memberships_user ON tenant_memberships(user_id);

CREATE TABLE roles (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    is_system       BOOLEAN NOT NULL DEFAULT false,      -- built-in roles cannot be deleted
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_roles_tenant_name ON roles(tenant_id, name);

CREATE TABLE permissions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource_type   TEXT NOT NULL,                       -- workflow, process_definition, connector, etc.
    action          TEXT NOT NULL,                       -- create, read, update, delete, execute
    UNIQUE (resource_type, action)
);

CREATE TABLE role_permissions (
    role_id         UUID NOT NULL REFERENCES roles(id) ON DELETE CASCADE,
    permission_id   UUID NOT NULL REFERENCES permissions(id) ON DELETE CASCADE,
    PRIMARY KEY (role_id, permission_id)
);

CREATE TABLE identity_providers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    provider_type   TEXT NOT NULL,                       -- oidc, saml, azure_ad, okta
    display_name    TEXT NOT NULL,
    config_encrypted BYTEA NOT NULL,                    -- encrypted OIDC/SAML configuration
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### Workflow Definitions & Execution

```sql
-- ============================================================
-- WORKFLOW DEFINITIONS (Trigger-Action Style)
-- ============================================================

CREATE TABLE workflows (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',       -- draft, active, paused, archived
    version         INTEGER NOT NULL DEFAULT 1,
    trigger_type    TEXT NOT NULL,                       -- webhook, schedule, email, manual, event
    trigger_config  JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES users(id),
    updated_by      UUID REFERENCES users(id),
    published_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workflows_tenant ON workflows(tenant_id);
CREATE INDEX idx_workflows_status ON workflows(tenant_id, status);

CREATE TABLE workflow_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    version         INTEGER NOT NULL,
    definition      JSONB NOT NULL,                     -- serialised node graph
    changelog       TEXT,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (workflow_id, version)
);

CREATE TABLE workflow_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    node_type       TEXT NOT NULL,                       -- action, condition, loop, ai_agent, code, delay
    connector_id    UUID REFERENCES connector_definitions(id),
    position_x      INTEGER NOT NULL DEFAULT 0,
    position_y      INTEGER NOT NULL DEFAULT 0,
    config          JSONB NOT NULL DEFAULT '{}',
    label           TEXT,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workflow_nodes_workflow ON workflow_nodes(workflow_id);

CREATE TABLE workflow_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    source_node_id  UUID NOT NULL REFERENCES workflow_nodes(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES workflow_nodes(id) ON DELETE CASCADE,
    condition_expr  TEXT,                                -- expression for conditional edges
    edge_type       TEXT NOT NULL DEFAULT 'default',    -- default, true_branch, false_branch, error
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workflow_edges_workflow ON workflow_edges(workflow_id);

-- ============================================================
-- WORKFLOW EXECUTION
-- ============================================================

CREATE TABLE workflow_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES workflows(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    workflow_version INTEGER NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',     -- pending, running, completed, failed, cancelled, timed_out
    trigger_data    JSONB,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    error_message   TEXT,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    parent_execution_id UUID REFERENCES workflow_executions(id),  -- for sub-workflows
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workflow_executions_workflow ON workflow_executions(workflow_id);
CREATE INDEX idx_workflow_executions_tenant_status ON workflow_executions(tenant_id, status);
CREATE INDEX idx_workflow_executions_started ON workflow_executions(started_at DESC);

CREATE TABLE node_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    execution_id    UUID NOT NULL REFERENCES workflow_executions(id) ON DELETE CASCADE,
    node_id         UUID NOT NULL REFERENCES workflow_nodes(id),
    status          TEXT NOT NULL DEFAULT 'pending',     -- pending, running, completed, failed, skipped
    input_data      JSONB,
    output_data     JSONB,
    error_message   TEXT,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    duration_ms     INTEGER,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_node_executions_execution ON node_executions(execution_id);
CREATE INDEX idx_node_executions_status ON node_executions(execution_id, status);
```

### BPMN Process Governance

```sql
-- ============================================================
-- BPMN PROCESS DEFINITIONS
-- ============================================================

CREATE TABLE process_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,                       -- BPMN process key (e.g., "invoice-approval")
    name            TEXT NOT NULL,
    description     TEXT,
    version         INTEGER NOT NULL DEFAULT 1,
    bpmn_xml        TEXT NOT NULL,                       -- BPMN 2.0 XML interchange format
    is_executable   BOOLEAN NOT NULL DEFAULT true,
    deployed_by     UUID NOT NULL REFERENCES users(id),
    deployed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, key, version)
);

CREATE INDEX idx_process_definitions_tenant_key ON process_definitions(tenant_id, key);

CREATE TABLE process_elements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    definition_id   UUID NOT NULL REFERENCES process_definitions(id) ON DELETE CASCADE,
    bpmn_id         TEXT NOT NULL,                       -- element ID within the BPMN XML
    element_type    TEXT NOT NULL,                       -- startEvent, endEvent, userTask, serviceTask, exclusiveGateway, etc.
    name            TEXT,
    config          JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (definition_id, bpmn_id)
);

CREATE TABLE process_instances (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    definition_id   UUID NOT NULL REFERENCES process_definitions(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    business_key    TEXT,                                -- external correlation key (e.g., invoice number)
    status          TEXT NOT NULL DEFAULT 'active',      -- active, suspended, completed, terminated, failed
    started_by      UUID REFERENCES users(id),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    variables       JSONB NOT NULL DEFAULT '{}',
    parent_instance_id UUID REFERENCES process_instances(id),  -- for call activities
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_process_instances_definition ON process_instances(definition_id);
CREATE INDEX idx_process_instances_tenant_status ON process_instances(tenant_id, status);
CREATE INDEX idx_process_instances_business_key ON process_instances(tenant_id, business_key);

CREATE TABLE process_tokens (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    instance_id     UUID NOT NULL REFERENCES process_instances(id) ON DELETE CASCADE,
    element_id      UUID NOT NULL REFERENCES process_elements(id),
    status          TEXT NOT NULL DEFAULT 'active',      -- active, completed, interrupted
    arrived_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_process_tokens_instance ON process_tokens(instance_id);
CREATE INDEX idx_process_tokens_active ON process_tokens(instance_id, status) WHERE status = 'active';

-- ============================================================
-- USER TASKS & ASSIGNMENTS
-- ============================================================

CREATE TABLE user_tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    instance_id     UUID NOT NULL REFERENCES process_instances(id) ON DELETE CASCADE,
    element_id      UUID NOT NULL REFERENCES process_elements(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    description     TEXT,
    assignee_id     UUID REFERENCES users(id),
    candidate_group TEXT,                               -- role name for group assignment
    priority        INTEGER NOT NULL DEFAULT 50,        -- 0 (lowest) to 100 (highest)
    due_date        TIMESTAMPTZ,
    status          TEXT NOT NULL DEFAULT 'created',    -- created, assigned, completed, cancelled
    form_data       JSONB,
    result_data     JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_user_tasks_assignee ON user_tasks(assignee_id) WHERE status IN ('created', 'assigned');
CREATE INDEX idx_user_tasks_tenant_status ON user_tasks(tenant_id, status);

-- ============================================================
-- SLA & TIMER MANAGEMENT
-- ============================================================

CREATE TABLE sla_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    definition_id   UUID NOT NULL REFERENCES process_definitions(id) ON DELETE CASCADE,
    element_id      UUID REFERENCES process_elements(id),  -- NULL = process-level SLA
    name            TEXT NOT NULL,
    duration_iso    TEXT NOT NULL,                       -- ISO 8601 duration (e.g., "PT48H")
    escalation_action TEXT NOT NULL DEFAULT 'notify',   -- notify, reassign, escalate, auto_complete
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE active_timers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    instance_id     UUID NOT NULL REFERENCES process_instances(id) ON DELETE CASCADE,
    sla_id          UUID REFERENCES sla_definitions(id),
    timer_type      TEXT NOT NULL,                       -- sla, delay, cron, date
    fire_at         TIMESTAMPTZ NOT NULL,
    status          TEXT NOT NULL DEFAULT 'active',      -- active, fired, cancelled
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_active_timers_fire ON active_timers(fire_at) WHERE status = 'active';

-- ============================================================
-- DMN DECISION DEFINITIONS
-- ============================================================

CREATE TABLE decision_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,
    name            TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    dmn_xml         TEXT NOT NULL,                       -- DMN 1.3 XML
    deployed_by     UUID NOT NULL REFERENCES users(id),
    deployed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, key, version)
);

CREATE TABLE decision_evaluations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    decision_id     UUID NOT NULL REFERENCES decision_definitions(id),
    instance_id     UUID REFERENCES process_instances(id),
    input_data      JSONB NOT NULL,
    output_data     JSONB NOT NULL,
    matched_rules   JSONB,                               -- which rules in the decision table fired
    evaluated_at    TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_decision_evaluations_decision ON decision_evaluations(decision_id);
```

### Connectors & Credentials

```sql
-- ============================================================
-- CONNECTOR DEFINITIONS & CREDENTIALS
-- ============================================================

CREATE TABLE connector_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug            TEXT NOT NULL UNIQUE,                -- e.g., "slack", "salesforce", "gmail"
    name            TEXT NOT NULL,
    description     TEXT,
    icon_url        TEXT,
    auth_type       TEXT NOT NULL,                       -- oauth2, api_key, basic, session, none
    openapi_spec    TEXT,                                -- OpenAPI 3.x spec for auto-generation
    config_schema   JSONB NOT NULL DEFAULT '{}',         -- JSON Schema for connector config
    is_builtin      BOOLEAN NOT NULL DEFAULT false,
    category        TEXT,                                -- crm, communication, storage, erp, ticketing
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE connector_actions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    connector_id    UUID NOT NULL REFERENCES connector_definitions(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,                       -- e.g., "send_message", "create_record"
    name            TEXT NOT NULL,
    description     TEXT,
    input_schema    JSONB NOT NULL DEFAULT '{}',         -- JSON Schema for action inputs
    output_schema   JSONB NOT NULL DEFAULT '{}',         -- JSON Schema for action outputs
    action_type     TEXT NOT NULL DEFAULT 'action',     -- trigger, action, search
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (connector_id, key)
);

CREATE TABLE connector_triggers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    connector_id    UUID NOT NULL REFERENCES connector_definitions(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,
    name            TEXT NOT NULL,
    description     TEXT,
    output_schema   JSONB NOT NULL DEFAULT '{}',
    trigger_type    TEXT NOT NULL DEFAULT 'webhook',    -- webhook, polling, event
    polling_interval_sec INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (connector_id, key)
);

CREATE TABLE credentials (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    connector_id    UUID NOT NULL REFERENCES connector_definitions(id),
    name            TEXT NOT NULL,
    auth_type       TEXT NOT NULL,                       -- oauth2, api_key, basic
    encrypted_data  BYTEA NOT NULL,                      -- AES-256-GCM encrypted credential payload
    oauth_scopes    TEXT[],
    oauth_expires_at TIMESTAMPTZ,
    created_by      UUID NOT NULL REFERENCES users(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_used_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_credentials_tenant ON credentials(tenant_id);
CREATE INDEX idx_credentials_connector ON credentials(connector_id);
```

### AI Agent Orchestration

```sql
-- ============================================================
-- AI AGENT DEFINITIONS & EXECUTION
-- ============================================================

CREATE TABLE ai_agent_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    model_provider  TEXT NOT NULL,                       -- openai, anthropic, google, self_hosted
    model_name      TEXT NOT NULL,                       -- gpt-4, claude-sonnet, gemini-pro
    system_prompt   TEXT NOT NULL,
    temperature     NUMERIC(3,2) NOT NULL DEFAULT 0.7,
    max_tokens      INTEGER NOT NULL DEFAULT 4096,
    tools           UUID[],                              -- references to connector_actions
    policy_guardrails JSONB NOT NULL DEFAULT '{}',       -- allowed actions, budget limits, escalation rules
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ai_agent_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id        UUID NOT NULL REFERENCES ai_agent_definitions(id),
    execution_id    UUID REFERENCES workflow_executions(id),  -- NULL if standalone
    instance_id     UUID REFERENCES process_instances(id),    -- NULL if workflow-triggered
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    status          TEXT NOT NULL DEFAULT 'running',    -- running, completed, failed, escalated
    goal            TEXT NOT NULL,
    input_data      JSONB,
    output_data     JSONB,
    total_tokens    INTEGER NOT NULL DEFAULT 0,
    total_cost_usd  NUMERIC(10,6) NOT NULL DEFAULT 0,
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_ai_agent_executions_agent ON ai_agent_executions(agent_id);
CREATE INDEX idx_ai_agent_executions_tenant ON ai_agent_executions(tenant_id);

CREATE TABLE ai_agent_reasoning_steps (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_execution_id UUID NOT NULL REFERENCES ai_agent_executions(id) ON DELETE CASCADE,
    step_number     INTEGER NOT NULL,
    step_type       TEXT NOT NULL,                       -- thought, action, observation, decision
    content         TEXT NOT NULL,                       -- the reasoning text or action description
    tool_call_id    UUID REFERENCES connector_actions(id),
    tool_input      JSONB,
    tool_output     JSONB,
    tokens_used     INTEGER NOT NULL DEFAULT 0,
    duration_ms     INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_reasoning_steps_execution ON ai_agent_reasoning_steps(agent_execution_id, step_number);

CREATE TABLE ai_agent_memory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id        UUID NOT NULL REFERENCES ai_agent_definitions(id) ON DELETE CASCADE,
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    memory_type     TEXT NOT NULL,                       -- short_term, long_term, episodic
    key             TEXT NOT NULL,
    value           TEXT NOT NULL,
    embedding       VECTOR(1536),                        -- pgvector for semantic retrieval
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_agent_memory_agent ON ai_agent_memory(agent_id);
CREATE INDEX idx_agent_memory_embedding ON ai_agent_memory USING ivfflat (embedding vector_cosine_ops);
```

### Process Mining (DB-XES Compatible)

```sql
-- ============================================================
-- PROCESS MINING EVENT LOGS (DB-XES Schema)
-- ============================================================

CREATE TABLE event_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    source_type     TEXT NOT NULL,                       -- workflow, bpmn_process, external_import, ai_discovery
    source_id       UUID,                                -- workflow_id or process_definition_id
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_event_logs_tenant ON event_logs(tenant_id);

CREATE TABLE event_traces (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    log_id          UUID NOT NULL REFERENCES event_logs(id) ON DELETE CASCADE,
    case_id         TEXT NOT NULL,                       -- external business case identifier
    attributes      JSONB NOT NULL DEFAULT '{}',         -- XES trace-level attributes
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_event_traces_log ON event_traces(log_id);
CREATE INDEX idx_event_traces_case ON event_traces(log_id, case_id);

CREATE TABLE event_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    trace_id        UUID NOT NULL REFERENCES event_traces(id) ON DELETE CASCADE,
    activity_name   TEXT NOT NULL,                       -- concept:name in XES
    lifecycle       TEXT NOT NULL DEFAULT 'complete',    -- start, complete, suspend, resume (lifecycle:transition)
    resource        TEXT,                                -- org:resource in XES
    timestamp       TIMESTAMPTZ NOT NULL,                -- time:timestamp in XES
    cost            NUMERIC(12,2),                       -- cost:total in XES
    attributes      JSONB NOT NULL DEFAULT '{}',         -- additional XES attributes
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_event_entries_trace ON event_entries(trace_id);
CREATE INDEX idx_event_entries_timestamp ON event_entries(timestamp);
CREATE INDEX idx_event_entries_activity ON event_entries(activity_name);

-- Conformance checking results
CREATE TABLE conformance_results (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    log_id          UUID NOT NULL REFERENCES event_logs(id) ON DELETE CASCADE,
    definition_id   UUID NOT NULL REFERENCES process_definitions(id),
    fitness_score   NUMERIC(5,4) NOT NULL,               -- 0.0000 to 1.0000
    precision_score NUMERIC(5,4),
    deviations      JSONB NOT NULL DEFAULT '[]',         -- array of deviation objects
    computed_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Bottleneck analysis results
CREATE TABLE bottleneck_analyses (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    log_id          UUID NOT NULL REFERENCES event_logs(id) ON DELETE CASCADE,
    element_name    TEXT NOT NULL,                        -- activity or transition that is the bottleneck
    avg_wait_ms     BIGINT NOT NULL,
    median_wait_ms  BIGINT NOT NULL,
    p95_wait_ms     BIGINT NOT NULL,
    case_count      INTEGER NOT NULL,
    computed_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

### External Events & Webhooks

```sql
-- ============================================================
-- CLOUDEVENTS INGESTION & WEBHOOKS
-- ============================================================

CREATE TABLE cloud_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    ce_id           TEXT NOT NULL,                       -- CloudEvents: id
    ce_source       TEXT NOT NULL,                       -- CloudEvents: source
    ce_type         TEXT NOT NULL,                       -- CloudEvents: type
    ce_subject      TEXT,                                -- CloudEvents: subject
    ce_time         TIMESTAMPTZ,                         -- CloudEvents: time
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    data            JSONB,
    content_type    TEXT DEFAULT 'application/json',
    extensions      JSONB NOT NULL DEFAULT '{}',
    processed       BOOLEAN NOT NULL DEFAULT false,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cloud_events_tenant_type ON cloud_events(tenant_id, ce_type);
CREATE INDEX idx_cloud_events_unprocessed ON cloud_events(tenant_id) WHERE processed = false;

CREATE TABLE webhooks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    workflow_id     UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    path            TEXT NOT NULL,                       -- unique webhook path
    method          TEXT NOT NULL DEFAULT 'POST',
    secret_hash     TEXT,                                -- HMAC secret for signature verification
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE UNIQUE INDEX idx_webhooks_path ON webhooks(path);

CREATE TABLE scheduled_triggers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    workflow_id     UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    cron_expression TEXT NOT NULL,                       -- standard cron (5 or 6 fields)
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    next_fire_at    TIMESTAMPTZ NOT NULL,
    last_fired_at   TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_scheduled_triggers_next ON scheduled_triggers(next_fire_at) WHERE is_active = true;
```

### Audit & Data Retention

```sql
-- ============================================================
-- AUDIT LOG & DATA RETENTION (GDPR)
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    user_id         UUID REFERENCES users(id),
    agent_id        UUID REFERENCES ai_agent_definitions(id),
    action          TEXT NOT NULL,                       -- e.g., workflow.created, process.completed, credential.accessed
    resource_type   TEXT NOT NULL,
    resource_id     UUID NOT NULL,
    details         JSONB NOT NULL DEFAULT '{}',
    ip_address      INET,
    user_agent      TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_tenant ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);

CREATE TABLE data_retention_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    resource_type   TEXT NOT NULL,                       -- execution_data, event_logs, audit_log
    retention_days  INTEGER NOT NULL,                    -- days to retain before purge
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, resource_type)
);

-- Tags for workflow organisation
CREATE TABLE tags (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    color           TEXT DEFAULT '#6B7280',
    UNIQUE (tenant_id, name)
);

CREATE TABLE workflow_tags (
    workflow_id     UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    tag_id          UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
    PRIMARY KEY (workflow_id, tag_id)
);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Multi-Tenancy & Identity | 7 | tenants, users, memberships, roles, permissions, role_permissions, identity_providers |
| Workflow Definitions & Execution | 6 | workflows, versions, nodes, edges, executions, node_executions |
| BPMN Process Governance | 6 | definitions, elements, instances, tokens, user_tasks, SLAs |
| DMN Decisions | 2 | definitions, evaluations |
| SLA & Timers | 2 | sla_definitions, active_timers |
| Connectors & Credentials | 5 | definitions, actions, triggers, credentials |
| AI Agent Orchestration | 4 | definitions, executions, reasoning_steps, memory |
| Process Mining (DB-XES) | 5 | logs, traces, entries, conformance_results, bottleneck_analyses |
| External Events & Webhooks | 3 | cloud_events, webhooks, scheduled_triggers |
| Audit & Data Retention | 2 | audit_log, data_retention_policies |
| Organisation | 2 | tags, workflow_tags |
| **Total** | **44** | |

---

## Key Design Decisions

1. **UUID primary keys everywhere.** Enables distributed ID generation without coordination, essential for multi-node deployments and future horizontal scaling. UUIDs also prevent enumeration attacks on resource IDs.

2. **Separate workflow and BPMN process tables.** Trigger-action workflows (Zapier/n8n style) and formal BPMN processes serve different user personas and have different lifecycles. Normalising them into separate table families avoids polluting simple workflows with BPMN complexity and vice versa.

3. **DB-XES schema for process mining.** The `event_logs`, `event_traces`, and `event_entries` tables follow the DB-XES relational mapping of the IEEE 1849 XES standard. This means event data can be exported to any XES-compatible process mining tool (ProM, Celonis, Disco) without transformation.

4. **Encrypted credential storage.** The `credentials.encrypted_data` column uses BYTEA to store AES-256-GCM encrypted payloads. OAuth tokens, API keys, and passwords are never stored in plaintext. The encryption key is managed outside the database (environment variable or KMS).

5. **CloudEvents as a first-class table.** External events are stored with standard CloudEvents attributes (`ce_id`, `ce_source`, `ce_type`, `ce_subject`, `ce_time`) as typed columns rather than a generic JSONB blob. This enables efficient filtering and routing by event type without JSON path queries.

6. **AI agent reasoning as a normalised trace.** Each reasoning step (thought, action, observation, decision) is a separate row in `ai_agent_reasoning_steps`, enabling fine-grained audit queries like "show all tool calls made by AI agents in tenant X last week" without parsing JSON.

7. **pgvector for agent memory.** The `ai_agent_memory.embedding` column uses the pgvector extension for semantic similarity search, enabling RAG-style retrieval of relevant memories during agent execution without an external vector database.

8. **Row-level tenant isolation via `tenant_id` foreign keys.** Every queryable table includes `tenant_id` with an index. Application-level row filtering is enforced in the query layer, with the option to enable PostgreSQL Row-Level Security (RLS) policies for defence-in-depth.

9. **Explicit SLA and timer management.** The `active_timers` table with a `fire_at` index enables a timer service to poll for due timers efficiently (`SELECT * FROM active_timers WHERE fire_at <= now() AND status = 'active'`) without scanning process instances.

10. **Conformance checking and bottleneck analysis as materialised results.** Rather than recomputing conformance scores on every query, results are stored in dedicated tables with the computation timestamp. This supports historical trend analysis of process quality over time.
