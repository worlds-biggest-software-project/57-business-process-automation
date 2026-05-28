# Data Model Suggestion 4: Graph-Relational Hybrid

> Project: Business Process Automation · Created: 2026-05-12

## Philosophy

The graph-relational hybrid model uses standard PostgreSQL relational tables for operational CRUD (tenants, users, credentials, definitions) combined with a property graph layer for relationship-intensive queries. Business process automation is fundamentally a graph problem: workflows are directed acyclic graphs of nodes and edges; BPMN processes are annotated control-flow graphs; organisational hierarchies determine approval chains; connector dependency maps determine which workflows break when an API changes; and AI agent tool chains form dynamic graphs of reasoning and action.

The graph layer can be implemented in two ways, both covered in this model: (a) PostgreSQL-native using `graph_nodes` and `graph_edges` tables with recursive CTEs for traversal, or (b) a dedicated graph database (Neo4j, Amazon Neptune) connected via the application layer. This model presents the PostgreSQL-native approach for deployment simplicity, with notes on where a dedicated graph database would improve performance. The PostgreSQL `ltree` extension is used for hierarchical data (organisational structures, folder trees) where the hierarchy is deep but the query pattern is primarily ancestor/descendant lookups.

The key architectural insight is that BPA platforms face three types of graph queries that are expensive in purely relational models: (1) **dependency impact analysis** -- "if the Salesforce API is down, which workflows, process definitions, and AI agents are affected?" requires traversing the connector-to-workflow-to-process dependency graph; (2) **organisational approval chains** -- "who can approve this purchase order?" requires traversing the reporting hierarchy with delegation rules; and (3) **process variant analysis** -- "what are the most common paths through this process?" requires graph pattern matching on execution traces. A graph-relational hybrid handles all three naturally.

**Best for:** Organisations with complex organisational hierarchies, deep connector dependency chains, multi-step approval workflows, and need for impact analysis when external services change.

**Trade-offs:**
- (+) Natural fit for dependency impact analysis, approval chains, and process flow traversal
- (+) Organisational hierarchy queries (reports-to, delegates-to) are fast with graph traversal or ltree
- (+) Process variant analysis as graph pattern matching is more intuitive than SQL string aggregation
- (+) Connector dependency mapping enables proactive alerting when upstream APIs change
- (+) PostgreSQL-native implementation avoids the operational overhead of a separate graph database
- (-) Recursive CTEs in PostgreSQL are slower than native graph databases for deep traversals (>10 hops)
- (-) The `graph_nodes`/`graph_edges` pattern adds complexity; developers must understand both relational and graph query patterns
- (-) Graph indexes in PostgreSQL (via recursive CTEs) are less optimised than purpose-built graph engines
- (-) Migration to a dedicated graph database later requires refactoring the graph layer
- (-) More complex schema than the hybrid JSONB approach for teams that do not need deep graph queries

---

## Standards Alignment

| Standard | How It's Used |
|----------|---------------|
| BPMN 2.0 (ISO/IEC 19510:2013) | BPMN process flow modelled as a directed graph in `graph_nodes`/`graph_edges`; enables graph-based variant analysis and conformance checking |
| DMN 1.3 (OMG) | Decision requirement diagrams modelled as graph structures linking decisions, inputs, and knowledge sources |
| IEEE 1849-2023 (XES) | Process mining event log with execution paths modelled as graph edges for variant pattern matching |
| CloudEvents v1.0 (CNCF) | Event routing modelled as graph edges between event sources, topics, and subscriber workflows |
| ISO 3166-1/2 | Jurisdiction hierarchy modelled using `ltree` for geographic approval routing |
| OpenAPI 3.2 | Connector API dependencies modelled as graph edges for impact analysis |
| OAuth 2.0 (RFC 6749) | Credential-to-connector-to-workflow dependency chain tracked in the graph layer |

---

## Relational Tables (Operational CRUD)

### Core Entities

```sql
-- ============================================================
-- CORE RELATIONAL TABLES
-- Standard operational tables. The graph layer references
-- these via graph_nodes.entity_id.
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
    last_login_at   TIMESTAMPTZ,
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

CREATE INDEX idx_tenant_memberships_tenant ON tenant_memberships(tenant_id);
CREATE INDEX idx_tenant_memberships_user ON tenant_memberships(user_id);

-- ============================================================
-- ORGANISATIONAL HIERARCHY (ltree)
-- Models reporting chains, departments, and approval authority
-- using PostgreSQL ltree for fast ancestor/descendant queries.
-- ============================================================

CREATE EXTENSION IF NOT EXISTS ltree;

CREATE TABLE org_units (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    unit_type       TEXT NOT NULL,                       -- company, division, department, team
    path            LTREE NOT NULL,                      -- e.g., 'acme.engineering.platform'
    manager_id      UUID REFERENCES users(id),
    metadata        JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_org_units_path ON org_units USING gist(path);
CREATE INDEX idx_org_units_tenant ON org_units(tenant_id);

-- Example queries:
-- All sub-units of engineering: SELECT * FROM org_units WHERE path <@ 'acme.engineering';
-- All ancestors of platform team: SELECT * FROM org_units WHERE path @> 'acme.engineering.platform';
-- Direct children: SELECT * FROM org_units WHERE path ~ 'acme.engineering.*{1}';

CREATE TABLE user_org_assignments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    org_unit_id     UUID NOT NULL REFERENCES org_units(id) ON DELETE CASCADE,
    role_in_unit    TEXT NOT NULL DEFAULT 'member',      -- member, lead, manager, director
    is_primary      BOOLEAN NOT NULL DEFAULT true,
    effective_from  DATE NOT NULL DEFAULT CURRENT_DATE,
    effective_to    DATE,                                -- NULL = current
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (user_id, org_unit_id, effective_from)
);

CREATE INDEX idx_user_org_user ON user_org_assignments(user_id);
CREATE INDEX idx_user_org_unit ON user_org_assignments(org_unit_id);

-- ============================================================
-- DELEGATION RULES
-- Who can approve on behalf of whom, and under what conditions
-- ============================================================

CREATE TABLE delegation_rules (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    delegator_id    UUID NOT NULL REFERENCES users(id),
    delegate_id     UUID NOT NULL REFERENCES users(id),
    scope           TEXT NOT NULL,                       -- all, process_type, amount_threshold
    conditions      JSONB NOT NULL DEFAULT '{}',
    -- Example: { "process_keys": ["invoice-approval"], "max_amount": 50000 }
    effective_from  DATE NOT NULL DEFAULT CURRENT_DATE,
    effective_to    DATE,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_delegation_delegator ON delegation_rules(delegator_id) WHERE is_active = true;
CREATE INDEX idx_delegation_delegate ON delegation_rules(delegate_id) WHERE is_active = true;
```

### Workflows, Processes & Connectors

```sql
-- ============================================================
-- WORKFLOW DEFINITIONS
-- ============================================================

CREATE TABLE workflows (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    description     TEXT,
    status          TEXT NOT NULL DEFAULT 'draft',
    current_version INTEGER NOT NULL DEFAULT 1,
    trigger_type    TEXT NOT NULL,
    trigger_config  JSONB NOT NULL DEFAULT '{}',
    definition      JSONB NOT NULL DEFAULT '{}',
    tags            TEXT[] NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES users(id),
    published_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_workflows_tenant ON workflows(tenant_id);
CREATE INDEX idx_workflows_status ON workflows(tenant_id, status);

CREATE TABLE workflow_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID NOT NULL REFERENCES workflows(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    workflow_version INTEGER NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
    trigger_data    JSONB,
    result          JSONB NOT NULL DEFAULT '{}',
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    duration_ms     BIGINT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_wf_exec_workflow ON workflow_executions(workflow_id);
CREATE INDEX idx_wf_exec_tenant_status ON workflow_executions(tenant_id, status);

CREATE TABLE node_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    execution_id    UUID NOT NULL REFERENCES workflow_executions(id) ON DELETE CASCADE,
    node_id         TEXT NOT NULL,
    node_type       TEXT NOT NULL,
    status          TEXT NOT NULL DEFAULT 'pending',
    input_data      JSONB,
    output_data     JSONB,
    error_message   TEXT,
    started_at      TIMESTAMPTZ,
    completed_at    TIMESTAMPTZ,
    duration_ms     INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_node_exec_execution ON node_executions(execution_id);

-- ============================================================
-- BPMN PROCESSES
-- ============================================================

CREATE TABLE process_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    key             TEXT NOT NULL,
    name            TEXT NOT NULL,
    version         INTEGER NOT NULL DEFAULT 1,
    bpmn_xml        TEXT NOT NULL,
    parsed_model    JSONB NOT NULL DEFAULT '{}',
    deployed_by     UUID NOT NULL REFERENCES users(id),
    deployed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (tenant_id, key, version)
);

CREATE TABLE process_instances (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    definition_id   UUID NOT NULL REFERENCES process_definitions(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    business_key    TEXT,
    status          TEXT NOT NULL DEFAULT 'active',
    variables       JSONB NOT NULL DEFAULT '{}',
    active_tokens   JSONB NOT NULL DEFAULT '[]',
    started_by      UUID REFERENCES users(id),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_proc_inst_tenant_status ON process_instances(tenant_id, status);
CREATE INDEX idx_proc_inst_business_key ON process_instances(tenant_id, business_key);

CREATE TABLE user_tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    instance_id     UUID NOT NULL REFERENCES process_instances(id) ON DELETE CASCADE,
    element_id      TEXT NOT NULL,
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    name            TEXT NOT NULL,
    assignee_id     UUID REFERENCES users(id),
    candidate_group TEXT,
    priority        INTEGER NOT NULL DEFAULT 50,
    due_date        TIMESTAMPTZ,
    status          TEXT NOT NULL DEFAULT 'created',
    form_schema     JSONB,
    form_data       JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_user_tasks_assignee ON user_tasks(assignee_id) WHERE status IN ('created', 'assigned');

-- ============================================================
-- CONNECTORS & CREDENTIALS
-- ============================================================

CREATE TABLE connectors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug            TEXT NOT NULL UNIQUE,
    name            TEXT NOT NULL,
    description     TEXT,
    icon_url        TEXT,
    category        TEXT,
    auth_type       TEXT NOT NULL,
    auth_config     JSONB NOT NULL DEFAULT '{}',
    actions         JSONB NOT NULL DEFAULT '[]',
    triggers        JSONB NOT NULL DEFAULT '[]',
    is_builtin      BOOLEAN NOT NULL DEFAULT false,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE credentials (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    connector_id    UUID NOT NULL REFERENCES connectors(id),
    name            TEXT NOT NULL,
    encrypted_data  BYTEA NOT NULL,
    created_by      UUID NOT NULL REFERENCES users(id),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    last_used_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_credentials_tenant ON credentials(tenant_id);

-- ============================================================
-- AI AGENTS
-- ============================================================

CREATE TABLE ai_agents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    model_provider  TEXT NOT NULL,
    model_name      TEXT NOT NULL,
    system_prompt   TEXT NOT NULL,
    model_config    JSONB NOT NULL DEFAULT '{}',
    tools           JSONB NOT NULL DEFAULT '[]',
    policy_guardrails JSONB NOT NULL DEFAULT '{}',
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ai_agent_executions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id        UUID NOT NULL REFERENCES ai_agents(id),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    workflow_execution_id UUID REFERENCES workflow_executions(id),
    process_instance_id   UUID REFERENCES process_instances(id),
    status          TEXT NOT NULL DEFAULT 'running',
    goal            TEXT NOT NULL,
    reasoning_trace JSONB NOT NULL DEFAULT '[]',
    output_data     JSONB,
    total_tokens    INTEGER NOT NULL DEFAULT 0,
    total_cost_usd  NUMERIC(10,6) NOT NULL DEFAULT 0,
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_ai_exec_tenant ON ai_agent_executions(tenant_id);
```

---

## Property Graph Layer

```sql
-- ============================================================
-- PROPERTY GRAPH LAYER
-- A generic graph structure stored in PostgreSQL that models
-- relationships between all entities in the platform.
--
-- This is NOT a replacement for the relational tables above.
-- It is a supplementary layer that enables graph traversal
-- queries across the domain.
-- ============================================================

CREATE TABLE graph_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    
    -- What relational entity does this node represent?
    entity_type     TEXT NOT NULL,
    -- Valid entity_types:
    -- 'workflow', 'workflow_node', 'process_definition', 'process_element',
    -- 'connector', 'connector_action', 'credential', 'ai_agent',
    -- 'user', 'org_unit', 'event_source', 'tag'
    
    entity_id       UUID NOT NULL,                       -- FK to the relational table (not enforced; polymorphic)
    
    -- Denormalised label for fast display without joining back to relational tables
    label           TEXT NOT NULL,
    
    -- Node properties (varies by entity_type)
    properties      JSONB NOT NULL DEFAULT '{}',
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    
    UNIQUE (tenant_id, entity_type, entity_id)
);

CREATE INDEX idx_graph_nodes_tenant ON graph_nodes(tenant_id);
CREATE INDEX idx_graph_nodes_type ON graph_nodes(entity_type);
CREATE INDEX idx_graph_nodes_entity ON graph_nodes(entity_type, entity_id);
CREATE INDEX idx_graph_nodes_properties ON graph_nodes USING gin(properties jsonb_path_ops);

CREATE TABLE graph_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    source_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    target_node_id  UUID NOT NULL REFERENCES graph_nodes(id) ON DELETE CASCADE,
    
    -- Relationship type
    edge_type       TEXT NOT NULL,
    -- Valid edge_types:
    -- 'uses_connector'        : workflow -> connector
    -- 'uses_credential'       : workflow -> credential
    -- 'uses_agent'            : workflow -> ai_agent
    -- 'triggers'              : connector_trigger -> workflow
    -- 'calls_action'          : workflow_node -> connector_action
    -- 'flows_to'              : process_element -> process_element (BPMN sequence flow)
    -- 'delegates_to'          : user -> user (approval delegation)
    -- 'reports_to'            : user -> user (organisational hierarchy)
    -- 'manages'               : user -> org_unit
    -- 'member_of'             : user -> org_unit
    -- 'depends_on'            : workflow -> workflow (sub-workflow dependency)
    -- 'subscribes_to'         : workflow -> event_source
    -- 'publishes_to'          : workflow -> event_source
    -- 'ai_tool'               : ai_agent -> connector_action (agent can use this tool)
    -- 'tagged_with'           : workflow -> tag
    
    -- Edge properties (varies by edge_type)
    -- Example (uses_connector): { "actions_used": ["send_message", "list_channels"] }
    -- Example (flows_to): { "condition": "amount > 10000", "bpmn_id": "flow_3" }
    -- Example (delegates_to): { "max_amount": 50000, "process_keys": ["invoice-approval"] }
    properties      JSONB NOT NULL DEFAULT '{}',
    
    -- Temporal validity for edges that change over time
    effective_from  TIMESTAMPTZ NOT NULL DEFAULT now(),
    effective_to    TIMESTAMPTZ,                          -- NULL = currently active
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_edges_source ON graph_edges(source_node_id);
CREATE INDEX idx_graph_edges_target ON graph_edges(target_node_id);
CREATE INDEX idx_graph_edges_type ON graph_edges(edge_type);
CREATE INDEX idx_graph_edges_tenant_type ON graph_edges(tenant_id, edge_type);
CREATE INDEX idx_graph_edges_active ON graph_edges(source_node_id, edge_type)
    WHERE effective_to IS NULL;
CREATE INDEX idx_graph_edges_properties ON graph_edges USING gin(properties jsonb_path_ops);
```

---

## Graph Query Examples

### Dependency Impact Analysis

```sql
-- "If the Salesforce connector is down, which workflows, AI agents,
--  and BPMN processes are affected?"
--
-- This is a 3-hop traversal:
--   connector -> [uses_connector] -> workflow -> [depends_on] -> parent_workflow
--   connector -> [ai_tool] -> ai_agent -> [uses_agent] -> workflow

WITH RECURSIVE impact AS (
    -- Seed: find the Salesforce connector node
    SELECT
        gn.id AS node_id,
        gn.entity_type,
        gn.entity_id,
        gn.label,
        0 AS depth,
        ARRAY[gn.id] AS path
    FROM graph_nodes gn
    WHERE gn.entity_type = 'connector'
      AND gn.entity_id = (SELECT id FROM connectors WHERE slug = 'salesforce')
      AND gn.tenant_id = '...'

    UNION ALL

    -- Traverse: follow reverse edges to find dependents
    SELECT
        gn2.id,
        gn2.entity_type,
        gn2.entity_id,
        gn2.label,
        i.depth + 1,
        i.path || gn2.id
    FROM impact i
    JOIN graph_edges ge ON ge.target_node_id = i.node_id
        AND ge.effective_to IS NULL                     -- only active edges
        AND ge.edge_type IN ('uses_connector', 'uses_credential', 'ai_tool',
                             'uses_agent', 'depends_on', 'calls_action')
    JOIN graph_nodes gn2 ON gn2.id = ge.source_node_id
    WHERE gn2.id != ALL(i.path)                         -- prevent cycles
      AND i.depth < 5                                    -- max traversal depth
)
SELECT entity_type, entity_id, label, depth
FROM impact
WHERE depth > 0
ORDER BY depth, entity_type;
```

### Approval Chain Resolution

```sql
-- "Who can approve this purchase order for $25,000?"
-- Traverse the organisational hierarchy upward from the requester,
-- checking delegation rules at each level.

WITH RECURSIVE approval_chain AS (
    -- Seed: the requester's manager
    SELECT
        u.id AS user_id,
        u.display_name,
        ou.path AS org_path,
        1 AS level
    FROM users u
    JOIN user_org_assignments uoa ON uoa.user_id = u.id
        AND uoa.effective_to IS NULL
    JOIN org_units ou ON ou.id = uoa.org_unit_id
    WHERE u.id = (
        SELECT manager_id FROM org_units
        WHERE id = (
            SELECT org_unit_id FROM user_org_assignments
            WHERE user_id = '...'  -- requester
              AND is_primary = true
              AND effective_to IS NULL
        )
    )

    UNION ALL

    -- Traverse: move up the org hierarchy
    SELECT
        u2.id,
        u2.display_name,
        ou2.path,
        ac.level + 1
    FROM approval_chain ac
    JOIN org_units ou_current ON ou_current.path = ac.org_path
    JOIN org_units ou2 ON ou_current.path <@ ou2.path
        AND nlevel(ou2.path) = nlevel(ou_current.path) - 1  -- direct parent
    JOIN users u2 ON u2.id = ou2.manager_id
    WHERE ac.level < 10
)
SELECT
    ac.user_id,
    ac.display_name,
    ac.level,
    -- Check if this person has a delegate who can also approve
    COALESCE(
        (SELECT d.delegate_id FROM delegation_rules d
         WHERE d.delegator_id = ac.user_id
           AND d.is_active = true
           AND (d.conditions->>'max_amount')::numeric >= 25000
           AND d.effective_to IS NULL
         LIMIT 1),
        NULL
    ) AS delegate_id
FROM approval_chain ac;
```

### Process Variant Analysis via Graph Pattern Matching

```sql
-- "What are the 10 most common paths through the invoice-approval process?"
-- Uses the graph to find all distinct paths from start to end events.

WITH RECURSIVE process_paths AS (
    -- Seed: start events in the process graph
    SELECT
        ge.target_node_id AS current_node,
        ARRAY[gn_start.label] AS path_labels,
        ARRAY[gn_start.id] AS path_ids,
        1 AS depth
    FROM graph_nodes gn_start
    JOIN graph_edges ge ON ge.source_node_id = gn_start.id
        AND ge.edge_type = 'flows_to'
        AND ge.effective_to IS NULL
    WHERE gn_start.entity_type = 'process_element'
      AND gn_start.properties->>'bpmn_type' = 'startEvent'
      AND gn_start.tenant_id = '...'
      -- Filter to a specific process definition
      AND EXISTS (
          SELECT 1 FROM graph_edges ge2
          WHERE ge2.target_node_id = gn_start.id
            AND ge2.edge_type = 'contains_element'
            AND ge2.source_node_id = (
                SELECT id FROM graph_nodes
                WHERE entity_type = 'process_definition'
                  AND entity_id = '...'
            )
      )

    UNION ALL

    SELECT
        ge.target_node_id,
        pp.path_labels || gn_next.label,
        pp.path_ids || gn_next.id,
        pp.depth + 1
    FROM process_paths pp
    JOIN graph_edges ge ON ge.source_node_id = pp.current_node
        AND ge.edge_type = 'flows_to'
        AND ge.effective_to IS NULL
    JOIN graph_nodes gn_next ON gn_next.id = ge.target_node_id
    WHERE gn_next.id != ALL(pp.path_ids)                -- prevent cycles
      AND pp.depth < 30                                   -- max path length
)
-- Find paths that end at an endEvent
SELECT
    array_to_string(pp.path_labels, ' -> ') AS variant,
    COUNT(*) AS frequency
FROM process_paths pp
JOIN graph_nodes gn_end ON gn_end.id = pp.current_node
WHERE gn_end.properties->>'bpmn_type' = 'endEvent'
GROUP BY pp.path_labels
ORDER BY frequency DESC
LIMIT 10;
```

### Connector Usage Map

```sql
-- "Show me which connectors are used by which workflows and AI agents"
-- Simple 1-hop graph query for a dependency dashboard.

SELECT
    gn_conn.label AS connector_name,
    ge.edge_type AS relationship,
    gn_user.entity_type AS used_by_type,
    gn_user.label AS used_by_name,
    ge.properties AS usage_details
FROM graph_nodes gn_conn
JOIN graph_edges ge ON ge.target_node_id = gn_conn.id
    AND ge.edge_type IN ('uses_connector', 'ai_tool', 'calls_action')
    AND ge.effective_to IS NULL
JOIN graph_nodes gn_user ON gn_user.id = ge.source_node_id
WHERE gn_conn.tenant_id = '...'
  AND gn_conn.entity_type = 'connector'
ORDER BY gn_conn.label, gn_user.entity_type;
```

---

## Process Mining & Event Log

```sql
-- ============================================================
-- EVENT LOG (same structure as Hybrid JSONB model)
-- Process mining queries benefit from graph representation
-- of execution paths.
-- ============================================================

CREATE TABLE event_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    source_type     TEXT NOT NULL,
    source_id       UUID,
    case_id         TEXT NOT NULL,
    activity_name   TEXT NOT NULL,
    lifecycle       TEXT NOT NULL DEFAULT 'complete',
    resource        TEXT,
    timestamp       TIMESTAMPTZ NOT NULL,
    attributes      JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_event_log_case ON event_log(case_id);
CREATE INDEX idx_event_log_activity ON event_log(activity_name);
CREATE INDEX idx_event_log_timestamp ON event_log(timestamp);

-- ============================================================
-- EXECUTION PATH GRAPH
-- Each workflow or process execution is recorded as a set of
-- edges in the graph, enabling graph-based variant analysis
-- and conformance checking.
-- ============================================================

CREATE TABLE execution_path_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    execution_id    UUID NOT NULL,                       -- workflow_execution or process_instance ID
    execution_type  TEXT NOT NULL,                       -- workflow, bpmn_process
    from_activity   TEXT NOT NULL,
    to_activity     TEXT NOT NULL,
    transition_time TIMESTAMPTZ NOT NULL,
    duration_ms     BIGINT,
    case_id         TEXT NOT NULL,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_exec_path_execution ON execution_path_edges(execution_id);
CREATE INDEX idx_exec_path_case ON execution_path_edges(case_id);
CREATE INDEX idx_exec_path_transition ON execution_path_edges(from_activity, to_activity);
```

---

## External Events, Audit & Timers

```sql
-- ============================================================
-- CLOUDEVENTS, WEBHOOKS, SCHEDULES
-- ============================================================

CREATE TABLE cloud_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    ce_id           TEXT NOT NULL,
    ce_source       TEXT NOT NULL,
    ce_type         TEXT NOT NULL,
    ce_subject      TEXT,
    ce_time         TIMESTAMPTZ,
    data            JSONB,
    extensions      JSONB NOT NULL DEFAULT '{}',
    processed       BOOLEAN NOT NULL DEFAULT false,
    received_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cloud_events_type ON cloud_events(tenant_id, ce_type);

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
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sched_triggers_next ON scheduled_triggers(next_fire_at) WHERE is_active = true;

CREATE TABLE active_timers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    owner_type      TEXT NOT NULL,
    owner_id        UUID NOT NULL,
    timer_type      TEXT NOT NULL,
    fire_at         TIMESTAMPTZ NOT NULL,
    config          JSONB NOT NULL DEFAULT '{}',
    status          TEXT NOT NULL DEFAULT 'active',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_active_timers_fire ON active_timers(fire_at) WHERE status = 'active';

-- ============================================================
-- AUDIT LOG
-- ============================================================

CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    actor_type      TEXT NOT NULL,
    actor_id        UUID,
    action          TEXT NOT NULL,
    resource_type   TEXT NOT NULL,
    resource_id     UUID NOT NULL,
    details         JSONB NOT NULL DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_audit_log_tenant ON audit_log(tenant_id, created_at DESC);
CREATE INDEX idx_audit_log_resource ON audit_log(resource_type, resource_id);

CREATE TABLE data_retention_policies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    resource_type   TEXT NOT NULL,
    retention_days  INTEGER NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    UNIQUE (tenant_id, resource_type)
);
```

---

## Graph Maintenance

```sql
-- ============================================================
-- GRAPH SYNCHRONISATION
-- The graph layer must be kept in sync with relational tables.
-- This is done via application-level event handlers or
-- PostgreSQL triggers.
-- ============================================================

-- Example trigger: when a workflow is created, add a graph node
CREATE OR REPLACE FUNCTION sync_workflow_to_graph()
RETURNS TRIGGER AS $$
BEGIN
    INSERT INTO graph_nodes (tenant_id, entity_type, entity_id, label, properties)
    VALUES (
        NEW.tenant_id,
        'workflow',
        NEW.id,
        NEW.name,
        jsonb_build_object(
            'status', NEW.status,
            'trigger_type', NEW.trigger_type,
            'version', NEW.current_version
        )
    )
    ON CONFLICT (tenant_id, entity_type, entity_id)
    DO UPDATE SET
        label = EXCLUDED.label,
        properties = EXCLUDED.properties;

    -- Parse workflow definition to create edges for connector dependencies
    -- (In practice, this would be done in application code for complex parsing)

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_workflow_graph_sync
AFTER INSERT OR UPDATE ON workflows
FOR EACH ROW EXECUTE FUNCTION sync_workflow_to_graph();

-- ============================================================
-- GRAPH STATISTICS
-- Precomputed graph metrics for dashboard display
-- ============================================================

CREATE TABLE graph_statistics (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    metric_type     TEXT NOT NULL,
    -- Example metric_types:
    -- 'connector_dependency_count': how many workflows depend on each connector
    -- 'approval_chain_depth': average/max depth of approval chains
    -- 'workflow_coupling': how many shared connectors between workflow pairs
    metric_data     JSONB NOT NULL,
    computed_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_graph_stats_tenant ON graph_statistics(tenant_id, metric_type);
```

---

## Table Count Summary

| Category | Tables | Notes |
|----------|--------|-------|
| Core Identity & Multi-Tenancy | 3 | tenants, users, tenant_memberships |
| Organisational Hierarchy | 3 | org_units (ltree), user_org_assignments, delegation_rules |
| Workflows & Execution | 3 | workflows, workflow_executions, node_executions |
| BPMN Processes | 3 | process_definitions, process_instances, user_tasks |
| Connectors & Credentials | 2 | connectors, credentials |
| AI Agents | 2 | ai_agents, ai_agent_executions |
| **Property Graph Layer** | **2** | **graph_nodes, graph_edges** |
| Process Mining | 2 | event_log, execution_path_edges |
| External Events | 1 | cloud_events |
| Webhooks & Schedules | 2 | webhooks, scheduled_triggers |
| Timers | 1 | active_timers |
| Audit & Retention | 2 | audit_log, data_retention_policies |
| Graph Infrastructure | 1 | graph_statistics |
| **Total** | **27** | |

---

## Key Design Decisions

1. **PostgreSQL-native property graph instead of a separate graph database.** The `graph_nodes` and `graph_edges` tables implement a property graph within PostgreSQL, avoiding the operational overhead of running Neo4j or Amazon Neptune alongside PostgreSQL. For the traversal depths typical in BPA (5-10 hops for dependency analysis, 3-5 for approval chains), PostgreSQL recursive CTEs provide adequate performance. If traversal performance becomes a bottleneck (>100ms for 10-hop queries on millions of edges), the graph layer can be migrated to a dedicated graph database without changing the relational tables.

2. **ltree for organisational hierarchies.** The PostgreSQL `ltree` extension provides efficient ancestor/descendant queries using path-based indexing (`<@`, `@>`, `~` operators). This is significantly faster than recursive CTEs for deep hierarchies and is the recommended PostgreSQL approach for tree-structured data. The `org_units.path` column (e.g., `acme.engineering.platform`) enables queries like "find all units under engineering" in a single indexed lookup.

3. **Temporal edges for evolving relationships.** Graph edges have `effective_from` and `effective_to` timestamps, enabling temporal queries like "which connectors was this workflow using on March 1st?" This is critical for audit and compliance: when a credential is rotated or a connector dependency changes, the old edge is closed (set `effective_to`) and a new edge is created, preserving the historical relationship graph.

4. **Graph synchronisation via triggers.** A PostgreSQL trigger (`sync_workflow_to_graph`) keeps graph nodes in sync with relational table changes. More complex synchronisation (e.g., parsing a workflow definition JSONB to extract connector dependencies and create edges) is handled in application code. This hybrid approach balances automatic consistency for simple mappings with flexibility for complex graph construction.

5. **Execution path edges for graph-based process mining.** The `execution_path_edges` table records actual activity-to-activity transitions during process execution. This supplements the standard `event_log` table and enables graph-pattern-based process mining queries: finding common paths, identifying bottleneck transitions, and computing directly-follows graphs using SQL aggregation on the `from_activity`/`to_activity` pair.

6. **Delegation rules as a first-class concept.** Unlike the other models which treat delegation as application logic, this model has explicit `delegation_rules` and `user_org_assignments` tables with temporal validity. Combined with the graph layer's `delegates_to` and `reports_to` edges, this enables sophisticated approval chain resolution that accounts for organisational changes over time.

7. **Polymorphic graph nodes via entity_type + entity_id.** Each graph node references a relational entity by type and ID without enforced foreign keys (since the target table varies). The `UNIQUE (tenant_id, entity_type, entity_id)` constraint ensures one graph node per relational entity. The trade-off is that referential integrity between graph nodes and relational tables must be maintained by application logic or triggers.

8. **Precomputed graph statistics.** The `graph_statistics` table stores precomputed graph metrics (connector dependency counts, approval chain depths, workflow coupling scores) to avoid expensive graph traversals on dashboard page loads. These statistics are recomputed periodically or on relevant graph changes.

9. **Dual query patterns.** Operational queries (list workflows, get execution status, manage credentials) use the relational tables directly. Analytical and relationship queries (impact analysis, approval chains, dependency maps, variant analysis) use the graph layer. This separation ensures that graph layer complexity does not slow down operational CRUD performance.

10. **Natural migration path to dedicated graph databases.** If the platform scales beyond what PostgreSQL recursive CTEs can handle (millions of nodes, billions of edges, deep traversals), the `graph_nodes` and `graph_edges` tables can be migrated to Neo4j or Amazon Neptune. The relational tables remain in PostgreSQL, and the application layer switches its graph queries from recursive CTEs to Cypher or Gremlin. The polymorphic `entity_type`/`entity_id` pattern maps naturally to graph database node labels and properties.
