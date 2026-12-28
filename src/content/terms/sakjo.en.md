---
slug: "sakjo"
term: "Sakjo"
date: "2026-12-28T12:32+08:00"
source: "gh"
score: 0.62
url: "https://github.com/ydnmu/sakjo"
locale: "en"
excerpt: "Sakjo is a lightweight Windows uninstaller built in Rust. It runs as a portable executable and lets you review what remains after an uninstall."
intro: "**Sakjo** is a lightweight Windows uninstaller written in Rust, for seeing what an uninstall leaves behind. The repository is [github.com/ydnmu/sakjo](https://github.com/ydnmu/sakjo). The radar record shows the repository was created on December 25, 2026 (Beijing time). The README says: \"See what an uninstall leaves behind. Remove it, or put it back.\" and describes it as: \"A small, open-source uninstaller for Windows, written in Rust. One portable file of about 1.2 MB. No installer, no background service, no telemetry.\""
explain: "## Features\n\n- **Finds your software**: desktop programs, Microsoft Store apps, Steam and Epic games, and selected portable, WinGet and Scoop folders in one searchable list.\n- **Runs the real uninstaller**: one application or several in a row. Sakjo then checks with Windows whether the program is really gone.\n- **Shows the leftovers**: files, registry entries, shortcuts, services and scheduled tasks, each with the reason it was matched.\n- **Handles broken installations**: force uninstall helps when the original uninstaller is missing or fails.\n- **Lets you change your mind**: leftovers go to quarantine first and can be restored from History.\n- **Measures disk space**: see which applications take the most room.\n\n## Review before removal\n\nThe README stresses that you review before anything is removed, and nothing is ticked in advance. Leftovers are grouped as Confirmed, with strong evidence such as an entry that runs a file of the product, which can be ticked together; Probable, with weaker evidence such as a matching name, ticked one by one; and Kept, which stays on the PC with the reason, for example because another program uses it or it looks like a key or wallet."
usage: "## Who it is for\n\nWindows users who want to uninstall software and review leftover files and registry entries.\n\n## How to start\n\n1. Download the portable build from [GitHub Releases](https://github.com/ydnmu/sakjo/releases).\n2. Select software in the list and run its uninstaller.\n3. Review leftovers and decide what to tick based on the strength of the evidence.\n4. If something was removed by mistake, restore quarantined items from History."
---
