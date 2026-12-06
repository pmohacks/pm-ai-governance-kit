# Playbook 05: Build a New Governance Rulebook Together

**Purpose:** Stop fixing the same AI mistake twice. Whenever you notice an output is too wordy, misses a column your sponsor expects, or applies the wrong escalation rule, work with your AI assistant to write that preference into a permanent Markdown rule.

---

## The One-Fix Rule
Fix a mistake once in conversation. Fix it permanently inside `AI-GOVERNANCE.md` or a playbook in `02-playbooks/`.

## Step 1: Describe the Gap in Plain English
Tell your AI assistant what bothered you about a draft, or name a recurring task you want standardised (for example, "vendor kickoff checklist" or "monthly steering deck prep"). Examples:
- *"Never open my weekly brief with greetings; start on Line 1 with overall status."*
- *"Create a new playbook in 02-playbooks/ for onboarding a new external vendor without missing security sign-off."*

## Step 2: Require a Before / After Diff Preview First
Instruct the AI:
> Propose the exact text change as a clear Before / After diff first. Explain which risk or delay the new rule prevents, and wait for my explicit YES before editing any governance file.

## Step 3: Check for Conflicts Across Existing Rules
Before approving `YES`, confirm the new rule:
- Does not weaken any data privacy rule or human sign-off gate in `AI-GOVERNANCE.md`
- Names a single concrete file destination (usually `04-drafts-for-human-review/`)
- Uses objective criteria ("within 2 working days") instead of vague adjectives ("fast")

## Step 4: Approve `YES` and Record in `01-governance/ai-change-log.md`
Once you confirm `YES`, have the AI apply the approved Markdown edit and append one dated row to `01-governance/ai-change-log.md` so your whole workspace keeps an auditable history of how your rules evolved.
