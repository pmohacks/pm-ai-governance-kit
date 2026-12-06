# AI vs Human Governance Matrix (Decision Rights RACI)

Clear decision rights eliminate two extremes at once: ignoring AI out of fear, or handing over accountability by mistake. Edit the table below with your AI assistant during onboarding so every boundary stays explicit.

**Key:**
- **D (Draft / Prepare):** May inspect local approved files and place a draft in `04-drafts-for-human-review/`.
- **V (Verify Facts & Numbers):** Must check dates, named owners, and source files directly.
- **A (Accountable & Final Sign-Off):** Holds sole human authority to approve, reject, modify, or send externally.
- **X (Prohibited):** Never permitted under this workspace governance charter.

---

| Project Activity | AI Assistant Role | Human PM Role | Sponsor / Client Role | Mandatory Control Gate |
|---|---|---|---|---|
| Sorting & renaming messy files in `00-drop-files-here/` | **D** (Propose table only) | **A / V** (Confirm `YES`) | - | Dry-run table before any file move |
| Updating `01-governance/project-context.md` | **D** | **A / V** | Informed if baseline shifts | Diff review + `ai-change-log.md` entry |
| Extracting action items from raw meeting notes | **D** (Flags `[OWNER MISSING]`) | **A / V** | Informed | Zero guessed owners or dates |
| Weekly RAID comparison & RAG draft | **D** (Applies hard RAG rules) | **A / V** | Informed weekly | Objective R1-R3 threshold check |
| Closing an open risk or slipping a milestone date | **X** (May propose only) | **A / V** | **A** (for baseline milestones) | Written confirmation required |
| Drafting a scope-change impact memo | **D** (3 options + trade-offs) | **V** | **A** (Approves budget/date change) | Formal change control only |
| Sending emails, work chat posts, or updating live issue trackers / ERP | **X** (Prohibited) | **A** (Manual copy/review/send) | Recipient | Local draft staging only |
| Changing rules in `AI-GOVERNANCE.md` or `02-playbooks/` | **D** (Before/After diff) | **A / V** (Types `YES`) | - | Logged in `ai-change-log.md` |
