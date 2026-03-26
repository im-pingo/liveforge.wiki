**English** | [中文](Usage-Scenarios‐zh)

# Usage Scenarios

This page describes common deployment patterns for LiveForge.

## 1. Live Event Streaming

Distribute a live event to a large audience via CDN-friendly protocols.

```
OBS Studio ---(RTMP)---> LiveForge ---(HLS/DASH)---> CDN ---> Viewers
```

**Setup:**

1. Configure OBS to push RTMP to `rtmp://liveforge-server:1935/live/event1`
2. Viewers access `https://cdn.example.com/live/event1.m3u8` (HLS) or `.mpd` (DASH)
3. The CDN pulls from LiveForge's HTTP listener at `:8080`
4. GOP cache ensures new viewers get instant playback without waiting for a keyframe

**Relevant config:**

```yaml
rtmp:
  enabled: true
http_stream:
  enabled: true
  hls:
    segment_duration: 6
    playlist_size: 5
```

## 2. Security Camera NVR

Ingest RTSP streams from IP cameras, record continuously, and provide real-time preview.

```
IP Camera ---(RTSP)---> LiveForge --+---(Record)---> FLV files
                                    +---(WebRTC)---> Browser preview
```

**Setup:**

1. Cameras push RTSP to `rtsp://liveforge-server:8554/cam/front-door`
2. Recording captures all streams matching `cam/*` to disk
3. Open the web console to preview any camera feed in real time via WebRTC

**Relevant config:**

```yaml
rtsp:
  enabled: true
webrtc:
  enabled: true
record:
  enabled: true
  stream_pattern: "cam/*"
  path: "/data/nvr/{date}/{stream_key}_{time}.{ext}"
  segment:
    duration: 30m
```

## 3. Browser-to-Browser Ultra-Low-Latency

Use WebRTC WHIP/WHEP for sub-second latency between browsers.

```
Browser A ---(WHIP)---> LiveForge ---(WHEP)---> Browser B
```

**Setup:**

1. Open the web console, click **"+ WebRTC Publish"**, select camera/mic
2. Share the WHEP playback URL or open the console on another device
3. End-to-end latency is typically under 500ms

**Relevant config:**

```yaml
webrtc:
  enabled: true
  ice_servers:
    - urls: ["stun:stun.l.google.com:19302"]
  udp_port_range: [20000, 30000]
```

## 4. Multi-Protocol Distribution

Accept a single ingest and distribute via every supported output protocol simultaneously.

```
FFmpeg ---(RTMP)---> LiveForge --+---(RTMP)---> RTMP players
                                 +---(RTSP)---> RTSP players
                                 +---(HLS)----> Mobile browsers
                                 +---(DASH)---> Adaptive players
                                 +---(FLV)----> Web players (flv.js)
                                 +---(FMP4)---> MSE players
                                 +---(WHEP)---> WebRTC viewers
                                 +---(WS)-----> WebSocket players
```

**Setup:**

1. Publish once: `ffmpeg -re -i input.mp4 -c copy -f flv rtmp://localhost:1935/live/stream1`
2. Play from any protocol -- all URLs are available immediately
3. No additional configuration needed; all modules are enabled by default

## 5. Authenticated Premium Streaming

Protect streams with JWT tokens for publishers and HTTP callbacks for subscribers, with webhooks for analytics.

```
Publisher ---(RTMP + JWT)---> LiveForge ---(auth callback)---> Your Backend
                                  |
                                  +---(webhooks)---> Analytics Service
                                  +---(HLS)--------> Paying Subscribers
```

**Setup:**

1. Publisher sends a JWT token with the RTMP stream key
2. Subscribers are verified via an HTTP callback to your auth backend
3. Webhook notifications track all publish/subscribe events for analytics

**Relevant config:**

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
      - url: "https://analytics.example.com/events"
        secret: "webhook-secret"
        retry: 3
```
