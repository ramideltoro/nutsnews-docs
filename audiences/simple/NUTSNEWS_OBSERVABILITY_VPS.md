---
title: NutsNews Observability VPS
description: >-
  How the NutsNews observability VPS runs the private dashboard, daily report,
  and email alerts, and what to check when something breaks.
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

The NutsNews Observability VPS runs a private status dashboard, a daily report, and email alerts for NutsNews.

The source and deployment units live in the [nutsnews-observability](https://github.com/ramideltoro/nutsnews-observability) repository.

## What it monitors

Observability checks these production components.

- the public site
- the feed API
- publishing
- Cloudflare Workers
- production PostgreSQL
- RSS sources
- the home AI reviewer
- the OpenAI fallback
- backend backups

The service had about 60 GB free disk and 7.7 GB available RAM when it was installed.

## Alerts and daily report

The collector runs fast checks every 30 seconds. Backup telemetry and RSS source health update every five minutes.

The owner receives an email when any of these events occurs.

- a check becomes warning or critical
- a check changes severity
- a check recovers

The daily report runs at 8:00 a.m. New York time. There is one report per local calendar date. On your phone, the first section shows checks that need attention. The email then shows how many articles were published, along with charts for the past seven days, RSS feed success, disk use, and memory use. Details and incident changes are lower in the email. Charts do not require loading images.

Publishing and the edge feed are considered degraded after six hours without fresh content and critical after twelve hours. The scheduler has its own 12-minute and 20-minute thresholds. This helps catch a pipeline that is still running but has stopped approving stories.

The OpenAI check detects HTTP 429 and other technical failures from real review records without sending extra AI requests. When both provider paths fail, restore one provider and confirm that new stories reach the public feed. Review records created from provider failures can keep older candidates from being retried by the normal cycle.

## Access and deployment

A dedicated Cloudflare Tunnel routes the hostname to loopback port 4727. The web and collector units use separate unprivileged users. Only the collector gets the database and sending credentials.

The dashboard requires an authorized Google identity with a verified email address that matches the single configured owner. The public heartbeat returns only a generic status.

Add the following URI to the authorized redirects for the existing NutsNews Google OAuth web client.

```text
https://observability.nutsnews.com/api/auth/callback/google
```

The callback is registered in Google Cloud. The owner signed in to the dashboard successfully on December 8, 2026.

## External monitoring

Grafana runs an external synthetic probe that checks the heartbeat every two minutes from Ohio. Its separate alert uses the existing NutsNews operations email contact point.

The probe and its separate alert cover these failures.

- an unavailable web process
- stale collector output
- sustained delivery failures
- missing external telemetry

## Triage

| Observation | First checks |
| --- | --- |
| Website or article API fails | Compare the public homepage, public article API, origin readiness, and the independent Grafana public-availability signals |
| Publishing is stale | Check scheduler and AI reviewer status. Confirm a fresh publication timestamp in the database and public API |
| OpenAI HTTP 429 | Check the fallback project's credits and limits. Confirm a later production review succeeds |
| Home AI health fails | Check the home server and Cloudflare Tunnel. The fallback remains independently monitored |
| Monitor heartbeat fails | Check the monitor, dashboard, and tunnel services and the last persisted snapshot |
| Report delivery fails | Check the monitor journal for email provider status and the queued outbox |

Run the following commands on the NutsNews VPS to inspect the services and journal.

```bash
systemctl status nutsnews-observability-monitor nutsnews-observability-web nutsnews-observability-tunnel
journalctl -u nutsnews-observability-monitor --since today
curl -fsS https://observability.nutsnews.com/healthz
```

## Configuration and state

Configuration belongs in root-owned files under `/etc/nutsnews-observability/`.

The monitor persists the latest snapshot, incident history, and email outbox under `/var/lib/nutsnews-observability/`.

Keep that state during deployments so existing alerts and daily reports stay deduplicated.

See the source repository for release installation and verification.
