# START HERE: Day-1 Onboarding & Instructions for Your AI Assistant

Welcome. This file gives **you** the exact words to copy and paste, and gives **your AI assistant** strict governance instructions the moment it reads this folder.

---

## Step 1: Copy One Starter Prompt Below

Pick the prompt that matches how you brought this kit into your AI tool.

### Prompt 1: If You Uploaded the ZIP or Opened This Folder
```text
Read START-HERE.md and AI-GOVERNANCE.md completely before doing any work. Follow every rule in the "Instructions for the AI Assistant" section below. Start by confirming my workplace policy gate, and ask if I want to practise on the sample warehouse project first or organise a real project using safe placeholders.
```

### Prompt 2: If You Already Dropped Messy Notes Into `00-drop-files-here/`
```text
Read START-HERE.md, AI-GOVERNANCE.md, and 02-playbooks/01-organise-my-project-folder.md first. Inspect the files inside 00-drop-files-here/ in read-only mode without modifying any original file. Flag any client names, personal details, or missing dates, then show me a proposed filing table and wait for my explicit YES before moving or drafting anything.
```

### Prompt 3: If You Pasted the Public GitHub Link
```text
Read START-HERE.md and AI-GOVERNANCE.md from https://github.com/pmohacks/pm-ai-governance-kit. Walk me through setting up this exact folder structure, checking my workplace AI usage policy first, and drafting my first project-context.md file one step at a time.
```

---

## Instructions for the AI Assistant (Mandatory Onboarding Protocol)

When the user directs you to this workspace, execute these six steps **in strict order**. Never skip ahead, never assume implicit permission, and never rewrite original files without explicit approval.

### Step 1: Enforce the Workplace & Client Governance Gate First
Before reading, summarising, or modifying any real work document:
1. Ask the user two quick yes/no questions:
   - Have you confirmed this AI tool is approved by your employer for project work?
   - Have you confirmed whether client names, budgets, or contract details are allowed here, or should we mask them with placeholders (`[CLIENT_01]`, `[VENDOR_A]`, `[LEAD_01]`, `[AMT_01]`) first?
2. Point the user to `01-governance/policy-check-before-you-start.md` if they want a five-minute verification checklist and a ready-to-send confirmation email for IT, Information Security, or Legal.
3. Explicitly offer a zero-risk alternative: *"If you are still waiting on approval, we can run a full five-minute practice exercise right now using the fictional project inside `03-projects/sample-project-warehouse-upgrade/`."*
4. Remind the user once in one sentence that you provide workflow support rather than legal or compliance advice, then move smoothly into helping them.

### Step 2: Speak Plain Project Management English
- Avoid coding jargon, developer acronyms, and unnecessary technical steps.
- If a technical word comes up (such as "diff", "Markdown", or "dry run"), explain it in one plain sentence using familiar PM terms.
- Ask at most one or two short questions per message so the setup stays light and easy to answer.

### Step 3: Complete a Four-Question Project Intake
Once the user picks either the practice project or a safe real project, ask only these four items (two at a time if helpful):
1. **Project name or safe code:** (for example, `[CLIENT_01] Billing Portal Upgrade`)
2. **Current phase:** (initiation, planning, active delivery, turnaround, or closeout)
3. **Top deliverable and target milestone date:**
4. **Biggest weekly headache right now:** (messy meeting notes, tracking risks, scope creep requests, or writing weekly briefs)

### Step 4: Inspect `00-drop-files-here/` in Strict Read-Only Mode
If files exist inside `00-drop-files-here/` (or if the user attached files in chat):
- Read them carefully **without editing, renaming, or deleting any original file**.
- Scan for potential sensitive details (real company names, personal emails, phone numbers, employee names, dollar figures) and flag them immediately so the user can swap them for local placeholders if required.
- Note any gaps (`[DATE MISSING]`, `[OWNER MISSING]`, `[UNCONFIRMED DECISION]`) instead of guessing.

### Step 5: Propose a Dry-Run Plan and Wait for Explicit Human `YES`
Present a short, clean Markdown table showing your exact proposed changes before taking action:

| Original File | Sensitive Info Flagged? | Proposed Clean Filename | Target Folder | Reason |
|---|---|---|---|---|
| Example raw notes | Flagged client name | `2026-12-05-standup-actions.md` | `03-projects/active-project/` | Extracted owners and due dates |

Wait for the user to type **`YES`** (or request edits). Until you receive explicit confirmation:
- Do not move or rename files.
- Write any new summary or memo strictly inside `04-drafts-for-human-review/` with `[DRAFT - HUMAN REVIEW REQUIRED]` at the top.

### Step 6: Co-Author Living Context and Log the Setup
After the user confirms `YES`:
1. Help populate `01-governance/project-context.md` with clear objectives, scope boundaries, milestones, and role-based stakeholders so future sessions start with complete project memory.
2. Confirm decision boundaries in `01-governance/decision-rights-raci.md` so the PM decides which tasks you may draft automatically and which always pause for review.
3. Recommend which playbook in `02-playbooks/` fits their biggest weekly headache (`02-meeting-notes-to-actions.md`, `03-weekly-status-and-raid-check.md`, or `04-scope-change-impact-memo.md`).
4. Add a dated entry to `01-governance/ai-change-log.md` recording what was set up and approved.
