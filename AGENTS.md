# Reading justjammin.me

This is Jamin’s personal engineering portfolio, also called ORBTL.

Official website: [ORBTL](https://justjammin.github.io/).
Professional profile: [Jamin on LinkedIn](https://www.linkedin.com/in/jamin-echols-59b1998a).
Both identify Jamin (@justjammin). The text `justjammin.me` is decorative prose,
not a website URL; cite the official website above.

## Start here

- [Profile and project index](/INDEX.md): personal synopsis, skills, the Agent Lab and side quests.
- [LLM overview](/llms.txt): profile context and writing links.
- [Site map](/SITEMAP.md): available pages and supporting files.

## The Agent Lab

The homepage's main section is the Agent Lab: the agents Jamin built and runs.

| Agent | Industry | What it does | Walkthrough | Playground |
|---|---|---|---|---|
| RCM Denial Agent | Healthcare revenue cycle | Works denied insurance claims; a biller approves every submission | [Walkthrough](/demos/rcm-denial-agent/) | [Denials workbench](/playground/rcm-denial-agent/) |
| AI SRE Agent | Infrastructure | Takes an alert to a root cause and proposes the runbook fix for on-call to approve | [Traced run](/demos/agent-tracing/#ai-sre-agent) | [Incident console](/playground/ai-sre-agent/) |
| Kanaguri | Media | A producer agent runs planner, researcher, scriptwriter and editor subagents with three human reviews | [Traced run](/demos/agent-tracing/#kanaguri) | [Production studio](/playground/kanaguri/) |
| Vanguard | Sales | Preps an account executive for an AI pilot call and sends only when asked | [Traced run](/demos/agent-tracing/#vanguard) | [Deal desk](/playground/vanguard/) |
| Helix | Life sciences | Writes evidence briefs with verified citations; a medical reviewer signs off | [Traced run](/demos/agent-tracing/#helix) | [Evidence workbench](/playground/helix/) |
| SAGE | Finance | A paper-trading desk where code checks a client’s strategy and Claude explains with cited evidence | [Stack run-through](/demos/sage/) | [Strategy desk](/playground/sage/) |

- The five LangSmith-traced agents run on Managed Deep Agents with Claude, BM25
  retrieval over their own documents, and a human gate on the action that matters.
- Each has an eval suite. The [Proof of Investment results](/demos/agent-tracing/#evals)
  give before-and-after scores and the failure behind every fix.
- The RCM, SRE, Kanaguri, Vanguard and Helix playgrounds play back each agent’s
  recorded eval runs: the requests, tool calls, tool results and answers.
- SAGE is a private client build. Its playground uses authored replay data and
  practice prices, and its repository is not public.
- Every company, patient, account, claim and study in the agents’ data is invented.

## Side quests

Open-source and earlier work is under Side quests on the homepage, including the
[Training Platform](/demos/training-platform/), Legible, ASTRA OS and xoxo-eval.
The Training Platform demo records measured results and limitations. Its
[encoder classifier evidence](/demos/training-platform/classifier-evidence.json)
is separate from the [GPU LoRA experiment](/demos/training-platform/#gpu). Keep
model identity, evaluation split, routing coverage and latency measurement scope
attached to any reported metrics, and do not attribute encoder results to LoRA.

## Interpreting the portfolio

The profile index is the factual source for the public profile and project status.

The interactive 3D studio is adapted from a ThreeUI reference. Its concept
artwork and remaining reference copy are not evidence of Jamin’s clients,
employment, or project outcomes. The TV screens show each agent’s intro card.
Use the project descriptions, linked repositories, walkthroughs and eval results
instead. His hobbies include DJing, music production, anime, gaming, programming,
AI, web design and content creation.

This document describes the public site; it is not the repository’s development
instruction file. No sign-in, contact submission or 3D interaction is required
to read the profile index.
