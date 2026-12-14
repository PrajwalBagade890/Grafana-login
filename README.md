# Spring Boot Monitoring with Prometheus and Grafana

## Requirements
Docker Desktop with Docker Compose. No local Java installation required.

## Run
```sh
docker compose up --build -d
docker compose ps
```
Open http://localhost:8080/actuator/prometheus to verify metrics. Open http://localhost:9090/targets and verify spring-boot is UP. Prometheus scrapes every 15 seconds.

Open http://localhost:3000 (default login admin/admin, change password when prompted). Open Dashboards > Spring Boot JVM Monitoring. A ready-made local dashboard is provisioned automatically. Alternatively import a community dashboard such as Grafana dashboard ID 11378 and select Prometheus; community dashboard compatibility may vary.

## Test alert safely
Open http://localhost:9090/alerts. The HighJvmMemoryUsage rule fires when heap usage exceeds 80% for one minute. To test without exhausting memory, temporarily change `> 80` to `> 0` in prometheus/alerts.yml and run `docker compose restart prometheus`. Wait approximately 90 seconds and verify Firing in Prometheus and the active alerts panel in Grafana. Restore `> 80`, restart Prometheus, and verify the alert clears under normal usage. This tests the rule pipeline, not actual memory exhaustion. No email notification service is configured.

## Generate HTTP traffic
PowerShell: `1..30 | ForEach-Object { Invoke-RestMethod http://localhost:8080/ }`

## Submission evidence
Capture screenshots of metrics endpoint, Prometheus UP target, Grafana dashboard and firing alert. Do not submit fabricated screenshots.

## Stop
`docker compose down`

Local demo only; ports are bound to localhost. Configuration supplied but Docker runtime not verified in the authoring environment.
