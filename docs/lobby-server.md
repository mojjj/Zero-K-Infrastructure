# Lobby server

## ZkLobbyServer (.NET Framework 4.8 library)

The multiplayer server players connect to: accounts and login, chat channels, battle rooms,
matchmaking, and hosting games on Spring dedicated servers.

| Folder | Contents |
|---|---|
| `ZkLobbyServer.cs` | the server core: connections, users, channels, battles |
| `autohost/` | server-hosted battle rooms and their `!commands`, map picking, polls |
| `MatchMaker/` | queue-based matchmaking, tourney and PlanetWars battles |
| `SpringieInterface/` | game start setup, team balancing, battle results, PlanetWars turns |
| `Api/` | HTTP+JSON API so the website can talk to a lobby server in another process |

The wire protocol and its message types are in `Shared/LobbyClient`.

## Running it

| Project | How it runs |
|---|---|
| (in the website) | `Zero-K.info` can start it inside the IIS worker – what production historically did |
| `ZkLobbyServer.Standalone` | its own process (net48, runs under mono in a container: `tools/lobby-container.sh`) |
| `ZkLobbyServer.Core` | .NET 9 port; links the same source files, no copies |
| `ZkLobbyServer.Standalone.Core` | .NET 9 executable for the port |

The website switches to an external server when the `LobbyApiUrl` MiscVar is set.
`tools/stack.sh` brings up site + lobby server as two containers on one database.

Port status and blockers: [`ZkLobbyServer/PORTABILITY.md`](../ZkLobbyServer/PORTABILITY.md).
