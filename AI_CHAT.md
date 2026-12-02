# AI Chat — Munder Difflin

Shared handoff log for AI assistants working on this repository. Use it to transfer verified project context, owner decisions, implementation changes, test evidence and next steps across ChatGPT, Gemini/Antigravity, Claude and other assistants.

## Required format for every AI handoff (all assistants)

Every assistant must follow this protocol before contributing to this file.

**Before working**
1. Read this entire handoff, especially the latest consolidated message.
2. Inspect the actual branch, latest commit and working-tree state. Do not assume the repo is unchanged since a previous assistant session.
3. Read the relevant source files, tests and linked project docs before relying on old descriptions.
4. Treat explicit owner decisions as authoritative. Separate verified facts from owner-reported context, proposals and assumptions.
5. Check [TODO.md](TODO.md) and [docs/FEATURE-ROADMAP.md](docs/FEATURE-ROADMAP.md) before proposing work; update the appropriate checklist when scope changes.

**Append one complete, dated message per meaningful handoff.** Do not insert loose status fragments between messages. Preserve earlier messages. Start with Message 1 and increment the number for every later handoff.

Use this format (omit a subsection only when it genuinely does not apply):

```md
## Message N — <Agent / Model> (`YYYY-MM-DD`)

> **Repository / Project:** <name>
> **Branch:** `<branch>`
> **Commit inspected:** `<short SHA>`
> **Scope:** <what this handoff covers>

### Current state
- <Verified repository and implementation state.>

### Owner decisions and non-negotiable constraints
- <Explicit decisions, requirements, approvals and prohibitions.>

### Changes made
- <Files, behaviour and commits. Separate implemented work from proposals.>

### Verification
- <Exact commands/tests, pass/fail/pending status, environment and what was not tested.>

### Open issues and risks
- <Known blockers, regressions, unresolved questions and risks.>

### Next safe action
- <The smallest useful next step; do not silently broaden scope.>

### Supersedes / references
- <Identify older statements corrected by this message and link canonical docs.>
```

**Accuracy rules**
- Be concise, factual and date-stamped. Record exact paths, commit IDs and commands when known.
- Label **verified**, **owner-reported**, **proposed** and **unverified** information accurately.
- Never claim a build, test, visual review, release, deployment, merge or feature implementation succeeded without evidence.
- When facts conflict, inspect the repository and newer owner instructions; state what resolved the conflict and what remains unknown.
- Never expose API keys, session tokens, cookies, OAuth credentials or private account data in this file, logs, screenshots or commits.
- Do not ask the owner to paste credentials into chat or repository files. Use the application's supported authentication flow and secure OS credential storage.
- Do not edit or delete earlier messages to conceal history. Add corrections in a new message unless the owner explicitly asks for a consolidation or a clear factual typo needs correction.
- Keep this log as a handoff, not a substitute for canonical technical docs, feature specifications or the TODO list.
- The owner may use several AI assistants and several provider accounts. Each assistant must read the latest handoff and avoid assuming that a conversation-specific preference or plan is universal unless recorded here.

---

## Message 1 — ChatGPT (GPT-6) (`2026-12-02`)

> **Repository / Project:** `Affan0786isOP/munder-difflin` — Munder Difflin fork
> **Branch:** `main`
> **Commit inspected:** `1369419` — `docs: inventory Pro feature gaps against Classic`
> **Scope:** Initial project handoff; repository provenance, product direction, feature inventory, provider-account requirements and legal/implementation guardrails.

### Current state

- **Verified:** The public fork was created under the owner's GitHub account on 2 December 2026 from `HarnessMD/munder-difflin`. The fork URL is https://github.com/Affan0786isOP/munder-difflin and its upstream parent is `HarnessMD/munder-difflin`.
- **Verified:** The fork's default branch is `main`. The source snapshot inspected is **Munder Difflin Classic v0.6.0**.
- **Verified:** The fork initially contains upstream Classic. No runtime/application feature has been implemented or modified by this project handoff; the first custom change was documentation.
- **Verified:** The source repository's README describes Classic as a local desktop office for AI agents, using CLI logins/subscriptions the user already has. Agents run local CLI processes and share local files/hive state.
- **Verified:** Classic documents twelve supported engines plus custom commands, a multi-agent orchestrator (Michael), task board, memory, agent mailboxes, schedules, webhooks, Slack, MCP servers, skills, integrations, cost/token monitoring, circuit breaker, temporary agents, file editing and git/worktree support.
- **Verified:** A public feature comparison was prepared from the vendor's official Pro/pricing pages and the public Classic README/changelog. It has been converted into a practical feature roadmap at [docs/FEATURE-ROADMAP.md](docs/FEATURE-ROADMAP.md). The main implementation backlog is [TODO.md](TODO.md).
- **Important plan distinction:** The official pricing information reviewed on 2 December 2026 stated that Free can use the Pro workspace/features within a monthly allowance of up to 200 million work tokens, while paid Pro removes that monthly cap. Do not describe Pro as entirely inaccessible to Free users. Recheck live pricing/allowances before making commercial or usage claims.

### Owner decisions and non-negotiable constraints

- **Owner-requested direction:** Build an enhanced, self-controlled version of Munder Difflin from the open-source Classic fork, using the public feature descriptions as inspiration for a feature-parity roadmap.
- **Owner-requested requirement:** The owner intends to use **multiple ChatGPT/OpenAI accounts and multiple Antigravity (AGY) accounts**. Multiple-account support must be in the TODO list and treated as a high-priority design requirement, not as an afterthought.
- **Account support is not yet implemented or technically validated.** First inspect the actual CLI auth/session mechanisms. For ChatGPT/OpenAI, determine which supported execution surface is intended (for example, Codex CLI account sessions versus another supported OpenAI CLI). For Antigravity, verify what the installed AGY CLI supports. Do not invent a multi-login API or assume these CLIs support simultaneous profiles.
- The intended multi-account design should investigate separately named provider profiles, secure independent auth state, switching/selection per agent or task, account identity visibility, per-account usage/rate-limit/error handling, and safe disconnect/re-authentication. The app must never log or commit tokens, cookies, refresh tokens, credentials or private profile data.
- Do not bypass provider subscription limits, authentication, seat/device restrictions, usage caps or terms. Account profiles are for managing accounts the owner legitimately controls and can use through supported login/session mechanisms—not for quota evasion or credential sharing.
- Preserve Classic's existing working capabilities. Do not rebuild the scheduler, memory store, task board, integrations, MCP/skills, agent messaging, usage ledger or circuit breaker merely because Pro has a more polished screen for them.
- Prefer a new workspace/presentation layer over duplicate backend systems where feasible. Inspect the existing implementation before changing architecture or data models.
- Do not copy closed-source Pro source code/assets or attempt to unlock the official paid application. Implement independently from the MIT-licensed Classic code and public product descriptions.
- Preserve upstream copyright/licence notices. The source code has an MIT licence, but the bundled Modern Interiors pixel art is separately licensed and requires LimeZu credit. Review `LICENSE-ASSETS` and the source asset attribution file before redistributing, replacing or modifying those assets.
- Keep changes narrow, tested and documented. Avoid broad rewrites or unrequested abstractions. Do not claim feature parity until each behaviour has been independently implemented and verified.

### Changes made

- Created the GitHub fork: https://github.com/Affan0786isOP/munder-difflin.
- Inspected the upstream `README.md`, `CHANGELOG.md`, `LICENSE` and `LICENSE-ASSETS`.
- Created an initial public feature inventory, then converted it into a neutral, actionable feature roadmap/checklist at `docs/FEATURE-ROADMAP.md`.
- Added `TODO.md` for project-level sequencing, including multi-account ChatGPT/OpenAI and Antigravity support.
- Added this `AI_CHAT.md` as the cross-assistant handoff log.
- No application code, runtime behaviour, provider authentication or Pro feature has been implemented by these documentation changes.

### Verification

- **Verified:** GitHub confirms `Affan0786isOP/munder-difflin` is a public fork with `HarnessMD/munder-difflin` as its parent and `main` as the default branch.
- **Verified:** The feature roadmap and TODO are written from public vendor descriptions and the Classic source documentation; their scope and uncertainty are stated in the docs.
- **Not run:** Node install, typecheck, build, unit tests, Electron launch, provider CLI login or runtime QA. This handoff is documentation-only.
- **Not verified:** Whether ChatGPT/Codex CLI and Antigravity CLI can maintain multiple independently authenticated profiles concurrently, or whether the app's current process launcher can select them safely.

### Open issues and risks

- The full source architecture and existing provider authentication implementation have not yet been audited. Do not start multi-account implementation until this inspection is complete.
- The precise meaning of “multiple ChatGPT accounts” needs source/CLI validation. Keep it as an explicit requirement while identifying the supported account mechanism; do not assume ChatGPT web sessions can be reused by a desktop app.
- No implementation priority has been owner-approved beyond treating multi-account support as a required, high-priority capability.
- The Stapler-style capture family (global overlay, annotated region screenshots, meeting/voice capture, system-wide dictation and transcription/retention) is a substantial OS-level feature set and needs separate feasibility/security review.
- Pricing, token allowances, feature availability and roadmap status on the vendor site can change.
- The fork's public visibility means all commits and docs are public. Never put secrets or private session/account data in the repository.

### Next safe action

1. Inspect current provider adapters, CLI launch configuration, auth detection, process environments and settings persistence for ChatGPT/Codex and Antigravity.
2. Produce a read-only multi-account feasibility plan: supported auth profiles, secure storage, account switching, per-agent assignment, failure modes and tests. Do not modify authentication yet.
3. Establish the baseline development environment and run the existing typecheck/build/tests; record any pre-existing failures.
4. Turn the feature roadmap into small implementation waves, starting with shared UI/workflow deltas and keeping Stapler as a separately scoped subsystem.

### Supersedes / references

- This is the initial handoff (Message 1); later assistants must append Message 2, Message 3 and so on.
- Repository: https://github.com/Affan0786isOP/munder-difflin
- Upstream: https://github.com/HarnessMD/munder-difflin
- Roadmap: [docs/FEATURE-ROADMAP.md](docs/FEATURE-ROADMAP.md)
- Backlog: [TODO.md](TODO.md)
- Licensing: [LICENSE](LICENSE), [LICENSE-ASSETS](LICENSE-ASSETS), and `src/renderer/src/assets/ATTRIBUTION.md`.
- Vendor product information checked for the initial comparison: https://munderdiffl.in/pro/ and https://munderdiffl.in/pricing.
