# KRIYA — Agent Handoff (Canonical Redirect)

> **Important:** This file previously contained a historical 997-line inventory that described modules and capabilities that were not present in the audited repository. That historical inventory is superseded. Do not use its old file list, test counts, workspace paths, or claims as current facts.

## Read the canonical handover

Start with **[KRIYA-MASTER-HANDOVER.md](./KRIYA-MASTER-HANDOVER.md)**. It contains:

- Reusable master mega prompt for Freebuff, Claude Code, Codex or another repository-capable coding agent.
- Repository baseline, audit method and CI/deployment evidence.
- Verified current source map and feature truth table.
- Canonical TypeScript data contracts and current local storage model.
- Agent brain, provider, quota, memory and cloud checkpoint details.
- Clerk/Convex environment configuration and live acceptance checklist.
- Free-first hosting, storage and inference decisions.
- Five-stage implementation roadmap.
- Proposed future interfaces for provider adapters, jobs, agents, skills, tools and integrations.
- Security, privacy, consent, copyright, testing and release requirements.
- Detailed handover note and recommended next task.

Supporting documents:
- [REPOSITORY-AUDIT.md](./REPOSITORY-AUDIT.md) — evidence-based audit.
- [AGENT-HANDOFF-VERIFIED.md](./AGENT-HANDOFF-VERIFIED.md) — concise verified source inventory.
- [IMPLEMENTATION-STATUS.md](./IMPLEMENTATION-STATUS.md) — feature status.
- [REQUIRED-FREE-TO-ACQUIRE.md](./REQUIRED-FREE-TO-ACQUIRE.md) — free-first setup requirements.
- [ARCHITECTURE.md](./ARCHITECTURE.md) — architecture invariants.
- [CLOUD-DEVELOPMENT.md](./CLOUD-DEVELOPMENT.md) — Clerk/Convex setup and live verification.
- [AGENT-BRAIN.md](./AGENT-BRAIN.md) — existing assistant/provider/memory details.
- [DATA-SOURCES.md](./DATA-SOURCES.md) — knowledge provenance and licensing.
- [DEPLOYMENT.md](./DEPLOYMENT.md) — hosting and deployment boundaries.

## Current verified position

The audited main baseline was \`c48dc8ceb04c095f6580ab1111f6471ad2f7bb07\`. The audit and documentation changes are on branch \`codex/kriya-audit-free-first-2026-12\` and in PR #7. Check current GitHub status before using these historical identifiers.

KRIYA currently has a local-first React/Vite/Bun editing foundation, typed and validated non-destructive timeline commands, IndexedDB persistence, version history, a deterministic offline edit assistant, offline knowledge retrieval, explicit memory, and optional server-side hosted text reasoning plus Clerk/Convex metadata checkpoint code.

It does **not** yet have live-verified cloud media storage, a transcription provider, image/video generation providers, a durable media job queue, motion-graphics renderer, audio mix/render pipeline, character continuity runtime, MCP/CLI execution, or authoritative MP4 render worker.

## Rules for the next agent

1. Confirm current branch, HEAD, working tree, PR and CI before editing.
2. Read \`AGENTS.md\` and the canonical master handover first.
3. Inspect actual source; do not trust historical file inventories.
4. Preserve the canonical Project/Timeline contracts, immutable source media and local-only mode.
5. Keep secrets server-side and all paid providers disabled unless the owner explicitly approves.
6. Do not create unused placeholder modules or mark future functionality as implemented.
7. Run \`bun install --frozen-lockfile\`, \`bun run typecheck\`, \`bun test\`, and \`bun run build\`.
8. Verify the exact PR commit in GitHub Actions.
9. Report live tests separately from unit tests and code inspection.
10. Update the master handover and implementation status whenever the actual repository changes materially.

## Next recommended task

Continue Stage 1: complete browser QA, live Clerk/Convex authentication and workspace isolation, then implement private Cloudflare R2 upload/download with signed URLs, ownership checks, size/type/checksum limits, idempotency, quota controls and orphan cleanup. Do not begin multiple generation-provider integrations before the media foundation is secure.
