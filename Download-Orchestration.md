> **Generated file — do not edit directly.** Built from `specs/006-download-orchestration/spec.md` + `specs/006-download-orchestration/data-model.md` by `scripts/generate-wiki.py`.

← [[Home]]
# Feature Specification: End-to-End Single Torrent Download

**Feature Branch**: `006-download-orchestration`  
**Created**: 2026-02-21  
**Status**: Draft  
**Input**: User description: "End-to-end single torrent download"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Download Complete Torrent (Priority: P1)

A user provides a .torrent file and the client downloads all pieces, verifies integrity, and saves the resulting files to disk.

**Why this priority**: This is the core value proposition - a functional BitTorrent client must be able to download a complete file.

**Independent Test**: Can be tested by providing a small .torrent file and verifying all pieces download and hash correctly.

**Acceptance Scenarios**:

1. **Given** a valid .torrent file, **When** the download is started, **Then** the client connects to tracker and begins downloading pieces
2. **Given** sufficient peers with pieces, **When** all pieces download, **Then** each piece is verified against its SHA-1 hash and the complete file is assembled
3. **Given** a completed download, **When** the user checks the output, **Then** the downloaded content matches the original

---

### User Story 2 - Track and Display Download Progress (Priority: P1)

A user can observe download progress showing which pieces are downloaded, verify status, download speed, and ETA.

**Why this priority**: Users need visibility into long-running downloads to confirm the client is working and estimate completion time.

**Independent Test**: Can be tested by starting a download and querying the progress state at intervals.

**Acceptance Scenarios**:

1. **Given** an active download, **When** progress is queried, **Then** the system returns percentage complete, pieces verified count, and current download rate
2. **Given** an active download with multiple peers, **When** progress is queried, **Then** the system reports aggregate download speed across all connections

---

### User Story 3 - Handle Download Failures Gracefully (Priority: P2)

A download continues even when individual peers disconnect or provide corrupt data.

**Why this priority**: Real-world downloads face peer churn and network issues; the client must recover automatically without user intervention.

**Independent Test**: Can be tested by disconnecting peers mid-download and verifying the download continues from other peers.

**Acceptance Scenarios**:

1. **Given** a peer providing corrupt piece data, **When** verification fails, **Then** the piece is re-queued for download from a different peer
2. **Given** all peers disconnect, **When** network recovers, **Then** the client re-establishes connections and continues downloading
3. **Given** a piece fails verification after N attempts, **Then** the download reports an error and allows manual retry

---

### User Story 4 - Pause and Resume Download (Priority: P2)

A user can pause an active download and resume it later without losing progress.

**Why this priority**: Users may need to free bandwidth for other activities or restart their machine.

**Independent Test**: Can be tested by pausing mid-download, checking state, resuming, and verifying no data is lost.

**Acceptance Scenarios**:

1. **Given** an active download, **When** paused, **Then** all peer connections are closed and piece state is persisted
2. **Given** a paused download, **When** resumed, **Then** the client reconnects to tracker/peers and continues from where it left off

---

### Edge Cases

- What happens when no peers are available from the tracker?
- How does the system handle a .torrent file with no valid pieces?
- What happens when disk is full during download?
- How is downloaded data protected against corruption between sessions?

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST parse .torrent files using the bencode parser (feature 002)
- **FR-002**: System MUST contact trackers to obtain peer addresses using the tracker protocol (feature 003)
- **FR-003**: System MUST connect to peers and exchange messages using the peer wire protocol (feature 004)
- **FR-004**: System MUST select pieces using rarest-first strategy from piece management (feature 005)
- **FR-005**: System MUST verify each piece against its SHA-1 hash from the torrent metadata
- **FR-006**: System MUST write verified pieces to disk in the correct file layout
- **FR-007**: System MUST maintain piece state (needed, in-flight, verified) across the download
- **FR-008**: System MUST re-download pieces when verification fails
- **FR-009**: System MUST expose download progress including percentage, speed, and peer count
- **FR-010**: System MUST support pausing and resuming downloads with state persistence
- **FR-011**: System MUST handle peer disconnection and connect to alternative peers
- **FR-012**: System MUST report errors when download cannot complete (no peers, corrupt data, disk issues)

### Key Entities

- **Torrent**: Represents a download job with metadata (info-hash, piece length, piece hashes, files) and runtime state (piece state, peers, progress)
- **PeerConnection**: Active connection to a peer with state (choked, interested, bitfield, pending requests)
- **PieceState**: Tracks which pieces are needed, in-flight, or verified (from feature 005)
- **DownloadProgress**: Snapshot of current progress (pieces complete, bytes downloaded, rate, peer count)

## Data Model: End-to-End Single Torrent Download

## Core Records

### TorrentMetadata

Represents parsed .torrent file content. Provided by feature 002 (bencode parser).

```
TorrentMetadata
├── info-hash : bytes          (20-byte SHA-1 of info dict)
├── name : string              (torrent name)
├── piece-length : nat-int    (bytes per piece)
├── pieces : bytes             (concatenated 20-byte SHA-1 hashes)
├── length : nat-int           (total bytes, for single-file)
└── files : [{:path [string]   (for multi-file torrents)
               :length nat-int}]
```

### Download

Main orchestration record. Created when download starts, holds all runtime state.

```
Download
├── id : string                (human-readable, derived from torrent path; uuid before issue #7)
├── torrent : TorrentMetadata  (immutable torrent info)
├── piece-state : PieceState   (from feature 005)
├── peers : #{Peer}            (active connections)
├── state : keyword            (:idle :starting :downloading :paused :completed :failed)
├── output-dir : string        (where files are written)
├── stats : DownloadStats      (runtime statistics)
└── error : ErrorInfo          (present when state = :failed)
```

### Peer

Represents an active peer connection.

```
Peer
├── id : string                (unique: "ip:port")
├── address : string            (peer IP:port)
├── port : nat-int             (peer port)
├── bitfield : #{piece-index}  (pieces peer has)
├── am-choking : boolean       (we are choking this peer)
├── am-interested : boolean    (we are interested in this peer)
├── peer-choking : boolean     (peer is choking us)
├── peer-interested : boolean  (peer is interested in us)
├── downloaded : nat-int       (bytes received)
└── uploaded : nat-int         (bytes sent)
```

### DownloadStats

Runtime statistics for progress reporting.

```
DownloadStats
├── started-at : instant       (when download started)
├── completed-at : instant    (when completed, if applicable)
├── bytes-downloaded : nat-int (total bytes verified)
├── bytes-uploaded : nat-int   (total bytes sent, for seeding)
└── last-update : instant      (for rate calculation)
```

### ErrorInfo

Error details when download fails.

```
ErrorInfo
├── reason : keyword           (:no-peers :tracker-error :all-pieces-failed :disk-error)
├── message : string           (human-readable)
└── failed-piece : nat-int     (if applicable)
```

## Port Protocols

### INetworkPort

Network effect abstraction.

```clojure
(defprotocol INetworkPort
  (connect-peer [this address] "Open TCP connection to peer")
  (send-message [this peer message] "Send peer wire message")
  (receive-message [this peer] "Receive next message from peer")
  (receive-handshake [this peer] "Read the 68-byte peer handshake")
  (close-peer [this peer] "Close connection"))

(defprotocol ITrackerPort
  (announce [this torrent-metadata] "Announce and get peers"))
```

Like `IDiskPort`, these return their envelope directly:
`{:ok peer-data}`, `{:ok :sent}`, `{:ok peer-message}`,
`{:ok peer-handshake}`, `nil` for `close-peer`, and
`{:ok #{peer-address}}` for `announce`, or
`{:error reason :message msg}` on failure. They are blocking: the
receiver is expected to already be on a thread, and `peer-worker`'s
`async/thread` body is where peer I/O belongs.

### IDiskPort

Disk effect abstraction.

```clojure
(defprotocol IDiskPort
  (read-torrent-file [this path] "Parse .torrent file")
  (read-piece [this piece-index] "Read cached piece data")
  (write-piece [this piece-index bytes] "Write verified piece to the piece cache")
  (write-output-piece [this layout output-dir piece-index bytes]
    "Write one verified piece into the torrent file layout under output-dir")
  (initialize-output-layout [this layout output-dir]
    "Create every declared output path at its declared length, including zero-length files")
  (ensure-directory [this path] "Create directory if missing")
  (save-state [this download] "Persist download state")
  (load-state [this id] "Load persisted download state")
  (delete-state [this id] "Delete persisted download state"))
```

`layout` is the compiled output layout for the download
(`domain.torrent/compile-output-layout`: entries with cumulative byte
`:start`s, the `:sizes` map, content `:total`, `:piece-length`),
derived once per download by `run-download` — which fails `:disk-error`
on a compile failure before dialing — and threaded through to every
port call, so the per-piece path pays O(log files) span lookup instead
of re-deriving the layout per piece. Both port methods agree on what a
valid layout is (`ports.disk/consistent-output-layout?`: shaped entries
and sizes, every searched file declared at an equal length, the total
equal to the declared sizes, starts chaining contiguously from zero):
initialization enforces the full invariants once, while piece writes
check the O(1) shape gate plus touched-path membership per piece, so the
hot path stays flat in file count.

#### Result semantics

Every method returns exactly one envelope, by return value — the port is
the effect boundary, so a caller learns the result without naming
core.async. Overlapping calls, and the pool they run on, are the
coordination layer's decision above this seam.

| Envelope | Returned by |
|----------|--------------|
| `{:ok metadata}` | `read-torrent-file` |
| `{:ok bytes}` or `{:ok nil}` | `read-piece` (nil when not cached) |
| `{:ok :written}` | `write-piece`, `write-output-piece` |
| `{:ok :initialized}` | `initialize-output-layout` |
| `{:ok :created}` | `ensure-directory` |
| `{:ok :saved}` | `save-state` |
| `{:ok download}` or `{:ok nil}` | `load-state` (nil when no state exists) |
| `{:ok :deleted}` | `delete-state` |
| `{:error reason :message msg}` | any of the above, on failure |

Error reasons emitted by the reference implementation: `:file-not-found`,
`:invalid-torrent`, `:read-error`, `:write-error`, `:invalid-info`,
`:unsafe-path`, `:unsafe-output-dir`, `:mkdir-error`, `:save-error`,
`:load-error`, `:delete-error`.

Persisted state must survive a round trip: records are stored as plain maps
and byte arrays as `{:cljtoc/bytes hex}` tagged maps, so a resumed download
carries real bytes into handshake and verification
(`ports.disk/encode-state` / `decode-state`).

#### Output-path containment

`info` is torrent-controlled, so the layout compile MUST treat every
declared path as hostile (refusing `..`/empty/separator-bearing
components with an `{:error :invalid-torrent}` envelope from
`domain.torrent/compile-output-layout`), and both output methods MUST
treat the filesystem as hostile. A layout that never compiled is refused
by the port itself as `{:error :invalid-info}`.

- Resolve symlinks and require the canonical file path to stay under the
  canonical `output-dir` — return `{:error :unsafe-path}` before opening.
  Lexical component checks alone do not stop a pre-existing symlink inside
  the target directory from redirecting the write outside it. The prefix
  comparison must not double the separator: a canonical `output-dir` that is
  itself the filesystem root already ends in one.
- Refuse an `output-dir` that is the filesystem root — return
  `{:error :unsafe-output-dir}` before creating or opening anything. This is
  policy rather than containment: declared components are validated either
  way, but a caller passing `/` almost always means an explicit directory,
  and scattering files across the root risks overwriting unrelated system
  paths. Without it the failure is a `:write-error` that depends on whether
  the process happens to be permitted to write there.

`initialize-output-layout` runs once at download start, *before* the
completion check, so a torrent with no pieces still materializes its
declared files. `run-download` compiles the layout before reaching the
port and treats either a compile or an init failure as a `:disk-error`
that fails the download rather than reporting completion.

### ITimePort

Time effect abstraction.

```clojure
(defprotocol ITimePort
  (now [this] "Current wall-clock time")
  (monotonic [this] "Milliseconds since process start")
  (set-timeout [this ms value] "Channel that closes after ms"))
```

## State Transitions

```
       +--------+
       | :idle  |
       +--------+
            | start-download
            v
       +-----------+
       | :starting |
       +-----------+
            | peers connected
            v
    +---------------+
    | :downloading  |<------------------+
    +---------------+                   |
         |    |    |                   |
         |    |    +--- pause ---------+
         |    |    |                   |
         |    |    v                   |
         |    | +-------+    resume    |
         |    +-+ :paused-+------------+
         |      +-------+               |
         |                               |
    complete                        disconnect/all
         |                               |
         v                               v
  +------------+                 +----------+
  | :completed |                 | :failed  |
  +------------+                 +----------+

  :failed --resume--> :downloading: the saved peer set is dropped, the
  tracker is re-announced for fresh peers, pieces the dead run left in
  flight return to :needed, and the stale :error is cleared.
```

## Validation Rules

| Field | Rule |
|-------|------|
| Download.state | Must be valid keyword from state set |
| Download.peers | Each peer must have valid bitfield |
| PieceState | Invariant: needed + in-flight + verified = total-pieces |
| Peer.bitfield | All indices must be < total-pieces |

## Relationships

```
Download 1--1 TorrentMetadata
Download 1--1 PieceState
Download *--* Peer
Download 1--1 DownloadStats
Download 0--1 ErrorInfo
```
