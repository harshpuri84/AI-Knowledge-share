# AI Use Cases

Real-world AI applications organized by **industry and function**.

## Logistics & Supply Chain

### Order Management
- **Email-to-order intake** with attachment parsing (PDF, Excel, images)
- **HS code suggestion** from product descriptions and historical data
- **Order validation** against customer contracts and policies
- **Duplicate detection** using semantic similarity

### Pricing & Quoting
- **Freight rate quoting assistant** with guardrails and margin protection
- **Dynamic pricing** based on capacity, demand, and market conditions
- **Rate card generation** from historical quotes

### Operations & Execution
- **Exception triage and root cause analysis**
- **RAG over SOPs**, tariffs, and customer policies
- **Tracking and milestone prediction** with risk alerts
- **Capacity planning** and load optimization

### Finance & Billing
- **Invoice validation** and 3-way match (PO, receipt, invoice)
- **Dispute classification** and evidence pack generation
- **AP automation** and GL coding suggestions
- **Revenue recognition** for complex contracts

---

## Customer Service

### Support Automation
- **Case summarization** and next-best-response suggestions
- **Knowledge assistant** grounded in SOP and policy
- **Sentiment and priority routing**
- **Multilingual support** with translation

### Self-Service
- **Chatbot for tracking** and shipment status
- **FAQ answering** with RAG
- **Booking and quote requests**

---

## Sales & Marketing

### Lead Generation
- **Lead scoring** with historical conversion data
- **Personalized outreach** with LLM-generated emails
- **Account research** with web scraping and summarization

### Proposal Generation
- **RFP response automation** with past proposal retrieval
- **Pricing optimization** for win probability
- **Executive summaries** and one-pagers

---

## Human Resources

### Recruiting
- **Resume screening** and candidate matching
- **Interview scheduling** with calendar optimization
- **Offer letter generation**

### Employee Support
- **HR policy assistant** with RAG
- **Onboarding automation** with personalized checklists

---

## KPIs to Track

| KPI | Definition | Target |
|-----|------------|--------|
| **First-pass yield** | % of outputs requiring no corrections | > 85% |
| **Extraction precision** | True positives / (True positives + False positives) | > 90% |
| **Extraction recall** | True positives / (True positives + False negatives) | > 90% |
| **Median latency** | 50th percentile response time | < 5s |
| **p95 latency** | 95th percentile response time | < 15s |
| **Cost per request** | Azure OpenAI + AI Search + Functions cost | < $0.10 |
| **Manual rework rate** | % of outputs requiring human correction | < 15% |
| **Customer satisfaction** | User-reported satisfaction score | > 4.0/5.0 |
| **Hallucination rate** | % of responses with factual errors | < 1% |
| **Refusal rate** | % of queries where AI declines to answer | < 5% |

---

## Case Study: Email-to-Order Automation

### Before AI
- **40% of time** spent on manual data entry
- **15% error rate** requiring rework
- **2-hour median** order processing time

### After AI
- **10% of time** spent on validation and edge cases
- **3% error rate** (AI + human review)
- **15-minute median** order processing time

### ROI
- **$75,000/month** in labor savings
- **50% reduction** in order cycle time
- **80% improvement** in customer satisfaction

---

## Industry-Specific Patterns

### Logistics
- High document variance (emails, PDFs, Excel)
- Domain-specific terminology (Incoterms, HS codes)
- Regulatory compliance (customs, data privacy)

### Healthcare
- HIPAA compliance for PHI
- Clinical decision support with citations
- Integration with EHR systems

### Financial Services
- AML and fraud detection
- Regulatory reporting automation
- Customer KYC and onboarding

---

## Anti-Patterns to Avoid

❌ **Chatbot without grounding** → hallucinations and inaccurate answers  
❌ **No human-in-the-loop** → unrecoverable errors in production  
❌ **Ignoring cost** → LLM costs spiral out of control  
❌ **No evaluation harness** → model drift goes undetected  
❌ **Prompt injection vulnerability** → security breaches  

---

## Next Steps

- Link use cases to prompts in [Prompt Library](../prompt-library)
- Reference PRDs in [PRD Samples](../prd-samples)
- See architecture patterns in [Architecture](../architecture)
