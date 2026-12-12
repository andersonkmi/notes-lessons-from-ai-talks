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

## 2. Common SLI types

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

## 3. Error budget table (30-day window)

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

## 4. Burn rate and alerting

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

Writing these by hand is error-prone. Tools such as Sloth and Pyrra generate them (see §6).

## 5. One-page SLO document template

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

## 6. Tooling for personal projects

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
alerts from §4.

### Java / Spring Boot note

Actuator + Micrometer already publish `http_server_requests_seconds`. For a latency SLI you
need a bucket at your threshold:

```properties
management.metrics.distribution.slo.http.server.requests=300ms
```

Latency SLI = `rate(..._bucket{le="0.3"}[w]) / rate(..._count[w])`.

## Going deeper

- Google SRE Book, ch. 4 "Service Level Objectives": https://sre.google/sre-book/service-level-objectives/
- SRE Workbook, ch. 2 "Implementing SLOs" and ch. 5 "Alerting on SLOs" (where the burn-rate table comes from): https://sre.google/workbook/
- *Implementing Service Level Objectives*, Alex Hidalgo (O'Reilly)
- Next topics to study: request-based vs. window-based SLIs, SLOs for batch jobs, error budget policies.
