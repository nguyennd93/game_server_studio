# Realtime Networking — Reference

> Last verified: `[SET on setup]` · Owner agent: `api-specialist`

## Transport

- **WebSocket (TCP)** is the default for browser and cross-platform clients. Use a
  fast library (`ws`, `uWebSockets.js`) or a framework (`Colyseus`, `socket.io`).
- **UDP** (via a native layer or a game-networking library) only when you need
  sub-frame latency and can tolerate/handle loss. Layer your own reliability for
  the messages that need it.
- Confirm the exact library + version in `../VERSION.md` before using its API.

## Connection Lifecycle

1. Client authenticates over HTTP/API → receives a session token (see `api.md`).
2. Client opens the realtime connection presenting the token → server validates
   and binds the socket to the session/player.
3. Heartbeat/ping to detect dead connections; idle timeout closes them.
4. On drop: keep session state briefly for reconnection/resume; GC it on timeout.

## State Replication

- **Full snapshot** vs **delta encoding**: send deltas per tick, periodic keyframes
  for recovery. Full-world-per-tick does not scale.
- **Interest management**: replicate only what each client needs (area of interest,
  relevancy, priority). Bandwidth grows with players — filter hard.
- Serialize compactly (binary/bitpacking where it matters); quantize floats.
- Version every message schema for forward compatibility.

## Authority & Lag Compensation

- Server is authoritative. Client predicts and reconciles against server snapshots.
- Keep input sequence numbers; store short state history for server reconciliation
  / rewind hit-validation where the game needs it.
- Never trust client-reported outcomes (position, score, timing) — validate.

## Pitfalls

- Serialization/compression inside the tick loop → event-loop stall (offload it).
- Unbounded per-connection send buffers → memory + DoS.
- No reconnection path → dropped socket orphans match state.
