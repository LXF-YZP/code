# Dilemma 4x6 — Procyon trackpad version

[中文说明](README.zh-CN.md)

The same 56-key split keyboard as the [Cirque version](../46_cirque), but with a larger, rectangular **Procyon multi-touch trackpad** on the right half. Each half has a rotary knob, per-key RGB and an RP2040 controller. The firmware is QMK with **VIA** support.

## Files in this folder

| File | What it is |
|---|---|
| `meetlab_dilemma_procyon_default.uf2` | Ready-to-flash firmware (both halves use the same file). |
| `dilemma_4x6_4.json` | VIA definition file. Load it in VIA if your keyboard is not detected. |
| `guitar_procyon.zip` | QMK source code for the firmware. |

## Check that this is your version

The Cirque and Procyon versions need **different firmware**: flashing the wrong one will stop the trackpad from working.

| | Cirque ([`46_cirque`](../46_cirque)) | Procyon (this folder) |
|---|---|---|
| Trackpad | Round, 35 mm | Rectangular, larger, multi-touch |
| USB ID (VID:PID) | `AFC5:BFC5` | `AFC6:BFC6` (firmware from July 2026 on) |

Procyon boards with older firmware report `AFC5:BFC5`. Check the trackpad shape if you're unsure. The [Cirque guide](../46_cirque/README.md#which-version-do-i-have) explains how to find the USB ID on Linux, Windows and macOS.

After flashing the firmware in this folder, the keyboard reports `AFC6:BFC6`, and the `dilemma_4x6_4.json` in this folder matches it.

## Using VIA

VIA works exactly the same as on the Cirque version. Follow the illustrated steps in the [Cirque guide](../46_cirque/README.md#using-via), but load the `dilemma_4x6_4.json` from **this** folder. In short:

1. In [usevia.app](https://usevia.app) (Chrome or Edge), go to **Settings** and turn on **Show Design tab**. In **Design**, load `dilemma_4x6_4.json`.
2. In **Configure**, click **Authorize device** and choose **Dilemma_4X6**.
3. To set up the knobs, open **Layouts** and turn on **Left Encoder** and **Right Encoder**.

Things to know (details in the [Cirque guide](../46_cirque/README.md)):

- **VIA can't change the trackpad.** Its behaviour is set in the firmware.
- **Each half stores its own keymap.** The keymap comes from whichever half the USB cable is plugged into.
- The DPI, Sniping and Drag-scroll keys in VIA's **CUSTOM** tab have no handlers in the source code in this folder.
- Lighting keys, per-layer knobs, shortcuts without macros and how to avoid getting stuck on a layer are covered in [Tips](../46_cirque/README.md#tips) and [Changing the lighting from the keyboard](../46_cirque/README.md#changing-the-lighting-from-the-keyboard).
- On Linux, add a udev rule so the browser can reach the keyboard. Use the IDs for this version:

  ```
  KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="afc6", ATTRS{idProduct}=="bfc6", TAG+="uaccess"
  ```

## Flashing firmware

Flashing works the same as on the Cirque version: put a half into bootloader mode, copy the `.uf2` onto the **`RPI-RP2`** drive, then repeat for the other half. See [Flashing firmware](../46_cirque/README.md#flashing-firmware) for the three ways to enter bootloader mode and how to back up the current firmware first.

## Building from source

The Procyon trackpad uses a `maxtouch` digitizer driver that is **not part of standard QMK**. It is in the `multitouch_experiment` branch of [george-norton/qmk_firmware](https://github.com/george-norton/qmk_firmware/tree/multitouch_experiment), the fork from the Procyon trackpad's designer.

1. Clone that fork and check out the branch:
   `git clone -b multitouch_experiment https://github.com/george-norton/qmk_firmware.git`
2. Set up the QMK build tools: see [QMK's getting started guide](https://docs.qmk.fm/newbs_getting_started).
3. Extract `guitar_procyon.zip` and copy the `guitar_procyon` folder to `keyboards/meetlab/dilemma_procyon`.
4. Build: `qmk compile -kb meetlab/dilemma_procyon -km default`

The trackpad is connected over I2C (`GP2` SDA, `GP3` SCL, motion pin `GP11`); see `config.h`. The `readme.md` inside the zip describes a different keyboard (kafkasplit); you can ignore it.
