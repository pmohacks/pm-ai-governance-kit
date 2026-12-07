# Playbook 05: Propose a New Written Rulebook Together

**Purpose:** Stop fixing the same AI mistake twice. Whenever an output misses a sponsor format, softens bad news, or repeats an unwanted phrasing habit, work with your AI assistant to draft a crisp rule addition for you to paste cleanly into `AI-GOVERNANCE.md` or create inside `02-playbooks/`.

---

## The One-Fix Rule
Fix a mistake once in conversation. Lock the fix in plain text so future sessions inherit your standard automatically. *(Note: Per `AI-GOVERNANCE.md` Section 7, `AI-GOVERNANCE.md` and `START-HERE.md` stay human-edited only to protect against indirect prompt poisoning — the AI drafts the exact lines for you to paste manually.)*

## Step 1: Describe the Gap in Plain English
Tell your AI assistant what bothered you about a draft, or name a recurring task you want standardised. Examples:
- *"Always start weekly updates on Line 1 with Red/Amber/Green status and cite exact RAID row IDs."*
- *"Draft a new playbook file for onboarding a new external vendor without skipping Infosec sign-off."*

## Step 2: Require a Before / After Diff Preview First
Instruct the AI:
> Propose the exact text change as a clear Before / After diff block first. Explain which risk or rework it prevents, and wait for my explicit YES before saving any playbook draft or printing my final Charter block.

## Step 3: Check for Conflicts Across Existing Rules
Before saying `YES`, confirm the proposed rule:
- Never weakens any data classification rule, NDA requirement, or human `YES` gate in `AI-GOVERNANCE.md`
- Names an exact staging destination (`04-drafts-for-human-review/`)
- Uses objective thresholds ("more than 5 working days") instead of vague adjectives ("fast")

## Step 4: Apply Safely & Record in `01-governance/ai-change-log.md`
- For standing updates to `AI-GOVERNANCE.md` or `START-HERE.md`, copy the AI's approved block and paste it into the file yourself on your computer.
- For new playbooks inside `02-playbooks/`, let Desktop Mode save after `YES` (or copy from Browser Chat).
- Append one dated row to `01-governance/ai-change-log.md` recording the change and approver.
