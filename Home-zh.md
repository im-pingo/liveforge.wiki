[English](Home) | **中文**

# LiveForge Wiki

> LiveForge -- 基于 Go 语言的高性能多协议直播流媒体服务器。

---

## 核心特性

- **单一可执行文件** -- 单一二进制文件 + 单一 YAML 配置，零外部依赖
- **协议桥接** -- 任意输入协议可通过任意输出协议播放（例如 RTMP 推流 -> WebRTC 拉流）
- **模块化架构** -- 只启用你需要的协议模块，按需组合
- **环境变量展开** -- 配置文件中使用 `${ENV_VAR}` 引用环境变量，便于部署管理
- **优雅关闭** -- 支持 drain_timeout 排空超时，确保连接有序断开

## 快速开始

### 编译

```bash
go build -o liveforge ./cmd/liveforge
```

### 运行

```bash
./liveforge -c configs/liveforge.yaml
```

### 使用 FFmpeg 推流

```bash
# RTMP 推流
ffmpeg -re -i input.mp4 -c copy -f flv rtmp://localhost:1935/live/stream1

# RTSP 推流
ffmpeg -re -i input.mp4 -c copy -f rtsp rtsp://localhost:8554/live/stream1
```

### 播放各协议 URL

```bash
# RTMP
ffplay rtmp://localhost:1935/live/stream1

# HLS
ffplay http://localhost:8080/live/stream1.m3u8

# DASH
ffplay http://localhost:8080/live/stream1.mpd

# HTTP-FLV
ffplay http://localhost:8080/live/stream1.flv

# HTTP-TS
ffplay http://localhost:8080/live/stream1.ts

# HTTP-FMP4
ffplay http://localhost:8080/live/stream1.mp4

# RTSP
ffplay rtsp://localhost:8554/live/stream1
```

### Web 管理控制台

打开浏览器访问 `http://localhost:8090/console`，默认登录凭据：

- 用户名：`admin`
- 密码：`admin`

---

**请使用侧边栏浏览各功能的详细文档。**
