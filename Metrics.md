**English** | [中文](Metrics‐zh)

# Prometheus Metrics

LiveForge exposes server-level and per-stream metrics via a Prometheus-compatible HTTP endpoint.

## Configuration

```yaml
metrics:
  enabled: true
  listen: ":9090"
  path: "/metrics"
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `false` | Enable the Prometheus metrics endpoint |
| `listen` | string | `":9090"` | HTTP listen address for the metrics server |
| `path` | string | `"/metrics"` | URL path for the metrics endpoint |

## Available Metrics

### Server-Level

| Metric | Type | Description |
|--------|------|-------------|
| `liveforge_server_streams_active` | Gauge | Number of active streams |
| `liveforge_server_connections_active` | Gauge | Total active connections across all protocols |
| `liveforge_server_uptime_seconds` | Gauge | Server uptime in seconds |

### Per-Stream

All per-stream metrics include a `stream_key` label (e.g., `live/stream1`).

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `liveforge_stream_bytes_in_total` | Counter | `stream_key` | Total bytes received from publisher |
| `liveforge_stream_video_frames_total` | Counter | `stream_key` | Total video frames received |
| `liveforge_stream_audio_frames_total` | Counter | `stream_key` | Total audio frames received |
| `liveforge_stream_bitrate_kbps` | Gauge | `stream_key` | Current stream bitrate in kbps |
| `liveforge_stream_fps` | Gauge | `stream_key` | Current video frame rate |
| `liveforge_stream_uptime_seconds` | Gauge | `stream_key` | Stream uptime in seconds |
| `liveforge_stream_gop_cache_frames` | Gauge | `stream_key` | Number of frames in GOP cache |
| `liveforge_stream_subscribers` | Gauge | `stream_key`, `protocol` | Number of subscribers by protocol |

The `protocol` label values include: `rtmp`, `rtsp`, `srt`, `webrtc`, `httpflv`, `httpts`, `httpfmp4`, `hls`, `dash`, `websocket`.

### Go Runtime & Process

Standard Go and process metrics are also exported via `prometheus/client_golang`:

- `go_goroutines` — Number of goroutines
- `go_memstats_*` — Memory statistics
- `process_cpu_seconds_total` — CPU usage
- `process_resident_memory_bytes` — RSS memory

## Scraping with Prometheus

Add to your `prometheus.yml`:

```yaml
scrape_configs:
  - job_name: 'liveforge'
    static_configs:
      - targets: ['localhost:9090']
    scrape_interval: 15s
```

## Grafana Dashboard

Example queries for a Grafana dashboard:

### Active Streams
```promql
liveforge_server_streams_active
```

### Total Subscribers Across All Streams
```promql
sum(liveforge_stream_subscribers)
```

### Subscribers by Protocol
```promql
sum by (protocol) (liveforge_stream_subscribers)
```

### Stream Bitrate
```promql
liveforge_stream_bitrate_kbps{stream_key="live/stream1"}
```

### Video FPS
```promql
liveforge_stream_fps{stream_key="live/stream1"}
```

### Bytes Ingested Rate
```promql
rate(liveforge_stream_bytes_in_total[1m])
```

## Quick Test

```bash
# Enable metrics in config, then:
curl http://localhost:9090/metrics

# Example output:
# liveforge_server_streams_active 2
# liveforge_server_connections_active 5
# liveforge_server_uptime_seconds 3600
# liveforge_stream_bitrate_kbps{stream_key="live/stream1"} 2500
# liveforge_stream_fps{stream_key="live/stream1"} 30
# liveforge_stream_subscribers{stream_key="live/stream1",protocol="rtmp"} 1
# liveforge_stream_subscribers{stream_key="live/stream1",protocol="webrtc"} 3
```
