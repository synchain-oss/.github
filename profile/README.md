<p align="center"><img src="../branding/readme/banner.webp" alt="Synchain. Sidechain your sound. Sync your team." width="100%"></p>
<p align="center"><sub>示意图：几款插件的真实界面摆在品牌背景上。 / Illustration: real plugin interfaces arranged on the brand background.</sub></p>

<p align="center">官网：<a href="https://www.synchain.cn/zh">www.synchain.cn</a> · Website: <a href="https://www.synchain.ca/">www.synchain.ca</a></p>

Synchain 是一站式音乐与音频制作协作平台，在浏览器里运行。平台本身闭源；跑在你自己电脑上的插件和工具，都在这里开源。想用哪个项目，就打开它的 README；有发布版的，到它的 Releases 页下载。

Synchain is an all-in-one music and audio production collaboration platform that runs in the browser. The platform is closed source; the plugins and tools that run on your own machine are open here. Pick a project and open its README. If it has a release, download it from its Releases page.

## 插件 / Plugins

| 项目 / Project | 简介与状态 / About and status |
|---|---|
| **[Synchain Bridge](https://github.com/synchain-oss/synchain-bridge)**<br><a href="https://github.com/synchain-oss/synchain-bridge"><img src="../branding/readme/card-bridge.webp" alt="Synchain Bridge" width="260"></a><br><sub>1.6.2 的插件面板，演示数据<br>The 1.6.2 plugin panel, demo data</sub> | 把 DAW 里的声音送进浏览器里的 Synchain 房间，让远端的协作者直接听到。<br>Sends your DAW's sound to a Synchain room in the browser, so remote collaborators hear it.<br><br>**状态：** 现在能下载的是 v1.6.0；1.6.2 还没有发布。<br>**Status:** v1.6.0 can be downloaded today; 1.6.2 is not published yet.<br><br>[产品页](https://www.synchain.cn/zh/bridge) · [Product page](https://www.synchain.ca/bridge) · GPL-3.0-or-later |
| **[SCVB](https://github.com/synchain-oss/scvb)**<br><a href="https://github.com/synchain-oss/scvb"><img src="../branding/readme/card-scvb.webp" alt="SCVB" width="260"></a><br><sub>SCVB Output，开发中的界面，演示数据<br>SCVB Output, interface in development, demo data</sub> | 多轨人声的自动声像与音量平衡。<br>Automatic pan and level balancing for many vocal tracks.<br><br>**状态：** 预发布版 [v0.11.0-beta.1](https://github.com/synchain-oss/scvb/releases/tag/v0.11.0-beta.1)，Windows VST3；macOS 版还没有发布。<br>**Status:** pre-release [v0.11.0-beta.1](https://github.com/synchain-oss/scvb/releases/tag/v0.11.0-beta.1), VST3 for Windows; the macOS build is not published yet.<br><br>[产品页](https://www.synchain.cn/zh/scvb) · [Product page](https://www.synchain.ca/scvb) · GPL-3.0-or-later |
| **[Synchain Rinne（回环）](https://github.com/synchain-oss/rinne)**<br><a href="https://github.com/synchain-oss/rinne"><img src="../branding/readme/card-rinne.webp" alt="Rinne" width="260"></a><br><sub>Rinne Input，开发中的界面，演示数据<br>Rinne Input, interface in development, demo data</sub> | 一对反馈插件，把通道信号回送给自己，环路延迟由你设定。<br>A plugin pair that feeds a channel back into itself, with a loop delay you set.<br><br>**状态：** 开发中，还没有发布版。<br>**Status:** in development, no release yet.<br><br>GPL-3.0-or-later |
| **[Synchain Miciri（見切り）](https://github.com/synchain-oss/miciri)**<br><a href="https://github.com/synchain-oss/miciri"><img src="../branding/readme/card-miciri.webp" alt="Miciri" width="260"></a><br><sub>报告页，在 REAPER 里截取，开发中的版本<br>Report page, captured in REAPER, development build</sub> | 录人声前检查增益、距离、话筒方向、房间和噪声，告诉你最该先改什么。<br>Checks gain, distance, mic direction, room and noise before you record vocals, and tells you what to change first.<br><br>**状态：** 开发中，还没有发布版。<br>**Status:** in development, no release yet.<br><br>GPL-3.0-or-later |

## 工具 / Tools

| 项目 / Project | 简介与状态 / About and status |
|---|---|
| **[Synchain CLI](https://github.com/synchain-oss/synchain-cli)** | 在终端里管理 Synchain 项目，也方便脚本和 AI agent 使用。<br>Manage Synchain projects from the terminal, by hand, from a script or with an AI agent.<br><br>**状态：** 最新发布版 v0.10.0，在 npm 上。<br>**Status:** newest release v0.10.0, on npm.<br><br>MIT |
| **[reaper-harness](https://github.com/synchain-oss/reaper-harness)**<br><a href="https://github.com/synchain-oss/reaper-harness"><img src="../branding/readme/card-reaper-harness.webp" alt="reaper-harness" width="260"></a><br><sub>一次真实运行的输出，被测的是工具自带的测试效果器，其中的 FAIL 是故意放的<br>Output of a real run on the harness's own test effect; the one FAIL is deliberate</sub> | 给插件开发者：在 Windows 上用 REAPER 无人值守地测试 VST3 效果器。<br>For plugin developers: unattended REAPER tests for VST3 effects on Windows.<br><br>**状态：** 预览版 v0.2.1 已发布。<br>**Status:** preview release v0.2.1.<br><br>MIT |
| **[luna-tools](https://github.com/synchain-oss/luna-tools)** | 给插件开发者：在 Universal Audio LUNA 里测试音频插件的命令行工具（非官方）。<br>For plugin developers: command-line tools for testing audio plugins in Universal Audio LUNA (unofficial).<br><br>**状态：** 还没有发布版。<br>**Status:** no release yet.<br><br>MIT |
| **[synchain-bwe](https://github.com/synchain-oss/synchain-bwe)**<br><a href="https://github.com/synchain-oss/synchain-bwe"><img src="../branding/readme/card-synchain-bwe.webp" alt="synchain-bwe" width="260"></a><br><sub>真实输出：电脑合成人声的频谱，处理前（左）与处理后（右）<br>Real output: spectrogram of a computer voice before (left) and after (right)</sub> | 在本机给带宽不够的人声补上缺的高频，例如 16、22.05 或 24 kHz 的 AI 人声。<br>Adds the missing high band to band-limited voices, such as AI voices made at 16, 22.05 or 24 kHz, on your own computer.<br><br>**状态：** 早期版本，还没有发布版，从源码安装。详细测量只做过一个声音；另外六个声音跑过短片段，只查了电平。<br>**Status:** early version, no release yet; install from source. Measured in detail on one voice; six more voices had short runs with a level check only.<br><br>MIT |

其他工具：[paper-review-kit](https://github.com/synchain-oss/paper-review-kit)，一个 Claude Code 插件，给你自己的论文做模拟同行评审（MIT，还没有发布版）。<br>
Other tools: [paper-review-kit](https://github.com/synchain-oss/paper-review-kit), a Claude Code plugin that runs a simulated peer review of your own paper (MIT, no release yet).

## OpenTune

让 AI agent 操作开源 AI 人声修音软件 OpenTune。OpenTune 是 DAYA STUDIO 的项目，官方仓库和唯一官方发布渠道是 [YuFeng926/OpenTune](https://github.com/YuFeng926/OpenTune)；这里发布的都不是 OpenTune 官方版本。

Lets AI agents operate OpenTune, the open-source AI vocal pitch-correction app. OpenTune is a project of DAYA STUDIO; its official repository and only official distribution channel is [YuFeng926/OpenTune](https://github.com/YuFeng926/OpenTune). Nothing published here is an official OpenTune release.

| 项目 / Project | 简介与状态 / About and status |
|---|---|
| **[OpenTune MCP Server](https://github.com/synchain-oss/opentune-mcp-server)**<br><a href="https://github.com/synchain-oss/opentune-mcp-server"><img src="../branding/readme/card-opentune-mcp.webp" alt="OpenTune MCP Server" width="260"></a><br><sub>示意图：用代码重绘的 OpenTune 窗口，数值是虚构的<br>Illustration: the OpenTune window redrawn in code; the values are made up</sub> | MCP 服务，让 AI agent 读取音高、自动修音、改音符、编排、导出和保存，并报告每一步改了什么。要配合带控制接口的非官方测试版 OpenTune 使用。<br>MCP server that lets AI agents read pitch, auto-tune, edit notes, arrange, export and save, and reports what each edit changed. It needs an unofficial OpenTune test build with the control API.<br><br>**状态：** 早期版本 v0.2.0。<br>**Status:** early release v0.2.0.<br><br>MIT |
| **[OpenTune（非官方 fork）](https://github.com/synchain-oss/OpenTune)** | 已归档，不再维护。当初用来开发本机控制接口的非官方 fork，这个接口已在 2026-11-16 合并进上游（[YuFeng926/OpenTune#52](https://github.com/YuFeng926/OpenTune/pull/52)）。旧的非官方测试版仍然保留，因为官方发布版默认还没有打开这个接口。测试版有 Windows x64 和 macOS（Apple 芯片）两种；macOS 版没有测过播放，也没有公证。<br>Archived, no longer maintained. An unofficial fork that was used to build the local control API, which upstream merged on 2026-11-16 ([YuFeng926/OpenTune#52](https://github.com/YuFeng926/OpenTune/pull/52)). The old unofficial test builds stay up because official releases do not switch the API on yet. They cover Windows x64 and macOS on Apple silicon; on macOS, playback has not been tested and the build is not notarized.<br><br>AGPL-3.0 |
| **[OpenTune Beats](https://github.com/synchain-oss/opentune-beats)** | 命令行工具，分析伴奏的节拍、小节首拍和速度变化，供 MCP 服务的 `beat-grid` skill 使用。<br>Command-line tool that analyzes the beats, downbeats and tempo map of a backing track, used by the MCP server's `beat-grid` skill.<br><br>**状态：** 早期版本 v0.1.0。<br>**Status:** early release v0.1.0.<br><br>MIT |

官网 / Website：[www.synchain.cn](https://www.synchain.cn/zh)（中文）· [www.synchain.ca](https://www.synchain.ca/) (English)
