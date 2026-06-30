# Morphic on Render

> AI-powered search with a generative UI: grounded answers, cited sources, and rich inline components.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy-template/api/github/start?template_repo=morphic-render-template)

**Template repository:** [ojusave/morphic-render-template](https://github.com/ojusave/morphic-render-template)

Deploy [Morphic](https://github.com/miurla/morphic) on Render using the official `ghcr.io/miurla/morphic` image, managed PostgreSQL for chat history, and [Exa](https://exa.ai/) for neural web search. No self-hosted SearXNG or Redis in this variant: fewer services, lower cost, faster first deploy.

**At a glance:** ~$31/mo (Oregon) · first deploy ~5–8 min · **Standard** web plan · set `EXA_API_KEY` + one LLM key at Apply

---

## Deploy

1. Click **[Deploy to Render](https://render.com/deploy-template/api/github/start?template_repo=morphic-render-template)** and fork into your GitHub account.
2. On Apply, confirm `morphic` and `morphic-db`. Enter:
   - `EXA_API_KEY` — your [Exa API key](https://dashboard.exa.ai/)
   - At least one LLM key, e.g. `OPENAI_API_KEY`
3. Wait for **Live** (~5–8 min). The upstream image runs Drizzle migrations on startup.
4. Open the **`morphic`** web service URL and run a search.

New to Render? **[Sign up on Render](https://dashboard.render.com/register?utm_source=github&utm_medium=referral&utm_campaign=ojus_demos&utm_content=hero_cta)** first, then use the Deploy button above.

Upstream docs: [github.com/miurla/morphic](https://github.com/miurla/morphic) · live demo: [chat.morphic.sh](https://chat.morphic.sh)

---

## What's included

```mermaid
flowchart LR
  user["Browser"] --> web["morphic"]
  web --> exa["Exa API"]
  web --> llm["LLM provider"]
  web --> db[("morphic-db")]
```

| Resource | Plan | Role |
|----------|------|------|
| `morphic` | Standard | Official GHCR image (`ghcr.io/miurla/morphic:latest`) |
| `morphic-db` | basic-256mb | PostgreSQL 17 — chat history via Drizzle |

Default region: **oregon** (change in [`render.yaml`](./render.yaml)).

**Use it for:** research assistants · cited AI search · generative UI demos · internal knowledge exploration · prototyping agentic search UX

---

## Environment variables

**Required at Apply:**

| Variable | Purpose |
|----------|---------|
| `EXA_API_KEY` | Exa neural search ([dashboard.exa.ai](https://dashboard.exa.ai/)) |
| One LLM key | e.g. `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, or `GOOGLE_GENERATIVE_AI_API_KEY` |

**Wired automatically:**

| Variable | Source |
|----------|--------|
| `DATABASE_URL` | `morphic-db` connection string |
| `DATABASE_RESTRICTED_URL` | Same Postgres instance |
| `SEARCH_API` | `exa` |
| `ENABLE_AUTH` | `false` (anonymous single-user mode) |
| `ANONYMOUS_USER_ID` | `anonymous-user` |

<details>
<summary>Optional overrides after deploy</summary>

See [.env.example](./.env.example) and upstream [CONFIGURATION.md](https://github.com/miurla/morphic/blob/main/docs/CONFIGURATION.md):

- **Multi-user auth:** `ENABLE_AUTH=true` + Supabase env vars
- **Different search:** `SEARCH_API=tavily` + `TAVILY_API_KEY`, or add a SearXNG private service yourself
- **File uploads:** Cloudflare R2 / S3-compatible vars
- **Cloud rate limiting:** `MORPHIC_CLOUD_DEPLOYMENT=true` + Upstash Redis vars

</details>

---

## Cost

| Resource | ~USD/mo |
|----------|--------:|
| `morphic` (Standard) | 25 |
| `morphic-db` (basic-256mb) | 6 |
| **Render subtotal** | **~31** |

Exa and LLM API usage are billed separately by those providers. For a lighter bill, try **Starter** on the web service if traffic is low (may OOM on cold start; bump to Standard if deploy fails health checks).

---

## Customize

- **Pin Morphic version:** upstream currently publishes `:latest` on GHCR. To pin, swap the image URL for a digest (`ghcr.io/miurla/morphic@sha256:…`) after `docker inspect`, push, Sync Blueprint.
- **Custom domain:** add on the `morphic` web service in the Dashboard (TLS automatic).
- **Enable Supabase auth:** set `ENABLE_AUTH=true` and Supabase keys per upstream docs.

**Ops:** Postgres PITR and logical backups via Render. Logs: Dashboard → **morphic** → **Logs**, or `render logs -r <service-id> --tail`.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Deploy stuck / health check fails | Check logs for OOM. Bump `morphic` to **Standard** (512 MB Starter is often too small for Next.js + AI). |
| "No open ports detected" | Same as above: process died before binding `$PORT`. Next.js reads `PORT` from Render automatically. |
| Search errors | Confirm `EXA_API_KEY` is set and `SEARCH_API=exa`. Test key at [dashboard.exa.ai](https://dashboard.exa.ai/). |
| Chat works but no history | Confirm `morphic-db` is **Available** and migrations completed (look for "Migrations completed" in logs). |
| Model selector empty | Set at least one LLM provider API key. Morphic detects providers from env at runtime. |

More issues: [miurla/morphic issues](https://github.com/miurla/morphic/issues)

---

## FAQ

**Why Exa instead of SearXNG?** Fewer Render services (no private SearXNG + Redis). You bring an Exa key; search quality is strong for research-style queries.

**Why not native Node runtime?** Upstream ships a maintained GHCR image with Bun migrations and a tested Next.js 16 build. Faster deploys, less drift.

**Fork manually?** One-click Deploy creates your fork. For local testing, clone this folder and use Dashboard → **New Blueprint** → connect the repo.

**Same as Docker Compose?** Docker Compose adds Redis + SearXNG. This template trades those for Exa + managed Postgres only.

---

## Limits

- **Anonymous mode by default:** all visitors share one user ID unless you enable Supabase auth
- **No bundled file upload storage:** configure R2/S3 if you need uploads
- **External API costs:** Exa + LLM usage are usage-based
- **Image tag pinned** in `render.yaml`; sync after upstream releases

---

## Security & license

TLS at Render's edge. Postgres encrypted at rest on Render. Never commit API keys. Rotate `EXA_API_KEY` and LLM keys in the Dashboard if exposed.

Report upstream vulnerabilities: [miurla/morphic security](https://github.com/miurla/morphic/security)

- **Morphic:** [Apache-2.0](https://github.com/miurla/morphic/blob/main/LICENSE)
- **This template wrapper:** [MIT](./LICENSE)

---

<p align="center">
  <a href="https://render.com/deploy-template/api/github/start?template_repo=morphic-render-template">
    <img src="https://render.com/images/deploy-to-render-button.svg" alt="Deploy to Render" />
  </a>
  &nbsp;
  <a href="https://dashboard.render.com/register?utm_source=github&utm_medium=referral&utm_campaign=ojus_demos&utm_content=footer_link">
    Sign up on Render
  </a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ojusave/morphic-render-template">GitHub</a>
</p>
