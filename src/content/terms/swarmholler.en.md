---
slug: "swarmholler"
term: "Swarmholler"
date: "2026-12-21T20:32+08:00"
source: "gh"
score: 0.91
url: "https://github.com/emberian/swarmholler"
locale: "en"
excerpt: "Trending GitHub repo emberian/swarmholler (2,188 stars in 5 days): a local, offline search engine for books and academic papers that builds SQLite FTS5 indexes from Anna's Archive dumps and other catalogs, fetches individual files via BitTorrent with hash verification, and resolves open-access PDFs by DOI via OpenAlex."
intro: "**Swarmholler** is a local, offline search engine for books and academic papers (`emberian/swarmholler`), gaining over 2,100 GitHub stars in five days.\n\nIt builds local **SQLite FTS5** indexes from Anna's Archive database dumps and other catalogs so you can search millions of titles offline from a terminal or browser and retrieve individual files on demand."
explain: "## What Problem It Solves\n\nWeb-based catalogs can suffer from downtime or rate limits, while mirroring entire archives locally is impractical. Swarmholler separates lightweight local search from targeted file retrieval.\n\n## Key Highlights\n\n- **Offline SQLite FTS5 Search**: Index millions of book and paper records locally (the starter catalog indexes 11.86M+ entries) and query from CLI or browser.\n- **Selective BitTorrent Retrieval**: Finds which torrent holds a chosen file, fetches only the required pieces, and verifies the result against the catalog hash.\n- **Instant OpenAlex DOI Lookup**: Works before building any index by fetching open-access PDFs via OpenAlex with `--doi`.\n- **Minimal Footprint**: Requires only Python 3.11+ (with SQLite FTS5) and `curl` on macOS or Linux."
usage: "## Who It Is For\n\nResearchers, archivists, and developers who want resilient, local-first literature search.\n\n## Getting Started\n\n1. Clone the repository: `git clone https://github.com/emberian/swarmholler.git && cd swarmholler`.\n2. Try an instant DOI lookup without building an index: `./swarmholler --doi 10.21105/joss.00024`.\n3. Follow the [GitHub README](https://github.com/emberian/swarmholler) to build the starter SQLite catalog for full offline search."
---
