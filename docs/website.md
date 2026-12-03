# Website

## Zero-K.info – the live site (ASP.NET MVC 5, .NET Framework 4.8)

The zero-k.info website: forum, wiki, battles/replays, maps, missions, ladders, clans,
PlanetWars, user profiles, admin pages, and the HTTP API the game/lobby uses.

| Folder | Contents |
|---|---|
| `Controllers/` | one controller per site area (`ForumController`, `BattlesController`, `PlanetwarsController`, `AdminController`, …) |
| `Views/` | Razor views |
| `AppCode/` | helpers and services: auth, Steam OpenID, DoS protection, ladder calculation, forum indexing, PlanetWars events, HTML helpers |
| `ForumParser/` | the forum/wiki markup parser |
| `App_Start/`, `Global.asax` | routes, bundles, startup (can also start the lobby server in-process) |
| `Scripts/`, `Styles/`, `img/` | front-end assets |
| `MissionService.svc` | WCF endpoint used by the mission editor |

Project file: `asp.net.csproj` (assembly `ZeroKWeb`). Hosting requirements for IIS:
[`Zero-K.info/HOSTING.md`](../Zero-K.info/HOSTING.md).

## .NET 9 port of the site

| Project | Role |
|---|---|
| `ZeroKWeb.Core` | Compiles the site's controllers and views on ASP.NET Core. `Mvc5Compat/` holds shims that make MVC 5 APIs work on Core; `ViewComponents/` replace MVC 5 child actions. |
| `ZeroKWeb.Host` | Runnable Kestrel host for the ported site (used by the container and checks). |
| `ZeroKWeb.Render` | Renders a real view with a real model and checks the HTML. |
| `PortedViews/` | The few views that need a different source on Core (child actions → view components). See its [README](../PortedViews/README.md). |

The root `Dockerfile` builds this port into a Linux container (`tools/site-container.sh`).
Front-end bundles for it are built by esbuild (`package.json`, `tools/build-assets.mjs`).

## presskit

A standalone PHP press-kit page (presskit()-style), unrelated to the .NET code.
