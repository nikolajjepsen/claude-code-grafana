# Claude Code Usage Tracker

A self-hosted telemetry stack for tracking Claude Code usage across multiple users. Built with OpenTelemetry, Prometheus, Loki, and Grafana.

## Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  User 1         │     │  User 2         │     │  User 3         │
│  Claude Code    │     │  Claude Code    │     │  Claude Code    │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │ OTLP (gRPC :4317)
                                 ▼
                    ┌────────────────────────┐
                    │   OpenTelemetry        │
                    │   Collector            │
                    └───────────┬────────────┘
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 │
        ┌──────────┐     ┌──────────┐            │
        │Prometheus│     │   Loki   │            │
        │ (metrics)│     │  (logs)  │            │
        └────┬─────┘     └────┬─────┘            │
             │                │                  │
             └────────────────┼──────────────────┘
                              ▼
                    ┌──────────────────┐
                    │     Grafana      │
                    │   (dashboards)   │
                    │    :3000         │
                    └──────────────────┘
```

## Quick Start (Server)

### Prerequisites

- Docker and Docker Compose
- A server accessible by all users (or use a tunneling service like Tailscale/ngrok)

### 1. Clone and Start

```bash
git clone <this-repo>
cd claude-code-tracker

# Start all services
docker compose up -d
```

### 2. Access Grafana

Open http://localhost:3000 (or your server IP)

- **Username:** `admin`
- **Password:** `claudecode`

The "Claude Code Usage" dashboard is pre-configured.

## Integration with Existing Grafana

If you already have a Grafana instance running, you can integrate just the OTEL collector and data sources instead of running the full stack.

### Option 1: Run Only OTEL Collector + Loki

```bash
# In docker-compose.yml, comment out the grafana service
# Start only the data collection components
docker compose up -d otel-collector loki prometheus
```

Then configure your existing Grafana:

**1. Add Loki Data Source:**
- URL: `http://loki:3100` (or `http://YOUR_SERVER_IP:3100` if Grafana runs elsewhere)
- Access: `Server` (if same Docker network) or `Browser` (if external)

**2. Add Prometheus Data Source (optional):**
- URL: `http://prometheus:9090` (or `http://YOUR_SERVER_IP:9090`)

**3. Import Dashboard:**
- Copy `grafana/dashboards/claude-code-usage.json`
- In Grafana: Dashboards → Import → Paste JSON
- Select your Loki data source when prompted

### Option 2: Point to Your Existing Loki/Prometheus

If you already have Loki and Prometheus, configure OTEL collector to use them:

**Edit `otel-collector/config.yaml`:**

```yaml
exporters:
  prometheusremotewrite:
    endpoint: "http://YOUR_PROMETHEUS_IP:9090/api/v1/write"

  otlphttp/loki:
    endpoint: "http://YOUR_LOKI_IP:3100/otlp"
```

Then run only the OTEL collector:
```bash
docker compose up -d otel-collector
```

**Import the dashboard** into your existing Grafana (see step 3 above).

### Option 3: Use Existing OTEL Collector

If you already have an OTEL collector, add this configuration:

```yaml
# Add to your existing config.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  batch:
    timeout: 10s
    send_batch_size: 1024

exporters:
  otlphttp/loki:
    endpoint: "http://loki:3100/otlp"

service:
  pipelines:
    logs:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlphttp/loki]
```

Point Claude Code clients to your existing collector endpoint.

### Important Notes for DevOps

**Data Format:**
- Claude Code sends **structured metadata** via OTLP logs to Loki
- Fields like `user_id`, `event_name`, `input_tokens`, `cost_usd` are stored as **structured metadata** (not labels)
- LogQL queries must filter on metadata: `{service_name="claude-code"} | event_name = "api_request"`

**Dashboard UID Conflicts:**
- The dashboard expects datasource UIDs: `loki` and `prometheus`
- If your Grafana uses different UIDs, find/replace in the dashboard JSON file:
  - Replace `"uid": "loki"` with `"uid": "YOUR_LOKI_UID"`
  - Replace `"uid": "prometheus"` with `"uid": "YOUR_PROMETHEUS_UID"`

**Network Considerations:**
- OTEL collector must be accessible on port `4317` (gRPC) or `4318` (HTTP) from all client machines
- Consider firewall rules, VPNs (Tailscale), or reverse proxies for remote access
- Loki/Prometheus only need to be accessible by the OTEL collector and Grafana (not clients)

**Resource Usage:**
- OTEL collector: ~50-100MB RAM (with memory limiter at 512MB)
- Loki: Varies by retention and ingestion rate (~100-500MB for small teams)
- Expected data volume: ~1-5 KB per Claude Code API request

### 3. Ports

| Service         | Port  | Description           |
|-----------------|-------|-----------------------|
| Grafana         | 3000  | Dashboards            |
| OTEL Collector  | 4317  | gRPC endpoint         |
| OTEL Collector  | 4318  | HTTP endpoint         |
| Prometheus      | 9090  | Metrics (internal)    |
| Loki            | 3100  | Logs (internal)       |

## Client Setup (Each User)

Each person using Claude Code needs to configure their environment to send telemetry to your server.

### Option A: Shell Profile (Recommended)

Add to your `~/.bashrc`, `~/.zshrc`, or equivalent:

```bash
# Claude Code Telemetry
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_RESOURCE_ATTRIBUTES="user.id=YOUR_NAME,service.name=claude-code"
export OTEL_EXPORTER_OTLP_ENDPOINT="http://YOUR_SERVER_IP:4317"
export OTEL_EXPORTER_OTLP_PROTOCOL="grpc"
export OTEL_METRICS_EXPORTER="otlp"
export OTEL_LOGS_EXPORTER="otlp"
```

Replace:
- `YOUR_NAME` with a unique identifier (e.g., `nikolaj`, `alice`, `bob`)
- `YOUR_SERVER_IP` with your server's IP address or hostname

Then reload your shell:
```bash
source ~/.zshrc  # or ~/.bashrc
```

### Option B: Toggle Functions (Easy On/Off)

For easy toggling of telemetry, add these functions to your `~/.bashrc` or `~/.zshrc`:

```bash
# Claude Code telemetry toggle
claude_telemetry_on() {
  export CLAUDE_CODE_ENABLE_TELEMETRY=1
  export OTEL_RESOURCE_ATTRIBUTES="user.id=YOUR_NAME,service.name=claude-code"
  export OTEL_EXPORTER_OTLP_ENDPOINT="http://YOUR_SERVER_IP:4317"
  export OTEL_EXPORTER_OTLP_PROTOCOL="grpc"
  export OTEL_METRICS_EXPORTER="otlp"
  export OTEL_LOGS_EXPORTER="otlp"
  echo "✅ Claude Code telemetry enabled"
}

claude_telemetry_off() {
  unset CLAUDE_CODE_ENABLE_TELEMETRY
  unset OTEL_RESOURCE_ATTRIBUTES
  unset OTEL_EXPORTER_OTLP_ENDPOINT
  unset OTEL_EXPORTER_OTLP_PROTOCOL
  unset OTEL_METRICS_EXPORTER
  unset OTEL_LOGS_EXPORTER
  echo "❌ Claude Code telemetry disabled"
}

claude_telemetry_status() {
  if [ -n "$CLAUDE_CODE_ENABLE_TELEMETRY" ]; then
    echo "✅ Telemetry: ON (user.id=$(echo $OTEL_RESOURCE_ATTRIBUTES | grep -o 'user.id=[^,]*' | cut -d= -f2))"
  else
    echo "❌ Telemetry: OFF"
  fi
}

# Optionally start with telemetry enabled by default
claude_telemetry_on
```

**Usage:**
```bash
claude_telemetry_off    # Disable telemetry
claude_telemetry_on     # Re-enable telemetry
claude_telemetry_status # Check current state
```

### Option C: Per-Session

Run before starting Claude Code:

```bash
source /path/to/client.env.example  # after editing with your values
```

### Verify It's Working

1. Start Claude Code and have a conversation
2. Check the Grafana dashboard - your user should appear within a minute
3. Check the OTEL Collector logs if needed:
   ```bash
   docker compose logs otel-collector
   ```

## Dashboard Features

The pre-built dashboard includes:

- **Active Users** - Count of unique users sending telemetry
- **Total Sessions** - Combined session count
- **Total Tokens** - Combined token usage
- **Tokens by User** - Time series breakdown
- **Sessions by User** - Activity over time
- **Token Distribution** - Pie chart of usage share
- **Tool Usage** - Which tools are used most
- **Usage by Model** - Opus vs Sonnet breakdown
- **Leaderboard** - Table ranked by usage
- **Logs** - Raw Claude Code event logs

Use the **User** dropdown to filter by specific users.

## Security Considerations

### What Data is Sent?

- Token counts and metrics
- Tool call counts
- Session information
- Timestamps and durations
- **NOT sent by default:** User prompts, file contents, API keys

### Enable Prompt Logging (Optional)

If your group wants to share prompt content:

```bash
export OTEL_LOG_USER_PROMPTS=1
```

### Network Security

For production use, consider:
- Running behind a reverse proxy with TLS
- Using Tailscale or WireGuard for private networking
- Adding authentication headers via `OTEL_EXPORTER_OTLP_HEADERS`

## Customization

### Change Grafana Password

Edit `docker-compose.yml`:

```yaml
environment:
  - GF_SECURITY_ADMIN_PASSWORD=your-secure-password
```

### Adjust Data Retention

Prometheus keeps 90 days by default. Edit in `docker-compose.yml`:

```yaml
command:
  - '--storage.tsdb.retention.time=30d'  # Change to desired retention
```

### Add More Metrics

Edit `otel-collector/config.yaml` to add processors, filters, or additional exporters.

## Troubleshooting

### No data appearing?

1. Check Claude Code has telemetry enabled:
   ```bash
   echo $CLAUDE_CODE_ENABLE_TELEMETRY  # Should be "1"
   ```

2. Verify connectivity to collector:
   ```bash
   curl -v http://YOUR_SERVER_IP:4318/v1/metrics
   ```

3. Check collector logs:
   ```bash
   docker compose logs otel-collector
   ```

### Metrics show but user.id is empty?

Ensure `OTEL_RESOURCE_ATTRIBUTES` includes `user.id`:
```bash
export OTEL_RESOURCE_ATTRIBUTES="user.id=yourname,service.name=claude-code"
```

### High memory usage?

Adjust the memory limiter in `otel-collector/config.yaml`:
```yaml
memory_limiter:
  limit_mib: 256  # Reduce if needed
```

## License

MIT
