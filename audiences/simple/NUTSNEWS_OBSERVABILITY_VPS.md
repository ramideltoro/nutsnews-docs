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

The NutsNews Observability VPS runs a private status dashboard, a daily report, and email alerts for NutsNews.

The source and deployment units live in the [nutsnews-observability](https://github.com/ramideltoro/nutsnews-observability) repository.

## What it monitors

Observability checks these production components.

- the public site
- the feed API
- publishing and whether new stories reach readers
- the Vercel standby
- Cloudflare Workers
- production PostgreSQL
- RSS sources
- the primary AI reviewer
- the OpenAI fallback
- backend backups

## Alerts and daily report

Cloudflare Email Service sends the daily report and incident alerts to the verified inbox. If Cloudflare cannot accept a message, the collector keeps it queued and tries again.

The collector runs fast checks every 30 seconds. Backup telemetry, RSS source health, translated feeds, standby readiness, the DNS failover heartbeat, and out-of-memory events update every five minutes. The dashboard shows open incidents first and groups repeated events in the incident history.

The owner receives an email when any of these events occurs.

- a check becomes warning or critical
- a check changes severity
- a check recovers

The daily report runs at 8:00 a.m. New York time. There is one report per local calendar date. On your phone, the first section shows checks that need attention. The email then shows how many articles were published, along with charts for the past seven days, RSS feed success, disk use, and memory use. Details and incident changes are lower in the email. Charts do not require loading images.

The publishing check warns after six hours without a new story and becomes critical after twelve. Separate checks track whether the newest story reaches the saved feed, public API, and all six Cloudflare edge languages. They warn after five minutes of publishing lag and become critical after fifteen. The English edge check confirms changes over three readings. RSS source coverage warns below 85% and becomes critical below 25%. The VPS memory check warns when the kernel kills a process and becomes critical if it happens more than once in 24 hours.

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
| New stories are missing from the feed | Check whether the saved feed, public API, or Cloudflare edge feed is behind |
| Vercel standby is unhealthy | Check the standby readiness response and the error shown in the dashboard |
| RSS source coverage drops | Review the failed publishers and HTTP statuses shown in the dashboard |
| OpenAI HTTP 429 | Check the fallback project's credits and limits. Confirm a later production review succeeds |
| Primary AI health fails | Check the reviewer, Ollama, and its Cloudflare Tunnel on the web VPS |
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

## December 8, 2026 incident

A new article was saved, but the Worker had too few requests left to run its combined feed refresh. The saved feed and reader caches were refreshed, and the article appeared on the homepage, public API, and edge feed. The Worker now reserves requests for the saved feed before publishing and updates caches separately.

The primary AI reviewer moved from the offline home tunnel to the web VPS. A test review and translation both succeeded. The dashboard now checks that its model is reachable.

The production web app had also hit its container memory limit on December 5. The infrastructure change gives the app more memory headroom. The dashboard now checks for new out-of-memory kills on the VPS.

Later on December 8, the Swiss German, German, and Greek feeds missed an update when the ingestion run ran short of requests. The feeds were restored from the saved database feed. A scheduled check now fills in any edge feeds the ingestion run left behind.

The Worker now saves RSS check results even when it delays article review. It also uses Good News Network's current Good Earth feed and retrieves the seven Smithsonian feeds from the publishing VPS. The Vercel standby continues to show a warning because Vercel blocked the team's redeploy for exceeding Hobby fair-use limits.
