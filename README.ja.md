[한국어](README.md) · [English](README.en.md) · [日本語](README.ja.md) · [简体中文](README.zh-CN.md)

> この文書は韓国語 README の翻訳です。リンク先のドキュメントは韓国語で書かれています。

# 8番のりば (Platform 8) - 統合マスター MOD (UE4SS)

[![Game](https://img.shields.io/badge/Game-Platform_8_(8번_승강장)-orange.svg)](https://store.steampowered.com/app/2903560/)
[![Engine](https://img.shields.io/badge/Engine-Unreal_Engine_5.2-313131.svg?logo=unrealengine)](https://www.unrealengine.com/)
[![Framework](https://img.shields.io/badge/Modding_Framework-UE4SS_v3.0+-blue.svg)](https://github.com/UE4SS-RE/RE-UE4SS)
[![Script](https://img.shields.io/badge/Language-Lua-000080.svg?logo=lua)](https://www.lua.org/)
[![Version](https://img.shields.io/badge/Mod_Version-v1.0-brightgreen.svg)]()

KOTAKE CREATE の電車で異変を探すゲーム **『8番のりば（Platform 8）』** 用の、UE4SS 統合チート＆セーブ管理 MOD です。

[8番出口マスター MOD](https://github.com/magjangin/the-exit-8-mods-test) と同じ構成（即時到着チート / セーブ完全初期化 / 異変 HUD / 移動速度）を 8番のりばの列車の構造に合わせて新たに作り、怖い異変を除外する **恐怖レベルフィルター** を追加しました。

---

## 📌 主な機能

### 1. 1 回の入力だけで即座に 8番のりばに到着
* **ショートカットキー**：**`F8`** またはキーボードの数字 **`8`**
* 駅の進行を八番（L8）の直前に合わせてから、ゲーム自体の「次の駅」処理を実行します。列車が **八番のりばに停車** するので、ドアが開いたら降りてクリアしてください。
* 発動時に現在の車両の異変を解除し、到着するまで新しい異変も解除し続けます。
* クリア・エンディング・実績はゲームが本来どおりに処理します。

### 2. 🧭 画面左上のリアルタイム異変 HUD（対処法の案内）
* ゲームを開始した **零山（L0）** から **八番（L8）** まで、次の駅名と現在の車両の状態を常時表示します。
* 8番のりばは 8番出口と違って **後戻りができず**、異変ごとに対処法が異なります。HUD が **異変の名前 + 対処法** を教えてくれます。
  * 🔵 正常な車両：`[다음 역 一ヶ崎(L1)] 이상현상 없음 (정상 칸) >> 안전합니다. 다음 칸으로 계속 진행하세요!`（「[次の駅 一ヶ崎(L1)] 異変なし（正常な車両） >> 安全です。次の車両へ進み続けてください！」）
  * 🟠 探す/行動：`[다음 역 零山(L0)] [★ 신규 이변 스폰! ★] [숨은 이변] 'ZONE' 큰 눈 광고 >> 대처법: 큰 눈 광고를 찾아 원래대로 돌아올 때까지 바라보세요`（「[次の駅 零山(L0)] [★ 新しい異変が出現！ ★] [隠れ異変] 'ZONE' の大きな目の広告 >> 対処法：大きな目の広告を見つけ、元に戻るまで見つめてください」）
  * 🔴 ゲームオーバーの危険：`... 문 앞의 소녀 (무궁화 꽃이 피었습니다) >> 대처법: 어두울 때만 움직이고 밝으면 멈추세요 (틀리면 게임오버)`（「... ドアの前の少女（だるまさんがころんだ） >> 対処法：暗いときだけ動き、明るくなったら止まってください（間違えるとゲームオーバー）」）
  * 🟡 無害：`... 모든 출입문이 열림 >> 대처법: 무시하고 다음 칸 문으로 걸어가세요`（「... すべての乗降ドアが開く >> 対処法：無視して次の車両のドアへ歩いてください」）
  * 🟢 到着：`[八番(L8) 도착] ★ 8번 승강장 도착 ★ >> 탈출 성공! 문이 열리면 열차에서 내리세요!`（「[八番(L8) 到着] ★ 8番のりば到着 ★ >> 脱出成功！ドアが開いたら列車から降りてください！」）
* 異変は車両を移動した瞬間に抽選されるため、ゲームが異変をオンにする約 2 秒前から先に表示されます。
* UMG ウィジェットで描画するので Shipping ビルドでも動作し、ハングルも駅名の漢字もすべて表示されます。
* **HUD のオン/オフ**：**`F9`**

### 3. 😌 恐怖レベルフィルター（怖い異変をオフにする）
* 31 種類の異変に恐怖レベル（1〜3）を付け、**`MaxScareLevel`** より怖いものはまったく出ないようにします。

| `MaxScareLevel` | 出現する異変 | 除外されるもの |
| :---: | :---: | :--- |
| **3** | 31 種類（元のゲーム） | なし |
| **2**（デフォルト） | 18 種類 | 追いかけてくる・突然飛び出す・ゲームオーバーになる 13 種類（マネキン 2 種類、だるまさんがころんだの少女、幽霊、透明な存在、頭/顔のないおじさん、振り向くな、「開けてください」、巨人の手、群衆、浸水、停電） |
| **1** | 8 種類 | 上の 13 種類 + 不気味な見た目の 10 種類（窓の外の人・巨人の顔、血痕、座席のマネキン、赤い照明など） |

* レベルとは別に、`ExcludedAnomalies` にタグを書いて個別に除外することもできます。
* 除外した異変は、ゲーム内では「すでに発見した異変」として扱われます（エンディングの発見数に含まれます）。

### 4. セーブ・解放データの完全初期化（Clean Vanilla Reset）
* **自動実行（`AutoReset = true`）**：ゲームを起動するたびに、セーブをバニラの新規ゲーム状態に戻します。
  * `Clear`、`AllAno`、`AnomalyEncount` = `false`
  * 全 31 種類の異変を未発見リストに復元、ハード異変 12 種類を復元、歩数 0
* **手動初期化**：プレイ中に **`F7`**
* 発見記録を残したい場合は `AutoReset = false`。

### 5. プレイヤーの移動速度倍率
* `MoveSpeedMultiplier`（デフォルト設定 2.0 倍）。歩き/走り/しゃがみのすべてに適用され、座席に座っているときは変更しません。

---

## ⌨️ ショートカットキー一覧（Default Hotkeys）

| ショートカットキー | 機能名 | 説明 |
| :--- | :--- | :--- |
| **`F8`** または **`8`** | **即座に 8番のりばに到着** | 駅の進行を八番の直前に合わせ、次の駅の処理を実行 → 列車が八番に停車 |
| **`F7`** | **セーブの手動完全初期化** | 発見記録/クリア状態を新規ゲーム（未発見 31 種類）にリセット |
| **`F9`** | **異変 HUD の切り替え** | 左上の HUD（次の駅 / 異変 / 対処法）のオン/オフ |

> 💡 ショートカットキーとオプションは [`Platform8_MasterMod/Scripts/config.lua`](Platform8_MasterMod/Scripts/config.lua) で変更できます。

---

## 🛠️ インストールと適用方法（Installation）

### 1. 事前に必要なもの
1. Steam で **『8番のりば（Platform 8）』** をインストールします。
2. [UE4SS](https://github.com/UE4SS-RE/RE-UE4SS/releases) の最新リリース（x64）を、ゲームの実行ファイルがあるフォルダにインストールします。
   * インストール先：`<게임설치경로>\Platform8\Binaries\Win64\`（`<게임설치경로>` = ゲームのインストールフォルダ）
   * （`dwmapi.dll`、`ue4ss\` フォルダなどがここにある必要があります。ゲームの実行ファイル名は `Exit8-Win64-Shipping.exe` です）

### 2. MOD ファイルの配置
このリポジトリの `Platform8_MasterMod` フォルダを丸ごと UE4SS の MOD パスにコピーします。

```plaintext
<ゲームのインストールフォルダ>\Platform8\Binaries\Win64\ue4ss\Mods\Platform8_MasterMod\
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

### 3. MOD の有効化（mods.txt）
`<게임설치경로>\Platform8\Binaries\Win64\ue4ss\Mods\mods.txt` の `Keybinds : 1` の上に、次の行を追加します。

```ini
Platform8_MasterMod : 1
```

---

## ⚙️ 詳細な環境設定（`config.lua`）

```lua
local Config = {
    AutoReset = true,                    -- ゲーム開始時にセーブを新規ゲーム状態に初期化
    AutoPlatform8OnStart = false,        -- 開始直後に 8番のりばへ送る
    DisableAnomaliesAtPlatform8 = true,  -- F8 発動後、到着まで異変をブロック

    ShowAnomalyHUD = true,               -- 左上の HUD
    HUD_Language = "KR",                 -- "KR": 韓国語、"EN": 英語
    HUD_PositionX = 25,
    HUD_PositionY = 25,
    HUD_TitleFontSize = 20,
    HUD_AdviceFontSize = 15,
    HUD_FontHints = {},                  -- 空にするとエンジンのデフォルトフォント（ハングルを含む）

    MoveSpeedMultiplier = 2.0,           -- 移動速度倍率

    MaxScareLevel = 2,                   -- 恐怖レベルフィルター（1: 穏やかな 8 種類 / 2: 18 種類 / 3: すべて）
    ExcludedAnomalies = {},              -- 個別に除外する異変のタグ（一覧は config.lua のコメントを参照）

    Key_Platform8 = "F8",
    Key_Platform8_Alt = "EIGHT",
    Key_ManualReset = "F7",
    Key_ToggleHUD = "F9",

    TickIntervalMs = 150,                -- ガーディアン/HUD の更新間隔（ミリ秒）
    DebugLogging = true                  -- UE4SS.log の詳細ログ
}
```

---

## 🚃 異変 31 種類（タグ / 恐怖レベル / 対処法）

| レベル | タグ | 異変 | 対処法 |
| :---: | :--- | :--- | :--- |
| 3 | `Human.ChaseDoor` | ドアの前の頭のないおじさん | 振り向く前に素早くドアを開ける |
| 3 | `KeepEye` | 横のドアの前のマネキン（「目を離すな」） | 目を離さずに歩いていき、ドアを開ける |
| 3 | `KeepEye.Light` | 奥のドアの前のマネキン（照明の点滅） | 明るいときに走って通過 |
| 3 | `GirlDaruma` | ドアの前の少女（だるまさんがころんだ） | 暗いときだけ動く |
| 3 | `GhostWalk` | 次の車両のドアが開かない | 反対側のドアを見て避けてから、もう一度ドアにタッチ |
| 3 | `Invisible` | ドアがひとりでに開き、息づかいが聞こえる | ドアがひとりでに閉まるまで待つ |
| 3 | `LookBack` | 後ろから息づかいと足音（「振り向くな」） | 前だけを見て進む |
| 3 | `DonotLook` | ドアの前の顔のないおじさん（「見るな」） | 視界に入れずに進む |
| 3 | `DoorConnectVoice` | 「開けてください」という声 | ドアの前で声が消えるまで待つ |
| 3 | `Arm` | 巨人の手の攻撃 | 横のドアの前を避けて走る |
| 3 | `Crowd` | 乗客で満員になる | ぶつからないように通り抜ける |
| 3 | `Water` | 車両の浸水 | 走って次の車両へ |
| 3 | `RoomDark` | 停電 + 前のドアが消える | 何もない横の方へ行く |
| 2 | `AnomalySeek.Ghost` | 窓の外の頭のない人（隠れ異変） | 見つけて消えるまで見つめる |
| 2 | `AnomalySeek.AdEye` | 'ZONE' の大きな目の広告（隠れ異変） | 元に戻るまで見つめる |
| 2 | `AnomalySeek.AdTRPG` | 目が塗られた TRPG の広告（隠れ異変） | 見つけて見つめ続ける |
| 2 | `Girl` | 車両の真ん中に立つ少女 | 窓の外を見回して探す |
| 2 | `Sit` | 座席を埋め尽くすマネキン | ドアに 1 回タッチしてから空いている席に座る |
| 2 | `Face` | 窓の外から巨人がのぞき込む | 無視して進む |
| 2 | `Hand` | 赤い手形 | 無視して進む |
| 2 | `Red` | 車両全体が赤くなる | 無視して進む |
| 2 | `Glass` | 窓ガラスが割れる | 無視して進む |
| 2 | `FogStation` | 霧に包まれた駅（「降りるな」） | 降りずに待つ |
| 1 | `AnomalySeek.AdKuuki` | 「みんなで空気読み。」の広告（隠れ異変） | 見つけて見つめ続ける |
| 1 | `AnomalySeek.AdNeko` | ねこあざらし薬局の広告（隠れ異変） | 見つけて見つめ続ける |
| 1 | `DoorPassword` | 床の「8→ 9← 4→」の表示 | 表示の順番どおりにドアにタッチ |
| 1 | `Tilte` | 車両全体が傾く | タイミングを見て進む |
| 1 | `Human.Photo` | カメラを向けてくるおじさん | 何もせずに進む |
| 1 | `DoorConnectMove` | ドアが少し開いて閉まる | 何もせずに進む |
| 1 | `Handrail` | 揺れるつり革 | 無視して進む |
| 1 | `DoorExitOpen` | すべての乗降ドアが開く | 無視して次の車両のドアへ |

> 対処法は [game8.jp の異変一覧](https://game8.jp/platform8/613017) をゲームのタグに対応させたものです。`GhostWalk` と `Invisible` は名前と効果音アセットから推測して対応させたので、実際の画面と異なる場合は [`anomaly_db.lua`](Platform8_MasterMod/Scripts/platform8/anomaly_db.lua) でこの 2 項目を入れ替えてください。

---

## 🔍 技術分析（UE4SS で実測したゲーム構造）

| 対象 | クラス / メンバー | 意味 |
| :--- | :--- | :--- |
| 駅の進行 | `PlayerState_Platform8_C.CountNumber` / `Max = 9` | 0〜8 =「次の駅 L0〜L8」、9 = 八番に到着 |
| 進行の加算 | `PlayerState_Platform8_C.SetCount(Add)`、`Move 0 Station()` | 0〜Max に制限される加算 / 0 にリセット |
| 次の駅 | `BP_Train_C.MoveNextStation()` | 進行 +1、駅の標識を更新、Max に達すると `TrainStop(Clear)` + `Goal()` |
| 現在の車両 | `PlayerState_Platform8_C.CurrentTrain` | 3 両の車両（`BP_Train_C`）が循環して配置される |
| 異変 | `BP_AnomalyManager_C` | 車両移動時にタグを抽選 → `CurrentAnomalyComp`/`CurrentAnomalyTag`、約 2 秒後に `Anomaly Active` |
| 異変の解除 | `BP_AnomalyManager_C."Deactive Current Anomaly"` | 車両を移動するときにゲームも呼び出す |
| 抽選順 | セーブの `Not Found Anomaly` → `GameInstance.UseTag` / `UseTag_ChangeMana` | まだ見ていない異変から出る。フィルターは 4 つのリスト（+`Hard Anomaly`）すべてから除外 |
| セーブ | `GameInstance_Platform8_C."Save Game"`（`Save_Game_C`） | `Clear`、`AllAno`、`AnomalyEncount`、`Not Found/Hard/All Anomaly` |
| 駅名 | `ST_Station` 文字列テーブル | 零山、一ヶ崎、ニノ塚、三挫、四蝸川、五ッ原、六下、七和多、八番 |

### Q. なぜ 8番出口の MOD をそのまま使えないのか？
1. 実行ファイル名（`Exit8-Win64-Shipping.exe`）と一部のアセットは 8番出口のコードベースをそのまま使っていますが、通路（`BP_PathBP1`）の代わりに列車（`BP_Train`）になり、異変マネージャーも `BP_AnomalyManager` に変わりました。
2. 8番出口は「異変があれば引き返す」ですが、8番のりばは **通ってきた連結ドアがロックされる** ため後戻りできず、異変ごとに対処法が異なります。
3. 駅番号は通路番号の代わりに `PlayerState.CountNumber` で管理され、最大値（9）に達した瞬間に列車が八番に停車します。

### Q. HUD はなぜ UMG なのか、ハングルはどうやって表示されるのか？
1. Shipping ビルドのため `PrintString` の画面出力はコンパイル対象から外されており、HUD クラスも BP で `ReceiveDrawHUD` を実装していません。
2. そこで `UserWidget` + `WidgetTree` を実行時に直接作成し、ビューポートに追加します。
3. ゲームのフォント（NotoSansJP、Jupiteroid、Exo2 など）にはハングルがないため、エンジンのデフォルトの Roboto コンポジットフォントに含まれる DroidSansFallback でハングルを描画します。

---

## 📂 プロジェクト構成

```
Platform8-mods-test/
├── .gitignore
├── README.md                          # リポジトリ全体の案内書（このファイル）
└── Platform8_MasterMod/               # UE4SS に適用する MOD パッケージ
    ├── enabled.txt                    # UE4SS の MOD 有効化フラグ
    ├── README.md                      # MOD の詳細説明
    └── Scripts/
        ├── config.lua                 # MOD 設定ファイル
        ├── main.lua                   # エントリポイント：設定の読み込み、ショートカットキー/フック/ティックループの接続
        └── platform8/
            ├── util.lua               # ログ、安全なプロパティ/関数アクセス
            ├── game.lua               # セーブのリセット、8番のりばへの適用、異変の除去/フィルター、列車の状態の読み取り
            ├── anomaly_db.lua         # 異変タグ → 名前 / 対処法 / 恐怖レベル
            ├── tracker.lua            # 異変の検出 → HUD の文言/色
            ├── hud.lua                # UMG オーバーレイウィジェット
            └── player.lua             # プレイヤーの移動速度倍率
```

---

## 📜 ライセンスと注意事項

* 本プロジェクトは、個人的なモディング研究とテストを目的として制作されました。
* ゲーム本編の著作権は原作者 **KOTAKE CREATE** に帰属します。
