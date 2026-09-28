> **Generated file — do not edit directly.** Built from `specs/004-peer-wire-protocol/spec.md` + `specs/004-peer-wire-protocol/data-model.md` by `scripts/generate-wiki.py`.

← [[Home]]
# Feature Specification: Peer Wire Protocol

**Feature Branch**: `004-peer-wire-protocol`
**Created**: 2026-02-17
**Status**: Draft
**Parent Architecture**: [[001-clojure-bittorrent-client|Architecture]]
**Depends On**: [[002-bencode-parser|Bencode Parser]], [[003-tracker-protocol|Tracker Protocol]]
**Input**: User description: "BitTorrent peer message protocol implementation"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Parse Peer Handshake (Priority: P1)

A developer provides raw bytes from a peer TCP connection and receives a structured handshake record confirming the peer speaks the BitTorrent protocol and shares the expected torrent.

**Why this priority**: The handshake is the mandatory first message on every peer connection. Without it no other messages can be exchanged. All subsequent user stories depend on a successful handshake.

**Independent Test**: Provide 68-byte handshake bytes (pstrlen + "BitTorrent protocol" + 8 reserved + 20-byte info_hash + 20-byte peer_id); verify the parsed record contains the correct info_hash and peer_id. Delivers the ability to authenticate peer connections independently.

**Acceptance Scenarios**:

1. **Given** a valid 68-byte handshake from a peer, **When** parsed, **Then** returns a record with protocol string, reserved bytes, info_hash, and peer_id
2. **Given** a handshake with a wrong protocol string (not "BitTorrent protocol"), **When** parsed, **Then** returns an error indicating an unsupported protocol
3. **Given** a handshake with a mismatched info_hash, **When** compared to the expected torrent's info_hash, **Then** the mismatch is detectable from the parsed record
4. **Given** bytes shorter than 68 bytes, **When** parsed, **Then** returns an error indicating an incomplete handshake
5. **Given** a handshake with non-zero reserved bytes, **When** parsed, **Then** the reserved bytes are preserved for extension detection

---

### User Story 2 - Parse Peer Messages (Priority: P2)

A developer provides raw bytes received from an established peer connection and receives structured message records (choke, unchoke, interested, not-interested, have, bitfield, request, piece, cancel).

**Why this priority**: Parsing incoming peer messages is necessary to understand peer state and receive piece data. This is the core of the download protocol and enables all reactive behaviour.

**Independent Test**: Provide length-prefixed message bytes for each message type; verify the parsed record contains the correct message type and payload fields. Each message type can be tested individually.

**Acceptance Scenarios**:

1. **Given** a 4-byte keep-alive message (length = 0), **When** parsed, **Then** returns a keep-alive record
2. **Given** a choke message (id = 0), **When** parsed, **Then** returns a choke record
3. **Given** an unchoke message (id = 1), **When** parsed, **Then** returns an unchoke record
4. **Given** an interested message (id = 2), **When** parsed, **Then** returns an interested record
5. **Given** a not-interested message (id = 3), **When** parsed, **Then** returns a not-interested record
6. **Given** a have message (id = 4) with a piece index, **When** parsed, **Then** returns a have record with the correct piece index
7. **Given** a bitfield message (id = 5) with N bytes, **When** parsed, **Then** returns a bitfield record with accessible bit positions
8. **Given** a request message (id = 6) with index, begin, and length, **When** parsed, **Then** returns a request record with all three fields
9. **Given** a piece message (id = 7) with index, begin, and block data, **When** parsed, **Then** returns a piece record with correct index, offset, and data bytes
10. **Given** a cancel message (id = 8) with index, begin, and length, **When** parsed, **Then** returns a cancel record with all three fields
11. **Given** bytes with an unknown message id, **When** parsed, **Then** returns an error indicating an unrecognised message type
12. **Given** bytes where the declared length exceeds the available bytes, **When** parsed, **Then** returns an error indicating an incomplete message

---

### User Story 3 - Build Peer Handshake (Priority: P3)

A developer provides the info_hash and local peer_id and receives a correctly formatted 68-byte handshake byte sequence ready to send to a remote peer.

**Why this priority**: To initiate connections the client must send a handshake first. Building well-formed handshakes is required before any outgoing peer connection can proceed.

**Independent Test**: Provide a 20-byte info_hash and 20-byte peer_id; verify the returned byte array is exactly 68 bytes, begins with 0x13 and the ASCII string "BitTorrent protocol", and contains the info_hash and peer_id at the correct offsets.

**Acceptance Scenarios**:

1. **Given** a valid info_hash and peer_id, **When** building a handshake, **Then** returns exactly 68 bytes with the correct layout
2. **Given** the reserved extension bytes are specified, **When** building a handshake, **Then** the reserved bytes appear at offset 20–27
3. **Given** an info_hash that is not exactly 20 bytes, **When** building a handshake, **Then** returns an input validation error
4. **Given** a peer_id that is not exactly 20 bytes, **When** building a handshake, **Then** returns an input validation error
5. **Given** a valid handshake is built and then parsed, **When** round-tripped, **Then** the parsed fields match the original inputs

---

### User Story 4 - Build Peer Messages (Priority: P4)

A developer provides structured message data (choke, request, cancel, etc.) and receives correctly length-prefixed byte sequences ready to send to a remote peer.

**Why this priority**: Sending messages to peers is required to coordinate piece exchange. This completes the bidirectional message protocol and enables the client to express interest, make requests, and send piece data.

**Independent Test**: For each message type, provide the appropriate fields and verify the returned bytes parse back to the same message. Delivers the full encode side of the peer protocol.

**Acceptance Scenarios**:

1. **Given** no payload fields, **When** building a keep-alive, **Then** returns exactly 4 zero bytes
2. **Given** a message type with no payload (choke/unchoke/interested/not-interested), **When** built, **Then** returns a 5-byte message (4-byte length=1 + 1-byte id)
3. **Given** a piece index for a have message, **When** built, **Then** returns a 9-byte message with the correct index at offset 5
4. **Given** a bitfield byte array, **When** building a bitfield message, **Then** the message length and payload are correct
5. **Given** index, begin, and length for a request or cancel message, **When** built, **Then** returns a 17-byte message with the three fields at the correct offsets
6. **Given** index, begin, and block data for a piece message, **When** built, **Then** returns a correctly framed message with data starting at offset 13
7. **Given** invalid inputs (negative index, block length exceeding 16 KiB limit), **When** building any message, **Then** returns an input validation error

---

### User Story 5 - Peer Connection State Machine (Priority: P5)

A developer applies incoming peer messages as events to a peer connection state record and receives an updated state without side effects.

**Why this priority**: Correctly tracking choked/unchoked and interested/not-interested state is required to know when to send or honour requests. Pure state transitions make the protocol logic testable and independent of I/O.

**Independent Test**: Starting from an initial state (choked, not-interested), apply a sequence of messages and verify the resulting state reflects each transition correctly. No network required.

**Acceptance Scenarios**:

1. **Given** an initial peer state (choked, not-interested), **When** an unchoke message is applied, **Then** the new state has choked = false
2. **Given** an unchoked peer state, **When** a choke message is applied, **Then** the new state has choked = true
3. **Given** a peer state, **When** an interested message is applied, **Then** the new state has peer-interested = true
4. **Given** a peer state, **When** a not-interested message is applied, **Then** the new state has peer-interested = false
5. **Given** a peer state, **When** a have message is applied, **Then** the piece index is marked as available in the peer's bitfield
6. **Given** a peer state with an empty bitfield, **When** a bitfield message is applied, **Then** the peer's available pieces are updated to match the bitfield

---

### Edge Cases

- What happens when a piece message payload is 0 bytes (empty block data)?
- How does the parser handle a bitfield longer than expected for the torrent's piece count?
- What happens when a request specifies a block length larger than 16 KiB?
- How does the state machine handle duplicate have messages for the same piece index?
- What happens when a keep-alive arrives while the connection is choked?
- How is an incomplete message handled when only part of the length prefix has arrived?

---

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST parse all nine BEP 3 peer wire message types: keep-alive, choke, unchoke, interested, not-interested, have, bitfield, request, piece, cancel
- **FR-002**: The system MUST parse the 68-byte BEP 3 handshake and extract protocol string, reserved bytes, info_hash, and peer_id
- **FR-003**: The system MUST build valid 68-byte handshake byte sequences given an info_hash and peer_id
- **FR-004**: The system MUST build length-prefixed byte sequences for all nine message types
- **FR-005**: All parsing functions MUST return `{:ok value}` on success or `{:error keyword, :message string}` on failure — never throw exceptions for expected failures
- **FR-006**: All building functions MUST validate inputs before encoding and return a structured error for invalid data
- **FR-007**: The system MUST represent peer connection state (choked, unchoked, interested, not-interested, available pieces) as an immutable data structure
- **FR-008**: The system MUST provide pure state-transition functions that apply a parsed message event to a peer state and return a new state
- **FR-009**: Parsing and building MUST be inverse operations: parsing a built message returns the original fields for all well-formed inputs
- **FR-010**: Block requests and piece messages MUST be validated so lengths do not exceed the 16 KiB standard block size
- **FR-011**: All public functions MUST have machine-checkable specifications covering argument shapes, return shapes, and key invariants
- **FR-012**: The bitfield representation MUST support querying whether a specific piece index is available
- **FR-013**: Network I/O MUST NOT appear in this feature — byte arrays are the boundary; reading from TCP sockets belongs to the coordination layer

### Key Entities

- **PeerHandshake**: The opening message of a connection. Contains protocol string (fixed "BitTorrent protocol"), 8 reserved bytes (for future extensions), 20-byte info_hash, and 20-byte peer_id.
- **PeerMessage**: A discriminated union of all BEP 3 message types, tagged by message type keyword. Carries payload fields appropriate to the type (e.g., piece index for `have`, block data for `piece`).
- **PeerState**: Immutable record of a peer connection's current state. Tracks: am-choking, am-interested, peer-choking, peer-interested, and the peer's advertised piece availability.
- **BlockRequest**: Identifies a specific data block by piece index, byte offset within the piece, and byte length. Shared structure used in `request`, `piece`, and `cancel` messages.

---

## Assumptions

- **A-001**: The 16 KiB (16,384 bytes) standard block size is the enforced maximum request length; larger blocks are rejected at the protocol layer.
- **A-002**: Extension protocol messages (BEP 10) and fast extension messages (BEP 6) are out of scope. Reserved bytes are parsed and preserved but not acted upon.
- **A-003**: TCP framing (reading exactly N bytes from a stream until a full message is available) is handled by the coordination layer, not this feature. This feature operates on complete byte arrays.
- **A-004**: The peer_id format (Azureus-style or Shadow-style) is not validated; any 20-byte sequence is accepted.
- **A-005**: Bitfield messages with more bits than the torrent has pieces are treated as valid; extra bits are ignored.
- **A-006**: The state machine processes one event per call (event-in → new-state-out). Coordinating both ends of the connection is the coordination layer's responsibility.

## Data Model: Peer Wire Protocol

**Feature**: 004-peer-wire-protocol  
**Date**: 2026-02-17

---

## Entity Overview

```
┌─────────────────────────────────────────────────────────────┐
│  PeerHandshake                                                │
│  - Fixed 68-byte structure                                    │
│  - Protocol identification + torrent verification             │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ uses
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  PeerMessage (discriminated union)                           │
│  ├── KeepAlive                                               │
│  ├── Choke / Unchoke                                         │
│  ├── Interested / NotInterested                              │
│  ├── Have (piece announcement)                               │
│  ├── Bitfield (piece availability)                           │
│  ├── Request / Cancel (block operations)                     │
│  └── Piece (block data transfer)                             │
└─────────────────────────────────────────────────────────────┘
                              │
                              │ affects
                              ▼
┌─────────────────────────────────────────────────────────────┐
│  PeerState                                                   │
│  - Immutable connection state                                │
│  - Transitions via pure functions                            │
└─────────────────────────────────────────────────────────────┘
```

---

## Entity: PeerHandshake

**Purpose**: Opening message exchanged when establishing peer connection

**Binary Format** (68 bytes fixed):
```
Byte 0:        pstrlen (1 byte) = 0x13 = 19
Bytes 1-19:    pstr = "BitTorrent protocol"
Bytes 20-27:   reserved (8 bytes) - extension flags
Bytes 28-47:   info_hash (20 bytes) - torrent identifier
Bytes 48-67:   peer_id (20 bytes) - client identifier
```

**Record Definition**:
```clojure
(defrecord PeerHandshake
  [protocol      ; String - always "BitTorrent protocol"
   reserved      ; byte[8] - extension flags (preserved, not acted upon)
   info-hash     ; byte[20] - SHA-1 hash of torrent info
   peer-id])     ; byte[20] - unique peer identifier
```

**Validation Rules**:
- `protocol` must equal "BitTorrent protocol"
- `info-hash` must be exactly 20 bytes
- `peer-id` must be exactly 20 bytes
- Full handshake must be exactly 68 bytes

**Error Cases**:
- `:incomplete-handshake` - input < 68 bytes
- `:unsupported-protocol` - protocol string mismatch

---

## Entity: PeerMessage (Discriminated Union)

All peer wire messages share a length-prefixed binary format:
```
Bytes 0-3:  length (uint32, big-endian) - includes id byte but not length field itself
Byte 4:     message-id (0-8, or absent for keep-alive)
Bytes 5+:   payload (depends on message type)
```

### Message Types

#### KeepAlive
- **ID**: N/A (length = 0, no id byte)
- **Payload**: None
- **Binary**: `0x00 0x00 0x00 0x00` (4 bytes)
- **Record**: `(defrecord KeepAlive [])`

#### Choke
- **ID**: 0
- **Payload**: None
- **Binary**: `0x00 0x00 0x00 0x01 0x00` (5 bytes)
- **Record**: `(defrecord Choke [])`
- **Purpose**: Peer stops requesting pieces

#### Unchoke
- **ID**: 1
- **Payload**: None
- **Binary**: `0x00 0x00 0x00 0x01 0x01` (5 bytes)
- **Record**: `(defrecord Unchoke [])`
- **Purpose**: Peer allows piece requests

#### Interested
- **ID**: 2
- **Payload**: None
- **Binary**: `0x00 0x00 0x00 0x01 0x02` (5 bytes)
- **Record**: `(defrecord Interested [])`
- **Purpose**: Client wants pieces peer has

#### NotInterested
- **ID**: 3
- **Payload**: None
- **Binary**: `0x00 0x00 0x00 0x01 0x03` (5 bytes)
- **Record**: `(defrecord NotInterested [])`
- **Purpose**: Client no longer wants pieces

#### Have
- **ID**: 4
- **Payload**: piece-index (4 bytes, uint32)
- **Binary**: `0x00 0x00 0x00 0x05 0x04 <4-byte index>` (9 bytes)
- **Record**: `(defrecord Have [piece-index])`
- **Purpose**: Peer announces it has a specific piece
- **Validation**: piece-index ≥ 0

#### Bitfield
- **ID**: 5
- **Payload**: bitfield (N bytes, ceil(piece-count / 8))
- **Binary**: `0x00 0x00 0x00 <len> 0x05 <N bytes>`
- **Record**: `(defrecord Bitfield [bytes])`
- **Purpose**: Initial piece availability announcement
- **Validation**: bytes.length ≥ ceil(total-pieces / 8); shorter bitfields are ignored (unchanged state)
- **Edge Case**: Extra bits beyond piece-count are ignored (A-005)

#### Request
- **ID**: 6
- **Payload**: index (4) + begin (4) + length (4) = 12 bytes
- **Binary**: `0x00 0x00 0x00 0x0D 0x06 <index> <begin> <length>` (17 bytes)
- **Record**: `(defrecord Request [piece-index begin length])`
- **Purpose**: Request a block of data
- **Validation**: 
  - All fields ≥ 0
  - length ≤ 16384 (16 KiB, per A-001)

#### Piece
- **ID**: 7
- **Payload**: index (4) + begin (4) + data (N bytes)
- **Binary**: `0x00 0x00 0x00 <len> 0x07 <index> <begin> <data>`
- **Record**: `(defrecord Piece [piece-index begin data])`
- **Purpose**: Deliver requested block data
- **Validation**: data.length ≤ 16384

#### Cancel
- **ID**: 8
- **Payload**: index (4) + begin (4) + length (4) = 12 bytes
- **Binary**: `0x00 0x00 0x00 0x0D 0x08 <index> <begin> <length>` (17 bytes)
- **Record**: `(defrecord Cancel [piece-index begin length])`
- **Purpose**: Withdraw a pending request
- **Validation**: Same as Request

---

## Entity: PeerState

**Purpose**: Immutable snapshot of peer connection protocol state

**Record Definition**:
```clojure
(defrecord PeerState
  [am-choking        ; boolean - we are choking peer
   am-interested     ; boolean - we want peer's pieces
   peer-choking      ; boolean - peer is choking us
   peer-interested   ; boolean - peer wants our pieces
   bitfield          ; BitSet or nil - pieces peer has (nil = unknown)
   total-pieces])    ; int - for bitfield validation
```

**Initial State**:
```clojure
(initial-peer-state total-pieces)
;; => {:am-choking true
;;     :am-interested false
;;     :peer-choking true
;;     :peer-interested false
;;     :bitfield nil
;;     :total-pieces <provided>}
```

**State Transitions** (pure functions, dispatch on record type via `apply-message`):

| Message Record | State Change |
|----------------|--------------|
| `Choke` | `peer-choking` → true |
| `Unchoke` | `peer-choking` → false |
| `Interested` | `peer-interested` → true |
| `NotInterested` | `peer-interested` → false |
| `Have` | Set bit at `piece-index` in bitfield |
| `Bitfield` | Replace entire bitfield |
| `KeepAlive` | No change |
| `Request` | No change (data plane) |
| `Piece` | No change (data plane) |
| `Cancel` | No change (data plane) |

**Bitfield Operations**:
```clojure
;; Check if peer has piece
(peer-has-piece? peer-state piece-index) ; => boolean

;; Update from Have message
(mark-piece-available peer-state piece-index) ; => new PeerState

;; Update from Bitfield message
(update-bitfield peer-state bitfield-bytes) ; => new PeerState
```

---

## Relationships

```
┌──────────────────────────────────────────────────────────────┐
│ PeerHandshake                                                 │
│  ├─ identifies: info-hash → Torrent                           │
│  └─ identifies: peer-id → Peer identity                       │
└──────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────┐
│ PeerMessage (control plane)                                   │
│  ├─ Choke/Unchoke → affect: PeerState.peer-choking           │
│  ├─ Interested/NotInterested → affect: PeerState.peer-interested│
│  ├─ Have → affect: PeerState.bitfield (single bit)           │
│  ├─ Bitfield → affect: PeerState.bitfield (full set)         │
│  └─ Request/Cancel/Piece → data plane (no state change)      │
└──────────────────────────────────────────────────────────────┘
```

---

## Validation Matrix

| Entity | Field | Type | Constraints | Error Keyword |
|--------|-------|------|-------------|---------------|
| PeerHandshake | protocol | String | = "BitTorrent protocol" | `:unsupported-protocol` |
| PeerHandshake | info-hash | byte[20] | length = 20 | `:invalid-input` |
| PeerHandshake | peer-id | byte[20] | length = 20 | `:invalid-input` |
| Have | piece-index | int | ≥ 0 | `:invalid-input` |
| Bitfield | bytes | byte[] | length ≥ ceil(total-pieces/8); shorter → no-op | (unchanged state) |
| Request/Cancel/Piece | piece-index | int | ≥ 0 | `:invalid-input` |
| Request/Cancel/Piece | begin | int | ≥ 0 | `:invalid-input` |
| Request/Cancel | length | int | ≥ 0, ≤ 16384 | `:invalid-input` |
| Piece | data | byte[] | length ≤ 16384 | `:invalid-input` |
| All messages | length prefix | uint32 | matches actual payload | `:incomplete-message` |

---

## Error Response Format

Per FR-005, all parsing functions return:

**Success**:
```clojure
{:ok record-instance}
```

**Failure**:
```clojure
{:error :keyword
 :message "Human-readable description"}
```

**Error Keywords**:
- `:incomplete-handshake` - handshake < 68 bytes
- `:unsupported-protocol` - wrong protocol string
- `:unknown-message-type` - invalid message ID (not 0-8)
- `:incomplete-message` - length prefix > available bytes
- `:invalid-input` - validation failure (negative numbers, wrong lengths)
