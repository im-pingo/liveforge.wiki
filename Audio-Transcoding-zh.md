[English](Audio-Transcoding) | **中文**

# 音频转码

LiveForge 支持跨协议按需音频转码。当订阅者需要的音频编解码与推流者不同时，系统自动创建共享转码管线 —— 只需启用功能，无需额外配置。这是可选的构建 profile；默认构建和 portable release binary 不包含音频转码。

## 工作原理

```
推流者 (AAC) ──→ Stream 环形缓冲区 ──→ RTMP 订阅者 (AAC)   [零拷贝，无转码]
                                    ──→ 转码管理器 ──→ WebRTC 订阅者 (Opus) [共享管线]
                                                    ──→ WebRTC 订阅者 (Opus) [共享管线]
```

1. 订阅者连接并声明所需音频编解码（如 WebRTC WHEP 的 Opus）
2. `TranscodeManager` 对比推流者编解码
3. 若匹配 → 零开销透传，直接使用原始环形缓冲区
4. 若不匹配 → 创建（或复用）目标编解码的 `TranscodedTrack`
5. 转码协程从源环形缓冲区读取，解码为 PCM，按需重采样，再编码为目标编解码
6. 请求相同目标编解码的多个订阅者共享一个管线

## 编解码矩阵

| 源 \ 目标 | AAC | Opus | G.711 μ-law | G.711 A-law | MP3 |
|-----------|-----|------|-------------|-------------|-----|
| **AAC** | 透传 | ✅ | ✅ | ✅ | ✅ |
| **Opus** | ✅ | 透传 | ✅ | ✅ | ✅ |
| **G.711 μ-law** | ✅ | ✅ | 透传 | ✅ | ✅ |
| **G.711 A-law** | ✅ | ✅ | ✅ | 透传 | ✅ |
| **MP3** | ✅ | ✅ | ✅ | ✅ | 透传 |

所有转换通过中间 PCM（16 位有符号整型）表示完成，可按需进行采样率转换。FFmpeg 后端注册了 AAC、Opus、G.711（PCMU/PCMA）、MP3、G.722 和 Speex；上表展示常见的跨协议桥接路径。

## 典型场景

| 场景 | 推流编解码 | 拉流编解码 | 转码路径 |
|------|-----------|-----------|----------|
| RTMP 推流 → WebRTC 拉流 | AAC | Opus | AAC → PCM → Opus |
| WebRTC 推流 → RTMP 拉流 | Opus | AAC | Opus → PCM → AAC |
| GB28181 摄像头 → HLS 播放 | G.711 | AAC | G.711 → PCM → AAC |
| GB28181 摄像头 → WebRTC 播放 | G.711 | Opus | G.711 → PCM → Opus |
| RTMP 推流 → RTMP 拉流 | AAC | AAC | 无（透传） |

## 配置

```yaml
audio_codec:
  enabled: true
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `true` | 启用按需音频转码 |

当 `enabled: false` 时，需要不同编解码的订阅者将不会收到音频轨（仅视频）。

## 编译要求

音频转码要求 Go 1.26+、`CGO_ENABLED=1`、`audiocodec` 构建标签，以及 FFmpeg 的 `libavcodec`、`libswresample`、`libavutil` 开发库。规范命令请参见仓库的[源码编译 recipe](https://github.com/im-pingo/liveforge/blob/main/docs/recipes/source-build.md)。

### macOS

```bash
brew install ffmpeg
CGO_ENABLED=1 go build -tags audiocodec -o liveforge ./cmd/liveforge
```

### Ubuntu / Debian

```bash
apt-get install -y libavcodec-dev libswresample-dev libavutil-dev
CGO_ENABLED=1 go build -tags audiocodec -o liveforge ./cmd/liveforge
```

### 不启用转码

如不需要音频转码，可不使用 CGO 编译：

```bash
CGO_ENABLED=0 go build -o liveforge ./cmd/liveforge
```

服务器正常运行 —— 视频跨协议播放照常工作，但音频仅在推拉流编解码一致时可用。Release binary 使用 portable no-CGO profile；如需转码，请使用带标签的源码构建，或使用仓库 Dockerfile（默认带 `audiocodec`）构建镜像。

## 架构

### 组件

| 组件 | 位置 | 职责 |
|------|------|------|
| `TranscodeManager` | `core/transcode_manager.go` | 管理每个流的转码管线，创建/复用 `TranscodedTrack` |
| `TranscodedTrack` | `core/transcode_manager.go` | 持有目标编解码的环形缓冲区，引用计数管理订阅者 |
| `Registry` | `pkg/audiocodec/registry.go` | 全局编解码注册表，管理解码器/编码器工厂 |
| `Decoder` | `pkg/audiocodec/ff_decoder.go` | FFmpeg 后端解码器（AAC、Opus、G.711、MP3、G.722、Speex → PCM） |
| `Encoder` | `pkg/audiocodec/ff_encoder.go` | FFmpeg 后端编码器（PCM → AAC、Opus、G.711、MP3、G.722、Speex） |
| `Resampler` | `pkg/audiocodec/ff_resampler.go` | 采样率和声道布局转换 |

### 生命周期

1. **订阅者连接** → 协议模块调用 `TranscodeManager.GetOrCreateReader(targetCodec)`
2. **首个该编解码的订阅者** → 创建新 `TranscodedTrack`，启动协程读取源环形缓冲区
3. **后续订阅者** → 引用计数递增，返回同一环形缓冲区读取器
4. **订阅者断开** → 引用计数递减；归零时协程停止，移除 track
5. **推流者断开** → 所有转码协程收到 EOF 停止

### 线程安全

- 每个 `TranscodedTrack` 拥有独立环形缓冲区（SPMC 无锁）
- 解码器/编码器实例为每协程独占（不共享）
- `TranscodeManager` 仅在 track 创建/查找时使用互斥锁
