[English](Home) | **中文**

# LiveForge

**基于 Go 语言的高性能多协议直播流媒体服务器。**

LiveForge 是一个开源、模块化的流媒体服务器，支持实时采集、转封装和分发音视频。支持 RTMP、RTSP、SRT、WebRTC（WHIP/WHEP）、HLS、LL-HLS、DASH、HTTP-FLV、HTTP-TS、FMP4、GB28181 和 WebSocket 流媒体，使用一个服务进程运行。默认构建要求 Go 1.26+，不依赖原生 FFmpeg；可选音频转码需要 `audiocodec` 构建标签、CGO 和 FFmpeg/libav 开发库。

## Agent 优先项目地图

以下仓库文档是 AI agent 在修改或集成 LiveForge 前应使用的事实来源：

1. [Agent 约束](https://github.com/im-pingo/liveforge/blob/main/AGENTS.md) —— 代码变更、文档同步、构建、测试和安全规则
2. [机器可读清单](https://github.com/im-pingo/liveforge/blob/main/agent-manifest.json) —— 能力、端口、安装方式和限制
3. [AI 简明地图](https://github.com/im-pingo/liveforge/blob/main/llms.txt) —— 快速发现和导航
4. [AI 完整地图](https://github.com/im-pingo/liveforge/blob/main/llms-full.txt) —— 构建方式、API、验证和安全边界
5. [OpenAPI 契约](https://github.com/im-pingo/liveforge/blob/main/docs/api/openapi.yaml) 与 [配置 schema](https://github.com/im-pingo/liveforge/blob/main/docs/config/config.schema.json)

处理代码或部署任务时，请先阅读 Agent 约束，再阅读 [`docs/recipes/`](https://github.com/im-pingo/liveforge/tree/main/docs/recipes/) 中的相关 recipe、源码包和测试。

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

- **[音频转码](Audio-Transcoding-zh)** —— 跨协议按需编解码桥接（AAC ↔ Opus ↔ G.711 ↔ MP3）
- **[GB28181](GB28181-zh)** —— 完整视频监控支持：SIP 信令、实时拉流、录像回放、云台控制、报警、设备模拟器
- **[集群部署](Cluster-Deployment-zh)** —— 多协议转推和回源拉流（RTMP/SRT/RTSP/RTP/GB28181），支持 HTTP 调度器
- **[LL-HLS](LLHLS-zh)** —— 低延迟 HLS，部分分片和阻塞式播放列表刷新
- **[Prometheus 监控](Metrics-zh)** —— 服务器级和流级监控指标，Grafana 即用查询
- **[测试工具](Testing-Tools-zh)** —— 内置 lf-test CLI 和 GB28181 设备模拟器

## 快速开始

### 编译与运行

```bash
git clone https://github.com/im-pingo/liveforge.git
cd liveforge
go version  # Go 1.26 或更高版本
go build -o liveforge ./cmd/liveforge
./liveforge -c configs/liveforge.yaml
```

默认构建不包含音频转码。如需 FFmpeg 后端，请按照[源码编译 recipe](https://github.com/im-pingo/liveforge/blob/main/docs/recipes/source-build.md)，使用 `CGO_ENABLED=1 -tags audiocodec` 编译。

### Docker

Compose 默认从当前源码构建镜像。只有 `v*` 标签完成发布流程后，才会发布版本化 GHCR 镜像（`ghcr.io/im-pingo/liveforge:vX.Y.Z`）和 release binary。GHCR package 需设为 Public 才能匿名拉取，否则先执行 `docker login ghcr.io`。

```bash
docker compose build
docker compose up -d
```

使用已完成发布的镜像：

```bash
export LIVEFORGE_IMAGE=ghcr.io/im-pingo/liveforge:vX.Y.Z
docker pull "$LIVEFORGE_IMAGE"
docker compose up -d --no-build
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
