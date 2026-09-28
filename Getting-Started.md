# Getting Started

← [[Home]]

## Run it

```bash
lein run torrent.parse <path-to-torrent-file>          # inspect a .torrent file
lein run torrent.download <path-to-torrent-file> [output-dir]
lein run torrent.pause
lein run torrent.resume
lein run torrent.status
lein run torrent.stop
```

`torrent.seed` exists as a command name but is not implemented.

## The three directories

| Directory | Default | Holds |
| --------- | ------- | ----- |
| Output | `./downloads` | The assembled files, under `<output-dir>/<torrent-name>/…` |
| State | `./torrent-state` | One `<download-id>.edn` per download (pause/resume record) |
| Piece cache | `./torrent-cache` | Verified piece bytes as `piece-<N>.dat`, shared across downloads |

The output dir can be passed to `torrent.download`; the state and cache dirs are fixed conventions (see [[Pause, Resume and Persistence]] for the id scheme).

## Your first download, end to end

1. `lein run torrent.parse ubuntu.torrent` prints the metainfo: tracker URLs, piece count, file layout, info hash. Nothing touches the network.
2. `lein run torrent.download ubuntu.torrent` announces to the tracker ([[Finding Peers]]), dials peers, and runs the swarm loop ([[How a Download Runs]]). Progress prints to stdout; `Ctrl-C` mid-run is safe — verified pieces are already in the cache and the state file records them.
3. `lein run torrent.status` shows percent, pieces, bytes, rate, peers, state.
4. Files appear under `./downloads/<torrent-name>/` as pieces verify — the output grows during the run, not at the end.

## What a download id is

One human-readable string derived once from the torrent filename (`/dl/ubuntu.torrent` → `ubuntu`). It names the state file and scopes resume. If two different torrents share a filename stem, their ids collide — the second one's state overwrites the first's. Rename the file, not the client.
