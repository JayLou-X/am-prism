# AM Prism

基于上游 [AM++](https://github.com/Zennmn/AM-plus-plus) 打造的 **Apple Music Android 12 (SDK 31) / HarmonyOS 4.x 液态玻璃定制增强版**历史版本发布归档仓库。

本仓库仅托管 `README.md`、`LICENSE` 及历代构建产物（GitHub Releases），每个版本均附带对应的 `.sha256` 校验文件。

## 核心特性

- **液态玻璃底栏与悬浮状态栏逐字歌词**：针对 Android 12 / HarmonyOS 4.x 优化玻璃光学渲染与高对比可读性，支持原生词级时间轴逐字扫光与多款免费商用字体。
- **iOS 灵动岛播放中心**：长按胶囊 `200ms` 下滑果冻展开播放中心（全宽等距大按钮、专辑封面柔光底、一体化歌词偏移校准条、NextUp 3 下一首预览与移除）；长按左右滑弹性切歌。
- **无障碍短按穿透（方案 B）**：短按胶囊穿透点击下层应用，长按保留操控，附带鸿蒙防自关保活指引。
- **横屏沉浸多主题播放器**：整合流光 / 双栏 / 时计 / 浮名 / 星尘 3D 等多种视觉风格与封面实时配色。
- **智能防重复随机播放与低耗音频增强**：跨重启记住冷却牌堆防重复；支持同进程 `DynamicsProcessing` 10 段均衡/AutoEq、人声减弱滑块、Mitsuha 液态声波与歌词海报工坊，后台按需门控零无谓耗电。
- **插件生态兼容**：内置融合常用扩展能力，同时保持对原生 AM++ 插件的兼容。

## 版本号命名规范与 Release 资产

- **主版本**：例如 `AMPrism-v2.0.0-AppleMusic7.1.0-1635-sdk31.20.apks`（对应 Tag：`am1635-prism-sdk31.20`）。
- **Bug 修复版**：在主版本编号后追加 `0` 并递增，例如 `sdk31.201`、`sdk31.202`、`sdk31.203`……
- **历史早期包**：`am1629-ampp-sdk31.*`（AM++ 早期嵌入版）、`am1629-prism-sdk31.*`（Apple Music 7.1.0 `1629`）。
- 每个 Release 均提供：
  - `*.apks`：分包集合（`base.apk`、`config.arm64_v8a.apk`、`config.xxhdpi.apk`）
  - `*.apks.sha256`：SHA-256 完整性校验值

## 安装说明

> 嵌入版与官方商店版 Apple Music 签名不同，无法直接共存或覆盖官方版；升级同系列 AM Prism 版本可直接覆盖安装并保留数据。

1. 前往 [Releases](https://github.com/JayLou-X/am-prism/releases) 下载对应版本的 `.apks` 与 `.sha256`（建议先核对 SHA-256）。
2. **手机端安装**：使用 SAI（Split APKs Installer）或 MT 管理器导入 `.apks` 安装。
3. **电脑 ADB 覆盖安装**：解压 `.apks` 后执行：
   ```bash
   adb install-multiple -r base.apk config.arm64_v8a.apk config.xxhdpi.apk
   ```
4. 首次安装后在 Apple Music → 设置 → **AM Prism 模块设置** 中按需开启悬浮窗、无障碍穿透与防自关保活。

## 开源许可

本项目模块部分遵循上游 [AM++](https://github.com/Zennmn/AM-plus-plus) 的 **GNU General Public License v3.0 (GPL-3.0)** 协议开源，完整许可文本见 [LICENSE](LICENSE)。

## 免责声明

- Apple Music 为 Apple Inc. 的注册商标；本项目与 Apple Inc. 无任何关联。
- 本仓库归档包仅供个人技术研究、界面定制交流与历史版本备份使用，请支持并订阅正版 Apple Music 服务。
