# Glossary

AI terminology and concepts explained for **Product Managers**.

## A

**Agent**  
A system that plans and executes steps using tools to achieve goals. Agents can reason, call APIs, and adapt based on feedback.

**Attention Mechanism**  
A neural network component that allows models to focus on relevant parts of input. Foundation of Transformer architecture.

---

## C

**Content Filter**  
Policy enforcement layer for toxicity, PII, or unsafe content. Azure OpenAI provides built-in content filters.

**Context Window**  
Maximum number of tokens (input + output) an LLM can process in a single request. GPT-4 supports 8K, 32K, or 128K tokens.

**Correlation ID**  
Unique identifier used to trace a transaction across services in distributed systems.

---

## E

**Embedding**  
Numeric representation of text (vector) used for similarity search and clustering. Example: `text-embedding-ada-002` produces 1536-dimensional vectors.

**Experimentation**  
A/B testing AI features to measure impact on success metrics before full rollout.

---

## F

**Few-Shot Learning**  
Providing a few examples in the prompt to guide the model's behavior. Contrast with zero-shot (no examples) and fine-tuning (training on large datasets).

**Fine-Tuning**  
Training a pre-trained model on domain-specific data to improve performance on specialized tasks.

**First-Pass Yield**  
Percentage of outputs that require no corrections. Key metric for AI automation.

**Function Calling / Tool Use**  
Ability of LLMs to invoke external tools (APIs, databases) to perform actions or retrieve information.

---

## G

**Grounding**  
Constraining model outputs to provided context or verified data sources. Essential for reducing hallucinations.

**Guardrails**  
Rules and validation layers that ensure AI outputs are safe, accurate, and compliant with policies.

---

## H

**Hallucination**  
Confidently generated but incorrect or fabricated content. Major risk in LLM applications.

**Human-in-the-Loop (HITL)**  
Human validation or correction step in the workflow. Used for high-stakes decisions or low-confidence predictions.

**Hybrid Search**  
Combining vector search (semantic) with keyword search (lexical) for better retrieval accuracy.

---

## I

**Idempotency**  
Operation property where repeated execution yields the same result. Critical for retry safety in distributed systems.

**Inference**  
Running a trained model to generate predictions or outputs. Contrast with training.

---

## L

**Latency**  
Time between request and response. Measured as p50 (median) and p95 (95th percentile).

**LLM (Large Language Model)**  
AI model trained on massive text corpora to understand and generate human language. Examples: GPT-4, Claude, Llama.

---

## M

**Model Drift**  
Degradation of model performance over time due to changes in data distribution or user behavior.

**Multi-Agent System**  
Architecture where multiple AI agents collaborate to solve complex tasks. Example: Planner, Operator, Validator agents.

---

## P

**Prompt**  
Input text provided to an LLM to guide its response. Includes system message, user message, and optional examples.

**Prompt Engineering**  
Craft of designing prompts to elicit desired behavior from LLMs. Techniques include few-shot, chain-of-thought, and ReAct.

**Prompt Injection**  
Malicious input designed to override system instructions or extract sensitive information. Security risk for LLM applications.

---

## R

**RAG (Retrieval-Augmented Generation)**  
Pattern that uses a knowledge index to ground LLM answers in authoritative content. Reduces hallucinations.

**RLHF (Reinforcement Learning from Human Feedback)**  
Training technique where human preferences guide model behavior. Used to align models with human values.

---

## S

**Semantic Search**  
Search based on meaning rather than exact keywords. Uses embeddings to find similar content.

**System Prompt / System Message**  
Initial instructions that define the assistant's role, constraints, and behavior. Separate from user queries.

---

## T

**Token**  
Basic unit of text for LLMs. Roughly 0.75 words in English. LLM pricing and context limits are measured in tokens.

**Tool / Function**  
A callable operation exposed to an agent for deterministic actions. Examples: API call, database query, calculation.

**Transformer**  
Neural network architecture that uses attention mechanisms. Foundation of modern LLMs (GPT, BERT, Llama).

---

## V

**Vector Database**  
Database optimized for storing and querying high-dimensional vectors (embeddings). Examples: Azure AI Search, Pinecone, Weaviate.

---

## Z

**Zero-Shot Learning**  
Model performs a task without any task-specific examples in the prompt. Relies on pre-training knowledge.

---

## Acronyms

- **AI**: Artificial Intelligence
- **API**: Application Programming Interface
- **APM**: Application Performance Monitoring
- **BERT**: Bidirectional Encoder Representations from Transformers
- **CI/CD**: Continuous Integration / Continuous Deployment
- **F1**: Harmonic mean of precision and recall
- **GPT**: Generative Pre-trained Transformer
- **HITL**: Human-in-the-Loop
- **JSON**: JavaScript Object Notation
- **KPI**: Key Performance Indicator
- **LLM**: Large Language Model
- **ML**: Machine Learning
- **MLOps**: Machine Learning Operations
- **NLP**: Natural Language Processing
- **OCR**: Optical Character Recognition
- **PII**: Personally Identifiable Information
- **PRD**: Product Requirements Document
- **RAG**: Retrieval-Augmented Generation
- **RBAC**: Role-Based Access Control
- **REST**: Representational State Transfer
- **RLHF**: Reinforcement Learning from Human Feedback
- **ROI**: Return on Investment
- **SLA**: Service Level Agreement
- **SOP**: Standard Operating Procedure
- **SQL**: Structured Query Language
- **TLS**: Transport Layer Security
- **UI**: User Interface
- **UX**: User Experience

---

## Next Steps

- Use terminology in PRDs ([PRD Samples](../prd-samples))
- Reference concepts in architecture docs ([Architecture](../architecture))
- Apply metrics definitions in frameworks ([Frameworks](../frameworks))
