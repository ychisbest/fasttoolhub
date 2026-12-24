---
slug: "artmancer"
term: "Artmancer"
date: "2026-12-24T16:32+08:00"
source: "gh"
score: 0.7
url: "https://github.com/0velia/artmancer"
locale: "en"
excerpt: "Artmancer is a native Windows app for local AI image generation and editing, written in Rust, with no Python, ComfyUI, nodes or CUDA toolkit required; unzip and run, and it works offline once models are downloaded."
intro: "**Artmancer** is a local image generation app published by GitHub user 0velia. The repository [0velia/artmancer](https://github.com/0velia/artmancer) was created at 05:18 UTC on December 24, 2026 (13:18 Beijing time) and is described as \"A simple Windows app that makes and edits images on your own PC. No Python, no nodes.\" The README tagline: \"Unzip, start, type a prompt, get an image. No Python. No setup.\""
explain: "## Features\n\nThe README says: \"Artmancer makes and edits images on your own Windows PC. It's a native program written in Rust, down to the code that runs the models: no Python, no ComfyUI running behind it, no nodes, no terminal, no CUDA toolkit to install. Everything it needs is in the zip, and the models are a click away inside the app. No account, no cloud: once you have your models it works offline, and nothing you type or make leaves your PC.\"\n\n- **Zero setup**: unzip and start; pick a model on first launch and the app downloads it.\n- **Built in Rust**: model inference, the upscaler and the window are one program, built on candle and egui, with some CUDA code for speed.\n- **Normal graphics cards**: large models run on 12 GB because parts wait in main memory until needed.\n- **No self-updates**: it never updates itself, and everything it needs is in its own folder.\n\nThe README's example image was made with a MOSS-Image model in 8 steps and upscaled to twice the size. Apart from a normal NVIDIA driver, nothing else is needed."
usage: "## Who it is for\n\nWindows users who want to generate or edit AI images locally without setting up Python or ComfyUI.\n\n## How to start\n\n1. Download the Windows zip from the releases of [0velia/artmancer](https://github.com/0velia/artmancer).\n2. Unzip and start the app; on first run choose a model and wait for the download.\n3. Type a prompt to generate an image, or use the editing features on an existing image; upscale if needed.\n4. An NVIDIA GPU with a working driver is required; on smaller GPUs choose smaller models."
---
