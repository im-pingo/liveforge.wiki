[English](RTMP) | **中文**

# RTMP 模块

RTMP（Real-Time Messaging Protocol）是直播推流最广泛使用的协议，被 OBS、FFmpeg 等主流工具原生支持。

## 配置

```yaml
rtmp:
  enabled: true
  listen: ":1935"
  chunk_size: 4096
  # tls: true  # 可选，启用 RTMPS
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `true` | 是否启用 RTMP 模块 |
| `listen` | string | `:1935` | 监听地址和端口 |
| `chunk_size` | int | `4096` | RTMP 分块大小（字节） |
| `tls` | *bool | nil | TLS 覆盖（参见 [服务器与 TLS 配置](Server-&-TLS-zh)） |

当 TLS 启用时，模块提供 RTMPS 服务。

## 支持的 RTMP 命令

| 命令 | 说明 |
|------|------|
| `connect` | 建立连接，解析 app 名称和查询参数 |
| `createStream` | 创建流通道 |
| `publish` | 开始推流 |
| `play` | 开始拉流 |
| `deleteStream` | 删除流 |
| `FCPublish` / `releaseStream` / `FCUnpublish` | 兼容命令，静默应答 |

## 推流示例

### OBS 设置

- 服务器：`rtmp://your-server:1935/live`
- 串流密钥：`stream1`

### FFmpeg 推流

```bash
ffmpeg -re -i input.mp4 -c copy -f flv rtmp://localhost:1935/live/stream1
```

### 带 Token 认证推流

Token 可以通过 app 字段或流名称的查询参数传递：

```bash
# 方式一：通过流名称传递 token
ffmpeg -re -i input.mp4 -c copy -f flv "rtmp://localhost:1935/live/stream1?token=YOUR_JWT_TOKEN"

# 方式二：通过 app 字段传递 token（OBS 适用）
# 服务器填写：rtmp://localhost:1935/live?token=YOUR_JWT_TOKEN
# 串流密钥填写：stream1
```

## 拉流示例

```bash
# ffplay
ffplay rtmp://localhost:1935/live/stream1

# VLC
vlc rtmp://localhost:1935/live/stream1
```

## 使用场景

- **标准直播推流**：OBS、FFmpeg 等工具推流的首选协议
- **低延迟分发**：RTMP 拉流延迟通常在 1-3 秒
- **协议桥接入口**：RTMP 推流后可通过 HLS/DASH/WebRTC 等协议拉流
