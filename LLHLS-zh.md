[English](LLHLS) | **中文**

# LL-HLS（低延迟 HLS）

LiveForge 实现了 Apple 的低延迟 HLS 规范，支持亚秒级延迟的 HTTP 流分发。LL-HLS 在标准 HLS 基础上扩展了部分分片、阻塞式播放列表刷新和预加载提示。

## 配置

```yaml
http_stream:
  enabled: true
  listen: ":8080"
  llhls:
    enabled: true
    part_duration: 0.2
    segment_count: 4
    container: "fmp4"
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `llhls.enabled` | bool | `false` | 启用 LL-HLS（替代常规 HLS 响应 `.m3u8` 请求） |
| `llhls.part_duration` | float | `0.2` | 部分分片（PART）目标时长（秒） |
| `llhls.segment_count` | int | `4` | 滑动窗口中已完成分片的数量 |
| `llhls.container` | string | `"fmp4"` | 容器格式：`"fmp4"`（推荐）或 `"ts"` |

> 启用 LL-HLS 后，`.m3u8` 请求返回 LL-HLS 播放列表。常规 HLS 和 LL-HLS 互斥 —— `llhls.enabled: true` 启用 LL-HLS，`false` 使用常规 HLS。

## 工作原理

### 部分分片

LL-HLS 不再等待完整分片（通常 6 秒），而是将分片切分为小的**部分（Part）**（默认 200ms）。每个部分独立可寻址和分发。

```
完整分片 (6s)
├── Part 0 (200ms)   ← 立即可用
├── Part 1 (200ms)
├── Part 2 (200ms)
├── ...
└── Part 29 (200ms)
```

### 阻塞式播放列表刷新

传统 HLS 需要客户端轮询播放列表更新。LL-HLS 使用**阻塞式刷新**：客户端指定等待的媒体序列号（MSN）和部分编号，服务端在内容就绪前保持响应挂起。

查询参数：

| 参数 | 说明 |
|------|------|
| `_HLS_msn=N` | 阻塞直到媒体序列 N 可用 |
| `_HLS_part=P` | 阻塞直到当前分片的部分 P 可用 |
| `_HLS_skip=YES` | 返回增量播放列表（省略客户端已有的分片） |

### 播放列表示例

```m3u8
#EXTM3U
#EXT-X-VERSION:9
#EXT-X-TARGETDURATION:6
#EXT-X-SERVER-CONTROL:CAN-BLOCK-RELOAD=YES,PART-HOLD-BACK=0.6
#EXT-X-PART-INF:PART-TARGET=0.200000
#EXT-X-MEDIA-SEQUENCE:3

#EXTINF:6.000000,
3.m4s
#EXTINF:6.000000,
4.m4s
#EXT-X-PART:DURATION=0.200000,URI="5.0.m4s"
#EXT-X-PART:DURATION=0.200000,URI="5.1.m4s"
#EXT-X-PART:DURATION=0.200000,URI="5.2.m4s"
#EXT-X-PRELOAD-HINT:TYPE=PART,URI="5.3.m4s"
```

### 增量播放列表

当客户端发送 `_HLS_skip=YES` 时，服务端返回带 `EXT-X-SKIP` 的播放列表，省略客户端已有的分片，减少带宽消耗。

## URL 格式

| 资源 | URL 模式 |
|------|----------|
| 播放列表 | `/{app}/{key}.m3u8` |
| 初始化段 | `/{app}/{key}/init.mp4` |
| 完整分片 | `/{app}/{key}/{MSN}.m4s` |
| 部分分片 | `/{app}/{key}/{MSN}.{part}.m4s` |

### 阻塞刷新示例

```bash
# 等待媒体序列 5
curl "http://localhost:8080/live/stream1.m3u8?_HLS_msn=5"

# 等待当前分片的第 3 部分
curl "http://localhost:8080/live/stream1.m3u8?_HLS_msn=5&_HLS_part=3"

# 增量播放列表
curl "http://localhost:8080/live/stream1.m3u8?_HLS_skip=YES"
```

## 容器格式

### fMP4（推荐）

碎片化 MP4 是 LL-HLS 的推荐容器：
- 每个部分是独立的 moof+mdat 盒子
- 初始化段包含编解码配置（moov 盒子）
- 比 TS 更好的压缩率和编解码支持

### MPEG-TS

TS 作为备选方案：
- 配置 `container: "ts"`
- 容器别名 `mpegts` 和 `mpeg-ts` 自动规范化为 `ts`
- 每个部分是一系列 TS 包

## 播放器兼容性

### 原生 LL-HLS 支持
- **Safari** — macOS 和 iOS 完整原生支持
- **hls.js 1.0+** — 启用 `lowLatencyMode: true`

### 旧版播放器兼容

不支持 LL-HLS 的播放器（如 ffplay、旧版 hls.js）正常工作：
- 请求 `.m3u8` 时不带阻塞参数
- LiveForge 等待至少 3 个完整分片后返回播放列表
- FFmpeg 的 HLS 解复用器使用 `live_start_index=-3`，3 个分片确保平滑启动
- 可正常播放，但延迟为标准 HLS 水平（约 15-30 秒）

## 延迟调优

| 设置 | 延迟影响 | 权衡 |
|------|----------|------|
| `part_duration: 0.1` | 更低延迟（约 1 秒） | HTTP 请求更多，开销更大 |
| `part_duration: 0.2` | 平衡（约 2 秒） | 推荐默认值 |
| `part_duration: 0.5` | 较高延迟（约 3 秒） | 请求更少，更稳定 |
| `segment_count: 3` | 更短缓冲 | 对网络抖动容忍度低 |
| `segment_count: 6` | 更长缓冲 | 更抗抖动，延迟更高 |

## 测试 LL-HLS

```bash
# 推流
ffmpeg -re -i input.mp4 -c copy -f flv rtmp://localhost:1935/live/test

# 用 ffplay 播放（旧版模式，约 15 秒延迟）
ffplay http://localhost:8080/live/test.m3u8

# 用 Safari 或 hls.js 播放以获得真正的 LL-HLS 体验（约 2 秒延迟）

# 用 lf-test 测试
go run ./tools/lf-test play --protocol llhls --url http://localhost:8080/live/test.m3u8
```

## 架构

| 组件 | 文件 | 职责 |
|------|------|------|
| `LLHLSManager` | `module/httpstream/llhls_manager.go` | 编排分片生产和播放列表服务 |
| `LLHLSSegmenter` | `module/httpstream/llhls_segmenter.go` | 将输入帧切分为部分分片 |
| `LLHLSPlaylist` | `module/httpstream/llhls_playlist.go` | 生成支持阻塞和增量的 LL-HLS 播放列表 |
| `handler_hls.go` | `module/httpstream/handler_hls.go` | 播放列表和分片请求的 HTTP 处理器 |
