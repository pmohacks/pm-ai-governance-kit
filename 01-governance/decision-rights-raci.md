# AI vs Human Governance Matrix (Decision Rights RACI)

Clear decision rights prevent two opposite mistakes: avoiding approved tools out of uncertainty, or surrendering delivery accountability to confident prose. Review this table during project kickoff so every role boundary stays explicit.

**Key:**
- **D (Draft / Prepare):** May read approved local files and write staged drafts inside `04-drafts-for-human-review/`.
- **V (Verify Facts & Numbers):** Must check dates, owners, and primary records independently before viewing prose.
- **A (Accountable & Final Sign-Off):** Holds sole human authority to approve, reject, override, or send outward.
- **X (Prohibited):** Never permitted inside this governed workspace.

---

| Project Activity | AI Assistant Role | Human PM Role | IT / Sponsor Role | Mandatory Control Gate |
|---|---|---|---|---|
| Sorting & renaming messy files in `00-drop-files-here/` | **D** (Propose table only) | **A / V** (Confirm `YES`) | - | Dry-run table before any file move |
| Updating `01-governance/project-context.md` & System Card | **D** | **A / V** | Informed if scope shifts | Diff review + `ai-change-log.md` entry |
| Extracting action items from raw meeting notes | **D** (Flags `[OWNER MISSING]`) | **A / V** | Informed | Zero guessed owners or due dates |
| Weekly RAID comparison & objective RAG draft | **D** (Applies hard R1-R3 rules) | **A / V** (Cognitive forcing check first) | Informed weekly | Independent human check + citations |
| Closing an open risk or slipping a milestone date | **X** (May propose only) | **A / V** | **A** (baseline milestones) | Written stakeholder confirmation |
| Drafting a scope-change impact memo | **D** (3 trade-off options) | **V** | **A** (Approves budget/date) | Formal change-control signature |
| Sending emails, work chat posts, or editing live trackers / ERP | **X** (Prohibited) | **A** (Manual copy/review/send) | Recipient | Local staging in `04-drafts/` only |
| Enabling or widening a Connector / MCP integration | **X** (Prohibited) | **V** (Runs Playbook 06) | **A** (IT / InfoSec sign-off) | Logged in `connector-and-mcp-registry.md` |
| Installing or updating a Custom Skill (`SKILL.md`) or Playbook | **D** (Before/After diff) | **A / V** (Line-by-line review + `YES`) | IT check if scripts included | Logged in `ai-change-log.md` |
| Logging caught hallucinations, prompt injections, or overrides | **D** (Flags anomaly) | **A / V** (Records root cause) | Compliance review if needed | Entry in `incident-and-override-log.md` |
