# How a Download Runs

← [[Home]]

## Lifecycle states

One `Download` record carries the whole job: torrent description, piece state, peer connections, lifecycle state, statistics. The state moves:

```
:idle → :starting → :downloading → :completed | :paused | :failed
```

`:paused` and `:failed` are both resumable; resume re-enters at `:downloading`. There is no separate "seeding" state — completion is terminal.

## The run prelude (before any peer is dialed)

`run-download` refuses cheap failures first, in order:

1. **Compile the output layout** from the info dictionary — one derivation of entries, sizes, total, and piece length (see [[Pieces and Files]]). Uncompilable layouts fail `:disk-error` before a socket opens.
2. **Initialize the output layout** — every declared file created at its declared length, including zero-length files.
3. **Materialize verified pieces** — on resume, bytes the record claims as verified are read out of the piece cache, hash-checked, and written into the output files. Anything missing or corrupt goes back to `:needed` for the swarm. Asking "complete?" only after this is what lets `:completed` mean *content on disk*, not *files exist*.
4. **Dial** — tracker-supplied peer addresses, capped at `:max-peers`, each get a peer worker on a shared event channel.

## Kernel and edge

The swarm loop is split in two on purpose:

- The **coordinator kernel** (`orchestration/coordinator.clj`) is pure: `(state, event) → (state, effects)`. It plans — which piece to request, when to assemble and verify, when to requeue — and emits effects as data (`{:send …}`, `{:write-verified …}`). It never touches a socket, a file, or a channel, so it tests without doubles.
- The **loop edge** (`run-event-loop` + `perform-effects!` in `orchestration/download.clj`) delivers: block requests go out over the network port, verified pieces go to the cache *and* the output layout, stats update. A failed send treats the peer as disconnected (close, requeue, drop bookkeeping); a failed verified write unwinds and fails the download rather than verifying air.

The decision this encodes: the real bugs live in *how planning meets effects* (stranded assignments, silent peers), so the seam between them is explicit and the failure unwind lives in exactly one place.

## Swarm exhaustion

The loop ends two ways: every piece verifies (complete), or the swarm is exhausted — **no live peer connections, no dials still in flight, and pieces still incomplete**. The `:pending-dials` set is the subtle part: a refused connection must not fail the run while other dials are still resolving. As a backstop, the event channel itself closes when every worker exits, which fails the download the same way. Connected-but-choking peers do *not* count as exhaustion — that wait is currently unbounded.

## Completion

`complete-download` stamps `completed-at`, refreshes the clock, and pins the rate at the run average. It performs no disk I/O: by the time it runs, every byte is already verified in the output files.
