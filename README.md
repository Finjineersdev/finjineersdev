# Hi, I'm Haseeb 👋

**AI Engineer · LLMs, RAG & AI Agents · Python, FastAPI, LangChain**

I build production AI systems: retrieval pipelines, agent workflows, and the backends that connect LLMs to real applications and real users.

[![Open to remote roles](https://img.shields.io/badge/Open_to-Remote_AI_Engineering_roles-2ea44f?style=flat-square)](#-lets-talk)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-haseeb--hanif-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/haseeb-hanif-ai-engineer/)
[![Email](https://img.shields.io/badge/Email-mhaseeb.it%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mhaseeb.it@gmail.com)
![Based in Lahore, PKT UTC+5](https://img.shields.io/badge/Lahore_·_UTC%2B5-overlaps_US_·_UK_·_EU-555?style=flat-square)

---

## What I do

- **RAG pipelines**: ingestion, chunking, embeddings, retrieval and grounded answers with citations you can check.
- **AI agents**: tool-using agent workflows that take real actions inside existing products.
- **LLM backends**: Python/FastAPI and Node/NestJS services that put models behind auth, queues, logging and retries.
- **LLMOps habits**: evals, failure handling (truncation, refusals, timeouts), cost tracking and fallback models.
- **End-to-end delivery**: 6+ years shipping production software, from client requirements to deployment.

## Featured work

| Project | What it is | Stack |
|---|---|---|
| [**EU AI Act, cited**](https://github.com/Finjineersdev/eu-ai-act-rag) | Ask the EU AI Act a question and get an answer where every citation is checked in code against the official text. Hybrid retrieval, Claude with Citations, guards for truncation, refusals and user pushback, and published evals: 281/281 citations verified, 20/20 answers cite the right Article. [**Live demo**](https://eu-ai-act-rag-v1-2-1.onrender.com) | Python · FastAPI · Claude API · BM25 + embeddings · Docker · GitHub Actions |
| [**AI Act risk agent**](https://github.com/Finjineersdev/ai-act-risk-agent) | A Claude agent that classifies an AI system under the EU AI Act: it searches the Act, asks when a deciding fact is missing, and code checks every quote and the tier's logic. Builds on EU AI Act, cited. Evals: 30/30 tiers correct, 4/4 vague cases asked. [**Live demo**](https://ai-act-risk-agent-v1-2-0.onrender.com) | Python · Claude tool use · FastAPI · Docker · GitHub Actions |
| [**OpenSweep**](https://github.com/Finjineersdev/OpenSweep) | Open-source developer disk cleaner for macOS. Finds rebuildable folders (`node_modules`, `.venv`, `target`…), explains why each one is safe to remove, and makes every clean reversible. Ships with signed releases, an SBOM, build attestations and a Homebrew cask. | Rust · Swift · Python · GitHub Actions |
| [**STRATA OS backend**](https://github.com/Finjineersdev/strata-os-backend) | Event-driven backend for AI agents. Creating an agent publishes an event over Redis, a worker calls the OpenAI API and the result is logged to PostgreSQL. JWT-protected, documented with Swagger, runs in Docker. | NestJS · TypeScript · PostgreSQL · Redis · OpenAI |
| **AI client work** *(private)* | RAG pipelines and agent workflows at Finjineers that find customer patterns and answer user questions over company data. | Python · FastAPI · LangChain · LLM APIs |
| **Sisly** *(private)* | AI-powered women's health app with personalized meal plans, auth and subscriptions. | Python · MERN stack |

```bash
brew install --cask finjineersdev/tap/opensweep   # try OpenSweep
```

## Open-source contributions

Merged fixes and features in other people's projects:

- [**LEANN**](https://github.com/StarTrail-org/LEANN) (13.8k★): [rebuild indexes built from individual files](https://github.com/StarTrail-org/LEANN/pull/482)
- [**trafilatura**](https://github.com/adbar/trafilatura) (7.2k★): [filter sitemap entries by modification date](https://github.com/adbar/trafilatura/pull/1192)
- [**chunkhound**](https://github.com/chunkhound/chunkhound) (1.4k★): [keep large Go files linear in parse time](https://github.com/chunkhound/chunkhound/pull/578)
- [**MacSai**](https://github.com/iliyami/MacSai): [show download and upload speed in the menu bar](https://github.com/iliyami/MacSai/pull/277)

## Tech stack

**AI / LLM:** LangChain · RAG · AI agents · OpenAI API · Anthropic Claude API · embeddings & vector search · prompt engineering · LLM evals<br>
**Backend:** Python · FastAPI · Node.js · NestJS · TypeScript · REST APIs · JWT auth<br>
**Data:** PostgreSQL · Redis · MongoDB · MySQL · Supabase<br>
**Infra:** Docker · GitHub Actions · AWS · Google Cloud · Cloudflare · Sentry

## Experience

| Role | Company | When |
|---|---|---|
| **AI Engineer** | Finjineers | 2026 – now |
| Full-Stack Developer (MERN, Python, AI features) | Finjineers | 2023 – 2025 |
| Senior Mobile App Developer (fintech app, shipped to launch) | Finjineers | 2022 – 2023 |
| Mobile Application Developer | Aspire Analytica | 2020 – 2022 |

## Writing

I post about LLMOps, RAG, agents and AI security on [LinkedIn](https://www.linkedin.com/in/haseeb-hanif-ai-engineer/) several times a week: production failure modes, eval design, and what new releases change for engineers who ship.

## 📫 Let's talk

**Open to remote AI Engineer / LLM Engineer roles** (full-time or contract) with US, UK, EU and Canadian teams. I'm comfortable with async work, written specs and overlapping hours.

- 💼 [linkedin.com/in/haseeb-hanif-ai-engineer](https://www.linkedin.com/in/haseeb-hanif-ai-engineer/)
- 📧 [mhaseeb.it@gmail.com](mailto:mhaseeb.it@gmail.com)
