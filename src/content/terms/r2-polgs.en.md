---
slug: "r2-polgs"
term: "R2-PolGS"
date: "2026-12-24T20:32+08:00"
source: "gh"
score: 0.74
url: "https://github.com/r-h-chen/R2-PolGS"
locale: "en"
excerpt: "R2-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification"
intro: "**R2-PolGS** is a research code repository at [r-h-chen/R2-PolGS](https://github.com/r-h-chen/R2-PolGS); the paper is [arXiv:2612.31838](https://arxiv.org/abs/2612.31838). The full title in the README is \"R²-PolGS: High-Fidelity Polarimetric Splatting via Roughness-Guided Illumination and Residual-Progressive Densification\", marked AAAI 2027, by Ruihao Chen, Jiahao Luo, Zhou Liu, Xiaoli Liu and Zhangji Lu.\n\nThe README says: \"Official implementation of R²-PolGS for reflective surface reconstruction from multi-view polarimetric images. Built upon PolGS.\""
explain: "## Data\n\nThe README says it uses the same data format as PolGS and validates R²-PolGS on the RMVP3D and SMVP3D subsets from PolGS and NeRSP, and on the PANDORA dataset:\n\n- **SMVP3D**: 36 views per scene (12 × 3).\n- **RMVP3D**: 31 views for `shisa` and 34 views for `frog`.\n- **PANDORA**: all 35 views per scene.\n\nEach scene folder contains RGB images, Stokes components (S0, S1, S2), object masks and camera parameters in `cameras.npz`; all views are used for training and testing.\n\n## Environment\n\nThe authors tested on Ubuntu 20.04 with CUDA 11.8, Python 3.7.13 and an NVIDIA RTX 4090 GPU (24 GB). Setup requires PyTorch 1.12.1 with CUDA, the dependencies in `requirements.txt`, three custom submodules (diff-gaussian-rasterization, simple-knn, cubemapencoder) and PyTorch3D.\n\n## Acknowledgments\n\nThe README thanks the authors of PolGS, ResGS (Residual Densification of 3D Gaussian for Efficient Detail Recovery), Gaussian surfels for surface reconstruction, and 3D Gaussian Splatting with Deferred Reflection."
usage: "## Who it is for\n\nResearchers and students working on 3D reconstruction, Gaussian splatting and polarimetric imaging.\n\n## How to start\n\n1. Clone the repository: `git clone https://github.com/r-h-chen/R2-PolGS.git`.\n2. Create the environment: `conda create -n r2-polgs python=3.7.13 -y` and activate it.\n3. Install PyTorch 1.12.1 (CUDA), the other dependencies and the custom submodules, then install PyTorch3D following its official guide.\n4. Prepare data in the directory structure shown in the README, update the data paths in `train.bash`, and run `bash train.bash`."
---
