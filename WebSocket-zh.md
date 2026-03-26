[English](WebSocket) | **中文**

# WebSocket 流媒体

LiveForge 支持通过 WebSocket 进行直播流传输，将 FLV、TS 或 FMP4 数据以二进制 WebSocket 帧的形式推送给客户端。适用于基于 Media Source Extensions (MSE) API 的浏览器播放器。

## URL 格式

```
ws://host:8080/ws/{app}/{key}.{format}
```

支持的格式：`flv`、`ts`、`mp4`

### 示例

```
ws://localhost:8080/ws/live/stream1.flv
ws://localhost:8080/ws/live/stream1.ts
ws://localhost:8080/ws/live/stream1.mp4
```

## 共享监听器

WebSocket 流媒体与 [HTTP 流媒体](HTTP-Streaming-zh)共享同一个 HTTP 监听器。无需额外配置或端口 -- `/ws/` 路径前缀会自动将请求路由到 WebSocket 处理器。

## 工作原理

1. 客户端将 HTTP 连接升级为 WebSocket
2. 服务器发送初始化数据（FLV 头或 FMP4 初始化段）作为第一条二进制消息
3. 后续封装的媒体数据以二进制 WebSocket 帧持续推送
4. 当客户端断开连接或流结束时，连接关闭

## 支持的格式

| 格式 | 扩展名 | 内容 | 典型浏览器播放器 |
|------|--------|------|-----------------|
| FLV | `.flv` | FLV 标签（视频 + 音频） | flv.js, mpegts.js |
| TS | `.ts` | MPEG-TS 数据包 | mpegts.js, hls.js |
| FMP4 | `.mp4` | fMP4 初始化段 + moof/mdat 片段 | 原生 MSE |

## 使用场景

- **浏览器低延迟播放** -- 通过 WebSocket-FLV 配合 flv.js 或 mpegts.js 实现亚秒级延迟
- **自定义 Web 播放器** -- 基于 MSE 构建实时监控面板或控制台
- **绕过 HTTP 分块传输限制** -- 某些 CDN 或代理会缓冲 HTTP 分块响应，WebSocket 可避免此问题
