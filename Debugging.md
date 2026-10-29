Before changing code, use the built-in commands to find out **which chunk, dimension and lifecycle step** failed. Chunkis tracing is built around that evidence, not around guessing from a generic "failed to load chunk" message.

## Commands

All commands live under `/chunkis` and need operator permission level 2 (game masters). `remigrate` needs level 4 (owners).

### Tracing

| Command | Use |
|---|---|
| `/chunkis debug on` / `off` | start or stop recording trace events (`on` records the lifecycle level) |
| `/chunkis debug clear` | drop recorded events |
| `/chunkis debug latest <count>` | show the most recent events (count 1–200) |
| `/chunkis debug failures [count]` | list recent failure events (default 20) |
| `/chunkis debug failure <eventId>` | show one failure in full |
| `/chunkis debug export latest <count>` | write recent events to a JSONL file; the command prints its path |
| `/chunkis debug export watched <count>` | export events for watched targets only |

### Suspects

Chunkis flags event patterns that look wrong as **suspects**, each with an id you can inspect.

| Command | Use |
|---|---|
| `/chunkis debug suspects` | list suspects |
| `/chunkis debug suspects clear` | clear the list |
| `/chunkis debug suspect <id>` | inspect one suspect |
| `/chunkis debug suspect timeline <id>` | the events leading to it, in order |
| `/chunkis debug suspect chunk <x> <z>` | suspects for one chunk |

### Watches

Watches record detailed payload observations for specific targets, so you can follow one chunk through a save and reload.

| Command | Use |
|---|---|
| `/chunkis debug watch chunk <x> <z>` | watch a chunk |
| `/chunkis debug watch region <x> <z>` | watch a region |
| `/chunkis debug watch block <x> <y> <z>` | watch a block position |
| `/chunkis debug watch blockentity <x> <y> <z>` | watch a block entity |
| `/chunkis debug watch entity <uuid>` | watch an entity |
| `/chunkis debug watch list` / `pending` / `clear` | manage watches |
| `/chunkis debug watch latest <count>` | recent events for watched targets |

### Inspecting chunks

| Command | Use |
|---|---|
| `/chunkis debug inspect neighbors` | inspect the chunks around you, for problems at chunk borders |
| `/chunkis debug inspect compare [<x> <z>]` | compare the stored CIS entry with the original vanilla chunk (the live `.mca`, or its `.backup` after migration) |
| `/chunkis debug inspect remigrate [<x> <z>]` | **destructive:** rebuild the stored entry from the original vanilla chunk. The current entry is backed up first, and the command refuses to run while the chunk is loaded |

### Storage and stress

| Command | Use |
|---|---|
| `/chunkis storage report [topRegions]` | physical and logical CIS storage use for the current dimension; `topRegions` is 1–32, default 8 |
| `/chunkis durability test <pos1> <pos2> <count> <delayMs>` | teleport a player back and forth to stress chunk unloads and reloads; delay is at least 10 ms |
| `/chunkis durability stop` | stop the running test |

The old names still work as aliases: `/chunkis_storage_report`, `/durability_test` and `/durability_test_stop`.

### Debug levels

Tracing has five levels: `OFF`, `ERRORS_ONLY`, `LIFECYCLE`, `VERBOSE` and `PARANOID`. The commands switch between `OFF` and `LIFECYCLE`. The others are set in code (`ChunkisDebugConfig.setLevel`), for example in a development build. At `PARANOID`, every region write is read back and compared with the bytes just written.

## What to inspect first

### A block or block entity disappeared

1. Watch the affected chunk before reproducing.
2. Check whether the tracker recorded a Chunkis ownership claim.
3. Look at the save trace for a rejected sparse or baseless payload, or a failed write.
4. Look at the next load and restore trace, and at the storage report for the entry.

An invalid block-entity type id is skipped on purpose during restore. It's a persisted-data compatibility problem, not a reason to retry the same payload forever.

### A chunk is wrong after reload

Check the source version, whether the payload has a persisted base or full baseline, and where the load came from: tracker, unload cache, prefetch, the recent-chunk cache or disk. Since version 11, missing block entries are air; generated terrain left after a restore is a restore bug, not an expected merge.

If the chunk came from the recent-chunk cache, run it again with `-Dchunkis.recentChunkCacheMb=0` (see [[Configuration]]). If the problem goes away, the cache handed back blocks that didn't match the stored entry.

### A chunk refuses to save

If a stored entry fails to decode (for example because a mod that added its blocks is missing), Chunkis won't overwrite it for the rest of the session and logs `Refusing to overwrite undecodable CIS chunk`. Fix the cause, such as restoring the missing mod, and restart.

### Entities duplicate or arrive late

Trace `EntityReplayCoordinator` and the full-chunk send path. Entities are materialized server-side, once per restore; clients then get vanilla's normal entity and chunk sync.

### Migration is blocked

Read the migration report and the source and backup paths. Don't delete MCA files by hand to get past a failure: the coordinator keeps verified backups and stops startup precisely to keep the switch to Chunkis safe.

## Useful code locations

- `fabric/.../command/ChunkDebugCommand.java`: the debug command tree.
- `fabric/.../command/ChunkDebugActions.java`: what each debug command does.
- `common/.../debug/trace/ChunkTraceStore.java`: trace storage.
- `common/.../debug/config/ChunkisDebugConfig.java`: the active debug level.
- `fabric/.../debug/trace/PayloadWatchTracer.java`: watched payload observations.
- `fabric/.../command/report/CisPayloadDiagnosticsReader.java`: storage report decoding.
- `fabric/.../world/tracking/ownership/DeltaPersistenceGuard.java`: diagnostics for rejected saves.
