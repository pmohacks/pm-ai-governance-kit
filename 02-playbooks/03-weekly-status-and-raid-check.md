# Playbook 03: Weekly Status & RAID Diff Check

**Purpose:** Replace rushed Friday report writing with an objective week-over-week RAID comparison, hard Red/Amber/Green enforcement, and a tight Done / Blocked / Next brief staged for human sign-off.

---

## Step 1: Compare Prior Snapshot vs Current RAID Log
1. Read `01-governance/project-context.md` and the current `02-raid-log.csv`.
2. If a prior snapshot exists in `05-archive/`, compare row by row and surface:
   - New risks or blockers added this week
   - Due dates that moved silently since last week
   - Any risk marked Closed without documented verification notes
   - Open High/Critical items missing an owner or mitigation date

## Step 2: Apply Objective RAG Rules (Zero Sugarcoating)
Apply the exact triggers from Section 5 of `AI-GOVERNANCE.md`:
- **RED:** Any critical-path milestone slips more than 5 working days, OR an overdue high-impact blocker lacks an owner, OR unapproved variance exceeds baseline tolerance.
- **AMBER:** Any key milestone slips 1 to 5 working days, OR an external dependency awaits sign-off within 5 days, OR more than two actions lack named owners.
- **GREEN:** Zero critical-path slip, zero unowned high risks, all deliverables inside baseline.

Cite the exact row ID (for example, `R-02` or `I-01`) for why the status triggered Amber or Red.

## Step 3: Draft the Done / Blocked / Next Brief
Save `04-drafts-for-human-review/YYYY-MM-DD-weekly-brief-DRAFT.md` using strictly three scannable sections:
- **Overall Status & Trigger Reason:** (1 sentence citing objective RAG rule)
- **Done:** (max 3 verified milestones completed, <= 16 words per bullet)
- **Blocked / Decisions Needed:** (each blocker with owner, overdue days, and exact decision required from sponsor)
- **Next:** (top 3 deliverables due next week with exact target dates)

## Step 4: Mandatory Human Verification
Remind the PM to verify every RAG trigger, restore any local placeholders if needed, and archive last week's RAID copy in `05-archive/` only after confirming `YES`.
