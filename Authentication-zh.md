[English](Authentication) | **中文**

# 认证模块

认证模块为推流和拉流提供访问控制，支持 JWT 令牌和 HTTP 回调两种认证方式。

## 配置

```yaml
auth:
  enabled: false
  publish:
    mode: "none"
    token:
      secret: "${AUTH_JWT_SECRET}"
      algorithm: HS256
    callback:
      url: ""
      timeout: 3s
  subscribe:
    mode: "none"
    token:
      secret: "${AUTH_JWT_SECRET}"
```

## 认证模式

| 模式 | 值 | 说明 |
|------|------|------|
| 不认证 | `none` | 允许所有请求（默认） |
| JWT 令牌 | `token` | 校验请求中携带的 JWT 令牌 |
| HTTP 回调 | `callback` | 将请求信息 POST 到外部认证服务 |
| 令牌 + 回调 | `token+callback` | 先尝试 JWT 校验，失败后降级到回调认证 |

推流（`publish`）和拉流（`subscribe`）可以分别配置不同的认证模式。

## JWT 令牌模式

### 传递方式

通过 URL 查询参数 `token` 传递：

```
rtmp://host:1935/live/stream1?token=YOUR_JWT_TOKEN
http://host:8080/live/stream1.flv?token=YOUR_JWT_TOKEN
```

### JWT 载荷字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `sub` | string | 否 | 限定的流名称（stream key）。为空则允许所有流 |
| `action` | string | 否 | 限定的动作：`publish` 或 `subscribe`。为空则允许所有动作 |
| `exp` | int64 | 否 | 过期时间（Unix 时间戳）。为 0 则永不过期 |

### Python 生成示例

```python
import hmac, hashlib, base64, json, time

secret = "your-jwt-secret"

header = base64.urlsafe_b64encode(json.dumps(
    {"alg": "HS256", "typ": "JWT"}
).encode()).rstrip(b"=")

payload = base64.urlsafe_b64encode(json.dumps({
    "sub": "live/stream1",
    "action": "publish",
    "exp": int(time.time()) + 3600  # 1 小时后过期
}).encode()).rstrip(b"=")

signing_input = header + b"." + payload
signature = base64.urlsafe_b64encode(
    hmac.new(secret.encode(), signing_input, hashlib.sha256).digest()
).rstrip(b"=")

token = (signing_input + b"." + signature).decode()
print(token)
```

### FFmpeg 使用示例

```bash
ffmpeg -re -i input.mp4 -c copy -f flv \
  "rtmp://localhost:1935/live/stream1?token=YOUR_JWT_TOKEN"
```

## HTTP 回调模式

当使用回调模式时，LiveForge 向配置的 URL 发送 POST 请求：

### 请求载荷

```json
{
  "stream_key": "live/stream1",
  "protocol": "rtmp",
  "remote_addr": "192.168.1.100:54321",
  "token": "可选的token值",
  "action": "publish"
}
```

### 响应规则

- HTTP 状态码 `200`：允许操作
- 其他状态码：拒绝操作

### 配置示例

```yaml
auth:
  enabled: true
  publish:
    mode: "callback"
    callback:
      url: "http://your-auth-service/api/auth"
      timeout: 3s
  subscribe:
    mode: "token"
    token:
      secret: "${AUTH_JWT_SECRET}"
```

## 使用场景

- **纯令牌认证** -- 简单的 JWT 访问控制，无需外部服务
- **纯回调认证** -- 将认证决策委托给后端（例如检查订阅状态）
- **令牌 + 回调** -- JWT 快速路径验证，回调作为复杂授权逻辑的降级方案
- **分离推流/拉流策略** -- 对推流者要求令牌，但允许开放拉流，或反之
