# Spire Rules

Open-source Cloudflare Workers, Pages, D1, R2, and KV edge reactor building for SoulCraft (`Apache-2.0`).

- Authenticate via `wrangler login` or `cf auth` OAuth sessions; never read, log, or commit `CLOUDFLARE_API_TOKEN`, webhook secrets, or account credentials.
- Enforce `$0` overage discipline by verifying free-tier Worker, D1, KV, and R2 limits before proposing paid add-ons.
- Set strict `'self'` Content-Security-Policy headers and explicit origin checks on API Workers.
- Keep pull requests concise, sign off commits (`git commit -s`), never push directly to `main`, and keep zero em dashes in prose.
