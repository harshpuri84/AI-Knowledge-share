# Contributing

Thank you for contributing to the **AI Knowledge Repository for Product Managers**. This repo is optimized for enterprise AI, Azure AI services, event-driven architectures, RAG, and AI agents in logistics and supply chain.

## Principles

- **Practical and production-centered**: Clear artifacts PMs can use tomorrow
- **Azure-first**: With generalizable concepts noted explicitly
- **Sources and attributions**: For all external links
- **Bias to clarity and actionability**: No fluff

## How to add a new resource

- Place links inside the most relevant section and keep titles concise
- Add a one-line annotation describing why the resource is valuable
- Prefer official docs, peer-reviewed papers, or well-curated posts
- Avoid duplications; cross-reference if needed

## How to add prompts or templates

- Include a context block describing intended use, inputs, and outputs
- Prefer structured outputs (JSON) with minimal variability
- Include evaluation notes and example assertions when possible

## File conventions

- One `README.md` per folder; keep sections consistent with the folder purpose
- Use relative links for navigation
- Keep lines under 120 characters for readability

## Pull requests

- Use a clear title and a short description of changes
- Link issues if any; if introducing a new section, update the main README navigation
- Keep PRs focused and small when possible

## Commit message style

Conventional prefix is optional. Examples:
- `add prompt for email order intake extraction`
- `update architecture pattern: rag pipeline with hybrid search`
- `fix broken link in resources`

## Quality and safety

- Do not include secrets, API keys, client names, or proprietary data
- For code or prompts that could call external services, clearly mark that they are examples

## Maintainers

- Curate and verify links monthly
- Run a link-check tool periodically and remove dead links
