# KRIYA repository audit and free-first implementation plan

**Audit date:** 3 December 2026  
**Repository:** https://github.com/Maksmit0611/KRIYA  
**Audited branch:** main  
**Audited commit:** c48dc8ceb04c095f6580ab1111f6471ad2f7bb07

## Executive result

KRIYA is a working local-first browser editing foundation with a deterministic offline edit assistant, a small hosted-reasoning path, and optional Clerk/Convex metadata checkpoints. It is not yet the full AI creative studio in the product vision.

The most urgent repository issue is documentation drift: the existing 42 KB AGENT-HANDOFF inventory claims that multiple transcription, provider, security, evaluation, and render modules exist even though those paths are absent from the current main tree. A coding agent that trusts that inventory can make incorrect implementation decisions. This audit and the revised handoff are the current source of truth.

The core editor should be preserved. Its canonical project/timeline types, immutable source-media handling, validated editing commands, version history, audit trail, and stale-command rejection are the right foundation.

## Audit method and limits

This review inspected the main-branch tree, README, AGENTS, package scripts, current source files, schemas, data registries, Convex functions, existing tests, branch trees, pull requests, and GitHub Actions logs. It also checked current official pricing/licensing pages and sampled Reddit user reports.

This was a source and CI audit, not a live browser QA session. No Clerk, Convex, Groq, Supermemory, Cloudflare R2, or third-party generation credentials were supplied or used. No production account, deployment, provider request, or end-to-end user journey is claimed as verified.

## Repository snapshot

| Item | Observed state |
|---|---|
| Default branch | main |
| Main HEAD | c48dc8ceb04c095f6580ab1111f6471ad2f7bb07 |
| Tracked files | 84 |
| Frontend | React 18, TypeScript, Vite |
| Package manager | Bun 1.4.2 |
| Backend | Convex functions and schema are present |
| Authentication | Clerk React integration is present |
| Local media store | IndexedDB |
| Agent model route | Groq-first hosted text reasoning, owner-configured |
| Local agent | Deterministic edit proposals with explicit approval |
| Public Pages setting | Disabled at audit time |
| Repository licence | No LICENSE file found |
| Browser QA | Not performed in this audit |

## Feature truth table

| Capability | Current implementation | Status |
|---|---|---|
| Import video, image, and audio | MIME/signature checks and browser metadata inspection | Implemented |
| Preserve original media | Originals stored separately in IndexedDB | Implemented |
| Local project persistence | IndexedDB autosave | Implemented |
| Multi-track timeline | Video, audio, graphics, and caption track types; editor UI supports current tracks | Partial |
| Split, trim, move, duplicate, delete | Validated deterministic commands | Implemented |
| Ripple delete | Command implementation and tests | Implemented in command layer |
| Transform, opacity, speed, gain, mute | Clip inspector and commands | Implemented |
| Undo, redo, version restore, audit | Local state and timeline snapshots | Implemented |
| Local playback | Browser video preview | Partial |
| Export editable project manifest | JSON metadata download; original media is not embedded | Implemented |
| Video export | Silent browser-generated WebM picture preview | Limited; not final delivery |
| Offline edit assistant | Four exact request patterns: split, delete, duplicate, speed | Implemented |
| Offline knowledge assistant | Local retrieval over bundled knowledge | Implemented |
| Private knowledge import | Cloud-authenticated JSON knowledge import | Implemented in code; live path unverified |
| Explicit memory | Local notes and optional cloud notes | Implemented in code; live path unverified |
| Hosted model reasoning | Convex action and Groq adapter | Implemented in code; live provider unverified |
| Other text model adapters | OpenAI, Anthropic, Gemini, and Grok are optional and paid-provider gated | Code present; not enabled by default |
| Supermemory | Optional server-side recall of explicitly saved notes | Code present; live path unverified |
| Clerk sign-in | Conditional frontend provider | Code present; live path unverified |
| Convex checkpoints | Authenticated, workspace-scoped metadata checkpoint get/save | Code present; live path unverified |
| Cloud media storage | No R2/S3 upload or download path | Missing |
| Cloud restore/import | Checkpoint download is for inspection; no automatic restore | Missing |
| Speech-to-text | No transcription execution path | Missing |
| Word-level transcript editor | No transcript/caption runtime in current tree | Missing |
| Subtitle generation/export | No caption engine or SRT/VTT workflow in current tree | Missing |
| Motion graphics engine | No animation/keyframe renderer | Missing |
| Audio mixing/rendering | No complete audio render pipeline | Missing |
| Music provider/licensing workflow | No music catalog, generation, licence, or rights acceptance runtime | Missing |
| Image generation | No real image generation adapter or job worker | Missing |
| Video generation | No real video generation adapter or job worker | Missing |
| Character studio | No character reference/continuity runtime | Missing |
| MCP execution | No connected MCP client/runtime | Missing |
| CLI execution | No sandboxed CLI execution runtime | Missing |
| Durable job queue | No worker/queue runtime | Missing |
| Authoritative MP4 export | No managed render worker | Missing |
| Collaboration/team roles | Workspace checkpoint scope exists, granular roles/live collaboration do not | Missing |

### Important implementation boundaries

- The tabs labelled Generations, Characters, Graphics, Text, Audio, and Effects are navigation labels, not proof that those engines exist.
- Current video export uses Canvas capture and MediaRecorder. It is a silent picture preview, not a full timeline render with audio, graphics, captions, transitions, or effects.
- Local project manifests contain metadata and references, not the source media bytes.
- Convex checkpoints are metadata-only and limited by the current application validator to 750 KB. They do not upload media.
- The cloud reasoning action sends a user-approved question, a numerical project summary, relevant knowledge, and explicit saved notes. It does not inspect raw video frames or audio.
- The hosted model route is restricted by an owner-configured subject allowlist and app-level quotas. It is not an unlimited public AI endpoint.

## CI and deployment findings

The latest successful KRIYA checks inspected were runs 39110499408 and 39110485518 on commit 6948921dbfa1ecd73c9504fe57093037439a1a00. They completed typecheck, Bun tests, and production build successfully. The checked branch has the same tracked file tree as main.

The main Pages run 39110571168 on c48dc8ceb04c095f6580ab1111f6471ad2f7bb07 passed dependency installation, tests, build, and artifact upload. It failed only at actions/deploy-pages with HTTP 404 and the explicit message to enable GitHub Pages. Repository metadata also reported has_pages=false.

The production bundle was 570.18 kB minified and triggered Vite's 500 kB chunk warning. The Agent workspace is only opened on demand, so its code should be lazy-loaded rather than included in the initial editor bundle.

GitHub Pages is not suitable for the intended commercial KRIYA SaaS: GitHub's official policy says Pages must not be used as free hosting for an online business or commercial SaaS. Use Cloudflare Pages for the static frontend instead. Keep the Pages workflow manual-only if a non-commercial demo is still wanted.

The repository contains no LICENSE file. Do not assume third parties have permission to reuse the project; choose a licence deliberately before accepting external contributions or distributing it as open source.

## Documentation drift to fix

The old AGENT-HANDOFF inventory references files that are not in the current tree, including:

- src/lib/transcription/engine.ts and src/lib/transcription/types.ts
- src/lib/providers/* adapters, router, job, cost, acceptance, MCP, and CLI modules
- src/lib/agent/security.ts and src/lib/agent/evaluations.ts
- src/lib/qa/preflight.ts
- config/tool-registry.json and evals/regression.json
- schemas/agent-run.schema.json, agent-tool-call.schema.json, agent-tool-input.schema.json, agent-tool-output.schema.json, caption-track.schema.json, and transcription-job.schema.json

The current tree does contain project, timeline, asset, edit-command, audit-event, transcript, provider, rights, consent, generation-job, render-job, brain-response, and knowledge-record schemas. Keep this distinction explicit.

The old IMPLEMENTATION-STATUS, REQUIRED-FREE-TO-ACQUIRE, README, and DEPLOYMENT files also contain stale or conflicting claims about which cloud files exist, which schemas are present, and where the product should be hosted. The revised documents in this branch supersede those older claims.

## Free-first architecture recommendation

The word "free" must be split into open-source software, free hosted allowances, free trials, and paid usage. A free allowance is capped and can change. It is not a promise of unlimited production capacity.

| Layer | Recommended starting point | Current published free allowance / boundary |
|---|---|---|
| Frontend | Cloudflare Pages | 500 builds/month, one concurrent build, 20,000 files/site, 25 MiB per site asset |
| Lightweight API | Cloudflare Workers Free | 100,000 requests/day and 10 ms CPU per invocation |
| Media object storage | Cloudflare R2 Standard | 10 GB-month, 1 million Class A operations, 10 million Class B operations/month; internet egress free |
| Metadata/auth backend | Keep existing Convex + Clerk | Convex Free: 1 million function calls/month and 20 GB-hours/month action compute; Clerk Hobby: 50,000 monthly retained users, 100 retained organizations, up to 20 members per organization |
| Hosted text reasoning | Existing Groq adapter | Current GPT-OSS 20B published limits: 30 requests/minute, 1,000 requests/day, 8,000 tokens/minute, 200,000 tokens/day; KRIYA's own stricter quotas still apply |
| Optional small hosted inference | Cloudflare Workers AI | 10,000 Neurons/day free allocation; selected models require paid billing, and usage beyond the free allocation requires the paid plan |
| Transcription | Whisper-compatible model behind a server-side adapter | Whisper and faster-whisper are MIT licensed; self-hosted inference still requires compute. Groq publishes Whisper endpoints and separate audio limits, but KRIYA has not integrated them |
| Media processing | Browser APIs for preview; pinned FFmpeg build for future worker | FFmpeg is LGPL 2.1+ by default, but optional GPL components change the licence obligations |
| GPU demo experiments | Hugging Face Spaces | CPU Basic is free but limited and sleeps when idle; GPU hardware is metered. Not a dependable production render queue |
| Programmatic rendering | Do not adopt Remotion as the default SaaS renderer without licence review | Its Automators pricing specifically lists video editors and prompt-to-video products at $0.01/render with a $100/month minimum |

Official sources:
- Cloudflare Pages limits: https://developers.cloudflare.com/pages/platform/limits/
- Workers limits: https://developers.cloudflare.com/workers/platform/limits/
- R2 pricing: https://developers.cloudflare.com/r2/pricing/
- Workers AI pricing: https://developers.cloudflare.com/workers-ai/platform/pricing/
- Convex limits: https://docs.convex.dev/production/state/limits
- Clerk pricing: https://clerk.com/pricing
- Groq rate limits: https://console.groq.com/docs/rate-limits
- Whisper licence: https://github.com/openai/whisper/blob/main/LICENSE
- faster-whisper licence: https://github.com/SYSTRAN/faster-whisper/blob/master/LICENSE
- FFmpeg legal/licensing: https://ffmpeg.org/legal.html
- Hugging Face Spaces hardware: https://huggingface.co/docs/hub/spaces-overview
- Remotion automation pricing: https://www.remotion.dev/docs/license/pricing
- GitHub Pages limits: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits

### The zero-spend reality

KRIYA can remain useful at zero spend as a browser editor, local project workspace, deterministic assistant, and limited hosted-service experiment. It cannot promise unlimited cloud video generation, unlimited transcription, or GPU rendering at zero cost. Kling, Seedance, Higgsfield, Krea, and similar hosted models must be treated as optional integrations whose current API access, price, commercial terms, and quotas are verified individually. Open-source generation models still need compute; free CPU hosting is not equivalent to free GPU inference.

The safe default is: no paid provider enabled, no paid fallback, no automatic paid retry, explicit provider/cost disclosure, per-user and deployment quotas, idempotent jobs, and user approval before submission.

## Reddit pain-point review and KRIYA acceptance criteria

The sampled Reddit posts are anecdotal user reports, not a representative survey. They nevertheless identify failure modes worth testing deliberately:

| Reported frustration | Example discussion | KRIYA requirement |
|---|---|---|
| Proxy generation and timeline lag make editing unusable | https://www.reddit.com/r/CapCut/comments/1xjjqto/pc_capcut_is_shameful/ | Proxy generation must be optional, visible, cancellable, and never silently lower the source/export quality |
| Variable-frame-rate media causes sync problems | https://www.reddit.com/r/VideoEditing/comments/1w0sst2/lets_talk_a_moment_about_capcut_and_the_shift_in/ | Detect VFR where possible; preserve source; provide proxy/transcode workflow and A/V sync regression tests |
| Cloud sync can overwrite or lose completed edits | https://www.reddit.com/r/CapCut/comments/1vh7okj/do_not_use_capcut_team_space_cloud_space/ | Revisioned checkpoints, compare-and-swap saves, conflict UI, recoverable versions, no silent last-write-wins |
| Preview and exported video can differ or lose sync | https://www.reddit.com/r/CapCut/comments/1ecadgs/videos_lagging_but_only_after_export_why_is_this_happening_and_how_do_i_fix_it/ | Render preflight, deterministic export settings, audio/caption timing tests, sample-frame verification, and output manifest |
| AI generations can hang or fail while users worry about credits | https://www.reddit.com/r/HiggsfieldAI/comments/1xm3dvi/insanely_long_processing_times/ and https://www.reddit.com/r/generativeAI/comments/1w5ddys/higgsfield_problem_not_generating_but_spending_my/ | Durable job states, timeouts, cancellation where supported, provider receipts, idempotency, visible credit/cost state, no blind retries |
| Character identity drifts across clips | https://www.reddit.com/r/AI_UGC_Marketing/comments/1rvza1c/higgsfield_was_exactly_what_i_needed_until_it/ and https://www.reddit.com/r/aivideos/comments/1smtzb9/seedance_20_character_consistency_across_shots/ | Character reference packs, per-shot reference reuse, continuity review, side-by-side comparison, and honest uncertainty rather than a perfect-consistency promise |
| Users dislike features being moved behind unclear paywalls | https://www.reddit.com/r/VideoEditing/comments/1w0sst2/lets_talk_a_moment_about_capcut_and_the_shift_in/ | Label free, quota-limited, and paid features before use; show estimated cost before submission; never hide a charge behind export |

### Acceptance tests to add before calling these areas production-ready

1. Media: import VFR and CFR clips, verify audio sync, handle unsupported codecs clearly, preserve original files, and test low-storage conditions.
2. Timeline: split/trim/ripple-delete/move across tracks, undo/redo, restore old versions, reject stale commands, and compare preview against rendered output.
3. Cloud: two concurrent tabs saving the same revision must produce a conflict rather than silently overwrite; verify user/workspace isolation.
4. Jobs: simulate queue delay, worker crash, timeout, cancellation, duplicate webhook, provider 429, and ambiguous submission; no duplicate paid job should be launched automatically.
5. Credits: show provider/model, estimate, actual provider response, and job ID; reconcile only from verifiable provider events; do not promise refunds the provider has not confirmed.
6. Transcription: test word timestamps, speaker changes, overlapping speech, silence, punctuation, manual correction, subtitle export, and caption remapping after timeline edits.
7. Character: test same reference across multiple shots, changed angle/lighting/outfit, identity drift, and user approval of each keeper.
8. Music: require source/licence/territory/attribution/usage metadata; do not scrape or rehost music from platforms without permission.
9. Accessibility/performance: keyboard timeline editing, reduced motion, lazy-loaded agent workspace, long media list virtualization, and responsive layout.

## Agent and data files: what exists and what is still required

### Existing

- AGENTS.md: repository-level engineering and safety instructions.
- README.md: product overview and local run instructions.
- docs/ARCHITECTURE.md: data-flow invariants and production target.
- docs/AGENT-BRAIN.md: offline knowledge, optional hosted reasoning, explicit memory, free setup.
- docs/CLOUD-DEVELOPMENT.md: Clerk/Convex development configuration and live acceptance checklist.
- data/agent/providers.json: small text-provider registry.
- data/agent/skills.json: small skill list for current assistant functions.
- data/design/system.json: design tokens and content sections.
- data/knowledge/*.json: source-backed knowledge and import example.
- schemas/*.schema.json: current project, timeline, asset, edit command, audit, transcript, provider, rights, consent, generation job, render job, brain response, and knowledge record contracts.

### Required before implementing a real multi-agent runtime

Add only when the runtime consumes and validates them; do not create decorative or unused placeholders.

| File or contract | Required contents |
|---|---|
| data/agent/agents.json | Agent id, role, goal, capabilities, allowed tools, model policy, memory scope, permissions, approval class, timeout, concurrency, status |
| data/agent/skills.json | Description, category, input/output schema refs, risk, permissions, provider requirements, consent, cost class, reversible flag, status, version |
| data/agent/tools.json | Tool id, implementation ref, input/output schemas, permission, approval, idempotency, timeout, size limits, audit event, enabled status |
| data/agent/providers.json | Provider/model ids, capabilities, endpoint adapter, free/paid classification, pricing source, quota, region, credential env ref, terms/licence, verified date |
| data/agent/integrations.json | API/MCP/CLI protocol, transport, allowlisted hosts/commands, secret reference, scopes, sandbox, timeout, rate limit, approval, health status |
| data/agent/policies.json | Approval matrix, spending caps, provider fallback policy, content/rights/consent rules, age gates, publishing rules, retention |
| schemas/agent.schema.json | Agent definition validation |
| schemas/skill.schema.json | Skill registry validation |
| schemas/tool.schema.json | Tool contract validation |
| schemas/integration.schema.json | External integration and permission validation |
| schemas/transcription-job.schema.json | Durable transcription job lifecycle |
| schemas/caption-track.schema.json | Caption cues, style, language, and timing |
| schemas/generation-job.schema.json | Provider request, cost estimate, consent, provenance, idempotency |
| schemas/render-job.schema.json | Render preset, inputs, outputs, status, checks, retries |
| schemas/rights.schema.json and consent.schema.json | Rights evidence, subject consent, scope, expiry, verification |

The agent must be a bounded orchestrator, not an unrestricted shell or browser agent. Every tool call must be validated server-side, scoped to an authenticated workspace, logged without secrets, and approved according to risk. Never expose API keys in frontend JSON or allow a model to invent arbitrary shell commands.

## Five-stage implementation roadmap

### Stage 1 — Truth, stability, and foundation
- Keep this audit and the corrected handoff as the source of truth.
- Lazy-load the agent workspace to reduce initial editor bundle size.
- Complete browser QA for import, timeline, autosave, undo/redo, project export, and browser preview.
- Verify Clerk/Convex development authentication and workspace isolation.
- Implement private R2 upload/download with signed, short-lived URLs before claiming cloud media.

### Stage 2 — Transcription, captions, and audio
- Start with manual SRT/VTT import and editable transcript/caption records.
- Add one server-side Whisper-compatible adapter only after secure media upload exists.
- Preserve word timestamps and speaker metadata where the provider supports them.
- Add subtitle generation, editing, SRT/VTT export, caption remapping after cuts, audio tracks, gain automation, and sync tests.

### Stage 3 — Generation providers and durable jobs
- Implement one provider adapter at a time behind the provider interface.
- Start with one task/capability and a testable provider contract; do not claim Kling, Seedance, Higgsfield, Krea, FLUX, or other integrations until each has a working adapter and owner-approved credentials.
- Add durable jobs, progress, idempotency, retries, cancellation, webhook verification, cost estimates, and provenance.
- Keep paid providers disabled by default and never auto-fallback to a paid provider.

### Stage 4 — Motion, music, and character workflows
- Add editable titles, lower thirds, keyframes, SVG/Lottie or equivalent motion primitives, and reusable presets.
- Add music/audio source metadata, licence validation, attribution, and export rights checks.
- Add character reference sets and continuity review.
- Any adult-creator or external publishing workflow must be creator-owned, consented, age-verified, platform-policy-compliant, and explicitly approved; non-consensual intimate imagery and underage sexual content are prohibited.

### Stage 5 — Production rendering, safety, and release
- Add an isolated render worker and durable output storage.
- Connect export preflight to actual rendering and verify frame/audio/caption sync.
- Add tenant isolation, quotas, observability, backup/recovery, cancellation, accessibility, and browser/device QA.
- Build an evaluator runner that actually executes the regression corpus; a JSON corpus alone is not an evaluator.
- Complete deployment and live acceptance tests before claiming production readiness.

## Decision log

- Preserve React/Vite/Bun, Convex, Clerk, existing project/timeline contracts, and the offline editor.
- Prefer Cloudflare Pages + R2 + Workers for the user's existing Cloudflare-first direction, subject to free quotas.
- Keep Convex for metadata/authenticated actions until a measured limitation justifies migration.
- Do not migrate to Supabase/Postgres merely for fashion; add a database only when a concrete query, job, or isolation requirement needs it.
- Do not commit prompt packs or large Freebuff master prompts. Keep those as handoff material outside the runtime repository.
- Do not add secrets, enable paid billing, or deploy public production infrastructure as part of an audit.
- Treat all free quotas and provider availability as time-sensitive; re-check the official source before wiring a provider.

## Next verification commands

Run in the repository or Freebuff workspace:

- bun install --frozen-lockfile
- bun run typecheck
- bun test
- bun run build

Then perform browser QA. A successful build is not proof of media playback, accurate rendering, live authentication, cloud storage, transcription, or AI generation.
