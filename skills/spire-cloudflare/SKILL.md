---
name: spire-cloudflare
description: Configure, preview, verify, and deploy Cloudflare Workers, Pages, D1, R2, and KV projects with strict CSP, typed bindings, and $0 overage guardrails. Use for Spire edge deployments.
---

# Spire Cloudflare Workflow

Use this skill when building or shipping Cloudflare Workers, Astro/Vite static bundles, D1 databases, R2 object storage, or KV namespaces across any desktop coding app.

## Four-Stage Checklist

1. **Wrangler Hygiene (`wrangler`)**: Validate `wrangler.jsonc` / `wrangler.toml`, bind explicit `ASSETS` or `routes`, and serve responses with `x-content-type-options: nosniff`, `referrer-policy: no-referrer`, and `cache-control` headers.
2. **Typed Bindings (`bindings`)**: Declare D1, KV, R2, and secret bindings cleanly without committing secret values.
3. **R2 Edge Assets (`r2-assets`)**: Enforce size budgets (`<= 25,000` GLB triangles, gzip bundle caps) and content-type headers before uploading assets.
4. **Edge Live (`edge-live`)**: Deploy via `wrangler deploy` or `cf deploy`, then verify HTTP `200` across HTML, API JSON, and binary `.glb` paths with zero console errors.
