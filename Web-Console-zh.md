[English](Web-Console) | **中文**

# Web 管理控制台

LiveForge 内置了一个功能丰富的 Web 管理控制台，提供实时流监控、多协议预览播放和浏览器推流等功能。

## 功能列表

| 功能 | 说明 |
|------|------|
| 实时流列表 | 自动刷新的流列表，展示所有活跃流的状态 |
| 流详情 | 查看流的编解码器、比特率、帧率、GOP 缓存、订阅者分布等详细信息 |
| 预览播放器 | 内置多协议播放器，支持 HLS、DASH、HTTP-FLV、WebRTC、WebSocket 预览 |
| WHIP 浏览器推流 | 直接在浏览器中使用摄像头和麦克风推流到服务器 |
| 流管理 | 删除流、踢掉推流者等管理操作 |
| 服务器信息 | 查看服务器版本、运行时间、已加载模块和监听端点 |

## 访问步骤

1. 确保 API 模块已启用：

```yaml
api:
  enabled: true
  listen: ":8090"
  console:
    username: "admin"
    password: "admin"
```

2. 启动 LiveForge 服务器

3. 打开浏览器访问：`http://localhost:8090/console`

4. 输入用户名和密码登录（默认 `admin` / `admin`）

5. 登录后仪表盘显示所有活跃流。点击流可查看详情并打开预览播放器。

## 预览播放器

控制台内置了多协议预览播放器，支持以下格式：

| 协议 | 说明 |
|------|------|
| HTTP-FLV | 通过 mpegts.js 的低延迟 FLV 播放 |
| WS-FLV | WebSocket FLV 播放 |
| HTTP-TS | MPEG-TS 分块播放 |
| FMP4 | 通过 MSE 的分片 MP4 播放 |
| HLS | HLS.js 自适应播放 |
| DASH | DASH.js 自适应播放 |
| WebRTC | 超低延迟 WHEP 播放 |

## WebRTC 浏览器推流

点击 **"+ WebRTC Publish"** 打开浏览器推流面板：

1. 选择摄像头和麦克风设备
2. 输入流名称（例如 `live/browser1`）
3. 点击 **Start** 开始通过 WHIP 推流
4. 在覆盖层中监控出站比特率和帧统计
5. 点击 **Stop** 结束会话

推流的流可立即通过任意协议播放。

## 安全性

控制台受会话认证保护。在生产环境中请修改默认凭据：

```yaml
api:
  console:
    username: "${CONSOLE_USERNAME}"
    password: "${CONSOLE_PASSWORD}"
```

所有凭据字段支持环境变量展开。
