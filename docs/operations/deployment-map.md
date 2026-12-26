# Deployment map, and how to pause or resume

What production runs on, how the pieces connect, and how to switch it off and on
again. First-time setup steps live in [DEPLOYMENT.md](../../DEPLOYMENT.md); this
is the picture of the result.

Checked against the live services on **2026-12-27**, when the site was being
paused.

## The map

```mermaid
flowchart LR
  visitor([Visitor's browser])
  admin([Moderator's browser])

  subgraph github[GitHub: grail-radar/crown-watch]
    repo[Repository<br/>main branch]
    actions[Actions cron<br/>rss-poll, site-watch-poll,<br/>digest-weekly]
    ci[Actions CI<br/>ci.yml]
  end

  cf[Cloudflare<br/>registrar and DNS<br/>crownswatch.org]
  web[Vercel: crown-watch-web<br/>Next.js, apps/web<br/>Analytics, Speed Insights]
  api[Render: crown-watch-api<br/>NestJS in Docker, apps/api]
  db[(Neon<br/>Postgres)]

  rss[5 watch publications<br/>RSS]
  stores[5 brand stores<br/>product pages]
  claude[Anthropic API<br/>extraction]
  tg[Telegram bot<br/>@crownwatch_en, @crownwatch_ua]
  resend[Resend<br/>weekly digest]

  visitor -->|DNS lookup| cf
  cf -->|A and CNAME records| web
  visitor -->|HTTPS| web
  web -->|API_URL, every page view| api
  admin -->|x-admin-token| api

  repo -->|push to main| web
  repo -->|push to main| api
  repo --> ci
  actions -->|RSS every 20 min<br/>stores hourly<br/>digest Fri 15:00 UTC| api

  api -->|DATABASE_URL| db
  api -->|reads| rss
  api -->|reads| stores
  api -->|raw articles| claude
  api -->|drop alerts| tg
  api -->|email| resend
```

## Every service

| Service | What it does here | Where it is configured | State on 2026-12-27 |
|---|---|---|---|
| **Cloudflare** | Registrar and DNS for `crownswatch.org`. Apex `A 76.76.21.21`, `www` CNAME to `cname.vercel-dns.com`. | Cloudflare dashboard | Active. Registration expires **2027-07-25** |
| **Vercel** | Hosts the Next.js site. Project `crown-watch-web`, root `apps/web`, Node 24, functions in `iad1`, deploys from `main`. | Vercel dashboard; one variable, `API_URL` | **Paused** |
| **Render** | Runs the NestJS API as a Docker web service, `crown-watch-api`, on the free plan. | [`render.yaml`](../../render.yaml), secrets in the dashboard | **Suspended** |
| **Neon** | Production Postgres, `crown-watch-db`, in AWS Frankfurt, about 45 MB. Holds all brands, watches, drops and subscribers. | `DATABASE_URL` on Render | **Paused by Neon** after passing the free plan's 100 compute hours for the month. The allowance resets on 2027-01-01 |
| **GitHub Actions** | Wakes the API and triggers polling; also runs CI. Secrets `API_BASE_URL`, `ADMIN_TOKEN`. | [`.github/workflows/`](../../.github/workflows) | All three schedules off: GitHub disabled them for repo inactivity. CI still runs on pushes and PRs |
| **Anthropic API** | Turns articles into brands and candidate drops. Billed per use. | `ANTHROPIC_API_KEY` on Render | Idle while the API is off |
| **Telegram** | Bot posting drops to `@crownwatch_en` and `@crownwatch_ua`. | `TELEGRAM_*` on Render | Idle while the API is off |
| **Resend** | Sends the weekly digest. | `RESEND_API_KEY`, `DIGEST_FROM` on Render | Idle while the API is off |
| **Google Search Console** | Verified through a TXT record on the domain. | Cloudflare DNS | Active, nothing running |

Not part of production, whatever older documents say: Redis/BullMQ, Stripe,
Meilisearch, Railway and Fly.io. Redis exists only in `docker-compose.yml`. The
API has Sentry support, but production never set `SENTRY_DSN`. No partner
Telegram groups were configured either.

## Pause

Order matters only in that the schedules should be off before the API is, or
they fail every run.

1. **GitHub Actions**: disable `RSS poll`, `Site-watch poll`, `Weekly digest`.
2. **Vercel**: `crown-watch-web` → Settings → General → **Pause Project**.
   Visitors get `503 DEPLOYMENT_PAUSED`.
3. **Render**: `crown-watch-api` → Settings → **Suspend Web Service**.
4. **Neon**: nothing to switch off; it sleeps after 5 idle minutes. Take a dump
   before a long pause, because it is the only thing here that cannot be rebuilt
   from this repository. It has to be within its monthly limit to be read:
   ```bash
   pg_dump "<neon-url>" --format=custom --file=crown-watch.dump
   ```
   Keep the dump out of this repository. It is public, and the dump contains
   subscribers' email addresses.

Do not delete the Vercel project, the Render service or the Neon project:
their settings and environment variables would all have to be recreated by hand.

## Resume

1. **Neon**: open the project and confirm it is not over its monthly limit.
2. **Telegram**: decide whether catch-up posts are acceptable. The API runs its
   own store check every hour while it is awake, so resuming Render is enough to
   start posting. After months away the stores will have changed a lot. A store
   with more than 10 changes is held for review, but one with fewer posts
   straight to the channels. To prevent that, blank `TELEGRAM_BOT_TOKEN` on
   Render first and keep a copy of it. See the
   [site-watch runbook](./site-watch-runbook.md).
3. **Render**: resume the service, then wait for
   `https://crown-watch-api.onrender.com/health` to return
   `{"status":"ok","db":"up"}`. The first start is slow.
4. **Vercel**: Settings → General → **Resume Project**, then load
   <https://crownswatch.org>.
5. **GitHub Actions**, last:
   ```bash
   gh workflow enable rss-poll.yml
   gh workflow enable site-watch-poll.yml
   gh workflow enable digest-weekly.yml
   ```

## Already broken before the pause

Resuming the services will not fix these.

- **The free database allowance is too small for how this runs.** Neon counted
  110 compute hours in December against a limit of 100, and paused the database.
  The API then could not start: it runs migrations on boot, could not reach the
  database (`P1001`), and exited. That took the site down. What kept the
  database awake was not traced. Every page view queries it, crawlers included,
  and the API polls every 15 minutes while awake. Cache pages or poll less often
  before resuming, or it will run out again.
- **LLM extraction failed on every article.** The last run, 2026-10-10, reported
  30 errors and 0 processed. Check the Anthropic key and its credit.
- **The weekly digest reached nobody.** Every send on 2026-10-16 failed.
  `crownswatch.org` has no Resend DNS records, so the likely cause is an
  unverified sending domain.
- **Two of the five store watchers were held for review** on 2026-10-10.
- **GitHub disables schedules after 60 days without repository activity.** That
  is what stopped polling in October, and it will happen again.
