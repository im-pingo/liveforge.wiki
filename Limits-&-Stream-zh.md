[English](Limits-&-Stream) | **中文**

# 限制与流配置

## 限制配置

```yaml
limits:
  max_streams: 0
  max_subscribers_per_stream: 0
  max_connections: 0
  max_bitrate_per_stream: 0
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `max_streams` | int | `0` | 最大流数量限制。`0` 表示不限制 |
| `max_subscribers_per_stream` | int | `0` | 每个流的最大订阅者数量。`0` 表示不限制 |
| `max_connections` | int | `0` | 全局最大连接数（包含推流和拉流）。`0` 表示不限制 |
| `max_bitrate_per_stream` | int | `0` | 每个流的最大比特率（bps）。`0` 表示不限制 |

当达到限制时，新连接将被拒绝并返回相应的错误信息。

## 流配置

```yaml
stream:
  gop_cache: true
  gop_cache_num: 1
  audio_cache_ms: 1000
  ring_buffer_size: 1024
  max_skip_count: 3
  max_skip_window: 60s
  idle_timeout: 30s
  no_publisher_timeout: 15s
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `gop_cache` | bool | `true` | 是否启用 GOP 缓存。启用后新订阅者立即收到最近的关键帧，实现秒开播放 |
| `gop_cache_num` | int | `1` | 缓存的 GOP 数量。值为 1 表示缓存最近一个 GOP |
| `audio_cache_ms` | int | `1000` | 音频缓存时长（毫秒），与视频 GOP 缓存配合使用 |
| `ring_buffer_size` | int | `1024` | 无锁环形缓冲区大小（帧数）。用于推流者向所有订阅者分发媒体帧 |
| `max_skip_count` | int | `3` | 订阅者在窗口期内最大允许跳帧次数 |
| `max_skip_window` | duration | `60s` | 跳帧统计的滑动窗口时长 |
| `idle_timeout` | duration | `30s` | 流空闲超时。流创建后若无推流者连接，超时后自动销毁 |
| `no_publisher_timeout` | duration | `15s` | 推流者断开后，等待重新推流的超时时间。超时后流进入销毁状态 |

### GOP 缓存说明

GOP（Group of Pictures）缓存存储从最近一个关键帧到当前帧的所有数据：

1. 新的关键帧到达时，清空旧缓存，开始新的 GOP
2. 后续的视频帧和音频帧按 DTS 顺序追加到缓存
3. 新订阅者连接时，先发送缓存的 GOP 再接续直播数据

这一机制使新观众无需等待下一个关键帧即可开始播放，显著降低首帧延迟。

### 环形缓冲区

环形缓冲区是一个无锁的单生产者多消费者（SPMC）数据结构。推流者只需写入一次帧数据，所有订阅者并发读取，无需拷贝。如果订阅者落后于写入者太多，会跳到当前位置（计入 `max_skip_count`）。
