---
title: NutsNews Observability VPS
description: 'Operate the private production dashboard, daily report, and email alerts.'
wiki:
  source_route: /technical/nutsnews-observability-vps
  simple_route: /simple/nutsnews-observability-vps
  slug: nutsnews-observability-vps
  primary_diagram:
    file: diagrams/NUTSNEWS_OBSERVABILITY_VPS.mmd
    accTitle: NutsNews observability signal and alert flow
    accDescr: >-
      The VPS collector checks the publishing path and standby, updates the
      dashboard, and sends email. A Cloudflare Tunnel routes authenticated
      dashboard traffic. An external Grafana probe checks the heartbeat.
  status: draft
  collection: platform-and-data
  section: core-platform
  order: 910
  approval:
    state: unreviewed
    publishing: allowed
    reviewed_by: pending
    reviewed_on: pending
    technical_source_hash: 78c162e8ba317e67a39dcbeff866067660716f22e52ee7858f5ab3ce462e23db
---
# NutsNews Observability VPS

[Observability](https://observability.nutsnews.com/) runs on the NutsNews web VPS. It monitors the public site and article API, article publishing and delivery, the Vercel standby, Cloudflare Workers, production PostgreSQL, RSS sources, the primary AI reviewer, the OpenAI fallback, and backend backups. Source and deployment units live in [nutsnews-observability](https://github.com/ramideltoro/nutsnews-observability).

## Alerts and daily report

The collector polls fast checks every 30 seconds, including primary VPS readiness. Backup telemetry, RSS source health, translated edge feeds, DNS failover controller heartbeat, Vercel standby readiness, and kernel memory evidence update every five minutes. It emails the configured owner on a new warning or critical check, a severity change, or recovery. The dashboard lists open incidents above recent grouped history. The daily report runs at 8:00 a.m. New York time, with one report per local calendar date. The mobile-friendly HTML report leads with checks that need attention, publishing totals, a seven-day publishing chart in New York time, and bars for RSS success and VPS capacity. Detailed health checks, recent stories, and incident changes follow. The charts render from HTML without external images. Each report includes a readable plain-text version. A missing history query leaves the graph unavailable for that report.

Publishing freshness warns after six hours without a new article and becomes critical after twelve. Delivery compares the latest published article with the PostgreSQL feed snapshot, then compares that snapshot with the public API and all six Cloudflare edge languages. A missing publication warns after five minutes and becomes critical after fifteen. English edge severity changes require three consecutive observations to account for KV propagation. The scheduler uses its own 12-minute and 20-minute thresholds. Source health warns below 85% and becomes critical below 25%. VPS CPU load uses a five-minute average and three consecutive observations. Critically low disk or memory headroom alerts immediately. Kernel evidence from the operations collector warns on one out-of-memory kill within 24 hours and becomes critical on repeated kills.

The primary AI check verifies `qwen2.5:3b` is installed and reachable at `https://ai.nutsnews.com/health`. The OpenAI check detects HTTP 429 and other technical failures from real review records without submitting additional AI requests. When both paths fail, restore one provider and confirm that a new story reaches the public feed. Review records created from provider failures can keep older candidates from being retried by the normal cycle.

## Access and deployment

A dedicated Cloudflare Tunnel routes the hostname to loopback port 4727. The web and collector units use separate unprivileged users. Only the collector receives the database and sending credentials. The dashboard requires an authorized Google identity with a verified email address that matches the single configured owner. The public heartbeat returns only a generic status.

Use the following authorized redirect URI on the selected Google OAuth web client.

```text
https://observability.nutsnews.com/api/auth/callback/google
```

The production NutsNews OAuth client registered this redirect on December 8, 2026. Google accepted the redirect, the allowlisted owner reached the dashboard through Google sign-in, and a fresh unauthenticated request received HTTP 401.

The external Grafana synthetic probe polls the heartbeat every two minutes from Ohio. Its separate alert uses the existing NutsNews operations email contact point. It covers an unavailable web process, stale collector output, sustained delivery failures, or missing external telemetry.

### Email delivery

The collector sends daily reports, incidents, and recoveries through Cloudflare Email Service. Its authenticated Worker accepts messages from the VPS and uses a send binding restricted to the observability sender and verified destination. The monitor credential lives in its root-owned `monitor.env` on the VPS. The Worker stores accepted message receipts for 24 hours, and the collector keeps pending messages in the existing outbox until Cloudflare accepts them. Sends to the verified destination are free. [Cloudflare pricing](https://developers.cloudflare.com/email-service/platform/pricing/)

## Triage

| Observation | First checks |
| --- | --- |
| Website or article API fails | Compare the public homepage, public article API, origin readiness, and the independent Grafana public-availability signals |
| Publishing is stale | Check scheduler and AI reviewer status. Confirm a fresh publication timestamp in the database and public API |
| Database feed snapshot is behind | Check Worker refresh logs and subrequest budget. Compare the newest published row with the saved snapshot |
| Public or edge delivery is behind | Compare the saved snapshot with public API results and the Cloudflare snapshot. Inspect revalidation, cache purge, and edge publish logs |
| Vercel standby is unhealthy | Probe `/readyz` on the standby and inspect the status and Vercel error code. HTTP 402 `DEPLOYMENT_DISABLED` requires account or deployment investigation |
| RSS source coverage drops | Review the failed publisher endpoints and HTTP statuses listed on the dashboard |
| VPS out-of-memory events | Identify the killed process and check the affected cgroup's limit, Docker restart count, and host memory headroom |
| OpenAI HTTP 429 | Check the fallback project's credits and limits. Confirm a later production review succeeds |
| Primary AI health fails | Check `nutsnews-article-ai`, `nutsnews-article-ai-tunnel`, and the `nutsnews-article-ollama` container on the web VPS |
| Monitor heartbeat fails | Check the monitor, dashboard, and tunnel services and the last persisted snapshot |
| Report delivery fails | Check the monitor journal for email provider status and the queued outbox |

Inspect the three units and the monitor journal on the NutsNews VPS.

```bash
systemctl status nutsnews-observability-monitor nutsnews-observability-web nutsnews-observability-tunnel
journalctl -u nutsnews-observability-monitor --since today
curl -fsS https://observability.nutsnews.com/healthz
```

Configuration belongs in root-owned files under `/etc/nutsnews-observability/`. The monitor persists the latest snapshot, incident history, and email outbox under `/var/lib/nutsnews-observability/`. Keep that state during deployments so existing alerts and daily reports stay deduplicated. See the source repository for release installation and verification.

## December 8, 2026 publishing and reviewer incident

The Worker published a story at 5:05 a.m. New York time. Its run then had eight subrequests left and deferred the entire feed refresh because the cost bundled PostgreSQL, cache invalidation, and all six locale snapshots. The story remained absent from the public feed. Recovery refreshed the durable PostgreSQL snapshot, revalidated the primary Next.js cache, purged the Cloudflare `public-feed` tag, and updated the six derived KV locale snapshots. The story was confirmed on the homepage, the public API, and the edge feed.

The Worker now reserves budget for durable snapshot refresh before publishing. It budgets reader cache and locale updates independently, with English first. It avoids retrying an HTTP 402 cache response. The regression test covers a run with eight requests left. [Worker change](https://github.com/ramideltoro/nutsnews-worker/pull/188)

The old home AI tunnel was offline, so `ai.nutsnews.com` now uses a dedicated tunnel to the web VPS. The reviewer and Ollama listen on loopback. The Ollama container is capped at three CPUs and 4,200 MB of memory. Review and translation smoke checks passed. The production Worker allows up to 28 seconds for this reviewer before using OpenAI. The service and tunnel load root-owned environment files under `/etc/nutsnews-article-ai/`. [Reviewer deployment files](https://github.com/ramideltoro/nutsnews-observability/tree/main/deploy/reviewer)

The investigation found a December 5 memory-cgroup kill of the production Next.js process. The app had a 768 MiB hard limit and was using about 690 MiB. The infrastructure change raises the hard limit to 1,280 MiB with the existing 512 MiB reservation. Use the protected Ansible apply workflow, then verify the Docker limit and the primary `/readyz` response. To restore the previous limit, revert the infrastructure change and apply the reviewed revert through the same workflow. [Infrastructure change](https://github.com/ramideltoro/nutsnews-infra/pull/584)

## December 8 translated feeds and RSS recovery

An article reached the saved database feed and the first edge languages. Swiss German, German, and Greek stayed on the previous publication after the ingestion run exhausted its remaining subrequests. The three KV keys were backfilled from the saved feed. The controller reconciles all six snapshots through a private Workers service binding before dispatching scheduled ingestion. Reconciliation reads the saved feed, skips unchanged KV content, and honors the Worker write pause and edge publishing feature flag. It does not refresh the database snapshot or submit article reviews. [Worker change](https://github.com/ramideltoro/nutsnews-worker/pull/189) · [Scheduling and relay fix](https://github.com/ramideltoro/nutsnews-worker/pull/190)

RSS health now persists before optional ingestion work and also persists when backpressure defers article review. This keeps actual publisher checks visible in the dashboard. Good News Network moved its Good Earth archive, and the Worker uses the publisher's current feed while retaining the existing source identity. The Worker reads the seven published Smithsonian feeds through an authenticated, allowlisted route on the web VPS. The service uses ordinary HTTPS, rejects unknown publisher paths, and limits response size and request time. The Worker uses manual redirect handling and rejects redirect responses without forwarding the credential. Deploy the matching `local-ai-service/server.mjs` before the Worker depends on that route. [Good Earth archive](https://www.goodnewsnetwork.org/category/news/inspiring/earth/)

The Vercel standby remained disabled. The protected redeploy reused the exact source already running on the primary VPS. Vercel rejected it while staging because the team exceeded Hobby fair-use limits. Watch the standby readiness warning until Vercel lifts the team block and a verified deployment is serving `/readyz`. [Vercel redeploy](https://github.com/ramideltoro/nutsnews/actions/runs/42763381106/attempts/2)
