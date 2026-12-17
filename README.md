# VecKtor-Core 28+ — Cycle 3

**Based on Google DeepMind Gemma 4 26B A4B IT** · [Français](README_FR.md)

![VecKtor-Core Cycle 3, local AI and AMD RDNA4](assets/vecktor-core-banner.svg)

**Documentation preview. Model weights not yet released.**

VecKtor-Core is an independent derivative of [Gemma 4 26B A4B IT](https://huggingface.co/google/gemma-4-26B-A4B-it), originally developed by Google DeepMind. Jean-Pierre Granger developed the documented model adaptations and separate inference optimizations. The quantization lineage credits Unsloth. We thank the Google DeepMind, Unsloth, llama.cpp and ggml contributors. This project is not affiliated with, sponsored by, or endorsed by Google, Google DeepMind or Unsloth.

VecKtor-Core is a 30-layer mixture-of-experts model, expanded to 144 routed experts per layer, with 8 selected per token per layer. Its Cycle 3 GGUF and separate LoRA are being reviewed for a planned free download. No weights, binaries or installer are available here. No release date is announced.

Historical internal V8 tests on a Windows PC with a Radeon RX 9060 XT 16 GB recorded 854/1,000 and a median end-to-end rate of 44.05 tokens/s on the archived campaign. These are not independent measurements or a direct comparison with base Gemma. [Benchmark details](BENCHMARKS.md) · [Hardware](HARDWARE_REQUIREMENTS.md).

[Model card](MODEL_CARD.md) · [Architecture](ARCHITECTURE.md) · [Lineage](MODEL_LINEAGE.md) · [Attribution](ATTRIBUTION.md) · [Roadmap](ROADMAP.md) · [FAQ](FAQ.md) · [Contributing](CONTRIBUTING.md) · [Project website](https://vecktor-os.com/)
