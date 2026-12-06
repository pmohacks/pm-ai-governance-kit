# Playbook 02: Meeting Notes to Actions & Decisions

**Purpose:** Convert messy call transcripts or bullet notes into an unambiguous action table, a verified decision list, and a list of open questions ready for human sign-off.

---

## Step 1: Read Source Notes & Context
1. Read `AI-GOVERNANCE.md` and `01-governance/project-context.md`.
2. Read the target raw meeting notes file (such as `03-projects/sample-project-warehouse-upgrade/03-meeting-notes-raw.md`).

## Step 2: Enforce Strict Action Extraction Rules
Every extracted action MUST contain all three required fields:
1. **One Named Owner** (role code or approved placeholder; if missing, write **`[OWNER MISSING]`**).
2. **One Specific Action Verb** (clear deliverable, never vague words like "look into" or "sync up").
3. **One Exact Due Date** (`YYYY-MM-DD`; if spoken vaguely as "soon" or "next week", write **`[DATE MISSING - said "next week"]`**).

## Step 3: Separate Decisions, Scope Signals & Escalations
Sort everything else into three crisp blocks:
- **Decisions Confirmed:** Only items with clear agreement; mark tentative statements as **`[UNCONFIRMED]`**.
- **Unapproved Scope Requests:** Flag any "while we are in there" or new deliverable asks separately so they route to `04-scope-change-impact-memo.md` rather than sneaking into the sprint.
- **Open Risks & Blockers:** Highlight any vendor delay, missing sign-off, or dependency slip with exact source line references.

## Step 4: Save Draft to `04-drafts-for-human-review/`
Write the clean summary to `04-drafts-for-human-review/YYYY-MM-DD-meeting-actions-DRAFT.md` with `[DRAFT - HUMAN REVIEW REQUIRED]` at Line 1. Never send follow-ups automatically.
