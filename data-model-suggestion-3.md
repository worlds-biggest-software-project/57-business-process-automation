# Data Model Suggestion 3: Hybrid Relational + JSONB

> Project: Business Process Automation · Created: 2026-05-12

## Philosophy

The hybrid relational + JSONB model takes a pragmatic middle path: core structural fields that are queried, indexed, and constrained are stored as typed relational columns, while variable, domain-specific, or rapidly evolving fields are stored in JSONB columns. This approach leverages PostgreSQL's mature JSONB capabilities -- GIN indexing, containment queries, JSON path expressions, and partial indexing -- to provide schema flexibility without abandoning the relational model's strengths.

This is how most modern SaaS workflow platforms actually work in practice. n8n stores workflow definitions and execution data as JSONB blobs alongside relational metadata columns. ActivePieces uses a similar pattern with flow definitions stored as JSON. Power Automate stores flow definitions as JSON documents with relational metadata. The pattern reflects a practical reality of BPA platforms: workflow node configurations, trigger payloads, connector-specific settings, and jurisdiction-specific compliance fields vary enormously and cannot be predicted at schema design time.

For an AI-native BPA platform, the hybrid approach is particularly attractive because AI agent configurations, prompt templates, tool schemas, and reasoning traces are inherently semi-structured. An AI agent's tool configuration for a Slack connector looks nothing like its configuration for an SAP connector. Forcing these into normalised relational columns would require either hundreds of type-specific tables or a generic EAV (Entity-Attribute-Value) pattern that is worse than JSONB in every dimension. The JSONB approach preserves queryability (via GIN indexes and JSON path expressions) while allowing connector developers, AI agent builders, and multi-jurisdiction deployments to extend the schema without DDL migrations.

**Best for:** Rapid MVP development, multi-connector platforms where each integration has unique configuration, multi-jurisdiction deployments with varying compliance fields, and teams that want relational integrity for core data with maximum flexibility for extension points.

**Trade-offs:**
- (+) Fastest path to MVP: new connector types, agent configurations, and jurisdiction-specific fields need zero DDL changes
- (+) Lower table count than fully normalised model; fewer joins for common queries
- (+) PostgreSQL JSONB is production-proven with GIN indexing, JSON path queries, and partial indexes
- (+) Natural fit for storing OpenAPI specs, JSON Schema definitions, and CloudEvents payloads
- (+) Schema evolution for JSONB fields is handled in application code, not database migrations
- (-) JSONB fields are not constrained at the database level; validation must happen in application code
- (-) Complex JSONB queries (deep nesting, array element matching) can be slower than relational joins
- (-) Reporting and BI tools have weaker support for JSONB compared to flat relational columns
- (-) No foreign key constraints within JSONB; referential integrity for nested IDs is application-enforced
- (-) JSONB column bloat can increase table size if payloads are large (mitigated by TOAST compression)

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| BPMN 2.0 (ISO/IEC 19510:2013) | Process definitions stored as BPMN XML in a text column; parsed element metadata stored as JSONB for queryable access without XML parsing |
| DMN 1.3 (OMG) | Decision table definitions stored as JSONB with a standardised structure; evaluation results stored as JSONB |
| IEEE 1849-2023 (XES) | Event log entries use relational columns for XES required attributes (concept:name, lifecycle:transition, time:timestamp) and JSONB for XES extension attributes |
| CloudEvents v1.0 (CNCF) | CloudEvents ingested and stored with required attributes as relational columns and extension attributes in a JSONB column |
| OpenAPI 3.2 | Connector OpenAPI specs stored as JSONB; parsed action/trigger schemas stored as JSONB for runtime validation |
| JSON Schema 2020-12 | Input/output schemas for connectors and AI agent tools stored as JSONB columns containing JSON Schema documents; used for runtime validation |
| OAuth 2.0 (RFC 6749) | OAuth configuration per connector stored in JSONB (token URL, scopes, PKCE settings vary per provider) |
| GDPR (EU 2016/679) | Configurable retention policies; PII markers in JSONB metadata; soft-delete with retention enforcement |

---

## Core Tables

### Multi-Tenancy & Identity

```sql
-- ============================================================
-- TENANCY & IDENTITY
-- ============================================================

CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT NOT NULL UNIQUE,
    plan            TEXT NOT NULL DEFAULT 'free',
    
    -- JSONB for tenant-level settings that vary by plan and jurisdiction
    -- Example: {
    --   "max_workflows": 100,
    --   "max_executions_per_day": 10000,
    --   "allowed_regions": ["eu-west-1", "us-east-1"],
    --   "data_residency": "eu",
    --   "gdpr_retention_days": 365,
    --   "sso_config": { "provider": "okta", "issuer": "https://acme.okta.com", ... },
    --   "feature_flags": { "ai_agents": true, "process_mining": false }
    -- }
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
    
    -- JSONB for user preferences and profile data
    -- Example: {
    --   "timezone": "America/New_York",
    --   "locale": "en-US",
    --   "notification_prefs": { "email": true, "slack": false },
    --   "ui_preferences": { "theme": "dark", "canvas_grid": true }
    -- }
    profile         JSONB NOT NULL DEFAULT '{}',
    
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE tenant_memberships (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    role            TEXT NOT NULL DEFAULT 'viewer',
    
    -- JSONB for role-specific overrides and per-tenant user settings
    -- Example: { "can_deploy_workflows": true, "max_ai_budget_usd": 50.00 }
    permissions     JSONB NOT NULL DEFAULT '{}',
    
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, user_id)
);

CREATE INDEX idx_tenant_memberships_tenant ON tenant_memberships(tenant_id);
CREATE INDEX idx_tenant_memberships_user ON tenant_memberships(user_id);
```

### Workflows & Execution

```sql
-- ============================================================
-- WORKFLOW DEFINITIONS
-- The workflow graph (nodes, edges, configuration) is stored
-- as a single JSONB document rather than normalised into
-- separate node/edge tables. This mirrors how n8n, ActivePieces,
-- and Power Automate store flow definitions.
-- ============================================================

CREATE TABLE workflows (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',       -- draft, active, paused, archived
    current_version INTEGER NOT NULL DEFAULT 1,
    
    -- Trigger configuration as JSONB (varies by trigger type)
    trigger_type    TEXT NOT NULL,                       -- webhook, schedule, email, manual, event, connector
    -- Example (webhook): { "path": "/hooks/abc123", "method": "POST", "secret": "..." }
    -- Example (schedule): { "cron": "0 9 * * MON-FRI", "timezone": "Europe/London" }
    -- Example (connector): { "connector": "gmail", "trigger": "new_email", "filters": {...} }
    trigger_config  JSONB NOT NULL DEFAULT '{}',
    
    -- The full workflow graph as JSONB
    -- Example: {
    --   "nodes": [
    --     { "id": "n1", "type": "trigger", "position": {"x": 100, "y": 200}, "config": {...} },
    --     { "id": "n2", "type": "action", "connector": "slack", "action": "send_message",
    --       "config": { "channel": "#alerts", "text": "{{trigger.body.message}}" },
    --       "credential_id": "..." },
    --     { "id": "n3", "type": "condition", "config": {
    --         "conditions": [{"field": "{{n2.output.ok}}", "op": "eq", "value": true}]
    --       }
    --     }
    --   ],
    --   "edges": [
    --     { "source": "n1", "target": "n2" },
    --     { "source": "n2", "target": "n3", "type": "default" }
    --   ]
    -- }
    definition      JSONB NOT NULL DEFAULT '{}',
    
    -- Tags stored as JSONB array (avoids junction table)
    tags            TEXT[] NOT NULL DEFAULT '{}',
    
    created_by      UUID NOT NULL REFERENCES users(id),
    updated_by      UUID REFERENCES users(id),
    published_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workflows_tenant ON workflows(tenant_id);
CREATE INDEX idx_workflows_status ON workflows(tenant_id, status);
CREATE INDEX idx_workflows_tags ON workflows USING gin(tags);
-- GIN index on definition for querying which workflows use a specific connector
CREATE INDEX idx_workflows_definition ON workflows USING gin(definition jsonb_path_ops);

CREATE TABLE workflow_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    version         INTEGER NOT NULL,
    definition      JSONB NOT NULL,
    trigger_config  JSONB NOT NULL,
    changelog       TEXT,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (workflow_id, version)
);

-- ============================================================
-- WORKFLOW EXECUTION
-- Execution data is a mix of relational (for filtering/indexing)
-- and JSONB (for variable-size payloads).
-- ============================================================

CREATE TABLE workflow_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES workflows(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    workflow_version INTEGER NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',     -- pending, running, completed, failed, cancelled
    
    -- Trigger payload as JSONB (size varies enormously by trigger type)
    trigger_data    JSONB,
    
    -- Execution result summary
    -- Example: {
    --   "nodes_executed": 5,
    --   "nodes_succeeded": 4,
    --   "nodes_failed": 1,
    --   "failed_node": "n3",
    --   "error": "Slack API rate limited"
    -- }
    result          JSONB NOT NULL DEFAULT '{}',
    
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    duration_ms     BIGINT,
    retry_count     INTEGER NOT NULL DEFAULT 0,
    parent_execution_id UUID REFERENCES workflow_executions(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wf_exec_workflow ON workflow_executions(workflow_id);
CREATE INDEX idx_wf_exec_tenant_status ON workflow_executions(tenant_id, status);
CREATE INDEX idx_wf_exec_started ON workflow_executions(started_at DESC);

CREATE TABLE node_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    execution_id    UUID NOT NULL REFERENCES workflow_executions(id) ON DELETE CASCADE,
    node_id         TEXT NOT NULL,                       -- references node ID within workflow JSONB definition
    node_type       TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
    
    -- Input/output as JSONB (varies by connector and action)
    input_data      JSONB,
    output_data     JSONB,
    
    error_message   TEXT,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    duration_ms     INTEGER,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_node_exec_execution ON node_executions(execution_id);
```

### BPMN Process Governance

```sql
-- ============================================================
-- BPMN PROCESS DEFINITIONS & INSTANCES
-- ============================================================

CREATE TABLE process_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,
    name            TEXT NOT NULL,
    description     TEXT,
    version         INTEGER NOT NULL DEFAULT 1,
    bpmn_xml        TEXT NOT NULL,
    
    -- Parsed BPMN elements as JSONB for queryable access without XML parsing
    -- Example: {
    --   "elements": {
    --     "start1": { "type": "startEvent", "name": "Invoice Received" },
    --     "task1": { "type": "userTask", "name": "Review Invoice", "assignee": "finance-team" },
    --     "gw1": { "type": "exclusiveGateway", "name": "Amount Check" },
    --     ...
    --   },
    --   "sequence_flows": [
    --     { "from": "start1", "to": "task1" },
    --     { "from": "task1", "to": "gw1" },
    --     ...
    --   ],
    --   "sla_definitions": [
    --     { "element": "task1", "duration": "PT48H", "escalation": "reassign" }
    --   ]
    -- }
    parsed_model    JSONB NOT NULL DEFAULT '{}',
    
    -- Optional linked DMN definition
    dmn_xml         TEXT,
    dmn_parsed      JSONB,
    
    deployed_by     UUID NOT NULL REFERENCES users(id),
    deployed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, key, version)
);

CREATE INDEX idx_process_defs_tenant_key ON process_definitions(tenant_id, key);

CREATE TABLE process_instances (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    definition_id   UUID NOT NULL REFERENCES process_definitions(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    business_key    TEXT,
    status          TEXT NOT NULL DEFAULT 'active',      -- active, suspended, completed, terminated
    
    -- Current process variables as JSONB
    -- Example: {
    --   "invoice_number": "INV-2026-1234",
    --   "amount": 45000.00,
    --   "currency": "USD",
    --   "vendor": { "id": "v-123", "name": "Acme Corp" },
    --   "approvals": [
    --     { "user": "jane@acme.com", "decision": "approved", "at": "2026-05-10T14:30:00Z" }
    --   ]
    -- }
    variables       JSONB NOT NULL DEFAULT '{}',
    
    -- Active token positions (which BPMN elements currently have tokens)
    active_tokens   JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   { "element_id": "task1", "token_id": "t1", "arrived_at": "2026-05-10T14:00:00Z" }
    -- ]
    
    -- Incident tracking
    incidents       JSONB NOT NULL DEFAULT '[]',
    -- Example: [
    --   { "element_id": "service1", "type": "job_failed", "message": "API timeout", "at": "..." }
    -- ]
    
    started_by      UUID REFERENCES users(id),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    parent_instance_id UUID REFERENCES process_instances(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proc_inst_definition ON process_instances(definition_id);
CREATE INDEX idx_proc_inst_tenant_status ON process_instances(tenant_id, status);
CREATE INDEX idx_proc_inst_business_key ON process_instances(tenant_id, business_key);
-- GIN index for querying by process variable values
CREATE INDEX idx_proc_inst_variables ON process_instances USING gin(variables jsonb_path_ops);

-- ============================================================
-- USER TASKS
-- ============================================================

CREATE TABLE user_tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    instance_id     UUID NOT NULL REFERENCES process_instances(id) ON DELETE CASCADE,
    element_id      TEXT NOT NULL,                       -- BPMN element ID
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    assignee_id     UUID REFERENCES users(id),
    candidate_group TEXT,
    priority        INTEGER NOT NULL DEFAULT 50,
    due_date        TIMESTAMPTZ,
    status          TEXT NOT NULL DEFAULT 'created',
    
    -- Form definition and submission data as JSONB
    -- Example form_schema: {
    --   "fields": [
    --     { "key": "decision", "type": "select", "options": ["approve", "reject", "escalate"] },
    --     { "key": "comments", "type": "textarea", "required": false }
    --   ]
    -- }
    form_schema     JSONB,
    form_data       JSONB,                               -- submitted form data
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_user_tasks_assignee ON user_tasks(assignee_id) WHERE status IN ('created', 'assigned');
CREATE INDEX idx_user_tasks_tenant ON user_tasks(tenant_id, status);

-- ============================================================
-- ACTIVE TIMERS (shared by workflows and BPMN processes)
-- ============================================================

CREATE TABLE active_timers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    owner_type      TEXT NOT NULL,                       -- workflow_execution, process_instance
    owner_id        UUID NOT NULL,                       -- execution or instance ID
    timer_type      TEXT NOT NULL,                       -- sla, delay, cron, boundary_event
    fire_at         TIMESTAMPTZ NOT NULL,
    
    -- Timer-specific config as JSONB
    -- Example (SLA): { "element_id": "task1", "escalation": "reassign", "escalate_to": "manager" }
    -- Example (delay): { "node_id": "n5", "resume_data": {...} }
    config          JSONB NOT NULL DEFAULT '{}',
    
    status          TEXT NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_active_timers_fire ON active_timers(fire_at) WHERE status = 'active';
```

### Connectors & Credentials

```sql
-- ============================================================
-- CONNECTORS
-- Connector definitions use JSONB heavily because each
-- connector has completely different authentication, action,
-- and trigger schemas.
-- ============================================================

CREATE TABLE connectors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug            TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    description     TEXT,
    icon_url        TEXT,
    category        TEXT,                                -- crm, communication, storage, erp, ai
    auth_type       TEXT NOT NULL,                       -- oauth2, api_key, basic, none
    
    -- Auth configuration schema (varies completely by connector)
    -- Example (OAuth2): {
    --   "auth_url": "https://slack.com/oauth/v2/authorize",
    --   "token_url": "https://slack.com/api/oauth.v2.access",
    --   "scopes": ["chat:write", "channels:read"],
    --   "pkce": true
    -- }
    -- Example (API Key): {
    --   "header_name": "X-Api-Key",
    --   "key_format": "Bearer {{key}}"
    -- }
    auth_config     JSONB NOT NULL DEFAULT '{}',
    
    -- Full OpenAPI spec for auto-generated connectors
    openapi_spec    JSONB,
    
    -- Actions and triggers defined as JSONB arrays
    -- Example actions: [
    --   {
    --     "key": "send_message",
    --     "name": "Send Message",
    --     "description": "Send a message to a channel",
    --     "input_schema": { "type": "object", "properties": { "channel": {...}, "text": {...} } },
    --     "output_schema": { "type": "object", "properties": { "ts": {...}, "ok": {...} } }
    --   },
    --   {
    --     "key": "create_channel",
    --     "name": "Create Channel",
    --     ...
    --   }
    -- ]
    actions         JSONB NOT NULL DEFAULT '[]',
    
    -- Example triggers: [
    --   {
    --     "key": "new_message",
    --     "name": "New Message in Channel",
    --     "type": "webhook",
    --     "output_schema": { "type": "object", "properties": { "text": {...}, "user": {...} } }
    --   }
    -- ]
    triggers        JSONB NOT NULL DEFAULT '[]',
    
    is_builtin      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_connectors_category ON connectors(category);
-- GIN index to find connectors by action key
CREATE INDEX idx_connectors_actions ON connectors USING gin(actions jsonb_path_ops);

CREATE TABLE credentials (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    connector_id    UUID NOT NULL REFERENCES connectors(id),
    name            TEXT NOT NULL,
    auth_type       TEXT NOT NULL,
    
    -- Encrypted credential data (varies by auth type)
    encrypted_data  BYTEA NOT NULL,
    
    -- OAuth-specific metadata (relational for query/lifecycle management)
    oauth_scopes    TEXT[],
    oauth_expires_at TIMESTAMPTZ,
    
    created_by      UUID NOT NULL REFERENCES users(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_used_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_credentials_tenant ON credentials(tenant_id);
```

### AI Agent Orchestration

```sql
-- ============================================================
-- AI AGENTS
-- Agent definitions use JSONB for tool configs, guardrails,
-- and memory because these vary enormously by model provider
-- and use case.
-- ============================================================

CREATE TABLE ai_agents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    
    -- Model configuration (varies by provider)
    model_provider  TEXT NOT NULL,
    model_name      TEXT NOT NULL,
    -- Example model_config: {
    --   "temperature": 0.7,
    --   "max_tokens": 4096,
    --   "top_p": 0.95,
    --   "api_base": "https://api.openai.com/v1",  -- for self-hosted models
    --   "response_format": "json"
    -- }
    model_config    JSONB NOT NULL DEFAULT '{}',
    
    system_prompt   TEXT NOT NULL,
    
    -- Tools available to the agent (references connector actions + custom tools)
    -- Example: [
    --   { "type": "connector", "connector": "slack", "action": "send_message", "credential_id": "..." },
    --   { "type": "connector", "connector": "salesforce", "action": "query_records", "credential_id": "..." },
    --   { "type": "code", "language": "python", "sandbox": true },
    --   { "type": "sub_workflow", "workflow_id": "..." }
    -- ]
    tools           JSONB NOT NULL DEFAULT '[]',
    
    -- Policy guardrails
    -- Example: {
    --   "max_iterations": 20,
    --   "max_cost_usd": 5.00,
    --   "allowed_actions": ["read", "notify"],
    --   "forbidden_actions": ["delete", "transfer_funds"],
    --   "require_approval_for": ["send_email_external"],
    --   "escalate_on": ["confidence_below_0.7", "cost_exceeded"]
    -- }
    policy_guardrails JSONB NOT NULL DEFAULT '{}',
    
    -- Memory configuration
    -- Example: {
    --   "short_term_max_messages": 50,
    --   "long_term_enabled": true,
    --   "embedding_model": "text-embedding-3-small",
    --   "retrieval_top_k": 5
    -- }
    memory_config   JSONB NOT NULL DEFAULT '{}',
    
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_agents_tenant ON ai_agents(tenant_id);

CREATE TABLE ai_agent_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id        UUID NOT NULL REFERENCES ai_agents(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    
    -- Linking to workflow or process context
    workflow_execution_id UUID REFERENCES workflow_executions(id),
    process_instance_id   UUID REFERENCES process_instances(id),
    
    status          TEXT NOT NULL DEFAULT 'running',
    goal            TEXT NOT NULL,
    
    -- Full reasoning trace as JSONB array
    -- Example: [
    --   { "step": 1, "type": "thought", "content": "I need to check the invoice amount...",
    --     "tokens": 150, "at": "2026-05-10T14:30:01Z" },
    --   { "step": 2, "type": "action", "tool": "sap.get_purchase_order",
    --     "input": { "po_number": "PO-1234" },
    --     "output": { "amount": 45000, "status": "approved" },
    --     "tokens": 200, "duration_ms": 1200, "at": "2026-05-10T14:30:02Z" },
    --   { "step": 3, "type": "decision", "content": "Amount matches PO. Approving.",
    --     "confidence": 0.95, "tokens": 100, "at": "2026-05-10T14:30:03Z" }
    -- ]
    reasoning_trace JSONB NOT NULL DEFAULT '[]',
    
    -- Final output
    output_data     JSONB,
    
    -- Cost tracking
    total_tokens    INTEGER NOT NULL DEFAULT 0,
    total_cost_usd  NUMERIC(10,6) NOT NULL DEFAULT 0,
    
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    duration_ms     BIGINT
);

CREATE INDEX idx_ai_exec_agent ON ai_agent_executions(agent_id);
CREATE INDEX idx_ai_exec_tenant ON ai_agent_executions(tenant_id);
CREATE INDEX idx_ai_exec_started ON ai_agent_executions(started_at DESC);

-- Agent long-term memory (with pgvector for semantic search)
CREATE TABLE ai_agent_memory (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id        UUID NOT NULL REFERENCES ai_agents(id) ON DELETE CASCADE,
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    memory_type     TEXT NOT NULL,                       -- episodic, semantic, procedural
    content         TEXT NOT NULL,
    
    -- Metadata as JSONB for flexible annotation
    -- Example: { "source_execution": "...", "relevance_score": 0.92, "tags": ["invoice", "sap"] }
    metadata        JSONB NOT NULL DEFAULT '{}',
    
    embedding       VECTOR(1536),
    expires_at      TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_agent_memory_agent ON ai_agent_memory(agent_id);
CREATE INDEX idx_agent_memory_embedding ON ai_agent_memory USING ivfflat (embedding vector_cosine_ops);
```

### Process Mining & Analytics

```sql
-- ============================================================
-- EVENT LOG FOR PROCESS MINING
-- Uses relational columns for XES required attributes and
-- JSONB for variable XES extension attributes.
-- ============================================================

CREATE TABLE event_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    
    -- Source tracking
    source_type     TEXT NOT NULL,                       -- workflow, bpmn_process, external
    source_id       UUID,                                -- workflow_id or definition_id
    
    -- XES required attributes as relational columns (indexed)
    case_id         TEXT NOT NULL,                       -- XES concept:name at trace level
    activity_name   TEXT NOT NULL,                       -- XES concept:name at event level
    lifecycle       TEXT NOT NULL DEFAULT 'complete',    -- XES lifecycle:transition
    resource        TEXT,                                -- XES org:resource
    timestamp       TIMESTAMPTZ NOT NULL,                -- XES time:timestamp
    
    -- XES extension attributes as JSONB (varies by domain)
    -- Example: {
    --   "cost:total": 150.00,
    --   "cost:currency": "USD",
    --   "custom:department": "finance",
    --   "custom:region": "EMEA"
    -- }
    attributes      JSONB NOT NULL DEFAULT '{}',
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_event_log_tenant ON event_log(tenant_id);
CREATE INDEX idx_event_log_case ON event_log(case_id);
CREATE INDEX idx_event_log_activity ON event_log(activity_name);
CREATE INDEX idx_event_log_timestamp ON event_log(timestamp);
CREATE INDEX idx_event_log_source ON event_log(source_type, source_id);
-- GIN index for querying by extension attributes
CREATE INDEX idx_event_log_attributes ON event_log USING gin(attributes jsonb_path_ops);

-- ============================================================
-- ANALYTICS & CONFORMANCE
-- ============================================================

CREATE TABLE process_analytics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    analysis_type   TEXT NOT NULL,                       -- conformance, bottleneck, variant, prediction
    source_type     TEXT NOT NULL,
    source_id       UUID,
    
    -- Analysis results as JSONB (structure varies by analysis type)
    -- Example (conformance): {
    --   "fitness": 0.87,
    --   "precision": 0.92,
    --   "deviations": [
    --     { "case": "C-123", "expected": "review", "actual": "skip_to_approve", "at": "..." }
    --   ]
    -- }
    -- Example (bottleneck): {
    --   "bottlenecks": [
    --     { "activity": "Manager Approval", "avg_wait_hours": 18.5, "p95_wait_hours": 72, "cases": 342 }
    --   ]
    -- }
    results         JSONB NOT NULL,
    
    computed_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_analytics_tenant ON process_analytics(tenant_id, analysis_type);
```

### External Events & Audit

```sql
-- ============================================================
-- EXTERNAL EVENTS (CloudEvents)
-- ============================================================

CREATE TABLE cloud_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    
    -- CloudEvents required attributes as relational columns
    ce_id           TEXT NOT NULL,
    ce_source       TEXT NOT NULL,
    ce_type         TEXT NOT NULL,
    ce_specversion  TEXT NOT NULL DEFAULT '1.0',
    
    -- CloudEvents optional attributes
    ce_subject      TEXT,
    ce_time         TIMESTAMPTZ,
    
    -- Payload and extensions as JSONB
    data            JSONB,
    extensions      JSONB NOT NULL DEFAULT '{}',
    
    processed       BOOLEAN NOT NULL DEFAULT false,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cloud_events_type ON cloud_events(tenant_id, ce_type);
CREATE INDEX idx_cloud_events_unprocessed ON cloud_events(tenant_id) WHERE processed = false;

-- ============================================================
-- WEBHOOKS & SCHEDULES
-- ============================================================

CREATE TABLE webhooks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    workflow_id     UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    path            TEXT NOT NULL UNIQUE,
    method          TEXT NOT NULL DEFAULT 'POST',
    secret_hash     TEXT,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE scheduled_triggers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    workflow_id     UUID NOT NULL REFERENCES workflows(id) ON DELETE CASCADE,
    cron_expression TEXT NOT NULL,
    timezone        TEXT NOT NULL DEFAULT 'UTC',
    next_fire_at    TIMESTAMPTZ NOT NULL,
    last_fired_at   TIMESTAMPTZ,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sched_triggers_next ON scheduled_triggers(next_fire_at) WHERE is_active = true;

-- ============================================================
-- AUDIT LOG
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    actor_type      TEXT NOT NULL,                       -- user, ai_agent, system
    actor_id        UUID,
    action          TEXT NOT NULL,
    resource_type   TEXT NOT NULL,
    resource_id     UUID NOT NULL,
    
    -- Action-specific details as JSONB
    -- Example: { "old_status": "draft", "new_status": "active", "ip": "192.168.1.1" }
    details         JSONB NOT NULL DEFAULT '{}',
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_tenant ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);

-- ============================================================
-- DATA RETENTION POLICIES
-- ============================================================

CREATE TABLE data_retention_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    resource_type   TEXT NOT NULL,
    retention_days  INTEGER NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, resource_type)
);
```

---

## Example Queries

### Find all workflows using a specific connector

```sql
-- Which workflows use the "slack" connector?
SELECT w.id, w.name, w.status
FROM workflows w
WHERE w.tenant_id = '...'
  AND w.definition @> '{"nodes": [{"connector": "slack"}]}';
```

### Query process instances by variable value

```sql
-- Find all active invoice processes where amount > $10,000
SELECT pi.id, pi.business_key, pi.variables->>'amount' AS amount
FROM process_instances pi
WHERE pi.tenant_id = '...'
  AND pi.status = 'active'
  AND (pi.variables->>'amount')::numeric > 10000;
```

### Process mining: variant analysis

```sql
-- Find the most common process variants
SELECT
    string_agg(el.activity_name, ' -> ' ORDER BY el.timestamp) AS variant,
    COUNT(DISTINCT el.case_id) AS case_count
FROM event_log el
WHERE el.tenant_id = '...'
  AND el.source_id = '...'
  AND el.lifecycle = 'complete'
GROUP BY el.case_id
ORDER BY case_count DESC
LIMIT 20;
```

### AI agent cost report with reasoning step analysis

```sql
-- Agent executions with step-type breakdown
SELECT
    ae.id,
    ae.goal,
    ae.total_cost_usd,
    jsonb_array_length(ae.reasoning_trace) AS total_steps,
    (SELECT COUNT(*) FROM jsonb_array_elements(ae.reasoning_trace) elem
     WHERE elem->>'type' = 'action') AS tool_calls
FROM ai_agent_executions ae
WHERE ae.tenant_id = '...'
  AND ae.started_at >= now() - INTERVAL '7 days'
ORDER BY ae.total_cost_usd DESC;
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Multi-Tenancy & Identity | 3 | tenants, users, tenant_memberships |
| Workflows & Execution | 4 | workflows, workflow_versions, workflow_executions, node_executions |
| BPMN Process Governance | 3 | process_definitions, process_instances, user_tasks |
| Connectors & Credentials | 2 | connectors (actions/triggers in JSONB), credentials |
| AI Agent Orchestration | 3 | ai_agents, ai_agent_executions, ai_agent_memory |
| Timers | 1 | active_timers |
| Process Mining & Analytics | 2 | event_log, process_analytics |
| External Events | 1 | cloud_events |
| Webhooks & Schedules | 2 | webhooks, scheduled_triggers |
| Audit & Retention | 2 | audit_log, data_retention_policies |
| **Total** | **23** | Significantly fewer than the 44-table normalised model |

---

## Key Design Decisions

1. **Workflow definition as a single JSONB document.** The entire node graph (nodes, edges, positions, configurations) is stored in `workflows.definition` as one JSONB blob. This mirrors how n8n, ActivePieces, and Power Automate actually store flow definitions. The trade-off is that you cannot query individual nodes via SQL foreign keys, but GIN indexes on the JSONB column enable containment queries (e.g., "find workflows using the Slack connector"). For most operations, the application loads the full definition into memory anyway.

2. **Connector actions and triggers as JSONB arrays within the connector row.** Rather than separate `connector_actions` and `connector_triggers` tables, each connector stores its actions and triggers as JSONB arrays. This dramatically reduces the table count and simplifies connector registration (one INSERT instead of N+1). The JSON Schema definitions within each action/trigger entry provide runtime validation without database-level constraints.

3. **AI agent reasoning trace as a JSONB array.** The full reasoning chain (thought-action-observation steps) is stored as a JSONB array in `ai_agent_executions.reasoning_trace`. This is simpler than a separate `reasoning_steps` table and captures the full trace in a single row. JSONB array functions (`jsonb_array_elements`, `jsonb_array_length`) enable analytical queries against the trace.

4. **Process instance variables and active tokens as JSONB.** Process variables are inherently unstructured (they depend on the specific process definition), so JSONB is the natural storage format. Active token positions are stored as a JSONB array within the process instance row rather than a separate `process_tokens` table, reducing joins for the common operation of "get current state of this process instance."

5. **GIN indexes for JSONB queryability.** PostgreSQL GIN indexes with `jsonb_path_ops` enable efficient containment queries (`@>` operator) against JSONB columns. The `workflows.definition` GIN index enables queries like "find all workflows using connector X" without parsing every workflow definition.

6. **Relational columns for XES required attributes in the event log.** While the event log uses JSONB for variable XES extension attributes, the XES required attributes (`case_id`, `activity_name`, `lifecycle`, `resource`, `timestamp`) are relational columns with dedicated indexes. This ensures process mining queries (which filter and group by these attributes) perform well, while extension attributes remain flexible.

7. **Single `process_analytics` table with JSONB results.** Conformance checking, bottleneck analysis, variant analysis, and predictive analytics all produce different result structures. Rather than creating separate tables for each analysis type, a single `process_analytics` table stores results as JSONB with an `analysis_type` discriminator. This makes it trivial to add new analysis types without DDL changes.

8. **23 tables versus 44 in the normalised model.** The JSONB approach nearly halves the table count by consolidating type-specific tables into JSONB columns. This reduces migration complexity, speeds up development, and simplifies backup/restore operations. The trade-off is that data integrity for JSONB-embedded structures must be enforced in application code rather than database constraints.

9. **Tags as PostgreSQL arrays instead of junction tables.** Workflow tags are stored as `TEXT[]` arrays with a GIN index, eliminating the need for `tags` and `workflow_tags` junction tables. This simplifies tagging queries (`WHERE tags @> ARRAY['production', 'finance']`) at the cost of not being able to enforce tag name uniqueness at the database level.

10. **Tenant settings as JSONB for multi-jurisdiction flexibility.** Tenant-level configuration (feature flags, data residency, SSO config, GDPR retention settings, plan limits) varies enormously across jurisdictions and pricing tiers. Storing this as JSONB avoids the need for a settings table with dozens of nullable columns or an EAV pattern. Application-level validation against a JSON Schema ensures configuration correctness.
