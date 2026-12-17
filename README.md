# BA PowerBank MV1.0 — Web Bluetooth 远程调试上位机 (`v0.0.8`)

零依赖单文件响应式网页调试上位机（`index.html`），基于浏览器原生 **Web Bluetooth API** 与蓝牙串口透传调试服务（`0xFF30`）及 FOTA 固件升级服务（`0xFF12`）交互，同时兼容电脑宽屏与手机竖屏。

## 主要功能

- **实时调试终端 (`0xFF30`)**：`0xFF31` Write CLI / `0xFF32` Notify 日志分片重组，支持关键词过滤、时间戳、仅看 CLI 回显、暂停显示、导出 `.log` 日志、`Tab` 自动补全、上下键历史及 `63 B` UTF-8 长度校验。
- **全量指令与外设强控**：支持 `status`、`bms`、`adc`、`nfc`、`pogo [force 0|1]`、`lease [start|end]`、`fault [clear]`、`led [0-100|ma 0-150]`（三档恒流 `0`/`50mA`/`100mA`/`150mA`）、`usb <0|1|force 0|1>`、`ota [force 0|1]`、`log <on|off|clear>`、`reboot`。
- **可视化仪表盘 & 自检**：BMS 四串电芯电压条与压差、ADC 过压/欠压/过流标红、Pogo 在位与充电强控、NFC 与租期状态（含剩余租期与断电续算检查点提示）、交互式位域/枚举解码器，以及一键硬件自检报告。
- **FOTA 固件升级 (`0xFF12`)**：支持云端固件库（Cloudflare Pages `manifest.json` 拉取、自动选中 `latest`、字节长度/`POT\0`/SHA-256 校验与自动填入 `fota_ver_u16`）、本地 `.fot` 文件选择/拖拽兜底、版本查询、断点续传、分包间隔调节、实时进度与速率显示，以及无电池台架调试的 `ota force 1` 快捷放行。
- **离线模拟模式**：内置完整仿真设备，点击「模拟设备」即可在无硬件或非蓝牙环境下演练全部功能。

## 浏览器兼容性

| 平台 | 推荐浏览器 | 说明 |
| --- | --- | --- |
| Windows / macOS | Chrome、Edge | 原生支持 Web Bluetooth |
| Android 手机 | Chrome、Edge | 原生支持 Web Bluetooth |
| iPhone / iPad (iOS) | **Bluefy** | iOS Safari 不支持 Web Bluetooth，需在 App Store 安装免费应用 Bluefy 打开本页面 |

> 注意：浏览器安全策略要求 `navigator.bluetooth` 必须运行在 **`https://`** 或 **`http://localhost`** 环境下，不能直接 `file://` 双击打开。

## Cloudflare Pages 部署说明

本仓库仅包含纯静态文件，无需构建步骤，可直接接入 Cloudflare Pages：

- **Framework preset（框架预设）**：`None`
- **Build command（构建命令）**：留空
- **Build output directory（构建输出目录）**：`/`（根目录）

## 本地预览

```bash
python -m http.server 8080
```

然后用 Chrome / Edge 访问 `http://localhost:8080`。
