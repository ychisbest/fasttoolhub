---
slug: "gramcore"
term: "GramCore"
date: "2026-12-23T00:32+08:00"
source: "gh"
score: 0.83
url: "https://github.com/next-wong/gramcore"
locale: "en"
excerpt: "Surging day-1 GitHub repo GramCore (next-wong/gramcore, 39 stars on 2026-12-22): open-source CH32V103 strain-gauge digital scale firmware with sampling, median + adaptive filtering, dual-time-constant creep compensation, zero tracking, and OLED UI."
intro: "**GramCore** (`next-wong/gramcore`) is an **open-source strain-gauge digital scale firmware for the CH32V103C8T6 MCU**, launched on GitHub on December 22, 2026 (39 stars on day 1).\n\nStructured cleanly into 10 functional directories, it implements a complete weighing pipeline from scratch—including signal filtering, creep compensation, OLED UI, keypad handling, flash storage, and a PC data link."
explain: "## Core Features & Algorithms\n\n- **Digital Filtering**: Combines a 3-point median filter with adaptive exponential smoothing to balance fast step response and static stability.\n- **Creep Compensation**: Uses a dual-time-constant lag model to estimate and compensate load-cell creep.\n- **Tare & Automatic Zero Tracking**: Instant `CLR` zero/tare plus gradual zero-drift correction when unloaded and stable.\n- **Full Embedded Stack**: OLED interface, keypad interaction, persistent flash settings, and PC telemetry link."
usage: "## Who It's For\n\nEmbedded engineers, CH32V RISC-V hobbyists, and hardware makers building precision digital scales or load-cell instruments.\n\n## Getting Started\n\n1. Explore the repo: [github.com/next-wong/gramcore](https://github.com/next-wong/gramcore).\n2. Build and flash onto a CH32V103C8T6 target wired to your strain-gauge frontend and OLED display."
---
