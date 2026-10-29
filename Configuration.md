Chunkis works without configuration. These JVM system properties tune it; pass them as `-D<name>=<value>` in the server's or launcher's JVM arguments.

## Storage

| Property | Default | Effect |
|---|---|---|
| `chunkis.recentChunkCacheMb` | `256` | Memory for keeping the blocks of recently unloaded chunks, so reloading them skips decoding. Least recently used chunks are dropped first. `0` disables the cache. |

The cache only ever serves blocks that match the stored entry exactly. Before use, the entry's block part is hashed and compared, and a copy taken from a live chunk is checked against the content it was saved from. Turning the cache off costs reload speed, never correctness, which makes it a useful switch when [[Debugging]] a reload problem.

## Portals

Chunkis restores portals itself and helps players land safely when a portal's destination isn't loaded yet.

| Property | Default | Effect |
|---|---|---|
| `chunkis.portal.fallbackRadius` | `20` | Horizontal radius searched for a place to build an arrival portal |
| `chunkis.portal.fallbackVerticalRange` | `24` | Vertical range around the target height searched for portal sites |
| `chunkis.portal.safeSpotRadius` | `20` | Horizontal radius searched for a safe standing spot when no portal can be placed |
| `chunkis.portal.fallbackCooldownTicks` | `40` | Portal cooldown applied after a fallback teleport |
| `chunkis.portal.maxForcedCandidateChunks` | `16` | Most chunks that may be loaded synchronously to check portal candidates |
| `chunkis.portal.maxForcedSearchChunks` | `0` | Load the whole portal search area up front when it's at most this many chunks; `0` never does |

## Diagnostics

| Property | Default | Effect |
|---|---|---|
| `chunkis.server.hotpath.metrics` | `false` | Records timing metrics for Chunkis's server-thread hot paths |

Trace recording is controlled at runtime with `/chunkis debug on` and `off`; see [[Debugging]].

## Benchmark

The stress benchmark reads its own `chunkis.stress.*` properties, set through Gradle properties. See [[Performance and Benchmarks]].
