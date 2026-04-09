[English](Metrics) | **中文**

# Prometheus 监控指标

LiveForge 通过 Prometheus 兼容的 HTTP 端点暴露服务器级和流级监控指标。

## 配置

```yaml
metrics:
  enabled: true
  listen: ":9090"
  path: "/metrics"
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `false` | 启用 Prometheus 监控端点 |
| `listen` | string | `":9090"` | 监控 HTTP 服务监听地址 |
| `path` | string | `"/metrics"` | 监控端点 URL 路径 |

## 可用指标

### 服务器级

| 指标 | 类型 | 说明 |
|------|------|------|
| `liveforge_server_streams_active` | Gauge | 活跃流数量 |
| `liveforge_server_connections_active` | Gauge | 所有协议的总活跃连接数 |
| `liveforge_server_uptime_seconds` | Gauge | 服务器运行时间（秒） |

### 流级

所有流级指标包含 `stream_key` 标签（如 `live/stream1`）。

| 指标 | 类型 | 标签 | 说明 |
|------|------|------|------|
| `liveforge_stream_bytes_in_total` | Counter | `stream_key` | 从推流者接收的总字节数 |
| `liveforge_stream_video_frames_total` | Counter | `stream_key` | 接收的视频帧总数 |
| `liveforge_stream_audio_frames_total` | Counter | `stream_key` | 接收的音频帧总数 |
| `liveforge_stream_bitrate_kbps` | Gauge | `stream_key` | 当前流码率（kbps） |
| `liveforge_stream_fps` | Gauge | `stream_key` | 当前视频帧率 |
| `liveforge_stream_uptime_seconds` | Gauge | `stream_key` | 流运行时间（秒） |
| `liveforge_stream_gop_cache_frames` | Gauge | `stream_key` | GOP 缓存中的帧数 |
| `liveforge_stream_subscribers` | Gauge | `stream_key`, `protocol` | 各协议的订阅者数量 |

`protocol` 标签值包括：`rtmp`、`rtsp`、`srt`、`webrtc`、`httpflv`、`httpts`、`httpfmp4`、`hls`、`dash`、`websocket`。

### Go 运行时和进程

通过 `prometheus/client_golang` 还导出标准 Go 和进程指标：

- `go_goroutines` — goroutine 数量
- `go_memstats_*` — 内存统计
- `process_cpu_seconds_total` — CPU 使用
- `process_resident_memory_bytes` — RSS 内存

## Prometheus 采集配置

在 `prometheus.yml` 中添加：

```yaml
scrape_configs:
  - job_name: 'liveforge'
    static_configs:
      - targets: ['localhost:9090']
    scrape_interval: 15s
```

## Grafana 仪表盘

Grafana 仪表盘查询示例：

### 活跃流数
```promql
liveforge_server_streams_active
```

### 所有流的总订阅者数
```promql
sum(liveforge_stream_subscribers)
```

### 按协议统计订阅者
```promql
sum by (protocol) (liveforge_stream_subscribers)
```

### 流码率
```promql
liveforge_stream_bitrate_kbps{stream_key="live/stream1"}
```

### 视频帧率
```promql
liveforge_stream_fps{stream_key="live/stream1"}
```

### 入口字节速率
```promql
rate(liveforge_stream_bytes_in_total[1m])
```

## 快速测试

```bash
# 在配置中启用 metrics，然后：
curl http://localhost:9090/metrics

# 示例输出：
# liveforge_server_streams_active 2
# liveforge_server_connections_active 5
# liveforge_server_uptime_seconds 3600
# liveforge_stream_bitrate_kbps{stream_key="live/stream1"} 2500
# liveforge_stream_fps{stream_key="live/stream1"} 30
# liveforge_stream_subscribers{stream_key="live/stream1",protocol="rtmp"} 1
# liveforge_stream_subscribers{stream_key="live/stream1",protocol="webrtc"} 3
```
