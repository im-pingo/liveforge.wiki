[English](Testing-Tools) | **中文**

# 测试工具

LiveForge 内置两个测试工具：**lf-test** 集成测试命令行工具和 **gb28181-sim** 设备模拟器。

## lf-test 命令行工具

`tools/lf-test` 是一个综合集成测试工具，用于验证服务器全部功能。支持 push、play、auth 和 cluster 子命令，支持断言表达式和 JSON 输出，适合 CI 集成。

### 编译

```bash
go build -o lf-test ./tools/lf-test
```

或直接运行：

```bash
go run ./tools/lf-test <子命令> [参数]
```

### 推流测试

使用任意支持的协议向服务器推送测试流。

```bash
go run ./tools/lf-test push \
  --protocol rtmp \
  --target rtmp://localhost:1935/live/test \
  --duration 5s \
  --timeout 30s \
  --assert "push.frames_sent>0" \
  --output json
```

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--protocol` | `rtmp` | 推流协议：`rtmp`、`rtsp`、`srt`、`whip`、`gb28181` |
| `--target` | —（必需） | 目标 URL（如 `rtmp://host:1935/live/test`） |
| `--duration` | `0` | 推流时长；`0` = 直到源耗尽 |
| `--timeout` | `30s` | 总超时 |
| `--token` | — | 鉴权 Token |
| `--assert` | — | 断言表达式（可重复） |
| `--output` | 自动 | 输出格式：`human`、`json`（根据 TTY 自动检测） |

**支持的推流协议：**

| 协议 | 目标格式 |
|------|----------|
| RTMP | `rtmp://host:1935/app/stream` |
| RTSP | `rtsp://host:8554/app/stream` |
| SRT | `srt://host:6000?streamid=publish:/app/stream` |
| WHIP | `http://host:8443/webrtc/whip/app/stream` |
| GB28181 | `host:5060`（SIP 服务器地址；`--token` = API 服务器地址用于触发 invite） |

GB28181 推流模式下，`lf-test` 模拟完整的 GB28181 设备：SIP REGISTER、等待 INVITE（通过 API 触发）、发送 RTP/PS 媒体。

### 拉流测试

使用任意支持的协议从服务器拉流并收集统计信息。

```bash
go run ./tools/lf-test play \
  --protocol hls \
  --url http://localhost:8080/live/test.m3u8 \
  --duration 5s \
  --assert "video.fps>=29" \
  --assert "audio.frames>0"
```

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--protocol` | `rtmp` | 拉流协议：`rtmp`、`rtsp`、`srt`、`whep`、`httpflv`、`wsflv`、`hls`、`llhls`、`dash` |
| `--url` | —（必需） | 流 URL |
| `--duration` | `0` | 拉流时长；`0` = 直到服务端关闭 |
| `--timeout` | `30s` | 总超时 |
| `--token` | — | 鉴权 Token |
| `--assert` | — | 断言表达式（可重复） |
| `--output` | 自动 | 输出格式 |

拉流命令收集视频 FPS、音频帧数、码率、编解码信息和延迟指标。

### 鉴权测试

测试推流和拉流的鉴权流程。

```bash
go run ./tools/lf-test auth \
  --target rtmp://localhost:1935/live/test \
  --token "eyJhbGciOiJIUzI1NiIs..."
```

### 集群测试

自动启动多节点集群、推流并验证中继。

```bash
go run ./tools/lf-test cluster \
  --topology origin-edge \
  --relay-protocol srt \
  --push-protocol rtmp \
  --play-protocol hls \
  --duration 5s \
  --assert "cluster.relay_ms<500"
```

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--topology` | `origin-edge` | 拓扑：`origin-edge`、`origin-multi-edge`、`origin-center-edge` |
| `--push-protocol` | `rtmp` | 向源站推流的协议 |
| `--play-protocol` | `rtmp` | 从边缘拉流的协议 |
| `--relay-protocol` | `rtmp` | 集群中继的协议 |
| `--stream` | `live/test` | 流名 |
| `--duration` | `5s` | 拉流时长 |
| `--edges` | `1` | 边缘节点数量（用于 `origin-multi-edge`） |
| `--binary` | 自动检测 | liveforge 可执行文件路径 |
| `--timeout` | `120s` | 总超时 |

集群命令的执行流程：
1. 如未指定 `--binary`，自动编译 liveforge（查找 `./bin/liveforge`）
2. 为每个节点生成唯一端口的 YAML 配置
3. 启动源站、中心（如适用）和边缘进程
4. 向源站推送测试流
5. 从边缘拉流并收集指标
6. 报告结果并清理

### 断言表达式

所有子命令支持 `--assert` 进行声明式验证：

```bash
--assert "push.frames_sent>0"
--assert "video.fps>=29"
--assert "audio.frames>0"
--assert "cluster.relay_ms<500"
```

断言失败时返回非零退出码，适合 CI 流水线。

### JSON 输出

使用 `--output json` 获取机器可读输出：

```bash
go run ./tools/lf-test push \
  --protocol rtmp \
  --target rtmp://localhost:1935/live/test \
  --duration 3s \
  --output json
```

## gb28181-sim（设备模拟器）

`tools/gb28181-sim` 模拟 GB28181 IPC 摄像头，用于验收测试，执行完整的 GB28181 设备生命周期。

### 用法

```bash
go run ./tools/gb28181-sim [参数]
```

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `-server` | `127.0.0.1:5060` | LiveForge SIP 服务器地址 |
| `-device-id` | `34020000001110000001` | 模拟设备 ID（20 位国标编码） |
| `-domain` | `3402000000` | SIP 域 |
| `-server-id` | `34020000002000000001` | 服务端设备 ID |
| `-transport` | `udp` | SIP 传输：`udp` 或 `tcp` |
| `-local-port` | `5061` | 本地 SIP 端口 |
| `-keepalive` | `30s` | 心跳间隔 |
| `-fps` | `25` | RTP 视频帧率 |
| `-no-audio` | `false` | 禁用音频生成 |

### 工作流程

1. **SIP REGISTER** — 向 LiveForge SIP 服务器注册
2. **周期性心跳** — 按配置间隔发送心跳 MESSAGE
3. **目录响应** — 响应目录查询，返回模拟通道信息（摄像头名称、厂商 "Hikvision"、GPS 坐标）
4. **INVITE 处理** — 收到 INVITE 后启动 RTP/PS 流（通过 ffmpeg 生成 H.264+AAC）
5. **PTZ 确认** — 记录收到的云台控制指令
6. **BYE 处理** — 收到 BYE 后停止流

### 前置要求

- **ffmpeg** 必须在 PATH 中（用于生成 H.264+AAC 测试媒体）

### 示例流程

```bash
# 终端 1：启动 LiveForge
./liveforge -c configs/liveforge.yaml

# 终端 2：启动模拟器
go run ./tools/gb28181-sim -server 127.0.0.1:5060

# 终端 3：通过 API 触发实时预览
curl -X POST http://localhost:8090/api/v1/gb28181/channels/34020000001110000001/play

# 终端 4：观看流
ffplay http://localhost:8080/gb28181/34020000001110000001.flv
```

## testkit 库

`tools/testkit/` 包含可复用的 Go 包，供 `lf-test` 和集成测试使用：

| 包 | 用途 |
|----|------|
| `push/` | 协议推流器（RTMP、RTSP、SRT、WHIP、GB28181） |
| `play/` | 协议播放器（RTMP、RTSP、SRT、WHEP、HTTP-FLV、WS-FLV、HLS、LL-HLS、DASH） |
| `cluster/` | 集群拓扑构建器和进程管理 |
| `analyzer/` | 流统计收集器（FPS、码率、帧数） |
| `report/` | 结构化推流/拉流报告生成 |
| `source/` | 测试媒体源（FLV 文件读取器，支持循环） |
| `auth/` | 鉴权测试工具 |
| `testutil/` | 集成测试的服务器生命周期辅助工具 |

这些包可直接在 Go 集成测试中导入：

```go
import "github.com/im-pingo/liveforge/tools/testkit/push"
import "github.com/im-pingo/liveforge/tools/testkit/play"
```
