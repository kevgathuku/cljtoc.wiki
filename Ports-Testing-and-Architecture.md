# Ports, Testing and Architecture

← [[Home]]

## Four layers, one direction

```
Supervisor (lifecycle, restart) — partially built; workers crash, the loop observes
  ↓
Coordination (core.async channels, routing) — peer workers, event loop
  ↓
Protocol (pure parsing/encoding) — bencode, tracker, peer wire
  ↓
Domain (pure torrent logic) — pieces, layouts, state transitions
```

Lower layers never depend on higher ones. The domain takes `(state, event) → state` and knows nothing of sockets or channels; all go-blocks have supervisor ownership.

## Every effect behind a port

Three injectable protocols own all side effects: `INetworkPort` (tracker + peers), `IDiskPort` (cache, layout, state), `ITimePort` (clocks, delays). Production uses the real adapters; tests use in-memory doubles constructed with scripted failures (`:write-error`, `:read-error`, announce captures). A double that disagrees with its adapter is worse than no double — mock and real mirror each other's envelopes exactly, and every behavior that matters is pinned through the real port over temp dirs too.

## Errors are values

Expected failures return `{:ok …}` / `{:error reason :message msg}` maps and never throw; the coordinator branches on them. Boundaries validate with `clojure.spec`, and pure seams carry `s/fdef` contracts pinned by generative checks. Result: the implementation reads as a decision tree over envelopes, and tests assert the decisions.

## Testing without I/O

- **90%+ without the network or disk**: doubles behind the three ports.
- **Real-port cycle tests** (temp dirs) alongside the doubles for every filesystem behavior — mocks have drifted before, and only the real path caught it.
- **Properties, not just examples**: round-trips (bencode, messages, persistence), span invariants against an independent oracle, hostile-input mutations that break one field at a time. When a property passes first try, it gets strengthened until it can fail.

## Decisions, written down

The repo's `docs/adr/` records choices worth not re-litigating — ten so far, in short:

| ADR | Decision |
| --- | -------- |
| 0001 | Hand-written recursive-descent bencode parser; strict BEP-3 validation |
| 0002 | Binary fidelity: byte arrays stay byte arrays, never UTF-8 strings |
| 0003 | HTTP + UDP trackers, compact-first peers, exponential backoff |
| 0004 | Peer wire as records plus a pure posture state machine |
| 0005 | Set-based piece state, linear rarest-first, caller-owned endgame threshold |
| 0006 | Effects behind port protocols over core.async; stream pieces to the layout |
| 0007 | Result-map errors; spec validation at boundaries |
| 0008 | Property-based testing with test.check alongside examples |
| 0009 | Single persistence seam with byte-faithful round-trip; human-readable ids |
| 0010 | CLI persistence through `IDiskPort`, not around it |

The constitution (`..specify/memory/constitution.md`) holds the principles these implement: pure domain, explicit effects, crash-only workers, no hidden state, I/O-free testing.
