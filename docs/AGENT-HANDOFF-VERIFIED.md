# KRIYA — Verified Agent Handoff (3 December 2026)

> **This file supersedes the older inventory in this document.** The previous handoff described transcription, provider, security, evaluator, and render modules that are not present in the current main tree. Do not assume those files exist. The evidence-based audit is in [REPOSITORY-AUDIT.md](./REPOSITORY-AUDIT.md).

## Repository facts

- Repository: https://github.com/Maksmit0611/KRIYA
- Default branch at audit: \`main\`
- Audited HEAD: \`c48dc8ceb04c095f6580ab1111f6471ad2f7bb07\`
- Stack: React 18, TypeScript, Vite, Bun 1.4.2, Convex, Clerk, AJV.
- 84 tracked files at the audited main commit.
- Main is the source of truth. The audit branch contains documentation and registry improvements only; do not merge branches solely because their names sound more complete.

## Product vision

KRIYA is a human-led AI-native creative operating system for professional editing, generative image/video, motion graphics, transcription, audio, music, character continuity, and bounded agent workflows.

Core promise: the project remains structured and editable. Original media remains immutable. AI-generated changes become typed, validated, reviewable operations or jobs. The user stays in control.

## Verified working foundation

- Local browser media import with MIME/file-signature checks and metadata probing.
- IndexedDB storage for project state and original media blobs.
- Versioned project/timeline/asset TypeScript contracts and JSON Schema validation.
- Non-destructive timeline operations: insert, split, trim, move, ripple-delete, duplicate, delete, speed, transform, opacity, gain.
- Locked-track and stale-version checks.
- Local autosave, undo/redo, version snapshots/restore, and audit entries.
- Browser playback and silent Canvas/MediaRecorder WebM picture-preview export, subject to browser limits.
- Editable project-manifest JSON export (does not include source media bytes).
- Offline edit assistant for exactly four operations: split selected clip at playhead, delete selected clip, duplicate selected clip, change selected clip speed.
- Offline knowledge retrieval from bundled records.
- Explicit local memory.
- Agent Studio with Knowledge, Skills, Memory and Edit Preview areas.
- Optional Clerk/Convex cloud checkpoints, private knowledge, explicit cloud memory and hosted model reasoning are implemented in source but not live-verified.
- Optional Supermemory adapter is implemented but not live-verified.
- Groq is the free-first hosted text model route. Its account quota and billing plan must be checked by the owner.
- OpenAI, Anthropic, Gemini and Grok are disabled unless explicitly configured and paid-provider enablement is deliberately switched on.

## Current file map

### Frontend and editor
- \`src/App.tsx\`: editor shell, import, viewer, timeline, inspector, render modal, agent entry point.
- \`src/components/AgentPanel.tsx\`: agent dialog and edit preview/approval.
- \`src/components/AgentStudio.tsx\`: agent overview, knowledge, skills, memory and cloud model UI.
- \`src/components/CloudCheckpoint.tsx\`: Clerk sign-in controls and metadata checkpoint actions.
- \`src/lib/editor/useEditor.ts\`: IndexedDB load/save, timeline updates, history, restore.
- \`src/lib/project/types.ts\`: canonical project, timeline, asset and command types.
- \`src/lib/project/storage.ts\`: local IndexedDB stores.
- \`src/lib/project/validation.ts\`: AJV runtime validation.
- \`src/lib/timeline/commands.ts\`: validated deterministic timeline operations.
- \`src/lib/media/inspect.ts\`: browser MIME/signature/metadata inspection.
- \`src/lib/media/previewDuration.ts\`: picture-preview duration calculation.

### Agent and cloud
- \`src/lib/agent/brain.ts\`: offline retrieval, response schema parsing, project summary, allowed edit suggestion mapping.
- \`src/lib/agent/local.ts\`: deterministic local edit proposal builder.
- \`src/lib/agent/knowledge.ts\`: bundled knowledge and ranking.
- \`src/lib/agent/memory.ts\`: explicit local notes.
- \`src/lib/agent/model.ts\`: server-side provider protocol requests.
- \`src/lib/agent/providers.ts\`: provider status/configuration.
- \`src/lib/agent/supermemory.ts\`: optional Supermemory v5 adapter.
- \`src/convex/brain.ts\`: bounded cloud model action.
- \`src/convex/agentState.ts\`: user/workspace scoped state, quotas and activity.
- \`src/convex/agentKnowledge.ts\`: private knowledge import/list/delete.
- \`src/convex/memory.ts\`: explicit cloud memory actions.
- \`src/convex/projects.ts\`: workspace-scoped metadata checkpoint get/save.
- \`src/convex/schema.ts\`: Convex tables.
- \`src/lib/cloud/contracts.ts\`: workspace checks and checkpoint validation.
- \`src/lib/cloud/CloudProvider.tsx\`: conditional Clerk/Convex provider mounting.

### Registries and contracts
- \`data/agent/providers.json\`: current text-provider registry.
- \`data/agent/skills.json\`: current limited skill list.
- \`data/design/system.json\`: design tokens/sections.
- \`data/knowledge/editor.json\`, \`wikidata.json\`, \`sources.json\`: bundled knowledge and provenance.
- \`schemas/project.schema.json\`, \`timeline.schema.json\`, \`asset.schema.json\`, \`edit-command.schema.json\`, \`audit-event.schema.json\`, \`transcript.schema.json\`, \`provider.schema.json\`, \`rights.schema.json\`, \`consent.schema.json\`, \`generation-job.schema.json\`, \`render-job.schema.json\`, \`brain-response.schema.json\`, \`knowledge-record.schema.json\`: current schema files.
- Do not reference non-existent transcription/agent/tool schemas or modules as though they are implemented.

## Explicit limitations

- No speech-to-text execution provider.
- No transcript/caption runtime engine in the current tree.
- No SRT/VTT generation or export runtime.
- No image/video generation provider adapters.
- No Kling, Seedance, Higgsfield, Krea, or FLUX production integrations.
- No motion-graphics/keyframe renderer.
- No audio mixing, music generation/catalog, or music licensing workflow.
- No character generation/consistency runtime.
- No MCP client/execution runtime.
- No safe CLI execution runtime.
- No durable asynchronous worker/job queue.
- No private cloud media upload/download, R2/S3 storage, or CDN.
- No cross-device project restore/import; current cloud checkpoint download is for inspection.
- No authoritative MP4 renderer with audio, graphics, captions, transitions, and effects.
- No granular organization roles or live collaboration.
- No live auth/provider/Convex/Supermemory acceptance verification in this audit.

Do not claim any of these as working until implemented and tested.

## Free-first decisions

1. Preserve React/Vite/Bun and current project/timeline contracts.
2. Prefer Cloudflare Pages for the static frontend and Cloudflare R2 for private media storage when the signed-upload path is ready.
3. Keep Convex/Clerk for metadata/authentication until a measured need justifies migration.
4. Keep Groq as optional hosted text reasoning with owner-confirmed Free plan, strict quotas, explicit user consent and no paid fallback.
5. Treat Workers AI as optional quota-limited inference, not unlimited free compute.
6. Use open-source FFmpeg and Whisper/faster-whisper only after licensing and worker compute are considered.
7. Do not promise zero-cost hosted GPU generation. Hosted image/video APIs, generation models and GPU workers can incur charges or have limited credits.
8. Never commit secrets. Never place provider keys in \`VITE_*\` variables or frontend JSON.

Current official sources and quotas are maintained in [REPOSITORY-AUDIT.md](./REPOSITORY-AUDIT.md). Re-verify before implementation.

## Implementation order — maximum five stages

1. **Stability and cloud media foundation:** lazy-load Agent Studio; browser QA; Clerk/Convex live auth; signed R2 upload/download; metadata/media separation; user isolation.
2. **Transcription and audio:** manual SRT/VTT import first; then one server-side Whisper adapter; word timestamps; captions editor/export/remapping; audio sync and mixing.
3. **Generative providers and jobs:** one provider adapter at a time; durable idempotent jobs; cost/quota display; provider receipts; retries/cancellation; provenance; no paid auto-fallback.
4. **Motion, music and characters:** editable title/graphics/keyframe primitives; licensed music metadata; character reference packs and continuity review.
5. **Production render and release:** isolated render worker; export preflight; MP4/audio/caption QA; safety, tenant isolation, quotas, observability, backup and recovery; executable regression evaluator.

## Required agent architecture before external tools are connected

Use a bounded orchestrator. Do not give a model arbitrary shell, browser, network or MCP access.

When the runtime needs these, create and validate:
- \`data/agent/agents.json\`
- expanded \`data/agent/skills.json\`
- \`data/agent/tools.json\`
- \`data/agent/integrations.json\`
- \`data/agent/policies.json\`
- \`schemas/agent.schema.json\`
- \`schemas/skill.schema.json\`
- \`schemas/tool.schema.json\`
- \`schemas/integration.schema.json\`
- \`schemas/transcription-job.schema.json\`
- \`schemas/caption-track.schema.json\`

Every tool must define input/output schema, capability, permission, risk, approval class, cost class, timeout, size limits, idempotency, audit event, and availability. Keep secrets server-side and log metadata only.

## Acceptance requirements

- Import known-good and malformed media; verify clear errors and no original mutation.
- Exercise every timeline operation, locked track, stale command, undo/redo and version restore.
- Verify preview against export on CFR and VFR clips and test audio sync.
- Test low storage, large media, unsupported codecs and browser reload.
- Test two-tab cloud revision conflict, user isolation, workspace isolation, and signed-out rejection.
- Simulate job timeout, worker crash, duplicate webhook, provider 429, cancellation, and ambiguous submission.
- Ensure no automatic duplicate paid job or silent paid fallback.
- Test transcription timestamps, manual corrections, speaker changes, SRT/VTT export and caption remapping.
- Test character reference continuity and explicit rights/consent.
- Test keyboard navigation, reduced motion, responsive UI, and initial bundle performance.
- Run \`bun install --frozen-lockfile\`, \`bun run typecheck\`, \`bun test\`, and \`bun run build\`.
- Record actual command output. A green build is not live browser QA.

## Security and rights

- Preserve immutable source media and provenance.
- All editing commands require schema validation and expected timeline version.
- All external actions are server-side, scoped, audited and permission checked.
- User consent is required before sending private context to hosted models.
- Paid or quota-consuming actions require preflight cost disclosure and approval.
- Rights and consent checks fail closed. Public availability is not permission.
- Character tools require rights and consent for the subject. Block underage/uncertain-age subjects from adult workflows and never create non-consensual intimate imagery.
- External publishing needs explicit final approval.
- Do not scrape/rehost copyrighted music, videos or tutorials without permission.

## Agent instruction

Start from the actual main HEAD and this verified file map. Inspect source before edits. Preserve working foundations. Do not rebuild from scratch, add unused placeholder files, or repeat the stale claims from the historical handoff. Make one coherent change at a time, run tests, and report what remains blocked by owner account configuration.
