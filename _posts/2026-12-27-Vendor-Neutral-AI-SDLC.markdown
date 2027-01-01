---
layout: post
title: "Fast Agents, Slow Process: A Vendor-Neutral AI SDLC"
date: 2026-12-27 12:20:26 -0800
categories: [Technology]
tags: [cost optimization, revenue growth]
description: "Build an AI SDLC around specs, agents and automated gates. Compare GitHub Speckit, BMAD and GSD, and see which fits your coding agent and team."
toc: true
comments: true
canonical_url: https://clptr.com/vendor-neutral-ai-sdlc
image:
  path: https://ketanhm.github.io/images/fast-agents-slow-process-hero.jpg
  alt: "Fast Agents, Slow Process: A Vendor-Neutral AI SDLC"
---

In many teams, [agents](https://clptr.com/ai-agents-or-automation) can now produce code faster than the surrounding process can plan, review and ship it. The coding step got quicker. The approval gates, handoffs and review queues around it often did not. An AI SDLC fixes that mismatch by changing the process, not by buying a better autocomplete.

This post covers what an AI SDLC is, five pillars of the approach, and how four popular approaches fit into it: **Spec-Driven Development (SDD)**, **GitHub Speckit**, **BMAD** and **GSD**. It includes a recommendation by coding agent and team profile. Nothing here depends on a single vendor.

## The trap: vibe coding by eyeballing

The fastest way to use a coding agent is also the most tempting: describe what you want in chat, skim the output, run it, and if it looks right, ship it. This is "vibe coding by eyeballing." For a prototype, a throwaway script or a weekend experiment it is fine. As a way to build and run business software it has predictable costs:

- **No durable record of intent.** The requirement exists only in a chat history. Months later nobody can say why the system behaves as it does, or whether a behavior is a decision or an accident.
- **"Looks right" is not "is right."** Eyeballing catches obvious breakage. It misses edge cases, wrong assumptions, silent changes to existing behavior, and code that passes the happy path only.
- **Review doesn't scale.** A person can skim a few dozen lines. They cannot meaningfully review the volume an agent produces, so review quietly degrades into approval.
- **Inconsistent results.** Each session starts from scratch with different context and different prompts. Two developers, or the same developer on two days, get different architectures, naming and error handling.
- **Security and compliance gaps.** Nothing forces secrets handling, input validation, licensing checks or data-handling rules to be applied. They appear only if someone remembers to ask.
- **Hidden technical debt.** Duplicated logic, unused code, inconsistent patterns and thin tests can pile up quickly, because producing code costs almost nothing and nobody is forced to tidy it.
- **Context drift.** In long sessions, agent output quality can degrade as the context fills, and earlier decisions get forgotten or contradicted without anyone noticing.
- **Unclear accountability.** When something fails in production, there is no trail of who asked for what, what was generated, and who approved it.
- **Bus-factor risk.** Knowledge lives in one person's prompts, not in the repository.

The pattern is the same each time: speed is gained at the point of creation and paid back, with interest, in review, incidents and maintenance.

## Where the old SDLC slows agents down

The familiar stages (Plan, Design, Build, Test, Deploy, Maintain) still make sense. What has aged is the pacing. Estimates, sign-offs and handoffs were spaced around builds that took weeks, which left time to catch up along the way. Shorten the build to hours or days and that slack disappears, whichever agent or model you use.

The pressure shows up in three places:

- **Queues form on either side of the build.** Requirements sit waiting for clarification, and finished changes sit waiting for a tester or a release window. Every faster build adds to the pile.
- **Reviewers run out of attention.** Close reading works when a colleague submits a few hundred lines a day. With several agents opening pull requests at once, people need to spend their time on the changes that could do the most damage.
- **The calendar decides what ships.** If an exception needs sign-off from a committee, its next meeting sets the release date, however early the code was ready.

Picture a payments team that goes from five pull requests a week to thirty, with the same testers and the same compliance staff. Either changes wait longer or checks get thinner, and a regulated business can live with neither.

The pattern isn't specific to one tool. Google's [DORA research](https://dora.dev/insights/balancing-ai-tensions/) links higher AI adoption with more delivery throughput but also more instability, and Anthropic's [AI-Native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) describes the same shift of pressure to the steps around the build. The fix is in the process, not in the choice of vendor.

## What an AI SDLC is

An AI SDLC keeps the old control objectives (accountability, traceability, quality) and enforces them differently. The line becomes a loop. Machine-readable specs replace linear human handoffs. Automated evaluation gates replace manual stage gates. Agent autonomy is bounded and observable.

![From a line to a loop: the SDLC before and after agents. Top: the traditional SDLC runs Plan, Design, Build, Test, Deploy and Maintain in a line, with Build the longest stage and feedback returning only as a new release cycle. Bottom: in the AI SDLC the same six stages form a loop around version control. Humans approve after Plan, Design and Build, automated gates check Test and Deploy, and production findings become a new intent file.](https://ketanhm.github.io/images/ai_sdlc_line_to_loop.svg){: w="1224" h="880" }

*Figure 1. The traditional SDLC (top) runs every stage at human speed, and feedback returns as a new release cycle. In the AI SDLC (bottom) build gets much faster, gates are automated where they can be, humans approve at defined checkpoints, and production findings loop back into a new intent file. Illustrative: real gains vary by team and are not guaranteed.*

### Five pillars

- **Spec-driven execution.** Requirements and design live in versioned, machine-actionable files, so agents work from shared constraints instead of guessing.
- **Agentic orchestration.** Scoped agents plan, implement, draft PRs and triage. Context is routed through open protocols such as MCP.
- **Continuous verification.** Tests, static analysis, security scans and deterministic pipeline checks act as stage gates. Evals measure whether the agent setup itself is reliable; tests verify the software.
- **Policy-enforced governance.** Permissions, hooks, approval gates and audit trails keep human sign-off focused on critical or regulated changes.
- **Closed-loop operations.** Production telemetry and incidents feed back into specs and regression suites.

### The committed artifact

The thread running through all five pillars is the **committed artifact**. Each stage ends by writing something to version control, and the next stage starts by reading it:

- **Plan** commits intent.md (problem, outcome, constraints, open questions). The next stage starts when the product owner accepts it.
- **Design** commits spec.md (requirements and design, with flagged concerns). The next stage starts when a human approves the spec.
- **Build** commits the plan, diff and tests. The next stage starts with the merged PR.
- **Test and Deploy** commit eval results and review findings. The next stage starts when the gates pass.
- **Maintain** commits an incident record, which becomes the next intent.md. The trigger is a breached control band.

The chain of commits is also the audit trail: who asked for what, what the agent produced, and who approved it. Humans stay accountable for every decision that needs judgment. What changes is where their attention goes. It moves from writing and re-reading to reviewing at gates.

## Four reference points: SDD, GitHub Speckit, BMAD and GSD

These are not competitors in the usual sense. They sit at different layers.

### 1. Spec-Driven Development (SDD): the practice

SDD is the underlying idea: the specification is the primary artifact, and code is derived from it. You write down intent, constraints and acceptance criteria first, then let agents plan and implement against that. SDD is a method, not a product, and the three tools below are different ways of operationalizing it.

Practitioners describe different depths: *spec-first* (write the spec before the code, then move on), *spec-anchored* (keep the spec maintained alongside the code) and *spec-as-source* (the spec is the only thing humans edit). Most teams today are realistically spec-anchored, and spec-as-source remains aspirational because model output is not deterministic.

### 2. GitHub Speckit: SDD as a toolkit

[GitHub Speckit](https://github.com/github/spec-kit) is an open-source toolkit for SDD. A specify CLI initializes a project and you choose your coding agent at that point. The workflow runs in stages:

- **Constitution:** a file of governing project principles that every later step must respect.
- **Specify:** capture what and why.
- **Plan:** capture the technical approach.
- **Tasks:** break the plan into implementable units.
- **Implement:** execute the tasks, then check the result against the spec, plan and tasks.

Most agents expose these as /speckit.&lt;name> slash commands, while a few use skill-style invocations. It is maintained by GitHub but is agent-agnostic, supporting a wide and growing list of agents including Claude Code, GitHub Copilot, Gemini CLI, Cursor and Codex CLI. Command names and the supported list change between releases, so check the current docs. See the [GitHub announcement](https://github.blog/ai-ml/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/) and the [GitHub Speckit site](https://github.github.com/spec-kit/).

**Best for:** teams that want a structured, auditable spec, plan and tasks chain and may use more than one agent.

### 3. BMAD: a simulated agile team

[BMAD (Breakthrough Method of Agile AI-driven Development)](https://github.com/bmad-code-org/BMAD-METHOD) models the whole delivery team. It provides specialist agent personas (for example product manager, architect, developer, UX designer and scrum master) and guided workflows that run from analysis through planning and architecture to implementation. It is modular, with an option to build custom agents and workflows, and it targets agentic IDEs and CLIs such as Claude Code, Cursor, Windsurf and VS Code. Module and workflow counts vary by version, so check the repository for current numbers.

**Best for:** greenfield products and teams that want the full planning front end (PRD, architecture, stories) produced and reviewed, with roles that mirror how they already work.

### 4. GSD (Get Shit Done): context engineering for reliability

[GSD](https://github.com/gsd-build/get-shit-done) is a meta-prompting and spec-driven system aimed at one failure mode: output quality decaying as the agent's context window fills. It breaks work into small, well-specified phases so each runs with fresh, focused context. It began as a Claude Code tool and its installer now targets many runtimes, including Codex, Copilot, Cursor, Windsurf and Gemini CLI.

**Best for:** solo developers and small teams who want fast, lightweight structure with little ceremony, especially on long-running builds.

### How they map to the lifecycle

| Stage | SDD the practice | GitHub Speckit the toolkit | BMAD the agile team | GSD context engineering |
| --- | --- | --- | --- | --- |
| Plan | Intent and constraints | Constitution and specify | Analyst and PM personas, PRD | Project brief and phases |
| Design | Spec and design | Plan | Architect persona, architecture doc | Phase plans |
| Build | Agent implements from the spec | Tasks and implement | Scrum master stories, developer persona | Fresh-context execution per phase |
| Test | Acceptance criteria as checks | Verify against spec | QA and review workflows | Per-phase verification |
| Governance | Your choice | Constitution | Role handoffs | Light |

None of the four is built to cover **deploy-time governance and closed-loop operations** on its own. That is where the CI/CD gates, eval suites, hooks and incident-to-intent loop come in, and you provide them regardless of which framework you choose.

## Making it vendor-neutral

Every major agent has a version of the same primitives. Name them by function and your process survives a change of vendor.

- **Standing project instructions:** one AGENTS.md at the repo root. This is an emerging cross-agent convention that many agents read, though some still use their own filename, so symlink or reference it.
- **Reusable team know-how:** skills or prompt files, one folder per capability, versioned in the repo.
- **Intent and specs:** Markdown artifacts (intent/, specs/), versioned in the repo.
- **Tool and data access:** MCP servers, set in the agent config.
- **Hard guardrails:** permissions, agent hooks **and** CI checks. CI is the portable one.
- **Evaluation:** test suites plus evals that run in CI, in the pipeline.

One principle matters most: **enforce what must never be violated outside the model.** Agent hooks are useful guardrails, but they differ per agent. Builds, security scans and approval rules in CI behave the same whichever agent opened the PR.

### Secure the agent itself

Agents are a new kind of actor in your pipeline, so apply the same least-privilege thinking you apply to people and service accounts:

- **Scope access.** Give agents the minimum repository, credential and environment access they need, run them in sandboxes or ephemeral environments, and never hand them production secrets.
- **Treat inputs as untrusted.** Issue text, web pages, documents and tool output can carry prompt injection. Require human confirmation before an agent takes side-effecting actions on the strength of such content.
- **Scan what agents add.** Run secret scanning, dependency and licence checks, and static analysis on every change. Agents can suggest packages that do not exist or are malicious, so use allowlists or a vetted registry.
- **Control data flow.** Know what code and data leave your boundary for each model provider, and what the provider's retention and training terms are.
- **Log agent actions.** Keep an audit record of what each agent read, ran and changed.

## Which framework for which agent or team

All three toolkits support multiple agents, so choose by team shape and need, not by agent. These recommendations are our judgment from how the tools are designed, not the result of head-to-head benchmarks. Agent support changes quickly, so verify against current docs, and pilot before standardizing.

| Your situation | Start with | Why |
| --- | --- | --- |
| Multi-vendor or agent-agnostic, regulated or audit-heavy | GitHub Speckit plus CI gates | Constitution, spec, plan and tasks create a clear audit trail, and the artifacts stay with you if you change agents. |
| GitHub Copilot as the primary agent | GitHub Speckit | Maintained by GitHub, supports Copilot, and fits a PR-centred workflow. |
| Claude Code, Codex CLI or Gemini CLI (terminal agents) | GSD for speed, GitHub Speckit for governance | GSD keeps long sessions sharp. GitHub Speckit adds the spec chain. |
| Cursor, Windsurf or VS Code agent mode | BMAD or GitHub Speckit | BMAD's personas map well to IDE agent modes. |
| Greenfield product, full discovery needed | BMAD | Covers PRD, architecture and stories before any code. |
| Solo developer or small startup | GSD | Minimal ceremony and fast to start. |
| Large enterprise with mixed tooling | SDD as the policy, GitHub Speckit as the baseline, BMAD for new products | Standardize on the artifact chain, not the tool. |

They also combine well. A common pattern is BMAD-style planning to produce the spec, GitHub Speckit's constitution, plan and tasks to structure it, and GSD-style fresh-context execution to build it.

## Why enterprises, regulated companies and long-lived systems need this

Rejecting both extremes matters here. Banning agents wastes their value, and eyeballing their output is unsafe. An AI SDLC is the middle path, and three audiences have the strongest reasons to adopt it.

### Enterprise software development

- **Many teams, many agents.** Without shared specs, instructions files and standards in the repo, every team invents its own approach. An AI SDLC gives a common artifact chain, whichever agent each team prefers.
- **Predictable throughput.** Gates and evals keep the review queue from becoming the new bottleneck as code volume rises.
- **Controlled autonomy.** Permissions, [scoped agents](https://clptr.com/data-engineering-bi-ml-and-ai) and approval gates define what an agent may do alone and what needs a human. That lets autonomy expand safely instead of being granted or denied wholesale.

### Regulated companies

Finance, healthcare, insurance, the public sector and similar industries must show not just that software works, but how it came to be and who approved it. That is hard to evidence with an unrecorded chat.

- **Traceability.** The chain of intent, spec, plan, diff, tests and review findings links every change to a requirement and an approver. The git history becomes the audit trail.
- **Segregation of duties.** An agent can author a change, but it must not approve or deploy its own work. A named human approves every merge, with review depth scaled to risk and the decision recorded. This is how most change-management regimes already work.
- **Policy as code.** Security, privacy and compliance rules are encoded as constraints the agent reads and as pipeline checks it cannot bypass, rather than as a checklist someone may forget.
- **Alignment with control frameworks.** Documented change management, human oversight and monitoring make it easier to evidence controls under frameworks such as SOC 2 and ISO 27001, and AI governance practices such as ISO 42001. Privacy rules such as GDPR apply to the data your agents and model providers touch. Note that the EU AI Act regulates AI systems you build or deploy, not coding-assistant use as such. Confirm the specific obligations with your compliance team.

### Maintainability

Most of a system's cost arrives after the first release. Agents make the first release cheap, which makes maintainability the part you must protect deliberately.

- **Specs explain the why.** A future engineer or agent can read the intent and spec to learn what the code is supposed to do, not just what it happens to do.
- **Consistency by construction.** Conventions in the repo's instructions file keep generated code uniform, so the codebase reads like one team wrote it.
- **Tests as a safety net.** Continuous verification lets you refactor and upgrade with confidence, and lets agents do so too.
- **Change from a known baseline.** When the spec is maintained, you can change the spec and have an agent adjust the code, instead of patching code nobody understands.
- **Knowledge stays with the team.** Skills, specs and instructions are versioned assets, not one developer's private prompts.

### Side by side: vibe coding by eyeballing vs an AI SDLC

| What to compare | Vibe coding by eyeballing | AI SDLC |
| --- | --- | --- |
| Source of truth | Chat history | Versioned intent and specs |
| Quality check | "Looks right" | Tests, evals and CI gates |
| Review | Skim and approve | Automated checks first, then human approval scaled to risk |
| Compliance | Hope and memory | Policy encoded and enforced |
| Audit trail | None | Commits link request, output and approver |
| Consistency | Varies by session | Shared standards in the repo |
| Long-term cost | Debt grows quietly | Debt is visible and managed |
| Best fit | Prototypes and experiments | Production, enterprise and regulated systems |

Vibe coding still has a place: exploring ideas and building throwaway tools. The AI SDLC is how you take what works from that exploration and make it safe to run, audit and maintain.

## Limits and trade-offs

An AI SDLC is not free, and it can be overdone:

- **Process overhead.** Writing intent, spec and plan for a one-line fix is waste. Tier by risk: small, low-risk changes take a light path, and heavy specs are for features, regulated areas and risky changes.
- **Waterfall by another name.** Long specs written up front can repeat old mistakes. Keep specs short, iterate them, and let working software correct them.
- **Spec drift.** A spec nobody updates is worse than none. Treat spec changes as part of the pull request.
- **False confidence.** Green tests written by the same agent that wrote the code prove less than they seem. Review test quality, and use independent checks for critical paths.
- **Non-determinism.** The same spec can yield different code on different runs or models. Rely on tests, not on regeneration.
- **Human skills.** Reviewers need training and time to review agent output well. If review capacity is not addressed, the bottleneck simply moves.

## Rolling it out without creating debt

1. **Baseline first.** Measure before changing anything: the [DORA metrics](/posts/Tempo-Stability/) (deployment frequency, lead time for changes, change failure rate and time to restore), plus PR volume, defect escape rate and review wait time.
2. **Target one bottleneck.** Pilot on one repo or one stage (test generation, scoped bug fixes or PR triage) instead of rewriting every team's process.
3. **Encode standards in the repo.** Put lint rules, security boundaries and architecture conventions where agents read them automatically.
4. **Right-size, then run it by hand, then automate.** Decide which changes need a full spec and which do not. Prompt each stage manually first. Then let each accepted artifact trigger the next gate, so humans concentrate on reviewing what the agent flagged.
5. **Keep deterministic gates non-negotiable.** Agents propose. Pipelines and humans approve.
6. **Close the loop.** Feed incidents and metrics back into new intent files and regression tests.

Useful extra measures: time from first conversation to an accepted intent file, the share of specs accepted versus closed, rework and revert rates on agent-authored changes, repeated agent mistakes that your instructions file should have caught, and review wait time. Watch quality as well as speed: faster delivery with a rising change failure rate is not a win.

## The takeaway

The framework you choose matters less than the discipline underneath it: write intent down, commit every stage's artifact, verify continuously, and enforce policy where the model can't bypass it. Pick the toolkit that fits your team and your agents, and keep the artifacts portable so you can change either later.

### Sources and further reading

- [The AI-Native SDLC Playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) by Louis Claxton, Anthropic (a model vendor)
- [GitHub Speckit](https://github.com/github/spec-kit) and its [announcement post](https://github.blog/ai-ml/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)
- [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD)
- [GSD: Get Shit Done](https://github.com/gsd-build/get-shit-done)
