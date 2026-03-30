**[English](README_EN.md)** | [中文](README.md)

# 📱 LUXI CHAT: Efficient On-Device Native LLM Experience

[![Release](https://img.shields.io/badge/Release-v1.0.0-blue.svg)](https://github.com/LuxiTech/LuxiChat/releases)
[![Platform](https://img.shields.io/badge/Platform-Android_12.0+-green.svg)](https://github.com/LuxiTech/LuxiChat)
[![Architecture](https://img.shields.io/badge/Architecture-Edge_Native-purple.svg)](https://github.com/LuxiTech/LuxiChat)
[![Hardware](https://img.shields.io/badge/Optimized%20for-NPU%20(CPU/GPU_Optimizing)-orange.svg)](https://github.com/LuxiTech/LuxiChat)

**LUXI CHAT** is an offline AI conversation app focused on fluency and data security. More than just running a large model on a phone, it is a deep engineering exploration built on our self-developed on-device model (**LuxiLLM**).

We believe great on-device AI should blend naturally into mobile scenarios without adding burden to the device. LUXI CHAT addresses real user experience pain points with the following core pillars:

* 🛡️ **Fully Offline, Privacy First**: Free from cloud dependency — all conversation and inference runs entirely on-device. Data never leaves the device, ensuring privacy at the physical level for both individuals and enterprises.
* ⚡ **Ultra-Low Latency, Instant Response**: No more waiting in cloud server queues. Through computational graph restructuring and hardware-specific acceleration (e.g., Snapdragon NPU), the model delivers instant, typewriter-smooth responses.
* ⚙️ **Cross-Platform Heterogeneous Computing**: To tackle the fragmented mobile ecosystem, our first release not only unlocks the full potential of Qualcomm NPU but also includes deep optimization for CPU inference. This mature heterogeneous computing solution brings solid AI capabilities to ordinary devices without relying on specialized hardware.
* 🧠 **Lean Architecture, Memory Optimized**: Targeting the extremely sensitive memory resources on mobile, we introduced a customized KV Cache management mechanism at the architectural level, keeping the model lightweight and preventing system stuttering.

---

## 🎬 Demo

> **💡 Offline Inference:** Ultra-low latency response with smooth typewriter effect.
> <br/>
> Demo platform: Qualcomm Snapdragon 8Elite Gen5

<table>
<tr>
<td width="50%" align="center">
<img src="img/leftcpu.gif" alt="CPU Inference Demo" width="100%"/>
<br/>
<b>CPU Inference</b>
<br/>
Prefill: 134.12 tokens/s
<br/>
Decode: 27.23 tokens/s
</td>
<td width="50%" align="center">
<img src="img/rightNPU.gif" alt="NPU Inference Demo" width="100%"/>
<br/>
<b>NPU Inference</b>
<br/>
Prefill: <b>1739 tokens</b>/s
<br/>
Decode: <b>32.92 tokens</b>/s
</td>
</tr>
</table>

---

## 📰 News

* 📌 **[2026-3-30]** **LUXI CHAT v1.0 Released:** Open-source Android APK and encrypted model weights are now available for offline conversation.
* 📌 **[2026-2-25]** **Multi-Backend Hardware Adaptation Complete:** Enabled NPU-accelerated deployment and optimized CPU inference on mobile devices.
* 📌 **[2026-2-03]** **NPU Optimization Progress:** LuxiLLM-1.7B demonstrates significant speed and memory optimization on the Qualcomm Snapdragon 8Elite Gen5 platform.

---

## 🌟 Core Technology: Optimizing On-Device Compute & Memory

Traditional Transformer architectures face dual challenges of memory and compute when deployed on mobile. LuxiLLM addresses this from the ground up with a more efficient approach.

### 1. Edge-Native Architecture
Memory efficiency and execution speed are core design considerations:
* **Optimized Memory Footprint**: Custom state management and dynamic KV Cache mechanisms ensure an extremely flat memory growth curve during long-context processing, greatly improving compatibility with low-memory devices.
* **Higher Compute Density**: At the lightweight 1.7B parameter scale, architectural optimizations achieve high compute density, delivering strong text understanding and generation with reasonable compute overhead.

### 2. Heterogeneous Computing Adaptation
Extensive engineering adaptation on real physical devices to overcome the fragmented mobile hardware ecosystem:
* **🔲 Qualcomm NPU Deep Optimization**: Rewrote low-level operators and computational graphs for Snapdragon chips (especially 8Elite Gen5) to fully exploit NPU AI acceleration.
* **🎮 NPU Acceleration Engine**: Integrated with the mobile deployment ecosystem, enabling stable parallel acceleration through NPU compute pipelines.
* **⚙️ CPU Inference Backend**: Leveraging deep low-level inference optimizations to ensure smooth operation on Android devices without dedicated AI hardware.

---

## 📊 Benchmarks: Real-World Comparisons

We conducted objective comparisons between LuxiLLM and the excellent open-source on-device benchmark **Qwen3**. Results show LuxiLLM achieves significant memory reduction while delivering notable improvements in inference speed and general capabilities.

### 💾 KV Cache Memory Usage (Key Inference Metric)

Long-context inference has long been a pain point for on-device deployment. Thanks to architectural optimization, LuxiLLM shows significant advantages in KV Cache memory consumption:

![KV Cache Memory Comparison (NPU Snapdragon 8Elite Gen5)](img/20260316-151021.jpg)

> *Chart title: "KV Cache Memory Usage During Inference (NPU Snapdragon 8Elite Gen5)". Y-axis: memory in GB (lower is better). X-axis: context length (1k–8k). Blue bars = LuxiLLM-1.7B, gray bars = Qwen3-1.7B.*

* **Excellent Scalability**: At 8k context, Qwen3-1.7B requires 0.46 GB for KV Cache, while LuxiLLM-1.7B needs only **0.10 GB** — a **4.79x** improvement in memory efficiency.
* **Flat Growth Curve**: From 1k to 8k context, LuxiLLM's memory usage stays extremely low (0.04GB - 0.10GB), preserving ample system resources and preventing device stuttering.

### ⚡ Inference Speed (NPU: Snapdragon 8Elite Gen5)

With minimal memory overhead, LuxiLLM-1.7B further unleashes inference speed:

![Inference Speed Comparison (NPU Snapdragon 8Elite Gen5)](img/img_v3_02ud_4c085ebb-ba78-4fb9-8059-d5f5fb56be0g.png)

> *Chart title: "Inference Speed Comparison (NPU Snapdragon 8Elite Gen5)". Left panel: Decode Speed (token/s, higher is better). Right panel: Prefill Speed (token/s, higher is better). Blue bars = LuxiLLM-1.7B, gray bars = Qwen3-1.7B. X-axis: context length (1k–8k).*

| Context Length | Metric | LuxiLLM-1.7B | Qwen3-1.7B | Speedup |
| :--- | :--- | :--- | :--- | :--- |
| **8k Context** | **Decode Speed** | **35.18 token/s** | 14.51 token/s | **2.42x** |
| **1k Context** | **Prefill Speed** | **1432.53 token/s** | 792.88 token/s | **1.81x** |

*(Note: As shown in the chart, LuxiLLM maintains a stable decode speed of ~35 token/s across 1k to 8k context lengths, achieving 2.34x - 2.42x speedup.)*

### 🧠 General Capability Benchmarks (1.7B - 8B Scale)

While reducing resource consumption and boosting speed, the model maintains strong understanding and reasoning capabilities across authoritative benchmarks:

![On-Device Model Capability Benchmarks (1.7B - 8B)](img/img_v3_02ud_cdba5d37-55e8-44f3-af05-b5796e3bf1dg.png)

> *Chart title: "On-Device Model General Capability Benchmarks (1.7B–8B)". Each row represents a model scale (top: 1.7B, middle: 4B, bottom: 8B). Columns show scores on CMMLU, GSM8K, HellaSwag, and ARC-Challenge (higher is better). Blue bars = LuxiLLM, gray bars = Qwen3.*

* **CMMLU (Chinese Comprehensive)**: Leading across 1.7B, 4B, and 8B versions (improvements of +1.94, +0.45, +1.92 respectively).
* **HellaSwag (Commonsense Reasoning)**: Improvements across all versions, with a maximum gain of +3.18.
* **ARC-Challenge (Complex Reasoning)**: Outperforms the baseline across all versions, with a maximum gain of +3.33.
*(Note: Targeting high-frequency text interaction and assistance scenarios on-device, we prioritized comprehensive language capabilities. There is a minor gap on GSM8K math benchmarks in exchange for overall language ability improvements.)*

---

## 🚀 Quick Start

### 1. System Requirements
* **Android**: 12.0 (API level 31) or above.
* **Hardware**: Qualcomm Snapdragon 8 Elite or above recommended (NPU acceleration suggested). 12GB+ RAM recommended.
* **Storage**: At least 4GB of free storage for model loading.

### 2. Download & Install

Go to the [Releases page](https://gitee.com/rogerxluxi/luxi-chat-app/releases/tag/v1.0) to download:
1. **App installer**: `Luxi_Chat_v1.0.apk` (LUXI CHAT client)


### 3. Load Model
1. Install and open LUXI CHAT on your Android device.
2. Select the desired model in the app and tap **Download**.
3. Once the download is complete, enjoy an agile offline conversation experience.

---

## 🗺️ Roadmap

We are continuously improving our edge AI engineering deployment:
- [x] Edge-native architecture training for 1.7B/4B/8B models
- [x] CPU/GPU/NPU heterogeneous inference adaptation on mobile
- [x] LUXI CHAT demo app open-source release
- [ ] 🍎 iOS platform deep optimization and adaptation
- [ ] 👁️ On-device multimodal (Vision-Language) model native support
- [ ] 🛠️ Open developer toolchain for quantization, pruning, and fine-tuning

---

## 🤝 About Us & Contact

We are an AI startup focused on **on-device LLM architecture innovation and edge deployment**. We believe that through solid engineering optimization, AI can run more efficiently and securely on everyone's device.

* **Business / Technical Inquiries**: Email us at `LuxiTech@luxitech.cn`
