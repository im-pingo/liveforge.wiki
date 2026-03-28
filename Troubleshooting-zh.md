[English](Troubleshooting) | **中文**

# 故障排查

## 流无法播放

**现象**：拉流时返回 "stream not found" 或无法连接。

**排查步骤**：

1. 确认推流是否成功：
   ```bash
   curl http://localhost:8090/api/v1/streams
   ```
   检查返回的流列表中是否有目标流，且 `state` 为 `publishing`。

2. 确认流名称一致：推流 URL 中的 `app/stream` 必须与拉流一致。例如推流到 `rtmp://host/live/stream1`，则 HLS 地址为 `/live/stream1.m3u8`。

3. 确认协议模块已启用：检查配置文件中对应模块的 `enabled` 字段是否为 `true`。

4. 检查日志输出，查看是否有认证拒绝或连接错误信息。

---

## HLS/DASH 高延迟

**现象**：HLS 或 DASH 播放延迟超过 20 秒。

**可能原因与解决方案**：

| 原因 | 解决方案 |
|------|----------|
| 分片时长过长 | 减小 `segment_duration`（建议 2-4 秒） |
| 播放列表过大 | 减小 `playlist_size`（HLS 建议 3-5） |
| 播放器缓冲策略 | 调整播放器的缓冲参数（如 hls.js 的 `liveSyncDuration`） |
| 推流关键帧间隔过大 | 在编码器端设置关键帧间隔为 2 秒 |

调整配置示例：
```yaml
http_stream:
  hls:
    segment_duration: 2
    playlist_size: 3
  dash:
    segment_duration: 2
    playlist_size: 10
```

---

## ffplay LL-HLS 首次播放卡顿

**现象**：使用 ffplay 播放 LL-HLS 流时首次出现卡顿。

**说明**：FFmpeg 的 HLS 解复用器不支持 LL-HLS 扩展（`EXT-X-PART`、阻塞式重载）。它将播放列表视为标准 HLS，需要至少 3 个完整分片才能流畅播放（因为 `live_start_index=-3`）。LiveForge 会自动检测旧版客户端（无 `_HLS_msn` 查询参数），并在首次请求播放列表时等待 3 个分片准备就绪后再返回。这会为 ffplay 增加约 4-6 秒的初始延迟，但确保无卡顿播放。支持 LL-HLS 的客户端（hls.js、Safari）不受影响，仍可通过阻塞式重载获得亚秒级延迟。

如果仍然卡顿，请确保 `stream` 配置中启用了 `gop_cache`（默认启用）— 分段器使用 GOP 缓存预填充首个分片。

---

## ffplay 播放 DASH 卡顿

**现象**：使用 ffplay 播放 DASH 流时出现卡顿或缓冲。

**说明**：ffmpeg 的 DASH 解封装器（dashdec.c）会在首次请求 MPD 时缓存 `SegmentTemplate @duration`，后续不再更新。如果首次请求时分片数不足，可能导致时长计算错误。

**解决方案**：

1. LiveForge 已内置处理：MPD 响应会等待至少 3 个分片就绪后才返回。

2. 如仍有问题，尝试使用其他播放器（VLC、mpv）或浏览器播放器。

3. ffplay 播放 DASH 时使用明确的协议参数：
   ```bash
   ffplay -fflags nobuffer http://localhost:8080/live/stream1.mpd
   ```

---

## 浏览器 DASH 音频错误

**现象**：Chrome/Edge 显示 `CHUNK_DEMUXER_ERROR_APPEND_FAILED: audio object type 0x40 does not match what is specified in the mimetype`。

**原因**：LL-HLS 和 DASH 初始化段的 URL 冲突。当 LL-HLS（fmp4 模式）和 DASH 同时活跃时，`init.mp4` 被两个协议共用。dash.js 为音频和视频创建独立的 SourceBuffer，但 `init.mp4` 返回的是 LL-HLS 的合并（视频+音频）初始化段。Chrome 的 MSE 发现了意外的音频轨道并拒绝了它。

**修复方式**：

- DASH 现在使用 `vinit.mp4` 作为视频初始化段 URL，避免与 LL-HLS 冲突。
- ESDS 使用 ISO 14496-1 4 字节可扩展描述符长度编码（兼容 Chrome MSE）。
- DASH 编解码器字符串现在从 AudioSpecificConfig 解析实际的 `audioObjectType`。

如遇此错误，请升级到最新版本。

---

## WebRTC 连接失败

**现象**：WHIP 推流或 WHEP 拉流时，ICE 连接失败或长时间 checking。

**排查步骤**：

1. **检查 UDP 端口**：确保 `udp_port_range` 范围内的端口（默认 20000-30000）可从外部访问。

2. **检查 STUN 服务器**：确认 ICE 服务器配置正确且可达。

3. **NAT 环境**：若服务器在 NAT 后面，需配置 `candidates` 为外部 IP：
   ```yaml
   webrtc:
     candidates: ["203.0.113.10"]
   ```

4. **检查防火墙**：确保防火墙允许 UDP 流量通过。

5. **查看浏览器控制台**：打开 `chrome://webrtc-internals/` 查看详细的 ICE 连接日志。

---

## TLS 错误

**现象**：启动时报 TLS 相关错误，或客户端连接时证书校验失败。

**常见问题**：

| 错误信息 | 原因 | 解决方案 |
|----------|------|----------|
| `TLS enabled but cert/key not configured` | 模块 `tls: true` 但全局未配置证书 | 配置 `tls.cert_file` 和 `tls.key_file` |
| `failed to load TLS certificate` | 证书文件路径错误或格式不正确 | 检查文件路径和证书格式（PEM） |
| 客户端证书校验失败 | 使用了自签名证书 | 客户端添加信任或使用正规 CA 证书 |

**验证命令**：
```bash
openssl s_client -connect host:port
```

---

## 连接数达到上限

**现象**：新连接被拒绝，日志显示 "max connections reached"。

**排查步骤**：

1. 检查当前连接数：
   ```bash
   curl http://localhost:8090/api/v1/server/stats
   ```

2. 调整限制配置：
   ```yaml
   limits:
     max_connections: 0  # 0 表示不限制
     max_subscribers_per_stream: 0
   ```

3. 检查是否有僵尸连接：查看流列表中的订阅者数量是否合理。

4. 如果需要支持大量连接，确保操作系统的文件描述符限制（ulimit）足够：
   ```bash
   ulimit -n 65535
   ```
