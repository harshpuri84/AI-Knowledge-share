# Product Frameworks for AI

Proven frameworks for **prioritization, evaluation, and experimentation** in AI product development.

## Prioritization Frameworks

### RICE (Reach, Impact, Confidence, Effort)

**Formula**: `RICE Score = (Reach × Impact × Confidence) / Effort`

| Feature | Reach | Impact | Confidence | Effort | RICE Score |
|---------|-------|--------|------------|--------|------------|
| Email-to-order | 500 users/month | 3 (massive) | 80% | 4 months | 300 |
| HS code suggestion | 200 users/month | 2 (high) | 70% | 2 months | 140 |
| SOP assistant | 100 users/month | 1 (medium) | 90% | 1 month | 90 |

**Impact Scale**:
- 3 = Massive
- 2 = High
- 1 = Medium
- 0.5 = Low
- 0.25 = Minimal

---

### MoSCoW (Must, Should, Could, Won't)

**Must Have**:
- Email ingestion and parsing
- Basic entity extraction
- Human-in-the-loop review

**Should Have**:
- RAG over SOPs
- Confidence scoring
- Audit logging

**Could Have**:
- Multi-language support
- Advanced analytics dashboard
- Self-service customer portal

**Won't Have (This Release)**:
- Fully autonomous booking
- Predictive exception handling

---

### Weighted Scoring

| Criteria | Weight | Option A | Option B | Option C |
|----------|--------|----------|----------|----------|
| **Business Value** | 30% | 4 (1.2) | 5 (1.5) | 3 (0.9) |
| **Technical Feasibility** | 25% | 3 (0.75) | 4 (1.0) | 5 (1.25) |
| **Data Availability** | 20% | 5 (1.0) | 3 (0.6) | 4 (0.8) |
| **User Demand** | 15% | 4 (0.6) | 3 (0.45) | 5 (0.75) |
| **Strategic Alignment** | 10% | 5 (0.5) | 4 (0.4) | 3 (0.3) |
| **Total** | 100% | **4.05** | **3.95** | **4.0** |

Threshold: > 3.5 to proceed

---

## Metrics & Quality

### Task Success Metrics

| Metric | Definition | Target |
|--------|------------|--------|
| **Exact match rate** | % of predictions that match ground truth exactly | > 90% |
| **Field-level accuracy** | Accuracy per field (e.g., shipper name, date) | > 95% |
| **First-pass yield** | % of outputs requiring no human correction | > 85% |

### Entity Extraction Metrics

**Precision**: True Positives / (True Positives + False Positives)  
**Recall**: True Positives / (True Positives + False Negatives)  
**F1 Score**: 2 × (Precision × Recall) / (Precision + Recall)

Target: **F1 > 0.90** for critical fields

### LLM-Specific Metrics

| Metric | Definition | Target |
|--------|------------|--------|
| **Hallucination rate** | % of responses with factual errors | < 1% |
| **Refusal rate** | % of queries where AI declines to answer | < 5% |
| **Latency (p50)** | Median response time | < 5s |
| **Latency (p95)** | 95th percentile response time | < 15s |
| **Cost per request** | Azure OpenAI + AI Search + Functions cost | < $0.10 |

### Human-in-the-Loop Metrics

- **Agreement rate**: % of times human agrees with AI suggestion
- **Override rate**: % of times human overrides AI decision
- **Time saved**: Hours saved vs. manual baseline

---

## Evaluation Harness

### Golden Set
- **Representative documents** per customer and lane
- **Known correct answers** (ground truth)
- **Edge cases** (missing fields, ambiguous data, multilingual)
- **Update regularly** (monthly or after major changes)

### Assertion Tests
Use **Promptfoo** or custom code to run field-by-field assertions:

```yaml
tests:
  - description: "Extract shipper name from email"
    vars:
      email_text: "Shipper: Acme Corp..."
    assert:
      - type: equals
        field: shipper.name
        value: "Acme Corp"
```

### Regression Suite
- Run **before merging** significant prompt or model changes
- Track **F1 score trend** over time
- Alert if score drops below threshold

### Canary in Production
- Route **5-10% of traffic** to new version
- Monitor **quality metrics** (precision, recall, latency)
- **Rollback** if metrics degrade

---

## Experimentation

### Offline Evaluation
- Test on **golden set** before production
- Safety and quality gates (F1 > 0.85, hallucination < 2%)
- **Cost estimate** per request

### Online A/B Testing
- **Holdout**: 10-20% traffic to control
- **Treatment**: New prompt, model, or workflow
- **Success criteria**: First-pass yield +10%, cost neutral
- **Duration**: 2 weeks minimum for statistical significance

### Sequential Rollout
1. **Shadow mode** (observe, don't act): 1-2 weeks
2. **Pilot** (10 customers): 2-4 weeks
3. **Canary** (10% traffic): 1 week
4. **Gradual expansion** (50%, then 100%): 2 weeks

### Rapid Rollback Plan
- **Feature flag** to disable AI feature instantly
- **Fallback** to human workflow
- **Runbook** for incident response

---

## Decision Records (ADRs)

### Template

**Title**: Use Azure OpenAI GPT-4 for Email Extraction

**Context**: Need to extract structured data from unstructured emails with high accuracy.

**Options Considered**:
1. GPT-3.5-turbo (cheaper, faster)
2. GPT-4 (more accurate, expensive)
3. Fine-tuned model (custom, requires data)

**Decision**: GPT-4

**Rationale**:
- Higher accuracy (F1 0.92 vs. 0.85)
- Better handling of edge cases
- Cost acceptable for business impact

**Consequences**:
- Higher per-request cost ($0.80 vs. $0.20)
- Need cost monitoring and optimization

---

## Evaluation Frameworks

### HEART (Happiness, Engagement, Adoption, Retention, Task Success)

| Dimension | Metric | Target |
|-----------|--------|--------|
| **Happiness** | User satisfaction (CSAT) | > 4.0/5.0 |
| **Engagement** | Daily active users | > 80% of target users |
| **Adoption** | % of users trying feature | > 60% in first month |
| **Retention** | % of users still using after 30 days | > 70% |
| **Task Success** | First-pass yield | > 85% |

### North Star Metric

For an **Email-to-Order AI Agent**, the North Star might be:

**"Complete orders processed per week"**

Supporting metrics:
- First-pass yield
- Median processing time
- User satisfaction

---

## Quality Review Rituals

### Weekly
- **Eval dashboard** review (precision, recall, F1)
- **Error analysis**: Top 5 failure modes
- **Cost tracking**: $ per order processed

### Monthly
- **Golden set refresh**: Add new examples
- **Model drift check**: Re-run regression suite
- **Architecture review**: Scalability, cost, security

### Quarterly
- **OKR review**: Progress vs. targets
- **Roadmap adjustment**: Reprioritize based on learnings
- **Retrospective**: What worked, what didn't

---

## Next Steps

- Apply frameworks to PRDs in [PRD Samples](../prd-samples)
- Use metrics in [Use Cases](../use-cases) case studies
- Reference evaluation tools in [Resources](../resources)
