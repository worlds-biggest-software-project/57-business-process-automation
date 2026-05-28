# Business Process Automation -- Development Plan

> Project: Business Process Automation (Candidate #57)
> Created: 2026-05-25
> Status: Planning

---

## 1. Technology Decisions

### 1.1 Architecture Overview

The platform is a modular, multi-tenant BPA system with four pillars: (1) trigger-action workflow execution, (2) BPMN process governance, (3) AI-native agent orchestration, and (4) process mining intelligence. It targets self-hosted, cloud-managed, and embedded deployment modes under a permissive open-source licence.

### 1.2 Language & Runtime

| Layer | Choice | Rationale |
|-------|--------|-----------|
| API Server | **TypeScript / Node.js** (Fastify) | n8n and ActivePieces both use TypeScript; largest contributor pool in the workflow automation space; excellent async I/O for webhook ingestion; Fastify offers 2-3x throughput over Express with schema-based validation |
| Workflow Engine | **TypeScript** | Same language as the API server avoids polyglot complexity in the MVP; code nodes run in V8 isolates for sandboxing |
| BPMN Execution Engine | **TypeScript** wrapping **Camunda Zeebe gRPC client** (`@camunda8/sdk`) | Zeebe is Apache 2.0 and the best-in-class BPMN 2.0 engine; the TypeScript SDK is officially maintained; avoids reimplementing BPMN semantics |
| Frontend | **React 19** + **Next.js 15** (App Router) | React dominates the workflow builder ecosystem; Next.js provides SSR for dashboards, API routes for BFF, and a mature deployment story |
| Canvas / Flow Editor | **React Flow** (MIT) | Purpose-built for node-graph UIs; used by n8n's frontend; supports custom node renderers, minimap, and keyboard shortcuts |
| Process Mining Algorithms | **Python** microservice | Academic process mining libraries (PM4Py, Apache 2.0) are Python-native; algorithm-heavy work benefits from NumPy/pandas; isolated as a gRPC microservice to keep the core TypeScript |
| CLI | **TypeScript** (Commander.js) | Consistent with the API server; enables `bpa deploy`, `bpa workflow run`, `bpa connector create` developer workflows |

### 1.3 Database

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Primary Database | **PostgreSQL 16+** | Industry standard for BPA (Camunda 7, n8n, ActivePieces all use PostgreSQL); JSONB + GIN indexes for semi-structured data; pgvector for agent memory embeddings; ltree for organisational hierarchies; partitioning for event log scalability |
| Data Model | **Hybrid Relational + JSONB** (Data Model Suggestion 3) | Best MVP velocity: 23 tables vs 44 (normalised) or 27 (graph-relational); JSONB for workflow definitions, connector configs, and AI agent reasoning traces mirrors how n8n/ActivePieces store data; relational columns for XES-required attributes enable efficient process mining queries; can evolve toward event-sourced patterns (Suggestion 2) for the audit layer without rewriting the core schema |
| Cache | **Redis 7** | Pub/sub for real-time execution updates; distributed locking for scheduled trigger deduplication; session caching for the web UI |
| Search | **PostgreSQL full-text search** (MVP) | Avoids Elasticsearch complexity in early phases; upgrade path to Meilisearch or Typesense when search volume justifies it |
| Vector Store | **pgvector** extension | Agent memory embeddings stored in-database; avoids a separate Pinecone/Weaviate dependency; production-proven at scale |

### 1.4 Infrastructure & Deployment

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Containerisation | **Docker** + **Docker Compose** (dev/self-hosted) | Standard self-hosting approach; n8n and ActivePieces both ship Docker images |
| Orchestration | **Kubernetes** (Helm charts, production) | Enterprise self-hosted and cloud-managed deployments; Zeebe is designed for K8s |
| CI/CD | **GitHub Actions** | Community standard; free for OSS; matrix builds for Node.js and Python services |
| Observability | **OpenTelemetry** -> **Grafana** stack (Loki, Tempo, Mimir) | Vendor-neutral telemetry; self-hostable; Grafana dashboards for process performance metrics |
| Message Queue | **Redis Streams** (MVP) / **NATS JetStream** (scale) | Redis Streams for initial event-driven triggers; NATS JetStream for production-grade event bus when CloudEvents volume grows |

### 1.5 Key Libraries & Standards

| Concern | Library/Standard | Licence |
|---------|------------------|---------|
| BPMN Execution | Camunda Zeebe (gRPC client) | Apache 2.0 |
| BPMN Rendering | bpmn-js (bpmn.io) | Apache 2.0 |
| DMN Evaluation | dmn-js + custom FEEL evaluator | Apache 2.0 |
| Process Mining | PM4Py | Apache 2.0 |
| AI Agent Framework | Vercel AI SDK + LangChain.js | Apache 2.0 / MIT |
| OAuth2/OIDC | arctic (Auth.js ecosystem) | MIT |
| API Documentation | OpenAPI 3.1 (Scalar for UI) | MIT |
| Event Format | CloudEvents v1.0 | Apache 2.0 |
| Schema Validation | Zod (TypeScript) + JSON Schema 2020-12 | MIT |
| ORM / Query Builder | Drizzle ORM | Apache 2.0 |
| Testing | Vitest (unit) + Playwright (E2E) | MIT |

### 1.6 Licence

**Apache 2.0.** Permits commercial use, modification, and distribution with attribution. Compatible with Camunda Zeebe (Apache 2.0), PM4Py (Apache 2.0), and ActivePieces (MIT). Avoids the commercial-use restrictions of n8n's Sustainable Use Licence.

---

## 2. Project Structure

```
bpa/
├── apps/
│   ├── web/                         # Next.js 15 frontend (App Router)
│   │   ├── src/
│   │   │   ├── app/                 # Next.js App Router pages
│   │   │   │   ├── (auth)/          # Login, register, SSO
│   │   │   │   ├── (dashboard)/     # Main dashboard
│   │   │   │   ├── workflows/       # Workflow builder & list
│   │   │   │   ├── processes/       # BPMN process designer & monitor
│   │   │   │   ├── agents/          # AI agent builder & execution logs
│   │   │   │   ├── connectors/      # Connector marketplace & config
│   │   │   │   ├── mining/          # Process mining dashboards
│   │   │   │   ├── settings/        # Tenant, user, RBAC settings
│   │   │   │   └── api/             # BFF API routes
│   │   │   ├── components/
│   │   │   │   ├── canvas/          # React Flow workflow canvas
│   │   │   │   ├── bpmn/            # bpmn-js BPMN modeller
│   │   │   │   ├── forms/           # Dynamic form builder
│   │   │   │   └── shared/          # Shared UI components
│   │   │   └── lib/                 # Client-side utilities
│   │   └── package.json
│   │
│   ├── api/                         # Fastify API server
│   │   ├── src/
│   │   │   ├── routes/              # Route handlers by domain
│   │   │   │   ├── workflows/
│   │   │   │   ├── executions/
│   │   │   │   ├── processes/
│   │   │   │   ├── connectors/
│   │   │   │   ├── agents/
│   │   │   │   ├── mining/
│   │   │   │   ├── webhooks/
│   │   │   │   ├── auth/
│   │   │   │   └── admin/
│   │   │   ├── services/            # Business logic layer
│   │   │   ├── engine/              # Workflow execution engine
│   │   │   │   ├── executor.ts      # Node-by-node execution
│   │   │   │   ├── scheduler.ts     # Cron & timer management
│   │   │   │   ├── sandbox.ts       # Code node V8 isolate
│   │   │   │   └── triggers.ts      # Webhook, poll, event triggers
│   │   │   ├── bpmn/                # BPMN/Zeebe integration layer
│   │   │   │   ├── zeebe-client.ts
│   │   │   │   ├── job-workers.ts
│   │   │   │   └── bpmn-parser.ts
│   │   │   ├── agents/              # AI agent runtime
│   │   │   │   ├── agent-runner.ts
│   │   │   │   ├── tool-executor.ts
│   │   │   │   ├── guardrails.ts
│   │   │   │   └── memory.ts
│   │   │   ├── connectors/          # Connector runtime
│   │   │   │   ├── registry.ts
│   │   │   │   ├── oauth-manager.ts
│   │   │   │   └── http-executor.ts
│   │   │   ├── middleware/          # Auth, tenant isolation, rate limiting
│   │   │   └── plugins/            # Fastify plugins
│   │   └── package.json
│   │
│   └── cli/                         # CLI tool
│       ├── src/
│       │   ├── commands/
│       │   └── index.ts
│       └── package.json
│
├── packages/
│   ├── db/                          # Drizzle ORM schema & migrations
│   │   ├── src/
│   │   │   ├── schema/              # Table definitions
│   │   │   ├── migrations/          # SQL migration files
│   │   │   └── seed/                # Seed data (dev connectors, etc.)
│   │   └── package.json
│   │
│   ├── shared/                      # Shared types, constants, utils
│   │   ├── src/
│   │   │   ├── types/               # TypeScript type definitions
│   │   │   ├── schemas/             # Zod validation schemas
│   │   │   └── constants/
│   │   └── package.json
│   │
│   ├── connectors/                  # Built-in connector implementations
│   │   ├── src/
│   │   │   ├── http/                # Generic HTTP connector
│   │   │   ├── slack/
│   │   │   ├── gmail/
│   │   │   ├── github/
│   │   │   ├── salesforce/
│   │   │   ├── postgresql/
│   │   │   └── ...
│   │   └── package.json
│   │
│   ├── connector-sdk/               # SDK for building custom connectors
│   │   ├── src/
│   │   │   ├── types.ts
│   │   │   ├── base-connector.ts
│   │   │   ├── auth/
│   │   │   └── testing/
│   │   └── package.json
│   │
│   └── embed-sdk/                   # Embeddable automation SDK for ISVs
│       ├── src/
│       └── package.json
│
├── services/
│   └── mining/                      # Python process mining microservice
│       ├── src/
│       │   ├── algorithms/          # PM4Py-based mining
│       │   ├── api/                 # gRPC service definitions
│       │   └── xes/                 # XES import/export
│       ├── pyproject.toml
│       └── Dockerfile
│
├── deploy/
│   ├── docker/
│   │   ├── Dockerfile.api
│   │   ├── Dockerfile.web
│   │   ├── Dockerfile.mining
│   │   └── docker-compose.yml
│   └── k8s/
│       └── helm/
│
├── docs/
│   ├── architecture/
│   ├── api/
│   └── guides/
│
├── turbo.json                       # Turborepo config
├── pnpm-workspace.yaml
├── package.json
└── tsconfig.base.json
```

---

## 3. Development Phases

### Phase Dependency Graph

```
Phase 1: Foundation
    |
    v
Phase 2: Workflow Engine ----------+
    |                              |
    v                              |
Phase 3: Connector Ecosystem       |
    |                              |
    v                              v
Phase 4: AI-Native Design    Phase 5: BPMN Governance
    |                              |
    +----------+-------------------+
               |
               v
         Phase 6: Process Mining
               |
               v
         Phase 7: AI Agents
               |
               v
         Phase 8: Performance Dashboard
               |
               v
         Phase 9: Embed SDK & Extensibility
               |
               v
         Phase 10: Enterprise Hardening
               |
               v
         Phase 11: Adaptive Optimisation
               |
               v
         Phase 12: Advanced Intelligence
```

**Critical path:** Phases 1 -> 2 -> 3 -> 4 -> 7 (delivers the core AI-native workflow product).
**Parallel track:** Phase 5 (BPMN governance) can proceed concurrently with Phases 3-4 once the engine foundation is in place.

---

### Phase 1: Foundation & Platform Skeleton

**Duration:** 4-5 weeks
**Dependencies:** None (starting phase)
**Goal:** Establish the monorepo, database schema, authentication, and multi-tenancy so all subsequent phases build on stable infrastructure.

#### Task 1.1: Monorepo & Build System

**What:** Initialise the Turborepo monorepo with pnpm workspaces, configure TypeScript, ESLint, Prettier, and Vitest across all packages. Set up CI/CD via GitHub Actions with lint, type-check, and test jobs.

**Design:**

```typescript
// turbo.json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**"]
    },
    "dev": { "cache": false, "persistent": true },
    "test": { "dependsOn": ["build"] },
    "lint": {},
    "typecheck": {}
  }
}

// pnpm-workspace.yaml
packages:
  - "apps/*"
  - "packages/*"
  - "services/*"

// tsconfig.base.json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  }
}
```

**Testing:**
- `pnpm install` completes without errors
- `pnpm turbo build` succeeds for all packages
- `pnpm turbo lint` and `pnpm turbo typecheck` pass
- GitHub Actions CI pipeline runs green on push to main
- New package creation (e.g., `packages/test-pkg`) integrates into the build graph

#### Task 1.2: Database Schema & Migrations

**What:** Implement the Hybrid Relational + JSONB schema (Data Model Suggestion 3) using Drizzle ORM. Create the 23 core tables, seed data for development connectors, and a migration runner.

**Design:**

```typescript
// packages/db/src/schema/tenants.ts
import { pgTable, uuid, text, boolean, jsonb, timestamp } from 'drizzle-orm/pg-core';

export const tenants = pgTable('tenants', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: text('name').notNull(),
  slug: text('slug').notNull().unique(),
  plan: text('plan').notNull().default('free'),
  settings: jsonb('settings').notNull().default({}),
  isActive: boolean('is_active').notNull().default(true),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});

// packages/db/src/schema/workflows.ts
export const workflows = pgTable('workflows', {
  id: uuid('id').primaryKey().defaultRandom(),
  tenantId: uuid('tenant_id').notNull().references(() => tenants.id, { onDelete: 'cascade' }),
  name: text('name').notNull(),
  description: text('description'),
  status: text('status').notNull().default('draft'),
  currentVersion: integer('current_version').notNull().default(1),
  triggerType: text('trigger_type').notNull(),
  triggerConfig: jsonb('trigger_config').notNull().default({}),
  definition: jsonb('definition').notNull().default({}),
  tags: text('tags').array().notNull().default([]),
  createdBy: uuid('created_by').notNull().references(() => users.id),
  publishedAt: timestamp('published_at', { withTimezone: true }),
  createdAt: timestamp('created_at', { withTimezone: true }).notNull().defaultNow(),
  updatedAt: timestamp('updated_at', { withTimezone: true }).notNull().defaultNow(),
});
```

**Testing:**
- `pnpm db:migrate` applies all migrations to a clean PostgreSQL instance without errors
- `pnpm db:seed` populates development data (2 tenants, 5 users, 10 connectors)
- Drizzle Studio (`pnpm db:studio`) displays all 23 tables with correct relationships
- `pnpm db:migrate:rollback` cleanly reverses the latest migration
- Foreign key constraints prevent orphaned records (test: delete tenant cascades memberships, workflows, credentials)
- JSONB GIN indexes are created (verify via `\di` in psql)

#### Task 1.3: Authentication & Multi-Tenancy

**What:** Implement email/password registration, login (JWT + refresh tokens), tenant creation, tenant invitation, and RBAC middleware. Support OIDC for enterprise SSO.

**Design:**

```typescript
// apps/api/src/middleware/auth.ts
import { FastifyRequest, FastifyReply } from 'fastify';
import { verifyJwt } from '../lib/jwt';

export async function authMiddleware(request: FastifyRequest, reply: FastifyReply) {
  const token = request.headers.authorization?.replace('Bearer ', '');
  if (!token) return reply.status(401).send({ error: 'Unauthorized' });

  const payload = await verifyJwt(token);
  request.user = payload;
}

// apps/api/src/middleware/tenant.ts
export async function tenantMiddleware(request: FastifyRequest, reply: FastifyReply) {
  const tenantId = request.headers['x-tenant-id'] as string;
  if (!tenantId) return reply.status(400).send({ error: 'Tenant ID required' });

  const membership = await db.query.tenantMemberships.findFirst({
    where: and(
      eq(tenantMemberships.tenantId, tenantId),
      eq(tenantMemberships.userId, request.user.id)
    ),
  });

  if (!membership) return reply.status(403).send({ error: 'Not a member of this tenant' });
  request.tenant = { id: tenantId, role: membership.role };
}

// apps/api/src/middleware/rbac.ts
export function requireRole(...roles: string[]) {
  return async (request: FastifyRequest, reply: FastifyReply) => {
    if (!roles.includes(request.tenant.role)) {
      return reply.status(403).send({ error: 'Insufficient permissions' });
    }
  };
}
```

**Testing:**
- Register a new user with valid email/password -> 201 with JWT
- Register with duplicate email -> 409 Conflict
- Login with correct credentials -> 200 with JWT + refresh token
- Login with wrong password -> 401
- JWT expires after configured TTL -> 401 on subsequent request
- Refresh token rotates JWT -> new JWT, old refresh token invalidated
- Create tenant -> 201; creator has `owner` role
- Invite user to tenant -> invited user can join with `editor` role
- RBAC: `viewer` cannot create workflows -> 403
- RBAC: `admin` can manage team members -> 200
- Tenant isolation: user in Tenant A cannot access Tenant B resources -> 403
- OIDC login flow: redirect to IdP, callback with id_token, user created/matched -> 200

#### Task 1.4: API Server Skeleton & OpenAPI Documentation

**What:** Set up the Fastify API server with route namespacing, request validation (Zod), error handling, OpenAPI 3.1 spec generation, and Scalar API documentation UI.

**Design:**

```typescript
// apps/api/src/server.ts
import Fastify from 'fastify';
import { fastifySwagger } from '@fastify/swagger';
import { fastifyScalar } from '@scalar/fastify-api-reference';

const app = Fastify({ logger: true });

await app.register(fastifySwagger, {
  openapi: {
    info: { title: 'BPA API', version: '0.1.0' },
    components: {
      securitySchemes: {
        bearerAuth: { type: 'http', scheme: 'bearer', bearerFormat: 'JWT' }
      }
    }
  }
});

await app.register(fastifyScalar, { routePrefix: '/docs' });

// Register route modules
await app.register(import('./routes/auth'), { prefix: '/api/v1/auth' });
await app.register(import('./routes/workflows'), { prefix: '/api/v1/workflows' });
await app.register(import('./routes/executions'), { prefix: '/api/v1/executions' });
await app.register(import('./routes/connectors'), { prefix: '/api/v1/connectors' });
await app.register(import('./routes/processes'), { prefix: '/api/v1/processes' });
await app.register(import('./routes/agents'), { prefix: '/api/v1/agents' });

await app.listen({ port: 3001, host: '0.0.0.0' });
```

**Testing:**
- `GET /docs` serves Scalar API documentation UI
- `GET /api/v1/openapi.json` returns valid OpenAPI 3.1 spec
- Invalid request body returns 400 with Zod validation errors listing exact field issues
- Unhandled errors return 500 with correlation ID (no stack trace in production)
- Health check `GET /health` returns 200 with database connectivity status
- Request logging captures method, path, status, and duration in structured JSON

#### Task 1.5: Next.js Frontend Shell

**What:** Set up the Next.js 15 app with App Router, Tailwind CSS, shadcn/ui components, authentication pages (login, register), and the main dashboard layout with sidebar navigation.

**Design:**

```typescript
// apps/web/src/app/(dashboard)/layout.tsx
export default function DashboardLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex h-screen">
      <Sidebar>
        <SidebarItem icon={<Workflow />} href="/workflows" label="Workflows" />
        <SidebarItem icon={<GitBranch />} href="/processes" label="Processes" />
        <SidebarItem icon={<Bot />} href="/agents" label="AI Agents" />
        <SidebarItem icon={<Plug />} href="/connectors" label="Connectors" />
        <SidebarItem icon={<BarChart3 />} href="/mining" label="Process Mining" />
        <SidebarItem icon={<Settings />} href="/settings" label="Settings" />
      </Sidebar>
      <main className="flex-1 overflow-auto">{children}</main>
    </div>
  );
}
```

**Testing:**
- Login page renders; form validates email format and password length client-side
- Successful login redirects to dashboard; JWT stored in httpOnly cookie
- Dashboard layout renders with sidebar, breadcrumbs, and user menu
- Navigation between pages is client-side (no full-page reload)
- Mobile responsive: sidebar collapses to hamburger menu below 768px
- Unauthenticated access to dashboard pages redirects to login
- Dark mode toggle works and persists across sessions

#### Task 1.6: Docker Development Environment

**What:** Create Docker Compose configuration for local development: PostgreSQL 16, Redis 7, the API server, the web frontend, and pgAdmin for database inspection.

**Design:**

```yaml
# deploy/docker/docker-compose.yml
services:
  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_DB: bpa
      POSTGRES_USER: bpa
      POSTGRES_PASSWORD: bpa_dev
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

  api:
    build: { context: ../.. , dockerfile: deploy/docker/Dockerfile.api }
    ports: ["3001:3001"]
    depends_on: [postgres, redis]
    environment:
      DATABASE_URL: postgresql://bpa:bpa_dev@postgres:5432/bpa
      REDIS_URL: redis://redis:6379

  web:
    build: { context: ../.. , dockerfile: deploy/docker/Dockerfile.web }
    ports: ["3000:3000"]
    depends_on: [api]

volumes:
  pgdata:
```

**Testing:**
- `docker compose up` starts all services within 60 seconds
- API server connects to PostgreSQL and runs migrations on startup
- Web frontend accessible at `http://localhost:3000`
- API accessible at `http://localhost:3001/health`
- Hot reload works: code changes in `apps/api/src` restart the API server
- `docker compose down -v` cleanly removes all containers and volumes

**Definition of Done (Phase 1):**
- Monorepo builds, lints, and type-checks in CI
- All 23 database tables created with correct indexes
- User registration, login, JWT auth, tenant creation, and RBAC work end-to-end
- OpenAPI docs served at `/docs`
- Dashboard shell renders with navigation between empty pages
- Docker Compose runs the full stack locally
- All tests pass (`pnpm turbo test`)

---

### Phase 2: Workflow Engine Core

**Duration:** 5-6 weeks
**Dependencies:** Phase 1
**Goal:** Build the trigger-action workflow execution engine that can define, save, execute, and monitor simple multi-step workflows.

#### Task 2.1: Workflow CRUD API

**What:** Implement full CRUD for workflow definitions: create, read, update, delete, list (with pagination/filtering), duplicate, and version management. Workflows are stored as JSONB node graphs.

**Design:**

```typescript
// apps/api/src/routes/workflows/create.ts
import { z } from 'zod';

const WorkflowNodeSchema = z.object({
  id: z.string(),
  type: z.enum(['trigger', 'action', 'condition', 'loop', 'delay', 'code', 'ai_agent', 'sub_workflow']),
  connector: z.string().optional(),
  action: z.string().optional(),
  config: z.record(z.unknown()).default({}),
  position: z.object({ x: z.number(), y: z.number() }),
  credentialId: z.string().uuid().optional(),
  label: z.string().optional(),
});

const WorkflowEdgeSchema = z.object({
  source: z.string(),
  target: z.string(),
  type: z.enum(['default', 'true_branch', 'false_branch', 'error']).default('default'),
  condition: z.string().optional(),
});

const CreateWorkflowSchema = z.object({
  name: z.string().min(1).max(255),
  description: z.string().optional(),
  triggerType: z.enum(['webhook', 'schedule', 'email', 'manual', 'event', 'connector']),
  triggerConfig: z.record(z.unknown()).default({}),
  definition: z.object({
    nodes: z.array(WorkflowNodeSchema).default([]),
    edges: z.array(WorkflowEdgeSchema).default([]),
  }),
  tags: z.array(z.string()).default([]),
});

export async function createWorkflow(request: FastifyRequest, reply: FastifyReply) {
  const body = CreateWorkflowSchema.parse(request.body);
  const workflow = await db.insert(workflows).values({
    tenantId: request.tenant.id,
    createdBy: request.user.id,
    ...body,
  }).returning();
  return reply.status(201).send(workflow[0]);
}
```

**Testing:**
- Create workflow with valid definition -> 201 with UUID
- Create workflow with invalid node type -> 400 with validation error
- List workflows returns paginated results (default 20, max 100)
- Filter workflows by status, tag, trigger type -> correct results
- Update workflow increments `currentVersion` and creates a `workflow_versions` entry
- Delete workflow sets status to `archived` (soft delete)
- Duplicate workflow creates a new workflow with " (copy)" suffix
- Workflow version history returns all previous versions ordered by version number
- Tenant isolation: user cannot access workflows from another tenant

#### Task 2.2: Visual Workflow Builder (React Flow Canvas)

**What:** Implement the drag-and-drop workflow canvas using React Flow. Support adding nodes from a sidebar palette, connecting nodes with edges, configuring node properties in a side panel, and conditional branching.

**Design:**

```typescript
// apps/web/src/components/canvas/WorkflowCanvas.tsx
import { ReactFlow, Background, Controls, MiniMap, Panel } from '@xyflow/react';
import { TriggerNode } from './nodes/TriggerNode';
import { ActionNode } from './nodes/ActionNode';
import { ConditionNode } from './nodes/ConditionNode';

const nodeTypes = {
  trigger: TriggerNode,
  action: ActionNode,
  condition: ConditionNode,
  delay: DelayNode,
  code: CodeNode,
  ai_agent: AgentNode,
};

export function WorkflowCanvas({ workflow, onSave }: WorkflowCanvasProps) {
  const [nodes, setNodes, onNodesChange] = useNodesState(workflow.definition.nodes);
  const [edges, setEdges, onEdgesChange] = useEdgesState(workflow.definition.edges);

  const onConnect = useCallback((connection: Connection) => {
    setEdges((eds) => addEdge({ ...connection, type: 'default' }, eds));
  }, []);

  return (
    <div className="h-full w-full">
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
        nodeTypes={nodeTypes}
        fitView
      >
        <Background />
        <Controls />
        <MiniMap />
        <Panel position="top-left">
          <NodePalette onAddNode={handleAddNode} />
        </Panel>
      </ReactFlow>
      <NodeConfigPanel
        selectedNode={selectedNode}
        onUpdate={handleNodeUpdate}
      />
    </div>
  );
}
```

**Testing:**
- Canvas renders with React Flow and displays existing workflow nodes/edges
- Dragging a node from the palette onto the canvas creates a new node
- Connecting two nodes creates an edge; invalid connections (e.g., output to output) are rejected
- Clicking a node opens the configuration side panel with type-specific form fields
- Condition nodes display true/false branch labels on outgoing edges
- Canvas supports zoom (scroll wheel), pan (drag background), and minimap navigation
- Undo/redo (Ctrl+Z / Ctrl+Shift+Z) works for node add, move, delete, and connect
- Save button persists the workflow definition to the API (PUT /api/v1/workflows/:id)
- Canvas loads workflows with 50+ nodes without perceptible lag

#### Task 2.3: Workflow Execution Engine

**What:** Build the core execution engine that takes a workflow definition and executes it node-by-node, handling sequential flow, conditional branching, loops, delays, error handling, and retry logic.

**Design:**

```typescript
// apps/api/src/engine/executor.ts
export class WorkflowExecutor {
  async execute(workflow: Workflow, triggerData: unknown): Promise<ExecutionResult> {
    const execution = await this.createExecution(workflow, triggerData);

    try {
      const startNode = this.findTriggerNode(workflow.definition);
      await this.executeNode(execution, startNode, triggerData);
      await this.markCompleted(execution);
    } catch (error) {
      await this.markFailed(execution, error);
      throw error;
    }

    return execution;
  }

  private async executeNode(
    execution: WorkflowExecution,
    node: WorkflowNode,
    inputData: unknown
  ): Promise<unknown> {
    const nodeExecution = await this.createNodeExecution(execution, node);

    try {
      const output = await this.runNode(node, inputData, execution);
      await this.completeNodeExecution(nodeExecution, output);

      // Resolve next nodes based on edges and conditions
      const nextNodes = await this.resolveNextNodes(execution.workflow, node, output);
      for (const nextNode of nextNodes) {
        await this.executeNode(execution, nextNode, output);
      }

      return output;
    } catch (error) {
      if (this.shouldRetry(node, nodeExecution.retryCount)) {
        await this.scheduleRetry(execution, node, inputData, nodeExecution.retryCount + 1);
      } else {
        await this.failNodeExecution(nodeExecution, error);
        const errorEdges = this.getErrorEdges(execution.workflow, node);
        if (errorEdges.length > 0) {
          for (const errorEdge of errorEdges) {
            await this.executeNode(execution, errorEdge.target, { error });
          }
        } else {
          throw error;
        }
      }
    }
  }

  private async runNode(node: WorkflowNode, input: unknown, context: ExecutionContext): Promise<unknown> {
    switch (node.type) {
      case 'action':
        return this.connectorExecutor.executeAction(node.connector, node.action, input, node.credentialId);
      case 'condition':
        return this.evaluateCondition(node.config.conditions, input);
      case 'code':
        return this.sandbox.execute(node.config.code, input, node.config.language);
      case 'delay':
        return this.scheduleDelay(node.config.duration, context);
      case 'ai_agent':
        return this.agentRunner.execute(node.config.agentId, input, context);
      default:
        throw new Error(`Unknown node type: ${node.type}`);
    }
  }
}
```

**Testing:**
- Execute a 3-node linear workflow (trigger -> action -> action) -> all nodes complete in order
- Execute a workflow with a condition node -> correct branch taken based on input data
- Execute a workflow with a loop -> loop iterates N times and exits
- Execute a workflow with a delay node -> execution pauses and resumes after the configured duration
- Execute a workflow where a node fails -> retry logic invokes the node up to max retries
- Execute a workflow with an error edge -> error handler node executes on failure
- Execute a workflow with no error edge and node failure -> execution marked as failed
- Sub-workflow execution -> parent waits for child, child output available to parent
- Concurrent executions of the same workflow do not interfere
- Execution creates `workflow_executions` and `node_executions` records with correct status/timing

#### Task 2.4: Execution History & Debugging UI

**What:** Build the execution history page and step-level debugging view. Users can see all runs of a workflow, filter by status and date range, and drill into a specific run to see each node's input/output data.

**Design:**

```typescript
// apps/web/src/app/workflows/[id]/executions/[executionId]/page.tsx
export default async function ExecutionDetailPage({ params }: Props) {
  const execution = await getExecution(params.executionId);
  const nodeExecutions = await getNodeExecutions(params.executionId);

  return (
    <div className="flex h-full">
      {/* Left: workflow canvas with execution overlay */}
      <div className="flex-1">
        <ExecutionCanvas
          workflow={execution.workflow}
          nodeExecutions={nodeExecutions}
          // Colour nodes: green=completed, red=failed, blue=running, grey=skipped
        />
      </div>
      {/* Right: selected node execution detail */}
      <div className="w-96 border-l overflow-auto">
        <NodeExecutionDetail
          nodeExecution={selectedNodeExecution}
          // Shows: status, duration, input JSON, output JSON, error message
        />
      </div>
    </div>
  );
}
```

**Testing:**
- Execution list page shows runs with status badge, duration, and timestamp
- Pagination works for workflows with 100+ executions
- Status filter (completed, failed, running) returns correct subset
- Date range filter works correctly across timezone boundaries
- Execution detail page renders the workflow canvas with node status overlay
- Clicking a node shows its input/output data as formatted JSON
- Failed nodes display error message and stack trace
- Running executions show a pulsing animation on the currently executing node
- Re-run button creates a new execution with the same trigger data

#### Task 2.5: Webhook & Schedule Triggers

**What:** Implement webhook endpoints that trigger workflow executions on incoming HTTP requests, and cron-based scheduled triggers using the `scheduled_triggers` table and a polling scheduler.

**Design:**

```typescript
// apps/api/src/engine/triggers.ts
export class WebhookTrigger {
  async handleIncoming(path: string, method: string, body: unknown, headers: Record<string, string>) {
    const webhook = await db.query.webhooks.findFirst({
      where: and(eq(webhooks.path, path), eq(webhooks.isActive, true)),
    });
    if (!webhook) throw new NotFoundError('Webhook not found');

    // Verify HMAC signature if configured
    if (webhook.secretHash) {
      this.verifySignature(headers, body, webhook.secretHash);
    }

    const workflow = await db.query.workflows.findFirst({
      where: eq(workflows.id, webhook.workflowId),
    });

    return this.executor.execute(workflow, { body, headers, method, path });
  }
}

export class SchedulerService {
  async pollDueTriggers() {
    const dueTriggers = await db.query.scheduledTriggers.findMany({
      where: and(
        lte(scheduledTriggers.nextFireAt, new Date()),
        eq(scheduledTriggers.isActive, true)
      ),
      limit: 100,
    });

    for (const trigger of dueTriggers) {
      await this.fireTrigger(trigger);
      await this.updateNextFireAt(trigger);
    }
  }
}
```

**Testing:**
- POST to webhook URL triggers workflow execution -> 200 with execution ID
- Webhook with HMAC secret rejects requests with invalid signature -> 401
- Webhook with HMAC secret accepts requests with valid signature -> 200
- Disabled webhook returns 404
- Scheduled trigger fires at the correct time (within 5-second tolerance)
- Scheduled trigger with `0 9 * * MON-FRI` fires only on weekday mornings
- Scheduled trigger updates `nextFireAt` after each firing
- Concurrent scheduler instances do not double-fire (Redis distributed lock)
- Manual trigger via API (`POST /api/v1/workflows/:id/execute`) works

**Definition of Done (Phase 2):**
- Users can create, edit, and delete workflows via the visual canvas
- Workflows execute with sequential, conditional, and loop flow
- Webhook and schedule triggers fire workflow executions
- Execution history shows all runs with step-level debugging
- All node executions record input/output data and timing

---

### Phase 3: Connector Ecosystem

**Duration:** 4-5 weeks
**Dependencies:** Phase 2
**Goal:** Build the connector SDK, implement 25+ built-in connectors, and enable connector-specific node configuration in the workflow builder.

#### Task 3.1: Connector SDK & Runtime

**What:** Build the `connector-sdk` package that defines the interface for connectors (triggers, actions, authentication) and the runtime that loads, authenticates, and executes connector operations.

**Design:**

```typescript
// packages/connector-sdk/src/types.ts
export interface ConnectorDefinition {
  slug: string;
  name: string;
  description: string;
  iconUrl: string;
  category: ConnectorCategory;
  auth: AuthDefinition;
  actions: ActionDefinition[];
  triggers: TriggerDefinition[];
}

export interface ActionDefinition {
  key: string;
  name: string;
  description: string;
  inputSchema: z.ZodType;
  outputSchema: z.ZodType;
  execute: (input: unknown, auth: AuthContext) => Promise<unknown>;
}

export interface AuthDefinition {
  type: 'oauth2' | 'api_key' | 'basic' | 'none';
  oauth2Config?: {
    authUrl: string;
    tokenUrl: string;
    scopes: string[];
    pkce?: boolean;
  };
  apiKeyConfig?: {
    headerName: string;
    format: string;
  };
}

// packages/connectors/src/slack/index.ts
export const slackConnector: ConnectorDefinition = {
  slug: 'slack',
  name: 'Slack',
  category: 'communication',
  auth: {
    type: 'oauth2',
    oauth2Config: {
      authUrl: 'https://slack.com/oauth/v2/authorize',
      tokenUrl: 'https://slack.com/api/oauth.v2.access',
      scopes: ['chat:write', 'channels:read'],
    },
  },
  actions: [
    {
      key: 'send_message',
      name: 'Send Message',
      inputSchema: z.object({
        channel: z.string().describe('Channel name or ID'),
        text: z.string().describe('Message text'),
      }),
      outputSchema: z.object({ ts: z.string(), ok: z.boolean() }),
      execute: async (input, auth) => {
        const resp = await fetch('https://slack.com/api/chat.postMessage', {
          method: 'POST',
          headers: { 'Authorization': `Bearer ${auth.accessToken}`, 'Content-Type': 'application/json' },
          body: JSON.stringify(input),
        });
        return resp.json();
      },
    },
  ],
  triggers: [/* ... */],
};
```

**Testing:**
- Connector SDK validates that connector definitions have required fields
- `connector-sdk` exports TypeScript types that enforce correct implementation
- Connector registry loads all built-in connectors at startup
- Action execution with valid auth succeeds and returns parsed output
- Action execution with expired OAuth token triggers token refresh
- Action execution with invalid credentials returns clear error
- Connector action input is validated against its Zod schema before execution
- Unknown connector slug returns 404 from the registry

#### Task 3.2: OAuth2 Credential Manager

**What:** Implement the OAuth2 flow for connector authentication: redirect to provider, handle callback, store encrypted tokens, refresh expired tokens, and manage credential lifecycle.

**Design:**

```typescript
// apps/api/src/connectors/oauth-manager.ts
export class OAuthManager {
  async initiateFlow(connectorSlug: string, tenantId: string, userId: string): Promise<string> {
    const connector = this.registry.get(connectorSlug);
    const state = await this.createOAuthState(tenantId, userId, connectorSlug);
    const url = new URL(connector.auth.oauth2Config.authUrl);
    url.searchParams.set('client_id', this.getClientId(connectorSlug));
    url.searchParams.set('redirect_uri', this.callbackUrl);
    url.searchParams.set('scope', connector.auth.oauth2Config.scopes.join(' '));
    url.searchParams.set('state', state);
    if (connector.auth.oauth2Config.pkce) {
      const { verifier, challenge } = await this.generatePKCE();
      await this.storePKCEVerifier(state, verifier);
      url.searchParams.set('code_challenge', challenge);
      url.searchParams.set('code_challenge_method', 'S256');
    }
    return url.toString();
  }

  async handleCallback(code: string, state: string): Promise<Credential> {
    const { tenantId, userId, connectorSlug } = await this.verifyOAuthState(state);
    const tokens = await this.exchangeCode(connectorSlug, code, state);
    return this.storeCredential(tenantId, userId, connectorSlug, tokens);
  }

  async refreshIfNeeded(credentialId: string): Promise<AuthContext> {
    const credential = await this.getCredential(credentialId);
    if (credential.oauthExpiresAt && credential.oauthExpiresAt < new Date()) {
      const newTokens = await this.refreshToken(credential);
      await this.updateCredential(credentialId, newTokens);
      return this.decryptAuthContext(newTokens);
    }
    return this.decryptAuthContext(credential.encryptedData);
  }
}
```

**Testing:**
- OAuth2 flow: initiate -> redirect URL has correct params including PKCE challenge
- OAuth2 callback: valid code exchanges for access + refresh tokens
- Tokens encrypted with AES-256-GCM before storage (verify: raw DB read is opaque)
- Expired token auto-refreshes on next connector action execution
- Revoked refresh token returns clear error (re-authenticate required)
- API key credential stores and retrieves correctly
- Credential list shows connectors, names, and last-used dates (no secrets)
- Delete credential removes encrypted data and marks inactive

#### Task 3.3: Built-in Connectors (25+)

**What:** Implement connectors covering major SaaS categories: CRM, communication, storage, ticketing, databases, and AI providers.

**Design:** Each connector is a separate directory under `packages/connectors/src/` implementing `ConnectorDefinition`. Initial set:

| Category | Connectors |
|----------|-----------|
| Communication | Slack, Gmail, Microsoft Teams, SendGrid, Twilio (SMS) |
| CRM | Salesforce, HubSpot |
| Storage | Google Drive, Dropbox, AWS S3 |
| Ticketing | Jira, Linear, GitHub Issues |
| Databases | PostgreSQL, MySQL, MongoDB |
| Productivity | Google Sheets, Airtable, Notion |
| AI Providers | OpenAI, Anthropic Claude, Google Gemini |
| Utilities | HTTP (generic REST), Webhook (outbound), Code (JS/Python), Delay, Filter |

**Testing:**
- Each connector has at least one action and one trigger (where applicable)
- Slack: `send_message` posts to a test channel and returns valid `ts`
- Gmail: `send_email` sends email to a test address
- HTTP: `request` calls a test endpoint with configurable method, headers, body
- PostgreSQL: `query` executes a SELECT against a test database
- OpenAI: `chat_completion` returns a valid response
- All connector input schemas produce descriptive validation errors for missing fields
- Connector marketplace UI lists all 25+ connectors with icons and categories
- Search/filter connectors by name and category in the UI

#### Task 3.4: Connector-Aware Workflow Builder

**What:** Enhance the workflow canvas to show connector-specific configuration panels when an action node is selected: dropdown to pick connector, dropdown for action, credential selector, and dynamic input form generated from the action's input schema.

**Design:**

```typescript
// apps/web/src/components/canvas/panels/ActionNodeConfig.tsx
export function ActionNodeConfig({ node, onUpdate }: ActionNodeConfigProps) {
  const connectors = useConnectors();
  const selectedConnector = connectors.find(c => c.slug === node.connector);
  const selectedAction = selectedConnector?.actions.find(a => a.key === node.action);
  const credentials = useCredentials(selectedConnector?.slug);

  return (
    <div className="space-y-4 p-4">
      <ConnectorSelector connectors={connectors} value={node.connector} onChange={...} />
      {selectedConnector && (
        <ActionSelector actions={selectedConnector.actions} value={node.action} onChange={...} />
      )}
      {selectedAction && (
        <>
          <CredentialSelector credentials={credentials} value={node.credentialId} onChange={...} />
          <DynamicForm
            schema={selectedAction.inputSchema}
            values={node.config}
            onChange={(config) => onUpdate({ ...node, config })}
            // Supports variable references: {{trigger.body.email}}
          />
        </>
      )}
    </div>
  );
}
```

**Testing:**
- Selecting a connector in the palette shows only that connector's available actions
- Selecting an action renders a form matching the action's input schema
- Credential dropdown shows only credentials for the selected connector
- "Connect new account" button in the credential dropdown initiates OAuth flow
- Variable picker (type `{{`) shows available data from previous nodes
- Form validates input against the action's Zod schema on blur
- Saving a workflow with incomplete connector config shows validation warnings

**Definition of Done (Phase 3):**
- Connector SDK published with TypeScript types and documentation
- 25+ built-in connectors implemented and testable
- OAuth2 flow works end-to-end for Slack, Google, and Salesforce
- Workflow builder shows connector-specific configuration for action nodes
- Variable references (`{{trigger.body.field}}`) resolve correctly during execution

---

### Phase 4: AI-Native Workflow Design

**Duration:** 4-5 weeks
**Dependencies:** Phase 3
**Goal:** Build the natural-language workflow builder that generates deployable workflows from plain-language descriptions.

#### Task 4.1: Natural Language Workflow Generator

**What:** Build an AI-powered endpoint that accepts a plain-language automation description and generates a complete workflow definition (nodes, edges, connector configs, trigger setup). Uses structured output from an LLM to produce valid workflow JSON.

**Design:**

```typescript
// apps/api/src/agents/nl-workflow-generator.ts
import { generateObject } from 'ai';
import { anthropic } from '@ai-sdk/anthropic';

export class NLWorkflowGenerator {
  async generate(description: string, tenantId: string): Promise<WorkflowDefinition> {
    const connectors = await this.getAvailableConnectors(tenantId);
    const credentials = await this.getAvailableCredentials(tenantId);

    const result = await generateObject({
      model: anthropic('claude-sonnet-4-20250514'),
      schema: WorkflowDefinitionSchema,  // Zod schema for structured output
      system: `You are a workflow automation expert. Generate a complete workflow definition
               from the user's description. Available connectors: ${JSON.stringify(connectors.map(c => ({
                 slug: c.slug, actions: c.actions.map(a => a.key), triggers: c.triggers.map(t => t.key)
               })))}. Available credentials: ${JSON.stringify(credentials.map(c => ({
                 id: c.id, connector: c.connectorSlug, name: c.name
               })))}`,
      prompt: description,
    });

    const workflow = result.object;
    await this.validateWorkflow(workflow, connectors);
    return workflow;
  }
}
```

**Testing:**
- Description "When a new email arrives in Gmail with an attachment, save the attachment to Google Drive and notify me on Slack" generates a 3-node workflow with correct connectors, actions, and data mapping
- Description "Every Monday at 9am, pull open Jira tickets and post a summary to #standup on Slack" generates a scheduled workflow with Jira search and Slack message actions
- Generated workflow is syntactically valid against the workflow definition schema
- Generated workflow references only connectors that exist in the tenant
- Generated workflow maps data between nodes correctly (output of node N available to node N+1)
- User can edit the generated workflow in the visual canvas before deploying
- Ambiguous description returns a workflow with TODO comments on fields that need user input
- Invalid description (e.g., "make me breakfast") returns a clear error explaining the platform's capabilities

#### Task 4.2: NL Workflow Builder UI

**What:** Build a chat-like interface where users describe their automation in natural language, see a preview of the generated workflow on the canvas, refine it through follow-up messages, and deploy it.

**Design:**

```typescript
// apps/web/src/app/workflows/new/ai/page.tsx
export default function AIWorkflowBuilder() {
  const [messages, setMessages] = useState<Message[]>([]);
  const [generatedWorkflow, setGeneratedWorkflow] = useState<WorkflowDefinition | null>(null);

  const handleSubmit = async (description: string) => {
    setMessages(prev => [...prev, { role: 'user', content: description }]);
    const result = await generateWorkflow(description);
    setGeneratedWorkflow(result.workflow);
    setMessages(prev => [...prev, {
      role: 'assistant',
      content: result.explanation,
    }]);
  };

  return (
    <div className="flex h-full">
      <div className="w-1/3 border-r">
        <ChatInterface messages={messages} onSubmit={handleSubmit} />
      </div>
      <div className="w-2/3">
        {generatedWorkflow ? (
          <>
            <WorkflowCanvas workflow={generatedWorkflow} editable />
            <div className="flex gap-2 p-4 border-t">
              <Button onClick={() => deployWorkflow(generatedWorkflow)}>Deploy</Button>
              <Button variant="outline" onClick={() => openInEditor(generatedWorkflow)}>
                Edit in Canvas
              </Button>
            </div>
          </>
        ) : (
          <EmptyState message="Describe your automation in plain language" />
        )}
      </div>
    </div>
  );
}
```

**Testing:**
- User types a description and sees a loading indicator while AI generates the workflow
- Generated workflow renders on the canvas preview within 10 seconds
- AI provides a natural-language explanation of what the workflow does
- Follow-up messages ("add error handling" or "change the Slack channel") modify the existing workflow
- "Deploy" button saves and activates the workflow
- "Edit in Canvas" switches to the full visual editor with the generated definition pre-loaded
- Streaming response shows the AI's explanation appearing word-by-word
- Token usage and estimated cost displayed after generation

#### Task 4.3: Code Node Sandbox

**What:** Implement a secure sandbox for executing user-provided JavaScript and Python code within workflow nodes. Code runs in isolated V8 isolates (JS) or subprocess containers (Python) with resource limits.

**Design:**

```typescript
// apps/api/src/engine/sandbox.ts
import ivm from 'isolated-vm';

export class CodeSandbox {
  async executeJavaScript(code: string, input: unknown, timeout = 10_000): Promise<unknown> {
    const isolate = new ivm.Isolate({ memoryLimit: 128 }); // 128MB
    const context = await isolate.createContext();

    // Inject input data as read-only global
    const jail = context.global;
    await jail.set('input', new ivm.ExternalCopy(input).copyInto());
    await jail.set('output', new ivm.Reference({}));

    const script = await isolate.compileScript(`
      const result = (function() { ${code} })();
      output.set('value', typeof result === 'object' ? JSON.stringify(result) : result);
    `);

    await script.run(context, { timeout });
    const result = await (await jail.get('output')).get('value');

    isolate.dispose();
    return JSON.parse(result);
  }

  async executePython(code: string, input: unknown, timeout = 30_000): Promise<unknown> {
    // Run in a Docker container with resource limits
    const result = await this.dockerRunner.run({
      image: 'bpa-python-sandbox:latest',
      command: ['python', '-c', code],
      env: { INPUT: JSON.stringify(input) },
      timeout,
      memoryLimit: '256m',
      cpuLimit: '0.5',
      networkDisabled: true,
    });
    return JSON.parse(result.stdout);
  }
}
```

**Testing:**
- JavaScript code `return input.a + input.b` with `{a: 1, b: 2}` returns `3`
- Python code `import json; print(json.dumps({"sum": input["a"] + input["b"]}))` returns `{"sum": 3}`
- Code exceeding 10-second timeout is killed and returns a timeout error
- Code exceeding 128MB memory is killed and returns a memory limit error
- Code attempting network access (fetch, http) is blocked
- Code attempting file system access is blocked
- Code attempting to spawn child processes is blocked
- Malicious code (`while(true){}`) does not crash the host process
- Multiple concurrent code executions run in isolation (no data leakage)

**Definition of Done (Phase 4):**
- Users can describe automations in plain language and receive deployable workflows
- AI-generated workflows are editable in the visual canvas
- Code nodes execute JavaScript and Python in a secure sandbox
- Natural language builder handles at least 10 common automation patterns correctly

---

### Phase 5: BPMN Process Governance

**Duration:** 5-6 weeks
**Dependencies:** Phase 2 (can run in parallel with Phases 3-4)
**Goal:** Add formal BPMN 2.0 process modelling, execution via Camunda Zeebe, user task management, SLA tracking, and DMN decision evaluation.

#### Task 5.1: BPMN Process Designer (bpmn-js)

**What:** Integrate the bpmn-js modeller into the frontend for designing BPMN 2.0 process diagrams. Support common BPMN elements: start/end events, user tasks, service tasks, exclusive/parallel gateways, timer events, and sub-processes.

**Design:**

```typescript
// apps/web/src/components/bpmn/BpmnModeller.tsx
import BpmnModeler from 'bpmn-js/lib/Modeler';
import { useEffect, useRef } from 'react';

export function BpmnModeller({ bpmnXml, onSave }: BpmnModellerProps) {
  const containerRef = useRef<HTMLDivElement>(null);
  const modellerRef = useRef<BpmnModeler | null>(null);

  useEffect(() => {
    const modeller = new BpmnModeler({
      container: containerRef.current,
      additionalModules: [/* custom property panel, palette extensions */],
    });

    if (bpmnXml) {
      modeller.importXML(bpmnXml);
    } else {
      modeller.createDiagram();
    }

    modellerRef.current = modeller;
    return () => modeller.destroy();
  }, []);

  const handleSave = async () => {
    const { xml } = await modellerRef.current.saveXML({ format: true });
    onSave(xml);
  };

  return (
    <div className="h-full flex flex-col">
      <BpmnToolbar onSave={handleSave} onExport={handleExport} />
      <div ref={containerRef} className="flex-1" />
      <BpmnPropertiesPanel modeller={modellerRef.current} />
    </div>
  );
}
```

**Testing:**
- Empty modeller creates a new BPMN diagram with a start event
- Importing valid BPMN XML renders the process diagram correctly
- Exporting the diagram produces valid BPMN 2.0 XML (validate against XSD)
- All supported elements (start, end, user task, service task, XOR gateway, AND gateway, timer) are available in the palette
- Drag-and-drop from palette creates elements on the canvas
- Properties panel shows type-specific configuration (e.g., task name, assignee for user tasks)
- Saved BPMN XML round-trips: import -> modify -> export -> re-import is lossless
- BPMN validation: warns about unconnected elements, missing end events, and gateway imbalance

#### Task 5.2: Zeebe Integration & Process Deployment

**What:** Integrate with Camunda Zeebe (gRPC client) to deploy BPMN process definitions, start process instances, and execute service task job workers.

**Design:**

```typescript
// apps/api/src/bpmn/zeebe-client.ts
import { Camunda8 } from '@camunda8/sdk';

export class ZeebeService {
  private client: Camunda8;

  async deployProcess(tenantId: string, bpmnXml: string, key: string): Promise<ProcessDefinition> {
    const deployment = await this.client.deployResource({
      name: `${key}.bpmn`,
      resource: Buffer.from(bpmnXml),
    });

    // Store in our database for querying
    return db.insert(processDefinitions).values({
      tenantId,
      key,
      name: deployment.deployments[0].process.bpmnProcessId,
      bpmnXml,
      parsedModel: await this.parseBpmnToJson(bpmnXml),
      deployedBy: userId,
    }).returning();
  }

  async startInstance(definitionId: string, variables: Record<string, unknown>, businessKey?: string) {
    const definition = await db.query.processDefinitions.findFirst({
      where: eq(processDefinitions.id, definitionId)
    });

    const instance = await this.client.createProcessInstance({
      bpmnProcessId: definition.key,
      version: definition.version,
      variables,
    });

    return db.insert(processInstances).values({
      definitionId,
      tenantId: definition.tenantId,
      businessKey,
      variables,
      zeebeInstanceKey: instance.processInstanceKey,
    }).returning();
  }
}
```

**Testing:**
- Deploy a valid BPMN process -> Zeebe accepts, database record created
- Deploy an invalid BPMN process -> Zeebe rejects with clear error
- Start a process instance with variables -> instance runs in Zeebe
- Service task job worker picks up jobs and executes connector actions
- User task creates a task in our `user_tasks` table when Zeebe reaches a user task element
- Process instance variables are accessible in service task workers
- Process version management: deploying with the same key creates a new version
- Process instance list shows running/completed/failed instances

#### Task 5.3: User Task Inbox & Form Builder

**What:** Build a task inbox where users see their assigned tasks, claim unassigned tasks, and complete tasks by submitting dynamic forms.

**Design:**

```typescript
// apps/web/src/app/processes/tasks/page.tsx
export default function TaskInboxPage() {
  const tasks = useOpenTasks();

  return (
    <div className="space-y-4">
      <Tabs defaultValue="my-tasks">
        <TabsList>
          <TabsTrigger value="my-tasks">My Tasks ({tasks.assigned.length})</TabsTrigger>
          <TabsTrigger value="claimable">Available ({tasks.claimable.length})</TabsTrigger>
        </TabsList>
        <TabsContent value="my-tasks">
          <TaskList tasks={tasks.assigned} onOpen={openTaskForm} />
        </TabsContent>
        <TabsContent value="claimable">
          <TaskList tasks={tasks.claimable} onClaim={claimTask} />
        </TabsContent>
      </Tabs>
    </div>
  );
}

// Dynamic form rendering
function TaskForm({ task, onSubmit }: TaskFormProps) {
  return (
    <DynamicForm
      schema={task.formSchema}  // JSON Schema defining form fields
      onSubmit={async (data) => {
        await completeTask(task.id, data);
        onSubmit();
      }}
    />
  );
}
```

**Testing:**
- Task inbox shows only tasks assigned to the logged-in user or their candidate groups
- Claiming a task assigns it to the user and removes it from the claimable list
- Completing a task submits form data and advances the process instance in Zeebe
- Task priority sorting works (higher priority tasks first)
- Due date highlighting: overdue tasks shown in red, due-soon in yellow
- Form validation enforces required fields defined in the form schema
- Task reassignment by an admin changes the assignee
- Task count badge in the sidebar updates in real-time (via Redis pub/sub or polling)

#### Task 5.4: SLA Tracking & Timer Management

**What:** Implement SLA definitions on process elements, timer-based escalation, and a timer service that polls for due timers and triggers escalation actions.

**Design:**

```typescript
// apps/api/src/bpmn/timer-service.ts
export class TimerService {
  async start() {
    // Poll every 5 seconds for due timers
    setInterval(() => this.processDueTimers(), 5000);
  }

  private async processDueTimers() {
    const lock = await this.redis.acquireLock('timer-processor', 30_000);
    if (!lock) return; // Another instance is processing

    const dueTimers = await db.query.activeTimers.findMany({
      where: and(
        lte(activeTimers.fireAt, new Date()),
        eq(activeTimers.status, 'active')
      ),
      limit: 50,
    });

    for (const timer of dueTimers) {
      await this.fireTimer(timer);
    }

    await lock.release();
  }

  private async fireTimer(timer: ActiveTimer) {
    switch (timer.config.escalation) {
      case 'notify':
        await this.notifyEscalation(timer);
        break;
      case 'reassign':
        await this.reassignTask(timer);
        break;
      case 'escalate':
        await this.escalateToManager(timer);
        break;
      case 'auto_complete':
        await this.autoCompleteTask(timer);
        break;
    }
    await db.update(activeTimers).set({ status: 'fired' }).where(eq(activeTimers.id, timer.id));
  }
}
```

**Testing:**
- SLA definition of PT48H on a user task creates a timer when the task is activated
- Timer fires within 5 seconds of the due time
- "Notify" escalation sends an email/Slack notification to the task assignee
- "Reassign" escalation assigns the task to the manager of the current assignee
- "Escalate" escalation creates a new task for the manager
- "Auto-complete" escalation completes the task with a default response
- Timer is cancelled when the task is completed before the SLA deadline
- Multiple concurrent timer service instances do not double-fire (Redis lock)
- SLA dashboard shows tasks by SLA status: on-time, at-risk, breached

#### Task 5.5: DMN Decision Evaluation

**What:** Implement DMN 1.3 decision table evaluation within BPMN processes. Business rules defined as decision tables can be invoked from BPMN gateway decisions.

**Design:**

```typescript
// apps/api/src/bpmn/dmn-evaluator.ts
export class DMNEvaluator {
  async evaluate(dmnXml: string, inputData: Record<string, unknown>): Promise<DMNResult> {
    const decisionTable = this.parseDmnXml(dmnXml);
    const matchedRules: DMNRule[] = [];

    for (const rule of decisionTable.rules) {
      if (this.evaluateConditions(rule.conditions, inputData)) {
        matchedRules.push(rule);
        if (decisionTable.hitPolicy === 'FIRST') break;
      }
    }

    const output = this.applyHitPolicy(decisionTable.hitPolicy, matchedRules);

    // Store evaluation for audit
    await db.insert(processAnalytics).values({
      tenantId: this.tenantId,
      analysisType: 'dmn_evaluation',
      sourceType: 'decision_table',
      results: { input: inputData, output, matchedRules: matchedRules.length },
    });

    return output;
  }
}
```

**Testing:**
- Decision table with FIRST hit policy returns the first matching rule
- Decision table with COLLECT hit policy returns all matching rules
- Decision table with UNIQUE hit policy raises error when multiple rules match
- FEEL expressions in conditions evaluate correctly (`< 10000`, `"approved"`, `not("rejected")`)
- DMN evaluation logs input, output, and matched rules for audit
- DMN XML import from external tools (Camunda Modeller, Trisotech) works
- Decision table with no matching rules returns the configured default output

**Definition of Done (Phase 5):**
- Users can design BPMN 2.0 processes in the browser modeller
- Processes deploy to Zeebe and execute with service task job workers
- User task inbox with claim, assign, and complete flows
- SLA timers fire escalation actions on deadline breach
- DMN decision tables evaluate within BPMN processes

---

### Phase 6: Process Mining

**Duration:** 4-5 weeks
**Dependencies:** Phase 5 (BPMN execution generates event data)
**Goal:** Build the process mining pipeline: event log collection, process discovery, conformance checking, and bottleneck analysis.

#### Task 6.1: Event Log Collection Pipeline

**What:** Instrument workflow and BPMN process execution to emit XES-compatible event log entries into the `event_log` table. Support importing external XES files.

**Design:**

```typescript
// apps/api/src/mining/event-emitter.ts
export class ProcessEventEmitter {
  async emitWorkflowEvent(execution: WorkflowExecution, node: NodeExecution, lifecycle: 'start' | 'complete') {
    await db.insert(eventLog).values({
      tenantId: execution.tenantId,
      sourceType: 'workflow',
      sourceId: execution.workflowId,
      caseId: execution.id,                    // execution ID as case ID
      activityName: node.label || node.nodeType,  // XES concept:name
      lifecycle,                                   // XES lifecycle:transition
      resource: execution.triggeredBy,             // XES org:resource
      timestamp: lifecycle === 'start' ? node.startedAt : node.completedAt,
      attributes: {
        'cost:total': node.durationMs ? node.durationMs / 1000 : null,
        'custom:connector': node.connector,
        'custom:node_type': node.nodeType,
      },
    });
  }

  async importXES(tenantId: string, xesXml: string): Promise<number> {
    const parsed = this.parseXES(xesXml);
    let count = 0;
    for (const trace of parsed.traces) {
      for (const event of trace.events) {
        await db.insert(eventLog).values({
          tenantId,
          sourceType: 'external',
          caseId: trace.caseId,
          activityName: event.conceptName,
          lifecycle: event.lifecycleTransition || 'complete',
          resource: event.orgResource,
          timestamp: event.timeTimestamp,
          attributes: event.attributes,
        });
        count++;
      }
    }
    return count;
  }
}
```

**Testing:**
- Workflow execution creates event_log entries for each node (start + complete)
- BPMN process execution creates event_log entries for each element transition
- Events have correct XES attributes: case_id, activity_name, lifecycle, resource, timestamp
- XES file import parses valid XES XML and creates event_log entries
- XES file import rejects malformed XML with a clear error
- XES file with 100,000 events imports within 60 seconds
- Event log query by case_id returns events in timestamp order
- Event log query by source_id returns all events for a workflow/process

#### Task 6.2: Process Discovery Algorithm (Python Service)

**What:** Build the Python process mining microservice that implements the Alpha Miner and Inductive Miner algorithms using PM4Py. Accepts event log data via gRPC and returns discovered process models.

**Design:**

```python
# services/mining/src/algorithms/discovery.py
import pm4py
from pm4py.objects.log.importer.xes import importer as xes_importer

class ProcessDiscovery:
    def discover_alpha(self, event_log_df) -> dict:
        """Alpha Miner: discover a Petri net from event log data."""
        log = pm4py.format_dataframe(event_log_df,
            case_id='case_id', activity_key='activity_name', timestamp_key='timestamp')
        net, im, fm = pm4py.discover_petri_net_alpha(log)
        # Convert to JSON-serializable format
        return self.petri_net_to_dict(net, im, fm)

    def discover_inductive(self, event_log_df) -> dict:
        """Inductive Miner: discover a process tree (guaranteed sound model)."""
        log = pm4py.format_dataframe(event_log_df,
            case_id='case_id', activity_key='activity_name', timestamp_key='timestamp')
        tree = pm4py.discover_process_tree_inductive(log)
        bpmn_graph = pm4py.convert_to_bpmn(tree)
        return self.bpmn_to_dict(bpmn_graph)

    def discover_directly_follows(self, event_log_df) -> dict:
        """Directly-Follows Graph for visual process map."""
        log = pm4py.format_dataframe(event_log_df,
            case_id='case_id', activity_key='activity_name', timestamp_key='timestamp')
        dfg, start, end = pm4py.discover_dfg(log)
        return {
            'edges': [{'from': k[0], 'to': k[1], 'frequency': v} for k, v in dfg.items()],
            'start_activities': dict(start),
            'end_activities': dict(end),
        }
```

**Testing:**
- Alpha Miner produces a Petri net from a simple sequential log (A->B->C)
- Inductive Miner produces a process tree from a log with XOR branching
- Directly-Follows Graph shows correct edge frequencies
- Mining a log with 10,000 cases completes within 30 seconds
- Mining a log with parallel activities discovers AND-split/join correctly
- Empty event log returns a meaningful error
- gRPC endpoint accepts event log data and returns discovery results
- Discovered BPMN model exports as valid BPMN 2.0 XML

#### Task 6.3: Conformance Checking & Bottleneck Analysis

**What:** Implement conformance checking (comparing actual process execution against the designed model) and performance analysis (identifying bottleneck activities).

**Design:**

```python
# services/mining/src/algorithms/conformance.py
import pm4py

class ConformanceChecker:
    def check_fitness(self, event_log_df, bpmn_xml: str) -> dict:
        """Token-based replay fitness between log and model."""
        log = pm4py.format_dataframe(event_log_df, ...)
        net, im, fm = pm4py.convert_to_petri_net(pm4py.read_bpmn(bpmn_xml))
        fitness = pm4py.fitness_token_based_replay(log, net, im, fm)
        return {
            'fitness': fitness['average_trace_fitness'],
            'percentage_fit_traces': fitness['percentage_of_fitting_traces'],
        }

    def find_deviations(self, event_log_df, bpmn_xml: str) -> list:
        """Alignments-based deviation detection."""
        log = pm4py.format_dataframe(event_log_df, ...)
        net, im, fm = pm4py.convert_to_petri_net(pm4py.read_bpmn(bpmn_xml))
        alignments = pm4py.conformance_diagnostics_alignments(log, net, im, fm)
        return [self.extract_deviations(a) for a in alignments if not a['is_fit']]

class BottleneckAnalyzer:
    def analyze(self, event_log_df) -> list:
        """Identify activities with longest waiting times."""
        log = pm4py.format_dataframe(event_log_df, ...)
        # Calculate sojourn times per activity
        stats = pm4py.get_all_case_durations(log)
        # Aggregate by activity
        bottlenecks = self.compute_bottleneck_stats(log)
        return sorted(bottlenecks, key=lambda b: b['avg_wait_ms'], reverse=True)
```

**Testing:**
- Fitness score = 1.0 for a log that perfectly matches the model
- Fitness score < 1.0 for a log with deviations (skipped/added activities)
- Deviations list identifies specific cases and activities where deviations occurred
- Bottleneck analysis identifies the activity with the longest average wait time
- Bottleneck analysis returns p50, p95, and p99 wait times per activity
- Results are stored in `process_analytics` table with `analysis_type` and timestamp
- Conformance checking on 10,000 cases completes within 60 seconds

#### Task 6.4: Process Mining Dashboard

**What:** Build a visual dashboard for process mining results: process map, conformance heatmap, bottleneck highlighting, variant analysis, and case detail drill-down.

**Design:**

```typescript
// apps/web/src/app/mining/[sourceId]/page.tsx
export default function ProcessMiningDashboard({ params }: Props) {
  return (
    <div className="space-y-6">
      <ProcessMapVisualization
        dfg={discoveryResult.dfg}
        // Edges coloured by frequency; nodes sized by case count
      />
      <div className="grid grid-cols-2 gap-6">
        <ConformanceSummary
          fitness={conformanceResult.fitness}
          deviationCount={conformanceResult.deviations.length}
        />
        <BottleneckChart
          bottlenecks={bottleneckResult}
          // Bar chart of avg wait time per activity
        />
      </div>
      <VariantAnalysis
        variants={variantResult}
        // Table of activity sequences with frequency and avg duration
      />
    </div>
  );
}
```

**Testing:**
- Process map renders with nodes for activities and edges with frequency labels
- High-frequency edges are thicker; low-frequency edges are thinner
- Conformance heatmap highlights activities with deviations in red/orange
- Bottleneck chart correctly identifies the slowest activity
- Variant analysis lists the top 20 process variants by case count
- Clicking a variant filters the process map to show only that variant's path
- Case drill-down shows the event timeline for a specific case ID
- XES file upload triggers process discovery and renders results

**Definition of Done (Phase 6):**
- Event log collection from workflow and BPMN process execution
- XES file import/export works
- Process discovery (Alpha, Inductive, DFG) produces visual process maps
- Conformance checking computes fitness scores and identifies deviations
- Bottleneck analysis identifies slowest activities with percentile statistics
- Process mining dashboard renders interactive visualisations

---

### Phase 7: AI Agent Orchestration

**Duration:** 5-6 weeks
**Dependencies:** Phase 4 (AI foundation), Phase 3 (connectors for agent tools)
**Goal:** Build autonomous AI agents that can reason about process state, execute multi-step tasks using connectors as tools, operate within policy guardrails, and log decisions for audit.

#### Task 7.1: AI Agent Definition & Configuration

**What:** Build the agent definition system: model provider selection, system prompt editing, tool assignment (from available connectors), policy guardrails configuration, and memory settings.

**Design:**

```typescript
// apps/api/src/agents/agent-runner.ts
import { generateText, tool } from 'ai';

export class AgentRunner {
  async execute(agentId: string, goal: string, context: unknown): Promise<AgentResult> {
    const agent = await this.loadAgent(agentId);
    const tools = await this.buildToolSet(agent);

    const execution = await db.insert(aiAgentExecutions).values({
      agentId, tenantId: agent.tenantId, goal, status: 'running',
    }).returning();

    const result = await generateText({
      model: this.getModel(agent.modelProvider, agent.modelName),
      system: agent.systemPrompt,
      prompt: this.formatGoal(goal, context),
      tools,
      maxSteps: agent.policyGuardrails.maxIterations || 20,
      onStepFinish: async (step) => {
        await this.logReasoningStep(execution[0].id, step);
        await this.checkGuardrails(agent, execution[0], step);
      },
    });

    return this.finalizeExecution(execution[0], result);
  }

  private async buildToolSet(agent: AIAgent): Promise<Record<string, Tool>> {
    const toolSet: Record<string, Tool> = {};
    for (const toolDef of agent.tools) {
      if (toolDef.type === 'connector') {
        const connector = await this.connectorRegistry.get(toolDef.connector);
        const action = connector.actions.find(a => a.key === toolDef.action);
        toolSet[`${toolDef.connector}_${toolDef.action}`] = tool({
          description: action.description,
          parameters: action.inputSchema,
          execute: async (input) => {
            const auth = await this.oauthManager.refreshIfNeeded(toolDef.credentialId);
            return action.execute(input, auth);
          },
        });
      }
    }
    return toolSet;
  }
}
```

**Testing:**
- Create an AI agent with OpenAI GPT-4 model, 3 tools, and cost guardrail of $5
- Agent executes a goal using available tools and returns a result
- Each reasoning step (thought, action, observation) is logged to `ai_agent_executions.reasoning_trace`
- Agent stops when the goal is achieved (not when max iterations reached for simple tasks)
- Agent stops at max iterations if the goal is not achievable
- Cost guardrail: agent stops when cumulative token cost exceeds the configured limit
- Forbidden action guardrail: agent cannot call tools on the forbidden list
- Agent execution within a workflow node receives workflow context and returns output to the workflow

#### Task 7.2: Agentic Exception Handling

**What:** Build a system where AI agents can be assigned as exception handlers for workflow nodes. When a node fails, the agent is invoked to reason about the failure, attempt recovery, and either resolve the exception or escalate.

**Design:**

```typescript
// apps/api/src/agents/exception-handler.ts
export class AgenticExceptionHandler {
  async handleException(
    execution: WorkflowExecution,
    failedNode: NodeExecution,
    error: Error,
    agentId: string
  ): Promise<ExceptionResult> {
    const agent = await this.loadAgent(agentId);

    const result = await this.agentRunner.execute(agentId, `
      A workflow step has failed and needs your help resolving the exception.

      Workflow: ${execution.workflowName}
      Failed step: ${failedNode.label} (${failedNode.nodeType})
      Error: ${error.message}
      Input data: ${JSON.stringify(failedNode.inputData)}
      Previous step outputs: ${JSON.stringify(this.getPreviousOutputs(execution, failedNode))}

      Your goal: Determine whether this exception can be resolved automatically,
      or whether it needs human intervention. If you can resolve it, take the
      necessary actions using your available tools and return the corrected output.
      If you cannot resolve it, explain why and recommend next steps.
    `, {
      executionId: execution.id,
      failedNodeId: failedNode.id,
    });

    if (result.resolved) {
      // Resume workflow from the failed node with corrected output
      await this.resumeExecution(execution, failedNode, result.output);
      return { resolved: true, output: result.output };
    } else {
      // Escalate to human
      await this.createEscalationTask(execution, failedNode, result.reasoning);
      return { resolved: false, escalation: result.reasoning };
    }
  }
}
```

**Testing:**
- Node failure with an exception-handler agent triggers agent invocation
- Agent resolves a transient error (e.g., API rate limit) by waiting and retrying -> workflow resumes
- Agent cannot resolve a permanent error -> creates an escalation task for human review
- Agent reasoning trace is logged with full decision audit trail
- Agent actions during exception handling are bounded by policy guardrails
- Escalation task includes the agent's reasoning and recommended next steps
- Agent cost during exception handling is tracked and included in execution metrics

#### Task 7.3: Agent Monitoring & Debugging UI

**What:** Build the agent monitoring page: list of agent executions, reasoning trace viewer, tool call inspector, cost tracking, and guardrail violation alerts.

**Design:**

```typescript
// apps/web/src/app/agents/[agentId]/executions/[executionId]/page.tsx
export default function AgentExecutionPage({ params }: Props) {
  const execution = useAgentExecution(params.executionId);

  return (
    <div className="space-y-6">
      <ExecutionHeader
        status={execution.status}
        goal={execution.goal}
        cost={execution.totalCostUsd}
        duration={execution.durationMs}
      />
      <ReasoningTrace steps={execution.reasoningTrace}>
        {/* Renders each step as a card:
            - Thought: shows the agent's reasoning text
            - Action: shows tool name, input, and output
            - Decision: shows the conclusion with confidence score */}
      </ReasoningTrace>
      <CostBreakdown
        totalTokens={execution.totalTokens}
        inputTokens={execution.inputTokens}
        outputTokens={execution.outputTokens}
        costUsd={execution.totalCostUsd}
      />
    </div>
  );
}
```

**Testing:**
- Agent execution list shows status, goal, cost, and duration for each run
- Reasoning trace viewer renders each step type (thought, action, observation, decision) with appropriate formatting
- Tool call steps show input/output as expandable JSON
- Cost breakdown shows input/output token counts and total cost
- Guardrail violation highlighted in red with explanation
- Real-time streaming: reasoning steps appear as the agent executes (WebSocket or SSE)
- Filter executions by status, date range, and agent definition

**Definition of Done (Phase 7):**
- AI agents execute multi-step tasks using connectors as tools
- Policy guardrails enforce cost limits, allowed/forbidden actions, and iteration caps
- Full reasoning trace logged for audit
- Agentic exception handling resolves or escalates workflow failures
- Agent monitoring UI with cost tracking and reasoning trace viewer

---

### Phase 8: Performance Dashboard & Analytics

**Duration:** 3-4 weeks
**Dependencies:** Phase 6 (process mining provides data), Phase 7 (agent metrics)
**Goal:** Build comprehensive dashboards for workflow performance, process health, AI agent cost, and system-wide analytics.

#### Task 8.1: Workflow Performance Metrics

**What:** Compute and display per-workflow and per-node execution metrics: success rate, average duration, error rate, throughput, and trends over time.

**Design:**

```typescript
// apps/api/src/services/analytics.ts
export class AnalyticsService {
  async getWorkflowStats(workflowId: string, period: '24h' | '7d' | '30d'): Promise<WorkflowStats> {
    const since = this.periodToDate(period);
    const executions = await db.select({
      total: count(),
      successful: count(sql`CASE WHEN status = 'completed' THEN 1 END`),
      failed: count(sql`CASE WHEN status = 'failed' THEN 1 END`),
      avgDuration: avg(workflowExecutions.durationMs),
      p50Duration: sql`percentile_cont(0.5) WITHIN GROUP (ORDER BY duration_ms)`,
      p95Duration: sql`percentile_cont(0.95) WITHIN GROUP (ORDER BY duration_ms)`,
    }).from(workflowExecutions)
      .where(and(
        eq(workflowExecutions.workflowId, workflowId),
        gte(workflowExecutions.startedAt, since),
      ));
    return executions[0];
  }
}
```

**Testing:**
- Dashboard shows total runs, success rate, and error rate for each workflow
- Time-series chart shows execution trends over the selected period
- Per-node breakdown shows which nodes fail most frequently
- Clicking a failed node shows recent error messages
- Performance comparison between workflow versions
- Export metrics as CSV for external analysis

#### Task 8.2: AI Agent Cost Dashboard

**What:** Build cost tracking for AI agent executions: per-agent cost, per-tenant cost, cost trends, and budget alerts.

**Testing:**
- Dashboard shows total AI spend per tenant for the current billing period
- Per-agent cost breakdown shows which agents are most expensive
- Cost trend chart shows daily/weekly AI spend
- Budget alert when spend exceeds 80% of the configured limit
- Cost optimization suggestions (e.g., "Agent X could use a cheaper model for 90% of tasks")

#### Task 8.3: System Health Dashboard

**What:** Build an admin dashboard showing system health: active executions, queue depth, error rate, Zeebe cluster status, database performance, and Redis connectivity.

**Testing:**
- Dashboard shows real-time count of running workflow and process executions
- Timer queue depth shows how many timers are pending
- Error rate chart shows system-wide failure trends
- Zeebe cluster health indicator (green/yellow/red)
- Database connection pool utilization
- Redis connectivity and memory usage

**Definition of Done (Phase 8):**
- Workflow performance dashboard with success rate, duration, and error trends
- AI agent cost dashboard with per-agent and per-tenant breakdowns
- System health dashboard with real-time execution metrics

---

### Phase 9: Embed SDK & Extensibility

**Duration:** 4-5 weeks
**Dependencies:** Phase 3 (connector SDK), Phase 7 (agent framework)
**Goal:** Enable SaaS developers to embed the workflow automation capability into their own products via a white-label SDK, and support custom connector development.

#### Task 9.1: Embed SDK (White-Label)

**What:** Build a JavaScript SDK that SaaS developers can embed in their products to offer workflow automation to their customers. The SDK renders a sandboxed workflow builder iframe with customisable branding.

**Design:**

```typescript
// packages/embed-sdk/src/index.ts
export class BPAEmbed {
  constructor(private config: EmbedConfig) {}

  mount(container: HTMLElement): void {
    const iframe = document.createElement('iframe');
    iframe.src = `${this.config.baseUrl}/embed?token=${this.config.embedToken}&theme=${this.config.theme}`;
    iframe.style.width = '100%';
    iframe.style.height = '100%';
    iframe.style.border = 'none';
    container.appendChild(iframe);

    window.addEventListener('message', (event) => {
      if (event.origin !== this.config.baseUrl) return;
      this.handleMessage(event.data);
    });
  }

  // Programmatic API
  async createWorkflow(definition: WorkflowDefinition): Promise<Workflow> { /* ... */ }
  async executeWorkflow(workflowId: string, triggerData: unknown): Promise<Execution> { /* ... */ }
  async listExecutions(workflowId: string): Promise<Execution[]> { /* ... */ }
}
```

**Testing:**
- SDK mounts an iframe in a host application container
- Embedded workflow builder renders with the host's branding (logo, colours)
- Creating a workflow in the embed saves it in the correct tenant namespace
- Executing a workflow from the embed triggers execution in the BPA backend
- Host application receives execution events via the SDK's event API
- Embed token scopes restrict which connectors and actions are available
- SDK works in React, Vue, and vanilla JavaScript host applications

#### Task 9.2: Custom Connector Development Kit

**What:** Document and publish the connector SDK with a `bpa connector create` CLI command that scaffolds a new connector project, and a connector testing harness.

**Design:**

```typescript
// CLI: bpa connector create slack-custom
// Generates:
// connectors/slack-custom/
//   src/index.ts          # Connector definition
//   src/actions/          # Action implementations
//   src/triggers/         # Trigger implementations
//   tests/                # Connector tests
//   package.json

// Connector testing harness
// packages/connector-sdk/src/testing/harness.ts
export class ConnectorTestHarness {
  async testAction(connector: ConnectorDefinition, actionKey: string, input: unknown): Promise<TestResult> {
    const action = connector.actions.find(a => a.key === actionKey);
    const validInput = action.inputSchema.parse(input);
    const output = await action.execute(validInput, this.mockAuth);
    const validOutput = action.outputSchema.parse(output);
    return { passed: true, input: validInput, output: validOutput };
  }
}
```

**Testing:**
- `bpa connector create my-connector` scaffolds a valid connector project
- Scaffolded connector builds and passes lint/typecheck
- Connector test harness validates input/output against schemas
- Custom connector can be loaded by the connector registry at runtime
- Custom connector appears in the workflow builder's connector palette
- Publishing a custom connector (via npm or local path) works

#### Task 9.3: Plugin & Extension System

**What:** Build a plugin system for extending the platform with custom node types, custom UI panels, and event hooks without modifying core code.

**Testing:**
- Plugin definition format is documented and validated at load time
- Custom node type plugin adds a new node to the canvas palette
- Custom UI panel plugin adds a new page to the dashboard sidebar
- Event hook plugin receives execution events and can trigger custom logic
- Plugin isolation: a buggy plugin cannot crash the core system
- Plugin marketplace UI lists available plugins with install/uninstall

**Definition of Done (Phase 9):**
- Embed SDK renders white-label workflow builder in host applications
- Connector SDK scaffolding and test harness work
- Plugin system supports custom nodes, panels, and hooks
- Documentation covers all extensibility APIs

---

### Phase 10: Enterprise Hardening

**Duration:** 4-5 weeks
**Dependencies:** Phases 1-9 (hardening applied to existing features)
**Goal:** Make the platform production-ready for enterprise self-hosted deployments: GDPR compliance, data residency, audit logging, SSO, and horizontal scaling.

#### Task 10.1: GDPR Compliance Tooling

**What:** Implement configurable data retention policies, PII detection in execution data, right-to-erasure (data deletion on request), and data export (portability).

**Testing:**
- Data retention policy automatically purges execution data older than the configured period
- PII scanner identifies personal data patterns (email, phone, name) in execution logs
- Right-to-erasure: deleting a user removes all their PII from execution logs and audit trail
- Data export: user can download all their data as a JSON archive
- Audit log records all data deletion and export operations

#### Task 10.2: Enterprise SSO & Directory Sync

**What:** Implement SAML 2.0 and OIDC SSO for enterprise identity providers (Okta, Azure AD, Google Workspace). Support SCIM directory synchronisation for automatic user provisioning.

**Testing:**
- SAML 2.0 SSO flow with Okta: user clicks "Login with SSO" -> redirected to Okta -> authenticated -> redirected back
- OIDC SSO flow with Azure AD works end-to-end
- SCIM provisioning: new user in the IdP directory is automatically created in BPA
- SCIM deprovisioning: disabled user in IdP is deactivated in BPA
- Group mapping: IdP groups map to BPA tenant roles

#### Task 10.3: Horizontal Scaling & High Availability

**What:** Ensure all services are stateless and horizontally scalable. Implement PostgreSQL connection pooling (PgBouncer), Redis Sentinel for HA, and Kubernetes readiness/liveness probes.

**Testing:**
- API server scales from 1 to 5 replicas without downtime
- Webhook triggers route correctly across multiple API replicas
- Timer service uses distributed locking to prevent double-firing across replicas
- Database connection pool handles 100 concurrent connections
- Kubernetes rolling deployment completes without dropped requests
- Load test: 1000 concurrent workflow executions complete within SLA

#### Task 10.4: Comprehensive Audit Logging

**What:** Ensure every state-changing operation is logged to the `audit_log` table with actor, action, resource, and details. Build an audit log viewer with filtering and export.

**Testing:**
- Every API endpoint that modifies data creates an audit log entry
- AI agent actions during execution create audit log entries
- Audit log viewer filters by actor, action, resource type, and date range
- Audit log export as CSV includes all columns
- Audit log is append-only (no UPDATE or DELETE operations)
- Audit log entries are tamper-evident (hash chain or digital signatures)

**Definition of Done (Phase 10):**
- GDPR data retention, erasure, and export work
- Enterprise SSO (SAML, OIDC) and SCIM provisioning work
- Platform scales horizontally on Kubernetes
- Comprehensive audit trail for all state changes

---

### Phase 11: Adaptive Process Optimisation

**Duration:** 4-5 weeks
**Dependencies:** Phase 6 (process mining data), Phase 8 (performance metrics)
**Goal:** Build ML-based systems that monitor process performance and suggest or automatically apply optimisations.

#### Task 11.1: Performance Anomaly Detection

**What:** Train a model on historical execution data to detect performance anomalies: sudden increases in execution time, error rate spikes, and unusual patterns.

**Testing:**
- Anomaly detector identifies a 3x increase in average execution time as anomalous
- Error rate spike from 2% to 15% triggers an alert
- Seasonal patterns (e.g., Monday morning load) are learned and not flagged as anomalies
- Alerts include root cause suggestion (e.g., "Node X is 5x slower than usual")

#### Task 11.2: Workflow Optimisation Suggestions

**What:** Analyse workflow execution history to suggest optimisations: parallelisable steps, unnecessary sequential dependencies, frequently-failing nodes that could benefit from circuit breakers.

**Testing:**
- System identifies two independent nodes that could run in parallel and suggests the change
- System identifies a node that fails 30% of the time and suggests adding retry logic
- System identifies a workflow with average 5-minute execution that could be reduced to 2 minutes by reordering steps
- Suggestions include before/after estimates and a one-click "Apply" button
- Applied optimisations create a new workflow version (never modify in-place)

#### Task 11.3: Auto-Scaling Recommendations

**What:** Based on execution patterns, recommend timer intervals, webhook batch sizes, and infrastructure scaling.

**Testing:**
- System recommends increasing scheduled trigger frequency when processing capacity exceeds demand
- System recommends batching webhook events during high-volume periods
- Recommendations include cost-benefit analysis

**Definition of Done (Phase 11):**
- Performance anomaly detection runs continuously and generates alerts
- Workflow optimisation suggestions are presented with estimated impact
- Applied optimisations create new workflow versions preserving history

---

### Phase 12: Advanced Intelligence

**Duration:** 5-6 weeks
**Dependencies:** Phase 7 (agents), Phase 11 (optimisation)
**Goal:** Build advanced AI capabilities: process discovery from unstructured data, multi-agent orchestration, and intelligent scheduling.

#### Task 12.1: AI Process Discovery from Unstructured Data

**What:** Build an AI pipeline that infers process models from email threads, Slack conversations, and documents without requiring structured event logs.

**Testing:**
- Feed 100 email threads about an invoice approval process -> discover a 5-step process model
- Feed Slack channel history about an incident response workflow -> discover a triage process model
- Discovered process model is presented as an editable BPMN diagram
- Confidence scores indicate which parts of the model are well-supported by evidence
- User can correct and refine the discovered model before deploying

#### Task 12.2: Multi-Agent Orchestration

**What:** Build a system where multiple AI agents can collaborate on complex tasks: a planning agent decomposes goals into sub-tasks, specialist agents execute sub-tasks, and a supervisor agent aggregates results.

**Testing:**
- Planning agent decomposes "Prepare quarterly business review" into 5 sub-tasks
- Specialist agents execute sub-tasks in parallel (financial data, customer metrics, etc.)
- Supervisor agent aggregates results and produces a coherent summary
- Shared memory allows agents to reference each other's findings
- Total cost of multi-agent execution is tracked and reported
- Guardrails prevent infinite agent loops (max delegation depth)

#### Task 12.3: Intelligent Scheduling

**What:** Build an ML model that predicts optimal timing for automated tasks based on downstream system load, SLA requirements, and historical success rates.

**Testing:**
- Scheduler predicts that Salesforce API calls succeed 95% of the time between 2-4am UTC and recommends scheduling sync jobs in that window
- Scheduler avoids scheduling email sends during the recipient's off-hours (timezone-aware)
- Scheduler distributes load across time slots to avoid bursting downstream rate limits
- Predictions improve over time as more execution data is collected

**Definition of Done (Phase 12):**
- AI process discovery produces editable BPMN models from unstructured data
- Multi-agent orchestration handles complex tasks with agent collaboration
- Intelligent scheduling optimises task timing based on ML predictions

---

## 4. Phase Summary

| Phase | Name | Duration | Dependencies | Key Deliverables |
|-------|------|----------|--------------|-----------------|
| 1 | Foundation & Platform Skeleton | 4-5 weeks | None | Monorepo, DB schema, auth, multi-tenancy, API shell, UI shell, Docker |
| 2 | Workflow Engine Core | 5-6 weeks | Phase 1 | Workflow CRUD, visual builder, execution engine, triggers, execution history |
| 3 | Connector Ecosystem | 4-5 weeks | Phase 2 | Connector SDK, OAuth manager, 25+ connectors, connector-aware builder |
| 4 | AI-Native Workflow Design | 4-5 weeks | Phase 3 | NL workflow generator, NL builder UI, code node sandbox |
| 5 | BPMN Process Governance | 5-6 weeks | Phase 2 | BPMN designer, Zeebe integration, user task inbox, SLA tracking, DMN |
| 6 | Process Mining | 4-5 weeks | Phase 5 | Event log collection, process discovery, conformance checking, mining dashboard |
| 7 | AI Agent Orchestration | 5-6 weeks | Phases 3, 4 | Agent runtime, exception handling, agent monitoring UI |
| 8 | Performance Dashboard | 3-4 weeks | Phases 6, 7 | Workflow metrics, AI cost dashboard, system health |
| 9 | Embed SDK & Extensibility | 4-5 weeks | Phases 3, 7 | Embed SDK, connector dev kit, plugin system |
| 10 | Enterprise Hardening | 4-5 weeks | Phases 1-9 | GDPR, SSO/SCIM, horizontal scaling, audit logging |
| 11 | Adaptive Optimisation | 4-5 weeks | Phases 6, 8 | Anomaly detection, workflow optimisation suggestions, auto-scaling |
| 12 | Advanced Intelligence | 5-6 weeks | Phases 7, 11 | AI process discovery, multi-agent orchestration, intelligent scheduling |

**Total estimated duration:** 52-67 weeks (12-16 months) with a team of 3-5 engineers.

**MVP (Phases 1-4):** 17-21 weeks. Delivers a self-hostable workflow automation platform with visual builder, 25+ connectors, webhook/schedule triggers, execution history, and natural-language workflow generation.

**v1.0 (Phases 1-8):** 35-42 weeks. Adds BPMN governance, process mining, AI agents, and performance dashboards.

**v2.0 (Phases 9-12):** 52-67 weeks. Adds embed SDK, enterprise hardening, adaptive optimisation, and advanced AI intelligence.
