# Matchmaking & Sessions — Reference

> Last verified: `[SET on setup]` · Owner agents: `api-specialist`, `api-specialist`

## Flow

1. Client requests a match via the API (see `api.md`) → enters a queue (Redis).
2. Matchmaker groups players by skill/latency/party and forms a match.
3. A match is assigned to a realtime process/room; players receive connection
   details and a session token bound to that match.
4. Realtime process runs the authoritative sim (see `realtime.md`) until the match
   ends; results are persisted (see `persistence.md`).

## Matchmaker Design

- Keep the queue in Redis (sorted sets by skill/wait time). Expand match criteria
  as wait time grows (skill band widening) to bound queue time.
- Latency-aware grouping where region matters.
- Party/pre-made handling: keep parties together, balance against solos.
- Backfill for drop-in games; graceful handling when a match can't fill.

## Session Lifecycle

- One authoritative session per match; sticky to its process.
- Reconnection: a dropped player can rejoin the same session within a grace window
  (session state kept in Redis/in-memory, GC'd on timeout).
- Clean teardown: persist results, release the room, remove session keys.

## Pitfalls

- Unbounded queue growth with no criteria widening (infinite wait)
- Match state with no reconnection window (one blip = lost match)
- Assigning a match without sticky routing to its process
