# VecKtor-Core 28+ — Cycle 3 Community Preview

**Based on Google DeepMind Gemma 4 26B A4B IT** · [Français](README_FR.md)

![VecKtor-Core Cycle 3, local AI and AMD RDNA4](assets/vecktor-core-banner.svg)

[![⬇ DOWNLOAD VECKTOR-CORE — FREE](assets/download-cycle3.svg)](https://huggingface.co/VecKtor-AI/VecKtor-Core-Cycle3-GGUF/resolve/bfb8b20b8efd2966d54af4e51ba3d2bb3a1bc3b7/vecktor-core-28b-v3-cycle3.gguf?download=true)

**GGUF · 18.7 GB · Apache 2.0 · No LoRA required · Runs locally · Free download.**

[Direct GGUF download](https://huggingface.co/VecKtor-AI/VecKtor-Core-Cycle3-GGUF/resolve/bfb8b20b8efd2966d54af4e51ba3d2bb3a1bc3b7/vecktor-core-28b-v3-cycle3.gguf?download=true) · [Official Hugging Face model card](https://huggingface.co/VecKtor-AI/VecKtor-Core-Cycle3-GGUF) · [SHA-256 manifest](https://huggingface.co/VecKtor-AI/VecKtor-Core-Cycle3-GGUF/blob/bfb8b20b8efd2966d54af4e51ba3d2bb3a1bc3b7/SHA256SUMS.txt)

[![⬇ DOWNLOAD VECKTOR ENGINE V8 — FREE](assets/download-engine-v8.svg)](https://github.com/techno4242-cmyk/VecKtor-Core/releases/download/engine-v8.0.0-community-preview/VecKtor-Engine-V8-BALANCED-win-x64-amd-preview.zip)

**Windows x64 Portable · 22.3 MiB · AMD Vulkan RDNA4 · MIT + Apache 2.0 (OpenSSL) · No Llama Chat · Free download.**

[Direct Engine V8 download](https://github.com/techno4242-cmyk/VecKtor-Core/releases/download/engine-v8.0.0-community-preview/VecKtor-Engine-V8-BALANCED-win-x64-amd-preview.zip) · [Pre-release notes (`engine-v8.0.0-community-preview`)](https://github.com/techno4242-cmyk/VecKtor-Core/releases/tag/engine-v8.0.0-community-preview) · [Engine SHA-256](https://github.com/techno4242-cmyk/VecKtor-Core/releases/download/engine-v8.0.0-community-preview/VecKtor-Engine-V8-BALANCED-win-x64-amd-preview.zip.sha256)

VecKtor-Core is an independent derivative of [Gemma 4 26B A4B IT](https://huggingface.co/google/gemma-4-26B-A4B-it), originally developed by Google DeepMind. Jean-Pierre Granger developed the documented model adaptations and separate inference optimizations. The quantization lineage credits Unsloth. We thank the Google DeepMind, Unsloth, llama.cpp and ggml contributors. This project is not affiliated with, sponsored by, or endorsed by Google, Google DeepMind or Unsloth.

The GGUF is distributed via Hugging Face and the standalone portable **VecKtor Engine V8 BALANCED — AMD Community Preview** is distributed via GitHub Releases. The private LoRA, Llama Chat WebUI, and VecKtor OS are not included.

## Measured performance without LoRA

| Metric | Result |
| --- | ---: |
| Benchmark | 831/1,000 |
| Perfect answers | 62/100 |
| Incomplete answers | 0 |
| Technical errors | 0 |
| End-to-end throughput | 43.01 tokens/s |
| Time to first visible token | ~265 ms |
| Dedicated VRAM | ~13 GiB |
| Configured context | 32,768 tokens |
| Context tested (separate browser pilot) | 27,693 input tokens |

Measured on Windows using an AMD Radeon RX 9060 XT 16 GB and the private **VecKtor V8 BALANCED** engine. The 27,693-token check was separate from the 100-question benchmark. Performance and compatibility are not guaranteed on other runtimes or hardware.

[Model card](MODEL_CARD.md) · [Architecture](ARCHITECTURE.md) · [Lineage](MODEL_LINEAGE.md) · [Attribution](ATTRIBUTION.md) · [Roadmap](ROADMAP.md) · [FAQ](FAQ.md) · [Contributing](CONTRIBUTING.md) · [Project website](https://vecktor-os.com/)
