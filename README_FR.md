# VecKtor-Core 28+ — Cycle 3

**Dérivé de Gemma 4 26B A4B IT, créé par Google DeepMind** · [English](README.md)

![VecKtor-Core Cycle 3, IA locale et AMD RDNA4](assets/vecktor-core-banner.svg)

**Aperçu de la documentation. Poids du modèle pas encore publiés.**

VecKtor-Core est un dérivé indépendant de [Gemma 4 26B A4B IT](https://huggingface.co/google/gemma-4-26B-A4B-it), créé par Google DeepMind. Jean-Pierre Granger a réalisé les adaptations documentées du modèle et, séparément, les optimisations du moteur. La chaîne de quantification crédite Unsloth. Merci aux contributeurs de Google DeepMind, Unsloth, llama.cpp et ggml. Le projet n’est ni affilié à Google, Google DeepMind ou Unsloth, ni sponsorisé ou approuvé par eux.

Ce modèle à mélange d’experts compte 30 couches, avec 144 experts par couche et 8 sélectionnés par token et par couche. Le GGUF et son LoRA séparé font l’objet de vérifications pour un futur téléchargement gratuit. Aucun poids, binaire ou installateur n’est disponible ici. Aucune date de sortie n’est annoncée.

Les essais internes historiques du moteur V8 sur Windows avec une Radeon RX 9060 XT 16 Go ont donné 854/1 000 et un débit médian de 44,05 tokens/s de bout en bout sur la campagne archivée. Ni validation indépendante, ni comparaison directe avec Gemma d’origine. [Méthode](BENCHMARKS.md) · [Matériel](HARDWARE_REQUIREMENTS.md).

[Fiche modèle](MODEL_CARD.md) · [Architecture](ARCHITECTURE.md) · [Filiation](MODEL_LINEAGE.md) · [Attribution](ATTRIBUTION.md) · [Feuille de route](ROADMAP.md) · [Questions fréquentes](FAQ.md) · [Site du projet](https://vecktor-os.com/)
