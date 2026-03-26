[English](Recording) | **中文**

# 录制模块

录制模块可自动将直播流保存为 FLV 文件，支持基于时长的分片和文件完成回调。

## 配置

```yaml
record:
  enabled: false
  stream_pattern: "live/*"
  format: flv
  path: "/data/record/{date}/{stream_key}_{time}.{ext}"
  segment:
    mode: duration
    duration: 30m
    max_size: 512MB
  on_file_complete:
    url: ""
```

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enabled` | bool | `false` | 是否启用录制模块 |
| `stream_pattern` | string | `live/*` | 匹配需要录制的流名称（支持 glob 通配符） |
| `format` | string | `flv` | 录制格式 |
| `path` | string | 见上 | 录制文件路径模板 |
| `segment.mode` | string | `duration` | 分片模式 |
| `segment.duration` | duration | `30m` | 分片时长 |
| `segment.max_size` | string | `512MB` | 单个分片最大文件大小 |
| `on_file_complete.url` | string | `""` | 文件写入完成后的回调 URL |

## 路径模板变量

| 变量 | 说明 | 示例 |
|------|------|------|
| `{stream_key}` | 流名称（`/` 自动转换为路径分隔符） | `live/stream1` -> `live/stream1` |
| `{date}` | 录制日期 | `2024-01-15` |
| `{time}` | 录制时间 | `143052` |
| `{ext}` | 文件扩展名（与 format 对应） | `flv` |

路径示例：
```
配置: /data/record/{date}/{stream_key}_{time}.{ext}
结果: /data/record/2024-01-15/live/stream1_143052.flv
```

## 文件完成回调

当一个录制文件写入完成（分片切割或流结束）时，向配置的 URL 发送 POST 请求：

```json
{
  "stream_key": "live/stream1",
  "file_path": "/data/record/2024-01-15/live/stream1_143052.flv",
  "bytes": 52428800,
  "duration": 1800.5
}
```

| 字段 | 说明 |
|------|------|
| `stream_key` | 流名称 |
| `file_path` | 文件完整路径 |
| `bytes` | 文件大小（字节） |
| `duration` | 录制时长（秒） |

## 工作原理

1. 当匹配 `stream_pattern` 的流开始推流时，创建录制会话
2. 流的帧数据写入 FLV 文件
3. 当 `segment.duration` 到期或 `segment.max_size` 达到上限时，创建新的分片文件
4. 当推流者停止时，录制会话结束，最后一个分片被关闭

## 使用场景

- **直播归档** -- 录制直播流供后续点播回放
- **安防录像** -- 基于时长分片的持续录制
- **合规录制** -- 捕获匹配模式的所有流，配合自动化后处理
