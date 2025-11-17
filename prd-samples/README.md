# PRD Samples

Templates and real-world examples tailored for **AI features in logistics and supply chain**.

## PRD Template Structure

1. **Title and One-Line Summary**
2. **Problem Statement**
3. **Users and Jobs to Be Done**
4. **AI Approach and Alternatives**
5. **Success Metrics and Guardrails**
6. **Non-Functional Requirements**
7. **Data and Privacy**
8. **Technical Requirements and Dependencies**
9. **Risks and Mitigations**
10. **Experimentation Plan and Rollout**
11. **Open Questions and Decision Log**

---

## Sample PRD 1: Email-to-Order AI Agent

### Summary
Automate intake of customer orders from emails and attachments to create or update shipments in CargoWise.

### Problem Statement
Manual reading of emails and documents causes **delays, errors, and high operational costs**. Order management specialists spend 40% of their time on data entry from emails.

### Users
- **Order management specialists**: Need faster order entry
- **Operations coordinators**: Need accurate shipment data
- **Finance**: Need billing data for invoicing

### AI Approach
- **Azure AI Document Intelligence** to parse attachments (PDF, Excel, images)
- **Azure OpenAI** for entity extraction and normalization
- **RAG over customer-specific SOPs** and master data
- **Agentic orchestration** to call tools and services
- **Event-driven microservices** for downstream updates

### Alternatives Considered
- Pure template-based extraction → rejected due to format variability
- Full human-in-the-loop → rejected due to scalability constraints
- Hybrid approach (AI + human review) → **selected**

### Success Metrics and Guardrails

| Metric | Phase 1 Target | Phase 2 Target |
|--------|----------------|----------------|
| First-pass yield (complete orders) | 70% | 90% |
| Field-level extraction F1 score | 0.85 | 0.92 |
| Median latency | < 30s | < 20s |
| Manual rework rate | < 25% | < 15% |
| Hallucination rate | < 2% | < 1% |
| PII exposure incidents | 0 | 0 |

### Non-Functional Requirements
- **Availability**: 99.9%
- **Observability**: Trace ID across agent steps
- **Cost**: < $0.50 per processed email

### Data and Privacy
- No customer data leaves Azure region
- Managed identities and Key Vault for secrets
- PII redaction before logging

### Technical Requirements
- **Azure Logic Apps**: Email ingestion
- **Event Grid**: Event routing
- **Azure Functions**: Stateless tasks
- **Azure AI Search**: Knowledge base
- **Azure OpenAI**: GPT-4 for extraction
- **CargoWise Integration**: Microservice

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Document variance | Layout-aware parsing with fallbacks |
| Prompt injection | Input scrubbing and content filters |
| Model drift | Monthly evals and golden set refresh |
| CargoWise API downtime | Circuit breakers and retry logic |

### Experimentation and Rollout
1. **Shadow mode** for 2 weeks (observe, don't act)
2. **Opt-in pilot** for 10 customers
3. **Gradual expansion** with canary deployments (10% → 50% → 100%)

### Open Questions
- Which fields must be 100% accurate for automation to proceed?
- Qualifiers for auto-create vs. send to human-in-the-loop?

---

## Sample PRD 2: Agentic Order Orchestration

### Summary
Introduce **multi-agent orchestration** to coordinate extraction, validation, enrichment, booking, and feedback.

### Key Highlights
- **Planner Agent**: Builds execution plan
- **Operator Agent**: Executes tasks (API calls, data lookups)
- **Validator Agent**: Checks for errors and policy violations
- **Feedback Agent**: Collects corrections and updates knowledge base

### Tool Calls
- Master data lookup (customer profiles, HS codes)
- Rate quote engine
- CargoWise booking API
- Scheduling and capacity check

### Deterministic Handoffs
- Events trigger agent transitions
- Idempotent operations for retry safety
- Human-in-the-loop with **one-click approve or correct**

---

## Sample PRD 3: RAG-Powered SOP Assistant

### Summary
Enable operations teams to query Standard Operating Procedures (SOPs) using natural language.

### AI Approach
- **Azure AI Search** with hybrid search (vector + keyword)
- **Azure OpenAI** for answer generation
- **Prompt Flow** for orchestration
- **Citations** for every answer

### Success Metrics
- Answer accuracy: > 90% (human eval)
- Response time: < 5s
- User satisfaction: > 4.0/5.0

---

## Sample PRD 4: HS Code Suggestion Engine

### Summary
Suggest Harmonized System (HS) codes for product descriptions using historical data and LLM reasoning.

### AI Approach
- **Fine-tuned model** on historical HS code assignments
- **RAG over tariff schedules** and official HS databases
- **Confidence scoring** to route low-confidence cases to experts

### Success Metrics
- Top-1 accuracy: > 85%
- Top-3 accuracy: > 95%
- Reduction in manual lookups: 60%

---

## Templates

### PR/FAQ Template (Amazon Working Backwards)
1. **Press Release**: What are we launching and why?
2. **FAQ**: Customer questions, internal questions, operational questions

### One-Pager Template
- **Problem**: What problem are we solving?
- **Solution**: What is the proposed AI approach?
- **Impact**: What is the expected business value?
- **Resources**: What team and budget are needed?
- **Timeline**: What is the delivery roadmap?

---

## Next Steps

- Use [Frameworks](../frameworks) for prioritization (RICE, MoSCoW)
- Reference [Prompt Library](../prompt-library) for prompts
- See [Architecture](../architecture) for system design
