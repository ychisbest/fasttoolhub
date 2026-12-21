---
slug: "nomodem"
term: "NoModem"
date: "2026-12-21T20:32+08:00"
source: "gh"
score: 0.94
url: "https://github.com/jonathanmuller/NoModem"
locale: "en"
excerpt: "Viral GitHub repo jonathanmuller/NoModem (8,639 stars in 4 days): runs real LTE mobile connectivity and data directly on a $5 ESP32-S3 using its Wi-Fi radio as a software-defined LTE phone with a SoftSIM—no cellular modem chip and no physical SIM card (ESP-IDF 6.1.1, AGPL-3.0)."
intro: "**NoModem** is an open-source embedded radio project (`jonathanmuller/NoModem`, AGPL-3.0) that surged to over 8,600 GitHub stars within four days.\n\nIt brings real LTE cellular connectivity and data to a standard **$5 ESP32-S3** microcontroller—with **no cellular modem chip and no physical SIM card**—by turning the onboard Wi-Fi radio into a software-defined LTE phone paired with a SoftSIM."
explain: "## What Problem It Solves\n\nAdding 4G/LTE connectivity to IoT hardware normally requires a dedicated cellular modem module and physical SIM slot, driving up BOM cost, board space, and power draw. NoModem demonstrates how far a commodity Wi-Fi MCU can go with a software-defined LTE stack.\n\n## Key Highlights\n\n- **No Modem Chip, No SIM Card**: Uses an unmodified ESP32-S3's radio hardware together with a SoftSIM implementation.\n- **Built on ESP-IDF 6.1.1**: Runs on off-the-shelf ESP32-S3 dev kits such as the ESP32-S3-DevKitC-1.\n- **Bandwidth Support**: `10 MHz` LTE channels are marked working, with `20 MHz` support available as experimental.\n- **Real Cellular Data**: Establishes genuine LTE network connections and transfers real data."
usage: "## Who It Is For\n\nEmbedded systems engineers, SDR hobbyists, IoT prototypers, and telecommunications researchers exploring low-cost cellular stacks.\n\n## Getting Started\n\n1. Grab any standard **ESP32-S3** board and set up **ESP-IDF 6.1.1**.\n2. Clone the repository and review the flashing and lab-network instructions at [github.com/jonathanmuller/NoModem](https://github.com/jonathanmuller/NoModem).\n3. Configure the SoftSIM profile and test with a `10 MHz` band first in a compliant RF environment."
---
