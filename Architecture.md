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

### Event Lifecycle

```
Publisher connects
  -> EventStreamCreate (if new stream)
  -> EventPublish (auth hooks can reject here)
  -> [streaming...]
  -> EventPublishAlive (periodic)
  -> EventPublishStop
  -> EventStreamDestroy (after idle timeout)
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

## Slow Consumer Protection

LiveForge uses a two-layer defense system to handle subscribers whose consumption speed cannot keep up with the publisher's write speed.

### The Problem

All subscribers read frames from a shared **ring buffer**. The publisher writes to the head; each subscriber reads from its own cursor. When a subscriber is too slow (poor network, overloaded client), the publisher's writes wrap around and overwrite frames the subscriber has not yet read. This causes a **frame skip** — the subscriber jumps forward, losing frames and causing visible playback glitches.

```
Ring Buffer (size=1024):

Writer ──▶ [F1020][F1021][F1022][F1023][F1024][F1025][F1026]...
                                                ▲
                              Fast subscriber reads here (lag ~2%)
                    ▲
     Slow subscriber reads here (lag ~75%) ← danger zone!
```

Without protection, the slow subscriber experiences repeated frame loss and wastes server resources (connection, goroutine, bandwidth) while delivering an unusable viewing experience.

### Layer 1: Proactive Frame Dropping (SlowConsumerFilter)

The `SlowConsumerFilter` wraps each subscriber's ring buffer reader and **proactively drops non-essential frames** before the ring buffer overwrites them. It combines two signals to avoid false positives from transient network jitter:

**Signal 1 — Lag Ratio:** How far the subscriber's read cursor trails behind the writer, as a fraction of the ring buffer capacity. A lag of 0.75 means the subscriber has only 25% of the buffer remaining before data loss.

**Signal 2 — EWMA Send Time:** The exponentially weighted moving average of per-frame send duration. A single network spike does not trigger dropping — sustained slowness is required.

The filter operates as a **3-state state machine**:

```
                     lag < recover (0.5)
     ┌──────────────────────────────────────┐
     │                                      ▼
  ┌──────┐   lag > drop (0.75)    ┌───────────────┐   lag > critical (0.9)   ┌───────────┐
  │Normal│──AND EWMA confirms───▶ │DropNonKeyframe│ ──────────────────────▶  │SkipToKey  │
  └──────┘                        └───────────────┘                          └───────────┘
     ▲                                                                            │
     └────────────────────────────────────────────────────────────────────────────┘
                            lag < recover (0.5)
```

| State | Behavior | Viewer Experience |
|-------|----------|-------------------|
| **Normal** | All frames delivered | Full quality playback |
| **DropNonKeyframe** | Only keyframes, audio, and sequence headers are delivered. Interframes (B/P frames) are dropped | Reduced framerate (keyframe-only video), audio uninterrupted |
| **SkipToKey** | All video frames dropped until the next keyframe arrives. Audio and sequence headers still delivered | Brief video freeze, audio continues, then resumes at reduced framerate |

**Anti-Jitter: EWMA Smoothing**

The EWMA prevents a single slow send from triggering frame dropping:

```
ewma = alpha × current_send_time + (1 - alpha) × previous_ewma
```

With `alpha=0.3` and a normal frame send time of 33ms (30fps):
- Single spike to 200ms: `0.3 × 200 + 0.7 × 33 = 83.1ms` — below the 2× threshold (66ms). No drop triggered.
- Three consecutive spikes: EWMA climbs past 66ms — dropping begins.
- After spikes end: EWMA decays back to ~33ms within 4-5 frames.

**Anti-Oscillation: Hysteresis**

The entry threshold (75%) and recovery threshold (50%) differ by 25 percentage points. This **dead zone** prevents the filter from rapidly toggling between Normal and DropNonKeyframe when lag hovers near the boundary:

```
         50%         75%         90%
──────────┤───────────┤───────────┤──────────▶ lag
          │  dead zone │
          │ (no state  │
   Normal │  change)   │ DropNonKey│  SkipToKey
◀─recover─┤           ├──entry───▶├──entry───▶
```

A subscriber at 60% lag stays in whatever state it was already in — no oscillation.

**Configuration Tuning Guide**

| Scenario | Recommended Adjustment |
|----------|----------------------|
| High-bitrate streams (4K, 10+ Mbps) | Increase `ring_buffer_size` to 4096+, lower `lag_drop_ratio` to 0.6 |
| Low-latency requirements | Lower `lag_drop_ratio` to 0.5, lower `lag_critical_ratio` to 0.75 |
| Tolerant of degradation | Raise `lag_drop_ratio` to 0.85 to delay dropping |
| Frequent false positives | Lower `ewma_alpha` to 0.1 for heavier smoothing |
| Disable frame dropping | Set `slow_consumer.enabled: false` |

See [Limits & Stream](Limits-&-Stream#slow-consumer-configuration) for the full configuration reference.

### Layer 2: Reactive Disconnect (SkipTracker)

If frame dropping is insufficient and the ring buffer still overwrites the subscriber's unread data, the **SkipTracker** counts these overwrite events. If `max_skip_count` overwrites occur within `max_skip_window`, the subscriber is forcibly disconnected.

This is the last-resort protection for the server — a subscriber that cannot keep up even with frame dropping is consuming resources for zero benefit.

### How the Two Layers Work Together

```
Publisher writes frames
        │
        ▼
   Ring Buffer
        │
        ├──▶ Fast Subscriber: reads all frames, Normal state ✓
        │
        └──▶ Slow Subscriber:
              │
              ├─ Lag 20%  → SlowConsumerFilter: Normal (all frames)
              ├─ Lag 60%  → SlowConsumerFilter: Normal (within dead zone)
              ├─ Lag 78%  → SlowConsumerFilter: DropNonKey (drop interframes)
              │              Subscriber catches up...
              ├─ Lag 45%  → SlowConsumerFilter: Normal (recovered)
              │              Subscriber falls behind again...
              ├─ Lag 92%  → SlowConsumerFilter: SkipToKey (emergency)
              ├─ Still behind → Ring buffer overwrites! SkipTracker: skip #1
              ├─ Overwrites again → SkipTracker: skip #2
              ├─ Overwrites again → SkipTracker: skip #3
              └─ Overwrites again → SkipTracker: skip #4 > max_skip_count(3) → DISCONNECT
```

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
