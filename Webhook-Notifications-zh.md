[English](Webhook-Notifications) | **中文**

# Webhook 通知模块

通知模块在流生命周期事件发生时，向配置的 HTTP 端点发送 Webhook 通知，支持 HMAC-SHA256 签名验证和失败重试。

## 配置

```yaml
notify:
  http:
    enabled: false
    endpoints:
      - url: "http://your-service/webhook"
        events: ["on_publish", "on_publish_stop"]
        secret: "your-webhook-secret"
        retry: 3
        timeout: 5s
      - url: "http://analytics/events"
        events: []  # 空数组表示接收所有事件
        secret: ""
        retry: 1
        timeout: 10s
  alive_interval: 10s
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `http.enabled` | bool | `false` | 是否启用 HTTP Webhook 通知 |
| `http.endpoints` | array | `[]` | Webhook 端点列表 |
| `alive_interval` | duration | `10s` | alive 心跳事件的发送间隔 |

### 端点配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `url` | string | Webhook 接收地址 |
| `events` | []string | 订阅的事件列表（空数组表示全部事件） |
| `secret` | string | HMAC-SHA256 签名密钥（为空则不签名） |
| `retry` | int | 最大重试次数（默认 1） |
| `timeout` | duration | HTTP 请求超时时间（默认 5s） |

## 事件类型

| 事件 | 触发时机 |
|------|----------|
| `on_publish` | 推流者开始推流 |
| `on_publish_stop` | 推流者停止推流 |
| `on_subscribe` | 订阅者开始拉流 |
| `on_subscribe_stop` | 订阅者停止拉流 |
| `on_stream_create` | 流被创建 |
| `on_stream_destroy` | 流被销毁 |
| `on_publish_alive` | 推流者心跳（按 alive_interval 周期发送） |
| `on_subscribe_alive` | 订阅者心跳 |
| `on_stream_alive` | 流心跳（携带统计数据） |

## Webhook 载荷

```json
{
  "event": "on_publish",
  "stream_key": "live/stream1",
  "protocol": "rtmp",
  "remote_addr": "192.168.1.100:54321",
  "timestamp": 1705334400,
  "extra": {
    "bytes_in": 1048576,
    "video_frames": 750,
    "audio_frames": 1500,
    "bitrate_kbps": 2500,
    "fps": 25.0,
    "uptime_sec": 30
  }
}
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `event` | string | 事件名称 |
| `stream_key` | string | 流名称（例如 `live/stream1`） |
| `protocol` | string | 使用的协议（例如 `rtmp`、`rtsp`、`webrtc`） |
| `remote_addr` | string | 客户端 IP 和端口 |
| `timestamp` | int64 | 事件发生时的 Unix 时间戳 |
| `extra` | object | 附加的事件特定数据 |

> `extra` 字段仅在 alive 类事件中携带统计数据。

## HMAC-SHA256 签名验证

当端点配置了 `secret` 时，每个 Webhook 请求都会包含 `X-Signature` 头，值为请求体的 HMAC-SHA256 十六进制签名。

### Python 验证示例

```python
import hmac
import hashlib

def verify_webhook(body: bytes, signature: str, secret: str) -> bool:
    expected = hmac.new(
        secret.encode(),
        body,
        hashlib.sha256
    ).hexdigest()
    return hmac.compare_digest(expected, signature)

# 使用示例
body = request.body
signature = request.headers.get("X-Signature", "")
secret = "your-webhook-secret"

if verify_webhook(body, signature, secret):
    print("签名验证通过")
else:
    print("签名验证失败")
```

## 重试机制

当 Webhook 请求失败（网络错误或非 2xx 响应）时，采用指数退避策略重试：

| 重试次数 | 重试前等待时间 |
|----------|---------------|
| 第 1 次 | 1 秒 |
| 第 2 次 | 2 秒 |
| 第 3 次 | 4 秒 |
| 第 n 次 | min(2^(n-1), 30) 秒 |

退避上限为 30 秒。如果所有重试均失败，该事件将被丢弃。

## 使用场景

- **数据统计** -- 跟踪推流/拉流事件，用于观众计数和流统计
- **访问控制** -- 流开始或停止时触发外部动作
- **监控告警** -- 使用 alive 事件检测僵尸流或断线推流者
- **自动化** -- 在流事件时触发录制、转码或 CDN 缓存失效
