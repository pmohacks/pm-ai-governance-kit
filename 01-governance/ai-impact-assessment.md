# Proportional AI Impact Assessment (Four-Level Triage)

**Voluntary alignment note:** This practical single-project worksheet adapts concepts from Canada's *Directive on Automated Decision-Making* (Algorithmic Impact Assessment Levels I to IV), EU AI Act risk tiering, ISO/IEC 42001 Clause 6.1.4, and Singapore IMDA's *Model AI Governance Framework for Agentic AI* (Dimension 1). Completing it never constitutes legal compliance or formal regulatory certification.

Complete this three-minute scoring sheet before connecting AI to a real project workflow so oversight matches the real stakes.

---

## Step 1: Score Four Factors (1 to 4 Points Each)

| Factor | 1 Point (Low) | 2 Points (Moderate) | 3 Points (High) | 4 Points (Critical / Veto Trigger) | Your Score |
|---|---|---|---|---|---|
| **1. Data Sensitivity** | Public or fictional sandbox data only | Internal process notes with zero client info | Client names, vendor pricing, schedules (requires NDA verification) | Regulated PII, health, HR, finance, secrets, or unapproved NDA data | `[ ]` |
| **2. Decision Reversibility** | Pure local brainstorm; easily discarded | Internal action list reviewed before manual sharing | Executive forecast or client update draft | Contractual, hiring, financial, or production cutover call | `[ ]` |
| **3. External Autonomy** | Read-only local files (`00` to `05`), zero connectors or web browsing | Public read-only literature lookup in a separate clean session | Internal read-only tracker connector approved by IT | Any outbound send/write access OR live web fetch combined with private data | `[ ]` |
| **4. Blast Radius if Wrong** | Minor rework (< 30 mins) | Misaligned internal sprint task | Client trust hit or missed steering decision | Legal breach, NDA violation, or safety/financial harm | `[ ]` |
| **Highest Single Score / Total (4 to 16)** | | | | | **Max `[ ]` / Sum `[  ]`** |

---

## Step 2: Apply Mandatory Veto Rule, Then Match Total Score

> **Hard Single-Factor Veto Rule (Read First):** If **ANY single factor above scores `4`**, stop immediately. The workflow is automatically classified **Level IV (Very High / Prohibited)** regardless of total score.

| Single-Factor & Total Check | Impact Level | Mandatory Controls Required Inside This Kit |
|---|---|---|
| **Total 4 to 6 (Max score <= 2)** | **Level I (Low Impact)** | Confirm approved workplace tool + basic human read-through before use. |
| **Total 7 to 9 (Max score <= 3) OR Total 4 to 6 with any factor = 3** | **Level II (Moderate Impact)** | Level I controls + `project-context.md` + `project-ai-system-card.md` + `04-drafts-for-human-review/` staging + explicit human `YES` on file moves. |
| **Total 10 to 12 (Max score <= 3)** | **Level III (High Impact)** | Level II controls + written client approval & local placeholder masking (`[CLIENT_01]`) + mandatory human priority check (`START-HERE.md` Step 5) + peer review by a second lead before sponsor release + quarterly audit of `ai-change-log.md`. |
| **Any single factor = 4 OR Total 13 to 16** | **Level IV (STOP / Escalate)** | **Stop.** Do not run in a self-serve project workspace. Remove prohibited Tier 4 data or disable external write/web tools first, or escalate to InfoSec, Privacy, and Legal for formal governance review under your organisation's internal policy. |

---

## Step 3: Record Your Triage Result
- **Project / Workflow Code:** `______________________`
- **Assessed Date & Reviewer:** `______________________`
- **Highest Single Score & Assigned Impact Level (I to IV):** `______________________`
- **Pause / Retirement Trigger (when to shut off this workflow):** `______________________`
