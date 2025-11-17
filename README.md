# AI Knowledge Repository for Product Managers

A curated, production-focused knowledge base for a **10x AI Product Manager** working in enterprise environments with emphasis on **Azure OpenAI**, **AI agents**, **RAG**, **event-driven microservices**, and **logistics & supply chain automation**.

## 🎯 Audience

- Senior PMs and Product Leaders building AI features, services, and platforms
- Engineering and architecture partners collaborating on agentic orchestration in production

## 📖 Purpose

- Centralize proven patterns, prompts, PRDs, and frameworks
- Speed up discovery and delivery of AI capabilities that create measurable business value

## 🗂️ Navigation

- **[Prompt Library](./prompt-library)** — Production-ready prompt patterns and templates
- **[PRD Samples](./prd-samples)** — AI product requirement document templates
- **[Strategy](./strategy)** — AI strategy frameworks and ROI models
- **[Use Cases](./use-cases)** — Real-world AI applications across industries
- **[Resources](./resources)** — Curated tools, papers, blogs, and learning materials
- **[Architecture](./architecture)** — AI system architecture patterns and diagrams
- **[Frameworks](./frameworks)** — Product frameworks (prioritization, evaluation, experimentation)
- **[Glossary](./glossary)** — AI terminology and concepts

## 🏗️ Architecture Spotlight

This repository is informed by real-world enterprise AI architecture:

- **AI Agentic Layer on Azure**: Email Ingestion, Order Orchestration, CargoWise Integration, Feedback Agents
- **Event-Driven Backbone**: Kafka/Event Hubs + Event Grid for fanout routing
- **Azure AI Capabilities**: Azure OpenAI, AI Document Intelligence, Azure AI Search, Logic Apps, Functions, Monitor, Application Insights, Azure Machine Learning, Key Vault, Container Apps
- **RAG Feedback Loop**: Operators provide corrections that flow back into evaluation sets and knowledge bases

## 🚀 How to Use This Repo

1. Start with **[Architecture](./architecture)** and **[Strategy](./strategy)** to frame your approach
2. Use **[PRD Samples](./prd-samples)** and **[Frameworks](./frameworks)** to move from concept to delivery
3. Drop in prompts from **[Prompt Library](./prompt-library)**, then evaluate with metrics in **[Frameworks](./frameworks)**
4. Expand with new links and examples in **[Resources](./resources)** and **[Use Cases](./use-cases)**

---

## 📚 Curated Links by Category

### AI Product Strategy & Leadership

- [Emerging Architectures for LLM Applications](https://a16z.com/emerging-architectures-for-llm-applications/) — a16z's framework for building LLM applications
- [People + AI Guidebook](https://pair.withgoogle.com/guidebook/) — Google's human-centered AI design patterns
- [The Economic Potential of Generative AI](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-economic-potential-of-generative-ai) — McKinsey on GenAI business impact
- [The ML Test Score](https://research.google/pubs/pub45742/) — Production readiness checklist for ML systems
- [Working Backwards: PR/FAQ Overview](https://www.pragmaticinstitute.com/resources/articles/product/what-is-amazons-pr-faq/) — Amazon's product development approach
- [Microsoft Cloud Adoption Framework for AI](https://learn.microsoft.com/azure/cloud-adoption-framework/innovate/ai/) — Enterprise AI adoption guidance

### AI Agents & Orchestration

- [LangGraph](https://langchain-ai.github.io/langgraph/) — Multi-agent workflows with stateful graphs
- [Microsoft AutoGen](https://microsoft.github.io/autogen/) — Multi-agent conversation framework
- [Semantic Kernel](https://learn.microsoft.com/semantic-kernel/) — LLM orchestration on .NET and Python
- [CrewAI](https://docs.crewai.com/) — Role-based agent collaboration framework
- [Azure OpenAI Function Calling](https://learn.microsoft.com/azure/ai-services/openai/how-to/function-calling) — Tool use patterns
- [Reflexion Paper](https://arxiv.org/abs/2303.11366) — Self-reflection for language agents

### LLMs & Foundation Models

- [Azure OpenAI Service](https://learn.microsoft.com/azure/ai-services/openai/overview) — Enterprise LLM platform
- [OpenAI Platform Docs](https://platform.openai.com/docs) — Official OpenAI API documentation
- [Meta Llama](https://ai.meta.com/llama/) — Open-source LLM family
- [Mistral AI](https://docs.mistral.ai/) — European LLM provider with strong reasoning models
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/index) — Open-source model library
- [DeepSpeed](https://www.deepspeed.ai/) — Microsoft's training and inference optimization library

### RAG (Retrieval-Augmented Generation)

- [RAG Explained by Pinecone](https://www.pinecone.io/learn/retrieval-augmented-generation/) — Comprehensive RAG primer
- [LlamaIndex](https://docs.llamaindex.ai/) — Data framework for LLM applications
- [LangChain Retrieval Guide](https://python.langchain.com/docs/use_cases/question_answering/) — RAG patterns and chains
- [DSPy](https://dspy.ai/) — Declarative LLM optimization framework
- [Azure AI Search](https://learn.microsoft.com/azure/search/) — Enterprise search with vector and hybrid capabilities
- [Hybrid Search in Azure AI Search](https://learn.microsoft.com/azure/search/hybrid-search-overview) — Vector + keyword search patterns

### Azure AI Services & Cloud Platforms

- [Azure AI Document Intelligence](https://learn.microsoft.com/azure/ai-services/document-intelligence/overview) — OCR and document parsing
- [Azure AI Studio & Prompt Flow](https://learn.microsoft.com/azure/ai-studio/how-to/prompt-flow) — Low-code LLM workflows
- [Azure Event Grid](https://learn.microsoft.com/azure/event-grid/overview) — Event routing and fanout
- [Azure Event Hubs Kafka](https://learn.microsoft.com/azure/event-hubs/azure-event-hubs-kafka-overview) — High-throughput event streaming
- [Azure Logic Apps](https://learn.microsoft.com/azure/logic-apps/logic-apps-overview) — Workflow automation and integration
- [Azure Functions](https://learn.microsoft.com/azure/azure-functions/functions-overview) — Serverless compute
- [Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/overview) — Observability platform
- [Application Insights](https://learn.microsoft.com/azure/azure-monitor/app/app-insights-overview) — APM for distributed systems
- [Azure Machine Learning](https://learn.microsoft.com/azure/machine-learning/) — MLOps platform
- [Azure Key Vault](https://learn.microsoft.com/azure/key-vault/general/overview) — Secrets and certificate management

### Product Management Frameworks for AI

- [RICE Prioritization](https://www.intercom.com/blog/rice-simple-prioritization-for-product-managers/) — Reach, Impact, Confidence, Effort
- [North Star Metric Playbook](https://amplitude.com/blog/north-star-metric) — Product-led growth framework
- [HEART Framework](https://research.google/pubs/pub36299/) — Google's user-centric metrics
- [Experimentation in ML](https://codeascraft.com/2020/09/29/improving-experimentation-for-search-rankings/) — Etsy's approach to ML A/B testing
- [Langfuse Docs](https://docs.langfuse.com/docs) — LLM quality and cost measurement
- [PR/FAQ Template Walkthrough](https://lewishowes.com/podcast/amazon-pr-faq-explained/) — Amazon working backwards method

### Prompt Engineering

- [OpenAI Cookbook](https://cookbook.openai.com/) — Practical prompt engineering recipes
- [Prompt Engineering Guide](https://www.promptingguide.ai/) — Comprehensive prompt techniques
- [Azure Prompt Flow Quickstart](https://learn.microsoft.com/azure/ai-studio/how-to/prompt-flow/quickstart) — Visual prompt development
- [Anthropic Prompt Engineering](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) — Claude-specific best practices
- [Guardrails AI](https://www.guardrailsai.com/) — Output validation and structure enforcement

### AI Ethics & Governance

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — US federal AI risk standards
- [Microsoft Responsible AI Resources](https://www.microsoft.com/ai/responsible-ai-resources) — RAI principles and tools
- [EU AI Act](https://artificialintelligenceact.eu/) — European AI regulation tracker
- [ISO/IEC AI Standards](https://www.iso.org/committee/6794475.html) — International AI management standards
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) — LLM security risks

### Tools & Platforms

- [Langfuse](https://langfuse.com/docs) — LLM analytics, evals, and observability
- [Weights & Biases](https://wandb.ai/site) — ML experiment tracking
- [MLflow](https://mlflow.org/) — Open-source MLOps platform
- [Evidently AI](https://www.evidentlyai.com/) — ML model monitoring
- [Promptfoo](https://promptfoo.dev/) — LLM testing and red-teaming
- [OpenTelemetry](https://opentelemetry.io/) — Observability standard for distributed systems

### Learning Resources (Courses, Books, Papers)

- [Building Systems with ChatGPT](https://www.deeplearning.ai/short-courses/building-systems-with-chatgpt/) — DeepLearning.AI short course
- [Generative AI with LLMs](https://www.coursera.org/learn/generative-ai-with-llms) — Coursera course by DeepLearning.AI & AWS
- [Stanford CS224U: Natural Language Understanding](https://web.stanford.edu/class/cs224u/) — Advanced NLP course
- [Stanford CS324: Large Language Models](https://stanford-cs324.github.io/winter2022/) — LLM foundations
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/) — Production ML course
- [Microsoft Learn: Azure OpenAI](https://learn.microsoft.com/training/paths/explore-azure-openai/) — Official Azure OpenAI training

### Communities & Newsletters

- [The Sequence](https://thesequence.substack.com/) — ML/AI research newsletter
- [Import AI by Jack Clark](https://jack-clark.net/) — Weekly AI news and analysis
- [Ben's Bites](https://www.bensbites.co/) — Daily AI news
- [Latent Space](https://www.latent.space/) — AI engineering podcast and newsletter
- [MLOps Community](https://mlops.community/) — Production ML practices
- [Azure AI Tech Community](https://techcommunity.microsoft.com/t5/ai-azure-ai/ct-p/AzureAI) — Azure AI discussions

---

## 🤝 Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for submission standards and curation guidelines.

## 📝 License

This repository is maintained as a personal knowledge base. Feel free to fork and adapt for your own use.

---

**Maintained by**: Harsh Puri  
**Focus Areas**: Enterprise AI, Azure OpenAI, AI Agents, RAG, Event-Driven Architecture, Supply Chain Automation
