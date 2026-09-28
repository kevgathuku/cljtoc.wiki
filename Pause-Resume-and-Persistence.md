# Pause, Resume and Persistence

← [[Home]]

## Crash-only state

The client never keeps a download alive in memory and hopes. `torrent.pause` saves the record and stops; `torrent.resume` loads it and runs. A kill -9 mid-download loses at most the in-flight blocks — everything verified is in the cache and the state file.

## The encode seam

State persists as EDN at `./torrent-state/<download-id>.edn` through one seam: `encode-state` converts records to maps and byte arrays to self-describing `{:cljtoc/bytes <hex>}` tags; `decode-state` restores real bytes on every load path. The tag (not a field list, not bare hex) is what makes a resumed download carry working bytes into the handshake and piece verification. A resumed record that decodes wrong would verify air — so the seam is covered by round-trip properties over the full save→text→load cycle, asserting decoded values, not shapes.

## What resume actually does

1. **Load** the saved record (falling back to the in-memory one if none exists) and clear its peer set — saved peers are the ones that just died.
2. **Requeue** pieces the dead run left in-flight.
3. **Reconcile** every claimed-verified piece against the cache: present and hash-clean stays verified; missing or corrupt goes back to `:needed`. A fully-cached resume completes without contacting the tracker at all.
4. **Re-announce** with corrected progress and run the swarm for the rest.

Resume and the initial run share the materialize path, so `:completed` always means the same thing: content on disk.

## CLI and orchestration share one transport

All CLI persistence (`pause`, `resume`, `status`, `stop`, `start`) goes through the same `IDiskPort` the download loop uses — one filename scheme, one error story. The thin `cli.state` keeper retains only what has no port equivalent: scanning the state dir by recency for the no-argument commands.
