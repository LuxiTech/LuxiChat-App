[English](README_EN.md) | **中文**

# 📱 LUXI CHAT: 探索端侧原生大模型的高效体验

[![Release](https://img.shields.io/badge/Release-v1.0.0-blue.svg)](https://github.com/LuxiTech/LuxiChat/releases)
[![Platform](https://img.shields.io/badge/Platform-Android_12.0+-green.svg)](https://github.com/LuxiTech/LuxiChat)
[![Architecture](https://img.shields.io/badge/Architecture-Edge_Native-purple.svg)](https://github.com/LuxiTech/LuxiChat)
[![Hardware](https://img.shields.io/badge/Optimized%20for-NPU%20(CPU/GPU_Optimizing)-orange.svg)](https://github.com/LuxiTech/LuxiChat)

**LUXI CHAT** 是一款专注于流畅度与数据安全的离线 AI 对话应用。我们不仅仅是将大模型搬到了手机上，更是基于自主研发的端侧大模型（**LuxiLLM**），进行了一次深入的工程实践与探索。

我们深知，优秀的端侧 AI 应该自然地融入移动场景，而非增加设备的运行负担。为此，LUXI CHAT 围绕真实的用户体验痛点，重点打磨与推进了以下核心方向：

* 🛡️ **绝对离线，隐私优先**：摆脱对云端网络的依赖，所有的对话与推理计算均在本地设备完成。数据不出端，从物理层面保障个人与企业级用户的隐私安全。
* ⚡ **极低延迟，敏捷响应**：告别云端服务器的网络排队。通过底层计算图的重构与硬件专有加速（如 Snapdragon NPU），模型能够实现极速响应，带来如打字机般丝滑、跟手的对话体验。
* ⚙️ **跨端异构，打破硬件配置壁垒**：为了应对碎片化的移动端生态，我们在首发版本中不仅深度释放了高通 NPU 的极限算力，更同步完成了基于 CPU 的底层深度调优与端侧适配。这套成熟的异构计算方案，让扎实、流畅的 AI 能力不再过度依赖专有硬件，而是能稳步落地到各种配置的普通移动终端中。
* 🧠 **精简架构，聚焦内存优化**：针对移动端极度敏感的内存资源，我们在底层架构上引入了定制化的 KV Cache 管理机制。目前我们正不断压榨模型的内存驻留空间，致力于让大模型在设备后台更安静、更轻量地运转而不引起系统卡顿。

---

## 🎬 应用演示 (Demo)

> **💡 离线推理体验：** 极低延迟响应，打字机效果平滑流畅。
> <br/>
> 演示芯片平台为高通骁龙8Elite Gen5（Snapdragon 8Elite Gen5）

<table>
<tr>
<td width="50%" align="center">
<img src="img/leftcpu.gif" alt="CPU 推理演示" width="100%"/>
<br/>
<b>CPU 推理</b>
<br/>
预填充（Prefill）：134.12 tokens/秒
<br/>
解码（Decode）：27.23 tokens/秒
</td>
<td width="50%" align="center">
<img src="img/rightNPU.gif" alt="NPU 推理演示" width="100%"/>
<br/>
<b>NPU 推理</b>
<br/>
预填充（Prefill）：<b>1739 tokens</b>/秒
<br/>
解码（Decode）：<b>32.92 tokens</b>/秒
</td>
</tr>
</table>

---

## 📰 最新动态 (News)

* 📌 **[2026-3-30]** **LUXI CHAT v1.0 发布：** 开源 Android APK 及加密模型权重，欢迎下载体验离线对话。
* 📌 **[2026-2-25]** **多端硬件适配完成：** 在移动设备上打通 NPU 加速部署与 CPU 推理运行的双后端支持。
* 📌 **[2026-2-03]** **NPU 性能优化取得进展：** 在高通 Snapdragon 8Elite Gen5 平台上，LuxiLLM-1.7B 展现出显著的速度与内存优化成果。

---

## 🌟 核心技术：优化端侧算力与内存

传统的 Transformer 架构在移动端部署时往往面临内存与算力的双重挑战。LuxiLLM 从底层逻辑出发，尝试给出更高效的解答。

### 1. 深入的端侧原生架构 (Edge-Native Architecture)
我们将内存效率与执行速度作为架构设计的核心考量：
* **更优的内存管理 (Optimized Memory Footprint)**：引入定制化的状态管理与动态 KV Cache 机制。这使得模型在处理长文本时，内存增长曲线极为平缓，极大提升了对小内存设备的友好度。
* **更高的计算密度**：在 1.7B 的轻量级参数规模下，通过架构优化实现了较高的计算密度，以更合理的算力开销达成优秀的文本理解与生成能力。

### 2. 完善的多后端与异构计算适配 (Heterogeneous Computing)
为了应对碎片化的移动端硬件生态，我们在真实物理设备上进行了广泛的工程适配，扫除部署障碍：
* **🔲 高通 NPU 深度优化**：针对 Snapdragon 系列芯片（尤其是 8Elite Gen5），重写底层算子与计算图，充分挖掘并利用 NPU 的 AI 加速潜能。
* **🎮 NPU 加速引擎**：拥抱移动端部署生态，打通 NPU 计算链路，实现稳定的并行加速。
* **⚙️ CPU 推理后端**：结合深度的底层推理优化，确保模型在缺乏独立 AI 硬件的 Android 设备上依然能够平稳运行。

---

## 📊 性能基准：实测数据对比

我们将 LuxiLLM 与端侧优秀的开源标杆 **Qwen3** 进行了客观对比。实测数据显示，LuxiLLM 在大幅度优化内存占用的同时，在推理速度和通用能力指标上也取得了可观的提升。

### 💾 KV Cache 内存占用对比 (推理时核心指标)

长上下文推理一直是端侧设备的痛点。得益于架构层面的优化，LuxiLLM 在处理长文本时，其 KV Cache 内存占用展现出显著的优势：

![推理时KV Cache内存占用对比 (NPU Snapdragon 8Elite Gen5)](img/20260316-151021.jpg)

* **优异的扩展性**：在 8k Context 下，Qwen3-1.7B 的 KV Cache 占用达到了 0.46 GB，而 LuxiLLM-1.7B 仅需 **0.10 GB**，内存效率提升高达 **4.79 倍**。
* **平缓的增长**：从 1k 到 8k 上下文，LuxiLLM 的内存占用始终保持在极低的水平（0.04GB - 0.10GB），为手机预留了充足的系统资源，确保系统不卡顿。

### ⚡ 推理速度对比 (NPU: Snapdragon 8Elite Gen5)

在极低的内存负担下，LuxiLLM-1.7B 进一步释放了推理速度：

![推理速度对比 (NPU Snapdragon 8Elite Gen5)](img/img_v3_02ud_4c085ebb-ba78-4fb9-8059-d5f5fb56be0g.png)

| 上下文长度 | 指标 | LuxiLLM-1.7B | Qwen3-1.7B | 速度提升 |
| :--- | :--- | :--- | :--- | :--- |
| **8k Context** | **解码速度 (Decode)** | **35.18 token/s** | 14.51 token/s | **2.42 倍** |
| **1k Context** | **预填充速度 (Prefill)** | **1432.53 token/s** | 792.88 token/s | **1.81 倍** |

*(数据说明：如图所示，在 1k 到 8k 的不同上下文长度下，LuxiLLM 的解码速度均能稳定在 35 token/s 左右，实现了 2.34x - 2.42x 的速度提升。)*

### 🧠 通用能力基准对比 (1.7B - 8B 参数级)

在降低资源消耗与提升速度的同时，模型依然保持了扎实的理解与推理能力。在多项权威基准测试中，LuxiLLM 表现优异：

![端侧模型通用能力基准对比 (1.7B - 8B)](img/img_v3_02ud_cdba5d37-55e8-44f3-af05-b5796e3bf1dg.png)

* **CMMLU (中文综合)**：在 1.7B、4B、8B 版本上均保持领先（分别提升 +1.94, +0.45, +1.92）。
* **HellaSwag (常识推理)**：各版本均有提升，最高获得 +3.18 的得分增长。
* **ARC-Challenge (复杂推理)**：各版本均优于基准，最高获得 +3.33 的得分增长。
*(注：根据端侧高频的文本交互与辅助场景，我们对模型能力进行了针对性侧重，在 GSM8K 数学能力上与基准存在微小差距，但换取了综合语言能力的全面提升。)*

---

## 🚀 快速开始 (Quick Start)

### 1. 系统要求
* **Android 版本**：12.0 (API level 31) 及以上。
* **硬件建议**：推荐搭载高通 Snapdragon 8 elite及以上芯片（建议开启 NPU 加速），RAM 建议 12GB 以上。
* **存储空间**：至少保留 4GB 的可用存储，用于加载模型。

### 2. 下载与安装

进入 [Releases 页面](https://gitee.com/rogerxluxi/luxi-chat-app/releases/tag/v1.0) 下载以下核心文件：
1. **App 安装包**：`Luxi_Chat_v1.0.apk` (LUXI CHAT 客户端)


### 3. 加载模型
1. 在 Android 设备上安装并打开 LUXI CHAT。
2. 在 App 内直接选择需要的模型，点击**下载**。
3. 等待下载完成，即可开启离线状态下的敏捷对话体验。

---

## 🗺️ 路线图 (Roadmap)

我们正持续完善边缘 AI 的工程化部署方案：
- [x] 基于端侧原生架构的 1.7B/4B/8B 模型训练
- [x] 移动端设备的 CPU/GPU/NPU 异构推理适配
- [x] LUXI CHAT 演示应用开源发布
- [ ] 🍎 iOS 平台的深度优化与适配
- [ ] 👁️ 端侧多模态 (Vision-Language) 模型原生支持
- [ ] 🛠️ 开放面向开发者的量化、剪枝与微调工具链

---

## 🤝 关于我们 & 联系方式

我们是一家专注于**端侧大模型架构创新与设备端部署**的 AI 初创公司。我们坚信，通过扎实的工程优化，AI 能够以更高效、更安全的方式运行在每一个人的设备上。

* **商务合作 / 技术交流**：请发送邮件至 `LuxiTech@luxitech.cn`
