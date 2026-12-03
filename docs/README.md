# Zero-K Infrastructure – overview

Short orientation for the repository. Each part has one page; the long, measured notes
(port status, audits) stay next to the code and are linked from those pages.

## How the parts fit together

```
 players ── ZeroKLobby / ChobbyLauncher ──TCP──┐
                                               ▼
 browser ── Zero-K.info (website, MVC 5) ◄─HTTP+JSON─► ZkLobbyServer (lobby, matchmaking,
                 │                                     │  battles via Spring dedicated)
                 └──────────────► ZkData ◄─────────────┘
                              (EF6, SQL Server)
          Shared/* (PlasmaShared, LobbyClient, PlasmaDownloader, MonoTorrent) used by all of them
```

Today production runs on **.NET Framework 4.8** (website in IIS, which can also host the lobby
server in-process). A **.NET 9** port is being built *beside* it: the `*.Core` projects link the
same source files, so both builds compile one codebase.

## The parts

| Page | Covers |
|---|---|
| [website.md](website.md) | `Zero-K.info`, `PortedViews`, `ZeroKWeb.Core/.Host/.Render`, `presskit` |
| [lobby-server.md](lobby-server.md) | `ZkLobbyServer`, `ZkLobbyServer.Standalone`, the `.Core` ports |
| [data.md](data.md) | `ZkData`, `ZkData.Core`, `db/`, `MigrateDatabase` |
| [shared-libraries.md](shared-libraries.md) | `Shared/*`, `Libs/` |
| [clients.md](clients.md) | `ZeroKLobby`, `ChobbyLauncher`, installers, Steam files |
| [admin-tools.md](admin-tools.md) | `AutoRegistrator`, `Fixer`, `MissionEditor`, `GalaxyDesigner`, and other utilities |
| [testing-and-ci.md](testing-and-ci.md) | `Tests*`, `tools/`, GitHub workflows, containers |

## Two build worlds

| | .NET Framework 4.8 (production) | .NET 9 (port) |
|---|---|---|
| Solution | `Zero-K.sln` (Windows, MSBuild/VS) | individual `*.csproj`, not in the sln |
| Website | `Zero-K.info/asp.net.csproj` | `ZeroKWeb.Core` + `ZeroKWeb.Host` |
| Data | `ZkData` (EF6) | `ZkData.Core` (EF Core) |
| Lobby | `ZkLobbyServer` (+ `.Standalone`, runs under mono in a container) | `ZkLobbyServer.Core` (+ `.Standalone.Core`) |
| Tests | `Tests`, `Tests.Database` | `Tests.Portable` |

Folders such as `LuaAdmin`, `ModelBase`, `ModStats`, `NightWatch`, `SpringAccountReader` and
`PlanetWars.old` were deleted from the repository as dead code. If they show up untracked in a
checkout, they are stale copies (for example restored by a file-sync client): don't commit them.
