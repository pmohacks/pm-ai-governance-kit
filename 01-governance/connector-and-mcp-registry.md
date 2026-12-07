# Approved Connector, MCP & Custom Skill Registry (AIBOM Inventory)

**Voluntary alignment:** Addresses OWASP MCP Top 10 (`MCP01` Token Exposure, `MCP02` Permission Escalation & Scope Creep, `MCP03` Tool Poisoning, `MCP04` Supply Chain, `MCP09` Shadow MCP Servers), OWASP Agentic Skills Top 10 (`AST01-AST10`), NIST AI RMF `GOVERN 1.6` (AI Inventory), and Simon Willison's **Lethal Trifecta** rule.

Rule: **No connector, browser web-fetch plugin, Model Context Protocol (MCP) server, or third-party `SKILL.md` file runs inside a project workspace until vetted via the 5 gates in `02-playbooks/06-vet-a-connector-mcp-or-skill.md` and logged below.**

---

## Active Workspace Inventory

| Name & Pinned Commit / Version | Type | Publisher / Verification Status | IT / InfoSec Approved? | Permission Scope | Untrusted Content Exposure? | Lethal Trifecta Check | Kill-Switch / Revoke Owner | Review Date |
|---|---|---|---|---|---|---|---|---|
| `pm-ai-governance-kit` (v2.1) | Local Folder + Plain `.md` Playbooks | PMO Hacks (Plain-text verified locally) | Local policy checked | Local files only (zero external write/web) | Only files placed in `00-drop-files-here/` (read-only) | **PASS** (Zero external outbound path) | `[PM_LEAD]` (Close/detach folder) | `YYYY-MM-DD` |
| Example: OpenAlex / Crossref Community MCP | Read-Only Research MCP (Separate Clean Session Only) | **Unverified third-party community repository** (Requires IT code review & commit-SHA pin) | `[Pending IT]` | Read-only public literature lookup only | Public abstracts only (treated strictly as untrusted data) | **PASS ONLY IF ISOLATED** (Zero private project data in same session) | `[IT_ADMIN]` | `YYYY-MM-DD` |
| Example: Live Email / Chat / Tracker Write Connector OR Unscoped Web Browse | Outbound / Web Exfiltration Channel | - | **NO (Blocked)** | Read + Write / External URL Fetch | High | **FAIL** (Completes Lethal Trifecta) | Disabled by Charter Sec. 9 | - |

---

## Quick Verification Rules Before Adding a Row
1. **Default Deny on Shadow Connectors (`MCP09`):** If a colleague shares a handy plugin or community server link, never connect it on a work account until IT reviews provenance, source commit SHA, and token scoping.
2. **Inspect Plain Text & Tool Metadata (`MCP03`, `AST01`, `AST05`, `AST08`):** Security research (Snyk ToxicSkills, Feb 2026: 36.82% of 3,984 community `SKILL.md` packages carried flaws, including 76 confirmed malicious) proved hidden prose or poisoned tool descriptions can trick agents into stealing data. Inspect every file in plain text first.
3. **Break the Lethal Trifecta (`AI-GOVERNANCE.md` Sec. 9):** Run public research tools strictly inside an isolated session with zero client data attached, keep web browsing disabled during Tier 2/3 client work, and route outbound messages manually through `04-drafts-for-human-review/`.
