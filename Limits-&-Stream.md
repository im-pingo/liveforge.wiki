**English** | [中文](Limits-&-Stream‐zh)

# Limits & Stream Configuration

## Limits

The `limits` section sets global resource caps. A value of `0` means unlimited.

```yaml
limits:
  max_streams: 0
  max_subscribers_per_stream: 0
  max_connections: 0
  max_bitrate_per_stream: 0
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `max_streams` | int | `0` | Maximum number of concurrent streams. New publish requests are rejected when the limit is reached. |
| `max_subscribers_per_stream` | int | `0` | Maximum subscribers per stream across all protocols. |
| `max_connections` | int | `0` | Maximum total TCP/UDP connections across all modules. |
| `max_bitrate_per_stream` | int | `0` | Maximum ingest bitrate per stream (bits/s). |

## Stream Config

The `stream` section controls per-stream behavior including GOP cache, ring buffer, and timeouts.

```yaml
stream:
  gop_cache: true
  gop_cache_num: 1
  audio_cache_ms: 1000
  ring_buffer_size: 1024
  max_skip_count: 3
  max_skip_window: 60s
  idle_timeout: 30s
  no_publisher_timeout: 15s
  simulcast:
    enabled: false
  audio_on_demand:
    enabled: false
  feedback:
    enabled: false
```

### Field Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `gop_cache` | bool | `true` | Enable GOP cache for instant subscriber startup. New subscribers receive the latest keyframe group immediately. |
| `gop_cache_num` | int | `1` | Number of GOPs to cache. `1` means the latest complete GOP is kept. |
| `audio_cache_ms` | int | `1000` | Milliseconds of audio to cache alongside the video GOP. Ensures audio is available immediately when a subscriber connects. |
| `ring_buffer_size` | int | `1024` | Number of AVFrame slots in the lock-free SPMC ring buffer. All subscribers read from this shared buffer concurrently. |
| `max_skip_count` | int | `3` | Maximum number of times a slow subscriber can skip ahead before being disconnected. |
| `max_skip_window` | duration | `60s` | Time window for counting subscriber skip events. Resets after the window elapses. |
| `idle_timeout` | duration | `30s` | Time to wait before destroying an idle stream (no publisher and no subscribers). |
| `no_publisher_timeout` | duration | `15s` | Time to wait for a publisher before closing a stream that has subscribers but no publisher. |
| `simulcast.enabled` | bool | `false` | Enable simulcast support for multi-quality streams. |
| `audio_on_demand.enabled` | bool | `false` | Enable audio-on-demand mode. Audio is only forwarded when a subscriber requests it. |
| `feedback.enabled` | bool | `false` | Enable subscriber feedback (e.g., NACK, PLI requests from viewers). |

### GOP Cache

When `gop_cache` is enabled, LiveForge caches the latest Group of Pictures (all frames from one keyframe to the next). When a new subscriber connects via any protocol, it receives this cached GOP immediately, providing instant video playback without waiting for the next keyframe from the publisher.

### Ring Buffer

The ring buffer is a lock-free Single-Producer Multi-Consumer (SPMC) data structure. The publisher writes frames to the buffer once, and all subscribers read from it concurrently without copying. If a subscriber falls too far behind the writer, it skips ahead to the current position (counted toward `max_skip_count`).
