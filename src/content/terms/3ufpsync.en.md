---
slug: "3ufpsync"
term: "3uFPSync"
date: "2026-12-21T16:32+08:00"
source: "gh"
score: 0.86
url: "https://github.com/khanhduytran0/3uFPSync"
locale: "en"
excerpt: "Multi-repo breakout GitHub term 3uFPSync (khanhduytran0/3uFPSync at 1,803 stars + soci-art/3uFPSync-iOS port at 755 stars in 2 days): reuses 3uTools' device-registration/AirFair sync service to permasign delisted iOS apps like LocalDevVPN without reversing afsync.rq."
intro: "**3uFPSync** is a breakout multi-repo iOS sideloading tool on GitHub (`khanhduytran0/3uFPSync` with 1,800+ stars and the `soci-art/3uFPSync-iOS` port with 755+ stars within 48 hours).\n\nRather than reverse-engineering `afsync.rq` from scratch, 3uFPSync reuses 3uTools' device-registration and AirFair/FairPlay sync workflow to push re-personalized IPAs onto iOS devices, enabling permasigning of delisted apps such as `LocalDevVPN`."
explain: "## What Problem It Solves\n\nStandard free Apple developer sideloading expires every 7 days, making it tedious to keep delisted utility apps like LocalDevVPN running on iOS. 3uFPSync provides an alternative FairPlay credential sync path to keep those apps permanently signed.\n\n## Key Features\n\n- **AirFair Credential Reuse**: Runs a lightweight Python sync flow (`run.py`) without needing a full `afsync.rq` re-implementation.\n- **Delisted App Permasigning**: Demonstrated out of the box with a re-personalized `LocalDevVPN` IPA.\n- **Rapid Multi-Repo Adoption**: Quickly spawned an on-device iOS port (`3uFPSync-iOS`) alongside the upstream desktop tool."
usage: "## Who It's For\n\niOS security researchers, sideloading enthusiasts, and developers who need delisted utilities like LocalDevVPN persistently signed on test devices.\n\n## Getting Started\n\n1. Review the architecture and `run.py` workflow at [khanhduytran0/3uFPSync](https://github.com/khanhduytran0/3uFPSync).\n2. Install the Python requirements and follow the device sync steps, or check the community `3uFPSync-iOS` port.\n3. Test on a secondary iOS device first and evaluate the security implications before installing third-party credentials."
---
