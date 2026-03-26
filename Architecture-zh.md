[English](Architecture) | **中文**

# 架构设计

## 模块系统

LiveForge 采用模块化架构，每个协议和功能作为独立模块实现。所有模块实现统一的 `Module` 接口：

```go
type Module interface {
    Name() string
    Init(s *Server) error
    Hooks() []HookRegistration
    Close() error
}
```

### 模块注册与关闭顺序

- **注册顺序**：模块按照注册顺序依次调用 `Init()`，并注册各自的事件钩子
- **关闭顺序**：采用 LIFO（后进先出）反序关闭，确保依赖关系正确释放

```
注册：auth -> rtmp -> rtsp -> http -> webrtc -> record -> notify -> api
关闭：api -> notify -> record -> webrtc -> http -> rtsp -> rtmp -> auth
```

## 事件总线

事件总线（EventBus）是模块间通信的核心机制，支持同步和异步两种钩子模式。

### 同步钩子（Sync）

- 按优先级顺序执行（数值越小优先级越高）
- 任意一个钩子返回错误，立即中断执行并传播错误
- **用途**：认证拒绝（auth 模块注册同步钩子拦截推流/拉流请求）

### 异步钩子（Async）

- 在所有同步钩子成功后，以 goroutine 并发执行
- 不阻塞主流程，错误不影响事件发起方
- **用途**：通知推送、录制触发

### 优先级排序

钩子按 `Priority` 字段升序排列，数值越小越先执行：

| 模块 | 优先级 | 模式 | 说明 |
|------|:------:|:----:|------|
| auth | 10 | 同步 | 认证检查，可拒绝推流/拉流 |
| record | 50 | 异步 | 在推流开始/停止时启动/停止录制 |
| notify | 90 | 异步 | 向 Webhook 端点发送事件通知 |
| httpstream | 100 | 异步 | 清理 HLS/DASH 管理器 |

### 事件类型

```
EventStreamCreate    EventStreamDestroy
EventPublish         EventPublishStop
EventSubscribe       EventSubscribeStop
EventPublishAlive    EventSubscribeAlive    EventStreamAlive
EventVideoKeyframe   EventAudioHeader
```

## 流生命周期

流的状态机管理了从创建到销毁的完整生命周期：

```
           创建
            |
            v
    +---------------+
    |     Idle      |  <--- 流已创建，等待推流者
    +-------+-------+
            |  SetPublisher
            v
    +---------------+
    |  Publishing   |  <--- 推流中，接收并分发媒体帧
    +-------+-------+
            |  RemovePublisher
            v
    +---------------+
    | NoPublisher   |  <--- 推流者断开，等待重连
    +-------+-------+
            |
      +-----+-----+
      |           |
  重新推流     超时(no_publisher_timeout)
      |           |
      v           v
  Publishing  +---------------+
              |  Destroying   |  <--- 销毁中，释放所有资源
              +---------------+
```

### 状态说明

| 状态 | 说明 |
|------|------|
| `idle` | 流已创建，等待推流者连接 |
| `waiting_pull` | 回源拉流等待中 |
| `publishing` | 推流中，正常接收和分发媒体数据 |
| `no_publisher` | 推流者已断开，在 `no_publisher_timeout` 内等待重连 |
| `destroying` | 超时或主动关闭，释放所有资源后销毁流 |

## GOP 缓存

GOP（Group of Pictures）缓存用于实现新订阅者的秒开播放：

1. 收到视频关键帧（Keyframe）时，清空旧缓存，开始新的 GOP
2. 后续的视频帧和音频帧按 DTS 顺序追加到 GOP 缓存
3. 新订阅者连接时，立即发送完整的 GOP 缓存数据
4. 之后从环形缓冲区的当前写入位置开始读取实时帧

此机制保证新观众在几十毫秒内看到画面，无需等待下一个关键帧。同时，序列头（SPS/PPS 和 AudioSpecificConfig）独立缓存，确保解码器参数随时可用。

## 环形缓冲区

环形缓冲区是一个 **无锁的单生产者多消费者（SPMC）** 数据结构：

- 推流者将 AVFrame 写入单一写入位置
- 每个订阅者维护各自独立的读取位置
- 无锁、无拷贝 -- 订阅者直接从共享内存读取数据
- 如果订阅者落后于写入者，会跳到当前位置（触发 `max_skip_count` 计数）
- 信号机制在新数据到达时唤醒订阅者

此设计随订阅者数量高效扩展，因为增加更多读取者不会增加写入端的开销。

## 数据流

```
推流者
    |
    v
[Stream] ---> [GOP 缓存] ---> (新订阅者获得即时启动)
    |
    v
[环形缓冲区] ---> 订阅者 1 (RTMP)
    |           |-> 订阅者 2 (RTSP)
    |           |-> 订阅者 3 (WebRTC)
    |
    v
[Muxer 管理器] ---> FLV Muxer ---> HTTP-FLV / WS-FLV 订阅者
                  |-> TS Muxer  ---> HTTP-TS / HLS 分片
                  |-> FMP4 Muxer --> HTTP-FMP4 / DASH 分片
```
