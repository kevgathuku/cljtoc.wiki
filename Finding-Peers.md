# Finding Peers

← [[Home]]

## Two protocols, one announce

Peer discovery speaks both transports:

- **HTTP (BEP 3)** — GET announce with percent-encoded binary fields (`info_hash`, `peer_id`). The response is bencoded: peer list, interval, swarm counts. Peers arrive in **compact binary** (6 bytes IPv4 / 18 bytes IPv6) with a **dictionary-list fallback**.
- **UDP (BEP 15)** — connect handshake for a connection id, then announce, all integers through `java.nio.ByteBuffer` big-endian. No retries yet: one exchange attempt per tracker per announce round.

Binary encoding is hand-rolled on purpose: Java's `URLEncoder` writes space as `+` instead of `%20`, which corrupts binary info-hashes.

## Which tracker gets asked, in what order

`pick-tracker-order` builds one sequence and the client walks it until a tracker answers:

1. The primary `:announce` URL.
2. `:announce-list` tiers flattened in order.
3. A small set of well-known public fallback trackers.

Deduplicated, unsupported schemes dropped. The fallbacks mean a torrent whose declared trackers are dead can still find a swarm — a deliberate availability choice, not an accident.

## When to ask again

Each announce outcome feeds a schedule, not just a peer list:

- **Success** — next announce at the tracker's `interval` (default 1800s).
- **Failure** — exponential backoff from a 1s base, capped at 1 hour.

There is currently no re-announce loop mid-download: if the initial swarm drains, the client does not go back to the tracker. That is a known gap, not a policy.

## Where this lives

Pure announce math (URL building, response parsing, peer decoding, order, backoff) sits in `protocol/tracker.clj` — no sockets. Socket I/O (HTTP GET, UDP datagrams, timeouts) sits behind the network port in `ports/network_impl.clj`, with per-kind timeouts overridable at construction. Tests drive the pure half without a network and the adapter half against loopback.
