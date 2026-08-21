**English** | [中文](Limits-&-Stream-zh)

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
  slow_consumer:
    enabled: true
    lag_warn_ratio: 0.5
    lag_drop_ratio: 0.75
    lag_critical_ratio: 0.9
    lag_recover_ratio: 0.5
    ewma_alpha: 0.3
    send_time_ratio: 2.0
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
| `slow_consumer.*` | | _(see below)_ | Slow consumer frame dropping — proactive protection against slow subscribers. See [Architecture: Slow Consumer Protection](Architecture#slow-consumer-protection). |
| `simulcast.enabled` | bool | `false` | Enable simulcast support for multi-quality streams. |
| `audio_on_demand.enabled` | bool | `false` | Enable audio-on-demand mode. Audio is only forwarded when a subscriber requests it. |
| `feedback.enabled` | bool | `false` | Enable subscriber feedback (e.g., NACK, PLI requests from viewers). |

### Slow Consumer Configuration

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `slow_consumer.enabled` | bool | `true` | Enable/disable the slow consumer frame dropping filter |
| `slow_consumer.lag_warn_ratio` | float | `0.5` | Lag ratio threshold for monitoring (logs only, no action) |
| `slow_consumer.lag_drop_ratio` | float | `0.75` | Lag ratio threshold to begin dropping non-keyframes |
| `slow_consumer.lag_critical_ratio` | float | `0.9` | Lag ratio threshold for emergency mode — skip all frames until next keyframe |
| `slow_consumer.lag_recover_ratio` | float | `0.5` | Lag ratio below which the filter returns to normal (hysteresis) |
| `slow_consumer.ewma_alpha` | float | `0.3` | EWMA smoothing factor for send time (0-1). Higher = more responsive to spikes, lower = more smoothing |
| `slow_consumer.send_time_ratio` | float | `2.0` | Multiplier for frame interval. If EWMA send time exceeds `send_time_ratio * frame_interval`, the subscriber is considered slow |

For a detailed explanation of how slow consumer protection works, see [Architecture: Slow Consumer Protection](Architecture#slow-consumer-protection).

### GOP Cache

When `gop_cache` is enabled, LiveForge caches the latest Group of Pictures (all frames from one keyframe to the next). When a new subscriber connects via any protocol, it receives this cached GOP immediately, providing instant video playback without waiting for the next keyframe from the publisher.

### Ring Buffer

The ring buffer is a lock-free Single-Producer Multi-Consumer (SPMC) data structure. The publisher writes frames to the buffer once, and all subscribers read from it concurrently without copying. If a subscriber falls too far behind the writer, it skips ahead to the current position (counted toward `max_skip_count`).
