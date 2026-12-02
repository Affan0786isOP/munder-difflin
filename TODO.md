# Munder Difflin — TODO

Prioritised implementation backlog for the enhanced local-first Munder Difflin fork.

**Repository:** https://github.com/Affan0786isOP/munder-difflin  
**Upstream baseline:** `HarnessMD/munder-difflin`, Classic v0.6.0  
**Current implementation inventory:** [docs/FEATURE-ROADMAP.md](docs/FEATURE-ROADMAP.md)  
**AI handoff log:** [AI_CHAT.md](AI_CHAT.md)

Status: `[ ]` not started · `[~]` in progress · `[x]` complete · `[?]` needs owner decision.

## P0 — Baseline and multi-account support

- [ ] **Audit the existing codebase before feature work.** Map provider adapters, CLI detection/launching, environment construction, auth state, settings persistence, agent lifecycle and tests. Run baseline typecheck/build/tests and record pre-existing failures.
- [ ] **Support multiple ChatGPT/OpenAI accounts.** First determine which supported CLI/auth surface is intended (e.g. Codex CLI sessions or another supported OpenAI CLI); verify what its current auth mechanism actually permits.
- [ ] **Support multiple Antigravity (AGY) accounts.** Inspect AGY CLI capabilities and determine whether it supports independently named profiles or another safe, supported switching mechanism.
- [ ] **Design provider account profiles** with stable local IDs, user-friendly labels, provider identity, connection/validation status, last-used time and explicit active/default selection.
- [ ] **Select an account per agent or task**, where the underlying CLI supports it. Do not assume one global provider login must be shared across every agent.
- [ ] **Isolate credentials and sessions.** Use supported CLI profile directories or OS secure credential storage; keep account secrets out of renderer state, logs, crash reports, telemetry, source files and Git.
- [ ] **Show which account an agent will use** before work starts and in agent details; make account switching explicit and auditable.
- [ ] **Handle account-level limits and errors** separately: login expired, reauthentication required, usage/rate limit, unavailable model, unsupported profile and account removed.
- [ ] **Add safe account lifecycle controls:** connect, validate, rename, set default, switch, disconnect and re-authenticate without corrupting another account's session.
- [ ] **Test concurrent profiles** with at least two independently authenticated accounts for each supported provider, including simultaneous agents and restart/recovery.
- [ ] **Respect provider terms and limits.** Multiple profiles are for separate legitimate accounts controlled by the owner; do not use them to evade quotas, account restrictions, device limits or authentication controls.

## P0 — Establish a maintainable implementation plan

- [ ] Convert [docs/FEATURE-ROADMAP.md](docs/FEATURE-ROADMAP.md) into small implementation waves with dependencies and acceptance criteria.
- [ ] Inspect the existing architecture and reuse working Classic services instead of creating duplicate task, memory, scheduler, integration or agent systems.
- [ ] Define regression gates for local-first operation, agent isolation, credential handling, resource cleanup and Windows/macOS/Linux support.
- [ ] Establish the baseline test commands and capture actual results before implementation.

## P1 — Workspace and orchestration experience

- [ ] Add a dedicated workspace navigation model for Home/Orchestrator, Tasks, Inbox, Automations, Memory, Capabilities, Integrations, Agents and Temps.
- [ ] Create a dedicated orchestrator view that brings terminal, messages, routing activity, board, usage/budget and configuration together.
- [ ] Add a readable routing/activity log that explains agent assignment and handoffs.
- [ ] Add an office-wide pause-delivery control with safe resume semantics.
- [ ] Add coherent keyboard shortcuts for the primary workspace and agent actions.
- [ ] Preserve the existing Classic floor as an available view; do not remove it without an explicit decision.

## P1 — Agent rooms and operations

- [ ] Add dedicated agent rooms with conversation and live terminal visible together.
- [ ] Improve agent cards with current work item, a short agent-authored status update, context usage and spend.
- [ ] Add room-level controls for pause tools, stop after current step, attachments and quick configuration.
- [ ] Allow engine/model/role/account/token-cap changes from the room with clear restart and persistence behaviour.
- [ ] Add a one-action flow to create and assign a task from an idle agent card.
- [ ] Reuse the existing queue, steer, one-to-one hold and graceful-stop mechanisms; do not fork parallel implementations.

## P1 — Tasks and Inbox

- [ ] Extend the task screen with Board, List and Card views while retaining the existing task model and stable IDs.
- [ ] Add keyboard-accessible staged task edits with an explicit review/send step to the orchestrator.
- [ ] Surface stale-task and waiting-for-answer states without hiding or silently deleting tasks.
- [ ] Build a consolidated Inbox for human questions, agent conversations and inbound integration events.
- [ ] Add searchable whole-office conversation history and clear routing/approval context.
- [ ] Consolidate Slack/webhook approvals in the Inbox while preserving signature verification and existing security checks.

## P1 — Automations, memory and capabilities

- [ ] Add one Automations workspace for existing schedules, context rules and webhook configuration.
- [ ] Add shared context rules that agents receive before starting work, with clear precedence and preview.
- [ ] Improve webhook event history and held/failed event visibility; preserve HMAC/signature and replay protections.
- [ ] Add structured memory results that connect notes, agents and tasks.
- [ ] Add a safe “send selected memory to agent” flow with a preview of what context will be included.
- [ ] Improve the Capabilities catalogue so users can discover skills, integrations and MCP servers and see which agents have them.
- [ ] Add role/briefing bundles only after comparing against the existing Classic role templates.
- [ ] Review secret handling and consider sealed/reveal-once credential UX without breaking legitimate credential rotation or the secure CLI auth flow.
- [ ] Add a clear history view for temporary agents, their task, duration, token use and retained worktree state.

## P2 — Stapler / desktop capture

- [ ] Write a dedicated security and feasibility specification for the global capture helper before implementation.
- [ ] Add a floating capture entry point with explicit target selection (orchestrator vs a specific agent).
- [ ] Add region screenshots with annotation and multi-image batching.
- [ ] Evaluate local transcription and optional user-configured provider transcription for voice messages.
- [ ] Evaluate system-wide dictation with explicit permission, privacy indicators and an easy stop/disable control.
- [ ] Evaluate meeting recording only with clear user consent, visible recording state, participant/privacy safeguards and configurable retention.
- [ ] Verify screen-share/recording visibility behaviour on each supported OS; do not claim invisibility or privacy guarantees without platform tests.
- [ ] Define secure storage, access, deletion and retention tests for captured audio, screenshots and transcripts.

## P2 — Integration discovery

- [ ] Audit what the existing Classic integration broker, webhook receivers, Slack adapter, MCP catalogue and skills catalog already provide.
- [ ] Improve discovery and management for integrations without duplicating working adapters.
- [ ] Add integration-specific features only after confirming availability, permissions, credential scopes and tests.

## P3 — Release quality and operations

- [ ] Complete platform-specific QA on Windows, macOS and Linux.
- [ ] Add regression tests for account switching, parallel agents, session isolation, restart, expiry and provider errors.
- [ ] Audit telemetry to ensure account identifiers, prompts, files, tokens and captured content are never collected.
- [ ] Document build, update, backup, restore, account setup and troubleshooting.
- [ ] Recheck public product feature/pricing information before each major roadmap review; vendor plans and availability can change.

## Explicitly out of scope until separately approved

- [ ] Hosted/cloud agent machines or Cloud Office.
- [ ] Browser automation / computer use.
- [ ] Team Brain and cross-user collaboration.
- [ ] Mobile app.
- [ ] Any mechanism that bypasses an official Pro licence, authentication, usage allowance, subscription or provider limit.

## Completion rules

- A checkbox is complete only after the implementation is present in the repository and the relevant tests have passed.
- For OS-level capabilities, provide platform-specific evidence rather than assuming one platform's behaviour generalises.
- Keep unfinished work unchecked; use `[~]` only while actively implementing it.
- Record material decisions and verification in [AI_CHAT.md](AI_CHAT.md); keep this file as the current action list.
