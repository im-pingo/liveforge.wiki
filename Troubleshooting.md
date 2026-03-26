**English** | [中文](Troubleshooting‐zh)

# Troubleshooting

## Stream not playing

1. Check the console at `/console` -- is the stream listed?
2. Verify the publisher is connected: `curl http://host:8090/api/v1/streams`
3. Check server logs for auth rejection messages
4. Ensure the format extension matches: `.m3u8` for HLS, `.mpd` for DASH, `.flv` for FLV

## High latency on HLS/DASH

- Reduce `segment_duration` (minimum = keyframe interval of the source)
- Ensure the encoder sends keyframes every 2-4 seconds
- For lowest latency, use WebRTC (WHEP) or HTTP-FLV instead

## ffplay DASH stuttering

- LiveForge uses `SegmentTimeline` in the MPD. Ensure you're using a recent ffplay/ffmpeg build.
- If playback gaps occur, the source encoder may have irregular keyframe intervals.

## WebRTC connection failure

- Check that the `udp_port_range` ports are open in the firewall
- For NAT traversal, configure `candidates` with the server's public IP:
  ```yaml
  webrtc:
    candidates: ["203.0.113.10"]
  ```
- Verify the STUN server is reachable

## TLS errors

- Verify cert and key files exist and are readable
- Check that the cert is valid for the hostname being used
- Test with: `openssl s_client -connect host:port`

## Connection limit reached

- Check `limits.max_connections` in config
- Monitor via API: `GET /api/v1/server/stats`
- Increase the limit or add more server instances
