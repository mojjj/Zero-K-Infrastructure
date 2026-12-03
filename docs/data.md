# Data layer and database

## ZkData (EF6, .NET Framework 4.8)

The shared data model used by the website, lobby server and tools.

| Part | Contents |
|---|---|
| `ZkDataContext.cs` | the EF6 `DbContext` |
| `Ef/` | entity classes (accounts, battles, maps/resources, forum, clans, PlanetWars, …) |
| `Migrations/` | EF6 code-first migrations – the source of truth for the schema |
| `Enums/`, `MissionService/` | enums and the mission service contract |
| `Secrets.cs`, `SteamWebApi.cs`, … | config and helpers |

## ZkData.Core (EF Core, .NET 9)

The port of the data layer. It links the same entity files from `ZkData` and adds EF Core
mapping (`Ef6Compat/` shims, relationship and column-facet configuration). It is also a
console program that verifies reads, writes, schema and rating results against the EF6 model.
Details: [`ZkData/EFCORE-MIGRATION.md`](../ZkData/EFCORE-MIGRATION.md).

## db/ – local database

A SQL Server container for development and CI.

```sh
docker compose -f db/docker-compose.yml up -d
./db/dbsetup.sh latest      # create schema via migrations (DbSetup project)
./db/load-fixture.sh        # load the committed test data
```

- `schema/schema.txt` – the schema the migrations produce (checked by `dump-schema.py --check`)
- `fixture/` – committed test data; `require-db.sh` diagnoses connection problems

Full guide: [`db/README.md`](../db/README.md).

## MigrateDatabase

Tiny console tool: opens `ZkDataContext(migrateToLatest: true)`, which applies any pending
EF6 migrations to the configured database.
