[← All JurisAtlas Jurisdictions](https://github.com/jurisatlas) · [Unified Multi-Country Installer](https://github.com/jurisatlas/cli) · [English README](../README.md)

**Languages:** [English](../README.md) | **Slovenščina**

# Uradno pravno raziskovanje za vašega AI pomočnika — Slovenia (`si-legal-mcp`)

Ta brezplačni Model Context Protocol (MCP) strežnik v bralnem načinu povezuje vašega AI pomočnika (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev) s Pravno-informacijskim sistemom RS (`pisrs.si`) in bazo Sodna praksa (`sodnapraksa.si`) za **Slovenia**.

**Brezplačno & Odprtokodno (MIT) · Samo za branje z uradnih portalov · Brez API ključev · Ne posega v osebne datoteke · Odstranitev z 1 klikom**

---

## Preprosta namestitev (Brez programiranja, brez ZIP-a)

> [!TIP]
> **Namestitveni program v 1 datoteki (Brez ZIP-a):** Prenesite samo spodnjo datoteko in dvokliknite — v ozadju samodejno prenese vse potrebne datoteke z GitHuba in odpre grafičnega čarovnika. Celoten ZIP (`<> Code` → `Download ZIP`) ostaja na voljo kot možnost.
> - **Windows:** [`Click_Here_To_Install_Windows.bat`](https://github.com/jurisatlas/si-legal-mcp/raw/main/Click_Here_To_Install_Windows.bat)
> - **macOS:** [`Click_Here_To_Install_Mac.command`](https://github.com/jurisatlas/si-legal-mcp/raw/main/Click_Here_To_Install_Mac.command)
> - Potrebujete več držav? Uporabite **[Združeni namestitveni program (jurisatlas/cli)](https://github.com/jurisatlas/cli)** ali **[jurisatlas-mcp](https://github.com/jurisatlas/jurisatlas-mcp)**.

1. **Prenesite 1 datoteko:** Kliknite povezavo Windows (`.bat`) ali macOS (`.command`) zgoraj (ali izbirno celoten ZIP).
2. **Dvoklik za zagon:** Zaganjalnik samodejno prenese najnovejše datoteke z GitHuba v ozadju in odpre namestitveno okno.
3. **Povezava AI aplikacij:** Preverite samodejno zaznane AI programe (Claude Desktop & Claude Code CLI, Cursor, VS Code (GitHub Copilot / Cline / Roo Code), Windsurf, Google Antigravity & Gemini CLI, LM Studio, OpenAI Codex CLI, and Continue.dev), kliknite **Install to Selected AI Clients** in ponovno zaženite AI aplikacijo.

**Opomba za ChatGPT Desktop / Web & Claude Web:** Te aplikacije uporabljajo oddaljeni HTTPS MCP URL (`--transport streamable-http`, glejte spodaj).

### Povezava prek MCP povezave ali JSON

- **1-Click Links & Claude `.mcpb`:** [jurisatlas.github.io](https://jurisatlas.github.io) (Cursor `cursor://`, VS Code `vscode:mcp/`, Claude Desktop `.mcpb`).
- **Local MCP JSON (`uvx`):** `si-legal-mcp` via `https://github.com/jurisatlas/si-legal-mcp/archive/refs/heads/main.zip` (see Developer Reference below; no Git required).
- **Remote HTTPS MCP (`https://.../mcp`):** `si-legal-mcp --transport streamable-http --host 0.0.0.0 --port 8000` or 1-click deploy on FastMCP Cloud / Render via [`jurisatlas-mcp`](https://github.com/jurisatlas/jurisatlas-mcp).

<details>
<summary><b>Vidite opozorilo Windows SmartScreen ali macOS Gatekeeper? (Običajno in varno)</b></summary>

- **Windows (SmartScreen):** Kliknite **Več informacij (More info)** → **Vseeno zaženi (Run anyway)**.
- **macOS (Gatekeeper / Sequoia):** Odprite **Sistemske nastavitve → Zasebnost in varnost** ter kliknite **Vseeno odpri (Open Anyway)**.

</details>

**Varnost & odstranitev z 1 klikom:** Deluje izključno v bralnem načinu z javnimi uradnimi portali in ne dostopa do osebnih datotek. Za popolno odstranitev ponovno zaženite namestitev in kliknite **Uninstall / Remove**.

---

## Preizkusite takoj: 3 primeri pozivov

1. > Preveri sklic `ECLI:SI:VSRS:2024:II.IPS.10.2024 or PISRS` v uradnih registrih za Slovenia in povzemi ključno pravno stališče.
2. > Poišči veljavno zakonodajo in sodno prakso za Slovenia glede konkretnega pravnega vprašanja z uradnimi povezavami.
3. > Prikaži tristopenjsko strukturo sodišč za Slovenia in poišči novejše odločbe višjih sodišč.

---

## Stopnje sodišč in uradni viri

| Stopnja sodišča | Zajeta sodišča |
|:---|:---|
| **1. stopnja (Okrajna in okrožna sodišča)** | Okrajna sodišča (44 Local Courts), Okrožna sodišča (11 District Courts), Delovna sodišča & Upravno sodišče RS |
| **2. stopnja (4 Višja sodišča)** | 4 Višja sodišča (Ljubljana, Maribor, Celje, Koper) & Višje delovno in socialno sodišče |
| **3. stopnja (Vrhovno in Ustavno sodišče RS)** | Vrhovno sodišče Republike Slovenije (VSRS) & Ustavno sodišče Republike Slovenije (USRS) |

- **PISRS - Pravno-informacijski sistem Republike Slovenije (pisrs.si):** [https://pisrs.si](https://pisrs.si) (`pisrs.si`, `uradni-list.si`, `dz-rs.si`)
- **Sodna praksa RS (sodnapraksa.si — Višja sodišča, Upravno sodišče & Vrhovno sodišče):** [https://www.sodnapraksa.si](https://www.sodnapraksa.si) (`sodnapraksa.si`, `sodisce.si`, `us-rs.si`)

---

<details>
<summary><b>Tehnična dokumentacija za razvijalce (6 orodij MCP, 3 pozivi, uvx, ročni JSON & Streamable HTTP)</b></summary>

### Standardized MCP Tools (6 Tools)

| Tool | Description |
|:---|:---|
| `search_legislation` | Searches enacted statutes, codes, regulations, and official gazettes in Slovenia. Returns `source_tier` (`official_registry_api` vs `web_search_fallback`) and structured `warnings`. |
| `search_case_law` | Searches national jurisprudence and judicial archives for Slovenia, tagging official API vs web fallback hits. |
| `search_tiered_court_decisions` | Filters case law by judicial instance (`first_instance`, `appellate_regional` — Higher Courts (Višja sodišča), `supreme_constitutional`) or a sub-portal key. |
| `list_court_hierarchy` | Returns the complete 3-tier court structure and official sub-portal keys for Slovenia. |
| `get_legal_document_markdown` | Fetches full statutory or judgment text (HTML or `.pdf`) and converts it to clean paginated Markdown. |
| `verify_citation` | Verifies legal citations against live sources, returning `VERIFIED_OFFICIAL_RECORD` only for official registry API hits, `UNCONFIRMED_WEB_MATCH` for web fallback hits, or `NOT_FOUND`. |

### Built-in MCP Prompts (3 Native Prompts)

- `verify_citations_in_draft` — Extract and audit every Slovenia citation in a legal brief, memo, or contract.
- `research_statute_and_precedent` — Research controlling statutes and multi-tier case law for a legal issue.
- `map_court_hierarchy` — Map the 3-tier court escalation path and locate appellate decisions.

### Run Directly with `uvx` (No Git Required)

```bash
uvx --from https://github.com/jurisatlas/si-legal-mcp/archive/refs/heads/main.zip si-legal-mcp
```

### Remote HTTPS / Streamable HTTP Mode (ChatGPT Desktop / Web & Claude Web)

```bash
uvx --from https://github.com/jurisatlas/si-legal-mcp/archive/refs/heads/main.zip si-legal-mcp --transport streamable-http --host 127.0.0.1 --port 8000
```

### Manual JSON Configuration

**Claude Desktop / Cursor / Windsurf / Antigravity / LM Studio (`mcpServers`):**

```json
{
  "mcpServers": {
    "si-legal-mcp": {
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/si-legal-mcp/archive/refs/heads/main.zip",
        "si-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

**VS Code (`Code/User/mcp.json` — uses `"servers"` + `"type": "stdio"`):**

```json
{
  "servers": {
    "si-legal-mcp": {
      "type": "stdio",
      "command": "uvx",
      "args": [
        "--from",
        "https://github.com/jurisatlas/si-legal-mcp/archive/refs/heads/main.zip",
        "si-legal-mcp"
      ],
      "env": {
        "PYTHONIOENCODING": "utf-8"
      }
    }
  }
}
```

</details>

---

> **Ni pravni nasvet:** JurisAtlas je pripomoček za pravno raziskovanje. Besedila vedno preverite v Uradnem listu in uradnih bazah. Samo `VERIFIED_OFFICIAL_RECORD` izvira iz uradnega API-ja. ([MIT License](../LICENSE))
