**English** | [中文](Cluster-Deployment-zh)

# Cluster Deployment

LiveForge supports multi-node cluster deployment with two complementary mechanisms: **forward** (push streams to downstream) and **origin pull** (lazily pull from upstream). Both support multiple transport protocols and dynamic target resolution via HTTP scheduler.

## Concepts

| Term | Description |
|------|-------------|
| **Origin** | The node where streams are published (source of truth) |
| **Edge** | A node that pulls streams from the origin on subscriber demand |
| **Forward** | Proactive push: origin pushes to edges when a stream starts |
| **Origin Pull** | Reactive pull: edge pulls from origin when a subscriber arrives |
| **Scheduler** | HTTP callback that dynamically resolves relay targets per stream |

## Supported Relay Transports

| Protocol | URL Scheme | Best For |
|----------|------------|----------|
| RTMP | `rtmp://host:1935/app/stream` | General-purpose CDN topologies, wide compatibility |
| SRT | `srt://host:6000/app/stream` | Low-latency relay over lossy networks |
| RTSP | `rtsp://host:554/app/stream` | Camera/surveillance relay |
| RTP | `rtp://host:8090/app/stream` | Direct RTP relay with SDP-over-HTTP signaling |
| GB28181 | `gb28181://host:5060/channelID` | Surveillance cascade to upper platforms |

## Configuration

### Forward (Push to Downstream)

```yaml
cluster:
  forward:
    enabled: true
    targets:
      - "rtmp://edge1:1935/live/{stream}"
      - "srt://edge2:6000/live/{stream}"
    schedule_url: "http://scheduler:8080/api/forward"
    schedule_priority: schedule_first    # schedule_first | static_first
    schedule_timeout: 3s
    retry_max: 5
    retry_interval: 3s
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `false` | Enable stream forwarding |
| `targets` | []string | `[]` | Static target URLs (supports `{stream}` placeholder) |
| `schedule_url` | string | — | HTTP scheduler URL for dynamic target resolution |
| `schedule_priority` | string | `schedule_first` | `schedule_first`: prefer scheduler, fall back to static; `static_first`: prefer static |
| `schedule_timeout` | duration | `3s` | HTTP scheduler request timeout |
| `retry_max` | int | `5` | Maximum retry attempts per target |
| `retry_interval` | duration | `3s` | Base retry interval (exponential backoff applied) |

**How it works:** When a stream is published on this node, the forward manager resolves targets (via scheduler and/or static list) and starts pushing to each target. Retries on failure with exponential backoff.

### Origin Pull (Pull from Upstream)

```yaml
cluster:
  origin:
    enabled: true
    servers:
      - "rtmp://origin:1935/live/{stream}"
    schedule_url: "http://scheduler:8080/api/origin"
    schedule_priority: schedule_first
    schedule_timeout: 3s
    idle_timeout: 30s
    retry_max: 3
    retry_delay: 2s
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `enabled` | bool | `false` | Enable origin pull |
| `servers` | []string | `[]` | Static origin server URLs |
| `schedule_url` | string | — | HTTP scheduler URL for dynamic origin resolution |
| `schedule_priority` | string | `schedule_first` | Priority between scheduler and static |
| `schedule_timeout` | duration | `3s` | HTTP scheduler request timeout |
| `idle_timeout` | duration | `30s` | Close pull connection after no subscribers for this duration |
| `retry_max` | int | `3` | Maximum retry attempts |
| `retry_delay` | duration | `2s` | Base retry delay |

**How it works:** When a subscriber requests a stream that doesn't exist locally, the origin manager resolves upstream servers and pulls the stream. The pull is maintained as long as subscribers are present; it disconnects after `idle_timeout` of inactivity.

### Transport-Specific Settings

```yaml
cluster:
  srt:
    latency: 120ms
    passphrase: ""
    pbkeylen: 16
  rtsp:
    transport: tcp          # tcp or udp
  rtp:
    port_range: "20000-20100"
    signaling_path: "/api/relay"
    rtcp_interval: 5s
    timeout: 15s
  gb28181:
    port_range: [30000, 30100]
    signaling_path: "/api/relay/gb"
    rtcp_interval: 5s
    timeout: 15s
```

## HTTP Scheduler Protocol

The scheduler is an external HTTP service that resolves relay targets dynamically. This enables centralized topology management.

### Request

```http
POST /api/forward HTTP/1.1
Content-Type: application/json

{
  "action": "forward",
  "stream_key": "live/stream1"
}
```

### Response

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "targets": [
    "rtmp://edge1:1935/live/stream1",
    "srt://edge2:6000/live/stream1"
  ]
}
```

The `action` field is `"forward"` for forward resolution and `"origin"` for origin pull resolution.

## Topology Examples

### Origin-Edge (Two-Tier)

```
                    ┌─────────┐
Publisher ──RTMP──→ │  Origin  │
                    └─────────┘
                     ↓ SRT relay
               ┌─────────┐
               │  Edge    │ ←──HLS── Subscribers
               └─────────┘
```

**Origin config:**
```yaml
cluster:
  forward:
    enabled: true
    targets:
      - "srt://edge:6000/live/{stream}"
```

**Edge config:**
```yaml
# No cluster config needed — edge receives pushed streams
```

Or use origin pull (edge pulls on demand):

**Edge config:**
```yaml
cluster:
  origin:
    enabled: true
    servers:
      - "rtmp://origin:1935/live/{stream}"
    idle_timeout: 30s
```

### Origin-Multi-Edge

```
                    ┌─────────┐
Publisher ──RTMP──→ │  Origin  │
                    └─────────┘
                   ↓    ↓    ↓
              ┌──────┐┌──────┐┌──────┐
              │Edge 1││Edge 2││Edge 3│
              └──────┘└──────┘└──────┘
```

**Origin config (with scheduler):**
```yaml
cluster:
  forward:
    enabled: true
    schedule_url: "http://scheduler:8080/api/forward"
```

### Origin-Center-Edge (Three-Tier)

```
                    ┌─────────┐
Publisher ──RTMP──→ │  Origin  │
                    └─────────┘
                     ↓ RTMP relay
                    ┌─────────┐
                    │  Center  │
                    └─────────┘
                   ↓    ↓    ↓
              ┌──────┐┌──────┐┌──────┐
              │Edge 1││Edge 2││Edge 3│
              └──────┘└──────┘└──────┘
```

**Origin config:**
```yaml
cluster:
  forward:
    enabled: true
    targets:
      - "rtmp://center:1935/live/{stream}"
```

**Center config:**
```yaml
cluster:
  forward:
    enabled: true
    targets:
      - "srt://edge1:6000/live/{stream}"
      - "srt://edge2:6000/live/{stream}"
      - "srt://edge3:6000/live/{stream}"
```

## Testing Cluster Topologies

Use the built-in `lf-test cluster` command to automatically spin up multi-node clusters and validate relay:

```bash
# Test origin-edge with SRT relay
go run ./tools/lf-test cluster \
  --topology origin-edge \
  --relay-protocol srt \
  --push-protocol rtmp \
  --play-protocol hls \
  --duration 5s

# Test three-tier topology
go run ./tools/lf-test cluster \
  --topology origin-center-edge \
  --relay-protocol rtmp \
  --duration 10s
```

See [Testing Tools](Testing-Tools) for more details.
