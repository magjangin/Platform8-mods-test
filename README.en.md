[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> This is a translation of the Korean README. Linked documents are written in Korean.

# Platform 8 - All-in-One Master Mod (UE4SS)

[![Game](https://img.shields.io/badge/Game-Platform_8_(8번_승강장)-orange.svg)](https://store.steampowered.com/app/2903560/)
[![Engine](https://img.shields.io/badge/Engine-Unreal_Engine_5.2-313131.svg?logo=unrealengine)](https://www.unrealengine.com/)
[![Framework](https://img.shields.io/badge/Modding_Framework-UE4SS_v3.0+-blue.svg)](https://github.com/UE4SS-RE/RE-UE4SS)
[![Script](https://img.shields.io/badge/Language-Lua-000080.svg?logo=lua)](https://www.lua.org/)
[![Version](https://img.shields.io/badge/Mod_Version-v1.0-brightgreen.svg)]()

An all-in-one UE4SS cheat and save management mod for ***Platform 8***, KOTAKE CREATE's game about spotting anomalies on a train.

It rebuilds the same set of features as the [The Exit 8 Master Mod](https://github.com/magjangin/the-exit-8-mods-test) (instant-arrival cheat / full save reset / anomaly HUD / movement speed) to fit Platform 8's train structure, and adds a **scare level filter** that filters out frightening anomalies.

---

## 📌 Key features

### 1. Arrive at Platform 8 instantly with a single key press
* **Hotkey**: **`F8`** or the number key **`8`**
* Sets the station progress to just before 八番 (L8), then runs the game's own "next station" handling. The train **stops at 八番 platform**; when the doors open, get off to clear the game.
* On activation, it clears the anomaly in the current car, and keeps clearing new anomalies until you arrive.
* Clears, endings and achievements are handled by the game as usual.

### 2. 🧭 Real-time anomaly HUD at the top left of the screen (with how to handle each one)
* From **零山 (L0)**, where the game starts, to **八番 (L8)**, it always shows the next station's name and the state of the current car.
* Unlike The Exit 8, in Platform 8 you **cannot go back**, and each anomaly is handled differently. The HUD tells you the **anomaly name + how to handle it**.
  * 🔵 Normal car: `[다음 역 一ヶ崎(L1)] 이상현상 없음 (정상 칸) >> 안전합니다. 다음 칸으로 계속 진행하세요!` ("[Next station 一ヶ崎(L1)] No anomaly (normal car) >> Safe. Keep going to the next car!")
  * 🟠 Find/act: `[다음 역 零山(L0)] [★ 신규 이변 스폰! ★] [숨은 이변] 'ZONE' 큰 눈 광고 >> 대처법: 큰 눈 광고를 찾아 원래대로 돌아올 때까지 바라보세요` ("[Next station 零山(L0)] [★ New anomaly spawned! ★] [Hidden anomaly] 'ZONE' giant eye ad >> How to handle: find the giant eye ad and watch it until it returns to normal")
  * 🔴 Game-over risk: `... 문 앞의 소녀 (무궁화 꽃이 피었습니다) >> 대처법: 어두울 때만 움직이고 밝으면 멈추세요 (틀리면 게임오버)` ("... Girl at the door (Red Light, Green Light) >> How to handle: move only when it is dark and stop when it is bright (a mistake means game over)")
  * 🟡 Harmless: `... 모든 출입문이 열림 >> 대처법: 무시하고 다음 칸 문으로 걸어가세요` ("... All doors open >> How to handle: ignore it and walk to the door to the next car")
  * 🟢 Arrival: `[八番(L8) 도착] ★ 8번 승강장 도착 ★ >> 탈출 성공! 문이 열리면 열차에서 내리세요!` ("[Arrived at 八番(L8)] ★ Arrived at Platform 8 ★ >> Escape successful! Get off the train when the doors open!")
* Anomalies are drawn the moment you move to another car, so they are shown about 2 seconds before the game turns the anomaly on.
* It is drawn as a UMG widget, so it works in Shipping builds too, and both Hangul and the kanji of station names are displayed.
* **HUD on/off**: **`F9`**

### 3. 😌 Scare level filter (turn off frightening anomalies)
* Assigns a scare level (1–3) to each of the 31 anomalies, and anything scarier than **`MaxScareLevel`** never appears at all.

| `MaxScareLevel` | Anomalies that appear | Removed |
| :---: | :---: | :--- |
| **3** | 31 (original game) | None |
| **2** (default) | 18 | 13 chasing, jump-scare and game-over anomalies (2 mannequins, the Red Light, Green Light girl, ghost, invisible presence, headless/faceless men, "Don't look back", "Please open", giant hand, crowd, flooding, blackout) |
| **1** | 8 | The 13 above + 10 eerie-looking ones (person and giant face outside the window, bloodstains, mannequins in the seats, red lighting, etc.) |

* Independently of the level, you can also remove individual anomalies by listing their tags in `ExcludedAnomalies`.
* Excluded anomalies are treated in the game as "anomalies already found" (counted in the number found at the ending).

### 4. Full reset of save and unlock data (Clean Vanilla Reset)
* **Automatic (`AutoReset = true`)**: Every time you start the game, the save is reset to a vanilla new-game state.
  * `Clear`, `AllAno`, `AnomalyEncount` = `false`
  * Restores all 31 anomalies to the not-found list, restores the 12 hard anomalies, step count 0
* **Manual reset**: **`F7`** during play
* If you want to keep your discovery records, set `AutoReset = false`.

### 5. Player movement speed multiplier
* `MoveSpeedMultiplier` (2.0x by default). Applies to walking, running and crouching, and is left alone while you are sitting in a seat.

---

## ⌨️ Hotkeys (Default Hotkeys)

| Hotkey | Function | Description |
| :--- | :--- | :--- |
| **`F8`** or **`8`** | **Arrive at Platform 8 instantly** | Sets station progress to just before 八番 and runs the next-station handling → the train stops at 八番 |
| **`F7`** | **Manual full save reset** | Resets discovery records and clear state to a new game (31 anomalies not found) |
| **`F9`** | **Toggle anomaly HUD** | Turns the top-left HUD (next station / anomaly / how to handle) on/off |

> 💡 You can change the hotkeys and options in [`Platform8_MasterMod/Scripts/config.lua`](Platform8_MasterMod/Scripts/config.lua).

---

## 🛠️ How to install and apply (Installation)

### 1. Prerequisites
1. Install ***Platform 8*** on Steam.
2. Install the latest [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases) release (x64) in the folder containing the game executable.
   * Install path: `<게임설치경로>\Platform8\Binaries\Win64\` (`<게임설치경로>` = game installation folder)
   * (`dwmapi.dll`, the `ue4ss\` folder and so on must be located here. The game executable is named `Exit8-Win64-Shipping.exe`.)

### 2. Place the mod files
Copy the whole `Platform8_MasterMod` folder from this repository into the UE4SS mods path.

```plaintext
<game installation folder>\Platform8\Binaries\Win64\ue4ss\Mods\Platform8_MasterMod\
├── enabled.txt
├── README.md
└── Scripts/
    ├── config.lua
    ├── main.lua
    └── platform8/
        ├── anomaly_db.lua
        ├── game.lua
        ├── hud.lua
        ├── player.lua
        ├── tracker.lua
        └── util.lua
```

### 3. Enable the mod (mods.txt)
In `<게임설치경로>\Platform8\Binaries\Win64\ue4ss\Mods\mods.txt`, add the following line above `Keybinds : 1`.

```ini
Platform8_MasterMod : 1
```

---

## ⚙️ Detailed configuration (`config.lua`)

```lua
local Config = {
    AutoReset = true,                    -- Reset the save to a new-game state when the game starts
    AutoPlatform8OnStart = false,        -- Send you to Platform 8 right after starting
    DisableAnomaliesAtPlatform8 = true,  -- Block anomalies after F8 until arrival

    ShowAnomalyHUD = true,               -- Top-left HUD
    HUD_Language = "KR",                 -- "KR": Korean, "EN": English
    HUD_PositionX = 25,
    HUD_PositionY = 25,
    HUD_TitleFontSize = 20,
    HUD_AdviceFontSize = 15,
    HUD_FontHints = {},                  -- Leave empty to use the engine's default font (includes Hangul)

    MoveSpeedMultiplier = 2.0,           -- Movement speed multiplier

    MaxScareLevel = 2,                   -- Scare level filter (1: 8 mild ones / 2: 18 / 3: all)
    ExcludedAnomalies = {},              -- Tags of anomalies to remove individually (see the comments in config.lua for the list)

    Key_Platform8 = "F8",
    Key_Platform8_Alt = "EIGHT",
    Key_ManualReset = "F7",
    Key_ToggleHUD = "F9",

    TickIntervalMs = 150,                -- Guardian/HUD update interval (milliseconds)
    DebugLogging = true                  -- Detailed log in UE4SS.log
}
```

---

## 🚃 The 31 anomalies (tag / scare level / how to handle)

| Level | Tag | Anomaly | How to handle |
| :---: | :--- | :--- | :--- |
| 3 | `Human.ChaseDoor` | Headless man at the door | Open the door quickly before he turns around |
| 3 | `KeepEye` | Mannequin by the side door ("Don't look away") | Keep your eyes on it, walk over and open the door |
| 3 | `KeepEye.Light` | Mannequin by the far door (flickering lights) | Run through while it is bright |
| 3 | `GirlDaruma` | Girl at the door (Red Light, Green Light) | Move only when it is dark |
| 3 | `GhostWalk` | The door to the next car won't open | Look at the opposite door and dodge, then touch the door again |
| 3 | `Invisible` | The door opens by itself, with breathing | Wait until the door closes by itself |
| 3 | `LookBack` | Breathing and footsteps behind you ("Don't look back") | Keep looking ahead and move on |
| 3 | `DonotLook` | Faceless man at the door ("Don't look") | Move on without letting him into your view |
| 3 | `DoorConnectVoice` | A "Please open" voice | Wait at the door until the voice goes away |
| 3 | `Arm` | Giant hand attack | Run while avoiding the area in front of the side doors |
| 3 | `Crowd` | The car is packed with passengers | Pass through without bumping into anyone |
| 3 | `Water` | The car floods | Run to the next car |
| 3 | `RoomDark` | Blackout + the front door disappears | Go to the side where there is nothing |
| 2 | `AnomalySeek.Ghost` | Headless person outside the window (hidden anomaly) | Find it and watch until it disappears |
| 2 | `AnomalySeek.AdEye` | 'ZONE' giant eye ad (hidden anomaly) | Watch it until it returns to normal |
| 2 | `AnomalySeek.AdTRPG` | TRPG ad with painted-over eyes (hidden anomaly) | Find it and keep looking at it |
| 2 | `Girl` | Girl standing in the middle of the car | Look around outside the windows to find her |
| 2 | `Sit` | Mannequins filling the seats | Touch the door once, then sit in the empty seat |
| 2 | `Face` | A giant peers in from outside the window | Ignore it and move on |
| 2 | `Hand` | Red handprints | Ignore them and move on |
| 2 | `Red` | The whole car turns red | Ignore it and move on |
| 2 | `Glass` | The windows break | Ignore it and move on |
| 2 | `FogStation` | Foggy station ("Don't get off") | Don't get off; wait |
| 1 | `AnomalySeek.AdKuuki` | 'Minna no Kuuki Yomi' ad (hidden anomaly) | Find it and keep looking at it |
| 1 | `AnomalySeek.AdNeko` | Neko-Azarashi pharmacy ad (hidden anomaly) | Find it and keep looking at it |
| 1 | `DoorPassword` | '8→ 9← 4→' marking on the floor | Touch the doors in the order shown |
| 1 | `Tilte` | The whole car tilts | Time your moves and move on |
| 1 | `Human.Photo` | Man pointing a camera at you | Do nothing and move on |
| 1 | `DoorConnectMove` | The door opens slightly and closes | Do nothing and move on |
| 1 | `Handrail` | Swaying hand straps | Ignore them and move on |
| 1 | `DoorExitOpen` | All doors open | Ignore it and go to the door to the next car |

> The ways to handle each anomaly come from mapping the [game8.jp anomaly list](https://game8.jp/platform8/613017) to the game's tags. `GhostWalk` and `Invisible` were matched by guessing from their names and sound effect assets, so if they don't match what you see on screen, swap the two entries in [`anomaly_db.lua`](Platform8_MasterMod/Scripts/platform8/anomaly_db.lua).

---

## 🔍 Technical analysis (game structure measured with UE4SS)

| Target | Class / member | Meaning |
| :--- | :--- | :--- |
| Station progress | `PlayerState_Platform8_C.CountNumber` / `Max = 9` | 0–8 = "next station L0–L8", 9 = arrived at 八番 |
| Progress increment | `PlayerState_Platform8_C.SetCount(Add)`, `Move 0 Station()` | Increment clamped to 0–Max / reset to 0 |
| Next station | `BP_Train_C.MoveNextStation()` | Progress +1, updates the station sign; on reaching Max, `TrainStop(Clear)` + `Goal()` |
| Current car | `PlayerState_Platform8_C.CurrentTrain` | Three train cars (`BP_Train_C`) are placed in rotation |
| Anomaly | `BP_AnomalyManager_C` | Tag drawn when moving to another car → `CurrentAnomalyComp`/`CurrentAnomalyTag`, `Anomaly Active` about 2 seconds later |
| Anomaly clearing | `BP_AnomalyManager_C."Deactive Current Anomaly"` | The game also calls this when you move to another car |
| Draw order | Save `Not Found Anomaly` → `GameInstance.UseTag` / `UseTag_ChangeMana` | Anomalies you haven't seen come first. The filter removes tags from all four lists (+`Hard Anomaly`) |
| Save | `GameInstance_Platform8_C."Save Game"` (`Save_Game_C`) | `Clear`, `AllAno`, `AnomalyEncount`, `Not Found/Hard/All Anomaly` |
| Station names | `ST_Station` string table | 零山, 一ヶ崎, ニノ塚, 三挫, 四蝸川, 五ッ原, 六下, 七和多, 八番 |

### Q. Why can't the mod for The Exit 8 be used as-is?
1. The executable name (`Exit8-Win64-Shipping.exe`) and some assets reuse The Exit 8 codebase as-is, but the corridor (`BP_PathBP1`) has been replaced by a train (`BP_Train`), and the anomaly manager has changed to `BP_AnomalyManager`.
2. In The Exit 8 the rule is "if there's an anomaly, turn back", but in Platform 8 **the connecting door you came through is locked**, so you can't go back, and each anomaly is handled differently.
3. The station number is managed by `PlayerState.CountNumber` instead of a corridor number, and the moment it reaches the maximum (9), the train stops at 八番.

### Q. Why is the HUD UMG, and how is Hangul displayed?
1. In a Shipping build, on-screen output from `PrintString` is compiled out, and the HUD class doesn't implement `ReceiveDrawHUD` in BP either.
2. So a `UserWidget` + `WidgetTree` is built directly at runtime and attached to the viewport.
3. The game fonts (NotoSansJP, Jupiteroid, Exo2, etc.) have no Hangul, so Hangul is drawn with DroidSansFallback from the engine's default Roboto composite font.

---

## 📂 Project structure

```
Platform8-mods-test/
├── .gitignore
├── README.md                          # Overall guide to the repository (this file)
└── Platform8_MasterMod/               # Mod package to install with UE4SS
    ├── enabled.txt                    # UE4SS mod enable flag
    ├── README.md                      # Detailed mod description
    └── Scripts/
        ├── config.lua                 # Mod settings file
        ├── main.lua                   # Entry point: loads settings, wires up hotkeys/hooks/tick loop
        └── platform8/
            ├── util.lua               # Logging, safe property/function access
            ├── game.lua               # Save reset, Platform 8 warp, anomaly removal/filter, reading train state
            ├── anomaly_db.lua         # Anomaly tag → name / how to handle / scare level
            ├── tracker.lua            # Anomaly detection → HUD text/color
            ├── hud.lua                # UMG overlay widget
            └── player.lua             # Player movement speed multiplier
```

---

## 📜 License and notes

* This project was made for personal modding research and testing.
* The copyright of the original game belongs to its creator, **KOTAKE CREATE**.
