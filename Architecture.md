**English** | [中文](Architecture‐zh)

# Architecture

LiveForge is built on a modular, event-driven architecture. This page describes the core systems that enable protocol-agnostic stream processing.

## Module System

Every feature in LiveForge is implemented as a **Module** -- a self-contained unit that registers with the server during startup.

### Module Interface

```go
type Module interface {
    Name() string
    Init(s *Server) error
    Hooks() []HookRegistration
    Close() error
}
```

| Method | Purpose |
|--------|---------|
| `Name()` | Returns the module identifier (e.g., `"rtmp"`, `"auth"`, `"notify"`) |
| `Init(s)` | Initializes the module with access to the server (config, stream hub, event bus) |
| `Hooks()` | Returns event hook registrations (sync or async handlers) |
| `Close()` | Performs graceful cleanup |

### Module Registration

Modules are registered in order during server startup. On shutdown, modules are closed in **LIFO** (Last-In, First-Out) order, ensuring protocol listeners stop before management modules.

Built-in modules (registration order): `auth`, `rtmp`, `rtsp`, `httpstream`, `webrtc`, `api`, `notify`, `record`

> **Note:** `auth` is registered first because sync hooks must be registered before protocol modules start accepting connections.

## Event Bus

The EventBus is the central nervous system connecting modules without direct dependencies.

### Hook Modes

| Mode | Behavior |
|------|----------|
| **Sync** | Runs in priority order during `Emit()`. If any sync hook returns an error, execution stops and the error propagates to the caller. Used for auth rejection. |
| **Async** | Runs in separate goroutines after all sync hooks succeed. Errors are logged but do not block the caller. Used for notifications and recording. |

### Priority Ordering

Hooks are sorted by priority (lower number = higher priority, executed first):

| Priority | Module | Purpose |
|----------|--------|---------|
| 10 | auth | Reject unauthorized publish/subscribe (sync) |
| 50 | record | Start/stop recording sessions (async) |
| 90 | notify | Send webhook notifications (async) |
| 100 | httpstream | Clean up HLS/DASH managers (async) |

### Event Types

```
EventStreamCreate    EventStreamDestroy
EventPublish         EventPublishStop
EventSubscribe       EventSubscribeStop
EventRepublish       EventSubscriberSkip
EventPublishAlive    EventSubscribeAlive    EventStreamAlive
EventVideoKeyframe   EventAudioHeader
EventForwardStart    EventForwardStop
EventOriginPullStart EventOriginPullStop
```

## Stream Lifecycle

Each stream transitions through a simple state machine:

```
 [Idle] ---(publish)---> [Publishing] ---(publisher stops)---> [Idle]
   |                                                              |
   +---------(idle_timeout expires / delete API)---------> [Destroying]
```

| State | Description |
|-------|-------------|
| **Idle** | Stream exists but has no publisher. Waiting for `no_publisher_timeout`. |
| **WaitingPull** | Stream is waiting for an origin pull to complete. |
| **NoPublisher** | Stream has subscribers but no publisher. Waiting for `no_publisher_timeout`. |
| **Publishing** | Active publisher writing frames. Subscribers can connect. |
| **Destroying** | Stream is being torn down. Removed from the hub. |

Key behaviors:

- A stream is created on-demand when the first publish or subscribe request arrives
- Subscribers can connect before a publisher (they wait for media)
- When the publisher disconnects, the stream returns to Idle and waits `no_publisher_timeout` for a new publisher
- If no publisher arrives and no subscribers remain, `idle_timeout` triggers stream destruction

## GOP Cache

The **Group of Pictures (GOP) cache** stores the most recent complete GOP (from one keyframe to the next). When a new subscriber connects:

1. The GOP cache is sent immediately, giving the subscriber a keyframe to start decoding
2. The subscriber then reads live frames from the ring buffer

This eliminates the delay of waiting for the next keyframe from the publisher, providing instant playback startup across all protocols.

## Ring Buffer

The ring buffer is a **lock-free Single-Producer Multi-Consumer (SPMC)** data structure:

- The publisher writes AVFrames to a single write position
- Each subscriber maintains its own independent read position
- No locks, no copying -- subscribers read directly from shared memory
- If a subscriber falls behind the writer, it skips ahead (triggering `max_skip_count` tracking)
- A signal mechanism wakes subscribers when new data is available

This design scales efficiently with subscriber count since adding more readers does not increase write-side overhead.

## Data Flow

```
Publisher
    |
    v
[Stream] ---> [GOP Cache] ---> (new subscribers get instant start)
    |
    v
[Ring Buffer] ---> Subscriber 1 (RTMP)
    |           |-> Subscriber 2 (RTSP)
    |           |-> Subscriber 3 (WebRTC)
    |
    v
[Muxer Manager] ---> FLV Muxer ---> HTTP-FLV / WS-FLV subscribers
                  |-> TS Muxer  ---> HTTP-TS / HLS segments
                  |-> FMP4 Muxer --> HTTP-FMP4 / DASH segments
```
