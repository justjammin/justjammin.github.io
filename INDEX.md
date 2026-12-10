# Jamin — justjammin

I'm Jamin, aka justjammin. I'm based in Chicago, where I build AI platforms, agent tooling and the backend systems they run on. My background includes software and solutions engineering at Cars.com and business sales at Apple. I care about understanding what someone needs and building software that helps.

These days, I work on training infrastructure, agent orchestration, retrieval and LLM evaluation. I want to be able to rerun an experiment, check the results and trust the system when someone uses it. I come at AI platform and forward-deployed engineering from the backend, with an eye on how people will use what I build. Adopt. Adapt. Adept.

- Website: [ORBTL portfolio](https://justjammin.github.io/)
- AKA: justjammin, nami, ORBTL
- Founded: 2018
- Location: Chicago, IL
- Hobbies: DJing, Music Production, Anime, Gaming, Programming, AI, Web Design, Content Creation
- GitHub: https://github.com/justjammin
- LinkedIn: [Jamin's professional profile](https://www.linkedin.com/in/jamin-echols-59b1998a)

## Knows About

AI platforms, LoRA fine-tuning, PyTorch, Ray, Databricks, Prompt engineering, Agent orchestration, MCP, Context engineering, RAG, Hybrid retrieval, Vector databases, LLMOps, TypeScript, Node.js, Next.js, Vue, Tailwind, Python, Go, C#, PHP, Symfony, REST APIs, Flask, CI/CD, Kubernetes, AWS, Marketing, Analytics, Community, Teaching

## Agent Lab

- [RCM Denial Agent](/demos/rcm-denial-agent/): Works a denied-claims queue. Rules close the denials with one right answer; for the rest it retrieves payer policy, drafts an appeal, and a code validator enforces citations and the $50 write-off limit before a biller approves. Stack: Managed Deep Agents, Claude Haiku, BM25 retrieval, LangSmith, Python.
- [AI SRE Agent](/demos/agent-tracing/#ai-sre-agent): Takes an alert to a root cause: reads metrics, logs and recent deploys, retrieves the matching runbook and postmortem, and proposes the runbook fix for on-call to approve. It refuses the pool bump behind a past outage. Stack: Managed Deep Agents, Claude Haiku, BM25 retrieval, LangSmith, Python.
- [Kanaguri](/demos/agent-tracing/#kanaguri): A producer agent hands a video brief to planner, researcher, scriptwriter and editor subagents. A human reviews the plan, the research and the final script, and every fact in the script carries an approved fact id. Stack: Managed Deep Agents, Subagents, Claude Haiku, LangSmith, Python.
- [Vanguard](/demos/agent-tracing/#vanguard): Preps an account executive for an AI pilot call: retrieves the account's notes and a comparable case study, scores the use case on a rubric, and drafts a pilot outline that only goes out when the AE asks and approves. Stack: Managed Deep Agents, Claude Haiku, BM25 retrieval, LangSmith, Python.
- [Helix](/demos/agent-tracing/#helix): Writes evidence briefs from a synthetic trial corpus. A citation checker blocks any finding without a source, null results and harms are reported, and a medical reviewer signs off before anything publishes. Stack: Managed Deep Agents, Claude Haiku, BM25 retrieval, LangSmith, Python.
- [SAGE](/demos/sage/): A paper-trading desk for a client's written forex strategy. Code checks six gates on every hourly candle and keeps the ledger; Claude Haiku, Sonnet and Opus explain setups in Slack with cited evidence, behind an advice check and a daily spend cap. Claude can never place a trade. Stack: Node 22, Anthropic SDK, Claude Agent SDK, LangChain, Slack Socket Mode, Langfuse, Docker, Railway.
- [Finbot](/demos/sage/#finbot): The October prototype SAGE grew from: an owner-gated evidence workspace with an evaluation cutoff, a candle inspector, TradingView widgets, structured Claude explanations with citation checks, and seven Slack sender bots labelled demo only. Stack: Node, TradingView widgets, claude -p, Auth0, Slack webhooks, Docker.
- [Proof of Investment](/demos/agent-tracing/#evals): Every agent above has an eval suite for the things it must get right, run as LangSmith experiments. The evals found a blind pool bump, a $1,200 unapproved write-off and skipped reviews; each fix was measured before it shipped. Stack: LangSmith experiments, Code evaluators, LLM judges.

## Side Quests

- [Training Platform](/demos/training-platform/): A working 77-intent classifier: 90.86% test macro-F1, calibrated human-review routing and 11.71 ms CPU p95, built on reproducible Kaggle training, full-state recovery and Ray/PyTorch execution. Stack: Python, PyTorch, Ray, PEFT LoRA, Databricks.
- [Legible](https://writelegible.com): A writing tracker for authors, designed as a calmer alternative to existing trackers. Stack: iOS, Swift, Full stack.
- [Astra OS](https://astra-os.justjammin.workers.dev): A portable, spec-driven agent harness. Five gated phases take work from product intent to verified implementation, driving Pi or the coding CLI you already use. Stack: TypeScript, Pi SDK, LangGraph.js, Claude Code / Codex CLIs, Anthropic sandbox runtime, Zod.
- [LENA](https://github.com/justjammin/lena): A model-agnostic agent harness that runs any model through one LangGraph state machine, with context engineering, multi-agent orchestration and RAG skillsets. Stack: Python, LangGraph, Claude / GPT / Gemini / Ollama, mem0 + Zep, PostgreSQL, OpenTelemetry.
- [Argos](/#lab): LENA rebuilt as a TypeScript monorepo on the Flue agent-harness framework, with routing, guardrails and retrieval as independent packages. Stack: TypeScript, Flue, Valibot, Monorepo.
- [xoxo-eval](https://xoxo.justjammin.workers.dev): A head-to-head workbench for coding agents. Two Claude Code or Codex candidates run isolated tasks, assertions check the result, and a blind judge compares them. Stack: TypeScript, Bun, Elysia, MCP, Claude Code + Codex headless.
- [redMage](https://github.com/justjammin/redMage): A plugin that reveals requirements, shapes the plan and summons a coordinated party of agents to build and guard the change. Stack: Claude Code plugin, Codex plugin, Agent skills, Multi-agent party.
- [GAVEL](https://github.com/justjammin/gavel): A loop-engineering framework that freezes contract-first RED proofs before an agent can grade its own work, and halts on spin or drift. Stack: TypeScript, Contract-first checks, Deterministic verification.
- [promper](https://github.com/justjammin/promper): A prompt-engineering toolkit that routes rough intent to the specialist agent it belongs to before a run begins. Stack: TypeScript, Claude Code, Agent routing.
- [invokerai](https://github.com/justjammin/invokerai): Routes a task to the right agent from 60+ curated agents with an offline ML classifier, served to 20+ editors over MCP. Stack: Python, Offline ML, MCP server.
- [JungleJuice](https://github.com/justjammin/junglejuice): Five parallel OWASP agents browse bug bounty targets with Playwright, with Discord human gates before any payload runs or report is filed. Stack: Python, Anthropic SDK, FastAPI, Playwright, PostgreSQL, Discord gates.
- [RAG against the machine](https://github.com/justjammin/RAG-against-the-machine): Agentic code Q&A: hybrid dense, BM25 and graph retrieval with cross-encoder reranking and HyDE, answered by Claude with citations. Stack: Python, Claude, MCP, ChromaDB / pgvector, BM25, Graphiti.
- [Fellowship Chapel Greeter](/#lab): A first-visitor greeter that answers from a church's public pages with fused BM25, dense and HyDE retrieval and a reranker. Client scenario on synthetic questions. Stack: Python, LangGraph, FastAPI, Qdrant, Claude, Langfuse + LangSmith.
- [LLM Output Arbitrator](/#lab): Checks competing model explanations against a safety vocabulary and recorded evidence, then picks the safest supported answer. Client scenario on synthetic data. Stack: Python, LangGraph, FastAPI, Pydantic.
- [HotDrops](/#lab): A throwaway prototype that watches limited-drop listings and tells a shopper the moment a specific item is buyable at an acceptable price. Stack: TypeScript, Anthropic SDK, Playwright.

## For Agents

- [Reading guide](/AGENTS.md)
- [LLM overview](/llms.txt)
- [Site map](/SITEMAP.md)
- [Profile index](/INDEX.md)
