[English](WebRTC) | **中文**

# WebRTC WHIP/WHEP

LiveForge 实现了 WHIP（WebRTC-HTTP Ingestion Protocol）和 WHEP（WebRTC-HTTP Egress Protocol）标准，支持浏览器直接推流和超低延迟拉流。

## 配置

```yaml
webrtc:
  enabled: true
  listen: ":8443"
  ice_servers:
    - urls: ["stun:stun.l.google.com:19302"]
  udp_port_range: [20000, 30000]
  candidates: []
  # tls: true  # 可选
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `true` | 是否启用 WebRTC 模块 |
| `listen` | string | `:8443` | HTTP 信令服务器监听地址 |
| `ice_servers` | array | Google STUN | ICE 服务器列表（STUN/TURN） |
| `udp_port_range` | [int, int] | `[20000, 30000]` | ICE 候选的 UDP 端口范围 |
| `candidates` | []string | `[]` | 外部 IP 候选地址（用于 NAT 环境） |
| `tls` | *bool | nil | TLS 覆盖（参见 [服务器与 TLS 配置](Server-&-TLS-zh)） |

## WHIP 推流

### 端点

```
POST /webrtc/whip/{app}/{stream}
Content-Type: application/sdp
```

服务器返回 `201 Created`，响应体为 SDP Answer，`Location` 头指向会话管理 URL。

### 浏览器推流

Web 管理控制台内置了 WHIP 推流功能，打开 `http://localhost:8090/console` 即可通过浏览器摄像头/麦克风直接推流。

### curl 示例

```bash
curl -X POST http://localhost:8443/webrtc/whip/live/stream1 \
  -H "Content-Type: application/sdp" \
  -d @offer.sdp
```

## WHEP 拉流

### 端点

```
POST /webrtc/whep/{app}/{stream}
Content-Type: application/sdp
```

### 播放模式

通过查询参数 `mode` 控制播放行为：

| 模式 | URL 示例 | 说明 |
|------|----------|------|
| `realtime`（默认） | `/webrtc/whep/live/stream1?mode=realtime` | 跳过 GOP 缓存，等待下一个直播关键帧。最低延迟，但首帧较慢 |
| `live` | `/webrtc/whep/live/stream1?mode=live` | 发送 GOP 缓存实现秒开，然后接续直播数据。更流畅，但延迟略高 |

## 会话管理

| 方法 | 端点 | 说明 |
|------|------|------|
| `DELETE` | `/webrtc/session/{id}` | 关闭指定会话 |
| `PATCH` | `/webrtc/session/{id}` | ICE Trickle 候选（Content-Type: `application/trickle-ice-sdpfrag`） |

## 使用场景

- **浏览器推流**：通过 WHIP 协议，用户可直接在浏览器中使用摄像头推流，无需安装任何软件
- **超低延迟播放**：WebRTC 端到端延迟通常在 200-500ms
- **实时互动**：适合连麦、视频会议等需要极低延迟的场景
- **跨协议桥接**：RTMP/RTSP 推流 -> WebRTC WHEP 拉流，或反之
