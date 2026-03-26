[English](Usage-Scenarios) | **中文**

# 使用场景

## 场景一：活动直播

**架构：** OBS -> RTMP -> LiveForge -> HLS/DASH -> CDN -> 观众

```yaml
rtmp:
  enabled: true
http_stream:
  enabled: true
  cors: true
  hls:
    segment_duration: 4
    playlist_size: 6
```

1. 配置 OBS 推流到 `rtmp://server:1935/live/event1`
2. 将播放地址 `https://cdn.example.com/live/event1.m3u8` 分发给观众
3. 通过 `http://server:8090/console` 监控

## 场景二：安防摄像头录像

**架构：** IP 摄像头 -> RTSP -> LiveForge -> 录制 + WebRTC 预览

```yaml
rtsp:
  enabled: true
  listen: ":8554"
webrtc:
  enabled: true
record:
  enabled: true
  stream_pattern: "camera/*"
  path: "/data/nvr/{stream_key}/{date}_{time}.flv"
  segment:
    duration: 1h
```

1. 摄像头通过 RTSP 推流到 `rtsp://server:8554/camera/front-door`
2. 安保人员通过浏览器控制台中的 WebRTC WHEP 预览
3. 录像以 1 小时为单位存储为 FLV 文件

## 场景三：浏览器间超低延迟

**架构：** 浏览器 -> WHIP -> LiveForge -> WHEP -> 浏览器

```yaml
webrtc:
  enabled: true
  listen: ":8443"
  ice_servers:
    - urls: ["stun:stun.l.google.com:19302"]
```

1. 推流者打开控制台，点击"Publish"，选择摄像头/麦克风
2. 观众打开控制台，选择流，点击"WebRTC"预览
3. 端到端延迟低于一秒

## 场景四：多协议分发

**架构：** 单路推流，多协议分发。

```yaml
rtmp:
  enabled: true
http_stream:
  enabled: true
webrtc:
  enabled: true
rtsp:
  enabled: true
```

通过 RTMP 推流一次，同时分发：
- HLS 服务 iOS/Safari 观众
- DASH 服务 Android/Chrome 观众
- WebRTC 服务超低延迟观众
- RTSP 服务传统播放器
- HTTP-FLV 服务 flv.js 播放器

## 场景五：付费直播认证

**架构：** 推流使用 JWT 认证，拉流使用回调认证。

```yaml
auth:
  enabled: true
  publish:
    mode: "token"
    token:
      secret: "${AUTH_JWT_SECRET}"
  subscribe:
    mode: "callback"
    callback:
      url: "https://api.example.com/auth/subscribe"
      timeout: 3s
notify:
  http:
    enabled: true
    endpoints:
      - url: "http://analytics/events"
        events: ["on_publish", "on_publish_stop", "on_subscribe"]
        secret: "webhook-secret"
        retry: 3
```

1. 推流者从认证服务获取 JWT
2. 在 URL 中附带 `?token=JWT` 进行推流
3. 观众请求流；LiveForge 调用计费服务验证订阅
4. 分析服务接收所有事件的 Webhook
