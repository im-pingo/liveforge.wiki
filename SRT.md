**English** | [中文](SRT-zh)

# SRT (Secure Reliable Transport)

The SRT module provides low-latency, reliable streaming over UDP using the pure-Go `datarhei/gosrt` library. SRT carries MPEG-TS data and supports AES encryption for secure delivery over unreliable networks.

## Configuration

```yaml
srt:
  enabled: true
  listen: ":6000"
  latency: 120
  # passphrase: "your_secret"
  # pbkeylen: 16
```

| Field | Default | Description |
|-------|---------|-------------|
| `enabled` | `false` | Enable the SRT module |
| `listen` | `:6000` | UDP address to bind |
| `latency` | `120` | Receiver latency in milliseconds |
| `passphrase` | _(empty)_ | AES encryption passphrase (empty = no encryption) |
| `pbkeylen` | `0` | Crypto key length: 0, 16, 24, or 32 bytes |

## Stream ID Format

The SRT stream ID determines whether the connection publishes or subscribes, and which stream key to use.

| Format | Example | Description |
|--------|---------|-------------|
| `publish:` prefix | `publish:/live/stream1` | Publish to stream |
| `subscribe:` prefix | `subscribe:/live/stream1` | Subscribe to stream |
| SRT Access Control | `#!::r=/live/stream1,m=publish` | Standard SRT ACL syntax |
| Bare path | `/live/stream1` | Defaults to subscribe |

## Publish (Ingest)

```bash
# FFmpeg push via SRT:
ffmpeg -re -i input.mp4 -c copy -f mpegts \
  "srt://host:6000?streamid=publish:/live/stream1"

# With encryption:
ffmpeg -re -i input.mp4 -c copy -f mpegts \
  "srt://host:6000?streamid=publish:/live/stream1&passphrase=your_secret"

# OBS: Set output to Custom, Server: srt://host:6000?streamid=publish:/live/stream1
```

## Play (Subscribe)

```bash
ffplay "srt://host:6000?streamid=subscribe:/live/stream1"

# VLC: Open Network Stream → srt://host:6000?streamid=subscribe:/live/stream1
```

## Cross-Protocol Examples

```bash
# RTMP push → SRT pull
ffmpeg -re -i input.mp4 -c copy -f flv rtmp://host:1935/live/stream1
ffplay "srt://host:6000?streamid=subscribe:/live/stream1"

# SRT push → HLS pull
ffmpeg -re -i input.mp4 -c copy -f mpegts "srt://host:6000?streamid=publish:/live/stream1"
ffplay http://host:8080/live/stream1.m3u8
```

## Encryption

SRT uses AES encryption (128, 192, or 256-bit) built into the protocol — no TLS needed. Configure `passphrase` and `pbkeylen` in the server config, and pass the same passphrase to the client:

```bash
# Client with passphrase:
ffplay "srt://host:6000?streamid=subscribe:/live/stream1&passphrase=your_secret"
```

## Use Cases

- **Contribution links** — Low-latency ingest over the public internet
- **Unreliable networks** — Reliable streaming over cellular, satellite, or Wi-Fi
- **Encrypted transport** — Point-to-point media encryption without TLS overhead
- **Cross-protocol distribution** — SRT ingest → HLS/DASH delivery to large audiences

## Implementation Details

- **Library:** `github.com/datarhei/gosrt` (pure Go, no CGo, no libsrt dependency)
- **Transport:** MPEG-TS over SRT (UDP)
- **Auth integration:** EventBus hooks for publish/subscribe auth checks
- **Connection limits:** Respects `limits.max_connections` configuration
