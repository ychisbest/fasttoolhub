---
slug: "ultra-ocr"
term: "Ultra OCR"
date: "2026-12-24T04:32+08:00"
source: "x"
score: 0.74
url: "https://x.com/sid_mnk/status/2135803815790313638"
locale: "en"
excerpt: "Ultra OCR is the flagship document OCR model from Pulse Labs, which returns each detected word in reading order with its position on the page and a confidence score."
intro: "**Ultra OCR** is the flagship OCR model released by Pulse AI Labs. The launch post says: “Today we're releasing Ultra OCR, the flagship OCR model from @Pulse__AI Labs, and with it our new word-level bounding boxes across the Pulse API.”\n\nPulse Labs' engineering page says the flagship OCR model returns each detected word in reading order, with its position on the page and a confidence score. The blog adds that Ultra OCR returns three things for every word on a page: the text, a confidence score and four corners in the original image."
explain: "## Why word positions matter\n\nThe blog explains that a reviewer who clicks an extracted value should land on the ink it came from, a citation in a generated answer should highlight the words it quotes, and a redaction should cover a name and nothing around it. Each depends on a box that fits the word.\n\n## Benchmark results\n\nPulse Labs compared Ultra OCR with seven configurations from Reducto, Extend and LlamaParse on four suites:\n\n- Four-suite mean of 89.64, first of eight configurations, ahead of Reducto R1 (Citations) at 88.07\n- Multilingual PDFs (406 pages): localized word recall 90.29%\n- CORD v2 receipts (100): 94.06%\n- GNHK handwriting (172 pages): 79.10%\n- ParseBench-1 (506 documents): required text coverage 95.10%\n- When a word counted only if its text was exact and its box overlapped the reference by at least 0.75, Ultra OCR recovered 67.76% of words; the next configuration recovered 53.99%\n\n## How it is used\n\nThe blog says word-level bounding boxes are one simple param on a Parse request in the V2 API."
usage: "## Who it is for\n\nBusinesses and developers extracting text from documents, receipts or handwriting who need results that can be traced back to the original page.\n\n## Getting started\n\n1. See the [Ultra OCR engineering page](https://engineering.runpulse.com/ultra-ocr) for benchmark results and examples.\n2. Read the [launch blog](https://www.runpulse.com/blog/introducing-ultra-ocr) for why word-level positions matter.\n3. Use it through the Pulse API: the blog says word-level bounding boxes are a parameter on a Parse request in the V2 API; check the Pulse documentation for the exact parameter."
---
