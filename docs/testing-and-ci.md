# Tests, tooling and CI

## Test projects

| Project | Runtime | What it covers |
|---|---|---|
| `Tests` | net48 (Windows) | Basic unit tests run before every deploy (`TestCategory=Basic`). |
| `Tests.Database` | net48 under mono (Linux) | Tests against a real database (ratings, lobby API transport, paths). Needs `db/`. |
| `Tests.Portable` | .NET 9 (Linux) | Tests for code the port relies on, linking production sources. See its [README](../Tests.Portable/README.md). |

```sh
docker run --rm -v "$PWD":/src -w /src mcr.microsoft.com/dotnet/sdk:9.0 \
    dotnet test Tests.Portable/Tests.Portable.csproj
```

## tools/

| Kind | Examples |
|---|---|
| Build | `build-website.sh` (compile-check under mono), `build-assets.mjs`, `dotnet.sh` |
| Run | `site-container.sh`, `lobby-container.sh`, `stack.sh`, `run-host.sh`, `render-view.sh` |
| Port progress | `view-port-report.sh`, `rendered-views.sh` |
| Static checks | `check-*.py` / `check-*.js` – security (CSRF, GET-writes, model binding, secrets), routes, views, bundles, native calls |
| Meta | `check-the-checks.sh` – every check must fail when it sees nothing |
| Probes (.NET 9) | `lobby-client-probe`, `battle-result-probe`, `dedicated-probe` – log in, play and report a battle against a running lobby server |

Each script explains its usage in its header comment.

## GitHub workflows (`.github/workflows/`)

| Workflow | When | What |
|---|---|---|
| `test_pullrequest.yml` | PR | Windows build of `Zero-K.sln` + `Tests` |
| `test_portable.yml` | push/PR | .NET 9 tests, view-port report, static checks |
| `test_database.yml` | push/PR | DB from migrations, schema check, fixture, database tests |
| `deploy_test.yml` | push to `master` | build, test, deploy to the test server |
| `deploy_live.yml` | push to `stable` | build, test, deploy to the live server |
