[English](Server-&-TLS) | **中文**

# 服务器与 TLS 配置

## 服务器配置

```yaml
server:
  name: "streamserver-01"
  log_level: info
  drain_timeout: 30s
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `name` | string | `liveforge` | 服务器实例名称，用于日志标识和集群区分 |
| `log_level` | string | `info` | 日志级别（debug / info / warn / error） |
| `drain_timeout` | duration | `30s` | 优雅关闭时等待现有连接排空的超时时间 |

## TLS 配置

### 全局 TLS

```yaml
tls:
  cert_file: "/path/to/cert.pem"
  key_file: "/path/to/key.pem"
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `cert_file` | string | PEM 编码的证书文件路径 |
| `key_file` | string | PEM 编码的私钥文件路径 |

当 `cert_file` 和 `key_file` 同时配置时，所有模块默认启用 TLS。

### 模块级 TLS 覆盖

每个协议模块都有一个 `tls` 字段（类型为 `*bool`，三态值），可以独立覆盖全局 TLS 行为：

| `tls` 值 | 行为 |
|-----------|------|
| 不设置（nil） | 跟随全局配置：若全局配置了证书则启用 TLS，否则不启用 |
| `true` | 强制启用 TLS（若全局未配置证书则报错） |
| `false` | 强制关闭 TLS（即使全局配置了证书也使用明文） |

### 覆盖规则

| 全局证书已配置 | 模块 `tls` 值 | 结果 |
|:-:|:-:|:-:|
| 是 | nil | TLS 开启 |
| 是 | true | TLS 开启 |
| 是 | false | TLS 关闭（明文） |
| 否 | nil | TLS 关闭 |
| 否 | true | 启动报错 |
| 否 | false | TLS 关闭 |

### 混合 TLS 配置示例

以下示例演示同一服务器上不同模块使用不同的 TLS 策略：

```yaml
# 全局 TLS 证书
tls:
  cert_file: "/etc/ssl/certs/live.pem"
  key_file: "/etc/ssl/private/live.key"

# RTMP：使用 RTMPS（跟随全局，自动启用）
rtmp:
  enabled: true
  listen: ":1935"
  # tls 不设置，跟随全局 -> RTMPS

# HTTP 流媒体：在反向代理后面，不需要 TLS
http_stream:
  enabled: true
  listen: ":8080"
  tls: false  # 强制关闭 TLS

# API：仅内网访问，不需要 TLS
api:
  enabled: true
  listen: ":8090"
  tls: false  # 强制关闭 TLS

# WebRTC：跟随全局，使用 HTTPS 信令
webrtc:
  enabled: true
  listen: ":8443"
  # tls 不设置，跟随全局 -> HTTPS
```

在此配置中，RTMP 和 WebRTC 监听器使用 TLS，而 HTTP 流媒体和 API 监听器保持明文 HTTP。
