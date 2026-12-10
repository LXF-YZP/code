# Dilemma 4x6 — Procyon 触控板版

[English](README.md)

与 [Cirque 版](../46_cirque) 相同的 56 键分体键盘，但右半边是更大的长方形 **Procyon 多点触控触控板**。每半边各有一个旋钮、单键 RGB 和一颗 RP2040 主控。固件为 QMK，支持 **VIA**。

## 本文件夹中的文件

| 文件 | 说明 |
|---|---|
| `meetlab_dilemma_procyon_default.uf2` | 可直接刷入的固件（左右两半用同一个文件）。 |
| `dilemma_4x6_4.json` | VIA 配置文件。如果 VIA 识别不到键盘，请加载此文件。 |
| `guitar_procyon.zip` | 固件的 QMK 源代码。 |

## 确认这是你的版本

Cirque 版和 Procyon 版需要 **不同的固件**。刷错固件会导致触控板无法使用。

| | Cirque（[`46_cirque`](../46_cirque)） | Procyon（本文件夹） |
|---|---|---|
| 触控板 | 圆形，35 mm | 长方形，更大，支持多点触控 |
| USB ID (VID:PID) | `AFC5:BFC5` | `AFC6:BFC6`（2026 年 7 月起的固件） |

使用旧版固件的 Procyon 键盘会显示 `AFC5:BFC5`。不确定时请看触控板形状。在 Linux、Windows 和 macOS 上查看 USB ID 的方法见 [Cirque 说明](../46_cirque/README.zh-CN.md)。

刷入本文件夹的固件后，键盘的 USB ID 为 `AFC6:BFC6`，与本文件夹中的 `dilemma_4x6_4.json` 匹配。

## 使用 VIA

VIA 的用法与 Cirque 版完全相同。请参照 [Cirque 说明](../46_cirque/README.zh-CN.md) 中带截图的步骤，但要加载 **本文件夹** 中的 `dilemma_4x6_4.json`。简要步骤：

1. 在 [usevia.app](https://usevia.app)（Chrome 或 Edge）中进入 **Settings**，打开 **Show Design tab**。在 **Design** 页加载 `dilemma_4x6_4.json`。
2. 在 **Configure** 页点击 **Authorize device**，选择 **Dilemma_4X6**。
3. 如需设置旋钮，进入 **Layouts**，打开 **Left Encoder** 和 **Right Encoder**。

需要注意（详见 [Cirque 说明](../46_cirque/README.zh-CN.md)）：

- **VIA 无法修改触控板。** 触控板的行为由固件决定。
- **左右两半各自保存键位。** 键位来自插着 USB 线的那一半。
- VIA **CUSTOM** 页中的 DPI、Sniping 和 Drag-scroll 按键，在本文件夹的源代码中没有对应的处理程序。
- 灯光键、每层不同的旋钮功能、不用宏设置组合键，以及如何避免卡在某一层，见 Cirque 说明中的"用键盘调节灯光"和"使用技巧"两节。
- 在 Linux 上，需要添加 udev 规则让浏览器访问键盘。请使用本版本的 ID：

  ```
  KERNEL=="hidraw*", SUBSYSTEM=="hidraw", ATTRS{idVendor}=="afc6", ATTRS{idProduct}=="bfc6", TAG+="uaccess"
  ```

## 刷写固件

刷写方法与 Cirque 版相同：让一半进入 bootloader 模式，把 `.uf2` 复制到 **`RPI-RP2`** U 盘，再对另一半重复。进入 bootloader 的三种方法以及如何先备份现有固件，见 Cirque 说明中的"刷写固件"一节。

## 从源代码编译

Procyon 触控板使用的 `maxtouch` 数字化仪驱动 **不在标准 QMK 中**，而是在 Procyon 触控板设计者的分支 [george-norton/qmk_firmware](https://github.com/george-norton/qmk_firmware/tree/multitouch_experiment) 的 `multitouch_experiment` 分支里。

1. 克隆该分支：
   `git clone -b multitouch_experiment https://github.com/george-norton/qmk_firmware.git`
2. 搭建 QMK 编译环境：参见 [QMK 入门指南](https://docs.qmk.fm/newbs_getting_started)。
3. 解压 `guitar_procyon.zip`，把 `guitar_procyon` 文件夹复制到 `keyboards/meetlab/dilemma_procyon`。
4. 编译：`qmk compile -kb meetlab/dilemma_procyon -km default`

触控板通过 I2C 连接（`GP2` SDA、`GP3` SCL、运动检测引脚 `GP11`），详见 `config.h`。压缩包中的 `readme.md` 描述的是另一款键盘（kafkasplit），可以忽略。
