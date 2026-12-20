# Approved Connector & Plug-in Inventory

**Security alignment:** Maps plug-in supply-chain checks, least-privilege token rules, and Simon Willison's **Three-Wire Exposure Rule** (for full OWASP and NIST codes, see `06-research-and-standards/standards-crosswalk.md`).

Rule: **No connector, browser web-fetch plug-in, Model Context Protocol server, or third-party skill file runs inside a project workspace until vetted via the 5 gates in `02-playbooks/06-vet-a-connector-mcp-or-skill.md` and logged below.**

---

## Active Workspace Inventory

| Name & Pinned Version / Hash | Type | Publisher / Verification Status | IT / InfoSec Approved? | Permission Scope | Untrusted Content Exposure? | Three-Wire Check | Kill-Switch / Revoke Owner | Review Date |
|---|---|---|---|---|---|---|---|---|
| `pmo-ai-governance-kit` (v2.5) | Local Folder + Plain `.md` Playbooks | PMO Hacks (Plain-text verified locally) | Local policy checked | Local files only (zero external write/web) | Only files placed in `00-drop-files-here/` (read-only) | **PASS** (Zero external outbound path) | `[PM_LEAD]` (Close/detach folder) | `YYYY-MM-DD` |
| Example: OpenAlex / Crossref Research Connector | Read-Only Research Connector (Separate Clean Session Only) | **Unverified third-party community repository** (Requires IT code review & pinned version) | `[Pending IT]` | Read-only public literature lookup only | Public abstracts only (treated strictly as untrusted data) | **PASS ONLY IF ISOLATED** (Zero private project data in same session) | `[IT_ADMIN]` | `YYYY-MM-DD` |
| Example: Live Email / Chat / Tracker Write Connector OR Web Browse | Outbound / Web Channel | - | **NO (Blocked)** | Read + Write / External URL Fetch | High | **FAIL** (Connects all three wires) | Disabled by Charter Sec. 9 | - |

---

## Quick Verification Rules Before Adding a Row
1. **Default Deny on Unapproved Plug-ins:** If a colleague shares a handy plug-in or community connector link, never enable it on a work account until IT reviews provenance, source commit version, and permission scoping.
2. **Inspect Plain Text & Tool Metadata:** Security research (Snyk, Feb 2026: 36.82% of 3,984 community skill packages carried flaws, including 76 confirmed malicious) showed hidden prose or poisoned tool descriptions can trick agents into leaking data. Inspect every file in plain text first.
3. **Keep Wire #3 Disconnected (`AI-GOVERNANCE.md` Sec. 9):** Run public research tools strictly inside an isolated session with zero client data attached, keep web browsing disabled during company or client work, and route outbound messages manually through `04-drafts-for-human-review/`.
