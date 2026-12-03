# Deploy KRIYA without running a server on your laptop

## Recommended: Cloudflare Pages for the frontend

KRIYA is a static React/Vite frontend plus an optional Convex backend. For the intended commercial SaaS direction, Cloudflare Pages is the recommended free-first static host. GitHub Pages is not suitable as free hosting for an online business or commercial SaaS under GitHub's published Pages policy.

Connect \`Maksmit0611/KRIYA\` to Cloudflare Pages and configure:

- Framework preset: Vite (or none)
- Build command: \`bun install --frozen-lockfile && bun run build\`
- Build output: \`dist\`
- Root directory: \`/\`
- \`BASE_PATH=/\`
- Optional public frontend build variables: \`VITE_CLERK_PUBLISHABLE_KEY\`, \`VITE_CONVEX_URL\`

Only public Clerk publishable configuration and Convex URL belong in frontend build variables. Provider keys, Clerk secret keys, Convex deployment credentials, and Supermemory keys must remain server-side.

Official limits: https://developers.cloudflare.com/pages/platform/limits/

## Backend and cloud checkpoints

The repository contains an optional Clerk/Convex development checkpoint path and a bounded hosted-agent action. It is not live-verified until the owner configures the accounts and completes the acceptance checklist.

Follow [CLOUD-DEVELOPMENT.md](CLOUD-DEVELOPMENT.md) for:
- Convex development deployment.
- Clerk Organizations.
- Clerk JWT template named \`convex\` with \`aud: "convex"\` and trusted \`workspaceId: "{{org.id}}"\`.
- \`CLERK_JWT_ISSUER_DOMAIN\` on the Convex deployment.
- Frontend variables \`VITE_CLERK_PUBLISHABLE_KEY\` and \`VITE_CONVEX_URL\`.
- Live sign-in, organization-scope, checkpoint and conflict tests.

Cloud checkpoints contain metadata only. They do not upload source media or enable cross-device media editing.

## Private media storage — future implementation

Use Cloudflare R2 as a candidate for private original media storage after implementing:
- Authenticated server-side upload authorization.
- Short-lived signed upload/download URLs.
- User/workspace/project ownership checks.
- MIME and file-signature checks plus file-size limits.
- Malware/file-safety scanning where required.
- Immutable original objects and separate derived assets.
- Object lifecycle/retention policy.
- Quota and cost controls.
- Retry-safe uploads and job provenance.

R2's free allowance is limited and usage above it may incur cost. Do not claim cloud media storage until this path is implemented and live-tested.

Official pricing: https://developers.cloudflare.com/r2/pricing/

## Hosted AI reasoning

The optional text-reasoning path uses a server-side Groq adapter, strict KRIYA quotas, explicit user consent, and an owner allowlist. Groq's Free plan has model-specific limits and can change. Keep paid providers disabled and do not add automatic paid fallback when zero spend is required.

Other text adapters remain optional and are not included in a free production guarantee. A consumer AI chat subscription is not an API credential for KRIYA.

## GitHub Pages demo path (optional)

The existing Pages workflow can be retained for a non-commercial demo only. The last observed main deployment run failed with HTTP 404 at \`actions/deploy-pages\` because Pages was disabled in repository settings. The build and artifact upload had succeeded.

If a non-commercial demo is desired:
1. Open repository Settings → Pages.
2. Enable GitHub Actions as the publishing source.
3. Run the workflow manually or push to main.
4. Verify the actual deployed URL and browser behavior.

Workflow logs: https://github.com/Maksmit0611/KRIYA/actions/runs/39110571168

## Local / Freebuff preview

Run:
\`\`\`sh
bun install --frozen-lockfile
bun run dev
\`\`\`

Use Freebuff's hosted workspace preview. A preview sandbox is not a persistent production deployment. Freebuff's included coding model is not a free public inference API for every KRIYA visitor and does not automatically configure Convex, Clerk, R2, or generation-provider accounts.

## Verification commands

\`\`\`sh
bun run typecheck
bun test
bun run build
\`\`\`

These checks validate local source, not live auth, cloud media, hosted provider calls, transcription, generation, or final rendering.

## Official references

- Cloudflare Pages limits: https://developers.cloudflare.com/pages/platform/limits/
- Cloudflare Workers limits: https://developers.cloudflare.com/workers/platform/limits/
- Cloudflare R2 pricing: https://developers.cloudflare.com/r2/pricing/
- Convex production limits: https://docs.convex.dev/production/state/limits
- Clerk pricing: https://clerk.com/pricing
- GitHub Pages policy/limits: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
