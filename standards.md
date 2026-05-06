# Standards & API Reference

> Project: Business Process Automation · Generated: 2026-05-06

## Industry Standards & Specifications

### ISO Standards

**ISO/IEC 19510:2013 — Business Process Model and Notation (BPMN 2.0)**
- **URL:** https://www.iso.org/standard/62652.html
- BPMN 2.0, originally an OMG specification, was ratified as an ISO/IEC standard in July 2013. It defines the normative graphical notation for specifying executable and non-executable business processes, including flow objects, connecting objects, swimlanes, and artefacts. BPA platforms that claim standards compliance must support ISO/IEC 19510 process diagram interchange to allow process definitions to be moved between modelling and execution tools without rework.

**ISO 9001:2015 — Quality Management Systems: Requirements**
- **URL:** https://www.iso.org/standard/62085.html
- Mandates a process-based approach to quality management using the Plan-Do-Check-Act cycle. Organisations that are ISO 9001 certified must systematically identify, document, monitor, and improve their business processes. BPA tooling is commonly deployed as the enabling technology for ISO 9001 process documentation and continuous improvement workflows, making compatibility with QMS audit evidence requirements (process maps, execution logs, version history) commercially important.

### OMG Standards (Object Management Group)

**BPMN 2.0.2 — Business Process Model and Notation**
- **URL:** https://www.omg.org/spec/BPMN/2.0/ · https://www.bpmn.org/documents
- The authoritative OMG specification, also ratified as ISO/IEC 19510:2013. Defines 116 flow elements across three process types (collaborative, choreography, conversation). The interchange XML schema (`.bpmn` files) enables tool interoperability. Version 2.0.2 (January 2014) is the current stable release. An AI-native BPA platform that outputs valid BPMN 2.0.2 XML allows process definitions to be imported into Camunda, Appian, Bizagi, and any other BPMN-compliant engine — a significant portability advantage over proprietary workflow formats.

**DMN 1.3 — Decision Model and Notation**
- **URL:** https://www.omg.org/spec/DMN/1.3/About-DMN · https://www.omg.org/spec/DMN/1.3/PDF
- OMG standard (February 2021) for specifying business decision logic independently of process flow, using Decision Requirements Diagrams and Decision Tables with the Friendly Enough Expression Language (FEEL). DMN integrates with BPMN via the Business Knowledge Model element: a BPMN gateway can invoke a DMN decision table to determine routing. Camunda, Drools, and Trisotech all implement DMN 1.3. An AI-native BPA system that can generate DMN decision tables from natural language business rules (e.g., "approve if invoice < $10K and supplier is on approved list") would eliminate a significant manual modelling step.

**CMMN 1.1 — Case Management Model and Notation**
- **URL:** https://www.omg.org/spec/CMMN/1.1/About-CMMN · https://www.omg.org/cmmn/
- OMG standard (December 2016) for modelling knowledge-worker processes that do not follow a fixed sequence — insurance claims, patient care pathways, legal case management, and incident resolution. CMMN uses an event-centred approach with a case file as the central data artefact. Unlike BPMN, CMMN does not mandate execution order; tasks become available when their entry criteria are met. Relevant to AI-native BPA because agentic processes (where an AI decides what to do next) naturally exhibit case-like rather than flowchart-like structure.

### OASIS Standards

**WS-BPEL 2.0 — Web Services Business Process Execution Language**
- **URL:** https://www.oasis-open.org/standard/wsbpel/ · https://docs.oasis-open.org/wsbpel/2.0/OS/wsbpel-v2.0-OS.html
- OASIS standard XML-based executable process language for orchestrating WSDL web services. Version 2.0 (April 2007) is the current standard. Largely superseded by BPMN 2.0 for new projects but present in IBM, Oracle, and SAP enterprise middleware stacks. An AI-native BPA platform targeting enterprise migration scenarios may need to ingest or export WS-BPEL process definitions to interoperate with existing SOA infrastructure.

**TOSCA 2.0 — Topology and Orchestration Specification for Cloud Applications**
- **URL:** https://www.oasis-open.org/standard/tosca/ · https://docs.oasis-open.org/tosca/TOSCA/v1.0/TOSCA-v1.0.html
- OASIS standard (full standard September 2025) for describing cloud application topologies and their lifecycle management orchestration. While primarily a cloud infrastructure standard, TOSCA is increasingly used to describe the deployment topology of workflow execution environments (Camunda clusters, Temporal workers, n8n deployments). Relevant for AI-native BPA platforms targeting enterprise self-hosted deployments where infrastructure-as-code is expected.

### W3C & IETF Standards

**RFC 6749 — The OAuth 2.0 Authorization Framework**
- **URL:** https://datatracker.ietf.org/doc/html/rfc6749
- The foundational IETF standard for delegated authorization, enabling a workflow automation platform to act on behalf of users across connected SaaS applications (Google Workspace, Salesforce, Microsoft 365). All major integration platforms implement OAuth 2.0 for connector authentication. An AI-native BPA platform must implement OAuth 2.0 correctly to connect to the SaaS ecosystem; poor OAuth implementation is the primary security failure mode in integration platforms. Supporting RFC 8414 (Authorization Server Metadata) enables automatic discovery of OAuth endpoints.

**OpenID Connect Core 1.0 — Identity Layer on OAuth 2.0**
- **URL:** https://openid.net/specs/openid-connect-core-1_0.html
- OIDC extends OAuth 2.0 with a standardised identity token (ID Token, a signed JWT) enabling workflow platforms to authenticate their own users through enterprise identity providers (Okta, Azure AD, Auth0). Essential for enterprise BPA deployments where Single Sign-On and directory synchronisation are required. An AI-native BPA platform must support OIDC for enterprise adoption.

**CloudEvents v1.0 — CNCF Event Interoperability Specification**
- **URL:** https://cloudevents.io/ · https://github.com/cloudevents/spec
- CNCF graduated project (January 2024) that defines a standard schema for event metadata, enabling interoperability between event producers and consumers across cloud platforms. Supported by AWS EventBridge, Azure Event Grid, Google Cloud Eventarc, Red Hat, SAP, and VMware. An AI-native BPA platform built on event-driven architecture should emit and consume CloudEvents-formatted events to interoperate with existing enterprise event buses and enable vendor-neutral agentic triggers.

**AsyncAPI 3.1 — Asynchronous API Specification**
- **URL:** https://www.asyncapi.com/ · https://www.asyncapi.com/docs/reference/specification/v3.1.0
- The protocol-agnostic standard for documenting asynchronous APIs, covering AMQP, MQTT, WebSockets, Kafka, STOMP, and Server-Sent Events. Functions as the "OpenAPI for event-driven systems." An AI-native BPA platform exposing event-driven webhook endpoints or message-queue integrations should document them via AsyncAPI to enable automated SDK generation, contract testing, and enterprise API governance toolchain integration.

### Data Model & API Specifications

**OpenAPI 3.2 — RESTful API Description Standard**
- **URL:** https://www.openapis.org/ · https://spec.openapis.org/oas/
- The de facto standard for describing REST APIs, now at version 3.2.0 (September 2025), which adds streaming media type support (Server-Sent Events, JSON Lines), native QUERY HTTP method support, and full JSON Schema 2020-12 alignment. Workflow automation platforms use OpenAPI definitions to auto-generate connector configurations (Zapier, Make, Power Automate all accept OpenAPI specs to generate custom connectors). An AI-native BPA platform should accept OpenAPI 3.x documents as the input for auto-generating API connectors — a key capability for the "connect to anything" value proposition.

**JSON Schema 2020-12**
- **URL:** https://json-schema.org/draft/2020-12 · https://json-schema.org/specification
- The current stable vocabulary for structural validation and annotation of JSON documents. OpenAPI 3.1+ fully aligns with JSON Schema 2020-12. Workflow automation platforms use JSON Schema for validating trigger payloads, defining data transformations, and specifying connector input/output contracts. An AI-native BPA system that generates JSON Schema definitions from natural language data descriptions would simplify connector development significantly.

**IEEE 1849-2023 — XES (eXtensible Event Stream) Standard**
- **URL:** https://ieeexplore.ieee.org/document/7740858/ · https://xes-standard.org/
- IEEE standard (2016, revised 2023) for a tag-based XML language to store, exchange, and transport event logs for process mining. XES is the universal input format for process mining tools (ProM, Celonis, UiPath Process Mining, Disco). An AI-native BPA platform with built-in process mining capability must be able to import XES event logs from ERP systems to perform conformance checking and bottleneck analysis. The 2023 revision addresses scalability for large-volume event streams.

### Security & Compliance Standards

**OWASP Top 10 — Web Application Security Risks**
- **URL:** https://owasp.org/www-project-top-ten/
- The OWASP Top 10 identifies the most critical web application security risks. Workflow automation platforms are high-value attack targets because they hold OAuth tokens for dozens of connected SaaS applications, execute arbitrary code (code nodes), and process sensitive business data. Relevant OWASP risks for BPA platforms: A01 Broken Access Control (unauthorised workflow execution), A02 Cryptographic Failures (credential storage), A03 Injection (code node sandboxing), and A07 Identification and Authentication Failures (multi-tenant isolation).

**GDPR — EU General Data Protection Regulation (EU 2016/679)**
- **URL:** https://gdpr.eu/
- Business process automation platforms routinely process personal data in automated workflows (HR processes, customer onboarding, invoice processing). GDPR compliance requirements directly affect BPA platform design: workflows must support data minimisation, purpose limitation, and the right to erasure. Execution logs that capture personal data must be subject to configurable retention policies. An AI-native BPA platform targeting the EU market must provide GDPR compliance tooling — audit logs, data residency controls, and automated data deletion workflows — as first-class platform features rather than afterthoughts.

---

## Similar Products — Developer Documentation & APIs

### Zapier

- **Description:** Cloud-based integration platform connecting 8,000+ applications via trigger-action automations (Zaps) and autonomous AI agents (Zapier Agents). Dominant in the SMB and prosumer market with a no-code builder.
- **API Documentation:** https://docs.zapier.com/
- **Developer SDK:** Zapier CLI SDK (npm: `@zapier/platform-cli`) for building custom integrations as npm packages; https://docs.zapier.com/
- **Developer Guide:** https://docs.zapier.com/ — covers building Zapier integrations, embedding Zapier in other products, and the MCP gateway
- **Standards:** REST/JSON; Webhook triggers (HTTP POST); Zapier Action Framework (proprietary trigger/action/search model)
- **Authentication:** OAuth 2.0, API Key, Basic Auth, Session Auth (per integration); Zapier platform itself uses OAuth 2.0

### Make (formerly Integromat)

- **Description:** Visual scenario-based automation platform with 2,000+ integrations, complex branching/routing, built-in data stores, and AI agent capabilities (Maia AI). More powerful than Zapier for complex branching logic.
- **API Documentation:** https://developers.make.com/api-documentation · https://developers.make.com/api-documentation/api-reference
- **Developer SDK:** Make Apps SDK for building custom app integrations; accessed via VS Code extension
- **Developer Guide:** https://developers.make.com/custom-apps-documentation — covers custom app development, IML (Make's expression language), and the Make Apps Editor
- **Standards:** REST/JSON (Make API); proprietary IML (Inline Module Language) for data transformation; custom app modules use a JSON-based descriptor format
- **Authentication:** API Key (Make API); OAuth 2.0, API Key, Basic Auth (per app integration)

### n8n

- **Description:** Self-hostable open-source workflow automation with 1,000+ native nodes, full JavaScript/Python code execution, and production-grade AI agent builder with LangChain integration. The leading OSS choice for technical teams.
- **API Documentation:** https://docs.n8n.io/api/ · https://docs.n8n.io/api/api-reference/
- **SDKs/Libraries:** n8n community node SDK (TypeScript/npm) for building custom nodes; https://docs.n8n.io/integrations/creating-nodes/
- **Developer Guide:** https://docs.n8n.io/ — comprehensive guides for self-hosting, workflow building, code nodes, AI agent construction, and the community node development framework
- **Standards:** OpenAPI 3.0 (n8n public API); REST/JSON; Webhook triggers (HTTP POST/GET/PUT/DELETE); community nodes are npm packages
- **Authentication:** API Key (n8n REST API); OAuth 2.0, API Key, Basic/Digest Auth (per integration node)

### Camunda 8 (Zeebe)

- **Description:** BPMN 2.0-native distributed process orchestration engine (Zeebe) for long-running, mission-critical business processes. The only OSS-core platform with full BPMN/DMN/CMMN compliance, horizontal scalability, and AI agent orchestration within formally governed processes.
- **API Documentation:** https://docs.camunda.io/docs/apis-tools/working-with-apis-tools/ · https://developers.camunda.com/
- **SDKs/Libraries:** Official SDKs: Java (Spring Boot), Node.js/TypeScript (`@camunda8/sdk`), Go, Python, C#, Rust — all available on GitHub at https://github.com/camunda; JavaScript SDK: https://camunda.github.io/camunda-8-js-sdk/
- **Developer Guide:** https://docs.camunda.io/docs/apis-tools/node-js-sdk/ (Node.js); https://developers.camunda.com/ (general developer portal)
- **Standards:** BPMN 2.0, DMN 1.3, CMMN 1.1 (process models); Zeebe gRPC API (process execution); Camunda Orchestration Cluster REST API (management and deployment); OpenAPI 3.0 (Swagger UI available for SaaS and Self-Managed); CloudEvents for event-driven triggers
- **Authentication:** OAuth 2.0 / OIDC (Camunda SaaS via Identity service); Basic Auth or Keycloak (Self-Managed)

### ActivePieces

- **Description:** MIT-licensed open-source automation platform with 280+ integrations, AI-first piece library (OpenAI, Claude, Gemini), embedded automation SDK for SaaS developers, and full MCP server support. The most permissively licensed OSS option in the category.
- **API Documentation:** https://www.activepieces.com/docs/endpoints/ — REST API for managing flows, projects, and executions programmatically
- **SDKs/Libraries:** Pieces SDK (TypeScript/npm) for building custom pieces; Embed SDK for embedding the flow builder in third-party SaaS applications; all pieces available as MCP servers at https://github.com/activepieces/activepieces
- **Developer Guide:** https://www.activepieces.com/docs/overview/welcome — covers self-hosting, custom piece development, the Embed SDK, and AI agent construction
- **Standards:** REST/JSON (ActivePieces API); npm packages (TypeScript) for custom pieces; MCP (Model Context Protocol) for AI agent integration
- **Authentication:** API Key (ActivePieces REST API); OAuth 2.0, API Key (per integration piece)

### UiPath

- **Description:** Enterprise RPA + process mining + AI Document Understanding platform. Industry-leading for automating legacy UI-based applications and discovering automation opportunities via process mining of ERP event logs.
- **API Documentation:** https://docs.uipath.com/ — covers Orchestrator API, Document Understanding API, and Data Fabric API
- **SDKs/Libraries:** UiPath Studio IDE (Windows, .NET); UiPath Activities packages (NuGet); UiPath.Activities SDK for building custom activities; Python SDK for Orchestrator API; https://docs.uipath.com/
- **Developer Guide:** https://docs.uipath.com/ — Orchestrator API guide (OData-based REST), Document Understanding API, and Integration Service connector development guide
- **Standards:** OData v4 (Orchestrator API — ISO/IEC-approved OASIS standard); REST/JSON (Document Understanding, Data Fabric APIs); Swagger/OpenAPI for API documentation; UIPATH proprietary XAML format for bot definitions
- **Authentication:** OAuth 2.0 / OIDC (UiPath Automation Cloud); Windows authentication (on-premises Orchestrator)

### Celonis

- **Description:** Enterprise process intelligence and Execution Management System (EMS) using process mining algorithms to discover actual process behaviour from ERP event logs. Best-in-class process mining with execution management and AI-driven gap analysis.
- **API Documentation:** https://developer.celonis.com/ · https://developer.celonis.com/celonis-apis/get-started-with-celonis-apis/
- **SDKs/Libraries:** Python SDK (PQL — Process Query Language client); REST API for data ingestion, process intelligence consumption, and event subscription; https://docs.celonis.com/en/developer-documentation.html
- **Developer Guide:** https://developer.celonis.com/ — covers Process Intelligence APIs, Standard Data Ingestion API, Knowledge Model API, Event Subscription API, and AI APIs for embedding process intelligence in third-party applications
- **Standards:** REST/JSON (Celonis APIs); XES (IEEE 1849) for event log ingestion; PQL (Process Query Language, proprietary) for process mining queries; OpenAPI for API documentation
- **Authentication:** OAuth 2.0 / API Key (Celonis APIs); SAML 2.0 / OIDC (platform user authentication)

### Microsoft Power Automate

- **Description:** Microsoft 365-embedded workflow platform with ~1,000 connectors, AI Builder, and attended/unattended RPA. Deep integration with Azure, Teams, SharePoint, and Dynamics 365.
- **API Documentation:** https://learn.microsoft.com/en-us/connectors/ · https://learn.microsoft.com/en-us/connectors/custom-connectors/
- **SDKs/Libraries:** Power Platform CLI (`pac`) for connector management; Custom Connector SDK (OpenAPI 2.0 / Swagger); Azure Logic Apps shared connector infrastructure; https://learn.microsoft.com/en-us/power-platform/developer/
- **Developer Guide:** https://learn.microsoft.com/en-us/connectors/custom-connectors/ — custom connector development; https://learn.microsoft.com/en-us/power-automate/ — platform documentation
- **Standards:** Swagger/OpenAPI 2.0 (custom connectors — note: OpenAPI 3.0 not yet fully supported as of 2025); REST/JSON; SOAP (legacy connectors); Power Fx (proprietary low-code expression language)
- **Authentication:** OAuth 2.0, API Key, Basic Auth, Windows Auth (per connector); Azure AD / OIDC (Power Automate platform users)

### Temporal

- **Description:** Durable workflow execution platform for building fault-tolerant, long-running business processes as code. Open source (MIT) with strong adoption in microservices orchestration and AI agent workflow durability. An important reference architecture for an AI-native BPA platform's execution engine.
- **API Documentation:** https://docs.temporal.io/ · https://docs.temporal.io/workflows
- **SDKs/Libraries:** Official SDKs for Go, Java, TypeScript/JavaScript, Python, .NET, Ruby, PHP; all available at https://github.com/temporalio; Go SDK: https://pkg.go.dev/go.temporal.io/sdk/workflow
- **Developer Guide:** https://docs.temporal.io/ — comprehensive guides for Workflow Definitions, Activity functions, event history, durable timers, signals, queries, and the Temporal CLI for local development
- **Standards:** gRPC (Temporal service API); Protocol Buffers (data serialisation); REST HTTP gateway (Temporal Cloud); OpenAPI for HTTP API documentation; MIT licence (core server and SDKs)
- **Authentication:** mTLS (Temporal Cloud and self-managed); API Key (Temporal Cloud); namespace-level RBAC

---

## Notes

**Emerging and Evolving Areas:**

- **MCP (Model Context Protocol):** Anthropic's open protocol for connecting AI agents to external tools and data sources is being rapidly adopted by workflow automation platforms (ActivePieces exposes all 280+ integrations as MCP servers). An AI-native BPA platform should natively support MCP as an integration layer for AI agents, enabling any MCP-compatible LLM client to invoke workflow automation capabilities without custom integration code.

- **OpenAPI 3.2 Streaming Support:** The September 2025 addition of streaming media types (Server-Sent Events, JSON Lines) to OpenAPI 3.2 is directly relevant to agentic BPA systems where AI agents stream reasoning traces and partial results to the workflow orchestrator in real time.

- **XES Scalability Revision (IEEE 1849-2023):** The 2023 revision of the XES standard addresses scalability for high-volume event streams, which is essential for real-time process monitoring in large enterprise deployments. An AI-native BPA platform targeting enterprise process mining should target XES 2023 compliance rather than the 2016 original.

- **TOSCA 2.0 (September 2025):** The full standardisation of TOSCA 2.0 provides a mature option for declarative infrastructure-as-code descriptions of BPA platform deployment topologies, relevant for enterprise self-managed deployments and cloud-agnostic packaging.
