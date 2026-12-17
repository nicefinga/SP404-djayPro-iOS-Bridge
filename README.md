# SP404-djayPro-iOS-Bridge

Turn your **Roland SP-404MKII** into a dedicated MIDI controller with LED feedback for **Algoriddim djay Pro on iPadOS / iOS**, powered by **AUM** and **StreamByter**.

**Roland SP-404MKII** を、**AUM** と **StreamByter** を経由して **iPadOS / iOS 版 Algoriddim djay Pro** の LED フィードバック付き専用 DJ コントローラーとして動作させるためのブリッジ＆マッピング構成です。

> **Looking for the Windows version?**
> Check out [nicefinga/SP404-djaypro6-Bridge](https://github.com/nicefinga/SP404-djaypro6-Bridge) (for Windows djay Pro 6).
>
> **Windows 版をお探しの方はこちら：**
> [nicefinga/SP404-djaypro6-Bridge](https://github.com/nicefinga/SP404-djaypro6-Bridge)（Windows 版 djay Pro 6 専用）

---

[English](#english) | [日本語](#日本語)

---

<a id="english"></a>

## English

### Overview

This project unlocks the SP-404MKII's hidden DJ controller mode (via SysEx) on iPadOS / iOS and bridges MIDI messages between the hardware and djay Pro using AUM and StreamByter.

- **Automatic DJ Mode Entry & Exit:** Loads straight into DJ Mode when opening the AUM session, with dedicated `DJ_ENTER` / `DJ_EXIT` buttons in StreamByter and a hardware shortcut (**hold `BANK C/H` for 3 seconds**) to return to Sampler Mode.
- **Library Browsing with the VALUE Knob:** Converts the SP-404MKII's `VALUE` encoder into `Library Up / Down` pulses via StreamByter without double-triggering other controls.
- **Custom LED State Management:** Handles hardware LEDs that djay Pro does not maintain natively (CUE, Reverse toggle, Deck Load indicators, and dimming/turning off unassigned Shift pads).
- **Full 2-Deck Control:** Transport, Pitch Bend / Speed, Key / Match Key, Reverse, Instant FX, 8 Hot Cues (+ Shift Clear), Auto Loop (1/4–32 beats), Bounce Loop (Roll), Beat Jump, 4-Track Neural Mix (Mute & Solo), and 8-Slice Slicer.

For full pad layouts and mode-by-mode controls, refer to the User Manual (PDF) included in GitHub Releases ([`SP-404MKII_djay_Pro_iOS_User_Manual_EN_v1.0.0.pdf`](./SP-404MKII_djay_Pro_iOS_User_Manual_EN_v1.0.0.pdf)).

### Requirements & Tested Environment

#### Hardware
- **Roland SP-404MKII** (Firmware **Ver. 5.52**)
- **iPad / iPhone** with USB-C (or Lightning with Apple Camera Adapter)
- USB cable connecting SP-404MKII and iPad / iPhone

#### Required Apps
- [djay Pro](https://apps.apple.com/app/djay-dj-app-ai-mixer/id450527929) (Algoriddim — A djay PRO subscription may be required to use MIDI mappings)
- [AUM - Audio Mixer](https://apps.apple.com/app/aum-audio-mixer/id1055636344) (Kymatica)
- [StreamByter](https://apps.apple.com/app/streambyter/id1398712641) (Audeonic Apps — used as AUv3 inside AUM)

#### Tested Environment
- **iPadOS / iOS:** iPadOS 27.2.1 / iOS 27.3
- **djay Pro:** 5.6.11
- **SP-404MKII System Program:** Ver. 5.52 (Default MIDI settings)

> **Note:** Tested only on SP-404MKII firmware **Ver. 5.52**. Operation on other or older firmware versions is not guaranteed.

### Repository Structure

```text
SP404-djayPro-iOS-Bridge/
├── README.md
├── LICENSE
├── SP-404MKII_djay_Pro_iOS_User_Manual_JP_v1.0.0.pdf   # User Manual (Japanese)
├── SP-404MKII_djay_Pro_iOS_User_Manual_EN_v1.0.0.pdf   # User Manual (English)
├── docs/
│   └── images/                                      # Screenshots
├── mapping/
│   ├── SP-404MKII_iOS_djay5.6.11.djayMidiMapping   # MIDI mapping for SP-404MKII
│   └── AUM.djayMidiMapping                         # MIDI mapping for AUM (VALUE knob library scroll)
├── aum/
│   └── SP-404MKII_djayPro_Bridge.aumproj           # Pre-configured AUM session
└── streambyter/
    ├── 01_DJMode_and_LED_Control.txt               # StreamByter script (Chan 1: SysEx & LED)
    └── 02_ValueKnob_Library.txt                    # StreamByter script (Chan 2: VALUE knob)
```

### Quick Setup

1. **Download the files:** Download the 3 files from [Releases](../../releases) (or clone this repository / download via **Code > Download ZIP**).
2. **Import both MIDI mappings into djay Pro:**
   - Copy `SP-404MKII_iOS_djay5.6.11.djayMidiMapping` and `AUM.djayMidiMapping` to your iPad/iPhone via the **Files** app into `On My iPad` (or `On My iPhone`) > `djay` (or tap each file and choose **Share > djay**).
3. **Connect your SP-404MKII** to your iPad/iPhone via USB.
4. **Open the AUM session:**
   - Place `SP-404MKII_djayPro_Bridge.aumproj` in `On My iPad` (or `On My iPhone`) > `AUM` using the **Files** app (the Shortcut also points to this location).
     - *Tip:* Right after a fresh install of AUM, the `AUM` folder may not appear in the **Files** app. Long-press the downloaded `.aumproj` file > tap **Move** > type `AUM` in the search bar to reveal the folder and move the file there. Once moved, the `AUM` folder will remain visible.
   - Open `SP-404MKII_djayPro_Bridge.aumproj` in **AUM** (tap **Yes** when prompted `Open session?`).
   - Make sure **Background Audio** is enabled in AUM settings so the MIDI bridge stays active while djay Pro is in the foreground.
   - Your SP-404MKII will automatically switch into DJ Mode and initialize its pad LEDs.
5. **Launch djay Pro:**
   - Open **djay Pro** > **Settings** > **MIDI Devices** and verify that both mappings are assigned (they are normally auto-assigned once the AUM session is loaded; select them manually if not):
     - **SP-404MKII:** `SP-404MKII_iOS_djay5.6.11`
     - **AUM:** `AUM` (required for `VALUE` knob library scrolling via `StreamByter @M2:1`)
   - You are ready to DJ!

> **Initial djay Pro Setting for Censor (`REVERSE + PAD 9` / `PAD 11`):**
> Because Instant FX slot assignments and HOLD state are stored in the djay Pro app rather than in the `.djayMidiMapping` file, configure the following once in djay Pro:
> 1. Open the **FX** panel > **Instant FX**.
> 2. Assign **Censor** to **Instant FX 8** (the 8th slot).
> 3. Turn **HOLD** **OFF** so Censor stays active only while you hold the pad.

### AUM Session & MIDI Routing Overview

The `.aumproj` file already includes all MIDI routing and StreamByter scripts shown below:

| AUM Session (`DJ ENTER` / `DJ EXIT` Controls) | AUM MIDI Routing Matrix |
| :---: | :---: |
| ![AUM Session](./docs/images/aum_session.png) | ![AUM MIDI Routing](./docs/images/aum_midi_routing.png) |

- **Channel 1 (`StreamByter @M1:1`):** `SP-404MKII` → `StreamByter @M1:1` → `SP-404MKII` (DJ Mode SysEx & custom LED feedback)
- **Channel 2 (`StreamByter (Instrument) @M2:1`):** `SP-404MKII` → `StreamByter @M2:1` → `'AUM' Source` (VALUE knob library scroll)

### Tip: One-Tap Launch with Apple Shortcuts

You can automate launching the AUM session and switching to djay Pro using the built-in **Shortcuts** app on iPadOS / iOS:

1. Create a new shortcut (e.g., `SP404todjay`) with the following 4 actions:
   - **File:** Select `SP-404MKII_djayPro_Bridge.aumproj`.
   - **Open File:** Open the selected file in **AUM**.
   - **Wait:** `5 seconds` (gives you time to tap **Yes** on AUM's `Open session?` confirmation dialog).
   - **Open App:** Select **djay**.
2. Add the shortcut to your Home Screen for one-tap startup.

#### Shortcut Actions
![Shortcut Recipe](./docs/images/shortcut_recipe.png)

> *Note:* The Shortcuts app may display the file name as `.aumproj.aumproj`; this is a display quirk and does not affect operation.

#### Launch Demo

![Shortcut Launch Demo](./docs/images/shortcut_launch.gif)

### Returning to Sampler Mode (Exit DJ Mode)

You can exit DJ Mode and restore normal SP-404MKII operation in any of three ways:
- **Hardware shortcut:** Press and hold **`BANK C/H`** for **3 seconds**.
- **AUM UI:** Open the first StreamByter instance (`StreamByter @M1:1`) in AUM and **double-tap `DJ_EXIT`**. (**Double-tap `DJ_ENTER`** to re-enter DJ Mode at any time.)
- **Unplug the USB cable:** Physically disconnecting the USB cable from your iPad / iPhone also returns the SP-404MKII to normal Sampler Mode at any time.

> **Note:** The `BANK C/H` 3-second hold is handled by StreamByter inside AUM. If AUM is closed first, the hold will no longer work, so use `DJ_EXIT` or the hold before closing AUM if you want to switch back while staying connected via USB (even if you have already closed AUM, unplugging the USB cable will restore Sampler Mode). If you reconnect the SP-404MKII later, double-tap `DJ_ENTER`.

### Differences from the Windows Version

- Track title / BPM are not shown on the SP-404MKII display.
- Closing djay does not automatically return the SP-404MKII to Sampler Mode.
- `BANK A/F` and `BANK B/G` LEDs light when pressed and do not reflect whether a track was actually loaded.

### License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.

---

<a id="日本語"></a>

## 日本語

### 概要

**Roland SP-404MKII** の DJ コントローラーモード（SysEx による切り替え）を iPadOS / iOS 環境で有効化し、**AUM** と **StreamByter** を MIDI ブリッジとして経由することで、**djay Pro** を LED フィードバック付きで操作できるようにするプロジェクトです。

- **DJ モード自動移行＆復帰:** AUM セッションを開くだけで SP-404MKII が自動的に DJ モードへ移行し、全 LED を初期化します。サンプラーモードへの復帰は StreamByter 画面の `DJ_EXIT` ボタン、または **本体の `BANK C/H` を 3 秒長押し** で行えます。
- **VALUE ノブでの選曲スクロール:** StreamByter で `VALUE` ノブの回転信号を `Library Up / Down` パルスへ変換し、他パッドの二重送信を防ぎながら快適にライブラリ操作ができます。
- **独自 LED 状態管理:** djay Pro 標準では制御しきれない LED（CUE、Reverse トグル、Deck Load 表示、未使用 Shift レイヤーの消灯など）を StreamByter 側で補完しています。
- **2 デッキの主要機能を網羅:** トランスポート、ピッチベンド／スピード調整、キー／Match Key、Reverse、Instant FX、Hot Cue 1〜8（＋Shift 消去）、Auto Loop（1/4〜32 拍）、Bounce Loop（Roll）、Beat Jump、4 トラック Neural Mix（Mute / Solo）、8 スライス Slicer に対応。

各パッドモードの詳細な操作方法・パッド配列については、GitHub Releases に同梱の操作マニュアル（PDF：[`SP-404MKII_djay_Pro_iOS_User_Manual_JP_v1.0.0.pdf`](./SP-404MKII_djay_Pro_iOS_User_Manual_JP_v1.0.0.pdf)）を参照してください。

### 必要な環境・動作検証済みバージョン

#### ハードウェア
- **Roland SP-404MKII**（システム・プログラム **Ver. 5.52**）
- **iPad / iPhone**（USB-C 端子、または Lightning＋Apple 純正カメラアダプタ）
- SP-404MKII と iPad / iPhone を接続する USB ケーブル

#### 必要なアプリ
- [djay Pro](https://apps.apple.com/app/djay-dj-app-ai-mixer/id450527929)（Algoriddim — MIDI マッピングの利用には djay の PRO が必要な場合があります）
- [AUM - Audio Mixer](https://apps.apple.com/app/aum-audio-mixer/id1055636344)（Kymatica）
- [StreamByter](https://apps.apple.com/app/streambyter/id1398712641)（Audeonic Apps — AUM 内で AUv3 として動作）

#### 動作検証環境
- **iPadOS / iOS:** iPadOS 27.2.1 / iOS 27.3
- **djay Pro:** 5.6.11
- **SP-404MKII システム・プログラム:** Ver. 5.52（本体 MIDI 設定はデフォルトのまま）

> **ご注意:** SP-404MKII のファームウェア **Ver. 5.52** でのみ動作検証を行っています。旧バージョンを含む他のファームウェアでの動作は保証いたしかねます。

### リポジトリ構成

```text
SP404-djayPro-iOS-Bridge/
├── README.md
├── LICENSE
├── SP-404MKII_djay_Pro_iOS_User_Manual_JP_v1.0.0.pdf   # 操作マニュアル（日本語）
├── SP-404MKII_djay_Pro_iOS_User_Manual_EN_v1.0.0.pdf   # 操作マニュアル（英語）
├── docs/
│   └── images/                                      # 画面キャプチャ
├── mapping/
│   ├── SP-404MKII_iOS_djay5.6.11.djayMidiMapping   # SP-404MKII 用 MIDI マッピング
│   └── AUM.djayMidiMapping                         # AUM 用 MIDI マッピング（VALUE ノブ選曲用）
├── aum/
│   └── SP-404MKII_djayPro_Bridge.aumproj           # ルーティング済み AUM セッション
└── streambyter/
    ├── 01_DJMode_and_LED_Control.txt               # StreamByter スクリプト（Chan 1：SysEx・LED 制御）
    └── 02_ValueKnob_Library.txt                    # StreamByter スクリプト（Chan 2：VALUE ノブ変換）
```

### クイックセットアップ

1. **ファイルを入手:** [Releases](../../releases) から 3 つのファイルをダウンロードします（またはこのリポジトリをクローン／**Code > Download ZIP** からダウンロード）。
2. **djay Pro に 2 つの MIDI マッピングを導入:**
   - **ファイル** アプリで `SP-404MKII_iOS_djay5.6.11.djayMidiMapping` と `AUM.djayMidiMapping` の 2 ファイルを「この iPad 内（またはこの iPhone 内）」> `djay` フォルダへ配置します（各ファイルをタップして「共有 > djay」でも読み込み可能です）。
3. **SP-404MKII を USB 接続**します。
4. **AUM セッションを開く:**
   - **ファイル** アプリで `SP-404MKII_djayPro_Bridge.aumproj` を「この iPad 内（またはこの iPhone 内）」> `AUM` フォルダへ置きます（ショートカットから開く場合もこの場所を指定します）。
     - *補足:* AUM を新規インストールした直後は、**ファイル** アプリに `AUM` フォルダが表示されないことがあります。その場合は、ダウンロードした `.aumproj` ファイルを **長押し > 移動** と進み、検索欄に `AUM` と入力するとフォルダが表示されて移動できます（一度移動すれば、以降は通常のフォルダ一覧にも表示されるようになります）。
   - `SP-404MKII_djayPro_Bridge.aumproj` を **AUM** で開きます（`Open session?` の確認ダイアログが出たら **Yes** をタップ）。
   - djay Pro を前面に出してもブリッジが止まらないよう、AUM の設定で **Background Audio** がオンになっていることを確認してください。
   - セッション読み込みと同時に SP-404MKII が DJ モードへ移行し、パッド LED が初期化されます。
5. **djay Pro を起動:**
   - **djay Pro** の「設定」>「MIDI デバイス」を開き、2 つのマッピングが割り当てられていることを確認します（AUM セッションの読み込み後であれば基本的に自動で割り当てられます。未選択の場合のみ手動で選んでください）。
     - **SP-404MKII:** `SP-404MKII_iOS_djay5.6.11`
     - **AUM:** `AUM`（`StreamByter @M2:1` 経由の `VALUE` ノブ選曲に必要です）
   - これで準備完了です！

> **Censor（`REVERSE` ＋ `PAD 9`／`PAD 11`）を使うための初回設定:**
> Instant FX のエフェクト割り当てと HOLD 状態は `.djayMidiMapping` ファイルには保存されないため、初回のみ djay Pro 側で以下を設定してください。
> 1. **FX** パネル ＞ **Instant FX** を開きます。
> 2. **Instant FX 8**（8 番目のスロット）に **Censor** を割り当てます。
> 3. パッドを押している間だけ効くように、Instant FX の **HOLD** を **オフ** にします。

### AUM セッション＆MIDI ルーティング構成

配布している `.aumproj` には、以下の MIDI ルーティングと StreamByter スクリプトがあらかじめ組み込まれています。

| AUM セッション画面（`DJ ENTER` / `DJ EXIT`） | AUM MIDI Routing 配線図 |
| :---: | :---: |
| ![AUM Session](./docs/images/aum_session.png) | ![AUM MIDI Routing](./docs/images/aum_midi_routing.png) |

- **Channel 1 (`StreamByter @M1:1`):** `SP-404MKII` → `StreamByter @M1:1` → `SP-404MKII`（DJ モード切替 SysEx・独自 LED 制御）
- **Channel 2 (`StreamByter (Instrument) @M2:1`):** `SP-404MKII` → `StreamByter @M2:1` → `'AUM' Source`（VALUE ノブによる選曲スクロール）

### Tips：Apple「ショートカット」アプリでのワンタップ起動

iPadOS / iOS 標準の **ショートカット** アプリを使うと、AUM セッションの読み込みから djay Pro の起動までをホーム画面から 1 タップで行えます。

1. 新規ショートカット（例：`SP404todjay`）を作成し、以下の 4 つのアクションを並べます。
   - **ファイル:** `SP-404MKII_djayPro_Bridge.aumproj` を指定。
   - **ファイルを開く:** 指定したファイルを **AUM** で開く。
   - **待機:** `5秒`（AUM 起動時に表示される `Open session?` ダイアログで **Yes** をタップするための猶予時間です）。
   - **App を開く:** **djay** を選択。
2. 作成したショートカットをホーム画面に追加すれば、ワンタップで起動できます。

#### ショートカット構成画面
![Shortcut Recipe](./docs/images/shortcut_recipe.png)

> ※ ショートカット上ではファイル名が `.aumproj.aumproj` と表示されることがありますが、表示上の問題で動作には影響しません。

#### 起動デモ

![Shortcut Launch Demo](./docs/images/shortcut_launch.gif)

### サンプラーモードへの復帰（DJ モード終了）

DJ モードを終了して通常の SP-404MKII へ戻す方法は 3 通りあります。
- **本体ショートカット:** **`BANK C/H`** を **3 秒間長押し**する。
- **AUM 画面から操作:** AUM 内の 1 つ目の StreamByter（`StreamByter @M1:1`）を開き、**`DJ_EXIT`** を**ダブルタップ**する（再度 DJ モードに入りたいときは **`DJ_ENTER`** を**ダブルタップ**）。
- **USB ケーブルを抜く:** iPad / iPhone から USB ケーブルを物理的に外すことでも、いつでも通常のサンプラーモードへ戻ります。

> **ご注意:** `BANK C/H` の 3 秒長押しは AUM 内の StreamByter が処理しています。先に AUM を終了すると長押しでは戻れなくなるため、USB 接続したまま復帰したい場合は AUM を閉じる前に `DJ_EXIT` か長押しで戻してください（すでに AUM を閉じてしまった場合でも、USB ケーブルを抜けば元に戻ります）。また、SP-404MKII を後から接続し直したときは `DJ_ENTER` をダブルタップしてください。

### Windows 版との違い

- 本体画面に曲名・BPM は表示されません。
- djay を閉じても自動でサンプラーモードに戻りません。
- `BANK A/F`・`B/G` の LED は押すと点灯し、実際に曲が読み込まれたかは反映しません。

### ライセンス

MIT License のもとで公開しています。詳細は [LICENSE](./LICENSE) をご覧ください。
