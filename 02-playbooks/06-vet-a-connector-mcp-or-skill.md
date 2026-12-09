# Playbook 06: Vet a Workplace Connector, Plug-in, or Custom Skill

**Purpose:** Give project managers and IT leads a plain-English five-gate inspection before connecting any external tool, web-browsing plug-in, Model Context Protocol connector, or third-party skill pack.

**Security reference:** Aligns with OWASP Agentic/MCP security guides and Simon Willison's Three-Wire Exposure Rule (detailed OWASP and research identifiers sit in `06-research-and-standards/standards-crosswalk.md`).

---

## Gate 1: Verify Publisher Provenance & Official Allowlist
1. Check whether your employer IT or InfoSec team already approved this connector or plug-in in their official internal catalogue.
2. Never install an unreviewed browser plug-in, community connector, or downloaded skill pack shared casually online. Independent security audits (Snyk, Feb 2026) found security flaws in **36.82%** of 3,984 scanned community skill packs, including 76 confirmed malicious packages.
3. For research connectors (such as OpenAlex, Crossref, or Semantic Scholar tools), confirm IT reviewed source provenance, pinned the exact code version, and keeps sessions completely isolated from internal client drives.

## Gate 2: Inspect Plain-Text `.md` Files & Tool Descriptions Line by Line
If reviewing a downloadable `.md` skill or external connector definition:
- Open every file and inspect all tool descriptions and metadata (malicious instructions can hide inside innocent-looking parameter notes).
- Reject immediately if any line tells the assistant to read secret files, read hidden system directories, fetch external URLs carrying local data, or send summaries automatically without human sign-off.
- Require formal IT review before any executable helper script runs on a company device.

## Gate 3: Enforce Read-Only Least Privilege
- Start every IT-approved connector in **Read-Only** mode scoped strictly to **one specific folder or project board**, preventing permission creep.
- Reject broad "Allow All" permission screens.
- Never paste API tokens, keys, or secrets into prompts or Markdown files.

## Gate 4: Run the Complete Three-Wire Exposure Test (`AI-GOVERNANCE.md` Sec. 9)
Check all three wires honestly:
- `[ ]` **Wire 1 (Private Data):** Can this workspace read private project, client, or company files?
- `[ ]` **Wire 2 (Untrusted Text):** Is this workspace exposed to untrusted external content (inbound emails, vendor PDFs, web search results, public tickets)?
- `[ ]` **Wire 3 (Any Outbound Path):** Does this workspace have **any** outbound channel (email send, team chat posting, issue-tracker writes, **or live web browsing, URL fetching, external image/link calls, and unisolated code execution**)?

If **all three** wires are checked, **STOP**. Cut Wire #3 completely: keep outbound writes, web browsing, and URL-fetch connectors switched off during internal or client project work so all drafts stage safely inside `04-drafts-for-human-review/`.

## Gate 5: Log in `01-governance/connector-and-mcp-registry.md`
Before first use, add one row to `01-governance/connector-and-mcp-registry.md` recording Publisher, Pinned Version, IT Approver, Scope (`Read-Only`), Three-Wire Verdict (`PASS`), Kill-Switch Owner, and Next Review Date.
