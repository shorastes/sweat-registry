<p align="center">
  <img src="https://raw.githubusercontent.com/shorastes/sweat/main/ui/assets/logo.svg" alt="Sweat Registry" width="84" height="84" />
</p>

<h1 align="center">Sweat Registry</h1>

<p align="center">
  <strong>Zero-Server Open Catalog of Skills, Instructions &amp; MCP Servers</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/items-481%20verified-DC2626?style=flat-square" alt="481 Verified Items" />
  <img src="https://img.shields.io/badge/skills-223-18181B?style=flat-square" alt="223 Skills" />
  <img src="https://img.shields.io/badge/instructions-193-18181B?style=flat-square" alt="193 Instructions" />
  <img src="https://img.shields.io/badge/MCP%20servers-65-18181B?style=flat-square" alt="65 MCP Servers" />
  <img src="https://img.shields.io/badge/categories-24-18181B?style=flat-square" alt="24 Categories" />
  <a href="https://github.com/shorastes/sweat"><img src="https://img.shields.io/badge/powered%20by-Sweat%20Hub-E11D48?style=flat-square" alt="Sweat Hub" /></a>
</p>

**Sweat Registry** is the community-curated, zero-server JSON catalog ([`registry.json`](registry.json)) powering **[Sweat Hub](https://github.com/shorastes/sweat)** and **[Sweat Harness](https://github.com/shorastes/sweat-harness)**.

It indexes **481 upstream-verified entries** — **`SKILL.md` skills**, **instruction profiles**, and **Model Context Protocol (MCP) servers** — across **24 categories** for **Claude Code**, **OpenAI Codex**, **OpenCode**, **Cursor**, **Windsurf**, **GitHub Copilot**, **Gemini CLI**, **Cline**, **Antigravity**, **Hermes Agent**, **Grok CLI**, **ZCode**, and **Sweat Harness**.

Because the catalog is served directly from `raw.githubusercontent.com` with standard HTTP `ETag` caching, any client can sync and search the entire directory offline in milliseconds without hosted infrastructure or GitHub REST API rate limits.

---

## The Sweat Ecosystem

Sweat is a modular, zero-server open-source ecosystem of three repositories sharing a unified `sweat.yaml` and `~/.sweat/` store:

| Repository | Role | Stack & Highlights |
| :--- | :--- | :--- |
| **[Sweat Registry (`shorastes/sweat-registry`)](https://github.com/shorastes/sweat-registry)** *(this repo)* | **Community Open Catalog (`registry.json`)** | Zero-server, PR-curated directory of **481 verified items** (**223 skills**, **193 instructions**, **65 MCP servers**) across **24 categories**, including official Anthropic & Model Context Protocol entries. |
| **[Sweat Hub (`shorastes/sweat`)](https://github.com/shorastes/sweat)** | **Agent Hub, Sync Engine & MCP Gateway** | Hybrid **Blood + Rust + Tauri v2** desktop app & CLI. Installs, scopes (`targets`), and syncs skills, instructions, and MCP configs across **13 AI coding agents** + native token-saving MCP Gateway (`sweat serve`). |
| **[Sweat Harness (`shorastes/sweat-harness`)](https://github.com/shorastes/sweat-harness)** | **Standalone Meta-Harness & Multi-Agent Orchestrator** | **100% pure Rust + Tauri v2** 3-pane Studio (EN / PT-BR) & CLI. Orchestrates Claude Code, Codex, OpenCode, Hermes, Anthropic/OpenAI routers, and local Ollama with parallel `git worktree` Swarms, Auto-Failover, Shadow-Git rollback, and AES-256-GCM Key Vault. |

---

## Catalog Overview

Every `github:`, `npm:`, `pypi:`, `docker:`, and `remote:` source in `registry.json` is verified against its upstream repository or package registry.

- **223 Skills (`SKILL.md`):** Includes official **Anthropic** skills (`anthropics/*`), `addyosmani/agent-skills`, `obra/superpowers`, `sickn33/agentic-awesome-skills`, official **Blood** compiler/stdlib skills, **75 game development skills** (Godot, Unity, Unreal, Roblox, Three.js, Phaser), and **35 scientific research skills** (bioinformatics, chemistry, statistics, quantum).
- **193 Instructions:** Curated engineering conventions, code review playbooks, and `github/awesome-copilot` domain instructions ready to sync into `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, or `.cursor/rules/`.
- **65 MCP Servers:** Official **Model Context Protocol** reference servers (`modelcontextprotocol/*`) plus production integrations for Context7, GitHub, Supabase, Cloudflare, Notion, Stripe, Atlassian, GitLab, Neon, Clerk, Auth0, Grafana, Kubernetes, Terraform, Playwright, Brave, Firecrawl, Tavily, Exa, MongoDB, Mem0, and more.

<details>
<summary><strong>All 24 Categories &amp; Item Counts</strong></summary>

| Category ID | Name | Entries | Category ID | Name | Entries |
| :--- | :--- | :---: | :--- | :--- | :---: |
| `blood` | Blood | 91 | `database` | Databases & SQL | 14 |
| `game-dev` | Game Development | 75 | `frontend` | Frontend & Web | 14 |
| `productivity` | Productivity & Workflow | 42 | `security` | Security | 10 |
| `science` | Science & Research | 35 | `languages` | Programming Languages | 8 |
| `data-ai` | AI, Agents & Data | 34 | `web` | Web Fetching & Search | 8 |
| `code-quality` | Code Quality & Review | 26 | `git` | Git & GitHub | 6 |
| `docs` | Documentation & Writing | 23 | `observability` | Observability | 5 |
| `design` | Design & UI/UX | 20 | `mobile` | Mobile | 4 |
| `devops` | DevOps & Cloud | 20 | `accessibility` | Accessibility | 3 |
| `testing` | Testing & QA | 20 | `memory` | Memory & Context | 2 |
| `backend` | Backend & APIs | 17 | `utilities` | Utilities | 2 |
| `filesystem` | Filesystem | 1 | `reasoning` | Reasoning | 1 |

</details>

---

## Quick Usage

### With Sweat Hub CLI or Desktop App

```bash
# Fetch the catalog into ~/.sweat/index.db (ETag-cached)
sweat update

# Search instantaneously offline by keyword, category, or kind
sweat search claude
sweat search --category security
sweat search postgres --kind mcp
sweat categories

# Install any entry and sync to Claude Code, Codex, OpenCode, or Sweat Harness
sweat add context7
sweat sync claude
sweat sync --global
```

### Direct Raw JSON Access (Any Tool)

```bash
curl -fsSL https://raw.githubusercontent.com/shorastes/sweat-registry/main/registry.json | head -n 40
```

---

## Schema v1 Reference

`registry.json` uses `schema_version: 1` with a top-level `categories` array and an `items` array:

```json
{
  "id": "blood",
  "kind": "skill",
  "name": "Blood Language Skill",
  "description": "Official Blood language syntax, compiler, and standard library skill.",
  "category": "blood",
  "keywords": ["blood", "compiler", "systems", "language"],
  "tags": ["official", "language"],
  "source": "github:anomalyco/blood@dev/skills/blood",
  "repo": "anomalyco/blood",
  "ref": "dev",
  "path": "skills/blood",
  "entrypoint": "SKILL.md",
  "homepage": "https://github.com/anomalyco/blood"
}
```

### Supported `kind` Values
- `skill` — Reusable `SKILL.md` capability package
- `instruction` — Markdown rules/conventions (`CLAUDE.md` / `AGENTS.md` / `.mdc`)
- `mcp` — Model Context Protocol server (`stdio` or remote HTTP/SSE)
- `plugin` — Bundled multi-asset agent plugin

### Supported `source` Schemes
- `github:<owner>/<repo>[@<ref>][/<path>]` — Direct GitHub raw file or tarball fetch
- `npm:<package>` — Node.js / `npx` MCP server package
- `pypi:<package>` — Python / `uvx` MCP server package
- `docker:<image>` — Containerized MCP server image
- `remote:<https-url>` — Hosted HTTP/SSE MCP endpoint

---

## Contributing via Pull Request

Community additions are welcome! To submit a skill, instruction profile, or MCP server:

1. Fork this repository and add your entry to [`registry.json`](registry.json) under an existing `category` ID (or propose a new category with `id`, `name`, `description`, and `keywords`).
2. Verify that:
   - `id` is unique, lowercase, and kebab-case (`[a-z0-9-]`).
   - The upstream `source` / `repo` / `homepage` URL is public, reachable, and points to an authentic upstream project.
   - `keywords` and `description` are clear and concise so offline search finds your item accurately.
   - No API keys, tokens, or private endpoints are included.
3. Validate JSON syntax before opening your PR:
   ```bash
   jq empty registry.json
   ```
   *(You can also generate a PR-ready entry bundle directly from a custom profile using `sweat harness publish <profile_name>`.)*

---

## License

The registry index and metadata schema are licensed under the **MIT License**. Individual upstream skills, instructions, and MCP servers referenced in `registry.json` remain subject to their respective upstream open-source licenses.
