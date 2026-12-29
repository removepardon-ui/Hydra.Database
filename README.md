# Hydra.Database

Standalone C# library for Hydra's entire catalog and database functionality.

## Overview
Hydra.Database is the standalone database and catalog library for the Hydra project —
a local-first game catalog search system designed to integrate directly into Playnite.

It owns all catalog functionality: fetching JSON sources, parsing and validating
records, normalizing titles, grouping game identities, handling duplicates,
storing data in SQLite with FTS5 full-text search, incremental synchronization,
and exposing search APIs. It must not reference Playnite, must not contain WPF UI,
and must not require aria2.

## Key features
- Game catalog models (`Game`, `SourceEntry`, `SourceUri`, `SourceDefinition`)
- JSON source fetching and parsing (concurrent HTTP, retry with backoff)
- Title normalization and duplicate handling
- SQLite storage with migrations and schema versioning
- Full-text search (FTS5) with exact / flexible / fuzzy matching layers
- `IHydraSearchService` search API with pagination, source filtering, ranking
- Incremental, transactional source synchronization
- Unit tests with fixtures from the original Python reference project

## Requirements
- .NET 8 SDK

## Build

```
dotnet build Hydra.Database.sln
```

## Tests

```
dotnet test Hydra.Database.sln
```

## Architecture

Models → Configuration → Sources → Parsing → Normalization → Database → Repositories → Search → Synchronization → Diagnostics → Tests.

See the engineering handoff document for full specifications.

## License

MIT — see LICENSE file.
