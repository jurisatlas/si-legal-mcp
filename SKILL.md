---
name: si-legal-mcp-skill
description: Official Slovenia (SI) legislation, multi-tier court precedent research, and citation verification skill.
version: 2.0.1
author: JurisAtlas
license: MIT
---

# Slovenia Legal Research & Multi-Tier Case Law Skill (`si-legal-mcp`)

Use this skill whenever the user asks a legal question, drafts a pleading or contract, or researches case law across any judicial instance in **Slovenia (SI)**.

## Verification & Research Rules

1. **Honest Citation Verification:** Never fabricate a statutory provision or case citation. Query `search_legislation`, `search_case_law`, `search_tiered_court_decisions`, or `verify_citation` before citing any authority (e.g., `ECLI:SI:VSRS:2024:II.IPS.10.2024 or PISRS`). Clearly distinguish `VERIFIED_OFFICIAL_RECORD` (`official_registry_api`) from `UNCONFIRMED_WEB_MATCH` (`web_search_fallback`) and surface any `warnings`.
2. **Multi-Tier Judicial Coverage:**
   - **Tier 1 — First Instance:** Okrajna sodišča (44 Local Courts), Okrožna sodišča (11 District Courts), Delovna sodišča & Upravno sodišče RS
   - **Tier 2 — Higher Courts (Višja sodišča):** 4 Višja sodišča (Ljubljana, Maribor, Celje, Koper) & Višje delovno in socialno sodišče
   - **Tier 3 — Supreme & Constitutional:** Vrhovno sodišče Republike Slovenije (VSRS) & Ustavno sodišče Republike Slovenije (USRS)
   - **Primary Tiered Database:** Sodna praksa RS (sodnapraksa.si — Višja sodišča, Upravno sodišče & Vrhovno sodišče) (`https://www.sodnapraksa.si`)
3. **Built-in MCP Prompts:** Leverage `verify_citations_in_draft`, `research_statute_and_precedent`, and `map_court_hierarchy`.
