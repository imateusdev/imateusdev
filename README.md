### Hi, I'm Mateus

Software engineer from Curitiba, Brazil. I mostly write Rust, C and TypeScript, and
I like the layer underneath the app: parsers, query engines, compilers, memory.

Lately I've been picking open source projects I find interesting, reading their code
and sending fixes. So far that's a quantum compiler at Microsoft, a MySQL engine
written in Go, a 50k-star code graph tool and a terminal UI framework for .NET.

---

**Open source**

- **[microsoft/qdk](https://github.com/microsoft/qdk/pull/4348)**: the Stim parser in Microsoft's Quantum Development Kit now accepts blank and comment-only lines before a block's closing brace.
- **[codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp/pull/506)** (50k★): parameterized routes (`:id`, `{id}`, `<id>`) were silently failing to link in the code graph. Fixed it in C.
- **[Tabularis](https://github.com/TabularisDB/tabularis/pull/1722)**: added XLSX export, streamed from Rust in constant memory ([shipped in v0.35](https://tabularis.dev/blog/v0350-excel-export-find-replace-jetbrains-import)), plus export and SSH fixes on Windows.
- **[go-mysql-server](https://github.com/dolthub/go-mysql-server/pull/4260)**: index lookups on `JSON null` now match MySQL's behavior.
- **[Consolonia](https://github.com/Consolonia/Consolonia/pull/743)**: the render thread now reads an immutable snapshot of border brushes instead of shared state.
- **[Stump](https://github.com/stumpapp/stump/pull/1574)**: OPDS page links now respect the configured base path.

**Things I've built**

- **[loom-router](https://github.com/imateusdev/loom-router)**: a Tauri app that runs a local proxy so you can pick OpenRouter, Kimi, DeepSeek or Anthropic models right inside Codex.
- **[VagasDev](https://vagasdev.anacletotech.com)**: a tech job board for Latin America, fed by Python scrapers that pull in 10k+ jobs a week.

**Stack:** Rust · C · TypeScript · Go · Next.js · PostgreSQL · Redis · Docker · Cloudflare

[LinkedIn](https://linkedin.com/in/mateusanacleto)
