# Matrix13x6 ZMK

这是 13x6 自制矩阵键盘的 ZMK 配置项目。

目标硬件：

- nRF52840 Pro Micro 兼容主控
- 13x6 矩阵，78 键
- 蓝牙 BLE
- USB Type-C 有线 HID
- 第一版不依赖 OLED、旋钮、RGB 或 GPIO 扩展芯片

## 当前状态

项目已经包含：

- `matrix13x6` shield
- 6 行 x 13 列的矩阵扫描配置
- 3 层 keymap：基础层、功能层、系统层
- 示例 combo
- GitHub Actions ZMK 构建配置

还需要你补充/确认：

- 主控板具体型号和 pinout
- 你的二极管方向
- 实际行列接线顺序

## 文件结构

```text
build.yaml
config/west.yml
config/matrix13x6.conf
config/boards/shields/matrix13x6/
  Kconfig.defconfig
  Kconfig.shield
  matrix13x6.keymap
  matrix13x6.overlay
  matrix13x6.zmk.yml
docs/pin-plan.md
```

## 构建

默认构建目标在 `build.yaml`：

```yaml
include:
  - board: nice_nano_v2
    shield: matrix13x6
```

如果你的板子不是 `nice_nano_v2` 兼容，需要把 `board` 改成对应的 ZMK board 名称。

## 下一步

1. 对照 `docs/pin-plan.md` 把 19 根矩阵线接到主控。
2. 修改 `matrix13x6.overlay` 里的 `row-gpios` 和 `col-gpios`。
3. 如果按键触发方向反了，切换：

```dts
diode-direction = "col2row";
```

或：

```dts
diode-direction = "row2col";
```

