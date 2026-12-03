# KRIYA

KRIYA is a human-led, AI-native creative editing platform. Its core promise is that every edit and generated asset remains part of a structured, editable project rather than being flattened into an opaque video file.

## Local editor and agent

This repository currently provides a local-first browser editing foundation:

- Versioned project and multitrack timeline contracts with strict JSON Schema validation.
- Typed, deterministic editing commands that reject stale timeline versions.
- Non-destructive clip editing: source media remains a separate immutable original.
- Browser media import with MIME and file-signature checks, metadata probing, and IndexedDB persistence.
- Multi-track timeline with drag, split, trim, move, duplicate, delete, ripple delete, snapping-ready structure, and keyboard undo/redo.
- Clip inspector for transforms, opacity, audio gain/mute, and speed.
- Autosaved local project state, version snapshots, restore, audit entries, and editable project-manifest download.
- A local browser canvas/WebM preview export, when supported by the browser.
- An offline edit assistant that previews a selected clip operation and applies it only after approval. It supports splitting at the playhead, deleting, duplicating, and changing speed. Approved edits use the same validated timeline commands, version history, and audit trail as manual edits.

The supported local export is a silent browser-generated WebM picture preview—not authoritative H.264 MP4. It uses visible video/image clips and does not mix audio, captions, graphics, or transitions. MediaRecorder output, codec availability, large source-file limits, and browser memory vary by device. Final delivery needs an asynchronous managed render worker and must be verified before production use.

## Run locally

Requirements: Bun 1.4.2 (tested with the checked-in lockfile) and a modern browser with IndexedDB.

```sh
bun install
bun run dev
```

The Vite server binds to `0.0.0.0`; Freebuff supplies the isolated preview port.

```sh
bun run typecheck
bun test
```

## Use the local agent

Import media, add it to the timeline, and select a clip. Open **Agent**, enter `split clip at playhead`, `delete selected clip`, `duplicate selected clip`, or `set selected clip speed to 2x`. Review the clip count and duration change, then choose **Apply edit**. If the timeline or selection changes, preview again. This workflow runs entirely in the browser and needs no API key or paid model.

The agent currently understands these exact edit requests. It does not generate media, transcribe speech, or call an external model.

## Deploy for free

Cloudflare Pages is the recommended static frontend host for KRIYA's intended commercial direction. Connect the repository, run `bun install --frozen-lockfile`, build with `bun run build`, and publish `dist/`. Use `BASE_PATH=/` for a root-domain deployment. Free quotas and commercial terms apply; review the current Cloudflare plan limits before launch. The frontend remains browser-local unless the optional backend and private media storage are configured.

GitHub Pages remains an optional demo path only. It is not suitable for hosting KRIYA as a commercial SaaS under GitHub's published Pages policy. The existing workflow is not proof of a successful deployment: its last observed main run failed at deployment because Pages was disabled. For a Freebuff preview, run `bun run dev` in its hosted workspace; a preview sandbox is not a durable production deployment.

The optional Clerk/Convex checkpoint flow is already present in the current source tree, but requires owner configuration and live verification. Follow [CLOUD-DEVELOPMENT.md](docs/CLOUD-DEVELOPMENT.md) and use [AGENT-HANDOFF-VERIFIED.md](docs/AGENT-HANDOFF-VERIFIED.md) as the verified source inventory. Configure `VITE_CONVEX_URL`, `VITE_CLERK_PUBLISHABLE_KEY`, and `CLERK_JWT_ISSUER_DOMAIN` only in their correct environments. Real AI generation, cloud media storage, durable jobs, and authoritative MP4 rendering still require server-side services and cannot be enabled by adding a frontend key.

## How to use the editor

1. Import video, audio, or images from the media panel (or drag them into the app).
2. Click an asset to insert it at the playhead, or drag it to a track.
3. Add video/audio tracks with `+ V` and `+ A`.
4. Select clips, drag to move, drag the edges to trim, use the blade tool (`S`) to split, or use ripple delete.
5. Adjust clip properties in the inspector. Undo/redo with `Ctrl/Cmd+Z` and `Ctrl/Cmd+Shift+Z`.
6. Use the Render menu for a local browser preview or to download the editable project JSON manifest.

Original media and the active project are stored only in that browser profile. The JSON manifest references asset metadata but does not contain or back up media bytes. Do not clear browser storage until you have exported the project manifest and preserved your source files separately.

## Complete engineering handover

The canonical continuation brief and reusable master prompt are in [`docs/KRIYA-MASTER-HANDOVER.md`](docs/KRIYA-MASTER-HANDOVER.md). All coding agents must read it before implementation. The old [`docs/AGENT-HANDOFF.md`](docs/AGENT-HANDOFF.md) now redirects to that canonical handover to avoid relying on a stale historical file inventory.

## Architecture boundaries

`src/lib/project/types.ts` defines the canonical project, asset, timeline, clip, version, and audit types. `schemas/` contains JSON Schema contracts. `src/lib/timeline/commands.ts` validates and applies non-mutating timeline operations. `src/lib/project/storage.ts` stores local project metadata and original blobs in separate IndexedDB stores. React views render that state and dispatch commands; provider/model SDKs are not embedded in the editor.

See [`AGENTS.md`](./AGENTS.md) for required architectural and safety rules. See [the repository audit](docs/REPOSITORY-AUDIT.md) for a verified feature matrix, free-first architecture, deployment findings, and the five-stage roadmap.

## Not implemented in this stage

The original local editor stage had no server registration/login/password recovery, account/workspace membership or role enforcement; no cloud project sync/collaboration; no resumable signed upload, malware scanning, object storage/CDN, FFprobe, proxy/thumbnail/waveform generation, or worker queue; and no transcription, external AI providers, generation, publishing, or rights/consent service. The initial UX is a single local project. IndexedDB durability is limited by browser quota and browser/device loss.

These are explicit production architecture gaps—not mocked capabilities. Add them as separate server-side services/jobs without changing the project/timeline source-of-truth contracts or leaking credentials into the client.

## Optional development cloud checkpoints

See [Cloud development setup](docs/CLOUD-DEVELOPMENT.md) for free Convex/Clerk configuration, required environment values, metadata-only save/download and the live verification checklist.

## Agent workspace

Open **Agent** for offline editing knowledge, project charts, explicit memory, skills and approval-gated edit previews. Optional hosted reasoning uses Groq by default through authenticated Convex actions; server-only adapters for OpenAI, Anthropic, Gemini, and Grok stay disabled until the owner explicitly configures them. Optional Supermemory v5 recall mirrors only notes the user deliberately saves into an opaque user/workspace namespace. No provider or memory API key is exposed to the browser. The Knowledge tab accepts private, licensed JSON records when cloud auth is configured.

- [Agent implementation and free setup](docs/AGENT-BRAIN.md)
- [Acquired data, provenance and licensing](docs/DATA-SOURCES.md)
- [Freebuff and alternative deployment paths](docs/DEPLOYMENT.md)

The repo includes 30 original knowledge records and 15 acquired CC0 Wikidata definitions, plus JSON response/knowledge schemas and a JSON design system. The model is hosted, not trained or downloaded into this repo. Real cloud operation requires the documented owner account configuration; offline retrieval is available without it.
