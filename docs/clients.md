# Player clients and distribution

| Part | What it is |
|---|---|
| `ChobbyLauncher` | The current game launcher (`Zero-K.exe`). Downloads the engine and the Lua lobby "Chobby", then starts it; bridges Steam (P2P, overlay), Discord rich presence, text-to-speech and crash reports. |
| `ZeroKLobby` | The older WinForms lobby client (`Zero-Klobby.exe`). Legacy. |
| `Benchmarker` | Library + UI for running engine benchmarks, used by ZeroKLobby. |
| `ZkLobbyInstaller` | NSIS script for the old Windows installer. |
| `ZkLobbyMultiplatformInstaller` | Qt Installer Framework packaging (online/offline, Windows/Linux). |
| `SteamRoot`, `SteamScripts` | Files shipped in the Steam depot and the SteamPipe `.vdf` build scripts. |
| `DiscordScripts` | Discord app build config. |

All clients use `PlasmaDownloader` and `PlasmaShared` (see [shared-libraries.md](shared-libraries.md)).
