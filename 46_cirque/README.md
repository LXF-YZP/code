# Dilemma 4x6 — Cirque trackpad version

[中文说明](README.zh-CN.md)

A 56-key split keyboard (4×6 + 4 thumb keys per side) with a **round Cirque trackpad** on the right half, a **rotary knob on each half**, per-key RGB, and one RP2040 controller in each half. It is based on the open-source [Dilemma Max](https://github.com/Bastardkb/dilemma) design.

The firmware is QMK with **VIA** support, so you can change keys, knobs, macros and lighting in the browser at [usevia.app](https://usevia.app) without installing anything.

## Files in this folder

| File | What it is |
|---|---|
| `meetlab_dilemma_default.uf2` | Ready-to-flash firmware (both halves use the same file). |
| `dilemma_4x6_4.json` | VIA definition file. Load it in VIA if your keyboard is not detected (see below). |
| `dilemma.7z` | QMK source code for the firmware. |
| `images/` | Screenshots used in this guide. |

## Which version do I have?

There are two trackpad versions of this keyboard. They need **different firmware**: flashing the wrong one will stop the trackpad from working.

| | Cirque (this folder) | Procyon ([`46_procyon`](../46_procyon)) |
|---|---|---|
| Trackpad | Round, 35 mm | Rectangular, larger, multi-touch |
| USB ID (VID:PID) | `AFC5:BFC5` | `AFC6:BFC6` (firmware from July 2026 on) |

To see the USB ID:

- **Linux:** run `lsusb` and look for `lucky_studio Dilemma_4X6`.
- **Windows:** open Device Manager, find the keyboard, then go to Properties → Details → Hardware Ids.
- **macOS:** open System Information → USB.

Older Procyon firmware also used `AFC5:BFC5`, so if the ID says `AFC5` but your trackpad is rectangular, you have a Procyon board.

## Using VIA

VIA works in **Chrome, Edge or another Chromium browser**. Firefox and Safari don't support it.

### 1. Load the definition file (only needed once)

If VIA shows your keyboard as soon as you click **Authorize device**, skip to step 2.

1. Open [usevia.app](https://usevia.app) and go to **Settings** (the gear icon). Turn on **Show Design tab**.

   ![VIA settings with Show Design tab turned on](images/via-01-settings-design-tab.png)

2. Open the new **Design** tab, click **Load** and choose `dilemma_4x6_4.json` from this folder. A preview of the keyboard appears.

   ![VIA Design tab with the Dilemma 4x6 definition loaded](images/via-02-design-load-json.png)

### 2. Connect and edit keys

Go to **Configure** (the keyboard icon), click **Authorize device**, choose **Dilemma_4X6** and click **Connect**.

![VIA Configure tab showing the default keymap](images/via-03-keymap.png)

Click a key on the picture, then click the key you want it to send. Changes are saved on the keyboard right away. Use **Layer 0–3** at the top left to edit the other layers.

### 3. Turn on the knobs

The knobs are hidden in VIA until you switch them on. Open **Layouts** (second icon on the left) and turn on **Left Encoder** and **Right Encoder**. The two outer thumb keys then show as round knobs.

![VIA Layouts menu with both knobs turned on](images/via-04-layouts-knobs.png)

Click a knob to choose what turning it left, turning it right and pressing it does. Each layer can have different knob actions.

![Settings for the left knob](images/via-05-knob-settings.png)

With the knobs switched off, VIA can only change what *pressing* each knob does. Turning still works with the default actions.

### 4. Lighting and macros

- **Lighting** (light bulb icon): brightness, effect, speed and colour.

  ![VIA lighting menu](images/via-07-lighting.png)

- **Macros** (third icon): up to 16 macros. Assign them to keys from the **MACRO** tab of the key list.
- **Save + Load** (floppy disk icon): save your whole setup to a file. Do this before updating firmware.

### The trackpad

VIA **cannot see or change the trackpad**; everything about it is set in the firmware. With the default firmware:

- move one finger to move the pointer;
- **tap** to left-click;
- slide your finger **around the outer edge** to scroll (circular scroll).

Pointer speed, tap behaviour and scrolling can only be changed by editing the source code and rebuilding the firmware (see below).

The **CUSTOM** tab in VIA lists DPI, Sniping and Drag-scroll keys. The source code in this folder doesn't contain handlers for them, so with the default firmware they are expected to do nothing.

![The custom keys listed by the VIA definition](images/via-06-custom-keys.png)

### Changing the lighting from the keyboard

The **Lighting** menu changes the lighting from VIA. To change it from the keyboard itself, put lighting keys on a layer from the **LIGHTING** tab of the key list. They also work on a knob.

| Keys | Do they work? |
|---|---|
| Toggle, Mode +/−, Hue +/−, Saturation +/−, Brightness +/−, Effect speed +/− | Yes. Changes are saved on the keyboard. |
| Effect presets (Plain, Breathe, Rainbow, Swirl, Snake, Knight, Xmas, Gradient) | May not respond. They belong to QMK's older RGB underglow feature, and this board has per-key RGB. Use Mode +/− instead. |
| Backlight keys (`BL_…`) | No. The board has per-key RGB, not a single-colour backlight. |

### Tips

- **The Lighting menu is missing.** VIA shows it only when the loaded definition has a lighting section. Load `dilemma_4x6_4.json` from this folder again in the **Design** tab, then refresh the page.
- **Dragging with the trackpad.** Tapping clicks but can't hold the button down. Put a **Mouse 1** (left button) key on a layer and hold it while you move your finger on the trackpad.
- **Different knob actions per layer.** Each layer has its own knob settings. For example, the knobs could scroll on the base layer, change the volume on a second layer and set the brightness on a lighting layer.
- **Shortcuts without macros.** The **Any** key in the **SPECIAL** tab accepts QMK keycodes such as `C(KC_T)` (Ctrl+T) or `C(S(KC_TAB))` (Ctrl+Shift+Tab). This works on keys and knobs and doesn't use up one of the 16 macros.
- **Stuck on a layer.** Tap-toggle layer keys (`TT(n)`) lock their layer after five quick taps, and five more taps unlock it. If the same position on that layer holds a different key, you can't unlock it from the keyboard. Leave that position transparent (`▽`). Unplugging the keyboard always resets the layers.
- **Bootloader key.** A `QK_BOOT` key is handy for flashing, but one accidental press stops the keyboard until you flash it or replug it. Put it on a layer position you won't hit by mistake.

## Default keymap

The pictures show the default layers. `MO(1)` and `MO(2)` are the thumb keys next to Space and Enter: hold one to use that layer. `▽` means "same as the layer below".

**Layer 0 (base)**

![Default layer 0](images/default-layer0.png)

**Layer 1 (hold the left `MO(1)` key): F-keys and navigation**

![Default layer 1](images/default-layer1.png)

**Layer 2 (hold the right `MO(2)` key): symbols and number pad**

![Default layer 2](images/default-layer2.png)

Layer 3 is empty and no key switches to it by default. To use it, put `MO(3)` or `TG(3)` on a key (look in the **LAYERS** tab of the key list).

Default knobs: the **left knob scrolls** the page and the **right knob changes the volume**. Pressing a knob sends the key shown at that position (Win by default).

## Important: each half stores its own keymap

The keymap is stored in **whichever half the USB cable is plugged into**. If you set up VIA with the cable in the right half and then move the cable to the left half, you will get the left half's (default) keymap.

Either always plug the cable into the same half, or repeat your setup on the other half. The easiest way is to use **Save + Load**: save your layout with the cable in one half, then load the same file with the cable in the other half.

## Linux: allow the browser to access the keyboard

On Linux, VIA needs permission to talk to the keyboard. Create the file `/etc/udev/rules.d/70-dilemma-via.rules` containing:

```
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="afc5", ATTRS{idProduct}=="bfc5", TAG+="uaccess"
```

Then run `sudo udevadm control --reload && sudo udevadm trigger` and unplug and replug the keyboard.

## Flashing firmware

**Save your layout first** with VIA's **Save + Load**, because updating firmware may reset it. Flash **both halves** with the same `.uf2` file.

1. Plug the USB cable into the half you want to flash.
2. Put that half into bootloader mode. Any of these works:
   - **Reset button:** press the reset button twice quickly.
   - **Bootloader key:** in VIA, put the **Reset** key (`QK_BOOT`, in the **SPECIAL** tab) on a key and press it. This keeps your saved settings.
   - **Bootmagic:** hold the top-left key (Esc on the left half) while plugging in the cable. **This erases the saved keymap.**
3. A USB drive called **`RPI-RP2`** appears. Copy the `.uf2` file onto it.
4. The half restarts by itself when copying is done. Repeat for the other half.

If you used the bootloader key on one half, remember the keymap is stored per half: the other half may not have that key yet.

### Back up your current firmware

The `RPI-RP2` drive doesn't let you copy the existing firmware off. To make a backup before flashing something new, use Raspberry Pi's [picotool](https://github.com/raspberrypi/picotool) while the half is in bootloader mode:

```
picotool save -a backup-left.uf2
```

`-a` saves the whole flash, including your VIA settings. To restore, copy the backup `.uf2` onto the `RPI-RP2` drive like any firmware file.

## Building from source

The firmware is standard [QMK](https://docs.qmk.fm). The Cirque trackpad driver (`cirque_pinnacle_spi`) is part of QMK itself.

1. Set up QMK: see [QMK's getting started guide](https://docs.qmk.fm/newbs_getting_started).
2. Extract `dilemma.7z` and copy the `dilemma` folder to `keyboards/meetlab/dilemma` in your `qmk_firmware` folder.
3. Build: `qmk compile -kb meetlab/dilemma -km default`
4. The result is `meetlab_dilemma_default.uf2`. Flash it as described above.

Useful settings in `config.h`:

| Setting | Default | Meaning |
|---|---|---|
| `CIRQUE_PINNACLE_DIAMETER_MM` | `35` | Trackpad size |
| `CIRQUE_PINNACLE_TAP_ENABLE` | on | Tap to click |
| `POINTING_DEVICE_GESTURES_SCROLL_ENABLE` | on | Circular scroll around the edge |
| `POINTING_DEVICE_ROTATION_90` | on | Trackpad orientation |

The `readme.md` inside `dilemma.7z` describes a different keyboard (kafkasplit); you can ignore it.

## Hardware summary

| | |
|---|---|
| Controller | RP2040 in each half (16 MB flash) |
| Keys | 4×6 + 4 thumb keys per half, 56 total |
| Knobs | 1 per half (on the outer thumb position) |
| Trackpad | Cirque Pinnacle, 35 mm, right half, SPI |
| Lighting | 52 per-key RGB LEDs per half (WS2812) |
| Link between halves | Full-duplex serial |
| Firmware | QMK with VIA (protocol 12), not Vial |
| USB ID | `AFC5:BFC5` |
