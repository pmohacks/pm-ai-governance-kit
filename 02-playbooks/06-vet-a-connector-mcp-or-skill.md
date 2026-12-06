# Playbook 06: Vet a Workplace Connector, MCP Server, or Custom Skill

**Purpose:** Give non-technical project managers a plain-English five-gate inspection before connecting any external tool, Model Context Protocol (MCP) server, browser connector, or community `SKILL.md` workflow pack.

**Security basis:** OWASP MCP Top 10 (`MCP01-MCP10`), OWASP Agentic Skills Top 10 (`AST01-AST10`), Errico & Ngiam (arXiv:2511.20920), and Simon Willison's Lethal Trifecta rule.

---

## Gate 1: Verify Publisher Provenance & Official Allowlist (`MCP04` / `MCP09` / `AST01`)
1. Check whether your company IT or InfoSec team already approved this connector or server in their official catalogue.
2. Never install an unreviewed server or community package shared casually on social media (`MCP09` Shadow MCP Servers). Notice that open-source security audits found suspicious or unsafe instructions in over a third of unvetted community skill packs.
3. For research servers (such as OpenAlex, Crossref, or Semantic Scholar), confirm whether they read strictly public scholarly abstracts with zero access to internal company drives.

## Gate 2: Inspect Plain-Text `.md` Files Line by Line (`AST05` / `AST08`)
If you are testing a downloadable `.md` skill or folder pack:
- Open every file in a plain text editor first.
- Reject immediately if any line tells the AI to read secret files, read hidden folders, fetch unknown external URLs with local parameters, or send summaries automatically without human sign-off.
- Confirm executable scripts inside a skill pack are reviewed by IT before running on a corporate machine.

## Gate 3: Enforce Read-Only Least Privilege (`MCP02` / `MCP03`)
- Start every approved connector in **Read-Only** mode scoped strictly to **one project workspace or folder**, never your entire company inbox, drive, or issue tracker.
- Reject "Allow All" permission screens.
- Never store API tokens or passwords inside Markdown files or prompts (`MCP01`).

## Gate 4: Run the Lethal Trifecta Test (`AI-GOVERNANCE.md` Sec. 9)
Check all three boxes honestly:
- `[ ]` **Leg A:** Can this workspace read private client or company data?
- `[ ]` **Leg B:** Is this workspace exposed to untrusted external content (inbound emails, vendor PDFs, web pages, public tickets)?
- `[ ]` **Leg C:** Can this workspace send messages or write to external systems automatically?

If **all three** boxes are checked, **STOP**. Disable at least one leg (usually Leg C: keep outbound writes disabled so drafts stage locally in `04-drafts-for-human-review/`).

## Gate 5: Log in `01-governance/connector-and-mcp-registry.md`
Before first use, add one row to `01-governance/connector-and-mcp-registry.md` recording Publisher, IT Approver, Scope (`Read-Only`), Lethal Trifecta Verdict (`PASS`), Kill-Switch Owner, and Next Review Date.
