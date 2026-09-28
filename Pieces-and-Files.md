# Pieces and Files

← [[Home]]

## Piece state: three sets

A `PieceState` is three persistent sets: `:needed`, `:in-flight`, `:verified`. Pieces move needed → in-flight when requested, back on choke/disconnect/failure, and → verified only after their bytes hash-check. The final piece may be shorter than the nominal piece length; selection and span math both account for it. Everything here is pure — no I/O, no clocks.

## Rarest-first, honestly linear

`select-piece` takes the piece state plus each live peer's availability as plain index sets and picks rarest-first by linear frequency count, lowest index breaking ties. Three deliberate rejections: no `BitSet` in the domain (clone-before-mutate interop in pure code), no maintained frequency table (premature optimisation), no random tie-break (nondeterminism you can't test). Endgame is a pure predicate — few pieces remain, so duplicate in-flight requests beat exclusivity — with the threshold set by the caller, not the mechanism.

## Blocks in, verified pieces out

A piece is fetched as 16 KiB blocks (`Request` per block), buffered per peer, and assembled once the last block lands. Assembly is paired with SHA-1 verification against the torrent's piece hashes *before* anything is marked verified or written anywhere. A corrupt assembly requeues the piece; the peer idles rather than hot-looping requests at a peer that feeds bad bytes.

## One layout derivation

The compiled output layout is derived **once per download** from the info dictionary: every declared entry with its cumulative byte offset, the sizes map, the content total, the piece length. Per-piece lookup is then binary search plus a walk over exactly the overlapped files — `O(log files)`, never `O(files)`. Zero-length files ride in the sizes map (so init creates them) but never in the span search (they overlap nothing).

One guard validates every layout before derivation: exactly one of `:length`/`:files`, natural-integer lengths, contained path components, no duplicate paths, no path-inside-another. Each rule exists because two derivations once disagreed about it and bytes landed in the wrong file.

## How bytes land on disk

`initialize-output-layout` creates every declared file at its declared length first. Each verified piece then writes only the files it overlaps, truncating each to its declared length. Every path is containment-checked (a pre-existing symlink inside the target dir can't redirect the write out), and the whole layout is refused when two declared paths resolve to one file — including hardlink aliases and case-folded spellings of existing files. A filesystem root as output dir is refused outright as ergonomics, separate from containment.

## The piece cache

Verified bytes also land in the piece cache (`piece-<N>.dat` under the cache dir) so a later resume can re-verify from disk instead of re-downloading. The cache is keyed by download, written on verify, read on resume-materialize — never by the hot download path itself.
