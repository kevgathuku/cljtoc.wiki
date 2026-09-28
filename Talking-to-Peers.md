# Talking to Peers

← [[Home]]

## Handshake first, always

Every peer connection opens with a 68-byte handshake: length prefix, the `BitTorrent protocol` string, 8 reserved bytes, the torrent's **info hash** (SHA-1 over the info dictionary's exact original bytes — never a re-encoding), and our 20-byte peer id. A peer whose info hash doesn't match is not our swarm; the connection closes. Timeouts on the handshake are configured, not hardcoded.

## Nine messages, one shape each

Handshake aside, the wire carries nine BEP-3 messages, each a Clojure record with a symmetric build/parse over complete byte arrays:

`KeepAlive Choke Unchoke Interested NotInterested Have Bitfield Request Piece Cancel`

Blocks cap at 16 KiB. The protocol layer never sees TCP framing or stream reassembly — bytes in, records out. BEP 10 and fast-extension messages are ignored with reserved bytes preserved: core transfer first, extensions later.

## Posture is a pure function

Per-peer choking, interest, and availability evolve through `apply-message`: `(peer-state, message) → peer-state`. A `Choke` requeues the peer's assigned piece; an `Unchoke`, `Have`, or `Bitfield` makes it requestable; `Piece` accumulates blocks toward assembly (see [[Pieces and Files]]). Availability is stored as a `java.util.BitSet` behind an immutable abstraction — the domain itself only ever sees plain index sets (see [[Ports, Testing and Architecture]] for why the seam matters).

## The worker

`coordination/peer_worker.clj` runs one connection: handshake, then a loop forwarding socket reads onto the shared event channel as `:peer-connected` / `:peer-message` / `:peer-disconnected` events. Workers crash on error; the coordinator treats the disconnect event as the signal (crash-only all the way down). Each worker's channel closes when it exits, so the loop can observe "everyone is gone" structurally instead of inferring it from bookkeeping.
