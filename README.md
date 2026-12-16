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

* **Automatic DJ Mode Entry & Exit:** Loads straight into DJ Mode when opening the AUM session, with dedicated `DJ_ENTER` / `DJ_EXIT` buttons in StreamByter and a hardware shortcut (**hold `BANK C/H` for 3 seconds**) to return to Sampler Mode.
* **Library Browsing with the VALUE Knob:** Converts the SP-404MKII's `VALUE` encoder into `Library Up / Down` pulses via StreamByter without double-triggering other controls.
* **Custom LED State Management:** Handles hardware LEDs that djay Pro does not maintain natively (CUE, Reverse toggle, Deck Load indicators, and dimming/turning off unassigned Shift pads).
* **Full 2-Deck Control:** Transport, Pitch Bend / Speed, Key / Match Key, Reverse, Instant FX, 8 Hot Cues (+ Shift Clear), Auto Loop (1/4–32 beats), Bounce Loop (Roll), Beat Jump, 4-Track Neural Mix (Mute & Solo), and 8-Slice Slicer.

### Requirements & Tested Environment

#### Hardware
* **Roland SP-404MKII** (Firmware **Ver. 5.52**)
* **iPad / iPhone** with USB-C (or Lightning with Apple Camera Adapter)
* USB cable connecting SP-404MKII and iPad / iPhone

#### Required Apps
* [djay Pro](https://apps.apple.com/app/djay-dj-app-ai-mixer/id450527929) (Algoriddim)
* [AUM - Audio Mixer](https://apps.apple.com/app/aum-audio-mixer/id1055636344) (Kymatica)
* [StreamByter](https://apps.apple.com/app/streambyter/id1398712641) (Audeonic Apps — used as AUv3 inside AUM)

#### Tested Environment
* **iPadOS:** 27.2.1
* **djay Pro:** 5.6.11
* **SP-404MKII System Program:** Ver. 5.52 (Default MIDI settings)

> **Note:** Tested only on SP-404MKII firmware **Ver. 5.52**. Operation on other or older firmware versions is not guaranteed.

### Repository Structure

```text
SP404-djayPro-iOS-Bridge/
├── README.md
├── LICENSE
├── docs/
│   └── images/                                      # Screenshots & workflow video
├── mapping/
│   └── SP-404MKII_iOS_djay5.6.11.djayMidiMapping   # MIDI mapping for djay Pro
├── aum/
│   └── SP-404MKII_djayPro_Bridge.aumproj           # Pre-configured AUM session
└── streambyter/
    ├── 01_DJMode_and_LED_Control.txt               # StreamByter script (Chan 1: SysEx & LED)
    └── 02_ValueKnob_Library.txt                    # StreamByter script (Chan 2: VALUE knob)
