---
slug: "sequin"
term: "Sequin"
date: "2026-12-24T16:32+08:00"
source: "x"
score: 0.72
url: "https://x.com/BngRithvik/status/2135989455064641669"
locale: "en"
excerpt: "Sequin is a programming language and git host for AI agents: every function declares permissions, each agent works on its own branch, and one board lets a human review what agents submit."
intro: "**Sequin** was announced by developer @BngRithvik on X at 06:42 UTC on December 24, 2026 (14:42 Beijing time): \"Introducing Sequin 🚀 The programming language and git host for AI agents. I wanted to see what an agent's code can touch before I merge it.\" The post lists three points: \"Permissions in every function. One branch per agent. One board to review it all.\" It describes the release as an early version for Mac and links to the GitHub repository [Rithvik1709/sequin-](https://github.com/Rithvik1709/sequin-) (created December 22, 2026)."
explain: "## Design\n\n- **Permissions in every function**: in the Sequin language, functions declare which permissions they need, so a reviewer can see directly what a piece of code can touch, such as files, the network or other resources.\n- **One branch per agent**: an agent's changes land on its own branch rather than directly on the main branch.\n- **One review board**: a human reviews diffs on a single board and decides to merge or ask the agent to change them.\n\nIn a follow-up post the author described the git workflow: \"Push your repo with normal git → Create a task, and an agent starts on its own branch → Review the diff on the board → Merge, or message the agent to change it. Works with code in any language. The permission check is for Sequin code.\"\n\n## Name clash\n\nAn earlier open-source project named Sequin (sequinstream) streams changes out of Postgres; it is a different product from this language and git host for AI agents."
usage: "## Who it is for\n\nDevelopers and teams using coding agents who care about permissions and review of agent-written code.\n\n## How to try it\n\n1. Watch the announcement and demo video: [Sequin launch post on X](https://x.com/BngRithvik/status/2135989455064641669).\n2. Check the repository [Rithvik1709/sequin-](https://github.com/Rithvik1709/sequin-) for installation details; the author says the early version is for Mac.\n3. Follow the described flow: push a repo, create a task, let the agent work on its own branch, review on the board, then merge."
---
