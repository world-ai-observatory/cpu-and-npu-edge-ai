# Contributing to Awesome CPU & NPU Edge AI (`CONTRIBUTING.md`)

Pull Requests from **C++/Rust/Java inference-runner engineers, quantization & TinyML researchers, small-model authors, and NPU/neuromorphic silicon teams** are welcome!

## Choose the Right Architectural Layer (Do Not Conflate Runners with Models!)

Because an **inference runner** (`llama.cpp`, `ONNX Runtime`, `OpenVINO`) has no fixed model RAM or chip TDP of its own, submit your entry under the exact layer in [`README.md`](README.md) and [`data/cpu-and-npu-edge-ai.csv`](data/cpu-and-npu-edge-ai.csv):

1. **`runner` (Layer 1 — Inference Runners & Execution Engines):** Report **engine binary footprint (`MB`)**, supported hardware backends (`AVX-512`, `AMX`, `ARM KleidiAI`, `DirectML`, `OpenVINO`, `QNN`, `CoreML`, `Vulkan`, `WebGPU`), supported quantization formats (`GGUF`, `INT8`, `INT4`, `1.58-bit`), and how power/speed scale across reference small vs. medium models.
2. **`model` (Layer 2 — CPU/NPU-Optimized Models & Weights):** Report **parameter sizes**, **quantized weight RAM (`MB/GB` at `Q4`/`INT8`/`1.58-bit`)**, compatible Layer 1 runners, and measured throughput (`tok/s`, `sent/s`, `ms/page`, or `RTF`) on named reference hardware.
3. **`framework` (Layer 3 — Neuro-Symbolic, Constrained-Decoding, Streaming & Compression Stacks):** Report **framework overhead (excluding loaded model)**, underlying runners/algorithms, and quantified token/RAM/energy savings.
4. **`silicon` (Layer 4 — Laptop NPUs, Sub-50W Edge ASICs & Low-Power Cards):** Report **form factor (`SoC`, `M.2`, `PCIe`)**, **peak `INT8` `TOPS`**, **memory bandwidth (`GB/s`)**, **board/tile `TDP` (`Watts`)**, and supported Layer 1 runner SDKs.

Once merged, feel free to display the **`CPU & NPU Edge AI — Zero GPU Tax 2027`** badge from [`README.md`](README.md)!
