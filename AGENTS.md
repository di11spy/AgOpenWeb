# AGENTS.md

Rules for any coding agent or contributor working in this repository. The guidance-host architecture (services, web client, build of the existing app) is in [CLAUDE.md](CLAUDE.md). Contributor style is in [CONTRIBUTING.md](CONTRIBUTING.md). The farm platform’s status is in [Docs/ROADMAP.md](Docs/ROADMAP.md). Where this file and CLAUDE.md disagree about the farm office, this file and the roadmap win.

## Before you write code

Read [Docs/ROADMAP.md](Docs/ROADMAP.md) and [Docs/FARM_OFFICE.md](Docs/FARM_OFFICE.md).

If the idea is already an area in the roadmap, extend the code and the extension points named there. Do not start a second importer, a second farm book, a second map, or a second role model. Dylan’s chats are not visible to anyone else’s assistant. The roadmap is how you find work he already started.

Before branching, look at open pull requests and branches so you do not duplicate in-flight work. The farm office currently lives on `cursor/farm-office-breadth-2bdd` ([pull request #1](https://github.com/di11spy/AgOpenWeb/pull/1)), owned by Dylan (GitHub `di11spy`).

## Workflow

- One branch per change. Open a pull request for review.
- Never commit or push directly to `develop` or `main`.
- In the same pull request as any farm-platform feature change, update [Docs/ROADMAP.md](Docs/ROADMAP.md): status, file locations, the owner row, and the changelog.
- Keep [Docs/FARM_OFFICE.md](Docs/FARM_OFFICE.md) in step when a file format or a safety rule changes.

## Safety

Farm-office and telemetry code must not call `AutoSteerService` or `IAutoSteerService`, and must not send PGN 254, 239, 229, or 241. `MachineRolePolicy.RefuseInbound` already rejects those PGNs and command kinds. Leave `MayCommandSteer`, `MayCommandRate`, `MayCommandSections`, and the four `MaySendPgn*` flags false.

Keep the 100 Hz guidance loop untouched. New parsing and drawing stay off that loop. The farm office reads published state when a browser asks for `GET /farm/api/snapshot`, or accepts a posted observation on `POST /farm/api/act`.

Anything that steers, shifts GPS into another display, or moves a machine needs a separate human approval and a test on real hardware. A simulation screen is not that approval. Even-fill and passive implement guidance are planning screens only. See the roadmap.

Never move a field origin after it is written. Coverage tiles are plane metres from that origin. Unknown GeoJSON roles in `field.geojson` must be preserved. `GeoJsonFieldService` already keeps roles it does not own. Do not route farm import through `FieldService.LoadField`. That path imports AgOpenGPS files and deletes them. `FarmGeometryImporter` refuses a folder that already contains `Field.txt` or `Boundary.txt`.

## Data

Label fixtures in the data and in the UI. Do not present sample rows, sample bids, sample cameras, or a scripted machine path as a live integration with Case IH, Trimble, John Deere, or Precision Planting. ISOXML support is not brand support.

Store quantities in SI with an explicit unit: kilograms, metres, and moisture as a kg/kg mass fraction. A display conversion (tonnes, acres) is labeled as a conversion. Do not add bushels until the roadmap’s grain section says the unit work has started.

## Build, run, test

```bash
dotnet run --project Platforms/AgOpenWeb.Desktop/AgOpenWeb.Desktop.csproj -- --headless
```

The guidance UI is `http://<host>:5174/`. The farm office is `http://<host>:5174/farm/`.

On Windows, a restore of the full solution fails when the iOS and Android workloads are not installed. Restore and build the Desktop project directly, as in the command above.

Only one AgOpenWeb instance per computer. A second start prints that it is already running and exits with code 1 (`Platforms/AgOpenWeb.Desktop/Program.cs`, `SingleInstance`).

Farm-office tests:

```bash
dotnet test Tests/AgOpenWeb.Services.Tests/AgOpenWeb.Services.Tests.csproj --filter FullyQualifiedName~AgOpenWeb.Services.Tests.Farm
```

Hot-path budgets, which must stay valid after a farm-office change:

```bash
dotnet test Tests/AgOpenWeb.Services.Tests/AgOpenWeb.Services.Tests.csproj -c Release --filter TestCategory=HotPath
```
