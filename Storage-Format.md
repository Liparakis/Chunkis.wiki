CIS is the durable Chunkis format. The runtime writes **CIS version 12** with magic `0x43495334` (`CIS4`). The decoder accepts versions 7 through 12; the `migration` module upgrades older data.

## Dimension paths

Chunkis keeps its files under a dimension-local `chunkis` directory:

| Dimension | Directory |
|---|---|
| `minecraft:overworld` | `<save>/chunkis/` |
| every other dimension | `<save>/dimensions/<namespace>/<path>/chunkis/` |

| Path inside `chunkis/` | Contents |
|---|---|
| `regions/r.<x>.<z>.cis` | chunk entries |
| `unfinished/r.<x>.<z>.cis` | chunks still generating or not yet post-processed, as vanilla serializes them |
| `global_ids.json` | block-state id mapping |
| `portal_chunks.nbt` | portal index |

Cross-dimension portal links live at `<save>/chunkis/portal_links.nbt`. Vanilla paths are resolved separately (Nether MCA uses `DIM-1`, End MCA uses `DIM1`), which matters during MCA import.

## Region file layout

Each region file stores a 32 × 32 chunk region (1024 slots):

```text
0 .. 8191          1024 header entries: (offset:int, length:int)
8192 .. dataEnd    compressed chunk payloads; the allocator reuses gaps
dataEnd .. EOF     optional allocation metadata and footer
```

Payloads are placed byte-exact, not in 4 KiB sectors as in vanilla `.mca` files, so a 1 KiB entry takes 1 KiB. A write never overwrites the live slot: the payload goes to a free gap or the end of the file, and the old slot is released for reuse only after the next flush has made the new header durable. If a process stops after truncating the footer but before writing its replacement, the next open rebuilds allocation state from the header. A region file whose free space is at least 1 MiB and half its size is compacted when it closes.

## Chunk payloads

`CisStorage.prepareSave(...)` encodes the delta; `writePrepared(...)` clears the entry for an empty delta, or compresses the bytes with Zstd (level 3) and writes them. When a save's blocks are unchanged since the last write, the stored block part is copied instead of encoded again, after verifying its hash.

`global_ids.json` is part of the format contract: payload state ids need its persisted mapping to decode.

## v12 payload

A payload holds a header, a global palette, a section bit stream, the dense block streams, block entities, entities and chunk metadata (structures, heightmaps, biomes, light, pending ticks).

- **Sparse sections** list changed positions.
- **Dense sections** store block indices of up to 8 bits as bytes, outside the bit stream. Predictable dense sections are **context-coded**: each block is predicted from its neighbors and only the misses cost bits. Each coded section has its own stream, so sections decode in parallel; chunks with only a few are decoded inline.
- An omitted block position means air during restore.

Changing how stored bytes are interpreted is a format change: it needs a new CIS version, a `CisVersionMap` edge, migration coverage and documentation.

## Corruption and maintenance

- An entry that fails to decode is never overwritten this session; saves to that chunk are refused until the cause (for example a missing mod) is fixed.
- Migration uses `loadWithoutClearing(...)` so a bad source payload is kept for diagnosis.
- Compaction rewrites live entries and validates the replacement before swapping it in.
- At paranoid debug level, writes are read back and compared with the bytes just written.
