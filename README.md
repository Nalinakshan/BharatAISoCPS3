<div align="center">

# 🛡️ Bharat AI-SoC: On-Device Threat, Phishing & Scam Detection

**A privacy-first, 100% offline cybersecurity assistant engineered for ARM-based edge hardware.**

[![Challenge](https://img.shields.io/badge/ARM_Bharat_AI--SoC-2026--2027-0091BD?style=for-the-badge&logo=arm&logoColor=white)](https://github.com/Nalinakshan)
[![Problem Statement](https://img.shields.io/badge/Problem_Statement-PS3:_On--Device_Security-FF6F00?style=for-the-badge)](#)
[![Execution](https://img.shields.io/badge/Execution-100%25_Offline_%7C_Zero_Cloud-2EA44F?style=for-the-badge)](#)
[![Release](https://img.shields.io/badge/Release-v1.0.0_%2F_Phase_1-6f42c1?style=for-the-badge)](#repository-structure--release-assets)

[Architecture](#-system-architecture) • [How It Works](#-the-two-stage-pipeline) • [Release Assets](#-repository-structure--release-assets) • [Benchmarks](#-evaluation--benchmarking) • [Roadmap](#-roadmap)

</div>

---

## 🎯 Project Overview

Built for **Problem Statement PS3** of the **ARM Bharat AI-SoC Challenge (2026–2027)**, this project tackles digital fraud—specifically scam SMS (smishing) and phishing links—directly on the user's device. 

Instead of sending sensitive messages to external cloud APIs, the system runs a **decoupled, two-stage AI pipeline** locally on ARM hardware. It pairs millisecond-scale threat detection with an on-device quantized language model that explains risks in plain language and recommends safe, non-destructive actions.

> [!IMPORTANT]
> **Why Two Stages?** Running an LLM on every incoming message wastes battery, memory, and latency. Here, **the specialist model detects; the LLM only explains and recommends** when a threat is actually flagged.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A[Incoming SMS / URL] --> B[Pre-processing & Feature Extraction]
    B --> C{Stage 1: Specialist Detector<br/>TF-IDF + Logistic Regression}
    C -->|Low Risk| D[Safe / No Alert<br/>LLM Bypassed]
    C -->|High Risk| E[Risk Fusion &<br/>Evidence Builder]
    E -->|Compact JSON Packet| F[Stage 2: On-Device LLM<br/>Quantized Advisory Model]
    F --> G[Plain-Language Explanation<br/>+ 1 Safe Action]

    style C fill:#1f6feb,stroke:#fff,color:#fff
    style E fill:#d29922,stroke:#fff,color:#fff
    style F fill:#8957e5,stroke:#fff,color:#fff
    style D fill:#238636,stroke:#fff,color:#fff
```

---

## ⚡ The Two-Stage Pipeline

### 1. Specialist Detection Layer (Fast & Lightweight)
* **Role:** High-speed classification and risk scoring without LLM overhead.
* **Implementation:** Lightweight classical ML / compact models (TF-IDF + Logistic Regression for SMS; URL-structure feature extraction for embedded links).
* **Output:** A calibrated `risk_score` (`0.0–1.0`) paired with the exact top contributing features.

### 2. Risk Fusion & Evidence Builder
* **Role:** Bridges detection and reasoning while preventing hallucinations.
* **Mechanism:** When the risk score crosses a validated threshold, the engine packages only the verified signals into a compact JSON payload:

```json
{
  "signal": "urgency + suspicious_link",
  "risk_score": 0.92,
  "features": [
    "urgency keyword: 'verify immediately'",
    "shortened URL detected",
    "brand/domain mismatch"
  ]
}
```

### 3. On-Device Advisory Layer (Explainable AI)
* **Role:** Translates technical detector outputs into clear, calm guidance for non-technical users.
* **Guardrails:**
  * Never claims 100% certainty.
  * Never auto-clicks links, deletes messages, or takes irreversible actions.
  * Always recommends a safe next step (e.g., *"Do not tap the link. Open your official banking app directly to check your account."*).

---

## 📦 Repository Structure & Release Assets

To keep the repository lightweight and reproducible, training code is hosted directly in the repo while large binaries and datasets are bundled in the GitHub Release.

| Component | Location | Description |
| :--- | :--- | :--- |
| **Training Notebooks** | `*.ipynb` (Repo Root) | Google Colab notebooks used for data cleaning, GPU/TPU model training, and evaluation. |
| **Models & Dataset Bundle** | **Releases (`v1.0.0` / `phase-one`)** | `Bharat_SOC.zip` — contains trained AI model weights and cleaned local datasets for offline testing. |
| **Documentation** | `README.md` | Architecture specification, deployment targets, and development roadmap. |

### Quick Start: Accessing Release Assets
1. Navigate to the **Releases** tab on the right side of this repository.
2. Download `Bharat_SOC.zip` from the `v1.0.0` / `phase-one` release.
3. Unzip the archive locally to inspect the model weights and dataset splits.

---

## 💻 Target Hardware & Runtime Stack

| Layer | Target Specification |
| :--- | :--- |
| **Target Platforms** | ARM-based Android Smartphones / Raspberry Pi 5 (64-bit OS, CPU-only) |
| **Specialist Runtime** | Lightweight local execution (scikit-learn / ONNX Runtime) |
| **Advisory LLM Runtime** | Quantized on-device LLM execution on ARM CPU (targeting Llama 3.2 1B via ExecuTorch) |
| **Connectivity Mode** | 100% Offline (Airplane Mode / Wi-Fi & Mobile Data Disabled) |

---

## 📊 Evaluation & Benchmarking

Evaluation focuses on real-world usability rather than raw accuracy alone—specifically guarding against false alarms on legitimate Indian banking, UPI, OTP, and KYC alerts.

* **Detection Quality:** Precision, Recall, F1-Score, Confusion Matrix, and False Positive Rate (FPR) on deduplicated, leak-free test splits.
* **On-Device System Metrics:**
  * Stage 1 Detector Latency (`ms`)
  * Stage 2 LLM Time-to-First-Token (`TTFT`) & Decode Speed (`tokens/sec`)
  * Peak RAM Footprint & Storage Size (`MB` / `GB`)
  * Sustained thermal behavior under offline execution

> [!TIP]
> **Privacy by Design:** All collected samples are stripped of PII (phone numbers, names, account IDs, and live OTPs), and runtime processing avoids retaining raw message content unnecessarily.

---

## 🗺️ Roadmap

### Phase 1 — Open Qualifying
- [x] Lock Problem Statement PS3 scope and decoupled two-stage architecture
- [x] Build and run GPU/TPU training pipelines in Google Colab
- [x] Package trained model weights and datasets into GitHub Release (`Bharat_SOC.zip`)
- [ ] Complete on-device offline demo video and technical report

### Phase 2 — Proof of Concept (PoC)
- [ ] Optimize on-device LLM inference with KV caching and 4-bit quantization (ExecuTorch)
- [ ] Expand secondary detection pipelines (dedicated phishing URL classifier + offline PCAP network anomaly replay)
- [ ] Broaden Indian-context & Hinglish dataset coverage and run user-comprehension testing
