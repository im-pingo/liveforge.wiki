[English](Home) | **中文**

# LiveForge

**基于 Go 语言的高性能多协议直播流媒体服务器。**

LiveForge 是一个开源、模块化的流媒体服务器，支持实时采集、转封装和分发音视频。支持 RTMP、RTSP、SRT、WebRTC（WHIP/WHEP）、HLS、LL-HLS、DASH、HTTP-FLV、HTTP-TS、FMP4、GB28181 和 WebSocket 流媒体 -- 所有功能集成在一个二进制文件中，零外部依赖。

## 支持的协议

| 方向 | 协议 |
|------|------|
| **推流（Publish）** | RTMP, RTSP (TCP + UDP), SRT, WebRTC WHIP, GB28181 |
| **拉流（Subscribe）** | RTMP, RTSP, SRT, WebRTC WHEP, HLS, LL-HLS, DASH, HTTP-FLV, HTTP-TS, FMP4, WebSocket |

任意推流协议可通过任意拉流协议播放。例如：RTMP 推流 → WebRTC 拉流，或 GB28181 摄像头 → HLS 播放。

## 支持的编解码器

- **视频：** H.264, H.265/HEVC, VP8, VP9, AV1
- **音频：** AAC, Opus, G.711 (PCMU/PCMA), MP3, G.722, G.729, Speex

## 核心特性

- **[音频转码](Audio-Transcoding-zh)** — 跨协议按需编解码桥接（AAC ↔ Opus ↔ G.711 ↔ MP3）
- **[GB28181](GB28181-zh)** — 完整视频监控支持：SIP 信令、实时拉流、录像回放、云台控制、报警、设备模拟器
- **[集群部署](Cluster-Deployment-zh)** — 多协议转推和回源拉流（RTMP/SRT/RTSP/RTP/GB28181），支持 HTTP 调度器
- **[LL-HLS](LLHLS-zh)** — 低延迟 HLS，部分分片和阻塞式播放列表刷新
- **[Prometheus 监控](Metrics-zh)** — 服务器级和流级监控指标，Grafana 即用查询
- **[测试工具](Testing-Tools-zh)** — 内置 lf-test CLI 和 GB28181 设备模拟器

## 快速开始

### 编译与运行

```bash
git clone https://github.com/im-pingo/liveforge.git
cd liveforge
go build -o liveforge ./cmd/liveforge
./liveforge -c configs/liveforge.yaml
```

### 推流

**RTMP（OBS / FFmpeg）：**

```bash
ffmpeg -re -i input.mp4 -c copy -f flv rtmp://localhost:1935/live/stream1
```

**RTSP：**

```bash
ffmpeg -re -i input.mp4 -c copy -f rtsp rtsp://localhost:8554/live/stream1
```

**SRT：**

```bash
ffmpeg -re -i input.mp4 -c copy -f mpegts "srt://localhost:6000?streamid=publish:/live/stream1"
```

**WebRTC（浏览器）：**

打开 `http://localhost:8090/console`，点击 **"+ WebRTC Publish"**，选择摄像头/麦克风，开始推流。

**GB28181：**

将 IP 摄像头指向 `localhost:5060`，或使用内置模拟器：
```bash
go run ./tools/gb28181-sim -server 127.0.0.1:5060
```

### 播放

| 协议 | URL |
|------|-----|
| RTMP | `rtmp://localhost:1935/live/stream1` |
| RTSP | `rtsp://localhost:8554/live/stream1` |
| SRT | `srt://localhost:6000?streamid=subscribe:/live/stream1` |
| HLS / LL-HLS | `http://localhost:8080/live/stream1.m3u8` |
| DASH | `http://localhost:8080/live/stream1.mpd` |
| HTTP-FLV | `http://localhost:8080/live/stream1.flv` |
| HTTP-TS | `http://localhost:8080/live/stream1.ts` |
| FMP4 | `http://localhost:8080/live/stream1.mp4` |
| WebSocket | `ws://localhost:8080/ws/live/stream1.flv` |
| WebRTC | 打开控制台，选择流，通过 WebRTC 标签页预览 |

## 导航

请使用 **侧边栏** 浏览各功能的详细文档，包括配置、协议、GB28181、集群部署、音频转码、LL-HLS、认证、录制、Webhook、REST API、监控指标、测试工具、架构、使用场景和故障排查。
