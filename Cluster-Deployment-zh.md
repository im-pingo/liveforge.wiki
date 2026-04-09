[English](Cluster-Deployment) | **中文**

# 集群部署

LiveForge 支持多节点集群部署，提供两种互补机制：**转推（Forward）**（主动推流到下游）和**回源（Origin Pull）**（按需从上游拉流）。两者均支持多传输协议和 HTTP 调度器动态目标解析。

## 概念

| 术语 | 说明 |
|------|------|
| **源站（Origin）** | 推流接入节点（流的来源） |
| **边缘（Edge）** | 按需从源站拉流的节点 |
| **转推（Forward）** | 主动推送：源站在流推入时自动推到边缘 |
| **回源（Origin Pull）** | 被动拉取：边缘在有订阅者时从源站拉流 |
| **调度器（Scheduler）** | HTTP 回调服务，按流名动态解析中继目标 |

## 支持的中继传输协议

| 协议 | URL 格式 | 适用场景 |
|------|----------|----------|
| RTMP | `rtmp://host:1935/app/stream` | 通用 CDN 级联，兼容性广 |
| SRT | `srt://host:6000/app/stream` | 低延迟中继，适合有丢包的网络 |
| RTSP | `rtsp://host:554/app/stream` | 摄像头/监控中继 |
| RTP | `rtp://host:8090/app/stream` | RTP 直接中继，SDP-over-HTTP 信令 |
| GB28181 | `gb28181://host:5060/channelID` | 监控级联到上级平台 |

## 配置

### 转推（推到下游）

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

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `false` | 启用转推 |
| `targets` | []string | `[]` | 静态目标 URL（支持 `{stream}` 占位符） |
| `schedule_url` | string | — | HTTP 调度器 URL |
| `schedule_priority` | string | `schedule_first` | `schedule_first`：优先调度器，回退静态列表；`static_first`：优先静态列表 |
| `schedule_timeout` | duration | `3s` | HTTP 调度器请求超时 |
| `retry_max` | int | `5` | 每个目标最大重试次数 |
| `retry_interval` | duration | `3s` | 基础重试间隔（指数退避） |

**工作方式：** 当流推入本节点时，转推管理器通过调度器和/或静态列表解析目标，开始向每个目标推流。失败时指数退避重试。

### 回源（从上游拉流）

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

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `false` | 启用回源拉流 |
| `servers` | []string | `[]` | 静态源站 URL |
| `schedule_url` | string | — | HTTP 调度器 URL |
| `schedule_priority` | string | `schedule_first` | 调度器与静态列表优先级 |
| `schedule_timeout` | duration | `3s` | 调度器请求超时 |
| `idle_timeout` | duration | `30s` | 无订阅者后断开回源连接的超时时间 |
| `retry_max` | int | `3` | 最大重试次数 |
| `retry_delay` | duration | `2s` | 基础重试延迟 |

**工作方式：** 当订阅者请求本地不存在的流时，回源管理器解析上游服务器并拉流。只要有订阅者就保持连接；空闲超过 `idle_timeout` 后断开。

### 传输协议专属设置

```yaml
cluster:
  srt:
    latency: 120ms
    passphrase: ""
    pbkeylen: 16
  rtsp:
    transport: tcp          # tcp 或 udp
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

## HTTP 调度器协议

调度器是一个外部 HTTP 服务，用于动态解析中继目标。可实现集中式拓扑管理。

### 请求

```http
POST /api/forward HTTP/1.1
Content-Type: application/json

{
  "action": "forward",
  "stream_key": "live/stream1"
}
```

### 响应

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

`action` 字段：`"forward"` 表示转推解析，`"origin"` 表示回源解析。

## 拓扑示例

### 源站-边缘（两级）

```
                    ┌─────────┐
推流者 ───RTMP───→ │  源站    │
                    └─────────┘
                     ↓ SRT 中继
               ┌─────────┐
               │  边缘    │ ←──HLS── 订阅者
               └─────────┘
```

**源站配置：**
```yaml
cluster:
  forward:
    enabled: true
    targets:
      - "srt://edge:6000/live/{stream}"
```

**边缘配置：**
```yaml
# 无需集群配置 —— 边缘接收推送过来的流
```

或使用回源模式（边缘按需拉取）：

**边缘配置：**
```yaml
cluster:
  origin:
    enabled: true
    servers:
      - "rtmp://origin:1935/live/{stream}"
    idle_timeout: 30s
```

### 源站-多边缘

```
                    ┌─────────┐
推流者 ───RTMP───→ │  源站    │
                    └─────────┘
                   ↓    ↓    ↓
              ┌──────┐┌──────┐┌──────┐
              │边缘 1││边缘 2││边缘 3│
              └──────┘└──────┘└──────┘
```

**源站配置（使用调度器）：**
```yaml
cluster:
  forward:
    enabled: true
    schedule_url: "http://scheduler:8080/api/forward"
```

### 源站-中心-边缘（三级级联）

```
                    ┌─────────┐
推流者 ───RTMP───→ │  源站    │
                    └─────────┘
                     ↓ RTMP 中继
                    ┌─────────┐
                    │  中心    │
                    └─────────┘
                   ↓    ↓    ↓
              ┌──────┐┌──────┐┌──────┐
              │边缘 1││边缘 2││边缘 3│
              └──────┘└──────┘└──────┘
```

**源站配置：**
```yaml
cluster:
  forward:
    enabled: true
    targets:
      - "rtmp://center:1935/live/{stream}"
```

**中心配置：**
```yaml
cluster:
  forward:
    enabled: true
    targets:
      - "srt://edge1:6000/live/{stream}"
      - "srt://edge2:6000/live/{stream}"
      - "srt://edge3:6000/live/{stream}"
```

## 测试集群拓扑

使用内置的 `lf-test cluster` 命令自动启动多节点集群并验证中继：

```bash
# 测试源站-边缘拓扑，SRT 中继
go run ./tools/lf-test cluster \
  --topology origin-edge \
  --relay-protocol srt \
  --push-protocol rtmp \
  --play-protocol hls \
  --duration 5s

# 测试三级级联拓扑
go run ./tools/lf-test cluster \
  --topology origin-center-edge \
  --relay-protocol rtmp \
  --duration 10s
```

详见 [测试工具](Testing-Tools-zh)。
