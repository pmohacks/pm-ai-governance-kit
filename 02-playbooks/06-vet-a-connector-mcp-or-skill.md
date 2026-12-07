# Playbook 06: Vet a Workplace Connector, MCP Server, or Custom Skill

**Purpose:** Give non-technical project managers a plain-English five-gate inspection before connecting any external tool, web-browsing plugin, Model Context Protocol (MCP) server, or third-party `SKILL.md` workflow pack.

**Security basis:** OWASP MCP Top 10 (`MCP01-MCP10`), OWASP Agentic Skills Top 10 (`AST01-AST10`), OWASP Agentic Applications Top 10 (`ASI01-ASI10`), Errico & Ngiam (arXiv:2511.20920), and Simon Willison's Lethal Trifecta rule.

---

## Gate 1: Verify Publisher Provenance & Official Allowlist (`MCP04` / `MCP09` / `AST01`)
1. Check whether your employer IT or InfoSec team already approved this connector or server in their official internal catalogue.
2. Never install an unreviewed MCP server, browser plugin, or community package shared casually online (`MCP09` Shadow MCP Servers). Independent security audits (Snyk ToxicSkills, Feb 2026) found security flaws in **36.82%** of 3,984 scanned community skills, including 76 confirmed malicious packages.
3. For research servers (such as OpenAlex, Crossref, or Semantic Scholar community connectors), confirm IT reviewed source provenance, pinned the exact commit SHA/version, and keeps sessions completely isolated from internal client drives.

## Gate 2: Inspect Plain-Text `.md` Files & Tool Descriptions Line by Line (`MCP03` / `AST05` / `AST08`)
If reviewing a downloadable `.md` skill or external connector definition:
- Open every file and inspect all tool descriptions/metadata (`MCP03` Tool Poisoning — malicious instructions can hide inside innocent-looking tool parameter descriptions!).
- Reject immediately if any line tells the assistant to read secret files, read hidden system directories, fetch external URLs carrying local data, or send summaries automatically without human sign-off.
- Require formal IT review before any executable helper script runs on a company device.

## Gate 3: Enforce Read-Only Least Privilege (`MCP02` / `ASI02` / `MCP01`)
- Start every IT-approved connector in **Read-Only** mode scoped strictly to **one specific folder or project board**, preventing permission escalation (`MCP02`) and tool misuse (`ASI02`).
- Reject broad "Allow All" OAuth consent screens.
- Never paste API tokens or secrets into prompts or Markdown files (`MCP01`).

## Gate 4: Run the Complete Lethal Trifecta Test (`AI-GOVERNANCE.md` Sec. 9)
Check all three legs honestly:
- `[ ]` **Leg A:** Can this workspace read private project, client, or company data?
- `[ ]` **Leg B:** Is this workspace exposed to untrusted external content (inbound emails, vendor PDFs, web search results, public tickets)?
- `[ ]` **Leg C:** Does this workspace have **any** outbound exfiltration or external-write path (email send, team chat posting, issue-tracker writes, **or live web browsing, URL fetching, external image/link calls, and unisolated code execution**)?

If **all three** legs are checked, **STOP**. Break at least one leg architecturally: keep outbound writes, web browsing, and URL-fetch connectors disabled during Tier 2/3 project work so all drafts stage safely inside `04-drafts-for-human-review/`.

## Gate 5: Log in `01-governance/connector-and-mcp-registry.md`
Before first use, add one row to `01-governance/connector-and-mcp-registry.md` recording Publisher, Pinned Version/Commit, IT Approver, Scope (`Read-Only`), Lethal Trifecta Verdict (`PASS`), Kill-Switch Owner, and Next Review Date.
