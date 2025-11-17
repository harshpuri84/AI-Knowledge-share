# Architecture Patterns

Production-ready **AI system architecture patterns** for enterprise environments, with a focus on **Azure**.

## Agentic Layer on Azure

### Components
- **Planner Agent**: Builds execution plan from user request
- **Operator Agent**: Executes tasks (API calls, data lookups)
- **Validator Agent**: Checks for errors and policy violations
- **Feedback Agent**: Collects corrections and updates knowledge base

### Tools
- **Document parsing**: Azure AI Document Intelligence
- **Master data lookup**: Azure SQL / Cosmos DB
- **Rate quote**: Custom API or third-party service
- **CargoWise API integration**: Custom microservice

### Orchestration
- **State machine** or workflow (Durable Functions, Logic Apps)
- **Persist agent state** in Cosmos DB or Table Storage
- **Use content filters** and safety policies for Azure OpenAI

### Diagram

```
┌─────────────┐       ┌─────────────┐       ┌─────────────┐
│   Email     │──────▶│   Planner   │──────▶│  Operator   │
│  Ingestion  │       │    Agent    │       │    Agent    │
└─────────────┘       └─────────────┘       └─────────────┘
                              │                      │
                              ▼                      ▼
                      ┌─────────────┐       ┌─────────────┐
                      │  Validator  │       │   Feedback  │
                      │    Agent    │       │    Agent    │
                      └─────────────┘       └─────────────┘
```

---

## Event-Driven Backbone

### Ingestion
- **Azure Logic Apps** for email ingestion
- Publish `order_received` event to Event Grid

### Routing
- **Event Grid** for routing and fanout
- **Event Hubs** for high-throughput streams (Kafka-compatible)

### Processing
- **Microservices** consume events, perform idempotent operations, emit follow-up events
- Maintain **correlation ID** across services for full traceability

### Example Event Flow

```
Email Received
    │
    ├──▶ Document Parsing (Function)
    │       │
    │       ├──▶ Extraction Complete (Event)
    │               │
    │               ├──▶ Validation (Function)
    │                       │
    │                       ├──▶ Booking (Microservice)
    │                               │
    │                               └──▶ Confirmation Sent
```

---

## RAG Pipeline

### Ingestion
1. **Extract text** from documents (PDF, Word, HTML)
2. **Chunk** with semantic rules (e.g., 500 tokens, 20% overlap)
3. **Embed** using Azure OpenAI `text-embedding-ada-002`
4. **Index** in Azure AI Search

### Retrieval
- **Hybrid search**: Vector + keyword with filters (customer, lane, date)
- **Re-ranking** with cross-encoder or LLM re-rank
- **Top-k results** (typically 3-5)

### Answer Composition
- **LLM call** with context and user query
- **Citations** for each fact (doc_id, chunk)
- **Confidence score** (high/medium/low)

### Feedback Loop
- **Corrections** from operators flow back to evaluation sets
- **Index refresh** monthly or on-demand
- **Golden set** for regression testing

### Diagram

```
Documents ──▶ Chunk ──▶ Embed ──▶ Index (Azure AI Search)
                                        │
User Query ──▶ Embed ──▶ Hybrid Search ◀┘
                             │
                             ▼
                      LLM + Context ──▶ Answer + Citations
```

---

## Observability

### Application Insights
- **Traces**: End-to-end request flow with correlation ID
- **Metrics**: Latency, token count, cost per request
- **Logs**: Structured logging with severity levels

### Custom Quality Metrics
- **Precision, recall, F1** per field and per customer
- **Hallucination rate** from sampled audits
- **First-pass yield** (no human correction needed)

### Dashboards
- **Cost and latency** per agent and tool call
- **Error rate** by error type (parsing, validation, API)
- **Throughput** (requests per minute)

---

## Security & Compliance

### Identity & Access
- **Managed identities** for services and Functions
- **Azure AD** for user authentication
- **RBAC** for role-based access control

### Secrets Management
- **Key Vault** for API keys, connection strings
- **Rotate secrets** regularly (90-day policy)

### Data Protection
- **Data residency**: No customer data leaves Azure region
- **Encryption at rest**: Azure Storage and SQL encryption
- **Encryption in transit**: TLS 1.2+ for all connections
- **Deny public network** where possible, restrict egress

### Compliance
- **PII redaction** before logging
- **Audit trails** for all AI decisions
- **GDPR/CCPA** compliance with data deletion workflows

---

## Reliability & Resilience

### Fault Tolerance
- **Circuit breakers** for model or service outages
- **Retry with exponential backoff** and jitter
- **Idempotency keys** for safe retries

### Deployment
- **Canary deployments** for agent prompts and policies (10% → 50% → 100%)
- **Blue-green deployments** for microservices
- **Feature flags** for gradual rollout

### Disaster Recovery
- **Backup and restore** for knowledge base (Azure AI Search index)
- **Geo-redundancy** for critical services
- **Runbook** for incident response

---

## Cost Optimization

### Token Management
- **Cache** embeddings and frequent queries
- **Streaming** for long responses to reduce perceived latency
- **Batch processing** for non-urgent tasks

### Model Selection
- **Use smaller models** (GPT-3.5) for simple tasks
- **Use larger models** (GPT-4) for complex reasoning
- **Fine-tune** for domain-specific tasks to reduce prompt length

### Monitoring
- **Cost per request** dashboard
- **Alert** when cost exceeds threshold
- **Optimize** prompts to reduce token usage

---

## Frontend Integration

### Operational Dashboards
- **Vite + React** consuming JSON APIs
- **Charts**: Quality metrics, cost, latency (use Chart.js, Recharts, or D3)
- **Real-time updates**: WebSocket or SignalR for live data

### Human-in-the-Loop UI
- **Review queue** for low-confidence extractions
- **One-click approve or correct**
- **Feedback submission** flows back to Feedback Agent

---

## Reference Architectures

### Azure AI Reference Architecture
```
┌──────────────────────────────────────────────────────────────┐
│                      Azure Front Door                         │
└──────────────────────────────────────────────────────────────┘
                              │
                 ┌────────────┴────────────┐
                 │                         │
         ┌───────▼──────┐         ┌───────▼──────┐
         │  Web App     │         │  API Gateway │
         │ (Static SPA) │         │ (APIM)       │
         └──────────────┘         └───────┬──────┘
                                          │
                         ┌────────────────┼────────────────┐
                         │                │                │
                  ┌──────▼──────┐  ┌─────▼─────┐  ┌──────▼──────┐
                  │  Functions  │  │Logic Apps │  │ Container   │
                  │  (Agents)   │  │ (Email)   │  │ Apps (API)  │
                  └──────┬──────┘  └─────┬─────┘  └──────┬──────┘
                         │                │                │
                  ┌──────▼────────────────▼────────────────▼──────┐
                  │           Event Grid / Event Hubs              │
                  └──────┬────────────────┬────────────────┬──────┘
                         │                │                │
                  ┌──────▼──────┐  ┌─────▼─────┐  ┌──────▼──────┐
                  │ Azure OpenAI│  │  AI Search│  │   Cosmos DB │
                  └─────────────┘  └───────────┘  └─────────────┘
```

---

## Next Steps

- Apply patterns to PRDs in [PRD Samples](../prd-samples)
- Reference prompts in [Prompt Library](../prompt-library)
- Use metrics from [Frameworks](../frameworks)
