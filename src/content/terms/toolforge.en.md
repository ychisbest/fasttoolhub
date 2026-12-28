---
slug: "toolforge"
term: "ToolForge"
date: "2026-12-28T12:32+08:00"
source: "x"
score: 0.68
url: "https://x.com/savannah__395/status/2136264265095090271"
locale: "en"
excerpt: "I built ToolForge to catch that before shipping."
intro: "**ToolForge** is an open-source tool that checks whether an API specification change would break old calls, and can turn the same API into an MCP server, a CLI and an Agent Skill. On December 25, 2026 (Beijing time), developer @savannah__395 posted: \"What breaks when an optional API field becomes required?\" and wrote: \"I built ToolForge to catch that before shipping. It checks old calls against a new spec and turns one API into an MCP server, a CLI, and an Agent Skill.\"\n\nThe repository [github.com/Savannah-395/toolforge](https://github.com/Savannah-395/toolforge) says: \"Build an MCP server, a CLI and an Agent Skill from the same OpenAPI, Swagger or cURL input. Preview the HTTP request each tool would send. When the API changes, replay old calls before you regenerate.\" The project is licensed under Apache-2.0."
explain: "## Generating tools\n\nToolForge accepts OpenAPI, Swagger or cURL input, and builds an MCP server, a CLI and an Agent Skill from the same input. It can preview the HTTP request each tool would send, so parameters and paths can be checked before generation.\n\n## Checking changes\n\nWhen the API changes, ToolForge replays old calls before you regenerate. The developer's example is an optional field becoming required. An old call that does not include that field may fail. Replaying old calls first can catch that kind of break before shipping.\n\n## Trying it\n\nThe project provides a website at [savannah-395.github.io/toolforge](https://savannah-395.github.io/toolforge/) and a browser Studio, where you can try the sample project or a sanitized specification. The release is v1.0.0."
usage: "## Who it is for\n\nDevelopers who maintain APIs and expose them to MCP clients, the command line, or agents.\n\n## How to start\n\n1. Open the [ToolForge repository](https://github.com/Savannah-395/toolforge) or [Studio](https://savannah-395.github.io/toolforge/studio.html?lang=en).\n2. Provide OpenAPI, Swagger or cURL input.\n3. Preview the HTTP requests that would be sent, then generate the MCP server, CLI and Agent Skill.\n4. After an API change, replay old calls before regenerating."
---
