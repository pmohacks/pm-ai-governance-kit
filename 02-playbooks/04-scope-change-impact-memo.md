# Playbook 04: Scope Change Impact Memo

**Purpose:** Turn casual hallway or meeting requests ("can we just add one quick export?") into an objective trade-off decision memo comparing Schedule, Cost, and Quality before work enters the backlog.

---

## Step 1: Compare Request Against Baseline Context
1. Read `01-governance/project-context.md` (specifically Section 3: In Scope vs Explicitly Out of Scope) and current milestones.
2. Quote the exact wording of the new request from source notes (`[UNCONFIRMED REQUEST]` until approved).

## Step 2: Assess Three-Way Delivery Impact
Map every concrete impact without guessing numbers:
- **Schedule Impact:** Which baseline milestone moves, and by how many working days (or `[ESTIMATE NEEDED FROM TECH LEAD]`).
- **Effort / Cost Impact:** Additional hours, vendor change order, or testing cycles required.
- **Risk & Quality Impact:** Regression testing, data migration, or support exposure introduced by adding the item.

## Step 3: Present Three Clear Sponsor Options
Never accept informal scope quietly. Stage `04-drafts-for-human-review/YYYY-MM-DD-scope-impact-DRAFT.md` with three explicit sponsor choices:
- **Option 1 (Swap Equal Effort):** Deliver the new request inside the original launch date by deferring a lower-priority item of equal size to Phase 2.
- **Option 2 (Extend Timeline / Add Budget):** Add the new request to Phase 1 and shift the target launch date by `X` working days (plus formal change fee if applicable).
- **Option 3 (Defer to Phase 2):** Protect the baseline launch date and log this request cleanly for post-launch release.

Include a simple sign-off box at the bottom for `[SPONSOR_01]` to initial one option before any engineering work begins.
