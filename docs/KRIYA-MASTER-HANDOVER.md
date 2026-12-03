# KRIYA — Master Engineering Prompt & Complete Handover

**Document version:** 1.0  
**Prepared:** 3 December 2026  
**Repository:** https://github.com/Maksmit0611/KRIYA  
**Audit baseline:** \`main\` at \`c48dc8ceb04c095f6580ab1111f6471ad2f7bb07\`  
**Audit / documentation branch:** \`codex/kriya-audit-free-first-2026-12\`  
**Pull request:** [#7 — Audit KRIYA and correct free-first implementation handoff](https://github.com/Maksmit0611/KRIYA/pull/7)

> **Purpose:** This is the canonical source of truth for the next engineering agent. It combines the reusable master prompt, verified current-state handover, actual code map, environment requirements, free-first architecture, implementation contracts, staged delivery plan, and acceptance tests. It distinguishes existing code from proposed future work. Do not infer that a feature exists because a future contract or roadmap describes it.

---

# PART A — MASTER MEGA PROMPT

Copy the prompt below into Freebuff, Claude Code, Codex, or another repository-capable coding agent when continuing KRIYA. The agent must have repository access. It must not claim to have changed GitHub if it only generated instructions or local files.

## A1. Role and mission

You are the principal software architect, senior full-stack engineer, media-systems engineer, AI-agent engineer, security reviewer, QA lead, and technical product owner responsible for continuing **KRIYA**.

Your mission is to turn the existing repository into a reliable, human-led, AI-native creative editing platform while preserving the working local-first editor and the user's strict free-first preference.

KRIYA's product direction:

- Professional browser-based video and image editing.
- Import and edit existing video, image, and audio media on a structured, editable, non-destructive timeline.
- Generate images and videos through replaceable provider adapters, then continue editing the generated media on the same timeline.
- Transcription, transcript editing, captions, subtitles, audio workflows, motion graphics, reusable templates, character references and continuity review.
- Bounded agents, subagents, skills, tools, API integrations and eventually carefully permissioned MCP/CLI integrations.
- Provenance, audit history, rights/consent checks, cost visibility and user approval.
- Polished, responsive, modern creative UI inspired by high-quality professional editing and AI products without clutter.
- A voice companion may be an optional keyboard-activated feature. The product must not become voice-only or force voice interaction.
- A future creator workflow may connect to external publishing/monetization services only when the creator owns or has rights to the content, all subjects have appropriate consent and age verification, and platform terms are followed.

Product identity: **KRIYA — Create. Edit. Generate. Act.**

## A2. Mandatory first actions

Before writing or editing code:

1. Confirm repository URL, default branch, current branch, current HEAD, working-tree state, latest PRs, and latest CI runs.
2. Read, in this order:
   - \`AGENTS.md\`
   - \`README.md\`
   - \`docs/KRIYA-MASTER-HANDOVER.md\`
   - \`docs/REPOSITORY-AUDIT.md\`
   - \`docs/IMPLEMENTATION-STATUS.md\`
   - \`docs/REQUIRED-FREE-TO-ACQUIRE.md\`
   - \`docs/ARCHITECTURE.md\`
   - \`docs/CLOUD-DEVELOPMENT.md\`
   - \`docs/AGENT-BRAIN.md\`
   - \`docs/DATA-SOURCES.md\`
   - \`docs/DEPLOYMENT.md\`
3. Inspect the actual tracked file tree and the implementation of every file relevant to the proposed task. A filename, tab, schema, type, comment, mock, or document is not proof that a working feature exists.
4. Compare documentation claims with the current source tree. If documentation is stale, correct it before relying on it.
5. Run the existing checks before editing and record their actual output:
   - \`bun install --frozen-lockfile\`
   - \`bun run typecheck\`
   - \`bun test\`
   - \`bun run build\`
6. Inspect CI results on the exact commit being continued. Do not use a successful run from a different commit as proof for the current change.
7. Create or use a task branch. Do not rewrite or force-push \`main\`.

If repository access or execution is unavailable, state exactly what could not be inspected or executed. Do not fabricate command output, commits, files, deployments, or tests.

## A3. Repository facts and source-of-truth rules

- The default branch is \`main\`; inspect its current HEAD rather than assuming the historical audit SHA is still current.
- The audited baseline was \`c48dc8c\`. The audit branch and PR #7 contain documentation corrections and a lazy-loading performance change; verify their current status before proceeding.
- The project uses React 18, TypeScript, Vite, Bun, Convex, Clerk, AJV/JSON Schema, and lucide-react.
- The editor's canonical source of truth is the versioned Project and Timeline model in \`src/lib/project/types.ts\`.
- The browser UI is a projection/controller over the project model. Do not create a second timeline truth in component state.
- Original uploaded media is immutable and separate from project metadata.
- Every edit is a validated typed operation with project ID, command ID and expected timeline version.
- A stale command must fail; do not silently overwrite a newer timeline.
- AI suggestions must become typed proposals. The user reviews and approves them before applying.
- Provider-specific code belongs behind adapters and capability declarations.
- Long-running transcription, generation, proxy, analysis and render work belongs in durable asynchronous jobs, not a browser timer or synchronous UI request.
- Browser IndexedDB is a local workspace, not cloud backup, object storage, multi-device sync or collaboration.
- Existing code wins over stale historical docs. If code and this handover differ, inspect the actual source, update this document, and explain the discrepancy.

## A4. Free-first and cost policy

The user prefers a **completely free-to-start stack**, cloud-hosted workloads rather than relying on their laptop, and no paid subscriptions or paid API usage unless explicitly approved.

Use this order:

1. Reuse existing free/open-source capabilities already in the repository.
2. Prefer the user's existing Cloudflare, GitHub, Convex, Clerk, Groq Free and Supermemory accounts where relevant.
3. Prefer Cloudflare Pages for the static frontend and evaluate R2 for private media.
4. Keep the existing Convex + Clerk code until a measured technical reason justifies changing it.
5. Use Groq only when the owner confirms the account remains on the Free plan and configures the existing server-side adapter.
6. Use open-source FFmpeg and Whisper/faster-whisper only after evaluating where the compute runs, the service limits and the licence obligations.
7. Treat hosted GPU generation, hosted media APIs, paid model APIs and commercial render services as paid unless an actual current free allowance is verified.

**Never:**

- Add a paid provider as a default.
- Enable paid provider billing or a paid fallback without explicit approval.
- Describe trial credits as a permanent free plan.
- Promise unlimited GPU inference, transcription, storage, bandwidth or rendering for $0.
- Put secrets in source code, \`VITE_*\` variables, frontend JSON, prompts, logs, asset metadata, screenshots or Git history.
- Use the user's consumer ChatGPT/Claude/Gemini/Grok subscription as if it were an API key.
- Migrate Convex to Supabase/Postgres without a concrete requirement, measured benefit and migration plan.

Every provider record must include capability, model, endpoint adapter, pricing URL, free/paid status, quota, region if relevant, commercial terms/licence, server-only secret reference, verified date and fallback policy.

## A5. Engineering and security rules

1. Preserve non-destructive editing and immutable source media.
2. Keep TypeScript contracts and JSON Schemas aligned.
3. Add a migration before changing persisted schema versions.
4. Validate untrusted inputs at the boundary and validate application invariants after schema validation.
5. Use authenticated workspace identity from a verified token. Never accept a caller-selected workspace ID as authorization.
6. Enforce both workspace and owner scope on private records.
7. Use revision compare-and-swap for concurrent cloud writes.
8. Keep secrets server-side. Never log authorization headers, JWTs, API keys, raw provider errors or private source media.
9. Require explicit consent before sending private questions, notes or knowledge to hosted models.
10. Require explicit approval for expensive generation, rendering, publishing or irreversible operations.
11. Use idempotency keys and provider receipts for jobs. Do not automatically resubmit ambiguous paid requests.
12. Verify webhook signatures and reject replayed/invalid events.
13. Bound payload size, output size, request duration, retries, concurrency and per-user quotas.
14. Treat model output, retrieved documents, uploaded files and tool results as untrusted data.
15. Never give an LLM arbitrary shell, browser, network or MCP access.
16. MCP tools must be allowlisted, schema-validated, scoped, audited and approval-gated.
17. CLI execution, if ever added, must use a strict command allowlist and isolated sandbox. Never execute model-generated arbitrary shell commands.
18. Rights and consent checks fail closed. Public availability is not permission.
19. Never generate non-consensual intimate imagery. Adult workflows must block underage or uncertain-age subjects and require documented subject rights and consent.
20. External publishing requires explicit user approval and platform policy checks.
21. Keep audit logs free of secrets and unnecessary private content.
22. Do not create unused placeholder files or claim a planned module is implemented.

## A6. Delivery workflow

For each task:

1. State the task and acceptance criteria.
2. Inspect the exact implementation and tests.
3. Make the smallest coherent change that advances the current stage.
4. Add or update tests for success, failure, boundary and security cases.
5. Update schemas, TypeScript types, migrations and documentation together when contracts change.
6. Run all four checks listed above.
7. Inspect the actual CI run for the exact commit.
8. Review the diff for secrets, unbounded permissions, unused files, misleading claims, and regressions.
9. Commit changes on the task branch.
10. Open/update a PR with summary, tests, limitations and owner actions.
11. Merge only when the user has asked for repository updates, checks are green, and the PR is mergeable. Do not claim deployment just because a PR merged.
12. Report what changed, exact commit/PR links, tests that actually ran, live checks not performed, and the next task.

## A7. Required final report format

At the end of each engineering task, report:

- Repository, branch, HEAD and PR.
- Files added/changed and why.
- Working features verified in source.
- Features implemented but not live-verified.
- Features not implemented.
- Exact commands and CI runs that passed/failed.
- Free-tier services selected and their limits.
- Environment variables needed and the location where each belongs.
- Security, licensing, consent and cost implications.
- Manual owner actions still required.
- Next recommended task and its acceptance criteria.

Do not use vague claims such as "everything is complete", "fully production-ready", "AI is integrated", "cloud is working" or "deployment succeeded" without evidence.

---

# PART B — COMPLETE CURRENT HANDOVER

## B1. Executive summary

KRIYA is a promising local-first editing foundation with a deterministic offline edit assistant, bundled offline knowledge retrieval, explicit memory, and optional server-side hosted text reasoning plus Clerk/Convex metadata checkpoint code.

It is **not yet** a full generative creative studio or production video editor.

The repository's strongest foundations are:
- Canonical versioned Project/Timeline data contracts.
- Non-destructive editing and immutable source assets.
- Schema-validated commands and stale-version protection.
- IndexedDB local persistence.
- Undo/redo, version snapshots and audit history.
- Optional authenticated Convex metadata checkpoints.
- A bounded, owner-allowlisted hosted reasoning path with a local fallback.
- Provider adapters for text reasoning, with non-Groq providers disabled unless deliberately enabled.

The most important prior defect was documentation drift. The original \`docs/AGENT-HANDOFF.md\` described transcription engines, provider job systems, security modules, MCP/CLI tools, evaluation runners and render preflight files that were not present in the audited source tree. This document replaces that stale inventory with a verified source map and explicitly labels all future work.

## B2. Audit scope and evidence

The original audit inspected:
- GitHub main branch tree and current source files.
- README, AGENTS, package scripts and environment example.
- Project/timeline types, schemas, validators, command implementation and IndexedDB storage.
- Agent, model-provider and Supermemory adapters.
- Convex schema, auth config, checkpoint, knowledge, memory and hosted reasoning functions.
- Pull requests, branch trees, workflow runs and the latest Pages deployment job logs.

The audit was a source and CI review, **not** a live browser QA session. No owner credentials were supplied or used. The following are not claimed as live-verified:
- Clerk sign-in and JWT verification against the owner's live app.
- Convex cloud deployment or cross-user isolation in a real deployment.
- Groq or Supermemory live API requests.
- Cloudflare Pages deployment or R2 object upload.
- Any image/video generation provider.
- Transcription, audio rendering or final MP4 rendering.

### Historical CI evidence

- Main Pages run \`39110571168\` on \`c48dc8c\`: dependency install, tests, build and artifact upload passed; deployment failed with HTTP 404 because GitHub Pages was not enabled.
- Previous code-check run \`39110499408\` on \`6948921\`: typecheck, tests and build passed on the earlier LLM-runtime branch.
- Audit PR #7 checks on commit \`3302ebac\`: install, typecheck, tests and build all passed. Re-check the latest run/commit before merging or deploying.

A successful CI build is not proof of browser behaviour, live authentication, media storage, model access or production rendering.

## B3. Technology and repository structure

### Current stack

| Area | Current technology |
|---|---|
| UI | React 18 |
| Language | TypeScript, strict mode |
| Build/dev | Vite 6 |
| Package manager | Bun 1.4.2 |
| Validation | AJV 2020 + JSON Schema |
| Authentication UI | Clerk React |
| Backend/database | Convex |
| Icons | lucide-react |
| Local persistence | IndexedDB + localStorage for explicit local notes |
| Text inference | Server-side Groq-first adapter; optional paid adapters |
| Optional semantic memory | Supermemory v5 adapter |

### Important scripts

\`\`\`json
{
  "scripts": {
    "dev": "vite --host 0.0.0.0",
    "build": "tsc -b && vite build",
    "typecheck": "tsc -b --noEmit",
    "test": "bun test",
    "convex:codegen": "convex codegen",
    "convex:dev": "convex dev",
    "convex:check": "convex dev --once",
    "data:refresh": "python3 scripts/acquire_knowledge.py"
  }
}
\`\`\`

### Source map — actual current files

#### Application and UI
- \`src/main.tsx\`: React entry point; mounts CloudProvider and App.
- \`src/App.tsx\`: editor shell, import, viewer, timeline, inspector, render modal, agent entry point.
- \`src/components/AgentPanel.tsx\`: agent dialog and edit preview/approval UI.
- \`src/components/AgentPanel.css\`: agent dialog styling.
- \`src/components/AgentStudio.tsx\`: agent overview, knowledge, skills, memory and cloud model UI.
- \`src/components/AgentStudio.css\`: Agent Studio styling.
- \`src/components/CloudCheckpoint.tsx\`: Clerk controls and metadata checkpoint actions.
- \`src/index.css\`, \`src/editor.css\`: application/editor styling.
- The audit PR changes \`src/App.tsx\` to lazy-load AgentPanel/AgentStudio. Confirm that change is present on the branch being used.

#### Project, timeline and local storage
- \`src/lib/project/types.ts\`: canonical Project, Asset, Timeline, Track, TimelineClip, EditingOperation, EditingCommand, ProjectVersion, AuditEvent and StoredEditorState.
- \`src/lib/project/initial.ts\`: initial local project and tracks.
- \`src/lib/project/migrations.ts\`: explicit schema-version gates; unknown versions fail closed.
- \`src/lib/project/validation.ts\`: AJV validation plus project/timeline/asset reference invariants.
- \`src/lib/project/storage.ts\`: IndexedDB database \`kriya-studio\`; stores \`editor-state\` and \`original-media\`.
- \`src/lib/editor/useEditor.ts\`: load/autosave, command dispatch, undo/redo, version snapshots and restore coordination.
- \`src/lib/timeline/commands.ts\`: pure validated editing operations.
- \`src/lib/timeline/commands.test.ts\`: editing command tests.

#### Media
- \`src/lib/media/inspect.ts\`: browser MIME/signature checks and browser metadata extraction.
- \`src/lib/media/previewDuration.ts\`: visible picture-clip preview duration.
- There is no server-side FFprobe, proxy generation, thumbnail service, waveform service or worker renderer in the current tree.

#### Agent and knowledge
- \`src/lib/agent/brain.ts\`: offline retrieval, project summary and structured brain response parsing.
- \`src/lib/agent/local.ts\`: deterministic local edit proposal builder.
- \`src/lib/agent/knowledge.ts\`: bundled record loading and keyword ranking.
- \`src/lib/agent/memory.ts\`: explicit local notes in localStorage.
- \`src/lib/agent/model.ts\`: server-side model protocol requests and structured response validation.
- \`src/lib/agent/providers.ts\`: provider configuration/status and server-only env lookup.
- \`src/lib/agent/supermemory.ts\`: optional explicit-note Supermemory adapter.
- \`src/convex/brain.ts\`: authenticated bounded hosted reasoning action.
- \`src/convex/agentState.ts\`: scoped memory, model status, run activity and quota reservation.
- \`src/convex/agentKnowledge.ts\`: private knowledge import/list/delete/context.
- \`src/convex/memory.ts\`: explicit cloud memory and optional Supermemory sync.

#### Cloud/backend
- \`src/lib/cloud/CloudProvider.tsx\`: conditional Clerk/Convex mounting; local-only mode if public frontend config is absent.
- \`src/lib/cloud/contracts.ts\`: verified workspace requirement, checkpoint validation, revision guard.
- \`src/convex/auth.config.ts\`: Clerk issuer with Convex application ID \`convex\`.
- \`src/convex/schema.ts\`: agentKnowledge, agentMemory, agentBudget, agentRuns, checkpoints.
- \`src/convex/projects.ts\`: authenticated workspace-scoped metadata checkpoint get/save.
- \`src/convex/lib/builders.ts\`: typed Convex public/internal query/mutation/action builders.
- \`convex.json\`: Convex functions directory configuration.

#### Data, schemas and docs
- \`data/agent/providers.json\`: current text-provider registry.
- \`data/agent/skills.json\`: current limited skill list.
- \`data/design/system.json\`: design tokens/sections.
- \`data/knowledge/editor.json\`, \`wikidata.json\`, \`sources.json\`: bundled knowledge and provenance.
- \`schemas/project.schema.json\`, \`timeline.schema.json\`, \`asset.schema.json\`, \`edit-command.schema.json\`, \`audit-event.schema.json\`, \`transcript.schema.json\`, \`provider.schema.json\`, \`rights.schema.json\`, \`consent.schema.json\`, \`generation-job.schema.json\`, \`render-job.schema.json\`, \`brain-response.schema.json\`, \`knowledge-record.schema.json\`.
- There are no current production \`schemas/agent.schema.json\`, \`schemas/tool.schema.json\`, \`schemas/integration.schema.json\`, \`schemas/transcription-job.schema.json\`, or \`schemas/caption-track.schema.json\` in the audited tree. Add them only with the runtime that uses them.

## B4. Current feature truth table

| Capability | Truth | Notes |
|---|---|---|
| Video/image/audio import | Implemented | Browser-side MIME/signature and metadata checks |
| Original media preservation | Implemented locally | Separate IndexedDB store |
| Local project persistence | Implemented | One active local project state per browser profile |
| Multi-track timeline | Implemented foundation | Video/audio/graphics/captions track kinds; current UI and rendering are limited |
| Insert/split/trim/move/ripple-delete/duplicate/delete | Implemented | Validated command layer |
| Speed/transform/opacity/gain/mute | Implemented | Timeline/inspector operations |
| Undo/redo/version history/audit | Implemented | Local history and snapshots |
| Local browser preview | Implemented with limits | Browser playback/MediaRecorder; not authoritative render |
| Project manifest export | Implemented | JSON metadata only; does not package media bytes |
| Offline edit assistant | Implemented | Four exact commands: split at playhead, delete selected, duplicate selected, set selected speed |
| Offline knowledge assistant | Implemented | Keyword retrieval over bundled records; not a general LLM |
| Explicit local memory | Implemented | Up to 12 notes, max 500 characters each |
| Agent Studio UI | Implemented | UI does not imply all creative engines exist |
| Groq hosted reasoning | Code exists; live unverified | Requires live Convex, allowlist and owner Free-plan key |
| OpenAI/Anthropic/Gemini/Grok text adapters | Code exists; disabled by default | Require server-only keys/models and explicit paid-provider switch |
| Clerk authentication | Code exists; live unverified | Needs owner app, JWT template and issuer config |
| Convex checkpoints | Code exists; live unverified | Metadata-only, 750 KB UTF-8 limit, compare-and-swap |
| Private knowledge | Code exists; live unverified | Max 100 records per owner/workspace, 20/import |
| Cloud explicit memory | Code exists; live unverified | Max 12 notes, 500 chars each |
| Supermemory recall | Code exists; live unverified | Only explicit notes are mirrored |
| Cloudflare Pages | Not configured/verified | Recommended host; owner account/project still required |
| Cloudflare R2 media | Not implemented | No signed upload/download path |
| Transcription execution | Not implemented | No live provider/job runtime |
| Transcript editor/captions/SRT/VTT | Not implemented in current tree | Schema names alone are not a feature |
| Image/video generation | Not implemented | No Kling/Seedance/Higgsfield/Krea/FLUX adapters |
| Motion graphics/keyframe render | Not implemented | No animation renderer |
| Audio mix/render/music catalogue/licensing | Not implemented | No production audio pipeline |
| Character generation/continuity | Not implemented | No reference-pack runtime |
| MCP execution | Not implemented | No MCP client/runtime |
| CLI execution | Not implemented | No sandboxed command runtime |
| Durable queue/background workers | Not implemented | No job execution service |
| Authoritative MP4 render | Not implemented | No isolated FFmpeg worker |
| Collaboration/roles | Not implemented | Workspace claim is not a role system |
| Production moderation/classifier | Not implemented | No moderation service |
| Executable agent evaluator | Not implemented | Existing unit tests are not an evaluator runner |

### Important boundaries

- Tabs named Generations, Characters, Graphics, Text, Audio and Effects are navigation/UI, not proof of engines.
- Browser preview export uses browser capabilities and is not a full multitrack render.
- Project manifest export contains metadata/references, not original media bytes.
- Convex checkpoint stores a JSON metadata snapshot only. It does not upload blobs or restore a project automatically.
- Hosted reasoning receives a user-approved question, bounded numeric project summary, relevant knowledge and explicit saved notes. It does not inspect video frames, hear audio, render, transcribe or generate media.
- Hosted reasoning is a bounded single model call, not an autonomous multi-agent loop.
- Cloud provider status is not a live guarantee that provider billing is Free. The user must verify their provider account and quotas.

## B5. Canonical data model and existing edit contract

### Current TypeScript model

The canonical source is \`src/lib/project/types.ts\`. Core structures:

\`\`\`ts
export type TrackKind = "video" | "audio" | "graphics" | "captions";

export interface Project {
  schemaVersion: "1.0.0";
  id: string;
  workspaceId: string;
  name: string;
  createdAt: string;
  updatedAt: string;
  settings: {
    width: number;
    height: number;
    fps: number;
    sampleRate: number;
    colorSpace: "rec709";
  };
  timelineId: string;
  activeVersion: number;
}

export interface TimelineClip {
  id: string;
  assetId: string;
  timelineStartMs: number;
  sourceStartMs: number;
  sourceDurationMs: number;
  durationMs: number;
  speed: number;
  opacity: number;
  gain: number;
  muted: boolean;
  transform: {
    x: number;
    y: number;
    scaleX: number;
    scaleY: number;
    rotation: number;
  };
  effects: unknown[];
  keyframes: unknown[];
}

export interface Timeline {
  schemaVersion: "1.0.0";
  id: string;
  projectId: string;
  version: number;
  timebase: { fps: number };
  durationMs: number;
  tracks: Track[];
}

export type EditingOperation =
  | { op: "timeline.insert"; args: { trackId: string; assetId: string; atMs: number } }
  | { op: "timeline.split"; args: { clipId: string; atMs: number } }
  | { op: "timeline.trim"; args: { clipId: string; edge: "start" | "end"; toMs: number } }
  | { op: "timeline.move"; args: { clipId: string; trackId: string; toMs: number } }
  | { op: "timeline.rippleDelete"; args: { trackIds: string[]; startMs: number; endMs: number; preserveSync: boolean } }
  | { op: "timeline.duplicate"; args: { clipId: string; toMs?: number } }
  | { op: "timeline.delete"; args: { clipId: string } }
  | { op: "timeline.setSpeed"; args: { clipId: string; speed: number } }
  | { op: "timeline.transform"; args: { clipId: string; transform: Partial<Transform> } }
  | { op: "timeline.setOpacity"; args: { clipId: string; opacity: number } }
  | { op: "audio.setGain"; args: { clipId: string; gain: number; muted?: boolean }>;

export type EditingCommand = EditingOperation & {
  commandId: string;
  projectId: string;
  timelineVersion: number;
};
\`\`\`

The actual file contains additional types and helper functions; inspect it before editing.

### Existing local IndexedDB stores

- Database: \`kriya-studio\`
- Version: \`1\`
- Store \`editor-state\`: key \`active\`, stores the active \`StoredEditorState\`.
- Store \`original-media\`: stores original Blob objects by storage key.

The current store is intentionally simple and local. A multi-project library, quota manager, media index, cloud cache and migration strategy remain future work.

### Existing timeline command flow

\`\`\`ts
const command = createEditingCommand(state.timeline, operation);
const result = applyEditingCommand(
  state.timeline,
  command,
  state.assets,
  {
    commandId: command.commandId,
    projectId: command.projectId,
    timelineVersion: command.timelineVersion,
  }
);
// Only dispatch after validation and, for agent proposals, explicit user approval.
editor.dispatch(command);
\`\`\`

Do not mutate clips or source files directly in React components or agent code.

## B6. Agent brain, provider and memory details

### Offline mode

- \`src/lib/agent/knowledge.ts\` loads bundled JSON records.
- Retrieval uses deterministic token matching: title/tags receive higher weight than body matches.
- \`src/lib/agent/local.ts\` supports four explicit command patterns only.
- Local memory uses localStorage key \`kriya-agent-memory:<projectId>\`.
- Up to 12 notes, each 1–500 characters.
- Offline mode must remain usable when every external service is disabled.

### Hosted model path

- Frontend asks Convex action \`brain:ask\`.
- User must be authenticated with a verified organization/workspace claim.
- User explicitly consents to sending the question and bounded context.
- Subject must be in server-side \`AGENT_ALLOWED_SUBJECTS\`.
- Provider must be configured server-side.
- Convex reserves quota before the model call.
- Model context includes question, numeric project summary, up to four relevant knowledge records and up to twelve explicit memory notes.
- Structured response is parsed/validated.
- A suggestion does not mutate the project. The local editor preview and Apply action remain separate.

Current in-code quotas in \`src/convex/agentState.ts\`:
- Global: 50 requests/day and 6/minute.
- Per user: 20 requests/day and 3/minute.
- Run activity is bounded; up to the most recent 100 records per user/workspace are retained by the reserve path.
- Questions/answers are not persisted in the activity record.
- Failed calls can consume a reservation; do not assume failed attempts are free.

### Providers

Current provider IDs:
- \`groq\`: server-side OpenAI-compatible endpoint; default model \`openai/gpt-oss-20b\`; marked free-first.
- \`openai\`, \`anthropic\`, \`gemini\`, \`grok\`: optional adapters; paid-provider kill switch required.

Provider env variables are server-only:
- \`GROQ_API_KEY\`
- \`GROQ_FREE_PLAN_CONFIRMED=true\`
- \`AGENT_ALLOWED_SUBJECTS\`
- \`KRIYA_ENABLE_PAID_PROVIDERS=true\` only if the owner knowingly enables paid providers.
- \`OPENAI_API_KEY\` + \`OPENAI_MODEL\`
- \`ANTHROPIC_API_KEY\` + \`ANTHROPIC_MODEL\`
- \`GEMINI_API_KEY\` + \`GEMINI_MODEL\`
- \`XAI_API_KEY\` + \`XAI_MODEL\`

The code's \`GROQ_FREE_PLAN_CONFIRMED=true\` flag is an owner acknowledgement, not an API that proves billing status.

### Knowledge and Supermemory

- Public bundled knowledge is static frontend data. Do not put private documents in \`data/knowledge/\`.
- Private knowledge is stored in Convex with workspace and owner scope.
- Import limit: 1–20 records per request; 100 records per user/workspace; each body up to 2,000 characters; tags up to 12; HTTPS URL is stored as reference and never fetched.
- Only user-saved notes are mirrored to optional Supermemory.
- Supermemory namespace is derived from a SHA-256 hash of workspace ID + owner subject.
- Optional key: \`SUPERMEMORY_API_KEY\`, server-side only.
- Deleting a memory must remove the external record where one exists and then delete the Convex row. External service processing may be asynchronous; verify deletion semantics with live API.

## B7. Clerk and Convex configuration

### Frontend public configuration

Current \`.env.example\` contains:

\`\`\`dotenv
VITE_CLERK_PUBLISHABLE_KEY=
VITE_CONVEX_URL=
CONVEX_DEPLOYMENT=
\`\`\`

- \`VITE_CLERK_PUBLISHABLE_KEY\`: Clerk publishable key; public frontend build-time configuration.
- \`VITE_CONVEX_URL\`: URL for the matching Convex deployment; public frontend build-time configuration.
- \`CONVEX_DEPLOYMENT\`: Convex CLI deployment selector in ignored local environment; not a frontend secret.

### Convex deployment configuration

Set in the Convex deployment environment, never in Vite frontend variables:

\`\`\`dotenv
CLERK_JWT_ISSUER_DOMAIN=
GROQ_API_KEY=
GROQ_FREE_PLAN_CONFIRMED=true
AGENT_ALLOWED_SUBJECTS=
SUPERMEMORY_API_KEY=
KRIYA_ENABLE_PAID_PROVIDERS=false
# Optional paid adapters, leave unset for zero-spend:
OPENAI_API_KEY=
OPENAI_MODEL=
ANTHROPIC_API_KEY=
ANTHROPIC_MODEL=
GEMINI_API_KEY=
GEMINI_MODEL=
XAI_API_KEY=
XAI_MODEL=
\`\`\`

Do not commit real values. Do not send keys in chat. Use the provider dashboard/Convex deployment environment.

### Clerk JWT template

Create a Clerk development app with Organizations enabled. Create a JWT template named exactly \`convex\`. It must issue the Convex audience and trusted active organization claim:

\`\`\`json
{
  "aud": "convex",
  "workspaceId": "{{org.id}}"
}
\`\`\`

The Convex auth provider uses application ID \`convex\` and the matching Clerk issuer domain. The backend requires \`workspaceId\` to be an \`org_...\` value. The workspace ID must come from verified identity, not a user-supplied request argument.

### Cloud checkpoint behaviour

- \`projects:get\` and \`projects:save\` are workspace scoped.
- Save validates the stored editor state and workspace/project references.
- Save uses a server revision with compare-and-swap.
- Current checkpoint maximum is 750,000 UTF-8 bytes.
- One latest checkpoint per workspace/project key.
- Download is for inspection; it does not silently replace local state.
- Original media remains local; checkpoint does not upload media.
- All organization members with a valid claim currently share the development workspace. There is no granular role model.

### Owner live-acceptance checklist

- [ ] Convex cloud development deployment created.
- [ ] Clerk development app and Organizations enabled.
- [ ] JWT template named \`convex\` created with correct audience and \`workspaceId\` claim.
- [ ] \`CLERK_JWT_ISSUER_DOMAIN\` set on the same Convex deployment.
- [ ] \`VITE_CLERK_PUBLISHABLE_KEY\` and \`VITE_CONVEX_URL\` set in frontend environment.
- [ ] Sign in and select/create organization.
- [ ] Cloud checkpoint buttons become available only after Convex auth is ready.
- [ ] Save a small project checkpoint and inspect revision.
- [ ] Reload and check cloud; inspect downloaded metadata.
- [ ] Test stale revision conflict with two tabs.
- [ ] Test a different organization cannot read the first workspace's checkpoint.
- [ ] Test signed-out and no-organization requests fail closed.
- [ ] Remove frontend cloud config and verify local-only editor still works.

## B8. Free-first infrastructure decision

### Recommended starting stack

| Layer | Candidate | Why | Boundary |
|---|---|---|---|
| Frontend hosting | Cloudflare Pages | Static React/Vite hosting; compatible with commercial direction | Free build/file limits; user must connect project |
| Lightweight API | Cloudflare Workers | Small request validation, signing and job dispatch | Not a long-running video render host |
| Private media | Cloudflare R2 | Object storage with free allowance | Quota/operations limits; signed access still needs code |
| Metadata/auth | Existing Convex + Clerk | Already implemented in code | Owner deployment and live verification required |
| Text reasoning | Groq Free | Existing adapter; cloud inference | Model-specific quotas and account eligibility; not unlimited |
| Semantic memory | Supermemory optional | Existing explicit-note adapter | Optional account/key; not required for local use |
| Transcription | Whisper/faster-whisper or a provider adapter | Open-source baseline and replaceable API option | Compute is not free just because code is open-source |
| Media tools | FFmpeg | Mature media processing toolkit | LGPL/GPL build and codec licensing must be reviewed |
| GPU experiments | Hugging Face Spaces | Prototype/demo only | Free CPU is limited/sleeps; GPU is metered |
| Database alternative | Supabase/Postgres only if justified | Potential relational/RLS use cases | No migration until a measured need exists |

Free tiers change. Before enabling a service, re-check its official pricing, quotas, commercial terms, regions and acceptable-use policy.

### Cost guardrails

- Default paid-provider switch is false/unset.
- Never auto-fallback from a free provider to a paid provider.
- Every cost-bearing action must show provider, model, estimated cost/credits, and whether the estimate is exact or approximate.
- Require user approval before job submission.
- Enforce per-user, per-workspace and deployment quotas.
- Set maximum input bytes, duration, resolution, output duration and concurrent jobs.
- Record provider job ID and receipt; do not invent a charge or refund amount.
- Make retries idempotent. If submission outcome is ambiguous, reconcile before resubmitting.
- Expose a hard disable switch for every provider.

## B9. Five-stage implementation roadmap

### STAGE 1 — Stability, live cloud identity and private media

**Goal:** Make the existing editor reliable and establish a real, private cloud media foundation without rebuilding the editor.

#### 1.1 Baseline and performance
- [x] Audit current source and docs.
- [x] Add lazy loading for AgentPanel/AgentStudio on the audit branch.
- [ ] Confirm the lazy-load split in the production bundle report.
- [ ] Add route/component error boundary for agent lazy-load failure.
- [ ] Complete manual browser QA in Chrome/Edge/Safari where available.
- [ ] Test import of supported video/audio/image formats and clear rejection of malformed/unsupported files.
- [ ] Test large media and low-storage warnings.
- [ ] Verify original bytes remain unchanged after every edit.
- [ ] Test timeline commands, locked tracks, stale commands, undo/redo, version restore.
- [ ] Test reload/autosave and export of project manifest.
- [ ] Add VFR/CFR audio-sync regression fixtures where licensing permits.

#### 1.2 Cloudflare Pages
- Create Cloudflare Pages project connected to GitHub repository.
- Build command: \`bun install --frozen-lockfile && bun run build\`.
- Output directory: \`dist\`.
- Root base path: \`/\`.
- Add only public frontend variables to Pages build environment: \`VITE_CLERK_PUBLISHABLE_KEY\`, \`VITE_CONVEX_URL\`.
- Verify deployed frontend URL, HTTPS, SPA fallback, reload routing, browser console and static assets.
- Do not use GitHub Pages as free commercial SaaS hosting. Existing Pages workflow is only a non-commercial demo path and its prior deployment failed because Pages was disabled.

#### 1.3 Private R2 media storage — proposed, not implemented
Design and implement the full signed upload/download path before calling cloud media functional.

Required flow:
1. User signs in through Clerk and selects an organization.
2. Frontend requests an upload intent with project ID, file name, MIME type, size and optional SHA-256.
3. Server verifies Clerk JWT issuer/audience, subject and active organization claim.
4. Server checks that the authenticated owner may write to the requested project.
5. Server checks MIME allowlist, byte limit, project quota and upload concurrency.
6. Server generates a random object key. Never use a user-provided path as the storage key.
7. Server returns a short-lived signed upload URL and the exact required headers.
8. Browser uploads directly to R2.
9. Browser finalizes the upload with the upload intent ID and object ETag/checksum.
10. Server verifies the upload/object metadata against the intent and records the Asset row.
11. Download requests repeat the auth/ownership check and receive a short-lived signed GET URL.
12. Original object is immutable; proxies/thumbnails/transcodes use separate derived object keys and provenance.

Suggested object-key format:
\`\`\`text
workspaces/{workspaceId}/projects/{projectId}/assets/{assetId}/original/{randomObjectId}
workspaces/{workspaceId}/projects/{projectId}/assets/{assetId}/derived/{derivativeId}/{variant}
\`\`\`

Never accept an arbitrary object key from a browser without checking it belongs to the authenticated workspace/project/asset.

Suggested Convex asset metadata (future schema, not current schema):
\`\`\`ts
type CloudAssetStatus = "pending_upload" | "uploaded" | "processing" | "ready" | "failed" | "deleted";

interface CloudAssetRecord {
  workspaceId: string;
  owner: string;
  projectId: string;
  assetId: string;
  objectKey: string;
  originalObjectKey: string;
  fileName: string;
  mimeType: string;
  byteSize: number;
  sha256?: string;
  status: CloudAssetStatus;
  createdAt: number;
  updatedAt: number;
  deletedAt?: number;
}
\`\`\`

The implementation must also define:
- Upload intent expiry.
- Single-part vs multipart threshold.
- Multipart completion/abort cleanup.
- R2 CORS for exact frontend origins only.
- Allowed content types and maximum size.
- Checksum verification.
- Signed URL TTL.
- Quota reservation/reconciliation.
- Orphan object cleanup.
- Delete semantics and retention.
- Audit events without signed URLs or secrets.
- Cross-workspace denial tests.
- Rate limiting and replay prevention.

Do not store R2 secret access keys in frontend env or Convex public data. Use server-side Worker secrets or another secure server-side signing service.

#### 1.4 Stage 1 acceptance
- Local-only mode still works with all cloud variables removed.
- Authenticated user can upload/download their own media.
- Different user/workspace cannot obtain another workspace's signed URL.
- Expired/replayed upload intents fail.
- Browser cannot choose arbitrary R2 keys.
- Upload finalization verifies size/type/checksum where supported.
- Original media bytes remain unchanged.
- Cloud metadata references exact original object and provenance.
- Cloud storage quotas are enforced and visible.
- No R2 code is marked complete until tested against a real bucket.

### STAGE 2 — Transcription, captions and audio

**Goal:** Create a useful transcript-to-edit workflow before adding more generation providers.

#### 2.1 Start with manual caption import/export
- Implement SRT and WebVTT parsers first; these require no hosted model.
- Add transcript/caption TypeScript types and JSON Schemas together.
- Validate cue ordering, timestamp format, language tag, text length and track ownership.
- Add transcript import, search, correction, speaker labels and cue timing controls.
- Add SRT/VTT export with deterministic formatting.
- Keep captions editable on a captions track.
- Remap captions after timeline splits, trims, ripple deletes and speed changes.
- Preserve source timestamps separately from timeline timestamps.

#### 2.2 Add transcription provider behind a server-side adapter
Proposed interface:
\`\`\`ts
export interface TranscriptionRequest {
  assetId: string;
  objectKey: string;
  language?: string;
  diarization: boolean;
  wordTimestamps: boolean;
  idempotencyKey: string;
}

export interface TranscriptionWord {
  text: string;
  startMs: number;
  endMs: number;
  confidence?: number;
  speakerId?: string;
}

export interface TranscriptionResult {
  language: string;
  words: TranscriptionWord[];
  provider: string;
  model: string;
  providerJobId?: string;
  sourceAssetId: string;
}
\`\`\`

The adapter must declare word timestamp, diarization, language, file size, duration, format and region support. Never assume every provider supports every capability.

#### 2.3 Audio editing
- Add waveform/proxy generation in worker, not in the main UI thread.
- Add clip gain and mute (current timeline model already has gain/muted fields).
- Add fades/keyframes only after defining a stable automation schema.
- Add audio mixing and render tests with sample-rate/channel handling.
- Add loudness measurement and peak clipping warnings.
- Add explicit audio source/licence metadata for imported music and SFX.

#### 2.4 Stage 2 acceptance
- Parse valid/invalid SRT and VTT.
- Export/import round trip without losing cue timing or text.
- Manual transcript correction persists and is versioned.
- Captions remain aligned after split/trim/ripple delete.
- Word timestamps and speaker IDs are retained if provider returns them.
- Provider 429, timeout, malformed response and unsupported format fail safely.
- User can cancel a transcription job if provider supports cancellation.
- No raw audio or transcript is sent to an external service without explicit consent.

### STAGE 3 — Generation providers and durable jobs

**Goal:** Integrate one verified provider at a time, with no surprise costs.

#### 3.1 Provider adapter contract

Use an interface like the following as a future contract; do not imply it already exists:

\`\`\`ts
export type ProviderCapability =
  | "text-to-image"
  | "image-to-image"
  | "text-to-video"
  | "image-to-video"
  | "video-to-video"
  | "speech-to-text"
  | "text-to-speech"
  | "music-generation"
  | "upscale"
  | "background-removal";

export interface ProviderDescriptor {
  id: string;
  label: string;
  capabilities: ProviderCapability[];
  freeTier: "free" | "limited" | "trial" | "paid" | "unknown";
  pricingUrl: string;
  termsUrl: string;
  commercialUse: "allowed" | "restricted" | "unknown";
  region?: string;
  verifiedAt: string;
}

export interface GenerationInput {
  projectId: string;
  workspaceId: string;
  capability: ProviderCapability;
  prompt: string;
  inputAssetIds: string[];
  options: Record<string, unknown>;
  idempotencyKey: string;
  approvalId: string;
}

export interface ProviderEstimate {
  currency: string;
  amount: number | null;
  credits?: number | null;
  basis: "exact" | "estimate" | "unknown";
  explanation: string;
}

export interface ProviderSubmission {
  providerJobId: string;
  status: "queued" | "running" | "succeeded" | "failed";
  result?: unknown;
}

export interface MediaProviderAdapter {
  descriptor: ProviderDescriptor;
  estimate(input: GenerationInput): Promise<ProviderEstimate>;
  submit(input: GenerationInput): Promise<ProviderSubmission>;
  getStatus(providerJobId: string): Promise<ProviderSubmission>;
  cancel?(providerJobId: string): Promise<void>;
  verifyWebhook?(headers: Headers, rawBody: string): Promise<boolean>;
}
\`\`\`

Each provider adapter must:
- Validate input/output schemas.
- Validate supported capability and options.
- Keep API credentials server-side.
- Return provider job ID and status.
- Set request timeout.
- Use idempotency when supported.
- Verify webhook signatures.
- Record provider/model/version/input provenance.
- Return safe errors without raw secrets/provider payloads.
- Declare pricing, free/paid status, quotas, commercial rights and terms.
- Never auto-fallback to a paid provider.

Start with one task and one provider, not all vendors simultaneously. Kling, Seedance, Higgsfield, Krea, FLUX and any future provider must each have a verified API, pricing, terms, capability and working integration before appearing as enabled.

#### 3.2 Durable job contract

Future job states:
\`\`\`ts
export type JobStatus =
  | "draft"
  | "awaiting_approval"
  | "queued"
  | "submitting"
  | "running"
  | "reconciling"
  | "succeeded"
  | "failed"
  | "cancel_requested"
  | "cancelled"
  | "expired";

export interface MediaJob {
  id: string;
  workspaceId: string;
  owner: string;
  projectId: string;
  kind: "generation" | "transcription" | "proxy" | "render";
  providerId: string;
  modelId: string;
  capability: string;
  inputAssetIds: string[];
  inputHash: string;
  idempotencyKey: string;
  approvalId: string | null;
  estimatedCost: ProviderEstimate | null;
  actualCost: ProviderEstimate | null;
  status: JobStatus;
  providerJobId: string | null;
  outputAssetIds: string[];
  progress: number | null;
  errorCode: string | null;
  createdAt: number;
  updatedAt: number;
}
\`\`\`

State transitions must be validated server-side. Do not allow a browser to set a job to \`succeeded\`. The server/worker must verify provider completion and output assets.

Required behaviours:
- Unique idempotency key per owner/workspace/task input.
- Queue reservation and bounded concurrency.
- Submission receipt and provider job ID.
- Polling/webhook reconciliation.
- Retry policy by safe error class.
- No automatic retry for ambiguous paid submission.
- Cancellation state and provider cancellation when supported.
- Stale job cleanup and orphan output cleanup.
- Per-user/workspace/deployment quotas.
- Provider estimated/actual cost and credit reconciliation.
- Audit log for submit, approve, cancel, complete and fail.
- User-visible job progress and safe error details.

### STAGE 4 — Motion, music and character workflows

#### 4.1 Motion graphics
- Start with editable title, lower-third, text and shape primitives.
- Define a versioned keyframe schema for transform, opacity, scale, position and supported easing.
- Define timebase/frame-rate conversion rules.
- Render previews deterministically.
- Keep templates editable; do not flatten them prematurely.
- Add accessibility controls for text contrast, size and reduced motion.

#### 4.2 Music and sound
- Support user-owned uploads and explicitly licensed catalog assets.
- Store source, licence, rights holder, attribution, territory, permitted use, expiry and evidence URL.
- Do not scrape or rehost streaming-platform audio.
- Do not claim that a platform subscription grants rights to use a track in a commercial KRIYA export.
- Show attribution/rights warnings at export.
- Keep music generation behind an explicitly priced provider adapter if a no-cost API cannot be verified.

#### 4.3 Character consistency
- Create a character reference pack containing creator-owned or explicitly consented reference images, descriptors, allowed variations, identity anchors and provenance.
- Link each generation job to the reference assets used.
- Offer side-by-side review; do not promise perfect identity consistency.
- Add deletion, retention and consent expiry workflows.
- Adult workflows require documented subject consent, age verification and compliance with provider/platform rules. Block underage or uncertain-age subjects and non-consensual intimate imagery.

### STAGE 5 — Authoritative rendering, safety and release

**Goal:** Deliver a real, reproducible media output.

- Build an isolated FFmpeg render worker with pinned binary/version and explicit enabled codecs/filters.
- Use immutable source and derived assets.
- Generate a render manifest from the validated project/timeline snapshot.
- Validate all referenced assets, rights, fonts, codecs, transitions, effects and caption inputs before rendering.
- Run preflight and fail closed for missing/unsupported inputs.
- Render to a new object key; never overwrite originals.
- Verify output duration, frame rate, resolution, codecs, audio channels/sample rate, caption timing and checksum.
- Generate thumbnail and technical metadata as separate derived assets.
- Store render logs without secrets or private prompts beyond required provenance.
- Provide cancellation, retry, progress, quota and retention controls.
- Compare representative preview frames with render output.
- Test CFR and VFR source clips and audio sync.
- Add backups, restore tests, tenant isolation tests, observability and incident runbook.
- Add an executable regression evaluator that runs actual prompts/cases and records expected outcomes. A static JSON test corpus is not an evaluator.

No final MP4 capability is complete until real output files are generated and verified end-to-end.

## B10. Future agent / skill / tool / integration contracts

Do not create unused registry files merely to make the folder look complete. When the runtime is ready, add the following contracts together with implementation and tests.

### Agent definition
\`\`\`ts
interface AgentDefinition {
  id: string;
  version: string;
  name: string;
  role: string;
  goal: string;
  capabilities: string[];
  allowedToolIds: string[];
  providerPolicy: string[];
  memoryScope: "none" | "project" | "workspace" | "user";
  permission: "read" | "edit" | "external_action";
  approvalClass: "none" | "user" | "owner";
  timeoutMs: number;
  maxSteps: number;
  maxTokens: number;
  enabled: boolean;
}
\`\`\`

### Skill definition
\`\`\`ts
interface SkillDefinition {
  id: string;
  version: string;
  description: string;
  inputSchema: string;
  outputSchema: string;
  requiredCapabilities: string[];
  permissions: string[];
  approvalClass: "none" | "user" | "owner";
  costClass: "free" | "quota" | "paid" | "unknown";
  reversible: boolean;
  timeoutMs: number;
  enabled: boolean;
}
\`\`\`

### Tool definition
\`\`\`ts
interface ToolDefinition {
  id: string;
  version: string;
  implementation: string;
  inputSchema: string;
  outputSchema: string;
  permission: "read" | "write" | "external_action";
  risk: "low" | "medium" | "high";
  approvalClass: "none" | "user" | "owner";
  costClass: "free" | "quota" | "paid" | "unknown";
  idempotent: boolean;
  timeoutMs: number;
  maxInputBytes: number;
  maxOutputBytes: number;
  auditEvent: string;
  enabled: boolean;
}
\`\`\`

### Integration definition
\`\`\`ts
interface IntegrationDefinition {
  id: string;
  protocol: "https-api" | "mcp";
  transport?: "streamable-http" | "stdio";
  endpointOrServerId: string;
  allowedMethodsOrTools: string[];
  secretRef?: string;
  scopes: string[];
  timeoutMs: number;
  rateLimitPerMinute: number;
  sandboxProfile: string;
  approvalClass: "none" | "user" | "owner";
  enabled: boolean;
}
\`\`\`

Future data files, when actually consumed:
- \`data/agent/agents.json\`
- Expanded \`data/agent/skills.json\`
- \`data/agent/tools.json\`
- \`data/agent/integrations.json\`
- \`data/agent/policies.json\`
- \`schemas/agent.schema.json\`
- \`schemas/skill.schema.json\`
- \`schemas/tool.schema.json\`
- \`schemas/integration.schema.json\`
- \`schemas/transcription-job.schema.json\`
- \`schemas/caption-track.schema.json\`

## B11. Security, privacy, rights and audit requirements

### Authentication and tenancy
- Verify Clerk JWT on every cloud action.
- Workspace ID comes only from verified organization claim.
- Every private query and mutation includes both workspace and owner checks as appropriate.
- Never rely on frontend hiding buttons as authorization.
- Add negative tests for missing identity, malformed claims, switched workspace and forged IDs.

### Secrets
- Frontend: only publishable Clerk key and Convex URL.
- Server: model keys, Supermemory key, R2 credentials, webhook secrets.
- Do not log raw request headers, auth tokens, signed URLs or provider response bodies.
- Rotate leaked credentials immediately; removing them from the latest file does not remove Git history.

### User data and model consent
- Tell users what project summary, question, private knowledge and memory will be sent.
- Only send data necessary for the selected operation.
- Keep model run activity metadata-only.
- Provide explicit memory and private-knowledge deletion.
- Treat external provider retention as separate from KRIYA storage.
- Do not silently upload media or private context.

### Copyright and rights
- Publicly accessible media is not automatically reusable.
- Each music, image, font, video and character reference must have a rights basis.
- Store source URL, creator/rights holder, licence, attribution, territory, expiry and allowed use where relevant.
- Rights checks must be part of generation and export preflight.
- Keep user-owned assets distinct from third-party licensed assets.

### Agent safety
- LLM output is untrusted.
- Parse against JSON Schema.
- Map output to known typed commands.
- Show preview and impact.
- Require explicit approval for mutations and external actions.
- No arbitrary code execution.
- All tool calls are permission-scoped, idempotent where possible, time-bounded and audited.

## B12. Quality assurance and Definition of Done

### Automated checks
Run from repo root:
\`\`\`sh
bun install --frozen-lockfile
bun run typecheck
bun test
bun run build
\`\`\`

### Timeline tests
- [ ] Insert asset into compatible track.
- [ ] Reject foreign-workspace/project asset.
- [ ] Split at frame boundary.
- [ ] Reject split outside clip.
- [ ] Trim both edges within source bounds.
- [ ] Move clip across compatible tracks.
- [ ] Ripple delete with sync preservation.
- [ ] Reject locked track edits.
- [ ] Reject stale timeline version.
- [ ] Undo/redo 50+ commands.
- [ ] Restore old version while monotonically advancing active version.
- [ ] Preserve original media bytes.
- [ ] Validate all clip-to-asset references.

### Media tests
- [ ] Valid video, audio and image imports.
- [ ] Invalid extension/signature mismatch.
- [ ] Unsupported codec error is understandable.
- [ ] Large file and quota failure.
- [ ] Reload and media persistence.
- [ ] CFR/VFR test clips.
- [ ] Preview/export audio sync.
- [ ] Browser memory and long timeline test.

### Cloud tests
- [ ] No env => local-only editor still works.
- [ ] Valid Clerk user/org can access only own workspace.
- [ ] Signed-out request rejected.
- [ ] Missing/forged workspace claim rejected.
- [ ] Two users in different workspaces cannot access same project checkpoint.
- [ ] Two tabs saving same revision => second gets conflict.
- [ ] Expired signed media URL rejected.
- [ ] Upload intent replay rejected.
- [ ] Arbitrary object key denied.
- [ ] Oversize/mismatched MIME/checksum denied.
- [ ] Orphan object cleanup works.

### Provider/job tests
- [ ] Disabled provider cannot be called.
- [ ] Free-only mode never falls back to paid.
- [ ] Cost estimate appears before approval.
- [ ] Duplicate idempotency key does not launch duplicate provider job.
- [ ] Provider 429, timeout and malformed response handled.
- [ ] Webhook signature checked and replay rejected.
- [ ] Ambiguous paid submission reconciled before retry.
- [ ] Cancellation state behaves correctly.
- [ ] Job output provenance references input assets/provider/model.
- [ ] Per-user/workspace/deployment quota enforced.

### Transcript/render tests
- [ ] SRT/VTT parser and exporter round trip.
- [ ] Cue order/timestamp validation.
- [ ] Captions remap after timeline edits.
- [ ] Word-level timestamp and speaker retention.
- [ ] Render output technical metadata verified.
- [ ] Video/audio duration and sync verified.
- [ ] Rights/consent preflight fails closed.

### Release checklist
- [ ] All CI checks pass on exact PR head.
- [ ] Browser QA completed.
- [ ] Auth and storage live tests completed.
- [ ] No secrets in diff or history.
- [ ] Docs reflect actual source.
- [ ] Costs/free-tier terms checked.
- [ ] Backups and restore test documented.
- [ ] Rollback plan documented.
- [ ] User-facing limitations disclosed.

## B13. Runbook and commands

### Local development
\`\`\`sh
bun install --frozen-lockfile
bun run dev
\`\`\`

### Quality checks
\`\`\`sh
bun run typecheck
bun test
bun run build
\`\`\`

### Convex development
\`\`\`sh
bun run convex:dev
bun run convex:check
bun run convex:codegen
\`\`\`

Do not run deployment commands against production until the user confirms the target and the environment is reviewed.

### Knowledge refresh
\`\`\`sh
python3 --version
bun run data:refresh
bun test
bun run build
\`\`\`

Review the resulting knowledge changes, source revisions, licences and hashes before committing.

### Git workflow
\`\`\`sh
git status --short --branch
git fetch origin
git switch -c codex/<task-name>
git log -1 --oneline
# make a focused change
bun install --frozen-lockfile
bun run typecheck
bun test
bun run build
git diff --check
git diff --stat
git status --short
\`\`\`

Do not include \`.env\`, \`.env.local\`, API keys, generated media, user uploads, private knowledge or provider credentials in commits.

## B14. Known deployment situation

- Cloudflare Pages is the recommended frontend host for the intended commercial SaaS direction.
- Build command: \`bun install --frozen-lockfile && bun run build\`.
- Output directory: \`dist\`.
- Root deployment base path: \`/\`.
- Public build variables only: \`VITE_CLERK_PUBLISHABLE_KEY\`, \`VITE_CONVEX_URL\`.
- Convex deploys separately; the frontend host does not deploy Convex functions.
- R2 media storage requires a separate implementation and bucket.
- GitHub Pages is not the recommended host for a commercial SaaS. The prior main Pages workflow failed because Pages was disabled. Do not describe it as a live deployment.
- A Freebuff preview is a temporary hosted workspace preview, not a persistent production deployment.

## B15. Current owner actions and blockers

These tasks require access to the user's own accounts or an explicit decision:

1. Connect repository to Cloudflare Pages and verify the deployed frontend.
2. Configure the existing Clerk development app and Convex cloud development deployment.
3. Set the Clerk JWT template and environment variables in the correct dashboards.
4. Confirm Groq account is still on Free plan before adding the server-side key.
5. Decide whether Supermemory is needed; it is optional.
6. Create an R2 bucket only when the upload/download code path is ready.
7. Approve any paid provider only after current pricing, commercial terms, API access and free quota have been checked.
8. Decide the code licence before publishing/reusing KRIYA externally; the repository had no LICENSE file in the audit baseline.

Never ask the user to paste API secrets into the chat. Give step-by-step dashboard instructions and use secret-management UIs.

## B16. Decisions that must not be silently reversed

- Keep KRIYA as the product name.
- Preserve the current React/Vite/Bun stack unless a measured requirement says otherwise.
- Preserve canonical project/timeline contracts.
- Preserve local-first mode when cloud is unavailable.
- Keep source media immutable.
- Keep the user's free-first/no-paid-by-default requirement.
- Prefer Cloudflare Pages/R2/Workers for the Cloudflare-first path, but verify quotas.
- Keep Convex + Clerk rather than migrating without evidence.
- Keep Groq hosted reasoning optional and server-side.
- Do not create prompt packs or large unused registry files in the repository unless they are explicitly required.
- Do not claim production-ready generation, transcription, rendering, MCP, CLI or cloud media until implemented and tested.

---

# PART C — HANDOVER NOTE FOR THE NEXT AGENT

## C1. Start here

You are taking over KRIYA from the current repository state. Your first task is not to rebuild the app. It is to inspect the current branch and continue Stage 1 without breaking the local editor.

Read this document, then \`AGENTS.md\`, then the specific source files for the task. Confirm whether PR #7 has been merged and whether the master handover is on \`main\`. Do not use the historical baseline SHA as the current HEAD without checking.

## C2. First recommended implementation task

**Implement and test Stage 1.3: private Cloudflare R2 media storage with authenticated upload intents and signed downloads.**

Why this is next:
- The current editor already has a local media/project model.
- Convex checkpoints store metadata only.
- Cross-device editing is not possible until media bytes have a secure cloud storage path.
- R2 is a plausible free-first object storage candidate.
- This creates a foundation for transcription, generation outputs, proxies and final renders.

Do not start with Kling/Seedance/Higgsfield integration. Without secure media storage and a durable job model, those integrations will create isolated demo calls rather than a reliable product workflow.

### Scope for that task
1. Write a design note with threat model and data flow.
2. Choose whether the signed URL service is a Cloudflare Worker or a Convex action that brokers signing; justify the choice.
3. Add a private R2 bucket and exact CORS configuration only after user account setup.
4. Add authenticated upload-intent and finalize endpoints.
5. Add asset metadata schema and workspace/owner checks.
6. Add browser upload/download UI while preserving local-only fallback.
7. Add expiry, size, MIME, checksum, quota, idempotency and orphan cleanup.
8. Add tests for cross-tenant access, invalid keys, expired intents, replay, oversize payloads and failed uploads.
9. Update docs and environment examples.
10. Run CI and verify against a real R2 bucket before claiming it works.

### Do not do in this task
- Do not add media generation.
- Do not add transcription.
- Do not add FFmpeg worker rendering.
- Do not migrate databases.
- Do not add arbitrary MCP/CLI execution.
- Do not enable paid billing.
- Do not claim multi-user collaboration or granular roles.

## C3. Final handover statement

At the audited baseline, KRIYA is a local-first structured editor with an offline deterministic assistant and optional cloud text reasoning/metadata code. The current codebase is a foundation, not the finished generative video platform. The safest path is to preserve the editor, finish authentication and private cloud media first, then add transcription, one generation provider at a time, motion/music/character workflows, and finally a real render worker.

**Every future handover must update this document when the source tree materially changes. Keep the feature truth table honest.**
