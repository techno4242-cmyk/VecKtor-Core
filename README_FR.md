# VecKtor-Core 28+ — Cycle 3 Community Preview

**Dérivé de Gemma 4 26B A4B IT, créé par Google DeepMind** · [English](README.md)

![VecKtor-Core Cycle 3, IA locale et AMD RDNA4](assets/vecktor-core-banner.svg)

[![⬇ TÉLÉCHARGER VECKTOR-CORE — GRATUIT](assets/download-cycle3-fr.svg)](https://huggingface.co/VecKtor-AI/VecKtor-Core-Cycle3-GGUF/resolve/bfb8b20b8efd2966d54af4e51ba3d2bb3a1bc3b7/vecktor-core-28b-v3-cycle3.gguf?download=true)

**GGUF · 18,7 Go · Apache 2.0 · Sans LoRA · Exécution locale · Téléchargement gratuit.**

[Téléchargement direct du GGUF](https://huggingface.co/VecKtor-AI/VecKtor-Core-Cycle3-GGUF/resolve/bfb8b20b8efd2966d54af4e51ba3d2bb3a1bc3b7/vecktor-core-28b-v3-cycle3.gguf?download=true) · [Fiche officielle Hugging Face](https://huggingface.co/VecKtor-AI/VecKtor-Core-Cycle3-GGUF) · [Manifeste SHA-256](https://huggingface.co/VecKtor-AI/VecKtor-Core-Cycle3-GGUF/blob/bfb8b20b8efd2966d54af4e51ba3d2bb3a1bc3b7/SHA256SUMS.txt)

VecKtor-Core est un dérivé indépendant de [Gemma 4 26B A4B IT](https://huggingface.co/google/gemma-4-26B-A4B-it), créé par Google DeepMind. Jean-Pierre Granger a réalisé les adaptations documentées du modèle et, séparément, les optimisations du moteur. La chaîne de quantification crédite Unsloth. Merci aux contributeurs de Google DeepMind, Unsloth, llama.cpp et ggml. Le projet n’est ni affilié à Google, Google DeepMind ou Unsloth, ni sponsorisé ou approuvé par eux.

Seul le GGUF est distribué, via Hugging Face. VecKtor V8 BALANCED, le LoRA, Llama Chat et VecKtor OS ne sont pas inclus.

## Performances mesurées sans LoRA

| Indicateur | Résultat |
| --- | ---: |
| Benchmark | 831/1 000 |
| Réponses parfaites | 62/100 |
| Réponses incomplètes | 0 |
| Erreurs techniques | 0 |
| Vitesse E2E | 43,01 tokens/s |
| Temps avant le premier token visible (TTFT) | ≈ 265 ms |
| VRAM dédiée | ≈ 13 Gio |
| Contexte configuré | 32 768 tokens |
| Contexte testé (pilote navigateur distinct) | 27 693 tokens d’entrée |

Mesuré sous Windows avec une AMD Radeon RX 9060 XT 16 Go et le moteur privé **VecKtor V8 BALANCED**. Le test à 27 693 tokens était distinct du benchmark de 100 questions. Les performances et la compatibilité ne sont pas garanties sur d’autres moteurs ou matériels.

[Fiche modèle](MODEL_CARD.md) · [Architecture](ARCHITECTURE.md) · [Filiation](MODEL_LINEAGE.md) · [Attribution](ATTRIBUTION.md) · [Feuille de route](ROADMAP.md) · [Questions fréquentes](FAQ.md) · [Site du projet](https://vecktor-os.com/)
