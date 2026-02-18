# 🤖 n8n Automation Portfolio

> Intelligent automations built with n8n, OpenAI, and advanced integrations with Brazilian and international APIs — each project solving a real business problem.

---

## 👤 About Me

Developer specialized in process automation with a focus on **AI applied to real business challenges**. Every project in this portfolio was built to eliminate manual work, reduce operational errors, and generate automatic insights for decision-making.

---

## 🛠 Core Stack

| Category | Technologies |
|---|---|
| **Orchestration** | n8n |
| **AI / LLM** | OpenAI GPT-4o, GPT-4o-mini, OpenRouter, Embeddings, AI Agents |
| **Agent Tools** | MCP (Model Context Protocol), RAG, Tool Workflows, SerpAPI |
| **Image Generation** | Kie.ai (text-to-image, image-to-image), Pollinations.ai |
| **Database** | Supabase, PostgreSQL |
| **Storage** | AWS S3, Google Drive, Supabase Storage, ImgBB |
| **Docs / Sheets** | Google Docs, Google Sheets |
| **Communication** | WhatsApp (Evolution API), Gmail, Telegram |
| **Social Media** | X (Twitter), Instagram, Facebook, LinkedIn |
| **Calendar** | Google Calendar |
| **APIs** | Brazilian Federal Revenue, RapidAPI, SerpAPI, PDF.co, Evolution API, Facebook Graph API |
| **Output** | Instagram Carousels, Social Media Posts, PDF Reports, Excel/XLSX, WhatsApp Messages |

---

## 📁 Production Projects

| Project | Description | Nodes | Stack |
|---|---|---|---|
| [🧾 Tax Analysis Agent](./agente-tributario-msv/README.md) | Reads 3 fiscal documents, calculates IVA reduction under LC 214/2025, and delivers a full PDF report via email — zero manual effort | 65+ | GPT-4o · Supabase RAG · Google Drive · Gmail |
| [🎠 Instagram Carousel Agent](./carousel-ai-agent/README.md) | From raw content (news, YouTube, article, text) to published Instagram carousel — insight extraction, Hormozi-framework scriptwriting, AI image generation with brand overlay | 217 | GPT-4o · OpenRouter · Kie.ai · RapidAPI · S3 |
| [🚗 SDR + Closer AI Agent](./sdr-closer-ai-agent/README.md) | Full WhatsApp sales pipeline — SDR qualifies and scores leads (0–100), Closer breaks objections via RAG + books test drives via Google Calendar, 6-stage follow-up runs autonomously | 113 | GPT-4o · MCP · Supabase RAG · Evolution API · Google Calendar |
| [📱 Social Media Content Agent](./social-media-content-agent/README.md) | Single prompt → platform-optimized post for X, Instagram, Facebook, LinkedIn, Threads and YouTube Shorts — AI image generation, human approval gate via Gmail, and direct publishing via native APIs | 100 | GPT-4o · SerpAPI · Pollinations.ai · Google Docs · Gmail · Telegram |

---

## 🏗 Architecture Philosophy

All projects follow the same core principles:

**1. Modularity**
Each responsibility lives in a dedicated agent or sub-workflow. The main flow orchestrates; specialized agents execute.

**2. Error Handling**
Validation via Switch and Filter nodes, API fallback chains, retry logic, and structured logging to trace failures at every step.

**3. Security**
Zero hardcoded credentials. Everything runs through n8n environment variables or native credentials. All JSONs in this repository are fully sanitized — credentials, URLs, IDs, phone numbers, and instance hashes stripped before versioning.

**4. Actionable Outputs**
Every agent delivers a concrete result: a booked meeting, a published post, a PDF report, a WhatsApp message — not just a log.

**5. RAG (Retrieval-Augmented Generation)**
Agents backed by Supabase Vector Store + OpenAI Embeddings for responses grounded in real business documents (tax law, product specs, sales scripts).

**6. MCP (Model Context Protocol)**
Production-grade tool exposure via n8n's native MCP servers — agents access Google Calendar, knowledge bases, and external APIs through a standardized, auditable protocol.

**7. Async-First**
Long-running tasks (image generation, API jobs) are handled with polling loops and wait nodes. Scheduled triggers power autonomous follow-up pipelines that run without any human trigger.

**8. External Configuration**
System prompts and output schemas stored in Google Docs — brand managers update content standards without touching workflows. Schemas validated before any API call.

---

## 📬 Contact

> *Portfolio complete — 4 production agents, 495+ nodes total.*
