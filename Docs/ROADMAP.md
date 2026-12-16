# Farm platform roadmap

This is the source of truth for the farm-management work on AgOpenWeb. Another person, and their coding agent, cannot see Dylan’s chats. If an idea is listed here, extend the code named here. Do not start a parallel version.

Read [FARM_OFFICE.md](FARM_OFFICE.md) for file formats and the safety rules, and [AGENTS.md](../AGENTS.md) before changing code. Update this file in the same pull request as any feature change: status, file locations, owner, and the changelog.

The sample farm is North Ridge. Its numbers are fixtures. The formulas under them are real where this file says so. Nothing here decodes a Case IH, Trimble, John Deere, or Precision Planting binary. ISOXML support is not brand support.

## Status words

| Status | Means |
| --- | --- |
| Working with real logic | The code computes the result. Inputs may still be fixtures. |
| Fixture or simulation only | A screen or a record exists so it can be critiqued. It is not a live integration. |
| Planned, not started | Named here so the next person builds it in this place. No code yet. |
| Needs hardware or field validation | Do not treat the screen as done. A later change needs a separate approval and a test on real equipment. |

## Ownership

Dylan (GitHub [di11spy](https://github.com/di11spy)) owns the farm-office work that is already in the tree. It is open as [pull request #1](https://github.com/di11spy/AgOpenWeb/pull/1) on branch `cursor/farm-office-breadth-2bdd`.

When you take an area, add a row in the same pull request. If a row already names an owner and a branch, continue that work. Do not open a second implementation.

| Area | Owner | GitHub | Active branch | Pull request |
| --- | --- | --- | --- | --- |
| Farm office (every area below that has code) | Dylan | di11spy | `cursor/farm-office-breadth-2bdd` | #1, open |
| (area you are taking, copied from a heading below) | | | | |

## Changelog

- 2026-12-16 — Roadmap and agent rules added on the farm-office branch so later work extends this framework. Docs only.
- 2026-11-09 — First farm-office breadth pass: book, office page, non-destructive import, role policy, grain and inventory math. Commit `cc4affba` on `cursor/farm-office-breadth-2bdd`.

## Shared field record and geometry import

**Goal.** One boundary, one origin, one crop year, so later layers line up on the same field.

**Status.** Working with real logic for import and for the crop-year write. The three starter fields are fixtures.

**Where.**

- Book: `FieldPlot` in `Shared/AgOpenWeb.Models/Farm/FarmBook.cs` (`Id`, `Name`, `CropYear`, `Crop`, `OriginLonLat`, `Boundary`, `Hectares`, `GuidanceFolder`, `ProvenanceFile`).
- Sample fields `north-80`, `south-40`, `home-quarter`: `FarmFixture.Create` in `Shared/AgOpenWeb.Services/Farm/FarmFixture.cs`.
- Office screen `fields` (“Fields”) in `Shared/AgOpenWeb.RemoteServer/wwwroot/farm/farm.js`.
- Crop year save: `POST /farm/api/act` with `op` `set-crop`, handled by `FarmOffice.SetCrop`. On an imported folder it rewrites `farm-record.json` next to `field.geojson`.
- Import: `FarmGeometryImporter` in `Shared/AgOpenWeb.Services/Farm/FarmGeometryImporter.cs`. ISOXML goes through `IsoXmlParserHelpers` (`Shared/AgOpenWeb.Services/IsoXml/IsoXmlParserHelpers.cs`). KML/KMZ goes through `KmlGeometryReader` (`Shared/AgOpenWeb.Services/Kml/KmlGeometryReader.cs`), the same coordinate rules the guidance importer uses (`MainViewModel.ParseKmlFile` calls it).
- Office screen `import` (“Import”). Actions `import-sample` and `import-upload`.
- Routes registered in `RemoteServerHost.MapFarmOffice`: `GET /farm`, `GET /farm/`, `GET /farm/api/snapshot`, `POST /farm/api/act`.

**Extension points.** `FarmGeometryImporter.ImportIsoXml` and `ImportKml`. Provenance file `import-provenance.json` (name, byte length, SHA-256, UTC, `ImporterVersion` `26.7.2-farm-office`, free-text `sourceLabel`, list of what was imported). `farm-record.json` is the season record. `LooksLikeAgOpenGpsFolder` is the guard.

**Fixture vs real.** The importer writes a real `field.geojson` and checks the source hash before and after. The starter boundaries are fixtures. Tests in `Tests/AgOpenWeb.Services.Tests/Farm/FarmOfficeTests.cs` cover an unchanged source hash, a refused AgOpenGPS folder, and a round trip of this app’s own ISOXML export within `LocalPlaneRoundTripToleranceMeters` (0.05 m on the original `LocalPlane`).

**Do not.** Call `FieldService.LoadField`. That method imports AgOpenGPS files it finds and deletes them. The importer refuses a directory that already contains `Field.txt` or `Boundary.txt`. Never move `OriginLonLat` or the origin inside `field.geojson` after the folder exists. Unknown GeoJSON roles stay in the file. `GeoJsonFieldService` only replaces the roles it owns.

**Next.** Attach yield, soil, and the other layers to an imported folder as sidecars, still keyed by this boundary and crop year, instead of only inside `farm.json`.

**Open questions.** None on the file format. OEM display files are not a source. Copy a TASKDATA or KML out of an AgOpenGPS folder before import.

## Agronomic layers

Layers for one `FieldPlot` are drawn on the farm-office screens and on the fleet map. They are not written into `field.geojson` or `job.json`.

### Yield maps

**Goal.** See a yield layer on the field and total it in kilograms.

**Status.** Fixture or simulation only for the cells. The sum used by the grain ledger is real logic (`GrainLedger.YieldTotals`).

**Where.** `YieldCell` on `FieldPlot`. Screen `yield` (“Yield”). Map layer `yield`. Built in `FarmFixture.StampLayers`.

**Extension point.** Add cells to `FieldPlot.Yield` (wet kg, area m², moisture kg/kg, source string). Keep the source string honest (`sample-fixture` today).

**Fixture vs real.** Cells are a generated grid. There is no monitor file decoder.

**Next.** A labeled file import (CSV or GeoJSON sidecar) that fills `YieldCell` and still runs through `YieldTotals`.

**Open questions.** Which monitor export Dylan will actually drop in a folder. Do not invent a Pro 600 or Pro 700 yield binary.

### Soil tests and management zones

**Goal.** Point samples and polygon zones on the same boundary.

**Status.** Fixture or simulation only.

**Where.** `SoilPoint`, `ZonePoly`. Screen `soil` (“Soil and zones”). Map layers `soil` and `zones`. Values use `SiValue` (`Value`, `Unit`, `What`): pH as `1`, phosphorus and potassium as `mg/kg`, organic matter as `kg/kg`.

**Extension point.** Append to `FieldPlot.Soil` and `FieldPlot.Zones`.

**Next.** A lab-file import into those two lists, still with `SiValue` units.

**Open questions.** Which lab’s file the farm will use. No sensor is connected.

### Planting and application records

**Goal.** As-planted and as-applied history with a rate and a unit.

**Status.** Fixture or simulation only. No rate is sent to a machine.

**Where.** `FieldOp` (`Kind` `as-planted` or `as-applied`, `Rate` as `SiValue`). Screen `operations` (“Planting and application”).

**Extension point.** `FieldOp` for a whole-field record. Row detail for the planter is the Precision Planting section below, not a second table.

**Next.** Accept an exported as-applied file into `FieldOp` once a real file format is in hand.

**Open questions.** The implement and the display that produced the record. Do not add a rate-command path.

### Scouting flags

**Goal.** Geotagged notes a person can walk to.

**Status.** Fixture or simulation only. Captions, no image files.

**Where.** `ScoutMark` (`Flag`: `stand-gap`, `weeds`, `water`, `scout-needed`). Screen `scouting`. Map layer `scout`.

**Next.** Store an image file next to the book and point `ScoutMark` at it. Keep the flag vocabulary.

**Open questions.** Drone and camera models are not chosen. See the drone section.

### Field rainfall

**Goal.** Storm, day, and season totals, with the gauge and the radar estimate kept apart.

**Status.** Fixture or simulation only. The screen does not average the two sources into one number.

**Where.** `RainBook`, `RainEvent`, `RainDay` (`GaugeM` and `RadarM` in metres, season fields `SeasonGaugeM` and `SeasonRadarM`). Screen `rainfall`.

**Extension point.** Add events on `FieldPlot.Rain`. Do not collapse gauge and radar into one property.

**Next.** A gauge reading the operator types, still tagged as gauge, separate from any radar estimate.

**Open questions.** Which gauge and which radar product. Neither is connected.

### Weather and soil work windows

**Goal.** Hours that pass or fail spray, planting, and tillage limits, with the reason.

**Status.** Working with real logic on a fixture hourly series.

**Where.** `WeatherBook`, `WeatherHour` (wind m/s, rain probability, air and soil temperature in kelvin, soil water as a fraction). `FarmAnalysis.Windows`. Screen `weather` (“Work windows”). The series source string is `sample-fixture hourly series — not a forecast feed`.

**Limits in `FarmAnalysis.Windows`.** Spray: wind ≤ 4.5 m/s, rain probability ≤ 0.20, air 278–303 K, soil water < 0.42. Plant: soil ≥ 283.15 K, rain probability ≤ 0.40, soil water < 0.45. Tillage: soil water < 0.38, rain probability ≤ 0.30.

**Next.** Replace `WeatherHour` rows with a feed the operator trusts, and keep these limits in `FarmAnalysis` so the screen stays testable.

**Open questions.** Which forecast the farm will use. Do not subscribe from this code.

## Fleet and machine responsibility

**Goal.** Every machine has a named display, a role, and an explicit list of what that role may read, forward, or command, so a logger cannot become a controller by flipping a checkbox.

**Status.** Working with real logic for the permission flags and the refusal of command PGNs. Machine identities and motion are fixtures. Full guidance on a real tractor is still the existing AgOpen host, and this module does not arm it.

**Strategy.** Work alongside some displays. Replacing one is a later decision, per machine, and is not implied by a role flag.

**Sample machines** in `FarmFixture.Machines`. Software on all of them is unnamed. There is no decoder.

| Id | What it represents | Role string | Link in the fixture |
| --- | --- | --- | --- |
| `combine-pro600` | Case IH combine, Pro 600 display | `read-only-logger` | online |
| `fm750-west` | Trimble FM-750 | `implement-guidance` | online |
| `fm750-east` | Trimble FM-750 | `read-only-logger` | link online, clock held, starts stale |
| `fmx` | Trimble FmX | `full-guidance` | offline |
| `pro700` | Case IH Pro 700 | `read-only-logger` | online |
| `jd-unnamed` | John Deere tractor, display unnamed | `read-only-logger` | online |
| `planter` | Precision Planting, monitor unnamed | `read-only-logger` | offline |

**Where.**

- `MachineNode`, `MachineRoles` in `FarmBook.cs`. Role strings: `read-only-logger`, `implement-guidance`, `full-guidance`.
- `MachineRolePolicy` and `MachineRolePolicy.Permissions` in `Shared/AgOpenWeb.Services/Farm/MachineRolePolicy.cs`.
- Screen `machines` (“Machines and roles”).
- Live log: screen `telemetry` (“Live and replay”). `FarmOffice.LiveFix` is filled from `RemoteServerHost.MapFarmOffice` (published `VehicleState` latitude, longitude, heading, speed, `IAutoSteerService.SensorPercent` for PGN 250, `LastSteerData.ActualSteerAngle` for PGN 253 when `LastSteerDataUtc` is set, and `VehicleState.Roll` for the PGN 211 path). The cab summary posts the same kind of observation while the Farm summary panel is open (`renderFarmPeek` in `wwwroot/js/app-menu.js`).

**Flags.** `MayReadGps`, `MayReadPgn250`, `MayReadPgn253`, `MayReadPgn211`, `MayForwardLogs` are true for every role. `MayRecordGuidanceLines` is true only for implement guidance. `MayVisualizeGuidance` is true for implement guidance and full guidance. `MayCommandSteer`, `MayCommandRate`, `MayCommandSections`, `MaySendPgn254`, `MaySendPgn239`, `MaySendPgn229`, and `MaySendPgn241` are false for every role. `MachineRolePolicy.For` builds that set. `RefuseInbound` rejects PGN 254, 239, 229, and 241, and rejects kinds `steer-command`, `rate-command`, `section-command`, `gps-offset`, `cart-command`, and `vt-keypress`.

**Next.** A second AgOpenWeb process that posts `ingest-observation` for its own machine id. Do not add a command flag to do it.

**Open questions.** Which displays Dylan will keep and which he will eventually replace. John Deere software and the Precision Planting monitor and modules are still unnamed. Do not invent firmware or an unlock.

## Precision Planting data capture

**Goal.** Show per-row planting records, and a place a later decoder can plug in, without claiming a decoder now.

**Status.** Fixture or simulation only. The JSON reader is real and rejects a partial row.

**Where.** `PlantingRow` and `PrecisionPlantingIntake` in `FarmBook.cs`. `PrecisionPlantingRows.TryRead` in `Shared/AgOpenWeb.Services/Farm/PrecisionPlantingRows.cs`. Required JSON fields: `row`, `spacingM` (metres), `downforceN` (newtons), `singulation` (fraction 0 to 1). Screen `operations` draws `snap.precisionPlanting.rows`. The fixture has 16 rows from `FarmFixture.Rows`. The planter machine id is `planter`.

**Extension point.** `PrecisionPlantingRows.TryRead`. A new file format should become rows through this method, then land on `FarmBook.PrecisionPlantingRows`.

**Fixture vs real.** `TryRead` checks the shape. The 16 rows are a fixture. The note on the book says the monitor and the modules are unnamed and that this is not a proprietary decoder.

**Next.** When a real export exists, document its columns and map them through `TryRead`. Until then, leave the note in place.

**Open questions.** Monitor name, module names, and whether a published export exists. Interfaces are unverified.

## Local farm server

**Goal.** Each machine uploads records to a local server, keeps working offline, and shows stale or offline when the link is old.

**Status.** Working with real logic for one process: queue, link, and the stale/offline rule. It is not yet two machines talking over the LAN.

**Where.** `MachineNode.Link` (`online` or `offline`), `PendingRecords`, `LastSeenUtc`, `LastSyncUtc`, `HoldClock`. `FarmOffice.LinkState`: `offline` if the link is offline or the last sample is older than 5 minutes, `stale` if the link is online and the sample is older than 45 seconds, otherwise `online`. Screen `sync` (“Farm server”). Actions `set-link`, `queue-record`, `sync`. Book file: `Farm/farm.json` under the AgOpenWeb data root (`FarmStore.Open`, `AppDataRoot.Documents`).

**Extension point.** `queue-record` increments `PendingRecords` even when offline. `sync` clears the queue only when `LinkState` is not `offline`. A future peer should POST those same actions, or a batch the server applies with the same rule.

**Fixture vs real.** The east FM-750 starts stale (`HoldClock`, last seen two minutes behind). The FmX and the planter start offline. The queue is an integer, not a file of records yet.

**Next.** Persist the queued records, not only the count, and accept them from a second host.

**Open questions.** Which box on the farm is the server. The office currently treats the process you opened as the server.

## Dashboard

**Goal.** Every machine on a top-down GPS map, a camera per machine, a click into that machine, and the same summary in the cab and on a phone.

**Status.** Fixture or simulation only for cameras and for scripted motion. The map, the click-through, the summary counts, and the phone layout are working UI on that data. This host is added to the map when its published fix is not near 0,0.

**Where.**

- Screen `map` (“Fleet map”), layers in the `LAYERS` list in `farm.js` (fields, yield, zones, soil, places, rocks, scout, nitrogen, strips, machines, trucks, destinations, haul line).
- Screen `overview` (“Summary”) for the cross-machine cards (`summary` on `GET /farm/api/snapshot`).
- Screen `machines` after a map click (`ui.machineId`).
- Camera: `MachineNode.Camera` is `placeholder`. `drawCamera` in `farm.js` draws a labeled frame. `CameraNote` says no camera is connected.
- Phone: `wwwroot/farm/farm.css` switches at 860 px to the bottom bar (Office, Map, Grain, Talk, More). Screen `more` lists every screen.
- Cab: File menu buttons `fm-farmpeek` (“Farm summary”) and `fm-farmoffice` (“Open farm office”) in `wwwroot/index.html`, wired in `wwwroot/js/app-menu.js`. The summary panel id is `farmpeek`. iOS and Android hosts already load this web UI. There is no separate phone codebase.

**Extension point.** Map layers are the `LAYERS` ids. A new layer should be data on `FieldPlot` or `FarmBook`, a toggle in `LAYERS`, and a branch in `drawMap`.

**Next.** A real camera URL per machine, still labeled until a frame arrives, and the same snapshot on a second browser.

**Open questions.** Which machines will have cameras. None are connected.

## Logistics

### Trucks

**Goal.** See who is coming, who is leaving, and who is en route, and estimate turnaround.

**Status.** Fixture or simulation only for positions. The assistant’s turnaround minute-count is real arithmetic on those fixtures.

**Where.** `TruckLeg` (`State` `coming`, `going`, or `enroute`). Screen `trucks`. Fixture ids `truck-coming`, `truck-going`, `truck-enroute`. `FarmOffice.Advance` moves `Progress`. The assistant card “Truck turnaround” uses a 12 km stand-in leg and `TruckLeg.SpeedMps`.

**Next.** Replace the stand-in leg with the haul metres from `FarmAnalysis.Hauls` for the destination that truck is actually going to.

**Open questions.** Who dispatches the trucks. The screen does not send anyone.

### Destinations and the elevator directory

**Goal.** Pins for elevators and other haul destinations, with hours, crops, bids, drying, distance, time, and net after haul and fees.

**Status.** Working with real logic for straight-line distance, time, drying, and net. Bids and hours are fixtures. The line is not a road route.

**Where.** `Destination`. Screen `elevators` (“Destinations”). Map layer `destinations` and `route`. `FarmAnalysis.Hauls` and `FarmAnalysis.Metres` (the `Wgs84.DistanceInMeters` path). `FarmAnalysis.RoadSpeedMps` is 15. Fixture ids `county`, `river`, `coop`. Net is bid minus drying minus haul. Drying uses moisture points above 0.155 kg/kg times `DryingUsdPerMoisturePoint`. Haul is `HaulUsdPerMetre * metres * 2 / loadKg` with load defaulting to 25000 kg.

**Next.** An operator-edited destination that is not in the fixture, stored on the book with `BidSource` still required.

**Open questions.** Live bids are not wired. Do not scrape an elevator.

## Grain

**Goal.** Three ledgers that are never forced equal: the combine yield map after moisture shrink and calibration, the grain-cart scale, and bin inventory against capacity. Marketable grain is what is in the bins minus grain still on a contract. Harvest order follows moisture, dryer throughput, and free bin space.

**Status.** Working with real logic. The inputs are the fixture book plus the yield-cell totals.

**Where.**

- Inputs: `GrainInputs`, `ScaleTicket`, `BinLot`, `GrainContract` in `FarmBook.cs`.
- Math: `GrainLedger` in `Shared/AgOpenWeb.Services/Farm/GrainLedger.cs`. `DryMassKg` is `wet * (1 - moisture) / (1 - target)` when moisture is above the target. At or below the target the wet mass is kept. `ApplyCalibration` scales a measured mass. `Reconcile` fills `GrainLedger.Report`. `YieldEqualsBins` is set false. `MarketableDryKg` is bin dry kilograms minus remaining commitment (`InventoryMath.MarketableKg`).
- Harvest: `FarmAnalysis.Harvest`. Fields at or under 0.02 unharvested are done. Moisture above 0.22 kg/kg is held. Others are cut driest-first. `FarmAnalysis.DryerKgPerHour` is 12000, a fixture constant. The schedule subtracts from `BinFreeKg` and marks the field that does not fit.
- Screen `grain` (“Grain books”) and screen `harvest` (“Harvest schedule”).
- Tests: `DryMass_ShrinksWetGrain_AndDoesNotInventWater`, `Calibration_ScalesTheMeasuredMass`, `Reconciliation_DoesNotTreatYieldAsBinInventory` in `FarmOfficeTests`.

**Units.** Mass is kilograms. The office shows tonnes as kilograms divided by 1000. Moisture is kg/kg. There is no bushel conversion and no US grain unit in `farm.js`. Cost per acre is a display conversion from square metres (`FarmAnalysis.SquareMetresPerAcre` = 4046.8564224) and does not change the mass unit. Guidance has metric/imperial for vehicle dimensions. That switch does not apply to these grain screens.

**Open request, not started.** Show combining data on the guidance HUD itself: bushels, moisture, tank, and flow, while the operator is on `http://<host>:5174/` and not only on `/farm/`. No HUD widget does this today. The word “tank” on the guidance screen is the implement’s tank trailing hitch (`tool.tankTrailingHitchLength`), which is geometry, not grain in the combine. Build the HUD as a read-only display fed by the grain book or by `ingest-observation`. Do not send a rate or a section command to fill it. Bushels, if they are added, are a display conversion with the test weight written next to them. The stored value stays kilograms.

**Next.** The HUD request above, after the three ledgers stay the source of the numbers.

**Open questions.** The combine’s own moisture and flow sensors are not parsed. The Pro 600 row is a logger fixture.

## Off-season grain marketing

**Goal.** A price trend and sell scenarios that use only marketable grain and never place a sale.

**Status.** Working with real logic on a fixture price series. Scenarios exclude the remaining contract.

**Where.** `MarketBook`, `MarketPoint`. `FarmAnalysis.Scenarios` (a quarter, a half, and all of `MarketableDryKg`, times the last `UsdPerKg`). Screen `marketing`. The book’s `Source` says the series is sample-shaped and not a live quote.

**Next.** A CSV the operator drops in, still labeled, still through `Scenarios`.

**Open questions.** Which cash price they want plotted. Do not connect a brokerage.

## Operator communications

**Goal.** Group channels and direct messages across cabs, the office, and the phone, plus push-to-talk. This supplements the radios.

**Status.** Working with real logic for text and for a stored clip on this host. There is no radio interface and no off-farm relay.

**Where.** `CommsBook`, `CommChannel` (`Kind` `group` or `direct`), `CommPost` (`Kind` `text` or `ptt`). Screen `comms`. Actions `send-message` and `ptt`. Channels in the fixture: `harvest`, `shop`, `office-combine`. Hold-to-talk uses `MediaRecorder` when the browser allows a microphone. Otherwise it posts a talk marker and plays a local tone (`beep` in `farm.js`). Clips are capped at about 100 KB of base64 in `FarmOffice.Send`.

**Next.** A second browser on the LAN seeing the same `CommPost` list, which the snapshot already returns. A radio bridge is out of scope.

**Open questions.** None that should block messages. Radios stay the safety channel.

## AI assistant

**Goal.** Surface issues, fuel and refuel timing, truck turnaround, bottlenecks, and the critical path, each with the numbers and the uncertainty. It must not control a machine or buy anything.

**Status.** Working with real logic as local rules. A Grok or other model hookup is planned, not started.

**Where.** `FarmAnalysis.Assistant` returns `AssistantCard` (`Title`, `Recommendation`, `Evidence`, `Uncertainty`, `WillNot`). Screen `assistant`. Cards today: Fuel, Truck turnaround, Bottleneck, Next spray window, Haul comparison, and a card that states the panel will not call a model. `FarmBook.LiveLlmEnabled` is not honored: `FarmOffice.Build` sets `liveLlmEnabled` false and the note says a set flag is still ignored. No API key is read.

**Extension point.** Add a card in `FarmAnalysis.Assistant` with evidence taken from `GrainLedger.Report`, `FarmAnalysis.Windows`, `Hauls`, or `Harvest`. Do not add a network call behind the card until this roadmap says the hookup has started, and do not put a secret in the repo.

**Next.** Keep the cards. A later change can add an optional model behind the same card shape, still showing the evidence the rule used, still refusing commands and purchases.

**Open questions.** Whether Dylan wants a model at all on a machine that has no key in the cab.

## Maintenance, downtime, cost, and inventory

**Goal.** Alerts from hours and from a sensor trend, a downtime log, cost per acre, and a refill suggestion for seed, fertilizer, chemical, and fuel.

**Status.** Working with real logic for available stock and for cost per square metre. The hours, the coolant trend, the prices, and the downtime rows are fixtures. Nothing is ordered and nothing is stopped.

**Where.**

- `MaintenanceWatch` (`Severity` `watch`, `soon`, `now`). Screen `maintenance`.
- `DowntimeSpan`. Shown on screen `costs` and on the summary card.
- `CostBook` per field. `FarmAnalysis.Costs` returns `CostRow` (`UsdPerM2`, `UsdPerHectare`, `UsdPerAcre`).
- `StockItem`. `InventoryMath.Available` is on hand minus committed and may be negative. `InventoryMath.Project` sets `Refill` when available is under `PlannedNeed`. Screen `inventory`. Kinds: `seed`, `fertilizer`, `chemical`, `fuel`.
- Tests: `Inventory_AvailableIsOnHandMinusCommitted`.

**Next.** Let the operator append a downtime row and a stock count. Keep the suggestion from placing an order.

**Open questions.** Which hour meter is real. The fixture meters are not.

## Mapped entrances, tile inlets, wet spots, and hazards

**Goal.** The same marks visible to every operator, on the field page and on the fleet map.

**Status.** Fixture or simulation only.

**Where.** `PlaceMark` (`Kind` `entrance`, `tile-inlet`, `wet`, `hazard`). Screen `fields` lists them. Map layer `places`.

**Extension point.** Append to `FieldPlot.Places`. The rock route starts at the `entrance` mark (`FarmAnalysis.RockRoutes`).

**Next.** An edit on the Fields screen that writes a `PlaceMark`, shared through the book so a second browser sees it.

**Open questions.** None on hardware. These are operator marks.

## Drone crop scouting

**Goal.** Geotagged imagery on the field, with flags for stand gaps, weeds, water damage, and places someone should walk.

**Status.** Fixture or simulation only. Flags and captions exist. Image files do not.

**Where.** Same `ScoutMark` records as the scouting-flags section. Screen `scouting`. There is no drone client and no photo directory.

**Next.** A folder of geotagged images the office indexes into `ScoutMark`, still labeled until the file is one the operator captured.

**Open questions.** Aircraft, camera, and how the photos get onto the server. None of that is chosen.

## Camera-based nitrogen status

**Goal.** An estimated nitrogen-status layer from machine or drone imagery. It is an estimate, not a nitrogen measurement. It has to be calibrated against tissue tests and reference strips, and the UI has to say that nitrogen stress is not yet separated from drought or disease.

**Status.** Fixture or simulation only. Needs hardware or field validation before anyone treats a cell as a recommendation.

**Where.** `NitrogenCell.SufficiencyEstimate` (0 to 1) and `Source` (`fixture imagery index`). Screen `scouting` draws the grid and states that the tissue-test sample and the reference strip are empty placeholders. Map layer `nitrogen`. `FarmFixture.StampLayers` fills the grid. There is no image ingest and no calibration record beyond that sentence in `farm.js`.

**Next.** A calibration record on the field: a tissue-test value and a reference-strip location, both optional and shown as missing when they are empty. Do not hide the drought-and-disease sentence.

**Open questions.** Camera, the index it would produce, and who reads the tissue tests. Unsolved as a calibration problem, not as a shopping list.

## GPR on a field cultivator

**Goal.** A data shape for a ground-penetrating radar on a cultivator, so a later survey could mark rocks for a UTV pickup. Feasibility is unknown.

**Status.** Fixture or simulation only. The rock GPS tags and the pickup order are a separate, also-fixture, cultivator survey. The GPR list is empty.

**Where.** `GprNote` and `GprSample` on `FieldPlot`. `Status` is `placeholder`. `Sensor` is `gpr-on-cultivator`. The note says no hardware is connected and none is recommended. Screen `rocks`. GPS tags are `RockMark` with `Source` `cultivator-gps-fixture`. `FarmAnalysis.RockRoutes` orders them nearest-neighbour from the field entrance. That order is a heuristic for a person in a UTV, not a route sent to a vehicle.

**Feasibility, still open.** Clay and wet soil, the rock size and depth that would return a usable signal, and cultivator vibration. Do not recommend a purchase from this screen.

**Next.** Leave `GprSample` empty until someone has a recording format. The GPS rock list can grow from operator taps without GPR.

**Open questions.** All of the feasibility points above. No vendor is selected.

## Safety-critical, later

These two need a separate human approval and a test on real hardware before any command exists. Today they are planning screens. `MachineRolePolicy` keeps every command flag false. `RefuseInbound` rejects `cart-command` and `gps-offset`.

### Grain-cart even fill

**Goal.** Eventually, a cart position chosen from combine feedback so the tank unloads evenly.

**Status.** Fixture or simulation only. Needs hardware or field validation. Not approved.

**Where.** `EvenFillPlan` (`CombineTankFraction`, `CartLeft`, `CartRight`, `Suggestion`, `Banner`). `FarmOffice.Advance` replays the fractions. `FarmAnalysis.EvenFillSuggestion` picks a side when the two sides differ by 0.08 or more. Screen `even` (“Even fill”). The banner says the cart is not commanded.

**Next.** Nothing that moves the cart. A later design would be a written proposal, then a field test, then a flag change. Not an extension of this screen into a PGN.

**Open questions.** How combine feedback would be read without commanding the cart. The Pro 600 path is not defined.

### Passive implement guidance

**Goal.** Eventually, hold strip-till and next-year planting on the same strips by a passive shift of the GPS that a Pro 700 or an FM-750 already displays, using preserved guidance lines, repeatable RTK, and implement position feedback.

**Status.** Fixture or simulation only for the stored lines. Needs hardware or field validation. Compatibility with those displays is unverified. Not approved. This module does not offset GPS.

**Where.** `StripPlan`, `StripLine` (end points, `HeadingRadians` with 0 = north clockwise, the same sense as `field.geojson`, `SurveyedUtc`, `BaseId`). Screen `strips` (“Strip guidance”). Map layer `strips`. The fixture base id is `FIXTURE-BASE-1`. The banner says nothing is sent to a Case IH, Trimble, John Deere, or any other display. Implement guidance as a role (`fm750-west`) may record and draw lines. It may not command.

**Next.** Keep the lines. A position-feedback design and a display-compatibility check are a separate approved project. Do not add an offset in `FarmOffice` or in the guidance loop under this area.

**Open questions.** Whether a Pro 700 or an FM-750 will accept an external GPS shift at all. What measures implement position. Which RTK base is repeatable year to year. All unverified.
