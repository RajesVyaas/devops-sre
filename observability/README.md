# Observability
- Alert on symptoms (errors, latency) first, causes (disk, restarts) second.
- Every page-level alert links to a runbook. Review alert noise monthly.
- Grafana: one service dashboard = RED metrics (Rate, Errors, Duration) + saturation.
- New Relic: APM traces and deploy markers; correlate with Prometheus alerts.
