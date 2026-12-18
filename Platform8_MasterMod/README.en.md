[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> This is a translation of the Korean document.

# Platform 8 - Full Save Reset & Instant Platform 8 Cheat Mod
**Platform8 MasterMod (v1.0 - UMG Anomaly HUD & Instant Platform 8)**

This mod adapts `Exit8_MasterMod` from *The Exit 8* to match the structure of *Platform 8*.
Both games share the same engine codebase (even the executable is named `Exit8-Win64-Shipping.exe`), but in *Platform 8* you move through train cars instead of corridors, with different class/variable names and rules.

---

## 1. Differences from The Exit 8 (Game Rules)

* **You cannot go back.** Connecting doors behind you lock. Unlike *The Exit 8*, the rule is not "U-turn if there is an anomaly."
* Each anomaly has a **specific way to handle it** (find the hidden ad and keep looking at it, touch doors in order for `8→ 9← 4→`, run through floods, walk past harmless anomalies normally, etc.).
* Handling an anomaly incorrectly triggers a Game Over → returning you to the starting station (零山, L0).
* Each car cleared properly advances one station, and after **L0 → … → 八番(L8)** the train stops at Platform 8 (八番).

The HUD matches these rules by showing **current anomaly name + how to handle it**.

---

## 2. Key Mod Features

### [Feature 1] 1-Press Instant Arrival at Platform 8
* **Hotkey**: **`F8`** or number key **`8`**
* Sets the station counter (`PlayerState.CountNumber`) to right before 八番, then calls `BP_Train.MoveNextStation()` on the current car.
  When the count reaches the maximum (`9`), the game executes `Goal()` itself and **stops at Platform 8 (八番)**. Once the doors open, step off to clear.
* On activation, clears the anomaly in the current car and continuously suppresses new anomalies until arrival (`DisableAnomaliesAtPlatform8`).
* Even when arriving via cheat, stepping off the train runs the game's normal ending and achievement logic as usual.

### [Feature 2] Auto Full Save / Unlock Reset (No Key Press Needed)
* Automatically resets the save to a clean New Game state on game launch (`AutoReset = true`):
  * `Clear = false`, `AllAno = false`, `AnomalyEncount = false`
  * Restores all 31 `All Anomaly` entries to `Not Found Anomaly` (100% reset)
  * Restores the 12 `Hard Anomaly` entries (`GameInstance:Reset AnomalyArray()`), step count `0`
  * Saves to `Save.sav` via `SaveGameParam()`
* **Warning**: While enabled, discovered anomaly records are wiped every time you launch the game. To keep your progress, set `AutoReset = false` in `config.lua`.

### [Feature 3] Manual Full Save Reset Hotkey
* **Hotkey**: **`F7`** — Resets the save to a New Game state at any time during play (keeps current station progress intact).

### [Feature 4] Top-Left Real-Time Anomaly HUD
* **Hotkey**: **`F9`** (toggle HUD On/Off)
* UMG overlay widget. Because the game's font (`NotoSansJP`) lacks Hangul glyphs, it renders using the engine fallback fonts (`Roboto` + `DroidSansFallback`), supporting both Korean and station Kanji names.
* Display examples:
  * 🔵 Normal car: `[Next Station 一ヶ崎(L1)] No anomaly (Normal car) >> Safe. Continue to the next car!`
  * 🟠 Search/action anomaly: `[Next Station 零山(L0)] [★ NEW ANOMALY SPAWNED! ★] [Hidden Anomaly] 'ZONE' Big-Eye Ad >> Action: Find the big-eye ad and keep looking at it until it returns to normal`
  * 🔴 Dangerous anomaly: `... Mannequin in front of inner door (Flickering lights) >> Action: Sprint through while the lights are on (wrong move = Game Over)`
  * 🟡 Harmless anomaly: `... All train doors open >> Action: Ignore and walk to the next car's door`
  * 🟢 Approaching / Arriving at 八番: `[Arriving 八番(L8)] ★ Platform 8 Reached ★ >> Escape complete! Exit the train when the doors open!`
* Because anomalies are rolled the moment you enter a car (`CurrentAnomalyComp`), the HUD previews them ~2 seconds before the game activates the anomaly.

### [Feature 5] Player Movement Speed Multiplier
* `MoveSpeedMultiplier` (default `2.0`). Applies to walking, sprinting, and crouching; does not interfere while seated.

### [Feature 6] Scare Level Filter / Exclude Specific Anomalies
* **`MaxScareLevel`** (default `2`): Anomalies scarier than this level will never appear.
  * `3`: All anomalies enabled (vanilla game)
  * `2`: Excludes 13 chasing/jumpscare/Game-Over anomalies → only 18 appear (2 mannequins, Red Light Green Light girl, ghost, invisible entity, headless/faceless man, don't look back, "Please open", giant hand, crowd, flood, blackout)
  * `1`: Also excludes 10 eerie-appearance anomalies → only 8 mild anomalies appear (2 ads, password puzzle, tilting car, photo man, moving door/handle, open doors)
* **`ExcludedAnomalies`**: Additional tags to exclude regardless of scare level. All 31 tags, names, and scare levels are documented in `config.lua` comments.
* The game **draws from unseen anomalies (`Not Found Anomaly` in the save) first**, and once exhausted, draws from `GameInstance.UseTag` / `AnomalyManager.UseTag_ChangeMana`. The mod removes excluded tags from these lists and `Hard Anomaly` every 1 second.
* Consequently, excluded anomalies are treated in-game as **"already discovered anomalies"** (counted toward the discovery total at the ending).
* Verified: Leaving only 6 of 31 anomalies and rolling `SpawnAnomalyActor` 18 times produced only those 6 anomalies all 18 times (whereas filtering only the candidate list caused excluded anomalies to appear 17 out of 18 times due to unseen-list priority).

---

## 3. Installation & File Locations

1. Source workspace folder:
   `H:\ue4ss mod test\Platform8 mods test\Platform8_MasterMod`
2. Game installation directory:
   `H:\steam\steamapps\common\Platform8\Platform8\Binaries\Win64\ue4ss\Mods\Platform8_MasterMod`
3. Load order registration:
   `H:\steam\steamapps\common\Platform8\Platform8\Binaries\Win64\ue4ss\Mods\mods.txt` (`Platform8_MasterMod : 1`)
4. Logs: Check `[Platform8_MasterMod]` lines in `...\Binaries\Win64\ue4ss\UE4SS.log`
