# Playbook 04: Scope Change Impact Memo

**Purpose:** Turn casual hallway or sponsor side requests ("can we also ship a mobile driver app before cutover?") into an objective trade-off memo comparing Schedule, Cost, and Quality before unapproved work enters active delivery.

---

## Step 1: Compare Request Against Baseline Charter Scope
1. Read `03-projects/<project>/01-charter-summary.md` (specifically Section 2 Approved Phase 1 Scope) or `01-governance/project-context.md` if filled in.
2. Quote the exact wording of the new request from source notes (`[UNCONFIRMED REQUEST]` until signed).

## Step 2: Assess Three-Way Delivery Impact
Map every concrete impact without inventing estimates:
- **Schedule Impact:** Which baseline milestone moves, and by how many working days (or write `[ESTIMATE NEEDED FROM TECH LEAD]`).
- **Effort / Cost Impact:** Additional hours, vendor change order, or testing cycles required.
- **Risk & Quality Impact:** Regression testing, data migration, security review, or support exposure introduced by adding the item.

## Step 3: Present Three Clear Sponsor Choices
Never absorb informal scope quietly. Stage `04-drafts-for-human-review/YYYY-MM-DD-scope-impact-DRAFT.md` (or print in chat in Browser Mode) with `[DRAFT - HUMAN REVIEW REQUIRED]` and three explicit sponsor choices:
- **Option 1 (Swap Equal Effort):** Deliver the new request inside the original launch date by moving an approved item of equal size to Phase 2.
- **Option 2 (Extend Timeline / Add Budget):** Add the new request to Phase 1 and shift target launch by `X` working days (plus formal change approval).
- **Option 3 (Defer to Phase 2):** Protect the baseline launch date and record this request in the Phase 2 backlog.

Include a simple sign-off box at the bottom for `[SPONSOR_01]` to initial one option before engineering begins.
