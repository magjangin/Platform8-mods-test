[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> 本文档为韩语原版的翻译。

# 8号站台 (Platform 8) - 存档完全重置 & 一键直达8号站台作弊模组
**Platform8 MasterMod (v1.0 - UMG Anomaly HUD & Instant Platform 8)**

本模组是将《8号出口》的 `Exit8_MasterMod` 按《8号站台》结构重制的版本。
两款游戏使用相同的引擎代码库（连可执行文件名都是 `Exit8-Win64-Shipping.exe`），但《8号站台》走的是列车车厢而非走廊，类名/变量名与规则也有所不同。

---

## 1. 与《8号出口》的区别（游戏规则）

* **不能回头。** 走过的车厢连接门会锁定，不像《8号出口》那样“有异变就 U 型掉头”。
* 每种异变都有**固定的应对方法**（找到隐藏广告并持续注视、`8→ 9← 4→` 按顺序触碰车门、浸水时奔跑、无害异变直接通过等）。
* 应对错误会触发 Game Over → 回到起始站（零山, L0）。
* 每正确通过一节车厢便前进一站，在 **L0 → … → 八番(L8)** 之后再次前进即停靠八番站台。

HUD 会配合这套规则，显示**当前异变名称 + 应对方法**。

---

## 2. 模组主要功能

### [功能 1] 按键 1 次立即到达 8 号站台 (Instant Platform 8)
* **快捷键**：**`F8`** 或键盘数字键 **`8`**
* 将站点数（`PlayerState.CountNumber`）调整到八番前一刻后，调用当前车厢的 `BP_Train.MoveNextStation()`。
  当进度数达到最大值（9）时，游戏会自动执行 `Goal()` 并**停靠在八番站台**。车门打开后下车即可通关。
* 触发时会清除当前车厢的异变，并在抵达前持续拦截新异变（`DisableAnomaliesAtPlatform8`）。
* 即使通过作弊抵达，下车通关时仍会正常触发游戏的结局与成就处理。

### [功能 2] 无需按键的自动存档/解锁完全重置 (Auto Full Reset)
* 游戏启动时自动将存档还原为纯净的新游戏状态（`AutoReset = true`）：
  * `Clear = false`、`AllAno = false`、`AnomalyEncount = false`
  * 将 `All Anomaly`（31 种）100% 恢复为 `Not Found Anomaly`
  * 恢复 12 种 `Hard Anomaly`（`GameInstance:Reset AnomalyArray()`），步数归 0
  * 通过 `SaveGameParam()` 写入 `Save.sav`
* **注意**：保持开启时，每次启动游戏都会清空已发现的异变记录。若想保留记录，请在 `config.lua` 中设置 `AutoReset = false`。

### [功能 3] 手动完全重置存档快捷键
* **快捷键**：**`F7`** — 游玩过程中随时将存档重置为新游戏状态（保留当前站点进度）。

### [功能 4] 屏幕左上角异变实时 HUD
* **快捷键**：**`F9`**（切换 HUD 开/关）
* UMG 悬浮控件。由于游戏内置字体（NotoSansJP）不包含韩文，故采用引擎默认字体（Roboto + DroidSansFallback）绘制，可同时正常显示韩文与站名汉字。
* 显示示例：
  * 🔵 正常车厢：`[下一站 一ヶ崎(L1)] 无异变（正常车厢） >> 安全。请继续前往下一节车厢！`
  * 🟠 寻找/动作类异变：`[下一站 零山(L0)] [★ 发现新异变！ ★] [隐藏异变] 'ZONE' 大眼睛广告 >> 应对方法：找到大眼睛广告并持续注视直到其恢复原状`
  * 🔴 危险异变：`... 内侧门前的人偶模型（灯光闪烁） >> 应对方法：趁灯亮时跑过去（做错即 Game Over）`
  * 🟡 无害异变：`... 所有车门敞开 >> 应对方法：忽略并走向下一节车厢的门`
  * 🟢 临近 / 抵达八番：`[抵达 八番(L8)] ★ 抵达 8 号站台 ★ >> 逃脱成功！车门打开后请下车！`
* 异变在进入车厢的瞬间即会抽取（`CurrentAnomalyComp`），因此比游戏实际启用异变提前约 2 秒显示。

### [功能 5] 玩家移动速度倍率
* `MoveSpeedMultiplier`（默认 2.0）。对步行/奔跑/蹲伏全部生效，坐在座位上时不干预。

### [功能 6] 恐怖等级过滤 / 屏蔽特定异变
* **`MaxScareLevel`**（默认 2）：高于此等级的恐怖异变不会出现。
  * 3：全部出现（原版游戏）
  * 2：排除追逐·跳吓·Game Over 异变 13 种 → 仅出现 18 种（2 种人偶、木头人少女、幽灵、透明存在、无头/无脸大叔、不要回头、“请开门”、巨人之手、人群、浸水、停电）
  * 1：再排除诡异外观异变 10 种 → 仅出现温和的 8 种（2 种广告、密码解谜、车厢倾斜、照片大叔、门/把手晃动、车门打开）
* **`ExcludedAnomalies`**：无论恐怖等级如何，额外排除的标签。31 种标签与名称、恐怖等级见 `config.lua` 注释。
* 游戏会**优先从未见过的异变（存档 `Not Found Anomaly`）中抽取**，全部见过后才从 `GameInstance.UseTag` / `AnomalyManager.UseTag_ChangeMana` 中抽取。模组会每 1 秒从这些列表与 `Hard Anomaly` 中移除被排除的标签。
* 因此被排除的异变在游戏中会被视为**“已发现的异变”**（计入结局的发现数量）。
* 验证：31 种中仅保留 6 种并用游戏的 `SpawnAnomalyActor` 抽取 18 次时，18 次全部只出现了保留的那 6 种（若仅从候选列表移除，因未发现列表优先，被排除的异变在 18 次中出现了 17 次）。

---

## 3. 安装与部署位置

1. 源码工作目录：
   `H:\ue4ss mod test\Platform8 mods test\Platform8_MasterMod`
2. 实际游戏目录：
   `H:\steam\steamapps\common\Platform8\Platform8\Binaries\Win64\ue4ss\Mods\Platform8_MasterMod`
3. 加载顺序登记：
   `H:\steam\steamapps\common\Platform8\Platform8\Binaries\Win64\ue4ss\Mods\mods.txt`（`Platform8_MasterMod : 1`）
4. 日志：在 `...\Binaries\Win64\ue4ss\UE4SS.log` 中查看 `[Platform8_MasterMod]` 相关行
