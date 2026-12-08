---
title: NutsNews Observability VPS (Technical)
description: 'Operate the private production dashboard, daily report, and email alerts.'
wiki:
  source_route: /technical/nutsnews-observability-vps
  simple_route: /simple/nutsnews-observability-vps
  slug: nutsnews-observability-vps
  primary_diagram:
    file: diagrams/NUTSNEWS_OBSERVABILITY_VPS.mmd
    accTitle: NutsNews observability signal and alert flow
    accDescr: >-
      The VPS collector gathers production signals, updates the dashboard
      snapshot, and sends email. A Cloudflare Tunnel routes Google-authenticated
      dashboard traffic to the VPS. An external Grafana probe checks the
      heartbeat and routes separate alerts.
  status: draft
  collection: platform-and-data
  section: core-platform
  order: 910
  approval:
    state: unreviewed
    publishing: allowed
    reviewed_by: pending
    reviewed_on: pending
    technical_source_hash: afe96ee8604eaec5809572fb43a63befa786dbd52bbe73ae462d01e1b0b777b6
---
# NutsNews Observability VPS

[Observability](https://observability.nutsnews.com/) runs on the NutsNews web VPS and monitors the public site, the feed API, publishing, Cloudflare Workers, production PostgreSQL, RSS sources, the home AI reviewer, the OpenAI fallback, and backend backups. The VPS had about 60 GB free disk and 7.7 GB available RAM when the service was installed. Source and deployment units live in [nutsnews-observability](https://github.com/ramideltoro/nutsnews-observability).

## Alerts and daily report

The collector polls fast checks every 30 seconds. Backup telemetry and RSS source health update every five minutes. It emails the configured owner on a new warning or critical check, a severity change, or recovery. The daily report runs at 8:00 a.m. New York time, with one report per local calendar date. The mobile-friendly HTML report leads with checks that need attention, publishing totals, a seven-day publishing chart in New York time, and bars for RSS success and VPS capacity. Detailed health checks, recent stories, and incident changes follow. The charts render from HTML without external images. Each report includes a readable plain-text version. A missing history query leaves the graph unavailable for that report.

Publishing and the edge feed are degraded after six hours without fresh content and critical after twelve. The scheduler uses its own 12-minute and 20-minute thresholds. This catches a pipeline that is still running but has stopped approving stories. The OpenAI check detects HTTP 429 and other technical failures from real review records without submitting additional AI requests. When both provider paths fail, restore one provider and confirm that new stories reach the public feed. Review records created from provider failures can keep older candidates from being retried by the normal cycle.

## Access and deployment

A dedicated Cloudflare Tunnel routes the hostname to loopback port 4727. The web and collector units use separate unprivileged users. Only the collector receives the database and sending credentials. The dashboard requires an authorized Google identity with a verified email address that matches the single configured owner. The public heartbeat returns only a generic status.

Use the following authorized redirect URI on the selected Google OAuth web client.

```text
https://observability.nutsnews.com/api/auth/callback/google
```

The production NutsNews OAuth client registered this redirect on December 8, 2026. Google accepted the redirect, the allowlisted owner reached the dashboard through Google sign-in, and a fresh unauthenticated request received HTTP 401.

The external Grafana synthetic probe polls the heartbeat every two minutes from Ohio. Its separate alert uses the existing NutsNews operations email contact point. It covers an unavailable web process, stale collector output, sustained delivery failures, or missing external telemetry.

## Triage

| Observation | First checks |
| --- | --- |
| Website or article API fails | Compare the public homepage, public article API, origin readiness, and the independent Grafana public-availability signals |
| Publishing is stale | Check scheduler and AI reviewer status. Confirm a fresh publication timestamp in the database and public API |
| OpenAI HTTP 429 | Check the fallback project's credits and limits. Confirm a later production review succeeds |
| Home AI health fails | Check the home server and Cloudflare Tunnel. The fallback remains independently monitored |
| Monitor heartbeat fails | Check the monitor, dashboard, and tunnel services and the last persisted snapshot |
| Report delivery fails | Check the monitor journal for email provider status and the queued outbox |

Inspect the three units and the monitor journal on the NutsNews VPS.

```bash
systemctl status nutsnews-observability-monitor nutsnews-observability-web nutsnews-observability-tunnel
journalctl -u nutsnews-observability-monitor --since today
curl -fsS https://observability.nutsnews.com/healthz
```

Configuration belongs in root-owned files under `/etc/nutsnews-observability/`. The monitor persists the latest snapshot, incident history, and email outbox under `/var/lib/nutsnews-observability/`. Keep that state during deployments so existing alerts and daily reports stay deduplicated. See the source repository for release installation and verification.
