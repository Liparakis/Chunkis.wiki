## Runtime Commands

- `/chunkis debug ...`
- `/chunkis_storage_report`
- `/durability_test`

## Useful Areas to Inspect

- Chunk ownership and save decisions
- CIS region contents and allocation metadata
- Migration results and source-file retirement
- Durability behavior during asynchronous saves
- Client synchronization events

## Related Classes

- `fabric/src/main/java/io/liparakis/chunkis/command/ChunkDebugCommand.java`
- `fabric/src/main/java/io/liparakis/chunkis/command/StorageReportCommand.java`
- `fabric/src/main/java/io/liparakis/chunkis/command/DurabilityTestCommand.java`
