# SLO Fundamentals: SLIs, Error Budgets and Burn-Rate Alerts

## 1. Vocabulary

| Term | What it is | Example |
|---|---|---|
| **SLI** (Service Level Indicator) | A measurement, usually a ratio `good events / valid events` | non-5xx responses / all responses |
| **SLO** (Service Level Objective) | A target for an SLI over a time window | 99.5% of requests succeed over a rolling 30 days |
| **Error budget** | `1 − SLO`: how much failure is allowed in the window | 0.5% of requests, about 3.6 h of full downtime per 30 days |
| **SLA** (Service Level Agreement) | A contract with penalties, usually looser than the SLO | Not needed for personal projects |

The error budget is the most useful of the four. While budget is left, ship features and
take risks. When it is spent, work on reliability.

## 2. The four parts of implementing an SLO

It is tempting to think of SLOs as two jobs: collecting metrics and monitoring them. Those are
the technical core, but there is a step before and a step after:

| Part | What you do | Output |
|---|---|---|
| **0. Define** (on paper, first) | Choose the user journeys, decide what counts as a good and a valid event, pick the target and window | SLO document (§6, §7) |
| **1. Collect** | Instrument the app (status counts, latency histograms), add an outside probe, store the data | Raw metrics in Prometheus / Grafana Cloud |
| **2. Monitor** | **Compute** the SLI, compliance and remaining budget; **show** them on a dashboard; **alert** on burn rate | Recording rules, dashboard, alerts |
| **3. Act** | Follow an error budget policy; review the SLO every few months | Decisions: ship or fix, tighten or loosen the target |

- **Define first.** It decides what you collect. Skip it and you end up with lots of metrics
  and still can't say whether users are happy. For a typical web app, part 1 then shrinks to
  two metrics and one probe.
- **Act is what makes it worth doing.** For a personal project it can be one line in the SLO
  document, but without it the SLO is just a chart.

## 3. Common SLI types

| SLI | Good event | Fits |
|---|---|---|
| Availability | Response is not 5xx | HTTP APIs, web apps |
| Latency | Response served in under a threshold (e.g. 300 ms) | Anything a user waits on |
| Freshness | Data updated within X minutes | Caches, dashboards, scrapers |
| Correctness | Output matches the expected result | Data pipelines |
| Completion | Scheduled job finished successfully and on time | Cron and batch jobs |

Rules of thumb:

- **Measure from the user's side**: at the load balancer, the reverse proxy or an outside probe.
  The app can't report its own failures while it is down.
- **Start with 1–2 SLIs per service.** Availability plus latency covers most web apps.
- **Define "valid" events.** Leave health checks, bots and 4xx client errors out of the
  denominator.

## 4. Error budget table (30-day window)

| SLO | Allowed downtime / 30 days |
|---|---|
| 99% | 7.2 h |
| 99.5% | 3.6 h |
| 99.9% | 43.2 min |
| 99.95% | 21.6 min |
| 99.99% | 4.3 min |

Each extra nine costs about 10× more effort. Base the target on what you measure today,
set slightly below it, not on an aspirational number. One VPS or a free tier often can't
reach 99.9%.

**Low traffic:** at 50 requests/day one failure costs 2% of that day. Use a long window
(28–30 days) and/or a synthetic probe that hits the service every minute, so the SLI has a
steady flow of events.

## 5. Burn rate and alerting

**Burn rate** = how fast you are spending the budget compared with the rate that uses it up
exactly at the end of the window.

- Burn rate 1 → budget runs out exactly at the end of the 30 days.
- Burn rate 14.4 → 2% of the monthly budget is gone in 1 hour (14.4 × 1 h / 720 h = 0.02).

Alerting on every single error causes alert fatigue. Alerting on burn rate means you are
notified only when the SLO is actually at risk. The SRE Workbook recommends
**multi-window, multi-burn-rate** alerts:

| Severity | Burn rate | Long window | Short window | Budget used when it fires |
|---|---|---|---|---|
| Page | 14.4 | 1 h | 5 min | 2% |
| Page | 6 | 6 h | 30 min | 5% |
| Ticket | 1 | 3 days | 6 h | 10% |

An alert fires only when **both** windows are above the threshold. The long window
shows that the problem is significant. The short window shows that it is still happening,
so the alert clears quickly after a fix.

Condition for the first rule, for a 99.5% SLO (error budget 0.005):

```promql
(
  sum(rate(http_server_requests_seconds_count{job="my-app",status=~"5.."}[1h]))
  /
  sum(rate(http_server_requests_seconds_count{job="my-app"}[1h]))
) > (14.4 * 0.005)
and
(
  sum(rate(http_server_requests_seconds_count{job="my-app",status=~"5.."}[5m]))
  /
  sum(rate(http_server_requests_seconds_count{job="my-app"}[5m]))
) > (14.4 * 0.005)
```

Writing these by hand is error-prone. Tools such as Sloth and Pyrra generate them (see §8).

## 6. One-page SLO document template

Keep one per service, next to the code:

```markdown
# SLO: <service>

- **Users / what they care about:** ...
- **SLI:** <good events> / <valid events>, measured at <where>
- **Excluded:** health checks, 4xx, planned maintenance
- **Objective:** 99.5% over rolling 30 days
- **Error budget:** ~3.6 h / 30 days
- **Alerts:** page on 14.4× (1h/5m) and 6× (6h/30m); ticket on 1× (3d/6h)
- **Budget exhausted policy:** freeze features, fix reliability until back within budget
- **Review date:** <every quarter>
```

### Where to keep the SLO document

Store it in the **same Git repository as the service**, versioned with the code, not in a
wiki or notes app:

```
bookmarks-api/
├── src/
├── docs/
│   └── slo.md             ← human-readable SLO document
├── slo/
│   └── bookmarks-api.yaml ← machine-readable spec (Sloth/OpenSLO), optional
└── README.md              ← links to docs/slo.md
```

Why:

1. **The SLO depends on the code.** It names endpoints, metric names and exclusions. A
   renamed route or a new metrics library means the SLO must change too. In the same repo,
   both changes go in one commit or PR.
2. **History.** `git log docs/slo.md` shows when and why a target changed, which is what you
   need at the quarterly review.
3. **Easy to find.** Anyone who opens the repo finds it, including you months later.
   A wiki page tends to get lost and go stale.
4. **SLOs as code.** With the Sloth/OpenSLO YAML in the repo, CI can generate and deploy the
   alert rules. The document and the alerts come from the same place and can't drift apart.

**Exception:** when several repos form one user-facing journey (frontend plus APIs), the SLO
belongs to the whole journey. Keep it in the repo that owns the user-facing part, or in a
shared ops/infra repo.

## 7. Example: a filled-in SLO definition

A small personal web API (Spring Boot behind a reverse proxy on one VPS). Use it as a
starting point and swap in your own names and numbers.

```markdown
# SLO: bookmarks-api

## Context
- **What it is:** REST API behind my bookmarks web app
- **Users:** me plus a few friends, mostly using it in the evening
- **What they care about:** pages load, and saving a bookmark doesn't fail

## SLO 1: Availability
- **SLI:** HTTP responses that are not 5xx, divided by all valid HTTP responses
- **Measured at:** Nginx access logs / Actuator metric `http_server_requests_seconds_count`
- **Valid events:** all requests to `/api/**`
- **Excluded:** `/actuator/**` (health checks), 4xx responses (client errors)
- **Objective:** 99.5% over a rolling 30 days
- **Error budget:** 0.5%, about 3.6 hours of full downtime in 30 days

## SLO 2: Latency
- **SLI:** valid requests served in under 500 ms, divided by all valid requests
- **Measured at:** `http_server_requests_seconds_bucket{le="0.5"}`
- **Valid events:** same as SLO 1, successful responses only (2xx/3xx)
- **Objective:** 95% over a rolling 30 days
- **Error budget:** 5% of requests may be slower than 500 ms

## Outside probe
- Uptime Kuma checks `GET /api/ping` every 60 s from outside the VPS.
  It catches the case where the app is down and reports nothing.

## Alerts (delivered to ntfy.sh on my phone)
- **Page:** budget burning 14.4× (1h and 5m windows) or 6× (6h and 30m windows)
- **Ticket (a GitHub issue / note to self):** 1× burn over 3 days

## Error budget policy
- Budget left: deploy as usual
- Budget spent: no new features until the 30-day SLI is back above target.
  Fix the cause first.

## Review
- Every 3 months, or after any page. If I never come close to spending the budget,
  consider tightening the target. If alerts fire for things I don't care about,
  fix the SLI.
```

Why these numbers work as a starting point:

- **99.5% availability** is realistic for one VPS with occasional deploys and reboots.
  99.9% would allow only 43 minutes a month, and one bad deploy could use all of it.
- **The latency target is looser (95%)** than availability because a slow request still
  works, while a failed one doesn't.
- **Only two SLIs.** That's enough to start. Add more once these feel routine.

## 8. Tooling for personal projects

| Tool | Role |
|---|---|
| Uptime Kuma (self-hosted), UptimeRobot, Better Stack | Outside synthetic probes: availability seen from outside |
| OpenTelemetry / Micrometer / Prometheus client libs | Instrument the app (request counts by status, latency histograms) |
| Prometheus + Alertmanager + Grafana | Store metrics, evaluate rules, dashboards, alerts |
| Grafana Cloud free tier | Hosted version of the above, includes an SLO app |
| [Sloth](https://sloth.dev) / [Pyrra](https://github.com/pyrra-dev/pyrra) | Write SLOs in YAML, generate recording rules and burn-rate alerts |
| ntfy.sh, Telegram, Discord webhooks | Cheap alert delivery for a one-person team |

### Sloth example

```yaml
version: "prometheus/v1"
service: "my-app"
slos:
  - name: "requests-availability"
    objective: 99.5
    description: "Non-5xx responses over all responses"
    sli:
      events:
        error_query: sum(rate(http_server_requests_seconds_count{job="my-app",status=~"5.."}[{{.window}}]))
        total_query: sum(rate(http_server_requests_seconds_count{job="my-app"}[{{.window}}]))
    alerting:
      name: MyAppHighErrorRate
      page_alert:
        labels:
          severity: critical
      ticket_alert:
        labels:
          severity: warning
```

`sloth generate -i slo.yaml` outputs Prometheus rules that implement the multi-window
alerts from §5.

### Java / Spring Boot note

Actuator + Micrometer already publish `http_server_requests_seconds`. For a latency SLI you
need a bucket at your threshold:

```properties
management.metrics.distribution.slo.http.server.requests=500ms
```

Latency SLI = `rate(..._bucket{le="0.5"}[w]) / rate(..._count[w])`.

## Going deeper

- Google SRE Book, ch. 4 "Service Level Objectives": https://sre.google/sre-book/service-level-objectives/
- SRE Workbook, ch. 2 "Implementing SLOs" and ch. 5 "Alerting on SLOs" (where the burn-rate table comes from): https://sre.google/workbook/
- *Implementing Service Level Objectives*, Alex Hidalgo (O'Reilly)
- OpenSLO, a vendor-neutral YAML spec for SLOs as code: https://openslo.com. Compare it with
  Sloth's format to see the trade-off between being portable and being tied to Prometheus.
- Next topics to study: request-based vs. window-based SLIs, SLOs for batch jobs, error budget policies.
