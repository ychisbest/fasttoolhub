---
slug: "actionmeshv2"
term: "ActionMeshV2"
date: "2026-12-22T12:33+08:00"
source: "hf"
score: 0.92
url: "https://huggingface.co/papers/2612.29558"
locale: "en"
excerpt: "ActionMeshV2 (HF paper & facebook/ActionMeshV2 Space) introduces self-supervised 3D shape factorization on generic VecSet latents to animate 3D assets following video motion for long 4D generation without shape degradation."
intro: "**ActionMeshV2** (*Self-Supervised 3D Shape Factorization for Long 4D Generation*) is a 4D generation framework and Hugging Face Space (`facebook/ActionMeshV2`) that animates a given 3D asset to follow the motion of a reference video.\n\nBuilt on generic **VecSet latents** from pretrained 3D generators, it factorizes the 3D representation into a fixed shape component and motion dynamics so long animations preserve asset identity."
explain: "## What Problem It Solves\n\nPrior feed-forward video-to-4D approaches either regenerate 3D latents every frame—causing high cost and gradual shape drift—or tie motion tightly to mesh vertices or 3D Gaussians. ActionMeshV2 decouples identity from motion in latent space.\n\n## Key Highlights\n\n- **Generic VecSet latents**: Works on pretrained 3D generator representations.\n- **Self-supervised shape factorization**: Changes how a 3D asset moves without degrading what it is.\n- **Interactive Space**: Live Gradio demo available at `facebook/ActionMeshV2`."
usage: "## Who It's For\n\n3D/4D generative AI researchers, game/VFX technical artists, and teams building video-driven 3D animation pipelines.\n\n## How to Try It\n\n1. Read the paper on Hugging Face: [huggingface.co/papers/2612.29558](https://huggingface.co/papers/2612.29558).\n2. Try the live Space: [huggingface.co/spaces/facebook/ActionMeshV2](https://huggingface.co/spaces/facebook/ActionMeshV2)."
---
