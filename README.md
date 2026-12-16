# Network SLA Monitor

A Python-based network monitoring tool that runs `fping` against a list of IPv4/IPv6 targets, measures latency, jitter, and packet loss, calculates a weighted SLA score, stores timestamped JSON Lines records, and exposes metrics for Prometheus.

> **Status:** Portfolio / learning project. It is not a replacement for a production network monitoring platform or a contractual SLA measurement system.

## Features

- Concurrent monitoring of multiple IP addresses with a configurable worker limit.
- Average ICMP latency, packet loss, and a simple jitter estimate.
- Weighted 0–100 SLA score: packet loss 50%, latency 33.3%, jitter 16.7%.
- Prometheus metrics endpoint.
- Daily JSONL output files with timestamps and per-target sequence numbers.
- Configurable work days and work-hour window.
- Graceful SIGINT/SIGTERM shutdown.
- Input validation and basic failure handling.
- Unit tests for SLA scoring.

## Dashboard Preview

![Network SLA Monitor](./Screenshot%202026-12-17%20005513.png)

![Network SLA Monitor](./Screenshot%202026-12-17%20005542.png)


## How the score works

Each metric is mapped to a score between 0 and 100 using linear interpolation between the thresholds below. Values at or above the final threshold score zero.

| Metric | Thresholds (metric value → score) |
|---|---|
| Packet loss (%) | 0 → 100, 0.1 → 100, 1 → 80, 2.5 → 60, 5 → 40, 20 → 1, 20+ → 0 |
| Latency (ms) | 0 → 100, 3 → 100, 5 → 90, 10 → 70, 30 → 30, 50 → 1, 50+ → 0 |
| Jitter (ms) | 0 → 100, 5 → 100, 10 → 90, 20 → 80, 30 → 70, 50 → 50, 100 → 1, 100+ → 0 |

The combined score is:

```text
SLA = (packet_loss_score × 3 + latency_score × 2 + jitter_score × 1) / 6
```

A missing measurement receives a score of zero (conservative behavior). This scoring model is an example policy, not an industry standard; adjust thresholds and weights to suit your environment.

**Jitter definition:** this project calculates the mean absolute difference between consecutive successful per-ping latency measurements within one `fping` cycle. It is a simple estimate, not a standards-based IP packet delay variation calculation.

## Requirements

- Linux (recommended) or another environment where `fping` is available.
- Python 3.10+.
- `fping`.
- Python dependency: `prometheus-client`.

Install `fping` using your operating system's package manager. For Debian/Ubuntu:

```bash
sudo apt update
sudo apt install fping
```

Depending on the operating system, `fping` may require elevated privileges or the appropriate raw-socket capability to send ICMP packets. Follow your OS package's security guidance; avoid running the whole monitor as root unless necessary.

## Installation

```bash
git clone https://github.com/YOUR-USERNAME/network-sla-monitor.git
cd network-sla-monitor

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cp config/ips.example.txt ips.txt
```

Edit `ips.txt` and replace the example documentation addresses with IP addresses you are authorized to monitor. `ips.txt` is ignored by Git so private target lists are not accidentally committed.

## Run

From the repository root:

```bash
python -m src.monitor
```

Prometheus metrics are exposed at:

```text
http://localhost:8000/metrics
```

The monitor writes:
- `network_metrics_YYYY-MM-DD.jsonl` — one JSON object per target per monitoring cycle.
- `fping_log.txt` — application logs.

Both are excluded from Git.

## Configuration

Configure the monitor with environment variables. Defaults are shown below.

| Variable | Default | Description |
|---|---:|---|
| `IP_FILE` | `ips.txt` | File containing one target IP per line |
| `OUTPUT_DIR` | `.` | Directory for daily JSONL files |
| `LOG_FILE` | `fping_log.txt` | Application log file |
| `PING_COUNT` | `60` | Number of probes per target per cycle |
| `PING_INTERVAL` | `1` | Probe interval in seconds |
| `PING_TIMEOUT_MS` | `500` | Per-probe timeout in milliseconds |
| `MAX_WORKERS` | `32` | Maximum simultaneous target processes |
| `PROMETHEUS_PORT` | `8000` | HTTP metrics port |
| `RETRY_DELAY_SECONDS` | `5` | Pause between complete monitoring cycles |
| `WORK_START_HOUR` | `7` | Work-window start, local time, inclusive |
| `WORK_END_HOUR` | `17` | Work-window end, local time, exclusive |
| `WORK_DAYS` | `5,6,0,1,2` | Python weekday numbers (Monday=0, Sunday=6) |

Example:

```bash
MAX_WORKERS=10 PING_COUNT=30 PROMETHEUS_PORT=9105 python -m src.monitor
```

The default work days are Saturday through Wednesday, matching the original script's schedule. Change them to `0,1,2,3,4` for Monday through Friday.

## Prometheus metrics

| Metric | Type | Labels | Meaning |
|---|---|---|---|
| `network_latency_ms` | Gauge | `ip`, `work_hours` | Average latency in ms |
| `network_jitter_ms` | Gauge | `ip`, `work_hours` | Mean absolute consecutive latency difference |
| `network_packet_loss_percent` | Gauge | `ip`, `work_hours` | Packet loss percentage |
| `network_sla_score` | Gauge | `ip`, `work_hours` | Weighted score from 0 to 100 |

Example `prometheus.yml` scrape configuration:

```yaml
scrape_configs:
  - job_name: network-sla-monitor
    static_configs:
      - targets: ["localhost:8000"]
```

Example PromQL:

```promql
network_latency_ms
network_jitter_ms
network_packet_loss_percent
network_sla_score
```

Average SLA score across monitored targets:

```promql
avg(network_sla_score)
```

Targets currently reporting packet loss:

```promql
network_packet_loss_percent > 0
```

## Data format

Example JSONL record:

```json
{
  "ip": "192.0.2.1",
  "timestamp": "2026-01-01T12:00:00+00:00",
  "seq": 1,
  "latency": 12.34,
  "jitter": 1.27,
  "packet_loss": 0.0,
  "sent": 60,
  "received": 60,
  "sla_score": 91.23,
  "work_hours": true
}
```

The example is illustrative; actual values depend on your network and `fping` version.

## Run tests

```bash
python -m unittest discover -s tests -v
```

## Security and responsible use

Only monitor systems and networks you own or have explicit permission to test. ICMP probes are active network traffic and may be restricted by network policy. Do not commit private IP inventories, internal hostnames, credentials, or monitoring output.

## License

MIT. See [LICENSE](LICENSE).
