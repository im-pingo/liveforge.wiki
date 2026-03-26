[English](RTSP) | **中文**

# RTSP 模块

RTSP（Real-Time Streaming Protocol）是 IP 摄像头和监控系统广泛使用的流媒体协议，支持 TCP 和 UDP 两种传输模式。

## 配置

```yaml
rtsp:
  enabled: true
  listen: ":8554"
  rtp_port_range: [10000, 20000]
  # tls: true  # 可选，启用 RTSPS
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `true` | 是否启用 RTSP 模块 |
| `listen` | string | `:8554` | 监听地址和端口 |
| `rtp_port_range` | [int, int] | `[10000, 20000]` | UDP 模式下 RTP 端口范围 |
| `tls` | *bool | nil | TLS 覆盖（参见 [服务器与 TLS 配置](Server-&-TLS-zh)） |

当 TLS 启用时，模块提供 RTSPS 服务。

## 支持的 RTSP 方法

| 方法 | 说明 |
|------|------|
| `OPTIONS` | 查询服务器支持的方法 |
| `DESCRIBE` | 获取流的 SDP 描述 |
| `SETUP` | 协商传输参数（TCP/UDP） |
| `PLAY` | 开始拉流播放 |
| `PAUSE` | 暂停播放 |
| `ANNOUNCE` | 声明推流意图（携带 SDP） |
| `RECORD` | 开始推流 |
| `TEARDOWN` | 关闭会话 |
| `GET_PARAMETER` | 保活心跳 |

## 传输模式

### TCP Interleaved

- RTP 数据封装在 RTSP TCP 连接中传输
- 对防火墙和 NAT 友好，无需额外开放端口
- 适合网络环境复杂的场景

### UDP

- RTP 数据通过独立的 UDP 端口传输
- 更低延迟，更高吞吐量
- 需要确保 `rtp_port_range` 范围内的端口可访问

## 推流示例

```bash
# FFmpeg RTSP 推流（默认 TCP）
ffmpeg -re -i input.mp4 -c copy -f rtsp rtsp://localhost:8554/live/stream1

# FFmpeg RTSP 推流（UDP 模式）
ffmpeg -re -i input.mp4 -c copy -f rtsp -rtsp_transport udp rtsp://localhost:8554/live/stream1
```

## 拉流示例

```bash
# ffplay 拉流（TCP 模式）
ffplay -rtsp_transport tcp rtsp://localhost:8554/live/stream1

# ffplay 拉流（UDP 模式）
ffplay rtsp://localhost:8554/live/stream1

# VLC 拉流
vlc rtsp://localhost:8554/live/stream1
```

## 使用场景

- **IP 摄像头接入**：接收来自安防摄像头的 RTSP 推流
- **监控系统集成**：与 NVR/DVR 系统对接
- **跨协议桥接**：RTSP 摄像头推流 -> HLS/WebRTC 浏览器播放
