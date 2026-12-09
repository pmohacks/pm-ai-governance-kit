# 00 Drop Files Here (Inbox Staging Zone)

Put pre-screened meeting transcripts, raw notes, spreadsheet exports, or email text here before asking your AI assistant to organise them.

## Rules for This Folder
1. **Screen secrets out BEFORE dropping files here:** Never place passwords, API keys, HR/payroll records, or unapproved client NDA documents inside `00-drop-files-here/` (once an AI reads this folder, uploads may enter enterprise session logs). Confirm workplace and client rules first via `01-governance/policy-check-before-you-start.md`.
2. **Read-only inspection first:** Under `AI-GOVERNANCE.md`, the AI reads files here in strict read-only mode, displays a 3-column table (`File | Proposed Folder | Plain Reason`), and waits for your explicit **`YES`**.
3. **Copy + Archive (never delete originals):** Once you reply `YES`, clean copies move into `03-projects/<project-name>/` and untouched originals are saved inside `05-archive/` (creating a `05-archive/processed-inbox/` folder automatically).
