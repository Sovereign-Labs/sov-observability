# Sovereign Observability Stack

A comprehensive observability stack for monitoring Sovereign rollups in development environments.

## Components

- **Grafana** (v11.4.0) - Visualization and dashboards
- **Prometheus** - Metrics collection  
- **Loki** (v3.3.2) - Log aggregation
- **Tempo** (v2.6.1) - Distributed tracing
- **InfluxDB** (v2.7) - Time-series database
- **Telegraf** (v1.34) - System metrics collection
- **Grafana Alloy** (v1.5.1) - OpenTelemetry collector for logs and traces

## Quick Start

1. Start the observability stack:
   ```bash
   make start
   ```

2. Access Grafana at http://localhost:3000
   - Username: `admin`
   - Password: `admin123`

3. To monitor your rollup, start it with the Prometheus exporter:
   ```bash
   cd ../examples/demo-rollup/ && cargo run -- \
      --da-layer celestia \
      --rollup-config-path demo_rollup_config.toml \
      --genesis-config-dir ../test-data/genesis/demo/celestia \
      --prometheus-exporter-bind=0.0.0.0:9845
   ```

## Available Commands

```bash
make start    # Start all services
make stop     # Stop all services  
make restart  # Restart all services
make logs     # View logs for all services
make clean    # Clean up volumes and data
make help     # Show all available commands
```

## Custom Port Configuration

To use different ports, create a `.env` file or export environment variables:

```bash
# Copy the example file
cp different_ports.env .env

# Or export directly
export PROMETHEUS_PORT=9190
export GRAFANA_PORT=3100
export INFLUX_PORT=9096
export TELEGRAF_PORT=8096
export ALLOY_HTTP_PORT=5138
export ALLOY_GRPC_PORT=5137
```

## Data Sources

All data sources are automatically configured:
- **Prometheus** - Metrics from rollup and system
- **InfluxDB** - Time-series metrics via Telegraf
- **Loki** - Logs collection via Grafana Alloy
- **Tempo** - Distributed traces via OpenTelemetry

## Monitoring Rollup Data Directory

To monitor rollup file counts and disk usage:

1. Uncomment the volume mount in `docker-compose.yml` under telegraf service
2. Uncomment the `[[inputs.filecount]]` section in `telegraf/telegraf.conf`
3. Set the `ROLLUP_DATA_DIR` environment variable to your rollup data path

## Development Notes

- All services include health checks for reliable startup
- Data directories are excluded from git via `.gitignore`
- The stack is optimized for local development with minimal resource usage
- Celestia validator metrics are disabled by default (uncomment in `prometheus.yml` if needed)

## Continuous Integration

The repository includes a GitHub Actions workflow that automatically tests the observability stack:

- Runs on every push to main and pull requests
- Verifies that `make start` successfully starts all containers
- Checks that all services reach a healthy state
- Tests accessibility of key services (Grafana and Prometheus)
- Cleans up resources after testing

This ensures that the observability stack remains functional as changes are made to the repository.

## Saving Dashboard Changes

After editing a dashboard in Grafana:
1. Export it to JSON from the dashboard settings
2. Save to `grafana/dashboards/` directory
3. Changes will persist on next restart

## Alert Rules

`grafana/alerting/` holds Grafana alert rules in the file-provisioning format (not mounted by
`docker-compose.yml`). `relay-resync.yaml` backs the `relay_resync` dashboard: provision it
with `RELAY_RESYNC_INFLUX_UID` set to the Flux InfluxDB datasource uid, or recreate its two
rules in the Grafana UI from the queries in the file. Give them the labels the notification
policy uses to route the rollup alerts, so both reach the same contact point.

`relay-resync-prometheus.yaml` holds the same two rules on the runner's Prometheus metrics,
plus a third that fires when the exporter has not been scraped for 30 minutes (a pulled
exporter that is down cannot trigger the others). Provision it with
`RELAY_RESYNC_PROMETHEUS_UID` set to the uid of the Prometheus datasource that receives the
runner metrics. InfluxDB support in the runner is deprecated: switch to these rules once
the runner exports them, and provision only one of the two files per runner, or every
event alerts twice.

`celestia-pagerduty.md` is the procedure to also route the existing PagerDuty contact points
to the Sovereign services in Celestia's PagerDuty account. `slack-workspace.md` does the same
for the Slack integrations, adding a new Slack workspace.

## Relay replay in Prometheus

Run Alloy on the acceptance runner host in the same network namespace.
Load `grafana-alloy/relay-resync.alloy` alongside the existing Alloy config.
Set these in the Alloy service environment before reloading it.

- `RELAY_RUNNER_ID` identifies one runner, e.g. `sandbox-ec2` or `relay-production`.
- `RELAY_PROMETHEUS_WRITE_URL` is the full HTTPS remote write receiver URL.
  For Prometheus with the remote write receiver enabled, use the path
  `/api/v1/write`. Configure any required authentication in the endpoint
  block using the receiver's credentials from a secret file.

Validate with `alloy validate grafana-alloy/relay-resync.alloy` and check
`curl -fsS http://127.0.0.1:9817/metrics`. The response always holds the run
and request counters, at zero before the first event; replay series appear once a
webhook replay has started. In Grafana Explore, confirm
`up{job="relay-resync"} == 1` for the expected instance.

Provision or import `grafana/dashboards/relay-resync-prometheus.json`.
Open **Relay Genesis Replay · Prometheus** and select the receiving Prometheus
data source and runner. Match the full SHA and run ID to the Actions summary.
Approve only on success with a matched slot. The current panels hide evidence
when the scrape fails or is at least one minute old. Historical heights alone
cannot establish success. GitHub verifies the result once at manual promotion.

The **Release gate history** row replaces the InfluxDB **Relay Resync Trigger**
dashboard (uid `relay_resync`): last request and outcome, last result, days and failed
runs since the last success, requests per day, release resync run time, and the trigger
and run logs. These panels cover the last 30 days whatever the time picker says. Its
rows come from runner state that survives restarts, CLI runs included.

### Self-contained Relay sandbox

Use Docker Compose 2.23.1+ on the Linux sandbox runner with the exporter build
installed. The Terraform archive pinned to `9f33b01` predates the exporter.
Check the endpoint before starting. Run from this checkout on the instance.
Keep the password in the shell for subsequent Compose commands.

```bash
curl -fsS http://127.0.0.1:9817/metrics
read -rsp 'Sandbox Grafana admin password: ' SANDBOX_GRAFANA_PASSWORD
export SANDBOX_GRAFANA_PASSWORD
docker compose -f compose.relay-sandbox.yml up -d
```

Alloy uses Linux host networking to reach the loopback exporter. It writes
only to the local Prometheus receiver on port 19090. Check the scrape after
30 seconds with `curl -fsSG http://127.0.0.1:19090/api/v1/query --data-urlencode 'query=up{job="relay-resync",instance="sandbox"}'`.
Expect a value of 1. Start the sandbox replay from GitHub Actions.

For remote access, run this from a workstation with the sandbox AWS profile
and Session Manager plugin. Keep the tunnel open while reviewing the dashboard.

```bash
id=$(aws ssm get-parameter --region us-east-1 --name /relay-resync-sandbox/instance-id --query Parameter.Value --output text) &&
aws ssm start-session --region us-east-1 --target "$id" \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["13000"],"localPortNumber":["13000"]}'
```

Open http://127.0.0.1:13000/d/relay-resync-prometheus and sign in as
`admin`. No inbound security group rules are required. Prometheus stores
48 hours on a local Docker volume. Use `docker compose -f compose.relay-sandbox.yml down`
to stop the stack. Add `--volumes` only to discard the sandbox history.
For production use the standalone Alloy configuration above with the dedicated receiver.

### Diagnosing a failed replay

Match the Actions SHA and run ID with the dashboard. **Failure reason**
shows a fixed failure class from the matching runner record; the **Run log** shows
the same class for earlier runs. **Started** and
**Finished** use the Grafana time zone. A GitHub SSH timeout during the
build means the replay never reached DA sync. Check connectivity and
repository access before retrying. Unknown failures require the local
`test-runs/<run_id>/logs/resync.log`. No raw stderr is sent to Prometheus.

The ETA panels and the measured sync time table need a runner build with replay
history, which exports `relay_resync_estimated_remaining_seconds`,
`relay_resync_estimate_samples` and `relay_resync_duration_seconds` (the sandbox
build does). It reports historical remaining seconds and the number of comparable runs. The estimate uses the last five successful replays on this runner.
With no history or no recent progress, the ETA panels have no value. The
first measured replay supplies the next baseline. The finish time uses the
Grafana time zone. Only the verified replay status establishes success.
