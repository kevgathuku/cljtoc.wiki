> **Generated file — do not edit directly.** Built from `specs/003-tracker-protocol/spec.md` + `specs/003-tracker-protocol/data-model.md` by `scripts/generate-wiki.py`.

← [[Home]]
# Feature Specification: Tracker Protocol Communication

**Feature Branch**: `003-tracker-protocol`
**Created**: 2026-02-15
**Status**: Draft
**Parent Architecture**: [[001-clojure-bittorrent-client|Architecture]]
**Input**: User description: "HTTP/UDP tracker communication for peer discovery. Implement tracker announce protocol to get peer lists from trackers. Must support both HTTP and UDP tracker protocols per BEP 3. All protocol logic must be pure functions with network I/O behind ports. Must handle tracker errors gracefully and support periodic re-announces."

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Parse HTTP Tracker Responses (Priority: P1)

A developer provides raw HTTP tracker response bytes and receives a structured list of peers with their IP addresses and ports. This is the foundation for peer discovery.

**Why this priority**: Without the ability to parse tracker responses, the client cannot discover peers to connect to. This is the most critical piece of tracker communication since most trackers use HTTP.

**Independent Test**: Can be fully tested by providing HTTP tracker response bytes (bencode-encoded peer list) and verifying the parsed output contains valid peer information. Delivers immediate peer discovery capability.

**Acceptance Scenarios**:

1. **Given** HTTP tracker response with compact peer list (binary format), **When** parsed, **Then** returns list of peers with IP addresses and ports
2. **Given** HTTP tracker response with dictionary-model peer list, **When** parsed, **Then** returns list of peers with peer IDs, IPs, and ports
3. **Given** HTTP tracker response with 'interval' field, **When** parsed, **Then** interval value is extracted for re-announce scheduling
4. **Given** HTTP tracker response with 'complete' and 'incomplete' counts, **When** parsed, **Then** swarm statistics are extracted
5. **Given** HTTP tracker response with 'tracker id', **When** parsed, **Then** tracker ID is extracted for subsequent announces

---

### User Story 2 - Build HTTP Tracker Announce Requests (Priority: P2)

A developer provides torrent metadata and client state, and receives a properly formatted HTTP tracker announce request URL with all required parameters.

**Why this priority**: Once we can parse responses, we need to build requests to get those responses. This completes the HTTP tracker protocol cycle.

**Independent Test**: Can be tested by providing torrent info hash, peer ID, port, and download statistics, then verifying the generated URL contains all required BitTorrent protocol parameters.

**Acceptance Scenarios**:

1. **Given** torrent info hash, peer ID, and port, **When** building announce request, **Then** URL includes info_hash, peer_id, and port parameters
2. **Given** download statistics (uploaded, downloaded, left), **When** building announce request, **Then** URL includes uploaded, downloaded, and left parameters
3. **Given** event type (started, completed, stopped), **When** building announce request, **Then** URL includes event parameter
4. **Given** tracker URL with existing query parameters, **When** building announce request, **Then** parameters are correctly appended
5. **Given** compact mode preference, **When** building announce request, **Then** URL includes compact=1 parameter

---

### User Story 3 - Parse UDP Tracker Protocol Messages (Priority: P3)

A developer provides raw UDP tracker message bytes and receives structured data (connect responses, announce responses, error messages). This enables UDP tracker support as an alternative to HTTP.

**Why this priority**: UDP trackers are faster and more efficient than HTTP trackers, but HTTP is more common. UDP support adds robustness when HTTP trackers are unavailable.

**Independent Test**: Can be tested by providing UDP tracker message bytes and verifying the parsed output matches the UDP tracker protocol specification.

**Acceptance Scenarios**:

1. **Given** UDP connect response bytes, **When** parsed, **Then** returns connection ID and transaction ID
2. **Given** UDP announce response bytes, **When** parsed, **Then** returns interval, leechers, seeders, and peer list
3. **Given** UDP error response bytes, **When** parsed, **Then** returns error message string
4. **Given** UDP scrape response bytes, **When** parsed, **Then** returns statistics for requested torrents
5. **Given** malformed UDP message bytes, **When** parsed, **Then** returns error indicating parse failure

---

### User Story 4 - Build UDP Tracker Protocol Messages (Priority: P4)

A developer provides connection state and torrent metadata, and receives properly formatted UDP tracker protocol message bytes for connect, announce, and scrape requests.

**Why this priority**: Completes the UDP tracker protocol cycle, enabling full UDP tracker communication.

**Independent Test**: Can be tested by providing torrent metadata and verifying the generated message bytes conform to the UDP tracker protocol specification.

**Acceptance Scenarios**:

1. **Given** transaction ID, **When** building connect request, **Then** returns 16-byte message with protocol ID, action, and transaction ID
2. **Given** connection ID, info hash, and download stats, **When** building announce request, **Then** returns properly formatted announce message
3. **Given** connection ID and info hash list, **When** building scrape request, **Then** returns properly formatted scrape message
4. **Given** announce parameters, **When** building message, **Then** event codes are correctly encoded (0=none, 1=completed, 2=started, 3=stopped)

---

### User Story 5 - Handle Tracker Error Responses (Priority: P5)

When a tracker returns an error response (HTTP failure reason or UDP error), the parser detects and extracts the error message to enable appropriate retry logic.

**Why this priority**: Error handling improves robustness but basic communication must work first.

**Independent Test**: Can be tested by providing various tracker error responses and verifying error messages are correctly extracted.

**Acceptance Scenarios**:

1. **Given** HTTP tracker response with 'failure reason' field, **When** parsed, **Then** returns error with failure reason message
2. **Given** HTTP 4xx/5xx status code, **When** parsed, **Then** returns error indicating HTTP failure
3. **Given** UDP error response, **When** parsed, **Then** returns error with error message string
4. **Given** network timeout (simulated), **When** announce attempt fails, **Then** returns timeout error
5. **Given** malformed tracker response, **When** parsed, **Then** returns parse error with diagnostic information

---

### User Story 6 - Calculate Re-Announce Timing (Priority: P6)

A developer provides tracker interval and current time, and receives the next announce time. This enables periodic tracker communication for peer list updates.

**Why this priority**: Re-announcing is important for maintaining fresh peer lists, but initial announce capability is more critical.

**Independent Test**: Can be tested by providing interval values and verifying the calculated next announce time is correct.

**Acceptance Scenarios**:

1. **Given** tracker interval of 1800 seconds and current time, **When** calculating next announce, **Then** returns time 1800 seconds in future
2. **Given** tracker min_interval field, **When** calculating next announce, **Then** uses min_interval instead of interval if present
3. **Given** no interval in tracker response, **When** calculating next announce, **Then** uses default interval of 1800 seconds
4. **Given** failed announce attempt, **When** calculating retry time, **Then** returns exponential backoff schedule
5. **Given** 'started' event, **When** calculating next announce, **Then** schedules immediate re-announce after connection

---

### Edge Cases

- What happens when tracker response is missing required fields (interval, peers)?
- How does the parser handle IPv6 peers in compact format?
- What happens when info_hash or peer_id contain special characters in URL encoding?
- How are multi-tracker scenarios handled (announce-list with fallbacks)?
- What happens when UDP connection ID expires during announce sequence?
- How does the system handle tracker responses with zero peers?
- What happens when HTTP tracker returns partial/truncated response?
- How are tracker warnings (warning message field) communicated to the caller?
- What happens when tracker response includes both compact and dictionary peer lists?
- How does the parser handle tracker responses larger than expected (thousands of peers)?

## Requirements *(mandatory)*

### Functional Requirements

#### HTTP Tracker Protocol

- **FR-001**: System MUST parse HTTP tracker responses encoded in bencode format
- **FR-002**: System MUST extract peer list from tracker responses in both compact (binary) and dictionary formats
- **FR-003**: System MUST extract interval, min_interval, complete, incomplete, and tracker_id fields when present
- **FR-004**: System MUST build HTTP tracker announce request URLs with required parameters: info_hash, peer_id, port, uploaded, downloaded, left
- **FR-005**: System MUST support optional announce parameters: event (started/completed/stopped/empty), compact, no_peer_id, numwant
- **FR-006**: System MUST URL-encode binary data (info_hash, peer_id) according to BitTorrent specification
- **FR-007**: System MUST parse tracker failure responses and extract failure reason messages

#### UDP Tracker Protocol

- **FR-008**: System MUST build UDP tracker connect request messages according to BEP 15
- **FR-009**: System MUST parse UDP tracker connect response messages and extract connection ID
- **FR-010**: System MUST build UDP tracker announce request messages with connection ID, info_hash, and statistics
- **FR-011**: System MUST parse UDP tracker announce response messages and extract peer list, interval, and swarm statistics
- **FR-012**: System MUST parse UDP tracker error responses and extract error messages
- **FR-013**: System MUST support UDP tracker scrape requests and responses
- **FR-014**: System MUST handle UDP connection ID expiration (connection IDs valid for 1 minute)

#### Peer Information

- **FR-015**: System MUST parse compact peer format (6 bytes per IPv4 peer: 4 bytes IP + 2 bytes port)
- **FR-016**: System MUST parse dictionary peer format with peer_id, ip, and port fields
- **FR-017**: System MUST support IPv6 peers in compact format (18 bytes: 16 bytes IP + 2 bytes port)
- **FR-018**: System MUST validate peer IP addresses and ports are well-formed

#### Timing and Scheduling

- **FR-019**: System MUST calculate next announce time based on tracker-provided interval
- **FR-020**: System MUST use min_interval when provided, otherwise use interval field
- **FR-021**: System MUST use default interval of 1800 seconds when tracker does not provide one
- **FR-022**: System MUST calculate exponential backoff for failed announce attempts

#### Error Handling

- **FR-023**: System MUST handle malformed tracker responses without crashing
- **FR-024**: System MUST distinguish between network errors, protocol errors, and tracker errors
- **FR-025**: System MUST preserve error context (tracker URL, error message, error type) for debugging
- **FR-033**: Spec validation failures MUST be transformed into {:error ...} result maps (not exceptions)
- **FR-034**: Error results from spec failures MUST include spec explain-data for debugging while maintaining consistent error format

#### Architecture Compliance

- **FR-026**: All protocol parsing and message building MUST be pure, deterministic functions
- **FR-027**: All network I/O MUST be isolated behind injectable port interfaces
- **FR-028**: All time-related operations MUST use injectable time port (no direct access to system time)
- **FR-029**: All functions MUST return result maps ({:ok value} or {:error ...}) instead of throwing exceptions
- **FR-030**: All data entities MUST have clojure.spec definitions for validation and generative testing
- **FR-031**: Public API functions MUST validate inputs using clojure.spec at function boundaries
- **FR-032**: Spec instrumentation MUST be opt-in (enabled for development/testing, disabled in production)

### Key Entities

All entities will have corresponding clojure.spec definitions for validation and generative testing:

- **TrackerRequest**: Represents an announce request to be sent to a tracker
  - Request type (connect, announce, scrape)
  - Protocol (HTTP or UDP)
  - Required parameters (info_hash, peer_id, port, statistics)
  - Optional parameters (event, compact mode, peer count)
  - Spec: `::tracker-request` with custom generators for 20-byte binary fields

- **TrackerResponse**: Represents a parsed tracker response
  - Peer list (IP addresses and ports)
  - Swarm statistics (seeders, leechers)
  - Re-announce interval
  - Tracker ID (for HTTP trackers)
  - Connection ID (for UDP trackers)
  - Warnings or error messages
  - Spec: `::tracker-response` with discriminated union for success/failure

- **Peer**: Individual peer information from tracker
  - IP address (IPv4 or IPv6)
  - Port number
  - Peer ID (optional, not in compact format)
  - Spec: `::peer` with custom generators for valid IP addresses and ports

- **AnnounceSchedule**: Timing information for tracker communication
  - Next announce time
  - Interval duration
  - Retry backoff state (for failures)
  - Spec: `::announce-schedule` with constraints on valid timestamps and intervals

- **TrackerError**: Error information from failed tracker communication
  - Error type (network, protocol, tracker failure)
  - Error message
  - Tracker URL
  - Timestamp
  - Spec: `::tracker-error` with enumerated error types

## Assumptions

- Trackers follow BEP 3 (BitTorrent Protocol) and BEP 15 (UDP Tracker Protocol) specifications
- HTTP tracker responses use bencode encoding as specified in BEP 3
- Compact peer format is preferred for efficiency (6 bytes per IPv4 peer)
- UDP trackers use port 80 or announce URL specifies correct UDP port
- Connection IDs for UDP trackers expire after 60 seconds as per BEP 15
- Default announce interval is 30 minutes (1800 seconds) when not specified by tracker
- IPv4 is required; IPv6 support is optional but included for completeness
- Tracker announce-list is processed in order with fallback to next tracker on failure
- Network I/O port provides timeout mechanism for tracker requests
- Time port provides current time for scheduling calculations
- All binary data uses big-endian byte order (network byte order)
- clojure.spec.alpha is available for data validation and generative testing
- Spec instrumentation can be toggled independently (enabled in dev/test, disabled in production)
- Custom spec generators produce realistic protocol-compliant test data

## Data Model: Tracker Protocol

**Feature**: 003-tracker-protocol
**Date**: 2026-02-15

## Overview

This document defines the data structures used in tracker protocol communication. All structures are immutable Clojure maps representing tracker requests, responses, peers, and scheduling information.

## Core Entities

### TrackerRequest

Represents a request to be sent to a tracker (HTTP or UDP).

**Structure**:

```clojure
{:protocol :http | :udp
 :request-type :connect | :announce | :scrape

 ;; Common fields (HTTP and UDP announce)
 :info-hash bytes            ; 20-byte torrent identifier
 :peer-id bytes              ; 20-byte client identifier
 :port integer               ; Listening port (1-65535)
 :uploaded integer           ; Bytes uploaded this session
 :downloaded integer         ; Bytes downloaded this session
 :left integer               ; Bytes remaining to download

 ;; Optional announce fields
 :event :started | :completed | :stopped | nil
 :compact boolean            ; Use compact peer format (default true)
 :num-want integer           ; Number of peers wanted (default 50)
 :no-peer-id boolean         ; Omit peer IDs in response (default false)

 ;; UDP-specific fields
 :connection-id long         ; 64-bit connection ID (UDP only)
 :transaction-id integer     ; Random transaction ID (UDP only)
 :key integer                ; Random key for IP changes (UDP only)

 ;; HTTP-specific fields
 :tracker-id string          ; Tracker ID from previous response (HTTP only)
 :tracker-url string}        ; Tracker announce URL (HTTP only)
```

**Validation Rules**:
- `:info-hash` MUST be exactly 20 bytes
- `:peer-id` MUST be exactly 20 bytes
- `:port` MUST be in range 1-65535
- `:uploaded`, `:downloaded`, `:left` MUST be non-negative
- `:connection-id` required for UDP announce/scrape
- `:tracker-url` required for HTTP requests

**State Transitions**: Immutable (no transitions)

---

### TrackerResponse

Represents a parsed response from a tracker.

**Structure**:

```clojure
{:success boolean            ; true if announce succeeded, false for errors

 ;; Success response fields
 :peers [{:ip string :port integer :peer-id bytes}]
 :interval integer           ; Seconds until next announce
 :min-interval integer       ; Minimum announce interval (optional)
 :complete integer           ; Number of seeders
 :incomplete integer         ; Number of leechers
 :tracker-id string          ; Tracker ID for future requests (HTTP, optional)
 :connection-id long         ; Connection ID for future requests (UDP, optional)
 :warning-message string     ; Warning from tracker (optional)

 ;; Failure response fields
 :failure-reason string      ; Error message from tracker

 ;; Metadata
 :protocol :http | :udp
 :response-type :connect | :announce | :scrape
 :transaction-id integer}    ; Transaction ID (UDP only)
```

**Validation Rules**:
- If `:success` is `true`, `:peers` and `:interval` MUST be present
- If `:success` is `false`, `:failure-reason` MUST be present
- `:interval` MUST be positive integer (seconds)
- `:complete` and `:incomplete` MUST be non-negative
- UDP connection response: `:connection-id` MUST be present

**Relationships**:
- Contains list of `Peer` entities
- Derived from `TrackerRequest` (same transaction ID for UDP)

---

### Peer

Represents a single peer received from tracker.

**Structure**:

```clojure
{:ip string                  ; IPv4 address (e.g., "192.168.1.1")
                             ; or IPv6 address (e.g., "2001:db8::1")
 :port integer               ; Port number (1-65535)
 :peer-id bytes}             ; 20-byte peer identifier (optional, not in compact)
```

**Validation Rules**:
- `:ip` MUST be valid IPv4 or IPv6 address
- `:port` MUST be in range 1-65535
- `:peer-id` is optional (omitted in compact format)

**Relationships**:
- Contained in `TrackerResponse` peers list

---

### AnnounceSchedule

Represents timing information for tracker announces.

**Structure**:

```clojure
{:next-announce-time long    ; Timestamp (ms since epoch) for next announce
 :interval-seconds integer   ; Current interval in seconds
 :retry-attempt integer      ; Number of consecutive failures (0 = no failures)
 :backoff-delay-ms long}     ; Current backoff delay in milliseconds
```

**Validation Rules**:
- `:next-announce-time` MUST be future timestamp or 0 (immediate)
- `:interval-seconds` MUST be positive
- `:retry-attempt` MUST be non-negative
- `:backoff-delay-ms` MUST be non-negative

**State Transitions**:
- **Successful announce**: Reset `:retry-attempt` to 0, update `:next-announce-time`
- **Failed announce**: Increment `:retry-attempt`, calculate exponential `:backoff-delay-ms`

---

### TrackerError

Represents an error that occurred during tracker communication.

**Structure**:

```clojure
{:error-type :network | :protocol | :tracker-failure | :timeout
 :message string             ; Human-readable error message
 :tracker-url string         ; Tracker URL (if applicable)
 :timestamp long             ; When error occurred (ms since epoch)
 :context map}               ; Additional error context (optional)
```

**Error Type Semantics**:
- `:network`: Network-level failure (connection refused, host unreachable)
- `:protocol`: Protocol violation (malformed response, invalid message)
- `:tracker-failure`: Tracker returned failure reason
- `:timeout`: Request timed out waiting for response

**Validation Rules**:
- `:error-type` MUST be one of the defined types
- `:message` MUST be non-empty string
- `:timestamp` MUST be valid timestamp

---

## Protocol-Specific Data

### HTTP Tracker URL Components

HTTP tracker announce URL structure:

```
http://tracker.example.com:6969/announce?info_hash=%12%34...&peer_id=...&port=6881&uploaded=0&downloaded=0&left=1234567890&compact=1&event=started
```

**Query Parameters**:

| Parameter | Type | Required | Encoding |
|-----------|------|----------|----------|
| `info_hash` | 20 bytes | Yes | URL-encoded binary |
| `peer_id` | 20 bytes | Yes | URL-encoded binary |
| `port` | integer | Yes | Decimal string |
| `uploaded` | integer | Yes | Decimal string |
| `downloaded` | integer | Yes | Decimal string |
| `left` | integer | Yes | Decimal string |
| `compact` | 0 or 1 | No | Decimal (default 1) |
| `event` | string | No | "started", "completed", "stopped" |
| `numwant` | integer | No | Decimal (default 50) |
| `no_peer_id` | 0 or 1 | No | Decimal (default 0) |
| `trackerid` | string | No | Tracker ID from previous response |

---

### UDP Tracker Message Formats

#### Connect Request (16 bytes)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       protocol_id (high)                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       protocol_id (low)                       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          action (0)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       transaction_id                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Fields**:
- `protocol_id`: 64-bit magic constant `0x41727101980`
- `action`: 32-bit integer, `0` for connect
- `transaction_id`: 32-bit random integer

---

#### Connect Response (16 bytes)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          action (0)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       transaction_id                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      connection_id (high)                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      connection_id (low)                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Fields**:
- `action`: 32-bit integer, `0` for connect
- `transaction_id`: Must match request
- `connection_id`: 64-bit identifier for subsequent requests (valid 60 seconds)

---

#### Announce Response (20+ bytes)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          action (1)                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       transaction_id                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          interval                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          leechers                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          seeders                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      peers (6 bytes each)                     |
|                             ...                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Fields**:
- `action`: 32-bit integer, `1` for announce
- `transaction_id`: Must match request
- `interval`: 32-bit integer, seconds until next announce
- `leechers`: 32-bit integer, number of incomplete peers
- `seeders`: 32-bit integer, number of complete peers
- `peers`: N * 6 bytes (IPv4) or N * 18 bytes (IPv6)

---

### Compact Peer Formats

#### IPv4 Compact Format (6 bytes per peer)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         IPv4 address                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|              port             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Example**: IP `192.168.1.1:6881` → `[0xC0 0xA8 0x01 0x01 0x1A 0xE1]`

---

#### IPv6 Compact Format (18 bytes per peer)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
|                       IPv6 address (128 bits)                 |
|                                                               |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|              port             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

---

## Entity Relationships

```
TrackerRequest
    ↓
[Network I/O via TrackerNetworkPort]
    ↓
TrackerResponse
    ├── peers: [Peer, Peer, ...]
    └── interval → AnnounceSchedule

On Success:
    TrackerResponse → AnnounceSchedule (schedule next announce)

On Failure:
    TrackerError → AnnounceSchedule (schedule retry with backoff)
```

---

## Validation Functions

All entities should have corresponding validation functions:

```clojure
(defn valid-tracker-request? [request]
  "Returns true if request is well-formed")

(defn valid-tracker-response? [response]
  "Returns true if response is well-formed")

(defn valid-peer? [peer]
  "Returns true if peer has valid IP and port")

(defn valid-announce-schedule? [schedule]
  "Returns true if schedule has valid timestamps and intervals")
```

---

## Immutability Contract

All data structures are immutable Clojure maps. Functions that "update" entities return new instances:

```clojure
;; Updating schedule after successful announce
(defn update-schedule-success [schedule interval-seconds current-time]
  (assoc schedule
         :next-announce-time (+ current-time (* interval-seconds 1000))
         :interval-seconds interval-seconds
         :retry-attempt 0
         :backoff-delay-ms 0))

;; Updating schedule after failed announce
(defn update-schedule-failure [schedule current-time]
  (let [attempt (inc (:retry-attempt schedule))
        backoff (calculate-backoff-delay attempt)]
    (assoc schedule
           :next-announce-time (+ current-time backoff)
           :retry-attempt attempt
           :backoff-delay-ms backoff)))
```

---

## Summary

This data model provides:
- **Clear entity boundaries**: Each entity has a single responsibility
- **Type safety**: Validation functions ensure data integrity
- **Immutability**: All structures are immutable maps
- **Protocol separation**: HTTP and UDP differences captured in fields
- **Pure transformations**: State changes are explicit function calls returning new instances
