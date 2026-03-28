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

## ffplay LL-HLS first play stutter

FFmpeg's HLS demuxer does not support LL-HLS extensions (`EXT-X-PART`, blocking reload). It treats the playlist as standard HLS and needs at least 3 completed segments for smooth playback (due to `live_start_index=-3`). LiveForge automatically detects legacy clients (no `_HLS_msn` query parameter) and holds the first playlist response until 3 segments are available. This adds ~4-6 seconds of initial latency for ffplay but ensures stutter-free playback. LL-HLS-aware clients (hls.js, Safari) are unaffected and get sub-second latency via blocking reload.

If stutter persists, ensure `gop_cache` is enabled in the `stream` config (it is by default) — the segmenter uses the GOP cache to pre-populate the first segment.

## ffplay DASH stuttering

- LiveForge uses `SegmentTimeline` in the MPD. Ensure you're using a recent ffplay/ffmpeg build.
- If playback gaps occur, the source encoder may have irregular keyframe intervals.

## DASH audio error in browser

If Chrome/Edge shows `CHUNK_DEMUXER_ERROR_APPEND_FAILED: audio object type 0x40 does not match what is specified in the mimetype`, this is caused by a URL conflict between LL-HLS and DASH init segments. When both LL-HLS (fmp4 mode) and DASH are active, `init.mp4` was shared by both protocols. dash.js creates separate SourceBuffers for video and audio, but `init.mp4` returned the LL-HLS combined (video+audio) init segment. Chrome's MSE found an unexpected audio track and rejected it.

Fixed by:

- DASH now uses `vinit.mp4` for its video init segment, avoiding the LL-HLS conflict.
- ESDS uses the ISO 14496-1 4-byte expandable descriptor length encoding (Chrome MSE compatible).
- The DASH codec string now parses the actual `audioObjectType` from the AudioSpecificConfig.

If you encounter this error on an older version, upgrade to the latest build.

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
