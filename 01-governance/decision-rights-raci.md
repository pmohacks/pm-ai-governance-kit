# AI vs Human Governance Matrix (Decision Rights RACI)

Clear decision rights prevent two opposite mistakes: avoiding approved tools out of uncertainty, or surrendering delivery accountability to confident prose. Review this table during project kickoff so every role boundary stays explicit.

**Key:**
- **D (Draft / Prepare):** May read approved local files and prepare staged drafts inside `04-drafts-for-human-review/` (or print marked drafts in chat when running in corporate browser mode).
- **V (Verify Facts & Numbers):** Must check dates, owners, and primary records independently before accepting AI prose.
- **A (Accountable & Final Sign-Off):** Holds sole human authority to approve, reject, override, or share outward.
- **X (Prohibited):** Never permitted for the AI assistant inside this governed workspace.

---

| Project Activity | AI Assistant Role | Human PM Role | IT / Sponsor Role | Mandatory Control Gate |
|---|---|---|---|---|
| Sorting & copying messy files from `00-drop-files-here/` | **D** (3-column Dry-Run table only) | **A / V** (Confirm `YES`) | - | 3-column table (`File | Proposed Folder | Plain Reason`) before moving |
| Updating `01-governance/project-context.md` & System Card | **D** (Diff preview) | **A / V** | Informed if scope shifts | Diff review + `ai-change-log.md` row |
| Extracting action items from raw meeting notes | **D** (Flags `[OWNER MISSING]`) | **A / V** | Informed | Zero guessed owners or due dates |
| Risk log comparison & escalation flags | **D** (Applies Sec. 5 escalation triggers) | **A / V** (Independent check first) | Informed as needed | Independent human check + exact row citations |
| Closing an open risk or slipping a milestone date | **X** (May propose only) | **A / V** | **A** (Baseline milestones) | Written stakeholder confirmation |
| Drafting a scope-change impact memo | **D** (3 trade-off options) | **V** | **A** (Approves budget/date) | Formal change-control sign-off |
| Sending emails, team chat posts, or editing live trackers | **X** (Prohibited) | **A** (Manual copy/review/send) | Recipient | Local staging in `04-drafts-for-human-review/` only |
| Enabling or widening a Connector / MCP integration | **X** (Prohibited) | **V** (Runs 5-gate Playbook 06) | **A** (IT / InfoSec sign-off) | Logged in `connector-and-mcp-registry.md` |
| Proposing updates to `AI-GOVERNANCE.md` or Playbooks | **D** (Before/After block only) | **A / V** (Manual human paste for Charter) | IT review if scripts included | Logged in `ai-change-log.md`; Charter stays human-edited |
| Logging caught errors, prompt injections, or overrides | **D** (Flags anomaly) | **A / V** (Records root cause) | Compliance review if needed | Entry in `incident-and-override-log.md` |
