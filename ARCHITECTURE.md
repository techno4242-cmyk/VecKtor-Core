# Architecture

The Cycle 3 GGUF has 30 layers, 144 experts per layer (4,320 layer-specific expert slots) and 8 selected per token per layer. Its tensor descriptor inventory contains 28,089,242,366 elements; this is not a count of active parameters per token. The historical Windows runtime used a 32,768-token configuration. The model weights, their LoRA, the V8 Vulkan runtime and the full private VecKtor OS application are distinct components.
