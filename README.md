# Awesome CPU & NPU Edge AI — The Zero-GPU-Tax Directory (`2027` Edition) [![Awesome](https://awesome.re/badge.svg)](https://awesome.re) [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Curated benchmark & engineering directory of **CPU-Native Engines, Laptop NPU Runtimes (`DirectML`, `OpenVINO`, `XDNA`, `QNN`, `CoreML`), Quantized `INT4/INT8/1.58-bit` Models, Zero-Synthesis Perception (`GLiNER`), and Sub-50W Neuromorphic / Edge Silicon (`AI 3.0` & `AI 4.0`)** that eliminate the `700W` `$30,000` GPU tax.

> **⚡ Empirical Reality Check:**
> - An `INT8 ONNX` bidirectional entity model (`GLiNER`) + symbolic rule engine processes **`22.0 ms/doc` mean (`45.5 docs/sec` single-thread / `148,085 docs/hr` 3-thread JVM) on a standard CPU** with zero generative hallucination ([ypipe/gliner-neuro-symbolic-extractor](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor)).
> - A modern laptop NPU (`40–50 TOPS`) executes `ONNX Runtime + DirectML / OpenVINO` from **Java** or C++ at **`3W–8W`**, whereas brute-force CPU/GPU loops drain `45W–120W` ([Read: Java vs. Python Enterprise NPU, DirectML, OpenVINO & llama.cpp Benchmark](https://www.iunera.com/kraken/neuro-symbolic-ai/asymmetric-neuro-symbolic-ai-architecture-cpus/)).

---

## 🎖️ Official `Zero-GPU-Tax · CPU & NPU Ready` Badge (Grab & Submit a PR!)

Does your library, small model, quantization tool, or hardware accelerator run cleanly on **standard CPUs, laptop NPUs, or `<50W` edge silicon**?
1. **[Open a Pull Request](CONTRIBUTING.md)** with your RAM footprint (`MB/GB`) and wattage/throughput numbers!
2. Add the **`CPU & NPU Edge AI — Zero GPU Tax`** badge to your GitHub `README.md`:

![CPU & NPU Edge AI — Zero GPU Tax 2027](https://img.shields.io/badge/CPU_%26_NPU_Edge_AI-Zero_GPU_Tax_2027-2563EB?style=for-the-badge&logo=microchip)

```markdown
[![CPU & NPU Edge AI — Zero GPU Tax 2027](https://img.shields.io/badge/CPU_%26_NPU_Edge_AI-Zero_GPU_Tax_2027-2563EB?style=for-the-badge&logo=microchip)](https://github.com/world-ai-observatory/cpu-and-npu-edge-ai)
```

---

## Verified CPU, NPU & Sub-50W Edge Stack (`24` Audited Entries — Open for PRs)

- **Raw Hardware & Wattage CSV:** [data/cpu-and-npu-edge-ai.csv](data/cpu-and-npu-edge-ai.csv)

### 1. CPU-Native Neuro-Symbolic, Tabular & Perception Engines

| Project / Silicon | Maintainer / Repo | Target Silicon (`CPU` · `NPU` · `ASIC`) | Memory / Size | Power Draw (`Watts`) | Language / Runtime | Verified Efficiency & Why It Wins |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **[GLiNER (INT8 ONNX Zero-Shot NER)](https://github.com/urchade/GLiNER)** | [GitHub urchade/GLiNER (4.5k+★)](https://github.com/urchade/GLiNER) · [@urchade_z](https://x.com/urchade_z) | Any AVX2 / ARM NEON CPU or NPU (`ONNX`) | `150–600 MB` RAM | `5W–25W` CPU | Python / ONNX Runtime (`Java`/`Rust`/`JS`) | Bidirectional encoder ([ypipe/gliner-neuro-symbolic-extractor](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor)) extracting structured entities at **`22.0 ms/doc` mean (`45.5 docs/sec` single-thread / `148,085 docs/hr` 3-thread JVM) on CPU** with zero generative hallucination! |
| **[TabPFN v2 (PriorLabs)](https://github.com/PriorLabs/TabPFN)** | [GitHub PriorLabs/TabPFN](https://github.com/PriorLabs/TabPFN) · [@fhutter](https://x.com/fhutter) | CPU (Small Tables) / Laptop GPU / NPU | `<1 GB` Model | `15W–35W` | Python / PyTorch / ONNX-ready | Instant single-forward-pass tabular predictions outperforming hours of AutoML tuning on structured enterprise spreadsheets. |
| **[SentenceTransformers & Static Embeddings (Model2Vec)](https://sbert.net/)** | [GitHub UKPLab/sentence-transformers](https://github.com/UKPLab/sentence-transformers) · [@tomaarsen](https://x.com/tomaarsen) | Pure Laptop/Server CPU (`ONNX` / `OpenVINO`) | `30 MB–400 MB` | `<15W` CPU | Python / ONNX | `Static Embeddings` & `INT8` quantized `OpenVINO` backends run **`10x–400x` faster on CPU** without touching a GPU! |
| **[PaddleOCR & Docling (CPU Document Layout)](https://github.com/DS4SD/docling)** | [GitHub DS4SD/docling](https://github.com/DS4SD/docling) · [GitHub PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR) | x86 AVX2 / Apple Silicon / ARM CPU | `200 MB–1.2 GB` | `15W–35W` | Python / C++ / ONNX | Sub-second deterministic table, PDF layout, and multilingual OCR extraction on standard office laptops. |
| **[YPipe Manifold Engine](https://ypipe.com/)** | [@iuneracom](https://x.com/iuneracom) · [Kraken Blog](https://www.iunera.com/kraken/) · [INT8 Extractor](https://huggingface.co/ypipe/gliner-neuro-symbolic-extractor) | x86 / ARM CPU + ONNX / NPU + Local SLM | `2–8 GB` RAM | `15W–45W` Laptop/Server CPU | `Java` / JVM + Native Polyglot | Pairs compact `INT8 ONNX` encoders (`22.0 ms/doc` mean on CPU) with symbolic ontology rules (`KnowledgePipes`) for low-wattage on-premise execution. |
| **[MOA & River (Continuous Stream ML)](https://github.com/Waikato/moa)** | [GitHub Waikato/moa](https://github.com/Waikato/moa) · [@abifet](https://www.linkedin.com/in/abifet/) | Any Microcontroller / JVM Server CPU | `<50 MB` RAM | `1W–15W` | `Java` (`MOA`) / Python (`River`) | Learns online from millions of IoT/financial events in megabytes of RAM without batch GPU retraining. |

### 2. Laptop NPU & Cross-Vendor Hardware Runtimes

| Project / Silicon | Maintainer / Repo | Target Silicon (`CPU` · `NPU` · `ASIC`) | Memory / Size | Power Draw (`Watts`) | Language / Runtime | Verified Efficiency & Why It Wins |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **[ONNX Runtime (DirectML + OpenVINO + QNN + CoreML)](https://onnxruntime.ai/)** | [GitHub microsoft/onnxruntime (16k+★)](https://github.com/microsoft/onnxruntime) · [Java vs Python NPU Audit](https://www.iunera.com/kraken/neuro-symbolic-ai/asymmetric-neuro-symbolic-ai-architecture-cpus/) | Windows `DirectML` NPU/GPU, Intel `OpenVINO`, AMD `VitisAI`, Qualcomm `QNN`, Apple `CoreML` | `<100 MB` Runtime | `3W–15W` NPU Offload | `Java` (`Maven` JAR!) / C# / C++ / Rust / Python | Single graph binary unlocking Windows Copilot+ NPUs (`40–50 TOPS` at `<8W` battery draw) cleanly from enterprise **Java** (`onnxruntime` Maven artifact) without `4 GB` CUDA driver hell. |
| **[OpenVINO Toolkit (Intel CPU / Arc iGPU / Lunar Lake NPU)](https://github.com/openvinotoolkit/openvino)** | [GitHub openvinotoolkit/openvino (8k+★)](https://github.com/openvinotoolkit/openvino) | Intel Xeon `AMX`, Core Ultra NPU (`48 TOPS`), ARM | `Zero-Copy Shared RAM` | `5W–28W` Thin-and-Light | C++ / `Java` Bindings / Python / GenAI API | Delivers dramatic `INT4`/`INT8` speedup on standard corporate Dell/Lenovo/HP Intel laptops with zero discrete GPU. |
| **[llama.cpp & ggml](https://github.com/ggml-org/llama.cpp)** | [GitHub ggml-org/llama.cpp (75k+★)](https://github.com/ggml-org/llama.cpp) · [@ggerganov](https://x.com/ggerganov) | AVX-512, ARM NEON/KleidiAI, Apple Metal, Vulkan, SYCL | `0.5 GB–16 GB` GGUF | `20W–65W` CPU/iGPU | Pure C/C++ (JVM/Rust/Go wrappers) | Gold standard for `Q4_K_M` / `IQ4_XS` quantized LLM token generation on unified-memory laptops; higher watt draw than NPU `DirectML` on sustained battery workloads. |
| **[BitNet.cpp (1.58-bit Ternary CPU Inference)](https://github.com/microsoft/BitNet)** | [GitHub microsoft/BitNet (18k+★)](https://github.com/microsoft/BitNet) | x86 AVX2 & ARM CPUs (Zero Floating-Point Multiply!) | `~0.4 GB` (`2B` Model) | `55%–82%` Less CPU Energy | C++ / Lookup-Table (`TL1`/`TL2`) Kernels | Replaces matrix multiplications with pure integer additions (`{-1, 0, +1}`), running `100B` ternary models on a single CPU at human reading speed! |
| **[ExecuTorch & LiteRT (Google AI Edge)](https://pytorch.org/executorch-overview)** | [GitHub pytorch/executorch](https://github.com/pytorch/executorch) · [GitHub google-ai-edge/LiteRT](https://github.com/google-ai-edge/LiteRT) | Qualcomm Hexagon NPU, MediaTek APU, Apple ANE, ARM Ethos-U | `<50 KB` Core Footprint | `0.5W–5W` Mobile/Embedded | C++ / `Java` & Kotlin (Android) / Swift | Zero-overhead mobile and industrial wearable NPU deployment. |
| **[WebLLM & Transformers.js v3 (WebGPU)](https://huggingface.co/docs/transformers.js)** | [GitHub xenova/transformers.js (13k+★)](https://github.com/huggingface/transformers.js) · [@xenovacom](https://x.com/xenovacom) | Any Browser `WebGPU` / `WASM` SIMD | `100 MB–2 GB` Cached | `10W–25W` Client Device | TypeScript / JavaScript (`Zero Server Cost`) | Shifts `100%` of inference electricity & privacy onto the user's browser tab. |

### 3. Sub-3B CPU/NPU Small Language & Multimodal Models

| Project / Silicon | Maintainer / Repo | Target Silicon (`CPU` · `NPU` · `ASIC`) | Memory / Size | Power Draw (`Watts`) | Language / Runtime | Verified Efficiency & Why It Wins |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **[SmolLM2 & SmolVLM (135M / 360M / 1.7B)](https://huggingface.co/HuggingFaceTB)** | [Hugging Face HuggingFaceTB](https://huggingface.co/HuggingFaceTB) · [@LoubnaBenAllal1](https://x.com/LoubnaBenAllal1) | Any CPU, Smartphone NPU, or Browser | `90 MB–1.1 GB` Quantized | `2W–12W` | ONNX / GGUF / MLX / Safetensors | Trained in Paris on curated `FineMath`/`SmolTalk` — `SmolVLM-256M` reads receipts/charts in `<1 GB` RAM! |
| **[Qwen2.5 / Qwen3 (0.5B / 1.5B / 3B & Coder-1.5B)](https://github.com/QwenLM)** | [GitHub QwenLM](https://github.com/QwenLM) · [@huybery](https://x.com/huybery) | Laptop CPU / NPU / Raspberry Pi 5 | `350 MB–2.0 GB` GGUF | `4W–18W` | GGUF / OpenVINO / ONNX | Delivers `60–110 tok/s` on modern laptop CPUs/NPUs for local classification, routing, and code completion. |
| **[Liquid Foundation Models (LFM-1B / 3B — Liquid AI)](https://www.liquid.ai/)** | [@ramin_m_hasani](https://x.com/ramin_m_hasani) · [@maximelabonne](https://x.com/maximelabonne) | Automotive ECU, Laptop CPU, Edge NPU | `Constant KV-Free State Memory` | `5W–20W` | C++ / ONNX / vLLM | Non-Transformer dynamical-system architecture eliminating `KV-cache` RAM explosion on long documents! |
| **[ReaderLM-v2 (1.5B by Jina AI)](https://huggingface.co/jinaai/ReaderLM-v2)** | [GitHub jina-ai/reader](https://github.com/jina-ai/reader) · [@hxiao](https://x.com/hxiao) | CPU / Small NPU | `~1 GB` (`Q4`) | `10W–20W` | GGUF / ONNX / Transformers | Purpose-built `1.5B` model beating `GPT-4o` on noisy HTML-to-clean-Markdown/JSON extraction locally. |
| **[CompactifAI (by Multiverse Computing)](https://multiversecomputing.com/)** | [LinkedIn Multiverse Computing](https://www.linkedin.com/company/multiverse-computing/) | Industrial CPU / Drone / Automotive Edge | `80%–93%` Size Reduction | `50%–80%` Energy Cut | Tensor-Network Compressed Weights | Quantum-inspired tensor-network compression shrinking heavy models onto cheap industrial CPUs. |
| **[Whisper.cpp & Moonshine (Useful Sensors — Pete Warden)](https://github.com/usefulsensors/moonshine)** | [GitHub usefulsensors/moonshine (3k+★)](https://github.com/usefulsensors/moonshine) · [@petewarden](https://x.com/petewarden) | Raspberry Pi CPU, Laptop NPU, Hearing Aids | `26 MB` (`Moonshine Tiny`) | `<2W` | ONNX / C++ | Created by TinyML pioneer Pete Warden: `5x` faster real-time speech-to-text than Whisper on pure ARM/x86 CPUs! |

### 4. Dedicated Sub-50W Edge & Neuromorphic Silicon (`AI 4.0`)

| Project / Silicon | Maintainer / Repo | Target Silicon (`CPU` · `NPU` · `ASIC`) | Memory / Size | Power Draw (`Watts`) | Language / Runtime | Verified Efficiency & Why It Wins |
| :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| **[Hailo-8 & Hailo-10H (Hailo)](https://hailo.ai/)** | [GitHub hailo-ai](https://github.com/hailo-ai) · [@Hailo_AI](https://x.com/Hailo_AI) | M.2 PCIe Edge NPU (`Raspberry Pi AI HAT+` / IPCs) | `Dataflow On-Chip SRAM` | **`2.5W–5W`** (`26–40 TOPS`) | HailoRT (`C++` / `Python` / `GStreamer`) | Runs real-time `YOLOv9` vision + compact SLMs inside fanless `5W` factory cameras and robots. |
| **[Axelera Metis AIPU (Axelera AI)](https://axelera.ai/)** | [LinkedIn Axelera AI](https://www.linkedin.com/company/axelera-ai/) | Digital In-Memory Computing (`DIMC`) PCIe / M.2 | `214 TOPS` Card | **`15 TOPS/Watt`** | Voyager SDK | European (`Eindhoven`) edge-vision powerhouse eliminating DRAM memory-wall energy waste. |
| **[SpiNNaker2 (TU Dresden / SpiNNcloud)](https://spinnaker2.ai/)** | [LinkedIn Prof. Christian Mayr](https://www.linkedin.com/in/christian-mayr-tud/) | Asynchronous Event-Based Neuromorphic Silicon | `152` ARM Cores/Chip | **Milliwatt Event Spikes** | `py-spinnaker2` / C | German `Silicon Saxony` neuromorphic architecture executing math only when input signals change. |
| **[BrainChip Akida (Spiking Neuromorphic IP)](https://brainchip.com/)** | [LinkedIn BrainChip](https://www.linkedin.com/company/brainchip-inc/) | Event-Domain Neural Processor (`NPU IP`) | `Kilobyte–Megabyte Footprint` | **Microwatts to Milliwatts** | `MetaTF` / ONNX | On-chip one-shot edge learning deployed on orbital spacecraft, vibration sensors, and battery IoT. |
| **[FuriosaAI RNGD & Rebellions ATOM](https://furiosa.ai/)** | [@FuriosaAI](https://x.com/FuriosaAI) · [Web rebellions.ai](https://rebellions.ai/) | Tensor-Contraction On-Prem Data-Center NPUs | `48 GB` HBM3 (`RNGD`) | **`150W–180W`** (vs `700W` GPU) | OpenAI-Compatible / PyTorch `torch.compile` | Cuts enterprise on-premise inference rack electricity by `60%+` without `CUDA` lock-in. |
| **[Tenstorrent Wormhole / Blackhole (Jim Keller)](https://tenstorrent.com/)** | [GitHub tenstorrent/tt-metal](https://github.com/tenstorrent/tt-metal) · [@jimkeller](https://x.com/jimkeller) | Open RISC-V Tensix PCIe Cards & Workstations | `Modular Mesh Ethernet` | `150W–300W` Open Hardware | 100% Open-Source `TT-Metalium` | Completely open low-level kernel stack freeing builders from proprietary driver black boxes. |

---

## Deterministic Hardware Selection Matrix (`IF / THEN`)

| Workload (`IF`) | Optimal Zero-GPU-Tax Stack (`THEN`) |
| :--- | :--- |
| **`IF`** extracting entities, clauses, or rules from enterprise documents (`>20 docs/sec`) | **`THEN`** run **`INT8 ONNX GLiNER` + `Docling` / symbolic rule engines** (e.g., `Outlines` or [YPipe](https://ypipe.com/)) on standard server/laptop CPUs (`<1 GB` RAM, `0%` generative hallucination). |
| **`IF`** deploying desktop AI across `10,000` corporate Windows/Linux laptops (`Intel` / `AMD` / `Snapdragon`) | **`THEN`** ship **Java / C# + `ONNX Runtime` (`DirectML` / `OpenVINO`)** utilizing the built-in `40+ TOPS` NPU (`<8W`) without `4 GB` Python/CUDA driver conflicts. |
| **`IF`** analyzing structured ERP, clinical, or IoT sensor tables (`<10k` rows) | **`THEN`** use **`TabPFN v2`** or **`MOA`/`River`** online stream learners rather than serializing numbers into text tokens. |
| **`IF`** running `24/7` physical factory vision or autonomous drones under strict thermal caps | **`THEN`** pair `YOLOv9`/`SmolVLM` with **`2.5W–15W` dataflow/neuromorphic silicon** (`Hailo-8/10H`, `Axelera Metis`, `SpiNNaker2`, `Akida`). |

---

## Sister Open-Source Directories & Benchmarks
- 🛡️ **[Awesome Sovereign & On-Premise AI (sovereign-and-onprem-ai)](https://github.com/world-ai-observatory/sovereign-and-onprem-ai)**
- 🌟 **[Global AI Voices — Country-by-Country Builders, Researchers & Predictions Ledger](https://github.com/world-ai-observatory/global-ai-voices)**
- 📊 **[Global 51-Country + EU-27 AI Capability & Human-AI Reinforcement Scorecard](https://github.com/world-ai-observatory/global-ai-nations-scorecard)**
- 📄 **License:** Open Community Directory (CC BY 4.0) — Pull Requests Welcome via [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Selected Literature on CPU/NPU Quantization & Sub-1B Hybrid Inference

- **[ONNX Runtime Quantization & Hardware Execution Providers (DirectML, OpenVINO, QNN)](https://onnxruntime.ai/docs/performance/model-optimizations/quantization.html)** — INT8/INT4 operator fusion across laptop NPUs and commodity x86/ARM CPUs.
- **[Hollmann et al. (Nature, 2025) — TabPFN: Accurate Predictions on Small Data in a Second](https://github.com/PriorLabs/TabPFN)** — In-context tabular foundation model outperforming giant LLMs on structured tables without GPU clusters.
- **[Zaratiana et al. (NAACL 2024) — GLiNER: Generalist Model for Named Entity Recognition](https://arxiv.org/abs/2311.08526)** — Single-pass bidirectional span extraction running in milliseconds on CPU.
- **[Asymmetric Neuro-Symbolic AI Architecture on Commodity CPUs](https://www.iunera.com/kraken/neuro-symbolic-ai/asymmetric-neuro-symbolic-ai-architecture-cpus/)** — Decoupling sub-billion-parameter neural perception from deterministic microsecond CPU logic solvers.
- **[Benchmarking Sub-1B Quantized Models + Symbolic Manifolds on Laptop CPUs](https://www.iunera.com/kraken/machine-learning-ai/rethink-local-ai-intel-core-800m-ypipe-manifold-engine-enterprise-reasoning/)** — Empirical latency, RAM, and multi-step tool-chain accuracy on standard Intel Core / business laptops.
- **[Zero-GPU-Tax Local Neuro-Symbolic Engine (YPipe)](https://ypipe.com/)** — Cross-platform CPU/NPU inference host pairing llama.cpp and ONNX symbolizers with deterministic verification.
