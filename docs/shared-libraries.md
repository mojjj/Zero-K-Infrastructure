# Shared libraries

Class libraries under `Shared/`, used by the server, website and clients (.NET Framework 4.8).

| Library | Purpose |
|---|---|
| `PlasmaShared` | Common utilities: global constants (`GlobalConst`), Spring paths, unitsync wrapper, auth helpers, CRC, serialization. Used by almost everything. |
| `LobbyClient` | Lobby protocol: message classes, `TasClient` client connection, `DedicatedServer` (launches Spring games). Shared by server and clients so both speak the same protocol. |
| `PlasmaDownloader` | Downloads engines, games (rapid/SDP packages) and maps. |
| `MonoTorrent` | Trimmed BitTorrent library used for map distribution. |

`Libs/` holds checked-in third-party binaries (Discord.Net, Steamworks.NET, ILMerge, …).
