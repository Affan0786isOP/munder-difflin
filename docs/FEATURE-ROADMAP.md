# Feature Roadmap — Munder Difflin

This document translates a public product-capability review into an independent implementation checklist for this fork. It is intentionally written as an engineering roadmap, not as a claim that every item is absent from Classic.

**Baseline:** Munder Difflin Classic v0.6.0, forked from `HarnessMD/munder-difflin`.  
**Owner backlog:** [TODO.md](../TODO.md)  
**Handoff log:** [AI_CHAT.md](../AI_CHAT.md)  
**Review date:** 2026-12-02

Status: `[ ]` not started · `[~]` in progress · `[x]` implemented and verified · `[-]` already covered by Classic / no additional work planned · `[?]` needs investigation or owner decision.

## 1. Product/workspace experience

- [ ] Dedicated workspace shell with navigation for Home, Tasks, Inbox, Automations, Memory, Capabilities, Integrations, Agents and Temps.
- [ ] Allow switching between the existing Classic office floor and the workspace shell.
- [ ] Dedicated orchestrator view combining terminal, messages, routing activity, task board, usage and configuration.
- [ ] Human-readable routing log showing assignment, handoff and completion decisions.
- [ ] Office-wide pause-delivery control with explicit pause/resume state.
- [ ] Consistent keyboard shortcuts for navigation, Settings, agent details and IDE.
- [ ] Account profile selector (see [multi-account requirements](../TODO.md#p0--baseline-and-multi-account-support)).

## 2. Agent experience

- [ ] Dedicated agent room with conversation and live terminal side by side.
- [ ] Agent cards with current task, agent-authored status summary, context usage and spend.
- [ ] Rich status display for working, thinking, needs-you, waiting, compacting, looping and idle.
- [ ] Room-level pause-tools and stop-after-current-step controls.
- [ ] Attach files and screenshots directly to a conversation.
- [ ] Change engine, model, role, account profile and token cap from the room with safe restart semantics.
- [ ] Create and assign a task from an idle agent card in one workflow.
- [-] Agent-to-agent messaging and mailboxes — already part of Classic.
- [-] Mid-run steer / graceful stop / one-to-one hold — already represented in Classic; improve the UI only if the room workflow requires it.
- [-] Per-agent token caps and live usage signals — already documented in Classic.

## 3. Task management

- [ ] Dedicated Tasks workspace.
- [ ] Board, List and Card display modes with remembered selection.
- [ ] Stage bulk/manual task edits and send them to the orchestrator in one explicit action.
- [ ] Clear stale-task indicator.
- [ ] Clear waiting-for-answer/question indicator connected to Ask me.
- [-] Task Kanban, assignment, dependencies and stable IDs — already in Classic.

## 4. Inbox and outside events

- [ ] Unified Inbox for human questions, agent conversations and external integration events.
- [ ] Searchable whole-office conversation view routed through the orchestrator.
- [ ] Consolidated review/approve/reject workflow for held outside events.
- [-] Ask me / human questions — already in Classic.
- [-] Slack and inbound webhook plumbing — already in Classic; audit gaps before extending.

## 5. Automations

- [ ] Unified Automations screen for schedules, context rules and webhook management.
- [ ] Shared context rules that agents read before starting work, with precedence and preview.
- [ ] Recent/held/failed webhook event history and clear retry/approval behaviour.
- [-] Scheduled missions and weekday/time scheduling — already in Classic.
- [-] Inbound webhooks, Slack, local tunnel and integration broker — already documented in Classic.

## 6. Memory

- [ ] Dedicated Memory workspace with useful relationships between agents, tasks and notes.
- [ ] Structured search-result groups with source attribution and timestamps.
- [ ] Send selected memory results to an agent with a context preview.
- [-] Exact/global text search — already in Classic.
- [-] Semantic search and memory graph — already in Classic; focus on workflow/UX improvements if needed.

## 7. Capabilities, integrations and temporary agents

- [ ] Unified capabilities catalogue for skills, connections and MCP servers.
- [ ] Show which agents have each capability and manage grants per agent.
- [ ] Evaluate a discoverable marketplace/catalogue on top of the existing skills and MCP support.
- [ ] Evaluate prebuilt role/briefing bundles against the existing Classic templates before adding duplicates.
- [ ] Improve credential UX with safe masking, rotation and secure storage.
- [ ] Add a structured run-history view for short-lived/temporary agents.
- [-] Per-agent MCP servers and skills/tools management — already in Classic.
- [-] Temporary agents — already in Classic; only the dedicated history UX appears to need investigation.
- [-] Slack/webhook/integration support — already present; integration breadth/discovery needs a separate audit.

## 8. Stapler / desktop capture

- [ ] Floating desktop capture overlay with target selection.
- [ ] Region screenshots with annotation and multi-image batching.
- [ ] Voice-message capture with transcript review/edit before send.
- [ ] System-wide dictation with explicit permission and a visible recording state.
- [ ] Meeting capture/recording only with clear consent, privacy indicators and safeguards.
- [ ] Local transcription option and optional user-configured remote transcription.
- [ ] Screen-share/recording visibility behaviour verified independently on each supported OS.
- [ ] Explicit retention, deletion and secure-storage policies for audio, screenshots and transcripts.

## 9. Account profiles — explicit owner requirement

- [ ] Multiple ChatGPT/OpenAI account profiles, using a supported CLI/auth mechanism verified from source and current CLI documentation.
- [ ] Multiple Antigravity (AGY) account profiles, using the provider's actually supported session/profile mechanism.
- [ ] Per-agent or per-task account selection where supported.
- [ ] Independent session/auth isolation and secure credential storage.
- [ ] Account status, identity label, active selection and reauthentication UX.
- [ ] Per-account usage/rate-limit and model-availability handling.
- [ ] Restart/concurrency tests proving one account's login or logout does not overwrite another profile.
- [ ] Validate provider terms, supported session limits and account restrictions; do not use profiles to evade quotas or authentication requirements.

## 10. Existing Classic capabilities — preserve and reuse

The following are already described in the Classic README/changelog and are not blank-slate roadmap items:

- [-] Multi-agent orchestration and real CLI processes.
- [-] Existing provider subscriptions, API keys and local models.
- [-] Shared memory, agent memory, mailboxes and local hive.
- [-] Tasks, Kanban, dependencies, IDs and Ask me.
- [-] Scheduling, webhook intake, Slack and integration broker.
- [-] MCP servers, skills and per-agent capability configuration.
- [-] Per-agent token caps, usage ledger, cost monitoring and circuit breaker.
- [-] Agent-to-agent messaging, compaction, handoff, restore/resume and temporary agents.
- [-] Local file browsing/editing, git history and isolated worktrees.

## 11. Product-plan and roadmap context

- The official pricing information reviewed on 2026-12-02 stated that Free users can access the Pro workspace/features within a monthly allowance of up to 200 million work tokens; paid Pro removes that monthly cap. This is plan/usage context, not a feature to clone.
- Features described as planned or associated with other plans should not be represented as currently shipped Pro functionality:
  - [ ] Hosted/cloud agent machines or Cloud Office.
  - [ ] Browser automation / computer use.
  - [ ] Team Brain / cross-user shared memory.
  - [ ] Mobile app.
- Recheck live vendor pages before implementation because feature availability, pricing, quotas and roadmap status may change.

## 12. Implementation and licensing guardrails

- Preserve existing Classic implementation when it already satisfies a requirement; avoid parallel duplicate services.
- Build independent implementations from the MIT-licensed Classic source and publicly documented behaviour.
- Do not copy closed-source Pro implementation/assets or bypass Pro licensing, billing, token limits or account controls.
- Preserve MIT notices and all third-party notices. The bundled Modern Interiors pixel art is separately licensed and requires LimeZu credit; see `LICENSE-ASSETS` and `src/renderer/src/assets/ATTRIBUTION.md`.
- Keep credentials, tokens, cookies, prompts and captured user content out of source control, logs and telemetry.
- Mark a checklist item complete only after implementation and relevant verification are available.

## 13. Public references used for this roadmap

- [Munder Difflin Pro overview](https://munderdiffl.in/pro/)
- [Munder Difflin pricing](https://munderdiffl.in/pricing)
- [Munder Difflin homepage and FAQ](https://munderdiffl.in/)
- [Upstream Classic README](https://github.com/HarnessMD/munder-difflin/blob/main/README.md)
- [Upstream Classic changelog](https://github.com/HarnessMD/munder-difflin/blob/main/CHANGELOG.md)
- [MIT source licence](https://github.com/HarnessMD/munder-difflin/blob/main/LICENSE)
- [Bundled asset licence note](https://github.com/HarnessMD/munder-difflin/blob/main/LICENSE-ASSETS)

This is a public-source feature review, not an audit of Pro's closed-source implementation. Unknown internals must be investigated independently; do not infer undocumented behaviour.
