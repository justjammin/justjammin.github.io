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

## Projects

- [Training Platform](/demos/training-platform/): A working 77-intent classifier: 90.86% test macro-F1, calibrated human-review routing, and 11.71 ms CPU p95. Built on reproducible Kaggle training, full-state recovery, Ray/PyTorch execution, and Databricks reporting workflows.
- [Astra](https://astra-os.justjammin.workers.dev): A portable agent harness that takes work from product intent to verified implementation through five explicit gates, with a live review console and human approvals.
- [xoxo-eval](https://xoxo.justjammin.workers.dev): A head-to-head evaluation workbench for coding agents. Compare Claude Code and Codex on isolated tasks, inspect the evidence, and bring in a blind judge.
- [Legible](https://writelegible.com): Writing tracker for authors, designed as a calmer alternative to existing trackers.

## Lab

- RCM Denial Agent. Works denied claims from an event bus. Rules close the denials with one right answer; the agent reads the rest from an evidence packet with read-only tools, and a validator checks every proposed appeal or corrected claim before it leaves. Stack: Python, Amazon Bedrock, EventBridge + SQS, Step Functions, Lambda + Powertools, CloudWatch + X-Ray.
- AI SRE Agent. Investigates an alert across logs, metrics and recent deploys, then proposes a root cause and a remediation for an on-call engineer to approve. Stack: TypeScript, Pi harness, Amazon Bedrock, Langfuse, Datadog.
- Kanaguri Multi-Agent System. A content-production system where planner, researcher, scriptwriter and editor agents hand work through human review gates to a finished video. Stack: Claude Code plugin, Subagents + skills, Factory DAG runtime, Remotion, Playwright, Higgsfield.
- Vanguard. A sales-enablement agent that researches an account, preps the call, qualifies the AI use case and drafts a pilot outline. Stack: Claude Managed Agents, Claude Code subagent, Skill, Local MCP server.
- Helix. A health and life sciences agent that produces cited evidence briefs from public literature, with no patient data and human sign-off. Stack: Claude Managed Agents, Orchestrator-workers, Skill, Local MCP server.
- SAGE. Evaluates currency-pair strategies and records simulated trades for human review. Signal-judge, evidence-advisor and review-analyst agents score setups against a rubric and never issue trade instructions. Stack: Claude Managed Agents, Claude Agent SDK, LangChain, Vercel Functions.
- Astra OS. A portable, spec-driven agent harness. Five gated phases take work from product intent to verified implementation, driving Pi or the coding CLI you already use. Stack: TypeScript, Pi SDK, LangGraph.js, Claude Code / Codex CLIs, Anthropic sandbox runtime, Zod.
- LENA. A model-agnostic agent harness that runs any model through one LangGraph state machine, with context engineering, multi-agent orchestration and RAG skillsets. Stack: Python, LangGraph, Claude / GPT / Gemini / Ollama, mem0 + Zep, PostgreSQL, OpenTelemetry.
- Argos. LENA rebuilt as a TypeScript monorepo on the Flue agent-harness framework, with routing, guardrails and retrieval as independent packages. Stack: TypeScript, Flue, Valibot, Monorepo.
- xoxo-eval. A head-to-head workbench for coding agents. Two Claude Code or Codex candidates run isolated tasks, assertions check the result, and a blind judge compares them. Stack: TypeScript, Bun, Elysia, MCP, Claude Code + Codex headless.
- redMage. A plugin that reveals requirements, shapes the plan and summons a coordinated party of agents to build and guard the change. Stack: Claude Code plugin, Codex plugin, Agent skills, Multi-agent party.
- GAVEL. A loop-engineering framework that freezes contract-first RED proofs before an agent can grade its own work, and halts on spin or drift. Stack: TypeScript, Contract-first checks, Deterministic verification.
- promper. A prompt-engineering toolkit that routes rough intent to the specialist agent it belongs to before a run begins. Stack: TypeScript, Claude Code, Agent routing.
- invokerai. Routes a task to the right agent from 60+ curated agents with an offline ML classifier, served to 20+ editors over MCP. Stack: Python, Offline ML, MCP server.
- JungleJuice. Five parallel OWASP agents browse bug bounty targets with Playwright, with Discord human gates before any payload runs or report is filed. Stack: Python, Anthropic SDK, FastAPI, Playwright, PostgreSQL, Discord gates.
- RAG against the machine. Agentic code Q&A: hybrid dense, BM25 and graph retrieval with cross-encoder reranking and HyDE, answered by Claude with citations. Stack: Python, Claude, MCP, ChromaDB / pgvector, BM25, Graphiti.
- Fellowship Chapel Greeter. A first-visitor greeter that answers from a church's public pages with fused BM25, dense and HyDE retrieval and a reranker. Client scenario on synthetic questions. Stack: Python, LangGraph, FastAPI, Qdrant, Claude, Langfuse + LangSmith.
- LLM Output Arbitrator. Checks competing model explanations against a safety vocabulary and recorded evidence, then picks the safest supported answer. Client scenario on synthetic data. Stack: Python, LangGraph, FastAPI, Pydantic.
- HotDrops. A throwaway prototype that watches limited-drop listings and tells a shopper the moment a specific item is buyable at an acceptable price. Stack: TypeScript, Anthropic SDK, Playwright.

## For Agents

- [Reading guide](/AGENTS.md)
- [LLM overview](/llms.txt)
- [Site map](/SITEMAP.md)
- [Profile index](/INDEX.md)
