[English](SRT) | **中文**

# SRT（安全可靠传输）

SRT 模块使用纯 Go 库 `datarhei/gosrt` 提供基于 UDP 的低延迟、可靠流媒体传输。SRT 承载 MPEG-TS 数据，支持 AES 加密以确保在不可靠网络上的安全传输。

## 配置

```yaml
srt:
  enabled: true
  listen: ":6000"
  latency: 120
  # passphrase: "your_secret"
  # pbkeylen: 16
```

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `enabled` | `false` | 启用 SRT 模块 |
| `listen` | `:6000` | UDP 监听地址 |
| `latency` | `120` | 接收端延迟（毫秒） |
| `passphrase` | _(空)_ | AES 加密密码（空 = 不加密） |
| `pbkeylen` | `0` | 加密密钥长度：0、16、24 或 32 字节 |

## Stream ID 格式

SRT Stream ID 决定连接是推流还是拉流，以及使用哪个流密钥。

| 格式 | 示例 | 说明 |
|------|------|------|
| `publish:` 前缀 | `publish:/live/stream1` | 推流 |
| `subscribe:` 前缀 | `subscribe:/live/stream1` | 拉流 |
| SRT 访问控制 | `#!::r=/live/stream1,m=publish` | 标准 SRT ACL 语法 |
| 裸路径 | `/live/stream1` | 默认为拉流 |

## 推流

```bash
# FFmpeg SRT 推流：
ffmpeg -re -i input.mp4 -c copy -f mpegts \
  "srt://host:6000?streamid=publish:/live/stream1"

# 加密推流：
ffmpeg -re -i input.mp4 -c copy -f mpegts \
  "srt://host:6000?streamid=publish:/live/stream1&passphrase=your_secret"

# OBS：输出设置为自定义，服务器填 srt://host:6000?streamid=publish:/live/stream1
```

## 拉流

```bash
ffplay "srt://host:6000?streamid=subscribe:/live/stream1"

# VLC：打开网络串流 → srt://host:6000?streamid=subscribe:/live/stream1
```

## 跨协议示例

```bash
# RTMP 推流 → SRT 拉流
ffmpeg -re -i input.mp4 -c copy -f flv rtmp://host:1935/live/stream1
ffplay "srt://host:6000?streamid=subscribe:/live/stream1"

# SRT 推流 → HLS 拉流
ffmpeg -re -i input.mp4 -c copy -f mpegts "srt://host:6000?streamid=publish:/live/stream1"
ffplay http://host:8080/live/stream1.m3u8
```

## 加密

SRT 使用协议内置的 AES 加密（128、192 或 256 位），无需 TLS。在服务器配置中设置 `passphrase` 和 `pbkeylen`，客户端传入相同的密码：

```bash
# 带密码的客户端：
ffplay "srt://host:6000?streamid=subscribe:/live/stream1&passphrase=your_secret"
```

## 使用场景

- **贡献链路** — 公网低延迟采集
- **不稳定网络** — 在蜂窝网络、卫星链路或 Wi-Fi 上实现可靠传输
- **加密传输** — 无需 TLS 开销的点对点媒体加密
- **跨协议分发** — SRT 采集 → HLS/DASH 大规模分发

## 实现细节

- **依赖库：** `github.com/datarhei/gosrt`（纯 Go，无 CGo，无 libsrt 依赖）
- **传输格式：** MPEG-TS over SRT (UDP)
- **认证集成：** 通过 EventBus 钩子进行推流/拉流认证检查
- **连接限制：** 遵循 `limits.max_connections` 配置
