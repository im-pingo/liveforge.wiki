[English](Troubleshooting) | **中文**

# 故障排查

## 流无法播放

1. 检查 `/console` 控制台 — 流是否在列表中？
2. 验证推流者是否已连接：`curl http://host:8090/api/v1/streams`
3. 检查服务器日志中是否有认证拒绝信息
4. 确保格式扩展名正确：HLS 用 `.m3u8`，DASH 用 `.mpd`，FLV 用 `.flv`

## HLS/DASH 高延迟

- 减小 `segment_duration`（最小值 = 源的关键帧间隔）
- 确保编码器每 2-4 秒发送关键帧
- 如需最低延迟，使用 WebRTC (WHEP) 或 HTTP-FLV

## ffplay 播放 DASH 卡顿

- LiveForge 在 MPD 中使用 `SegmentTimeline`，请确保使用较新版本的 ffplay/ffmpeg
- 如果出现播放间隙，可能是源编码器的关键帧间隔不规则

## WebRTC 连接失败

- 检查防火墙是否已开放 `udp_port_range` 中的端口
- 如需 NAT 穿透，在 `candidates` 中配置服务器公网 IP：
  ```yaml
  webrtc:
    candidates: ["203.0.113.10"]
  ```
- 验证 STUN 服务器是否可达

## TLS 错误

- 验证证书和密钥文件存在且可读
- 检查证书对所用主机名是否有效
- 测试命令：`openssl s_client -connect host:port`

## 连接数达到上限

- 检查配置中的 `limits.max_connections`
- 通过 API 监控：`GET /api/v1/server/stats`
- 提高限制或增加服务器实例
