---
slug: "mote-gs"
term: "mote.gs"
date: "2026-12-21T16:32+08:00"
source: "gh"
score: 0.85
url: "https://github.com/3merillon/mote"
locale: "en"
excerpt: "Trending GitHub graphics engine 3merillon/mote (mote.gs, 299 stars in 2 days): a WebGPU Gaussian splat engine written in TypeScript and hand-written WGSL that renders entire worlds from orbit down to a pebble directly from a density field—with zero training, no terrain triangles, and no sorting."
intro: "**mote.gs** (`github.com/3merillon/mote`) is an open-source **WebGPU Gaussian splat world engine** written from scratch in TypeScript and hand-written WGSL.\n\nWith no external engine framework, no neural training, no terrain triangles, and no splat sorting, mote.gs procedurally renders entire worlds directly from a continuous density field—scaling seamlessly from planetary orbit all the way down to a pebble."
explain: "## What Problem It Solves\n\nPlanetary-scale 3D worlds normally wrestle with triangle-mesh LOD popping and memory limits, while standard 3D Gaussian Splatting requires offline multi-view training and costly per-frame sorting. mote.gs demonstrates a training-free, sort-free procedural splat alternative right inside the browser.\n\n## Key Features\n\n- **Orbit-to-Pebble Continuous Scale**: Generates Gaussian splats directly from analytical density fields across huge zoom ranges.\n- **Zero Training, No Triangles, No Sorting**: Skips both traditional terrain polygons and conventional 3DGS training/sorting bottlenecks.\n- **Pure TypeScript & Hand-Written WGSL**: Clean, dependency-free codebase ideal for studying modern WebGPU compute and rendering.\n- **Instant Browser Demo**: Try it live at `mote.gs` on desktop Chrome/Edge with WebGPU enabled."
usage: "## Who It's For\n\nWebGPU engineers, graphics researchers, procedural-generation fans, and indie builders experimenting with next-gen browser 3D worlds.\n\n## Getting Started\n\n1. Launch the live demo in WebGPU-capable desktop Chrome or Edge at [mote.gs](https://mote.gs).\n2. Browse the TypeScript and WGSL source code at [3merillon/mote](https://github.com/3merillon/mote).\n3. Clone the repo locally to tweak the density fields and experiment with custom procedural biomes."
---
