# Admin and content tools

| Tool | Type | Purpose |
|---|---|---|
| `AutoRegistrator` | console, also run inside the website | Registers new maps and games into the database (via unitsync), syncs web folders, generates the Steam depot. |
| `Fixer` | console | Grab-bag of one-off maintenance scripts run by hand: fix accounts, clans, forum, PlanetWars data, statistics. |
| `MissionEditor` | WPF app | Single-player mission editor (`CMissionLib` holds the mission model); publishes via the site's `MissionService`. |
| `GalaxyDesigner` | WPF app | Draws PlanetWars galaxy maps (planets and links) into the database. |
| `PlanetWarsReplayCreator` | WPF app | Renders an animated GIF of a PlanetWars season. |
| `DotNetWikiBot` | library | MediaWiki bot framework used for wiki porting jobs in `Fixer`. |

These are Windows-only .NET Framework 4.8 projects and run by maintainers, not by players.
