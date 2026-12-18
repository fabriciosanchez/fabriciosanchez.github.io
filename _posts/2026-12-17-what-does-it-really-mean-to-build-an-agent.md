---
title: "What Does It Really Mean to Build an Agent?"
categories: [technology, artificial intelligence, architecture, cloud, transformation, spotlight]
author: fabricio
hidden: false
excerpt: "Everyone in every industry right now is talking about agents and the disruption potential those intelligent and autonomous digital beings have, but very few people is talking about what does it really mean to build an agent and not only an API wrapper to a LLM. This article throws some light into that subject grounds you around what production-ready agents usually look like."
tags: featured
image: ../assets/img/what-does-it-really-mean-to-build-an-agent-header.jpg
---

Over the past few months, I have sat in dozens of executive briefings and architecture reviews where someone opens a slide deck, smiles proudly, and says: *"Look, we built an AI agent!"*

Then we open the repository, and "Boom!".

What is sitting inside? A fifty-line script wrapping a Large Language Model API, alongside a three-paragraph system prompt telling the model to *"be helpful and accurate,"* and maybe two hardcoded functions stitched together with a fragile `while` loop. No state persistence. No memory boundaries. No execution isolation. No budget caps. Just raw optimism and an API key.

And that's ok. We're in the middle of transformation process where the industry is trying to understand "what is it the software I need to build next?". This is no different than what we saw with the cloud and with containerization, BTW.

If you have spent long-enough time in the tech and enterprise spaces like I have, this movie feels painfully familiar. Back around 2008, companies lifted a monolithic virtual machine out of a basement datacenter, dropped it onto a public cloud, and declared themselves *"cloud-native."* In 2023, everyone slapped a chat widget onto an existing web portal and announced their *"AI transformation."* Today, we are living through a massive wave of what analysts have started calling **"agent washing."**

For starters, let's dig a bit more and see what recent data has shown regarding agents adoption in enterprise.

For instance, according to [Gartner, over 40% of agentic AI projects will be canceled by the end of 2027](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027), driven primarily by escalating costs, unclear business value, and inadequate risk controls. Even more alarming: in that same research, Gartner estimated that out of thousands of vendors claiming to offer "agentic" products, only around **130** actually deliver genuine agentic capabilities.

Meanwhile, [McKinsey’s 2026 Global Survey on the State of AI](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-global-survey-2026-on-the-road-to-roi) shows that while **40% of large enterprises** (organizations with over $1 billion in revenue) are scaling AI agents in at least one business function, only **37%** report any measurable impact from AI, and just **6%** qualify as high performers attributing at least 5% of EBIT to AI with significant impact.

I don't know what you think but from my perspective, these aren't encouraging numbers, right?!

When it comes to safe, scaled governance, a separate March 2026 study [McKinsey’s State of AI Trust in 2026](https://www.mckinsey.com/capabilities/quantumblack/our-insights/state-of-ai-trust-in-2026-shifting-to-the-agentic-era) found that only about **30% of organizations** have reached maturity level 3 or higher across strategy, governance, and agentic controls, with nearly two-thirds citing security and risk concerns as the top barrier holding back broader rollout.

Why am I sharing these numbers with you right out of the gate?

To make my case that those projects are not failing because the underlying foundation models are not smart enough. Modern reasoning models are pretty  capable as you might know. Projects are failing because teams keep mistaking a **model** for an **agent**. They're completely different things that complement each other well.

In earlier posts here on the blog, I wrote about [how agentic workflows are reshaping education](/agentic-education/) and [the strategic dilemma CTOs face when introducing probabilistic workloads into deterministic cloud environments](/the-ctos-dilemma-keeping-the-cloud-alive-while-building-the-autonomous-future/). Today, I want to dive deeper and open up the engineering hood that I've seen and experienced across many agentic projects. 

And I start by asking the question: What does it *really* mean to build an autonomous agent capable of solving messy, real-life business problems? What are the core architectural constructs sitting underneath the surface, how do they shape **performance**, **cost efficiency**, and **security**, and just as importantly: what new failure modes do they introduce when you actually run them in production?

Let’s unpack this.

## Beyond "Prompt Wrapper"

When most people picture an AI agent, they picture a chat bubble or a clever prompt. In reality, the reasoning model is just the tip of the iceberg. It is kinda like the compute engine inside your system, not the system itself. You would never hand a bare database engine to a finance department and ask them to close the quarter on it, right? You need an orchestration runtime, state management, isolation boundaries, identity controls, and observability.

A real production agent works the exact same way.

Let’s ground this with a concrete, real-world scenario from a domain very close to my heart: Education. Imagine a large state department of education (or a multi-campus university system) trying to automate **grant compliance and funding reconciliation** for hundreds of local school districts.

Think about what actually happens in that workflow:

1. A district submits a messy bundle of PDFs, CSV payroll exports, attendance logs, and supplemental letters.

2. The agent must inspect those files, write and run data-validation scripts to cross-check spending against state and federal eligibility rules, and query three separate legacy databases to verify historical enrollment numbers and any active, legally binding policy waivers on file.

3. Along the way, it benefits from remembering non-authoritative operational quirks from previous audit cycles (for instance, that District 14 always exports payroll dates in non-standard formats, or how a given regional auditor prefers exception summaries structured).

4. When it hits a broken API or an ambiguous discrepancy or response, it cannot simply throw an exception and quit. It needs to re-plan, request clarification from a human auditor, pause for a determined amount of time (hours or days) while waiting for that reply, and then resume safely while verifying that underlying data has not changed in the meantime.

5. Finally, before any funding disbursement or formal rejection notice leaves the building, a human supervisor must inspect the raw evidence and explicitly approve or deny the action.

Now pause for a second and ask yourself: how long would a fifty-line prompt wrapper survive in that scenario? About thirty seconds with multiple LLM's API hit with very low effectiveness.

Just like whatever other critical batch process or service that needs to perform heavy work, to pull off real business work like that reliably, you need a deliberate, multi-layered distributed architecture. Figure 1 lays out the macro anatomy of what a production-grade agent looks like under the hood.

![Anatomy of a Production AI Agent Architecture](../assets/img/agent-production-architecture.jpg)

**Figure 1.** Overall anatomy of a production-ready AI agent

Now, let’s look at how much of that diagram has nothing to do with “writing a better prompt.” Let’s walk through each of these six critical constructs one by one and understand what actually happens inside each one of them.

## The Six Critical Constructs of a Production Agent

### 1. The Agent Harness

At the center of any real agent sits the famous **Agent Harness** (I'm prettty sure you must have heard of it several times, right?!). 

Think of the harness as the operating system (or more accurately, the kernel) of an agent that owns the core execution loop: **Plan -> Act -> Observe -> Verify -> Re-plan**.

In prototypes, developers usually write a simple client-side loop: send a prompt, parse a JSON tool call, run a function, shove the output back into an array, and pray nothing crashes in that process. In production, that approach falls apart the moment a workflow spans many steps or runs for minutes instead of seconds.

Let’s zoom inside that blue box from Figure 1. Figure 2 shows what happens under the hood of a typical production-grade agent harness from the inside out.

![Inside the Agent Harness](../assets/img/agent-harness-internals.jpg)

**Figure 2.** Inside the Agent Harness: a deterministic runtime kernel combining structured task planning, pre/post lifecycle hooks, dynamic model routing, cache-aware context compaction, and durable async state checkpointing.

A real agent harness takes ownership of the hard systems-engineering work:

- **Structured Task Decomposition and Dynamic Re-Planning:** Instead of trying to solve a complex business objective in one giant leap, the planner breaks each iteration into a structured plan snapshot (often represented as a Directed Acyclic Graph of independent and dependent sub-tasks). Because real environments fail constantly, the outer harness acts as a bounded cyclic state machine: when a tool returns unexpected data, a schema mismatch, or a transient HTTP 503 error, for instance, the harness feeds that structured error back into the loop so the agent can revise the plan dynamically rather than hallucinating a workaround. Google recently published something to address that dynamic re-planning scenario as an open-source project called [Harness2](https://github.com/google/harness2). It is worth the read!

- **Lifecycle Hooks and Execution Control:** Production runtimes expose deterministic hooks before and after every model call and tool invocation. That is where you enforce telemetry logging, schema validation, output truncation, and security policy checks without relying on the LLM to "remember" your rules.

- **Asynchronous State Checkpointing:** Real business tasks do not finish in 1 or 2 seconds. Sometimes an agent is analyzing hundreds of financial documents; sometimes it pauses for two days waiting for a manager to click "Approve." A proper harness persists execution state asynchronously into durable storage. If a container restarts, a network drops, or a user closes their browser tab, the task survives and can resume from its last committed checkpoint (paired, as we will see shortly, with idempotent tools so replays never double-execute a write).

- **Context Compaction:** As an agent iterates across dozens of tool calls, its active context balloons with verbose logs, raw JSON payloads, and intermediate dead ends. Left unchecked, the agent suffers from context degradation (where reasoning precision drops sharply as the window fills up) while your token bill grows dramatically. Mature harnesses implement automated **context compaction**, selectively summarizing or pruning stale intermediate traces past defined thresholds while keeping structured IDs, active goals, and core operating constraints intact.

### 2. Multi-Layer Memory

I have repeated this line across almost every article I have written over the past three years, and it applies even more strongly here: **there is no effective AI without a serious data and memory strategy.**

Most beginner builders treat "memory" as a single flat array of past chat messages stuffed into every API request. That works for a ten-turn customer FAQ. What happens when an enterprise agent operates across weeks, teams, and hundreds of documents? That flat array collapses pretty fast.

In a real-life architecture, memory usually has to be partitioned into three distinct layers, each solving a different engineering problem. Figure 3 breaks down how active turns, asynchronous memory consolidation, and grounded enterprise retrieval interact inside that stack.

![Inside the Multi-Layer Memory Stack](../assets/img/agent-memory-internals.jpg)

**Figure 3.** The Multi-Layer Memory Stack: separating active working memory and prefix caches from cross-session semantic memory stores and live enterprise sources of truth.

Let’s look at the exact responsibility of each layer, and where teams commonly draw the wrong boundary:

- **Short-Term Working Memory (Active Sessions):** Every active workflow gets a traceable, immutable session record linked directly to your CRM tickets, ERP orders, or audit cases. It tracks the chronological sequence of user intent, reasoning traces, tool invocations, and intermediate artifacts for the task currently in flight.

- **Long-Term Memory Store (Episodic and Semantic Profiles):** Instead of dragging raw, noisy transcripts from last Tuesday into today’s prompt, a dedicated memory service distills structured cross-session context asynchronously: user formatting preferences, recurring operational quirks (like District 14's non-standard date exports), and verified procedural heuristics, retrieving only relevant slices on demand. 

- **Unified Enterprise Knowledge Layer (System of Record and RAG):** Your structured databases, policy registries, data warehouses, and governed domain catalogs (the exact kind of unified data foundation I discussed in [The Agentic Education](/agentic-education/)) remain the single source of truth. Legal waivers, effective dates, enrollment ledgers, and compliance rules are queried live from governed systems, never reconstructed from fuzzy agent recall.

Separating working state, episodic recall, and authoritative enterprise truth keeps your context from turning into a digital junk drawer and keeps everyone happy.

### 3. The Execution Sandbox

Here is where the gap between a "chatbot" and a genuine business agent becomes evident.

For instance, if you want an agent to reconcile messy district spreadsheets, test a generated SQL migration, parse corrupted PDFs, generate formatted executive reports, or even navigate a legacy web portal that has no API, the agent cannot just generate text. **It has to execute code and manipulate files.**

Now let's be realistic. Letting an autonomous, probabilistic model generate arbitrary Python or bash scripts and run them directly on your application server is an invitation for disaster. :)

Robust agent architectures solve this with an **Isolated Execution Sandbox**. Figure 4 illustrates how control-plane orchestration stays cleanly separated from untrusted code and UI execution across a hardened isolation boundary.

![Inside the Isolated Execution Sandbox](../assets/img/agent-sandbox-internals.jpg)

**Figure 4.** Inside the Isolated Execution Sandbox: isolating code runtimes, temporary filesystems, and browser engines inside hardened microVMs with strict egress controls, multi-day state TTLs, and managed vs. private VPC deployment options.

Here are the three architectural pillars that make sandboxing work at enterprise scale:

- **Hardened MicroVM Isolation:** Every execution environment runs inside an ephemeral, strongly isolated micro Linux sandbox (typically backed by lightweight microVMs or hardened kernel boundaries) with strict CPU, memory, filesystem, and network-egress limits. The agent can write code, install approved packages, run tests, inspect compiler errors, and self-correct inside the box without threatening host infrastructure or neighboring tenants.

- **Stateful Multi-Day Workspaces:** Not every business task finishes in a single stateless function call. In long-horizon enterprise workflows (like multi-day data audits, iterative software engineering, or complex financial modeling), sandboxes often need to hibernate and preserve intermediate files across multi-day persistence windows so the agent can pause, wait for human input, and pick up without rebuilding the workspace from scratch.

- **Managed vs. Self-Hosted Private VPC Sandboxes:** For standard workloads, fully managed cloud sandboxes eliminate heavy infrastructure ops. For regulated environments like Public Sector, Education, Finance, or Healthcare that need private-network reachability to internal libraries or strict compute boundaries, the architecture decouples **planning** from **execution**, routing code execution into a **self-hosted sandbox inside the customer’s own private VPC**.

### 4. The Governed Tool and MCP Gateway

Tools are how an agent touches the outside world: querying a database, opening a Jira ticket, sending an email, or triggering a cloud workflow. Without structure, tool integration turns into unmaintainable spaghetti and a serious security blind spot.

In a mature architecture, tools are never ad-hoc scripts scattered across individual agents. They sit behind a governed gateway and registry that classify risk before anything touches a production database. Figure 5 walks through the internal flow from tool request to sanitized enterprise response.

![Inside the Governed Tool and MCP Gateway](../assets/img/agent-tool-gateway-internals.jpg)

**Figure 5.** Inside the Governed Tool and MCP Gateway

This design rests on two opinionated patterns:

- **Standardized Connectivity via Model Context Protocol (MCP):** Instead of writing bespoke code for every single SaaS application and internal API, standardized tool gateways allow agents to discover schemas, invoke external capabilities, and receive typed responses uniformly.

- **A Centralized, Pinned Tool and Skill Registry:** Acting as a single source of truth, the registry defines *which* tools, MCP servers, and reusable playbooks (similar to the Agent Skills I explored in [my article on Open Innovation](/new-path-open-innovation-public-sector-education/)) are vetted and approved for production. Crucially, the gateway separates **read-only discovery tools** (lower risk, autonomous) from **state-mutating or external-facing tools** (high risk, policy-gated), and pins cryptographic version digests of tool schemas so an external server cannot silently rewrite a tool description after passing security review.

### 5. Identity, Guardrails and The Control Plane

Wrapping the runtime is the layer that separates a fun engineering demo from something a Chief Information Security Officer (CISO) will actually let near corporate data. As Figure 6 shows, enterprise agent security is never a single silver bullet; it is a defense-in-depth pipeline running across every step of execution.

![Inside the Identity, Guardrails and Control Plane](../assets/img/agent-control-plane-internals.jpg)

**Figure 6.** Inside the Identity, Guardrails and Control Plane

Each defensive layer plays a specific, non-negotiable role:

- **Cryptographic Agent Identity and Scoped IAM:** Never run an agent under a shared "super-admin" service account or blindly inherit a human executive’s full permissions. Every production agent gets its own verifiable machine identity with tightly scoped, least-privilege, short-lived OAuth/IAM credentials. If an audit agent only needs read access to the 2026 Grant Ledger, it should be structurally incapable of touching HR payroll tables.

- **Dynamic Input and Output Screening:** Dedicated security middleware inspects incoming prompts, retrieved documents, and tool outputs *before* they enter the reasoning context (flagging indirect prompt injection and sensitive PII leakage), and validates outgoing actions against deterministic policy-as-code rules before they hit production systems.

- **Budget Caps and Loop Circuit Breakers:** Because agents operate in probabilistic loops, a confused agent can burn through fifty self-correction cycles in two minutes if an external API starts returning malformed errors. Hard circuit breakers cap maximum turns, wall-clock duration, and dollar/token spend per task automatically.

- **Human-in-the-Loop (HITL) Approval Gates:** Any irreversible or high-impact action (disbursing funds, deleting records, sending official citizen communications, merging production code) pauses the harness cleanly, surfaces the exact proposed diff and underlying source records to an authorized human, and resumes only upon explicit sign-off.

### 6. The Extensibility and Plugin Layer

Now, here is a question architects rarely ask during the initial pilot, even though it decides whether their platform survives year two: **moving forward, how do other systems and teams plug into this agent without rewriting it?**

Think about what happens six months after your first production agent goes live. For instance, finance wants to plug in an ERP invoice validator. Legal wants to inject a mandatory compliance-logging module across every agent in the company. A partner SaaS vendor wants their platform to integrate cleanly, and another department has already built its own specialized HR agent on a completely different stack.

If supporting each of those integrations means opening your core agent codebase, writing twenty new tool definitions into the main system prompt, and redeploying the entire runtime, you have not built an extensible platform. You have built a glorified, distributed brand-new monolith (and believe me, we spent the last fifteen years trying to escape monoliths, right?).

To let external systems, internal platform teams, and third-party vendors plug into your agent smoothly, the architecture needs a dedicated **Extensibility and Plugin Layer**. Figure 7 zooms inside how these modular extension points work together.

![Inside the Extensibility and Plugin Layer](../assets/img/agent-extensibility-internals.jpg)

**Figure 7.** Inside the Extensibility and Plugin Layer

In practice, production extensibility usually relies on three distinct mechanisms:

- **Lifecycle Interceptor Plugins (Orchestrator Middleware):** Instead of copy-pasting logging, caching, FinOps metering, or security checks into every single agent, mature runtimes expose a structured middleware plugin interface registered globally at the application-container level. Plugins intercept standardized lifecycle checkpoints (before and after agent execution, model calls, tool calls, and error events). Want to roll out organization-wide telemetry or a new compliance rule? You register one versioned plugin centrally, and every agent inherits it immediately without changing business logic.

- **Packaged Extension Bundles:** Rather than handing teams loose scripts and twenty-page prompts, a **plugin** packages three primitives into a single versioned unit: **procedural Skills** (domain playbooks describing *how* to run a repeatable workflow), **pinned MCP connectors** (what live APIs or databases it can reach), and **deterministic policy hooks**. To prevent thirty installed plugins from suffocating your context window, the runtime uses **progressive disclosure** and **deferred tool loading**: each capability indexes only a tiny metadata footprint upfront, loading full instructions lazily *only* when a task actually triggers it.

- **Vertical Integration vs. Horizontal Federation:** Not every external system wants to hand your agent direct API keys to its internal database. **Vertical integration** via MCP connects one agent down into external SaaS platforms, ERPs, and databases over JSON-RPC and scoped OAuth 2.1. **Horizontal federation** via the open **Agent-to-Agent (A2A)** protocol lets separate enterprise systems collaborate as sovereign peer agents: each system publishes a cryptographically signed, machine-readable **Agent Card** (standardized at `/.well-known/agent-card.json`) advertising its capabilities and auth requirements, letting your orchestrator discover and delegate tasks across departmental or vendor boundaries using audience-bound, short-lived tokens without ever touching the peer's internal code.

## Wrapping Up: Agents Are Distributed Systems, Not Smarter Prompts

The hype cycle around AI agents is loud right now, and it is easy to get swept up in dazzling five-minute demos. But once the applause fades and you have to run an autonomous system inside a real business (with real budgets, real latency SLAs, real regulatory frameworks, and real people counting on the outcome), the truth becomes crystal clear.

Building a real agent has very little to do with writing a clever paragraph of English. It is an exercise in **disciplined distributed-systems engineering**: pairing probabilistic reasoning with deterministic harnesses, clean boundaries between soft memory and authoritative truth, isolated sandboxes, defense-in-depth security, modular extensibility, and honest unit economics.

Get those fundamentals right (and adopt them at the pace your actual workload justifies), and you stop building brittle demos that join Gartner’s 40% cancellation statistic. You start shipping autonomous systems that earn their keep, scale sustainably, and let your human teams focus on the judgment, creativity, and empathy that only humans can bring.

## What's next?

The next series of posts will be about building a sample agent from scratch following the principlaes discussed in this article. The invitatiom to stay tuned and follow the blog closely is there :-)

See you soon!