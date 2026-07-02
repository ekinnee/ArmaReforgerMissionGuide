# Arma Reforger Mission Development Guide
## Practical mission-maker handbook for Reforger 1.7

**Status:** Draft v0.5 repository version  
**Date:** 2026-07-02  
**Target:** Arma Reforger 1.7.0.54  
**Purpose:** A dense working reference for creating, configuring, testing, publishing, and running Arma Reforger missions without having to jump between sparse wiki pages, old videos, forum posts, Discord-style tribal knowledge, and Workbench guesswork.

This guide is not a verbatim copy of the Bohemia wiki. It is a practical synthesis of official documentation, official release notes, public tutorial videos, transcript-accessible video content, forum clarifications, and common Workbench workflow knowledge. Where a field name or UI location is version-sensitive, verify it in the current 1.7 Workbench before treating it as final.

---

## 1. What kind of mission are you making?

Pick the mission type first. Reforger does not have a classic Arma 3 Eden-style mission editor. The workflow is split between **Game Master** for fast live scenarios and **Enfusion Workbench / World Editor** for persistent mission content, addon packaging, Scenario Framework missions, Conflict variants, Capture & Hold setups, and publishable scenarios.

| Goal | Best starting point | Why |
|---|---|---|
| Fast Zeus-style operation with friends | Game Master scenario | Fastest way to place forces, objectives, spawn points, compositions, and run a live op. |
| Persistent/editable published mission | Workbench + World Editor | Required for Workshop publishing, mission headers, dependencies, custom layers, and reliable server deployment. |
| Structured PvE / co-op objective mission | Scenario Framework | Designed to create scenario logic in World Editor with limited or no scripting. |
| Custom or modified Conflict | Conflict template or copied vanilla Conflict setup | Conflict requires managers, bases, factions, support systems, mission header settings, and server config alignment. |
| Capture & Hold scenario | Capture & Hold setup | Lighter PvP mode focused on sectors/control areas and spawn logic. |
| Modded community server mission | Workbench scenario with dependencies | Lets you lock in required addons, prefab placements, server scenario ID, and publish/update workflow. |

Official starting points: [Scenario Framework](https://community.bistudio.com/wiki/Arma_Reforger%3AScenario_Framework), [Game Master](https://community.bistudio.com/wiki/Arma_Reforger%3AGame_Master), [Conflict](https://community.bistudio.com/wiki/Arma_Reforger%3AConflict), [Capture & Hold Setup](https://community.bistudio.com/wiki/Arma_Reforger%3ACapture_%26_Hold_Setup), [Mod Project Setup](https://community.bistudio.com/wiki/Arma_Reforger%3AMod_Project_Setup), [Mod Publishing Process](https://community.bistudio.com/wiki/Arma_Reforger%3AMod_Publishing_Process).

---

## 2. Reforger 1.7 mission-making notes

The 1.7 Partisan Update matters for mission makers because it changes both playable content and creator workflow assumptions.

### Creator-facing changes

- Workbench Workshop uploads are split into smaller chunks, which should reduce upload failures for larger projects.
- Xbox mod storage can expand up to 50 GB, making larger modded scenario stacks more practical for console players, although mission makers should still avoid careless dependency bloat.
- Bohemia states that 1.7 shipped to address many crashes introduced in 1.6 and that further patches will continue to refine/fix features.
- Mission makers should re-test published scenarios after 1.7, especially if they depend on Conflict, FIA, vehicles, deployables, persistence-adjacent systems, or custom scripts.

Sources: [Arma Reforger 1.7 Partisan Update](https://reforger.armaplatform.com/news/partisan-update), [1.7.0.41 changelog](https://reforger.armaplatform.com/news/changelog-may-28-2026), [1.7.0.49 changelog](https://reforger.armaplatform.com/news/update-june-9-2026), [1.7.0.54 changelog](https://reforger.armaplatform.com/news/update-june-24-2026).

### Gameplay/system changes that affect scenarios

- FIA is now playable in Conflict on Everon, Arland, and Kolguyev, with randomized FIA spawns, hidden caches, deployable tents, supply requirements, and rogue/renegade punishment behavior.
- The 1.7 changelog adds an **Active AI Limit per faction CLI parameter**. Server AI limits are therefore not theoretical; scenario authors should design AI budgets with server caps in mind.
- Conflict mission headers can configure FIA slot availability and toggles such as random spawnpoints/caches and base spawning behavior.
- Vehicle simulation and interaction behavior changed; missions that rely on vehicle timing, transport logistics, convoy movement, or vehicle objectives should be replay-tested.
- Bush slowdown, strafing inertia, reconnect queue, destructible razor wire, and deployable behavior can change how older mission plans play.

### 1.7.0.49 — Base contesting and capturing changes

1.7.0.49 introduced a new **Contested** state for base capturing, which directly affects Conflict and any capture-point game mode.

**How it works:**
- Capturing still requires more friendly characters in the zone than opposing factions.
- If defenders are outnumbered but a capture is not possible (FIA presence, equal numbers, no radio connection), the base enters a **Contested** state instead of being captured.
- While contested, defenders **cannot spawn** on that base.
- Contested bases show a soft red glow on the map, giving defenders information about backline sabotage.
- FIA cannot capture bases at all — they can only contest them.

**Mission maker implications:**
- Conflict missions relying on defender spawn pressure need re-testing. The contested state changes how backline raids play out.
- FIA behavior in Conflict is now more nuanced: they can harass and contest but not capture, which affects how you design FIA objectives and base defense loops.
- The radio connection requirement for capturing means radio relay placement matters more in custom Conflict setups.

### 1.7.0.49 — Other mission-relevant changes

- **Renegade faction rework:** Renegade players are now forced into solo groups to prevent nametag/communication issues. Renegade faction friendliness replication was also fixed.
- **Supply drop restriction:** Players can no longer drop supplies on the ground from containers controlled by the enemy faction (does not apply to harbors and preplaced caches).
- **Compositions now change faction** when a base is captured (fixed bug).
- **Spawn protection:** Players can no longer spawn inside geometry.
- **Vehicle sim:** Wheel friction adjustments, lower center of mass on BRDM-2/S105/S1203 to reduce rollovers, minimum speed increased for gear direction shifting.
- **Modding:** Base capture query changed from query system to tag system for performance — a method was removed. If you have custom capture scripts, check for `SCR_BaseCaptureQuery` API changes.

### 1.7.0.54 — Stability and FIA fixes

- **FIA group glitch fixed:** Players were sometimes unable to join the FIA faction — this is now resolved.
- **FIA vehicle duplication fixed:** FIA had all their vehicles duplicated in vehicle depots.
- **FIA flashlight attachment fixed:** The flashlight was not properly attached to the jacket.
- **Vehicle wheel slipping fixed:** Wheels were slipping too much along the longitudinal direction, and vehicles would stop on slopes without brakes.
- **AI performance:** Fixed possible excessive activation of AI characters related to the distance observer system.
- **LogStats AI count fix:** `-logStats` was reporting the wrong active AI count — now accurate for server monitoring.
- **Modding API change:** Signatures changed for `m_OnInputOpen` and `m_OnControllerChanged` on `SCR_RadialMenuController`. If you use radial menu scripts, update your method signatures.

---

## 3. Core Workbench / World Editor workflow

### Create or open the project

Use Arma Reforger Tools / Enfusion Workbench. For a new mission project, create a project rather than editing vanilla data directly. A practical mission-only project usually has folders like this:

```text
YourProject/
  Worlds/
  Missions/
  Images/
  Configs/        optional, if you copy/override configs
  Prefabs/        optional, if you create reusable mission prefabs
```

Community co-op mission guidance recommends creating `Worlds`, `Missions`, and `Images` near the project `.gproj`, then loading a base world such as Arland or Everon and saving your mission as a sub-scene under your project. This avoids editing base game worlds directly. Source: [Bohemia forum co-op mission tutorial](https://forums.bohemia.net/forums/topic/287110-tutorial-how-to-setup-a-coop-mission/).

### Load a world and make a sub-scene

Common workflow:

1. Open World Editor.
2. Load the base world you want to build on, such as Arland or Everon.
3. Create a **Sub-Scene** for your mission.
4. Save the sub-scene under your project's `Worlds/` folder.
5. Put mission-specific entities on mission layers, not directly into vanilla layers.

The TPM Tactical Conflict video follows the same overall sequence: new project, dependencies, folders, World Editor, sub-scene, Game Mode Setup, mission header configuration, then Conflict managers and military bases. Source: [Create a PvP Conflict Mission | Arma Reforger 1.3 Tutorial](https://www.youtube.com/watch?v=Zji4Jlfg7lQ).

### Use layers deliberately

Layer discipline prevents accidental deletion and makes debugging possible.

Recommended layers:

```text
Mission_Core
Mission_GameMode
Mission_PlayerSpawns
Mission_Factions_Loadouts
Mission_Objectives_Tasks
Mission_AI
Mission_Props_Compositions
Mission_Debug_Temp
```

Always make the target layer active before placing entities. Lock finished layers when doing heavy object placement. Reforger mission-making is Workbench/world-editor driven, not Eden-like; organization matters because the editor will not protect you from messy hierarchy decisions. Sources: [Steam World Editor discussion](https://steamcommunity.com/app/1874880/discussions/0/693121929170741553/), [Steam mission editor discussion](https://steamcommunity.com/app/1874880/discussions/0/4039227870124994696/).

---

## 4. Game Mode Setup and mission headers

### Use the Game Mode Setup plugin

For Scenario Framework-style missions, official and community workflows point to **Plugins > Game Mode Setup** in World Editor. The Scenario Framework setup tutorial says to open Game Mode Setup through Plugins, and community co-op instructions use the ScenarioFramework template, scan world, create required entities, and create a mission header.

Sources: [Scenario Framework Setup Tutorial](https://community.bistudio.com/wiki/Arma_Reforger%3AScenario_Framework_Setup_Tutorial), [Scenario Framework](https://community.bistudio.com/wiki/Arma_Reforger%3AScenario_Framework), [Bohemia forum co-op mission tutorial](https://forums.bohemia.net/forums/topic/287110-tutorial-how-to-setup-a-coop-mission/).

Practical flow:

1. Activate the layer where game mode entities should live.
2. Open **Plugins > Game Mode Setup**.
3. Select the relevant template, such as ScenarioFramework for structured co-op/PvE.
4. Scan the world.
5. Let the plugin create missing required entities.
6. Re-scan until the required setup passes.
7. Create or update the mission header.
8. Save the world and header.
9. Test from a clean launch, not only from a hot editor state.

### Mission header responsibilities

The mission header is where the game/server can discover and present your scenario. It is also where mission metadata and some mode-specific options live.

Check at minimum:

- Name/title.
- Author.
- Description/summary.
- Game mode/category.
- Player counts/slots.
- Scenario/world path.
- Preview image if publishing.
- Mode-specific options such as playable FIA counts or Conflict toggles where applicable.

For 1.7 Conflict, the changelog specifically notes that FIA player slots can be set per server using the mission header, and that toggles exist for random spawnpoints/caches and base spawning behavior. Source: [1.7.0.41 changelog](https://reforger.armaplatform.com/news/changelog-may-28-2026).

---

## 5. Respawn, playable factions, and loadouts

### Respawn logic

The official respawn setup page states that the game mode's `SCR_RespawnSystemComponent` needs a Spawn Logic set under Respawn System. Bohemia's older modding update explains two key spawn logic classes:

- `SCR_AutoSpawnLogic`: automatically spawns players after assigning random or forced faction/loadout/spawn point.
- `SCR_MenuSpawnLogic`: uses the deploy menu, which is the normal choice when players should choose faction, loadout, or spawn point.

Source: [Respawn Setup](https://community.bistudio.com/wiki/Arma_Reforger%3ARespawn_Setup).

Practical checks:

- The game mode has a respawn system component.
- Spawn logic is assigned.
- Spawn points exist and are enabled.
- Spawn points have usable map descriptors or affiliation/faction configuration where needed.
- The faction exists and is playable.
- Loadout options exist for that faction.
- The deploy menu is appropriate for the game mode.

### Factions

Faction setup usually involves more than naming a side. Depending on mode, faction setup can affect player slots, loadouts, respawn availability, task assignment, map UI, hostility, and AI ownership.

Check:

- Faction manager exists and contains expected factions.
- Faction keys match what spawn/loadout systems expect.
- Hostility relationships are configured.
- Player factions are marked playable where applicable.
- Loadouts/groups assigned to the faction are valid.
- For Conflict, mode-specific faction/base systems are configured in the Conflict stack, not just placed visually.

Source: [Faction Creation](https://community.bistudio.com/wiki/Arma_Reforger%3AFaction_Creation).

### Loadouts and arsenals

Loadout/arsenal problems often look like respawn problems. In practice, a player may be allowed to spawn but have no valid loadout or no useful supplies at an arsenal.

Check:

- Loadout manager entries exist.
- Loadouts are mapped to the intended faction.
- Arsenal entities have supplies if supplies are required.
- Arsenal access/affiliation matches the expected player faction.
- Game Master or Scenario Framework setup did not create a generic entity that still needs faction/supply details.

The official Game Master tutorial transcript demonstrates setting up spawn compositions, configuring playable factions, adding arsenal supplies, using simulation pause/unpause, assigning AI orders, saving, and testing custom GM scenarios. Sources: [Official Game Master video](https://www.youtube.com/watch?v=pcFa_z-W0eM), [transcript mirror used for extraction](https://ytscribe.com/v/pcFa_z-W0eM).

---

## 6. Game Master scenario workflow

Game Master is the fastest way to build and run an operation, but it still has structure. It is best for live Zeus-style scenarios, quick co-op ops, and saved GM compositions, not for every persistent/published Workbench mission.

Practical GM scenario flow extracted from the official tutorial:

1. Start a Game Master scenario.
2. Open scenario properties.
3. Configure playable factions.
4. Place or configure player spawn compositions.
5. Add an arsenal and ensure it has supplies or relevant inventory options.
6. Pause simulation while building if needed.
7. Place friendly and enemy groups.
8. Use AI orders for movement, attack, defend, patrol, or staged behavior.
9. Use queued orders when a group needs a sequence of actions.
10. Add objectives/tasks.
11. Decide whether objectives are manually completed by the GM or can auto-complete.
12. Use rewind/save/load while testing the scenario.
13. Save the GM scenario if it needs to be reused.

Important gotcha: custom GM objectives may require Game Master input to complete. If the objective must complete unattended, use an objective type or mission logic that supports automatic completion.

Sources: [Official Game Master page](https://community.bistudio.com/wiki/Arma_Reforger%3AGame_Master), [Official Game Master video](https://www.youtube.com/watch?v=pcFa_z-W0eM), [transcript mirror](https://ytscribe.com/v/pcFa_z-W0eM), [Game Master save/upload tutorial](https://www.youtube.com/watch?v=BN5gqHEz6YU).

---

## 7. Scenario Framework workflow

Scenario Framework is usually the best starting point for structured PvE/co-op missions that need tasks, areas, objective flow, and editor-driven logic without writing a full custom game mode.

### Correct build order matters

A Bohemia forum discussion about Scenario Framework tutorials notes that users became confused when they reached task videos before finishing required world/spawn setup. Treat SF missions as a dependency chain:

1. Project and sub-scene.
2. Game Mode Setup / ScenarioFramework template.
3. Required framework entities/managers.
4. Factions and playable setup.
5. Respawn/spawn points.
6. Areas/layers/slots/objective structure.
7. Tasks and task activation.
8. End conditions.
9. Local test.
10. Dedicated server test.

Source: [Scenario Framework tutorial discussion](https://forums.bohemia.net/forums/topic/282231-new-youtube-scenario-framework-tutorials/).

### Practical Scenario Framework checklist

- Run Game Mode Setup and select the ScenarioFramework template.
- Scan world and create missing required entities.
- Re-scan until the setup is clean.
- Create/update mission header.
- Configure playable factions and spawn points before building complex tasks.
- Add areas/layers/objective structure.
- Add task entities and activation logic.
- Test tasks in play mode, not just in editor placement.
- Verify that task completion triggers actually fire.

Sources: [Scenario Framework](https://community.bistudio.com/wiki/Arma_Reforger%3AScenario_Framework), [Scenario Framework Setup Tutorial](https://community.bistudio.com/wiki/Arma_Reforger%3AScenario_Framework_Setup_Tutorial), [Task System Usage](https://community.bistudio.com/wiki/Arma_Reforger%3ATask_System_Usage), [Learning Enfusion Scenario Framework world setup](https://www.youtube.com/watch?v=Pnson-oICsM).

### Task gotchas

If tasks do not appear or do not complete, check:

- The Scenario Framework setup is complete.
- The task layer/entity is active.
- The task has a valid owner/faction/target where required.
- The activation condition is actually firing.
- The completion condition is not manual-only.
- The task is not blocked by missing spawn/faction setup.
- The task path still exists after saving/reopening the project.

---

## 8. Conflict mission workflow

Conflict is one of the most complex built-in modes. Do not treat it as "place two bases and press play." Conflict depends on a stack of managers, base logic, factions, supplies, map descriptors, support systems, mission header options, and server-side assumptions.

Practical Conflict setup sequence from official docs and public tutorial structure:

1. Create a new project.
2. Add required dependencies.
3. Create project folders.
4. Open World Editor and load the base world.
5. Create a mission sub-scene.
6. Run Game Mode Setup where applicable.
7. Create/update the mission header.
8. Configure Conflict game mode/managers.
9. Configure military bases/capture points.
10. Configure factions, player slots, base ownership, and spawn behavior.
11. Configure supplies, services, and deployables.
12. Configure map markers/descriptors.
13. Test locally.
14. Test on a dedicated server.
15. Re-test after Reforger version updates.

Sources: [Conflict](https://community.bistudio.com/wiki/Arma_Reforger%3AConflict), [TPM Tactical Conflict tutorial](https://www.youtube.com/watch?v=Zji4Jlfg7lQ), [TPM simple Conflict world](https://www.youtube.com/watch?v=kFw9t_q7OrQ), [copy/create vanilla Conflict variant tutorial](https://www.youtube.com/watch?v=ZYn6pOeGkoQ).

### 1.7 Conflict-specific checks

Because 1.7 added playable FIA and several FIA/Conflict changes, verify:

- FIA player slots in mission header/server settings.
- Random FIA spawnpoints/caches toggles.
- Base spawning behavior toggles.
- Supplies and deployable tents.
- Rogue/renegade punishment behavior.
- Active AI limit per faction if using many AI.
- Behavior on Everon, Arland, and Kolguyev if the mission targets more than one terrain.
- **Contested state behavior** (1.7.0.49): FIA can contest but not capture bases. Defenders cannot spawn on contested bases.
- **FIA group join fixed** (1.7.0.54): The glitch that prevented joining FIA is resolved.
- **FIA vehicle duplication fixed** (1.7.0.54): Vehicle depots no longer double FIA vehicles.

Sources: [1.7.0.41 changelog](https://reforger.armaplatform.com/news/changelog-may-28-2026), [1.7.0.49 changelog](https://reforger.armaplatform.com/news/update-june-9-2026), [1.7.0.54 changelog](https://reforger.armaplatform.com/news/update-june-24-2026).

---

## 9. Capture & Hold workflow

Capture & Hold is generally lighter than Conflict and is focused around sectors/control points, team ownership, spawning, and scoring.

Basic checklist:

- Use the official Capture & Hold setup documentation as the mode-specific source of truth.
- Confirm game mode entity and required managers.
- Configure playable factions.
- Configure spawn points.
- Configure capture areas/sectors.
- Configure scoring/win conditions.
- Verify map markers and UI.
- Test capture/neutral/recapture flow with more than one faction.

Source: [Capture & Hold Setup](https://community.bistudio.com/wiki/Arma_Reforger%3ACapture_%26_Hold_Setup).

---

## 10. AI and navigation

AI problems are often placement, navmesh, order, faction, or game-mode setup problems rather than "AI is broken."

Check:

- AI group prefab is valid.
- AI has a faction/side.
- AIWorld/navmesh exists for the terrain and area.
- Spawned/placed AI are not inside geometry.
- Waypoint/order destination is reachable.
- Game mode is actually running simulation.
- Player/GM orders are not overriding expected behavior.
- Server AI limits are not preventing intended spawning.

For missions with heavy AI, design around server caps. The 1.7 changelog's active AI limit per faction parameter and the official server config's AI limit concept mean scenario authors should budget AI deliberately. Hitting the limit should be treated as a mission/server capacity issue, not something to work around by creating unpredictable partial encounters.

Sources: [1.7.0.41 changelog](https://reforger.armaplatform.com/news/changelog-may-28-2026), [Server Config](https://community.bistudio.com/wiki/Arma_Reforger%3AServer_Config), [Startup Parameters](https://community.bistudio.com/wiki/Arma_Reforger%3AStartup_Parameters).

---

## 11. Publishing and server deployment

### Publishing checklist

The official publishing page covers publishing via Workbench. Before publishing:

- Save all changed resources.
- Confirm mission header path and metadata.
- Confirm preview image/category.
- Confirm dependencies are intended and not accidental.
- Run a local test from a clean launch.
- Run a dedicated server test for multiplayer missions.
- Write useful change notes.

Source: [Mod Publishing Process](https://community.bistudio.com/wiki/Arma_Reforger%3AMod_Publishing_Process).

### Dedicated server checklist

The official server config page states that Reforger servers use JSON configuration. Check:

- Scenario/addon IDs match the published Workshop item.
- Required mods are listed and load in the correct order.
- Player count matches mission design.
- AI limit is high enough for intended mission load but not so high that the server collapses.
- Crossplay/platform expectations match dependencies.
- Mission has been tested after subscription/download, not only from local Workbench files.

Source: [Server Config](https://community.bistudio.com/wiki/Arma_Reforger%3AServer_Config).

---

## 12. Addons in missions

Addons are optional mission dependencies. They should be treated as part of the mission's compatibility surface.

Checklist:

- Add dependencies intentionally in Workbench.
- Confirm every placed addon prefab exists after restart.
- Test without local-only unpublished files.
- Document required mods in Workshop description and server config.
- For console-friendly missions, avoid unnecessary dependency chains.
- For gameplay-critical addons, test failure modes: what happens if the prefab fails, the mod updates, or the server loads an incompatible version?

The 1.7 update's larger Xbox mod storage helps console players, but it does not remove the need to keep dependencies disciplined. Source: [1.7 Partisan Update](https://reforger.armaplatform.com/news/partisan-update).

---

## 13. Troubleshooting map

| Symptom | Likely cause | Fix/check |
|---|---|---|
| Mission does not show in scenario list | Bad/missing mission header | Check header path, game mode/category, publish metadata. |
| Players cannot spawn | Respawn logic, spawn handler, faction, or spawn point setup | Check `SCR_RespawnSystemComponent`, spawn logic, spawn point map descriptor, playable faction. |
| Deploy menu appears but has no useful choices | Missing loadouts/groups/spawnpoints | Check loadout manager, faction manager, spawn point affiliation. |
| AI does not move | Navmesh, order, AIWorld, unreachable placement | Test AI in play/simulation and verify map-specific navmesh. |
| Tasks do not show | Scenario Framework setup incomplete or task not activated | Confirm Game Mode Setup, SF managers, task layer/activation. |
| Task never completes | Wrong trigger/condition/manual-only task | Decide whether task should be trigger-driven, scripted, or GM-completed. |
| Custom GM objective does not finish | Custom objective requires GM input | Use auto-completing objective type when unattended completion is required. |
| Arsenal exists but players cannot gear up | No supplies or wrong faction/access | Configure supplies and test as player. |
| Published mission works locally but not on server | Missing dependency, bad scenario ID, server config mismatch | Test subscribed Workshop version on dedicated server. |
| Conflict base logic broken | Missing manager/base config | Compare against vanilla Conflict structure and current Conflict docs. |
| Old tutorial step not matching UI | Version drift | Verify in 1.7 Workbench and prefer official docs/current changelog. |
| Base not capturing, just glowing red | Contested state (1.7.0.49) | Check radio connection, FIA presence, or equal faction counts. Defenders cannot spawn on contested bases. |
| FIA faction not joinable | FIA group glitch (fixed 1.7.0.54) | Update to 1.7.0.54. If still broken, check mission header FIA slot config. |
| FIA vehicle depot has too many vehicles | FIA vehicle duplication (fixed 1.7.0.54) | Update to 1.7.0.54. |
| Vehicles slipping or not holding on slopes | Wheel friction/slope brake issue (fixed 1.7.0.54) | Update to 1.7.0.54. |
| Custom capture script broken | Base capture query API changed (1.7.0.49) | Check `SCR_BaseCaptureQuery` — query system replaced with tag system. |
| Radial menu script errors | API signature change (1.7.0.54) | Update `m_OnInputOpen` and `m_OnControllerChanged` signatures on `SCR_RadialMenuController`. |

---

## 14. Source-derived practical findings

| Source | Extracted value used in this guide | Confidence |
|---|---|---|
| Official Arma Platform Game Master scenario video transcript | GM scenario properties, playable factions, spawn composition setup, arsenal supplies, simulation pause/unpause, rewind, save/load, AI orders, queued orders, manual vs auto-complete objectives. | High: official video, transcript accessible. |
| UselessFodder complete mission tutorial | End-to-end mission topics: new mod/project, player spawns, objects, AI enemies, objectives, publishing. Useful as a broad workflow map, but exact steps need 1.7 verification. | Medium: video description/chapter-level data, not fully transcript-accessed here. |
| TPM Tactical Conflict tutorial | Conflict setup sequence: project, dependencies, folders, World Editor, sub-scene, Game Mode Setup, mission header, Conflict managers, military bases. | Medium: chapter/description data; exact fields version-sensitive because video is 1.3. |
| Learning Enfusion Scenario Framework world setup | Confirms world setup as the first SF tutorial topic and supports ordering SF work before task work. | Medium: description/channel data plus official SF wiki. |
| Bohemia forum Scenario Framework tutorial discussion | Important correction: playlist ordering confused users; tasks can fail if spawn/world setup was skipped. | High for the confusion/prerequisite warning. |
| Bohemia forum co-op mission tutorial | Dense Workbench recipe for project setup, ScenarioFramework template, mission header, factions/loadouts, spawnpoints, respawn menu, briefing, hostility logic, markers, HUD, publishing. | Medium-high: community source, detailed, but originally updated around 2024 and must be checked against 1.7. |
| Steam discussion threads | Confirms a common user expectation gap: Reforger mission creation is Workbench/world-editor driven, not Eden-like. Also repeats advice that tutorials may be outdated and that copying existing missions can help learning. | Medium: community perspective, useful for documentation gaps. |
| Official 1.7 update/changelog | Current version-specific facts: playable FIA, Workbench upload chunking, Xbox storage expansion, active AI limit per faction CLI param, Conflict/FIA changes. | High: official. |
| 1.7.0.49 changelog | Base contesting/capturing rework, renegade fixes, supply drop restrictions, composition faction change fix, vehicle sim tweaks, base capture query API change. | High: official. |
| 1.7.0.54 changelog | FIA group join fix, FIA vehicle duplication fix, wheel slipping/slope brake fix, AI observer system fix, LogStats AI count fix, radial menu API change. | High: official. |

---

## 15. Source index

### Official Bohemia / Arma Platform

- Scenario Framework: https://community.bistudio.com/wiki/Arma_Reforger%3AScenario_Framework
- Scenario Framework Setup Tutorial: https://community.bistudio.com/wiki/Arma_Reforger%3AScenario_Framework_Setup_Tutorial
- General Game Mode Setup: https://community.bistudio.com/wiki/Arma_Reforger%3AGeneral_Game_Mode_Setup
- Task System Usage: https://community.bistudio.com/wiki/Arma_Reforger%3ATask_System_Usage
- Respawn Setup: https://community.bistudio.com/wiki/Arma_Reforger%3ARespawn_Setup
- Game Master: https://community.bistudio.com/wiki/Arma_Reforger%3AGame_Master
- Conflict: https://community.bistudio.com/wiki/Arma_Reforger%3AConflict
- Capture & Hold Setup: https://community.bistudio.com/wiki/Arma_Reforger%3ACapture_%26_Hold_Setup
- Faction Creation: https://community.bistudio.com/wiki/Arma_Reforger%3AFaction_Creation
- Server Config: https://community.bistudio.com/wiki/Arma_Reforger%3AServer_Config
- Startup Parameters: https://community.bistudio.com/wiki/Arma_Reforger%3AStartup_Parameters
- Diag Menu: https://community.bistudio.com/wiki/Arma_Reforger%3ADiag_Menu
- Mod Project Setup: https://community.bistudio.com/wiki/Arma_Reforger%3AMod_Project_Setup
- Mod Publishing Process: https://community.bistudio.com/wiki/Arma_Reforger%3AMod_Publishing_Process
- 1.7 Partisan Update: https://reforger.armaplatform.com/news/partisan-update
- 1.7.0.41 Changelog: https://reforger.armaplatform.com/news/changelog-may-28-2026
- 1.7.0.49 Update: https://reforger.armaplatform.com/news/update-june-9-2026
- 1.7.0.54 Update: https://reforger.armaplatform.com/news/update-june-24-2026

### Video / transcript sources

- Official Game Master scenario tutorial: https://www.youtube.com/watch?v=pcFa_z-W0eM
- Official Game Master transcript mirror used for extraction: https://ytscribe.com/v/pcFa_z-W0eM
- UselessFodder complete mission tutorial: https://www.youtube.com/watch?v=WNL_oFhlmLU
- TPM Tactical Conflict tutorial: https://www.youtube.com/watch?v=Zji4Jlfg7lQ
- Learning Enfusion Scenario Framework world setup: https://www.youtube.com/watch?v=Pnson-oICsM
- TPM Tactical simple Conflict world: https://www.youtube.com/watch?v=kFw9t_q7OrQ
- Copy/create vanilla Conflict variant tutorial: https://www.youtube.com/watch?v=ZYn6pOeGkoQ
- Game Master save/upload tutorial: https://www.youtube.com/watch?v=BN5gqHEz6YU
- Bohemia Modding Boot Camp introduction: https://www.youtube.com/watch?v=Fgl_mAHReP4

### Community/forum sources

- Bohemia forum co-op setup tutorial: https://forums.bohemia.net/forums/topic/287110-tutorial-how-to-setup-a-coop-mission/
- Bohemia forum Scenario Framework tutorial discussion: https://forums.bohemia.net/forums/topic/282231-new-youtube-scenario-framework-tutorials/
- Steam discussion: World Editor vs mission editor expectations: https://steamcommunity.com/app/1874880/discussions/0/693121929170741553/
- Steam discussion: Mission editor expectations: https://steamcommunity.com/app/1874880/discussions/0/4039227870124994696/

---

## 16. Next useful expansion targets

The guide is now shaped as a practical handbook. The most valuable next passes are not "make it longer"; they are targeted expansions where exact Workbench field names and screenshots would remove guesswork:

1. Dedicated screenshots for Game Mode Setup, mission header, respawn logic, faction manager, loadout manager, spawn point map descriptor, and publishing.
2. A verified 1.7 Conflict manager/base setup section built from direct Workbench inspection.
3. A verified Scenario Framework task recipe: area entry task, destroy object task, move/extract task, and end mission task.
4. A dedicated server config recipe with example JSON for a published custom scenario.
5. A compact "first co-op mission in 30 minutes" recipe using current 1.7 Workbench names.
