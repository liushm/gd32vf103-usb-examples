# Longan Nano (GD32VF103) + J-Link + PlatformIO 搭建与烧录速查指南

> **核心方案**：`J-Link（WinUSB 免官方驱动）` + `OpenOCD 0.12` + `VS Code PlatformIO`  
> **适用对象**：Sipeed Longan Nano（**GD32VF103CBT6，RISC-V 内核**）+ 兼容版/正版 J-Link（实测为 J-Link V9，硬件 9.20）

---

## 一、硬件要点与接线

1. **芯片架构**：Longan Nano 是 **RISC-V**（`GD32VF103`），不是 ARM（`GD32F103`），调试**必须接 JTAG**（不能用 SWD）。
2. **J-Link 防变砖**：兼容版 J-Link（序列号常见为 `004294967295`）**不要装 SEGGER 官网最新版驱动，也不要升级固件**；直接用 WinUSB + OpenOCD 最精简且无盗版拦截。
3. **USB 数据线**：Longan Nano 多数批次省略了 Type-C 的 5.1kΩ CC 下拉电阻，请用 **USB-A 转 Type-C 数据线**（双头 C-to-C 线经常无反应）。

### J-Link (20-pin) ↔ Longan Nano 接线表

| J-Link 20-pin | Longan Nano | 说明 |
| :--- | :--- | :--- |
| **Pin 1 (`VTref`)** | `3V3` | 电平检测，**必须接** |
| **Pin 4 (`GND`)** | `GND` | 共地（偶数脚 4/6/8/10 任选） |
| **Pin 5 (`TDI`)** | `JTDI` | JTAG 数据输入 |
| **Pin 7 (`TMS`)** | `JTMS` | JTAG 模式选择 |
| **Pin 9 (`TCK`)** | `JTCK` | JTAG 时钟 |
| **Pin 13 (`TDO`)** | `JTDO` | JTAG 数据输出 |
| **Pin 15 (`nRST`)** | `RST` | 复位（建议接） |

---

## 二、驱动安装（极简 WinUSB，仅 1 分钟）

1. 插入 J-Link，下载运行开源绿色工具 [Zadig](https://github.com/pbatard/libwdi/releases)。
2. 菜单栏勾选 `Options` → `List All Devices`，下拉选择 **`J-Link`**（确认 USB ID 为 `1366` / `0101`）。
3. 右侧目标驱动选择 **`WinUSB`**，点击 **`Install Driver`**。

> 设备管理器中 `J-Link` 出现在 `通用串行总线设备 (USBDevice)` 下且无黄色感叹号即成功。

---

## 三、PlatformIO + `gd32v` 环境搭建（解决官方源下架）

在 VS Code 中安装 **PlatformIO IDE** 插件后，因官方源已下架旧版 `gd32v` 及其依赖包，按以下 4 步一次性补齐本地 `~/.platformio/`：

### 1. 安装平台、RISC-V 编译器与 OpenOCD 0.12
在 PowerShell 中执行：

```powershell
$pio = "$env:USERPROFILE\.platformio\penv\Scripts\pio.exe"
& $pio pkg install -g -p https://github.com/sipeed/platform-gd32v.git
& $pio pkg install -g -t nuclei/toolchain-riscv-gcc-nuclei -t platformio/tool-openocd
```

### 2. 补齐固件库 `framework-gd32vf103-sdk`
```powershell
git clone --depth 1 https://github.com/riscv-mcu/GD32VF103_Firmware_Library.git gd32_sdk_tmp
$dst = "$env:USERPROFILE\.platformio\packages\framework-gd32vf103-sdk"
New-Item -ItemType Directory -Force -Path $dst | Out-Null
Copy-Item "gd32_sdk_tmp\Firmware\*" $dst -Recurse -Force
Copy-Item "gd32_sdk_tmp\Template\gd32vf103_libopt.h" "$dst\GD32VF103_standard_peripheral\Include\" -Force

# 注意：必须写入无 BOM 的 UTF-8，否则 PlatformIO 会报 Unexpected UTF-8 BOM
$json = '{"name": "framework-gd32vf103-sdk", "version": "1.0.0", "description": "GigaDevice GD32VF103 Firmware Library"}'
[System.IO.File]::WriteAllText("$dst\package.json", $json, (New-Object System.Text.UTF8Encoding $false))
```

### 3. 补齐 OpenOCD 0.12 的 GD32VF103 双 TAP 定义
打开 `~/.platformio/packages/tool-openocd/openocd/scripts/target/gd32vf103.cfg`，在 `jtag newtap $_CHIPNAME cpu ...` 下方加一行：

```tcl
jtag newtap $_CHIPNAME cpu -irlen 5 -expected-id 0x1000563d
jtag newtap $_CHIPNAME bs -irlen 5 -expected-id 0x790007a3
```

### 4. 修改本地 `gd32v` 平台映射（对接新工具包）
编辑 `~/.platformio/platforms/gd32v/` 下的 3 个文件：

* **`platform.json`**：
  * `framework-gd32vf103-sdk`：删除 `"owner": "platformio"`（使用本地包）；
  * `toolchain-gd32v` → 改为 `toolchain-riscv-gcc-nuclei`（`"owner": "nuclei"`, `"version": "~9.2.1"`）；
  * `tool-openocd-gd32v` → 改为 `tool-openocd`（`"owner": "platformio"`, `"version": "~3.1200.0"`）。
* **`platform.py`**：
  * `configure_default_packages` 中：非 `serial` 时移除 `tool-gd32vflash`，非 `dfu` 时移除 `tool-dfuutil`，`jlink` 等开启 `tool-openocd`；
  * OpenOCD 参数中：脚本路径改为 `$PACKAGE_DIR/openocd/scripts`，频率命令改为 `adapter speed 1000`，`package` 改为 `tool-openocd`。
* **`builder/main.py`**：
  * `upload_protocol in debug_tools` 分支改取 `tool-openocd` 目录，将 `$PACKAGE_DIR` 替换为实际路径，烧录命令改为：
    `-c "program {$SOURCE} verify reset exit"`。

> 只要保留好 `~/.platformio/` 目录，后续新建或克隆任何 `platform = gd32v` 工程都能直接编译烧录，无需修改代码仓库。

---

## 四、项目配置与编译烧录流程

1. **打开工程**：在 VS Code 中**单独打开包含 `platformio.ini` 的子目录**（例如 [`usb-serial-uart0/`](usb-serial-uart0/)，不要打开多工程外层总目录）。
2. **`platformio.ini` 标准配置**：
   ```ini
   [env:sipeed-longan-nano]
   platform = gd32v
   board = sipeed-longan-nano
   framework = gd32vf103-sdk
   upload_protocol = jlink
   debug_tool = jlink   ; 可选，需要按 F5 单步调试时加上
   ```
3. **编译与烧录**：
   * 左侧 PlatformIO 图标 → `Project Tasks` → `sipeed-longan-nano` → `General` → 点 **`Build`** 编译、点 **`Upload`** 一键烧录。
   * 终端出现 `** Verified OK **` 与 `[SUCCESS]` 即烧录完成并已自动复位运行。

---

## 五、常见踩坑速查表

| 现象 / 报错 | 原因 | 解决方法 |
| :--- | :--- | :--- |
| `UnknownPackageError: gd32v / framework-gd32vf103-sdk / tool-gd32vflash` | PlatformIO 官方源已下架旧包 | 按第三节配置本地 `~/.platformio/` 并在 `platform.py` 排除未使用的 uploader |
| `Unexpected UTF-8 BOM` | PowerShell `Set-Content -Encoding UTF8` 带 BOM | 改用无 BOM UTF-8 写入 `package.json` |
| `fatal error: gd32vf103_libopt.h` | SDK 缺少默认外设配置头文件 | 复制 `Template/gd32vf103_libopt.h` 到 `GD32VF103_standard_peripheral/Include/` |
| `Failed to write flash ;; rp = 0x0` / `Verify Failed` | 旧版 `tool-openocd-nuclei` (2020) 擦写 GD32VF103 有 Bug | 换用官方新版 **OpenOCD 0.12** (`platformio/tool-openocd`) |
| 板子插电脑完全不出 COM 口 | 用了 C-to-C 线/充电线，或当前固件未开 USB | 换 **USB-A 转 Type-C 数据线**；按住 `BOOT0` + 点按 `RESET` 进 DFU（`VID_28E9&PID_0189`）可秒测线和硬件 |
| `usb-serial-uart0` 出了 `COMx` 但发送无回显 | 它是 USB ↔ `USART0` 透传模块 | 用杜邦线短接板子 `T0 (PA9)` 和 `R0 (PA10)` 即可回环自测 |
