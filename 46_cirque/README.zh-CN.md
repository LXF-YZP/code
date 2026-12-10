# Dilemma 4x6 — Cirque 触控板版

[English](README.md)

56 键分体键盘（每侧 4×6 + 4 个拇指键），右半边带 **圆形 Cirque 触控板**，**左右各一个旋钮**，单键 RGB，每半边各有一颗 RP2040 主控。设计基于开源的 [Dilemma Max](https://github.com/Bastardkb/dilemma)。

固件为 QMK，支持 **VIA**：无需安装任何软件，在浏览器打开 [usevia.app](https://usevia.app) 即可修改按键、旋钮、宏和灯光。

## 本文件夹中的文件

| 文件 | 说明 |
|---|---|
| `meetlab_dilemma_default.uf2` | 可直接刷入的固件（左右两半用同一个文件）。 |
| `dilemma_4x6_4.json` | VIA 配置文件。如果 VIA 识别不到键盘，请加载此文件（见下文）。 |
| `dilemma.7z` | 固件的 QMK 源代码。 |
| `images/` | 本说明使用的截图。 |

## 我的键盘是哪个版本？

本键盘有两种触控板版本，需要 **不同的固件**。刷错固件会导致触控板无法使用。

| | Cirque（本文件夹） | Procyon（[`46_procyon`](../46_procyon)） |
|---|---|---|
| 触控板 | 圆形，35 mm | 长方形，更大，支持多点触控 |
| USB ID (VID:PID) | `AFC5:BFC5` | `AFC6:BFC6`（2026 年 7 月起的固件） |

查看 USB ID 的方法：

- **Linux：** 运行 `lsusb`，找到 `lucky_studio Dilemma_4X6`。
- **Windows：** 打开设备管理器，找到键盘，进入 属性 → 详细信息 → 硬件 ID。
- **macOS：** 打开 系统信息 → USB。

旧版 Procyon 固件也使用 `AFC5:BFC5`。如果 ID 显示 `AFC5`，但触控板是长方形的，那就是 Procyon 版。

## 使用 VIA

VIA 需要 **Chrome、Edge 或其他 Chromium 内核浏览器**。Firefox 和 Safari 不支持。

### 1. 加载配置文件（只需一次）

如果点击 **Authorize device** 后 VIA 能直接显示键盘，可跳到第 2 步。

1. 打开 [usevia.app](https://usevia.app)，进入 **Settings**（齿轮图标），打开 **Show Design tab**。

   ![VIA 设置中打开 Show Design tab](images/via-01-settings-design-tab.png)

2. 打开新出现的 **Design** 页，点击 **Load**，选择本文件夹中的 `dilemma_4x6_4.json`。页面上会出现键盘预览。

   ![在 Design 页加载 Dilemma 4x6 配置文件](images/via-02-design-load-json.png)

### 2. 连接并修改按键

进入 **Configure**（键盘图标），点击 **Authorize device**，选择 **Dilemma_4X6**，再点击 **Connect**。

![VIA Configure 页显示默认键位](images/via-03-keymap.png)

先点击图中的某个键，再点击你想让它输出的按键。修改会立即保存到键盘中。左上角的 **Layer 0–3** 用于切换并编辑其他层。

### 3. 启用旋钮

VIA 默认不显示旋钮，需要手动打开。进入 **Layouts**（左侧第二个图标），打开 **Left Encoder** 和 **Right Encoder**。之后最外侧的两个拇指键会显示为圆形旋钮。

![Layouts 菜单中打开两个旋钮](images/via-04-layouts-knobs.png)

点击旋钮，即可设置左转、右转和按下时的功能。每一层可以设置不同的旋钮功能。

![左旋钮的设置](images/via-05-knob-settings.png)

如果不打开旋钮，VIA 只能修改旋钮 *按下* 的功能，旋转仍按默认功能工作。

### 4. 灯光和宏

- **Lighting**（灯泡图标）：亮度、灯效、速度和颜色。

  ![VIA 灯光菜单](images/via-07-lighting.png)

- **Macros**（第三个图标）：最多 16 个宏。在按键列表的 **MACRO** 页把宏分配给按键。
- **Save + Load**（软盘图标）：把整套配置保存为文件。升级固件前请先保存。

### 触控板

VIA **无法识别或修改触控板**，触控板的所有行为都由固件决定。默认固件下：

- 单指移动即可移动光标；
- **轻点** 为左键单击；
- 手指沿 **外圈边缘滑动** 可滚动页面（环形滚动）。

光标速度、轻点和滚动方式只能通过修改源代码并重新编译固件来调整（见下文）。

VIA 的 **CUSTOM** 页列出了 DPI、Sniping（精确模式）和 Drag-scroll（拖动滚动）按键。本文件夹的源代码中没有这些按键的处理程序，因此在默认固件下它们预计不起作用。

![VIA 配置文件中列出的自定义按键](images/via-06-custom-keys.png)

### 用键盘调节灯光

**Lighting** 菜单是在 VIA 中调节灯光。如果想直接用键盘调节，请从按键列表的 **LIGHTING** 页把灯光键放到某一层。灯光键也可以设置在旋钮上。

| 按键 | 是否有效 |
|---|---|
| 开关、Mode +/−、色相 +/−、饱和度 +/−、亮度 +/−、灯效速度 +/− | 有效。修改会保存在键盘中。 |
| 灯效预设（Plain、Breathe、Rainbow、Swirl、Snake、Knight、Xmas、Gradient） | 可能无反应。这些按键属于 QMK 旧的 RGB 底灯功能，而本键盘是单键 RGB。请改用 Mode +/−。 |
| 背光键（`BL_…`） | 无效。本键盘是单键 RGB，没有单色背光。 |

### 使用技巧

- **看不到 Lighting 菜单。** 只有加载的配置文件包含灯光部分时，VIA 才会显示该菜单。请在 **Design** 页重新加载本文件夹中的 `dilemma_4x6_4.json`，然后刷新页面。
- **用触控板拖动。** 轻点可以单击，但不能按住不放。在某一层放一个 **Mouse 1**（左键）按键，按住它的同时在触控板上移动手指即可拖动。
- **每层设置不同的旋钮功能。** 每一层的旋钮设置是独立的。例如：基础层滚动页面，第二层调节音量，灯光层调节亮度。
- **不用宏也能设置组合键。** **SPECIAL** 页中的 **Any** 键可以输入 QMK 键码，例如 `C(KC_T)`（Ctrl+T）或 `C(S(KC_TAB))`（Ctrl+Shift+Tab）。按键和旋钮都可以使用，而且不占用 16 个宏的名额。
- **卡在某一层。** 点按切换层键（`TT(n)`）快速点按五次会锁定该层，再点五次解锁。如果该层的同一位置设置了其他按键，就无法用键盘解锁。请把该位置设为透明（`▽`）。拔掉键盘重新插入总能重置所有层。
- **Bootloader 键。** `QK_BOOT` 键刷固件时很方便，但误按一次键盘就会停止工作，直到刷入固件或重新插拔。请把它放在不容易误按的层和位置上。

## 默认键位

下图为默认各层。`MO(1)` 和 `MO(2)` 是 Space 和 Enter 旁边的拇指键，按住即可使用对应的层。`▽` 表示"与下一层相同"。

**第 0 层（基础层）**

![默认第 0 层](images/default-layer0.png)

**第 1 层（按住左侧 `MO(1)`）：F 键和方向导航**

![默认第 1 层](images/default-layer1.png)

**第 2 层（按住右侧 `MO(2)`）：符号和数字小键盘**

![默认第 2 层](images/default-layer2.png)

第 3 层为空，默认没有按键可以切换到该层。如需使用，请在某个键上设置 `MO(3)` 或 `TG(3)`（在按键列表的 **LAYERS** 页）。

默认旋钮：**左旋钮滚动页面**，**右旋钮调节音量**。按下旋钮时输出该位置显示的按键（默认为 Win）。

## 重要：左右两半各自保存键位

键位保存在 **插着 USB 线的那一半** 中。如果你在线插右半边时用 VIA 设置好键位，之后把线改插到左半边，得到的是左半边（默认）的键位。

解决方法：始终把线插在同一半边，或者在另一半边上重复设置。最简单的方法是用 **Save + Load**：线插在一边时保存配置文件，再把线插到另一边，加载同一个文件。

## Linux：允许浏览器访问键盘

在 Linux 上，VIA 需要权限才能访问键盘。新建文件 `/etc/udev/rules.d/70-dilemma-via.rules`，内容为：

```
KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="afc5", ATTRS{idProduct}=="bfc5", TAG+="uaccess"
```

然后运行 `sudo udevadm control --reload && sudo udevadm trigger`，并重新插拔键盘。

## 刷写固件

**请先用 VIA 的 Save + Load 保存配置**，因为升级固件可能会重置键位。左右 **两半都要刷**，使用同一个 `.uf2` 文件。

1. 把 USB 线插到要刷写的那一半。
2. 让这一半进入 bootloader 模式，以下任一方法均可：
   - **复位按钮：** 快速按两下复位按钮。
   - **Bootloader 键：** 在 VIA 中把 **Reset** 键（`QK_BOOT`，在 **SPECIAL** 页）设置到某个键上，然后按下它。此方法会保留已保存的配置。
   - **Bootmagic：** 按住左上角的键（左半边的 Esc）的同时插入 USB 线。**此方法会清除已保存的键位。**
3. 电脑上会出现名为 **`RPI-RP2`** 的 U 盘。把 `.uf2` 文件复制进去。
4. 复制完成后该半边会自动重启。再对另一半重复以上步骤。

如果你在其中一半上使用了 Bootloader 键，请记住键位是按半边保存的：另一半可能还没有这个键。

### 备份当前固件

`RPI-RP2` U 盘不能直接复制出现有固件。如需在刷新固件前备份，请在该半边处于 bootloader 模式时使用树莓派的 [picotool](https://github.com/raspberrypi/picotool)：

```
picotool save -a backup-left.uf2
```

`-a` 会保存整个闪存，包括 VIA 设置。恢复时，像刷普通固件一样把备份的 `.uf2` 复制到 `RPI-RP2` 即可。

## 从源代码编译

固件为标准 [QMK](https://docs.qmk.fm)。Cirque 触控板驱动（`cirque_pinnacle_spi`）已包含在 QMK 中。

1. 搭建 QMK 环境：参见 [QMK 入门指南](https://docs.qmk.fm/newbs_getting_started)。
2. 解压 `dilemma.7z`，把 `dilemma` 文件夹复制到 `qmk_firmware` 中的 `keyboards/meetlab/dilemma`。
3. 编译：`qmk compile -kb meetlab/dilemma -km default`
4. 生成的文件为 `meetlab_dilemma_default.uf2`，按上文方法刷入。

`config.h` 中常用的设置：

| 设置 | 默认值 | 含义 |
|---|---|---|
| `CIRQUE_PINNACLE_DIAMETER_MM` | `35` | 触控板尺寸 |
| `CIRQUE_PINNACLE_TAP_ENABLE` | 开 | 轻点单击 |
| `POINTING_DEVICE_GESTURES_SCROLL_ENABLE` | 开 | 沿边缘环形滚动 |
| `POINTING_DEVICE_ROTATION_90` | 开 | 触控板方向 |

`dilemma.7z` 中的 `readme.md` 描述的是另一款键盘（kafkasplit），可以忽略。

## 硬件规格

| | |
|---|---|
| 主控 | 每半边一颗 RP2040（16 MB 闪存） |
| 按键 | 每半边 4×6 + 4 个拇指键，共 56 键 |
| 旋钮 | 每半边 1 个（位于最外侧拇指键位置） |
| 触控板 | Cirque Pinnacle，35 mm，右半边，SPI |
| 灯光 | 每半边 52 颗单键 RGB 灯（WS2812） |
| 左右连接 | 全双工串口 |
| 固件 | QMK + VIA（协议版本 12），不是 Vial |
| USB ID | `AFC5:BFC5` |
