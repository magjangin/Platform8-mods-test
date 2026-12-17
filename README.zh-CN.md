[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> 本文是韩文 README 的翻译。链接的文档均为韩文。

# 8号站台 (Platform 8) - 综合大师模组 (UE4SS)

[![Game](https://img.shields.io/badge/Game-Platform_8_(8번_승강장)-orange.svg)](https://store.steampowered.com/app/2903560/)
[![Engine](https://img.shields.io/badge/Engine-Unreal_Engine_5.2-313131.svg?logo=unrealengine)](https://www.unrealengine.com/)
[![Framework](https://img.shields.io/badge/Modding_Framework-UE4SS_v3.0+-blue.svg)](https://github.com/UE4SS-RE/RE-UE4SS)
[![Script](https://img.shields.io/badge/Language-Lua-000080.svg?logo=lua)](https://www.lua.org/)
[![Version](https://img.shields.io/badge/Mod_Version-v1.0-brightgreen.svg)]()

这是为 KOTAKE CREATE 的列车找异变游戏 **《8号站台（Platform 8）》** 制作的 UE4SS 综合作弊与存档管理模组。

它按照与 [8号出口大师模组](https://github.com/magjangin/the-exit-8-mods-test) 相同的构成（立即到达作弊 / 存档完全初始化 / 异变 HUD / 移动速度），针对 8号站台的列车结构重新制作，并新增了可以过滤掉恐怖异变的 **恐怖等级过滤器**。

---

## 📌 主要功能

### 1. 只需按一次键即可立即到达 8号站台
* **快捷键**：**`F8`** 或键盘数字键 **`8`**
* 先把车站进度调到八番（L8）的前一站，再执行游戏自身的“下一站”处理。列车会 **停靠在八番站台**，车门打开后下车即可通关。
* 触发时会解除当前车厢的异变，并在到达之前持续解除新出现的异变。
* 通关、结局和成就由游戏按原本的方式处理。

### 2. 🧭 屏幕左上角的实时异变 HUD（应对方法提示）
* 从游戏开始的 **零山（L0）** 到 **八番（L8）**，始终显示下一站的站名和当前车厢的状态。
* 8号站台与 8号出口不同，**无法往回走**，而且每种异变的应对方法都不一样。HUD 会告诉你 **异变名称 + 应对方法**。
  * 🔵 正常车厢：`[다음 역 一ヶ崎(L1)] 이상현상 없음 (정상 칸) >> 안전합니다. 다음 칸으로 계속 진행하세요!`（“[下一站 一ヶ崎(L1)] 无异变（正常车厢） >> 安全。请继续前往下一节车厢！”）
  * 🟠 寻找/行动：`[다음 역 零山(L0)] [★ 신규 이변 스폰! ★] [숨은 이변] 'ZONE' 큰 눈 광고 >> 대처법: 큰 눈 광고를 찾아 원래대로 돌아올 때까지 바라보세요`（“[下一站 零山(L0)] [★ 新异变出现！ ★] [隐藏异变] 'ZONE' 大眼睛广告 >> 应对方法：找到大眼睛广告，一直注视直到它恢复原样”）
  * 🔴 有游戏结束风险：`... 문 앞의 소녀 (무궁화 꽃이 피었습니다) >> 대처법: 어두울 때만 움직이고 밝으면 멈추세요 (틀리면 게임오버)`（“... 门前的少女（一二三木头人） >> 应对方法：只在黑暗时移动，亮起时停下（做错则游戏结束）”）
  * 🟡 无害：`... 모든 출입문이 열림 >> 대처법: 무시하고 다음 칸 문으로 걸어가세요`（“... 所有车门都打开了 >> 应对方法：无视它，走向通往下一节车厢的门”）
  * 🟢 到达：`[八番(L8) 도착] ★ 8번 승강장 도착 ★ >> 탈출 성공! 문이 열리면 열차에서 내리세요!`（“[到达八番(L8)] ★ 到达 8号站台 ★ >> 逃脱成功！车门打开后请下车！”）
* 异变在移动到另一节车厢的瞬间就会抽选，因此会在游戏启用异变前约 2 秒提前显示。
* 使用 UMG 控件绘制，因此在 Shipping 构建中也能运行，韩文和站名中的汉字都能正常显示。
* **HUD 开/关**：**`F9`**

### 3. 😌 恐怖等级过滤器（关闭恐怖的异变）
* 为 31 种异变设定恐怖等级（1～3），比 **`MaxScareLevel`** 更恐怖的异变完全不会出现。

| `MaxScareLevel` | 会出现的异变 | 被排除的异变 |
| :---: | :---: | :--- |
| **3** | 31 种（原版游戏） | 无 |
| **2**（默认） | 18 种 | 追赶、突然跳出、导致游戏结束的 13 种（2 种人体模型、一二三木头人少女、幽灵、透明存在、无头/无脸大叔、不要回头、“请开门”、巨人之手、人群、进水、停电） |
| **1** | 8 种 | 上述 13 种 + 外观诡异的 10 种（窗外的人和巨人的脸、血迹、座位上的人体模型、红色灯光等） |

* 除了等级之外，也可以在 `ExcludedAnomalies` 中写入标签来单独排除。
* 被排除的异变在游戏中会被视为“已发现的异变”（计入结局时的发现数量）。

### 4. 存档与解锁数据完全初始化（Clean Vanilla Reset）
* **自动执行（`AutoReset = true`）**：每次启动游戏时，都会把存档恢复为原版新游戏状态。
  * `Clear`、`AllAno`、`AnomalyEncount` = `false`
  * 把全部 31 种异变恢复到未发现列表，恢复 12 种困难异变，步数归 0
* **手动初始化**：游戏过程中按 **`F7`**
* 如果想保留发现记录，请设置 `AutoReset = false`。

### 5. 玩家移动速度倍率
* `MoveSpeedMultiplier`（默认设置为 2.0 倍）。适用于行走/奔跑/蹲下，坐在座位上时不做改动。

---

## ⌨️ 快捷键说明（Default Hotkeys）

| 快捷键 | 功能名称 | 说明 |
| :--- | :--- | :--- |
| **`F8`** 或 **`8`** | **立即到达 8号站台** | 把车站进度调到八番的前一站并执行下一站处理 → 列车停靠在八番 |
| **`F7`** | **手动完全初始化存档** | 把发现记录/通关状态重置为新游戏（未发现 31 种） |
| **`F9`** | **切换异变 HUD** | 左上角 HUD（下一站 / 异变 / 应对方法）开/关 |

> 💡 快捷键和选项可以在 [`Platform8_MasterMod/Scripts/config.lua`](Platform8_MasterMod/Scripts/config.lua) 中修改。

---

## 🛠️ 安装与使用方法（Installation）

### 1. 前置要求
1. 在 Steam 上安装 **《8号站台（Platform 8）》**。
2. 将 [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases) 的最新版本（x64）安装到游戏可执行文件所在的文件夹。
   * 安装路径：`<게임설치경로>\Platform8\Binaries\Win64\`（`<게임설치경로>` = 游戏安装目录）
   * （`dwmapi.dll`、`ue4ss\` 文件夹等必须位于此处。游戏可执行文件名为 `Exit8-Win64-Shipping.exe`）

### 2. 放置模组文件
将本仓库中的 `Platform8_MasterMod` 文件夹整个复制到 UE4SS 的模组路径中。

```plaintext
<游戏安装目录>\Platform8\Binaries\Win64\ue4ss\Mods\Platform8_MasterMod\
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

### 3. 启用模组（mods.txt）
在 `<게임설치경로>\Platform8\Binaries\Win64\ue4ss\Mods\mods.txt` 中 `Keybinds : 1` 的上方添加下面这一行。

```ini
Platform8_MasterMod : 1
```

---

## ⚙️ 详细配置（`config.lua`）

```lua
local Config = {
    AutoReset = true,                    -- 游戏启动时将存档初始化为新游戏状态
    AutoPlatform8OnStart = false,        -- 一开始就送到 8号站台
    DisableAnomaliesAtPlatform8 = true,  -- 触发 F8 后到达之前屏蔽异变

    ShowAnomalyHUD = true,               -- 左上角 HUD
    HUD_Language = "KR",                 -- "KR"：韩语，"EN"：英语
    HUD_PositionX = 25,
    HUD_PositionY = 25,
    HUD_TitleFontSize = 20,
    HUD_AdviceFontSize = 15,
    HUD_FontHints = {},                  -- 留空则使用引擎默认字体（包含韩文）

    MoveSpeedMultiplier = 2.0,           -- 移动速度倍率

    MaxScareLevel = 2,                   -- 恐怖等级过滤器（1：温和的 8 种 / 2：18 种 / 3：全部）
    ExcludedAnomalies = {},              -- 要单独排除的异变标签（列表见 config.lua 中的注释）

    Key_Platform8 = "F8",
    Key_Platform8_Alt = "EIGHT",
    Key_ManualReset = "F7",
    Key_ToggleHUD = "F9",

    TickIntervalMs = 150,                -- 守护/HUD 刷新间隔（毫秒）
    DebugLogging = true                  -- UE4SS.log 详细日志
}
```

---

## 🚃 31 种异变（标签 / 恐怖等级 / 应对方法）

| 等级 | 标签 | 异变 | 应对方法 |
| :---: | :--- | :--- | :--- |
| 3 | `Human.ChaseDoor` | 门前的无头大叔 | 在他回头之前迅速开门 |
| 3 | `KeepEye` | 侧门前的人体模型（“不要移开视线”） | 视线不离开它，走过去开门 |
| 3 | `KeepEye.Light` | 里侧门前的人体模型（灯光闪烁） | 亮的时候跑过去 |
| 3 | `GirlDaruma` | 门前的少女（一二三木头人） | 只在黑暗时移动 |
| 3 | `GhostWalk` | 通往下一节车厢的门打不开 | 看向对面的门并躲开，然后再次触碰车门 |
| 3 | `Invisible` | 门自己打开并传来呼吸声 | 等到门自己关上 |
| 3 | `LookBack` | 身后传来呼吸声和脚步声（“不要回头”） | 只看前方继续前进 |
| 3 | `DonotLook` | 门前的无脸大叔（“不要看”） | 不让他进入视野，继续前进 |
| 3 | `DoorConnectVoice` | “请开门”的声音 | 在门前等到声音消失 |
| 3 | `Arm` | 巨人之手的攻击 | 避开侧门前方奔跑 |
| 3 | `Crowd` | 车厢挤满乘客 | 不碰到乘客地穿过去 |
| 3 | `Water` | 车厢进水 | 跑到下一节车厢 |
| 3 | `RoomDark` | 停电 + 前方的门消失 | 走向旁边什么都没有的一侧 |
| 2 | `AnomalySeek.Ghost` | 窗外的无头人（隐藏异变） | 找到它并一直注视直到消失 |
| 2 | `AnomalySeek.AdEye` | 'ZONE' 大眼睛广告（隐藏异变） | 一直注视直到恢复原样 |
| 2 | `AnomalySeek.AdTRPG` | 眼睛被涂黑的 TRPG 广告（隐藏异变） | 找到后持续注视 |
| 2 | `Girl` | 站在车厢正中央的少女 | 环顾窗外寻找 |
| 2 | `Sit` | 坐满座位的人体模型 | 触碰一次车门后坐到空位上 |
| 2 | `Face` | 巨人从窗外往里看 | 无视并继续前进 |
| 2 | `Hand` | 红色手印 | 无视并继续前进 |
| 2 | `Red` | 整节车厢变红 | 无视并继续前进 |
| 2 | `Glass` | 车窗玻璃破裂 | 无视并继续前进 |
| 2 | `FogStation` | 被雾笼罩的车站（“不要下车”） | 不要下车，等待 |
| 1 | `AnomalySeek.AdKuuki` | 《大家一起察言观色》广告（隐藏异变） | 找到后持续注视 |
| 1 | `AnomalySeek.AdNeko` | 猫海豹药局广告（隐藏异变） | 找到后持续注视 |
| 1 | `DoorPassword` | 地板上的“8→ 9← 4→”标记 | 按标记的顺序触碰车门 |
| 1 | `Tilte` | 整节车厢倾斜 | 看准时机前进 |
| 1 | `Human.Photo` | 拿着相机对着你的大叔 | 什么都不做，继续前进 |
| 1 | `DoorConnectMove` | 门微微打开又关上 | 什么都不做，继续前进 |
| 1 | `Handrail` | 摇晃的吊环 | 无视并继续前进 |
| 1 | `DoorExitOpen` | 所有车门都打开了 | 无视，走向通往下一节车厢的门 |

> 应对方法是把 [game8.jp 的异变列表](https://game8.jp/platform8/613017) 与游戏标签对应整理而成的。`GhostWalk` 和 `Invisible` 是根据名称和音效资源推测对应的，如果与实际画面不符，在 [`anomaly_db.lua`](Platform8_MasterMod/Scripts/platform8/anomaly_db.lua) 中把这两项互换即可。

---

## 🔍 技术分析（用 UE4SS 实测的游戏结构）

| 对象 | 类 / 成员 | 含义 |
| :--- | :--- | :--- |
| 车站进度 | `PlayerState_Platform8_C.CountNumber` / `Max = 9` | 0～8 =“下一站 L0～L8”，9 = 到达八番 |
| 进度累加 | `PlayerState_Platform8_C.SetCount(Add)`、`Move 0 Station()` | 限制在 0～Max 范围内的累加 / 重置为 0 |
| 下一站 | `BP_Train_C.MoveNextStation()` | 进度 +1，更新站牌，达到 Max 时执行 `TrainStop(Clear)` + `Goal()` |
| 当前车厢 | `PlayerState_Platform8_C.CurrentTrain` | 3 节车厢（`BP_Train_C`）循环排列 |
| 异变 | `BP_AnomalyManager_C` | 移动车厢时抽选标签 → `CurrentAnomalyComp`/`CurrentAnomalyTag`，约 2 秒后 `Anomaly Active` |
| 解除异变 | `BP_AnomalyManager_C."Deactive Current Anomaly"` | 移动车厢时游戏本身也会调用 |
| 抽选顺序 | 存档 `Not Found Anomaly` → `GameInstance.UseTag` / `UseTag_ChangeMana` | 优先出现未见过的异变。过滤器会从全部四个列表（+`Hard Anomaly`）中移除 |
| 存档 | `GameInstance_Platform8_C."Save Game"`（`Save_Game_C`） | `Clear`、`AllAno`、`AnomalyEncount`、`Not Found/Hard/All Anomaly` |
| 站名 | `ST_Station` 字符串表 | 零山、一ヶ崎、ニノ塚、三挫、四蝸川、五ッ原、六下、七和多、八番 |

### Q. 为什么不能直接使用 8号出口的模组？
1. 可执行文件名（`Exit8-Win64-Shipping.exe`）和部分资源直接沿用了 8号出口的代码库，但走廊（`BP_PathBP1`）换成了列车（`BP_Train`），异变管理器也换成了 `BP_AnomalyManager`。
2. 8号出口的规则是“有异变就掉头”，而 8号站台 **走过的连接门会被锁上**，无法往回走，而且每种异变的应对方法都不同。
3. 车站编号不是用走廊编号，而是用 `PlayerState.CountNumber` 管理，达到最大值（9）的瞬间列车就会停靠在八番。

### Q. HUD 为什么用 UMG，韩文又是怎么显示的？
1. 由于是 Shipping 构建，`PrintString` 的屏幕输出在编译时被排除，HUD 类在 BP 中也没有实现 `ReceiveDrawHUD`。
2. 因此在运行时直接创建 `UserWidget` + `WidgetTree`，并添加到视口中。
3. 游戏字体（NotoSansJP、Jupiteroid、Exo2 等）中没有韩文，所以使用引擎默认 Roboto 复合字体中的 DroidSansFallback 来绘制韩文。

---

## 📂 项目结构

```
Platform8-mods-test/
├── .gitignore
├── README.md                          # 仓库总说明（本文件）
└── Platform8_MasterMod/               # 用于 UE4SS 的模组包
    ├── enabled.txt                    # UE4SS 模组启用标志
    ├── README.md                      # 模组详细说明
    └── Scripts/
        ├── config.lua                 # 模组配置文件
        ├── main.lua                   # 入口：加载配置，连接快捷键/Hook/Tick 循环
        └── platform8/
            ├── util.lua               # 日志，安全的属性/函数访问
            ├── game.lua               # 存档重置，应用 8号站台，异变移除/过滤，读取列车状态
            ├── anomaly_db.lua         # 异变标签 → 名称 / 应对方法 / 恐怖等级
            ├── tracker.lua            # 异变检测 → HUD 文案/颜色
            ├── hud.lua                # UMG 叠加层控件
            └── player.lua             # 玩家移动速度倍率
```

---

## 📜 许可与注意事项

* 本项目是出于个人模组研究和测试目的而制作的。
* 原版游戏的著作权归原作者 **KOTAKE CREATE** 所有。
