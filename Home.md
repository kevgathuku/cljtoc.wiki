> **Generated file — do not edit directly.** Index built by `scripts/generate-wiki.py`; descriptions live in its `PAGES` table.

# cljtoc Wiki

A Clojure BitTorrent client: crash-only supervision, pure domain logic, explicit effect boundaries. Each page below is generated from that feature's `spec.md` and `data-model.md` — the specs are the source of truth.

## Features

- [[Architecture]] — Vision, user journeys, architectural principles and roadmap.
- [[Bencode Parser]] — .torrent decoding/encoding and the metadata domain model.
- [[Tracker Protocol]] — HTTP/UDP tracker announce and peer discovery.
- [[Peer Wire Protocol]] — Handshake, peer messages and the connection state machine.
- [[Piece Management]] — Piece tracking, selection, block assembly and verification.
- [[Download Orchestration]] — End-to-end download: coordination, ports, pause/resume.

## Spec → page map

| Spec | Wiki page |
| ---- | --------- |
| `specs/001-clojure-bittorrent-client/spec.md` | [[Architecture]] |
| `specs/002-bencode-parser/spec.md` + `specs/002-bencode-parser/data-model.md` | [[Bencode Parser]] |
| `specs/003-tracker-protocol/spec.md` + `specs/003-tracker-protocol/data-model.md` | [[Tracker Protocol]] |
| `specs/004-peer-wire-protocol/spec.md` + `specs/004-peer-wire-protocol/data-model.md` | [[Peer Wire Protocol]] |
| `specs/005-piece-management/spec.md` + `specs/005-piece-management/data-model.md` | [[Piece Management]] |
| `specs/006-download-orchestration/spec.md` + `specs/006-download-orchestration/data-model.md` | [[Download Orchestration]] |
