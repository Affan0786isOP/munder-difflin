# Pro Feature Gap Audit

**Audit date:** 2026-12-02  
**Fork:** `Affan0786isOP/munder-difflin`  
**Upstream:** `HarnessMD/munder-difflin`  
**Free source snapshot:** Classic v0.6.0 (`main` at the time of the fork)  
**Scope:** Identify Pro workspace capabilities and the actual gaps versus the open-source Classic app. This is an inventory only; no Pro feature implementation is included in this change.

## Executive finding

**Pro is not simply a set of features locked behind a paywall.** The current official pricing page says the Free plan can use Pro for up to **200 million work tokens per month**. The paid Pro plan removes that monthly token cap. Free also retains unlimited local agents in the Classic office. Prices and allowances are time-sensitive and are recorded here as observed on the audit date.

There are therefore two different comparisons:

1. **Free plan vs paid Pro plan:** principally a monthly work-token allowance versus no token cap, plus the Pro licence entitlement.
2. **Classic workspace vs Pro workspace:** Pro provides a substantially different, screen-based workspace and more polished/centralised workflows. Some underlying capabilities already exist in Classic, so they should be treated as Pro UX or workflow enhancements—not missing core functionality.

Do not assume every bullet in Pro marketing is wholly absent from Free. The app uses the same download and can switch between Classic and Pro; the Free plan's Pro allowance makes the Pro workspace available within that allowance.

## 1. Paid-plan entitlement differences

| Capability / entitlement | Free | Pro | Actual gap |
|---|---|---|---|
| Pro workspace access | Available within the monthly Free allowance | Included without the Free monthly cap | The paid entitlement removes the allowance limit; it does not unlock every Pro screen from zero |
| Monthly work-token allowance | Up to 200 million tokens/month for Pro usage, as advertised on the current pricing page | No monthly token cap | **Primary plan-level difference** |
| Local Classic agents | Unlimited | Pro includes the Pro workspace; Classic remains available | No Classic agent-count advantage is advertised for Pro |
| Top-up | Current pricing page advertises a one-time $19 top-up when Free needs more that month | Not needed for the stated monthly cap | Optional Free overage path |
| Device activation | Not presented as a paid licence entitlement | One machine at a time | Pro licence is tied to one active machine at a time |
| Price observed on 2026-12-02 | $0 forever | Launch price $39/month or $350/year; page shows list prices of $49/month or $490/year | Prices can change; verify live pricing before purchase |

## 2. Pro workspace features and Classic comparison

Status key:

- **Pro workspace addition:** the official Pro page describes a Pro screen or workflow not presented as a Classic screen.
- **Enhanced / overlap:** Classic already has the underlying capability; Pro adds a more complete workspace, controls, presentation or management workflow.
- **Not a Pro-only capability:** Classic already documents the capability. Do not rebuild it as though it were missing.
- **Pro-specific:** no equivalent feature is documented in the current Classic README/changelog.

### 2.1 Pro workspace, navigation and orchestrator

| Pro capability | What Pro provides | Classic comparison | Status |
|---|---|---|---|
| Dedicated Pro workspace | Professional workspace with a sidebar and separate full-screen work areas; switch between Classic and Pro from the title bar | Classic uses the pixel-art office/floor and its panels/command centre | Pro workspace addition |
| Pro sidebar | Navigation for Home/orchestrator, Tasks, Inbox, Automations, Memory, Capabilities, Integrations, Stapler, Agents, Temps and Team surfaces as documented by the Pro site and launch notes | Classic groups equivalent or overlapping functions into its floor, command-centre panels and Settings | Pro workspace addition |
| Dedicated orchestrator screen | Full screen with six areas: orchestrator terminal, messages, routing log, budget/breaker, board and configuration | Classic has Michael as orchestrator and a Command Center, but not the same dedicated Pro screen layout | Enhanced / overlap |
| Orchestrator routing log | Inspect which agent received which piece of work and the orchestration decisions | Classic routes work through Michael and the local hive; README documents the routing/orchestrator model, but not this Pro routing-log screen | Pro workspace addition |
| Office-wide spend cap | Configure a dollar cap for the office | Classic already has token budgets, a cost ledger and circuit breaker; the Pro page describes a dedicated spend-cap workflow | Enhanced / overlap |
| Default and per-agent token caps | Set a default cap for agents and override it for an individual agent | Classic already documents per-agent token caps and live spend monitoring | Not a Pro-only capability |
| Circuit breaker controls | See breaker state and stop runaway loops from the orchestrator screen | Classic already has a circuit breaker for loops, error storms and runaway spend | Enhanced / overlap |
| Pause deliveries | One action holds every agent's delivery queue so the floor pauses and waits | Classic has agent control and stop/steer mechanisms; this specific office-wide delivery hold is documented on the Pro page | Pro-specific workflow |
| Pro keyboard shortcuts | Sidebar, Settings, agent details and IDE shortcuts (`⌘\\`, `⌘,`, `⌘.`, `⌘I`) | Not listed as a Pro-equivalent shortcut set in the Classic README | Pro workspace addition |

### 2.2 Agent cards and agent rooms

| Pro capability | What Pro provides | Classic comparison | Status |
|---|---|---|---|
| Rich agent cards | A card per agent showing status, ticket, latest update in the agent's own words, context and spend | Classic has live agent/floor cards, status, context and usage indicators | Enhanced / overlap |
| Expanded status vocabulary | Working, Thinking, Needs you, Waiting, Compacting, Looping and Idle | Classic already models live states, including compacting/looping/needs-input states | Enhanced / overlap |
| Dedicated agent room | Conversation and live terminal side by side for one agent | Classic has each agent's terminal/sidebar and threaded messages; Pro combines them in a dedicated room | Enhanced / overlap |
| Queue messages | Queue a message until the agent is free; reorder, edit or send immediately | Classic has message queues and agent mailboxes | Enhanced / overlap |
| Steer next turn | Send a steering instruction for the agent's next turn | Classic already documents mid-run steering | Not a Pro-only capability |
| Pause tools | Pause tool use from the agent room | Classic has human-in-the-loop, stop and circuit-breaker controls; this room-level control is a Pro UX addition | Enhanced / overlap |
| Stop after this step | Ask the agent to stop after its current step | Classic supports graceful stop, but the room-level control is Pro UI | Enhanced / overlap |
| One-to-one hold | Hold an agent so the orchestrator does not send it work while you talk to it | Classic changelog already records a 1:1 hold; Pro exposes it directly in the agent room | Not a Pro-only capability |
| Attach files and screenshots | Drop files/screenshots into the agent room | Classic supports local files and agent folders; this direct room workflow is Pro UI | Enhanced / overlap |
| Speak to an agent | Hold the modifier key and speak in the room | Classic removed its previous Freeflow dictation; Stapler is the Pro capture path | Pro-specific workflow |
| Change engine/model/role/token cap in-room | Change an agent's engine, model, role or cap without leaving its room | Classic can configure agents through Add Agent/Settings; Pro brings it into the room | Enhanced / overlap |
| Create ticket from idle card | Create a ticket and tell the agent in one action | Classic has tasks and agent assignment, but this single-action Pro workflow is not documented in the README | Pro workspace addition |

### 2.3 Tasks

| Pro capability | What Pro provides | Classic comparison | Status |
|---|---|---|---|
| Dedicated Tasks screen | A workspace screen for all work cards | Classic already has a task Kanban / Command Center | Enhanced / overlap |
| Board, list and card views | Switch among board, list and card layouts; remember the selected view | Classic documents a Kanban board, not these equivalent Pro view modes | Pro workspace addition |
| Self-updating task ownership and columns | Agents move their cards as work progresses; completed cards leave the active board | Classic already uses a shared task board and agent-owned work | Enhanced / overlap |
| Staged human edits | Drag a card or move it with arrow keys; edits are staged, then one Send passes all changes to the orchestrator | Classic supports task assignment and board edits; this staged batch-to-orchestrator interaction is Pro-specific | Pro workspace addition |
| Stale-task signal | Stale cards visibly say so | Not documented as a corresponding Classic board state | Pro workspace addition |
| Question-needed signal | A card is marked when an agent asks a question until it is answered | Classic has Ask me / blocked questions; Pro links that state to the task card | Enhanced / overlap |
| Stable task identifiers | IDs such as `bmt-12` appear on cards and detail views | Classic 0.6.0 changelog explicitly adds task IDs to Kanban cards and detail views | Not a Pro-only capability |

### 2.4 Inbox

| Pro capability | What Pro provides | Classic comparison | Status |
|---|---|---|---|
| Dedicated Inbox screen | One place for questions, agent conversations and outside events | Classic has Ask me, mailboxes and Slack/webhook intake in its existing panels | Enhanced / overlap |
| Ask me | Collect all questions blocking agents; answer without leaving the current room | Classic already has Ask me for requests needing a human | Not a Pro-only capability |
| Everyone | Searchable, whole-floor conversation routed by the orchestrator | Classic has agent-to-agent messages and the hive event/message records; this is the central Pro conversation view | Enhanced / overlap |
| Outside | Consolidated Slack threads and webhooks, including Approve/Reject for held items | Classic already receives Slack/webhook work and has approval/human gates; Pro consolidates it in Inbox | Enhanced / overlap |

### 2.5 Automations

| Pro capability | What Pro provides | Classic comparison | Status |
|---|---|---|---|
| Dedicated Automations screen | Unified screen for missions, context rules and webhooks | Classic already has scheduled triggers, webhook intake and related settings | Enhanced / overlap |
| Scheduled missions | Switch schedules on/off; examples include morning triage and weekly summaries | Classic already has scheduled missions and weekday/time scheduling | Not a Pro-only capability |
| Context rules | Persistent instructions every agent reads before starting work, e.g. house style | Classic has agent prompts/configuration and the previous release notes describe house-style instructions; Pro exposes shared context rules in its Automations screen | Enhanced / overlap |
| Webhook management | One place to configure inbound webhooks and inspect recent/held events | Classic 0.6.0 documents inbound webhooks for GitHub, Linear, Telegram and custom services | Not a Pro-only capability |
| Inline auto-save | Text saves on field exit and switches save immediately | Not documented as a separate Classic workflow | Pro workspace addition |

### 2.6 Memory

| Pro capability | What Pro provides | Classic comparison | Status |
|---|---|---|---|
| Dedicated Memory screen | Browse what the office knows as a graph of agents, tickets and notes | Classic has shared memory, a visual memory graph and searchable memory | Enhanced / overlap |
| Exact search | Search exact words | Classic already has global text search | Not a Pro-only capability |
| Semantic search | Search by meaning, not only exact text | Classic already includes MemPalace semantic memory/search; do not treat semantic search itself as new | Not a Pro-only capability |
| Structured result groups | Results show tickets, agents who worked on them and their notes | Classic has shared and per-agent memory; the Pro page describes a more structured result view | Enhanced / overlap |
| Send search results to agent | Turn retrieved memory into a prompt for an agent so the next job uses that context | Not documented as a matching one-step Classic Memory-screen action | Pro workspace addition |

### 2.7 Capabilities, skills, connections and Temps

| Pro capability | What Pro provides | Classic comparison | Status |
|---|---|---|---|
| Dedicated Capabilities catalog | Pro workspace for discovering and granting skills, connections and MCP servers | Classic already has a skills/MCP catalog and Settings paths to add tools | Enhanced / overlap |
| Per-agent grants | Give skills, connections and MCP servers to a specific agent | Classic 0.6.0 documents MCP servers per agent and skills/tools management | Not a Pro-only capability |
| One-click skills marketplace | Browse and install skills from a marketplace; see “Who has what” across the floor | Classic supports skills and catalogs, but the Pro page describes this unified marketplace and inventory | Enhanced / overlap |
| Eleven role bundles | One-click role bundles to prepare an agent for a type of job | Classic supports roles and briefing templates; the 11 prebuilt Pro bundles are a packaged Pro workflow | Pro workspace addition |
| Sealed secrets | Once saved, a key is never shown again; it can only be replaced | Classic has a key/integration broker and secret access for agents; this is the documented Pro credential UX | Enhanced / overlap |
| Temps | Hire a short-lived agent for one job | Classic 0.6.0 changelog already includes temps and inbound work handled by a temp | Not a Pro-only capability |
| Temp run history | Keep a row recording the job, duration, token use and any retained worktree | Not documented as the same Pro Temps history surface in Classic | Pro workspace addition |

### 2.8 The Stapler

The Stapler is the clearest feature group that the current Pro feature page describes as a distinct Pro addition. It is a small floating helper that captures information from other apps and sends it to the orchestrator or a selected agent.

| Stapler capability | What it does | Classic comparison | Status |
|---|---|---|---|
| Floating overlay / capture ring | Opens above other apps and sends captured material to an orchestrator or chosen agent | No equivalent Stapler in Classic README | Pro-specific |
| Region screenshots | Drag a screen region, annotate it and send it; up to eight screenshots can be grouped into one send | No equivalent global capture flow in Classic | Pro-specific |
| Meeting recording | Record both sides of a meeting; label speakers You and Them; store each meeting in its own searchable, editable folder | No equivalent meeting capture/recording workflow in Classic | Pro-specific |
| Voice message capture | Speak a message, review/edit the transcript, then send it | Classic no longer includes the previous Freeflow dictation feature | Pro-specific |
| System-wide dictation | Hold a key, speak and have text inserted at the current cursor in any app | No equivalent Classic feature documented | Pro-specific |
| Hide from screen shares/recordings | Stapler makes itself invisible in screen shares and recordings, automatically while it records | No equivalent Classic feature documented | Pro-specific |
| Transcription backend | Local model, or Groq if the user supplies a key | Stapler-specific implementation | Pro-specific |
| Recording retention | Transcribed recordings are deleted after 24 hours | Stapler-specific lifecycle | Pro-specific |

## 3. Integrations: separate the catalogue from the existing Classic plumbing

Pro's current pricing page advertises integrations with **10K+ tools, APIs and MCPs**. The Pro feature page names GitHub, Linear, Slack, Telegram and webhooks as current first-party integrations, and describes further integrations arriving with each release.

Classic is not missing integration support: its README documents Slack, keys/integrations, MCP servers and skills; its v0.6.0 changelog documents Slack in every mode, inbound GitHub/Linear/Telegram/custom webhooks, an integration broker, and per-agent MCP servers.

The gap to inventory is therefore the **Pro catalogue/discovery and management experience**, plus any integration adapters or capabilities that are actually unavailable in Classic. Do not claim all integrations, MCP or webhooks are Pro-only.

## 4. Classic capabilities that already exist — do not rebuild them as gaps

The upstream v0.6.0 README and changelog document the following in the open-source Classic source:

- Twelve agent engines plus a custom command; agents can use existing provider subscriptions, API keys and local models.
- Multiple local agent processes and Michael as a multi-agent orchestrator.
- Shared local memory, agent mailboxes, a task board and a local event/hive model.
- Task Kanban, task IDs, Ask me questions and human-in-the-loop controls.
- Scheduled missions/triggers, inbound HTTP webhooks and Slack.
- GitHub, Linear, Telegram and custom webhook intake; a local integration broker for agent access.
- Keys/secrets shared safely with running agents; per-agent MCP servers.
- Skills/tools/catalog support and agent role configuration.
- Per-agent token caps, usage/cost ledger, monitoring and a circuit breaker for loops, error storms and runaway spend.
- Agent-to-agent messaging, session restore/resume, compaction, handoff and temporary agents.
- Local files, editor, git history and isolated worktrees.
- Twelve-provider local execution, with the computer as the runtime; the README describes files and state as local and inspectable.

The Classic changelog also records specific overlaps with Pro marketing: semantic memory, a memory graph, a 1:1 hold, per-agent caps, context-window status, task Kanban, schedules, skills browser, Slack, webhooks and MCP servers.

## 5. Roadmap and other paid tiers — not current Pro gaps

These are explicitly shown as roadmap items or other-plan capabilities on the official site. Keep them out of the “Pro already ships” implementation checklist until their status changes.

| Feature | Published status / plan | Treatment |
|---|---|---|
| Sandboxes / hosted agent machines | Next on the Pro quest map; current pricing places a Cloud Office under Max | Not a current local Pro feature |
| Browser use | Planned; described as a browser the agent can drive and the user can watch, travelling with Sandboxes | Roadmap only |
| Team Brain | Planned; shared memory across a whole team and associated with Teams | Roadmap / Teams, not current solo Pro |
| Mobile app | Planned | Roadmap only |
| Computer use | “On the ring”; the Stapler shows it switched off until ready | Not shipped |
| Cloud Office | Max tier: hosted 2 vCPU, 4 GB RAM, 100 GB disk, with its own cloud orchestrator and agents that keep running while the computer sleeps | Max, not Pro |
| Bigger hosted machine | Max pricing describes larger machines priced by the part | Max, not Pro |
| Teammate-to-teammate collaboration | Teams plan and separate team workflows | Teams, not solo Pro |

## 6. Implementation implications for this fork

1. Preserve Classic's working orchestration, task board, memory, schedules, webhooks, Slack, MCP/skills, token controls, circuit breaker and local-first runtime. They are not blank-slate Pro gaps.
2. Treat a Pro-style workspace as a new presentation/workflow layer over existing capabilities where practical; avoid duplicating the underlying scheduler, memory store, task model or integration broker.
3. Investigate the Stapler as a distinct feature family: global overlay, screenshot capture, meeting/voice capture, dictation and recording visibility/retention.
4. For the Capabilities/Temps area, inspect the existing Classic catalogue, per-agent MCP/skills grants and temp-agent implementation before deciding what the Pro-specific delta actually is.
5. Keep cloud-hosted execution, mobile, browser automation, Team Brain and computer-use automation out of scope until their official status changes.
6. Do not copy the closed-source Pro implementation or attempt to bypass its licence/token checks. Reimplement desired behaviour independently against the MIT-licensed Classic source and the public descriptions above.
7. Preserve upstream notices. The source code is MIT-licensed, but bundled Modern Interiors pixel art is separately licensed and requires LimeZu credit; see `LICENSE-ASSETS` and the asset attribution file. Do not assume that MIT covers those bundled assets.

## 7. Sources checked

Official vendor sources, checked 2026-12-02:

- [Pro feature overview](https://munderdiffl.in/pro/) — workspace, orchestrator, agent rooms, tasks, inbox, automations, memory, capabilities, Temps, Stapler and roadmap.
- [Current pricing](https://munderdiffl.in/pricing) — Free monthly Pro allowance, Pro token cap, integrations, price and Max Cloud Office.
- [Official homepage and FAQ](https://munderdiffl.in/) — plan explanation, Free/Pro distinction and open-source statement.
- [Official repository README](https://github.com/HarnessMD/munder-difflin/blob/main/README.md) — Classic capabilities, engines, architecture, build instructions and licensing.
- [Official repository changelog](https://github.com/HarnessMD/munder-difflin/blob/main/CHANGELOG.md) — Classic v0.6.0 feature state and prior overlap.
- [Source MIT licence](https://github.com/HarnessMD/munder-difflin/blob/main/LICENSE).
- [Bundled asset licence note](https://github.com/HarnessMD/munder-difflin/blob/main/LICENSE-ASSETS).

**Audit limitation:** Pro is closed source. This is a comparison of the vendor's public feature descriptions and the current public Classic source documentation, not a reverse-engineering audit of the Pro binary. Features not described publicly may be missing from this inventory. Recheck the official Pro/pricing pages before each implementation milestone because the roadmap, plans and pricing can change.
