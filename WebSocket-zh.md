[English](WebSocket) | **中文**

# WebSocket 流媒体

WebSocket 流媒体通过 WebSocket 协议传输音视频数据，适用于浏览器端低延迟播放。

## 配置

```yaml
websocket:
  enabled: false
  listen: ":8080"
  path: "/ws/{stream}.{format}"
```

> **注意**：WebSocket 模块默认关闭。若 `listen` 地址与 HTTP 流媒体模块相同（默认均为 `:8080`），则两者共享同一端口。

## URL 格式

```
ws://host:8080/ws/live/stream1.flv
ws://host:8080/ws/live/stream1.ts
ws://host:8080/ws/live/stream1.mp4
```

## 支持的格式

| 格式 | 说明 |
|------|------|
| `flv` | FLV 容器，配合 flv.js 在浏览器播放 |
| `ts` | MPEG-TS 容器 |
| `mp4` | fMP4 容器，配合 MSE 在浏览器播放 |

## 使用场景

- **浏览器低延迟播放**：通过 WebSocket 传输 FLV 数据，配合 flv.js 实现低延迟播放
- **防火墙穿透**：WebSocket 基于 HTTP 升级，更容易穿越企业防火墙和代理
- **双向通信基础**：WebSocket 连接可复用于未来的控制指令传输
