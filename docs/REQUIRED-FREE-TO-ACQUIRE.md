# KRIYA — Free-to-acquire requirements (verified 3 December 2026)

This is a decision guide, not a promise that every service or production workload will remain free. Free allowances are quota-limited and can change. Re-check official terms before configuring anything.

## What works without any account or API key

- Local browser editor and timeline.
- IndexedDB project and original media storage in that browser profile.
- Deterministic offline edit assistant.
- Bundled offline knowledge retrieval.
- Explicit local memory.
- Project manifest export.
- Limited silent WebM picture-preview export, subject to browser capabilities.

## Required only for the existing cloud checkpoint and hosted-agent path

| Item | Why it is needed | Environment |
|---|---|---|
| Convex cloud development deployment | Run the existing Convex backend and database functions | Owner authenticates Convex CLI; \`CONVEX_DEPLOYMENT\` in ignored local env |
| Clerk development app with Organizations | Sign-in and trusted workspace identity | \`VITE_CLERK_PUBLISHABLE_KEY\` in frontend build env |
| Matching Clerk JWT template named \`convex\` | Issues the expected Convex audience and workspace claim | \`aud: "convex"\`, \`workspaceId: "{{org.id}}"\`, standard subject |
| Matching Convex URL | Frontend connects to the correct deployment | \`VITE_CONVEX_URL\` in frontend build env |
| Clerk JWT issuer | Convex verifies the Clerk issuer | \`CLERK_JWT_ISSUER_DOMAIN\` in Convex deployment environment |

Do not paste secrets into chat or commit them. The publishable key and Convex URL are public frontend configuration; Clerk secret keys, deployment credentials and model-provider keys are not.

## Optional hosted reasoning

| Item | Use | Requirement |
|---|---|---|
| Groq API key | Existing optional hosted text-reasoning adapter | \`GROQ_API_KEY\`, \`GROQ_FREE_PLAN_CONFIRMED=true\`, \`AGENT_ALLOWED_SUBJECTS\` in Convex env |
| Supermemory | Optional semantic recall for explicitly saved notes | \`SUPERMEMORY_API_KEY\` in Convex env |
| Other text providers | Optional paid API routes | Provider-specific key/model and \`KRIYA_ENABLE_PAID_PROVIDERS=true\`; leave disabled for zero-spend mode |

Groq Free has published rate and daily quotas that vary by model and organization. KRIYA's own quota is stricter than some provider limits. The app cannot prove a key is on the Free plan. Do not enable provider billing if zero spend is a hard requirement. A consumer ChatGPT/Claude/Gemini/Grok subscription is not an API key for KRIYA.

## Optional future media services — not required by current code

| Service | Purpose | Free-first assessment |
|---|---|---|
| Cloudflare Pages | Static frontend hosting | Preferred over GitHub Pages for the intended commercial direction; free build/file quotas apply |
| Cloudflare R2 | Private original media and derived asset storage | Free allowance includes limited storage and operations; overages can cost money |
| Cloudflare Workers | Lightweight API/job dispatch | Free request and CPU limits; unsuitable for long-running video rendering |
| Cloudflare Workers AI | Optional hosted inference | Limited daily Neuron allowance; model and overage eligibility varies |
| Whisper/faster-whisper | Transcription | Open-source MIT code; still requires compute to run |
| FFmpeg | Media probing, transcode, render, audio filters | Open-source with LGPL/GPL build differences; licensing and codec build need review |
| Hugging Face Spaces | Experiments/demos | Free CPU is limited and sleeps; GPU is metered, not free production capacity |
| Convex | Current metadata backend | Keep current integration until a concrete limitation requires migration |
| Supabase/Postgres | Alternative database/storage | Do not migrate without measured need; verify current free-tier limits and RLS design first |

## Not a free production assumption

- Kling, Seedance, Higgsfield, Krea, FLUX hosted APIs, and other paid generation APIs.
- Unlimited cloud GPU inference.
- Unlimited speech transcription.
- Unlimited server-side video rendering.
- Unlimited object storage or bandwidth.
- Free credits or trials presented as a permanent free plan.
- Consumer AI chat subscriptions used as shared backend inference for KRIYA users.

Any provider added must include a pricing URL, free/paid classification, rate/credit limits, commercial terms, capability registry entry, server-only credential reference, approval boundary, and fallback policy. Do not silently switch to a paid provider.

## Immediate recommendation

Do not ask the user to create new accounts until a working code path needs them. The smallest meaningful free cloud step is to configure the already implemented Convex + Clerk development path. The next meaningful media step is a signed Cloudflare R2 upload/download implementation. A generation provider should be selected only after its current API access, commercial licence, pricing and quotas are checked.

For the current exact repository status and architecture see:
- [REPOSITORY-AUDIT.md](./REPOSITORY-AUDIT.md)
- [AGENT-HANDOFF-VERIFIED.md](./AGENT-HANDOFF-VERIFIED.md)
- [CLOUD-DEVELOPMENT.md](./CLOUD-DEVELOPMENT.md)
- [AGENT-BRAIN.md](./AGENT-BRAIN.md)
- [DEPLOYMENT.md](./DEPLOYMENT.md)
