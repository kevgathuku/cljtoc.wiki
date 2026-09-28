# cljtoc Wiki

A Clojure BitTorrent client: crash-only design, pure domain logic, explicit effect boundaries.

These pages are **hand-written feature documentation**. They explain how the client works today — the flow of a download, the decisions behind each subsystem, and how the pieces fit together. The code is the source of truth; the `specs/` directory in the main repo is planning history, not documentation. Domain terms below link to the glossary in `CONTEXT.md` (`Torrent metainfo`, `Swarm`, `Piece`, `Peer connection`, …).

## Topics

- [[Getting Started]] — Run it: commands, directories, your first download.
- [[How a Download Runs]] — The lifecycle of a download, from announce to `:completed`; the coordinator kernel and its loop edge.
- [[Finding Peers]] — Tracker announces over HTTP and UDP, fan-out order, retry schedule.
- [[Talking to Peers]] — Handshake, wire messages, the choking/interest posture machine.
- [[Pieces and Files]] — Piece state, rarest-first selection, block assembly, verification, and how verified bytes become files.
- [[Pause, Resume and Persistence]] — Crash-only state: the encode seam, download ids, and what resume actually does.
- [[Ports, Testing and Architecture]] — Layers, effect ports, envelopes, test doubles, and the decision record.

## Status notes

Seeding (`torrent.seed`) is not implemented. Multi-torrent management is one download at a time. Anything marked "not yet" inline is a real gap, not a roadmap promise.
