---
base_model: google/gemma-4-26B-A4B-it
tags:
- gguf
- moe
- local-inference
---

# VecKtor-Core 28+ — Cycle 3

VecKtor-Core is an independent derivative of [Gemma 4 26B A4B IT](https://huggingface.co/google/gemma-4-26B-A4B-it), originally developed by Google DeepMind. Jean-Pierre Granger developed the documented model adaptations and separate inference optimizations. The quantization lineage credits Unsloth. We thank the Google DeepMind, Unsloth, llama.cpp and ggml contributors. This project is not affiliated with, sponsored by, or endorsed by Google, Google DeepMind or Unsloth.

The planned release consists of a GGUF and a separate Cycle 3 LoRA. Intended use: local inference and development/testing. Models can hallucinate; review outputs before relying on them. Supported languages and minimum hardware have not been independently established. The 32,768-token figure is a historical V8 configuration, not a universal compatibility guarantee. No files are downloadable from this documentation preview.
