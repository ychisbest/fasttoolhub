---
slug: "sutram-4b"
term: "Sutram-4B"
date: "2026-12-28T12:32+08:00"
source: "huggingface"
score: 0.64
url: "https://huggingface.co/HariGovind777/Sutram-4B"
locale: "en"
excerpt: "is a 4-bit QLoRA adapter trained on top of"
intro: "**Sutram-4B** is a LoRA adapter for translating colloquial Romanized Malayalam mixed with English, known as Manglish, into English. The model page is [huggingface.co/HariGovind777/Sutram-4B](https://huggingface.co/HariGovind777/Sutram-4B). The radar record shows the model was created on December 25, 2026 (Beijing time).\n\nThe model page says: \"Sutram-4B targets Malayalam-English (ml-Latn Manglish) — colloquial Romanized Malayalam mixed with English as spoken and texted across Kerala. It is not Malaysian English.\" It adds that Sutram-4B (v2, 125 MB LoRA safetensors) is a 4-bit QLoRA adapter trained on top of `sarvamai/sarvam-translate` (4B, Gemma-3 architecture)."
explain: "## What it translates\n\nThe adapter targets real Kerala WhatsApp and spoken Manglish, including vowel drops, Kerala slang, sarcasm, idioms, and mid-sentence English code-switching. It also handles long mixed-script Malayalam and Manglish documents, aiming for natural English with 0.00% repetition loops. The page suggests pairing the adapter with the MIT-licensed anti-loop chunking and retry wrapper in Harigovind777/sutram.\n\n## Evaluation\n\nThe page says evaluation was run on a Kaggle NVIDIA T4 16 GB, on a strictly zero-leakage 50-sentence gold Manglish benchmark and 5 long mixed-script stress passages. Vanilla sarvam-translate scores 21.39 chrF++ and 3.42 BLEU on the gold set. Sutram-4B v2 with the wrapper scores 37.33 chrF++, an increase of 15.94, and 19.77 BLEU. On the long stress set, the vanilla model's repetition loops are 20.00%, and with the wrapper they are 0.00%."
usage: "## Who it is for\n\nPeople who need Kerala Manglish or mixed-script Malayalam translated into English, and developers studying adapters for lower-resource translation.\n\n## How to start\n\n1. Open the [model page](https://huggingface.co/HariGovind777/Sutram-4B).\n2. Load the base model sarvam-translate and the Sutram-4B adapter.\n3. For long text, use the anti-loop wrapper recommended on the page.\n4. Spot-check translations for slang and code-switching."
---
