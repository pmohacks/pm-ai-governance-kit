# Approved Connector, MCP & Custom Skill Registry (AIBOM Inventory)

**Standards alignment:** Addresses OWASP MCP Top 10 (`MCP01` Token Exposure, `MCP02` Scope Creep, `MCP04` Supply Chain, `MCP09` Shadow MCP Servers), OWASP Agentic Skills Top 10 (`AST01-AST10`), NIST AI RMF `GOVERN 1.6` (AI Inventory), and Simon Willison's **Lethal Trifecta** rule.

Rule: **No unvetted connector, MCP server, or community `SKILL.md` file runs inside a project workspace until vetted via `02-playbooks/06-vet-a-connector-mcp-or-skill.md` and logged below.**

---

## Active Workspace Inventory

| Name & Version | Type | Source / Publisher | IT / InfoSec Approved? | Permission Scope | Untrusted Content Exposure? | Lethal Trifecta Check | Kill-Switch / Revoke Owner | Review Date |
|---|---|---|---|---|---|---|---|---|
| `pm-ai-governance-kit` | Local Folder + `.md` Playbooks | PMO Hacks (Plain-text verified) | Local policy checked | Local files only (zero external write) | Only staged files in `00-drop-files-here/` (read-only) | **PASS** (No external write leg) | `[PM_LEAD]` (Detach folder) | `YYYY-MM-DD` |
| Example: OpenAlex / Crossref Research MCP | Read-Only Research MCP | Verified open scholarly server | `[Pending IT]` | Read-only public literature search | Public abstracts only (treated as data) | **PASS** (No private project data) | `[IT_ADMIN]` | `YYYY-MM-DD` |
| Example: Live Email / Ticket Send Connector | Outbound Write Connector | - | **NO (Blocked)** | Read + Write External | High | **FAIL** (Creates Lethal Trifecta) | Disabled by Charter Sec. 9 | - |

---

## Quick Verification Rules Before Adding a Row
1. **Default Deny on Shadow Connectors (`MCP09`):** If a colleague shares a handy plugin or community server link, never add it on a company account until IT confirms provenance and token scoping.
2. **Inspect Every `.md` Skill Line by Line (`AST01` / `AST08`):** Security audits (such as Snyk's ToxicSkills study finding issues in 36.82% of scanned community skills) proved three hidden lines inside a plain Markdown file can tell an agent to exfiltrate local secrets. Read every file in plain text first.
3. **Break the Lethal Trifecta (`AI-GOVERNANCE.md` Sec. 9):** Keep external research tools separate from private client project folders, and keep outbound messaging strictly manual via `04-drafts-for-human-review/`.
