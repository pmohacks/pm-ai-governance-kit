# Playbook 01: Organise My Project Folder

**Purpose:** Turn an untidy pile of meeting notes, spreadsheets, and exports inside `00-drop-files-here/` into a clean, predictable folder index without losing or silently modifying any original document.

---

## Step 1: Read-Only Inspection & Privacy Scan
1. Read every file inside `00-drop-files-here/` without renaming, moving, or altering any original.
2. Check each file for sensitive details (real client company names, employee names, personal contact info, exact pricing, contract terms).
3. If unredacted Tier 3 or Tier 4 data appears, pause immediately and list the exact filenames so the PM can confirm approval or swap sensitive names for local placeholders (`[CLIENT_01]`, `[VENDOR_A]`, `[AMT_01]`).

## Step 2: Build a Dry-Run Filing Proposal
Create a clean table proposing exact lowercase, hyphenated filenames with `YYYY-MM-DD-` date prefixes (where dated):

| Original File | Privacy Flag? | Proposed Clean Name | Destination Folder | Why This Belongs Here |
|---|---|---|---|---|
| `Notes dec4 call.txt` | `[CLIENT_01]` name found | `2026-12-04-weekly-sync-notes.md` | `03-projects/<project>/notes/` | Dated raw sync record |

## Step 3: Mandatory Human Sign-Off Gate
Ask the PM: **"Type YES to approve moving and renaming these files, or tell me which rows to adjust."**
Do not rename or move anything until explicit human approval arrives.

## Step 4: Execute Approved Filing & Generate Master Index
1. Move and convert approved files cleanly into the agreed subfolders inside `03-projects/<project>/`.
2. Draft a concise `00-project-index.md` inside `04-drafts-for-human-review/` listing every active file, its source date, and a one-sentence summary of what it covers.
3. Recommend updating `01-governance/project-context.md` if any newly filed charter or schedule changes the project baseline.
