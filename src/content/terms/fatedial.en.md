---
slug: "fatedial"
term: "FateDial"
date: "2026-12-24T00:32+08:00"
source: "x+gh"
score: 0.74
url: "https://x.com/baibaikei/status/2135758295856202008"
locale: "en"
excerpt: "FateDial is an open-source MCP server that uses a local deterministic Chinese calendar engine to cast BaZi, Ziwei Doushu and almanac charts for AI, avoiding calendar mistakes by the model."
intro: "**FateDial** is an open-source MCP project that helps AI cast traditional Chinese calendar charts. A Chinese X post says a new open-source MCP project called FateDial appeared on GitHub the night before, built to fix the problem of large models miscalculating BaZi charts.\n\nThe matching GitHub repository describes itself as a “Deterministic Chinese calendar MCP server (BaZi Four Pillars, Life K-Line, Ziwei Doushu, Chinese Almanac, Compatibility, 2027 Tai Sui) powered by tyme4ts — zero API keys, zero LLM calendar hallucinations.” The repository was created at 19:09 Beijing time on 22 December 2026."
explain: "## The problem it targets\n\nLarge models often make mistakes when they compute lunar dates, solar terms and BaZi charts themselves. FateDial hands chart calculation to a local deterministic calendar engine, and the model only interprets the result.\n\n## Features listed in the post\n\n- Chart calculation uses a local deterministic calendar engine, including the exact Start of Spring moment, true solar time correction, and China's daylight saving time from 1986 to 1991; the same birth time always gives the same chart\n- Features include BaZi charts, Five Elements distribution, ten-year luck cycles, Ziwei Doushu, the Chinese almanac, BaZi compatibility, 2027 Tai Sui and lucky colors, and a life K-line (the post says the next-ten-years section of the life K-line is paid)\n- Runs locally without networking, registration or an API key\n- Supports MCP clients such as Claude Desktop, Cursor, Windsurf and Cline"
usage: "## Who it is for\n\nUsers and developers who want BaZi, Ziwei or almanac lookups inside an AI client, with accurate calendar calculation.\n\n## Getting started\n\n1. Read the post [about the FateDial MCP](https://x.com/baibaikei/status/2135758295856202008) and follow its link to the project.\n2. Add it as an MCP server to Claude Desktop, Cursor, Windsurf or Cline following the project instructions.\n3. In chat, provide details such as birth time, let the MCP cast the chart, then ask the model to interpret it.\n4. Birthplace longitude and daylight saving time affect results, so check time zone and true solar time settings."
---
