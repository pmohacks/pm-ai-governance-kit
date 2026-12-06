# Proportional AI Impact Assessment (Four-Level Triage)

**Standards alignment:** Inspired by the Government of Canada *Directive on Automated Decision-Making* (Algorithmic Impact Assessment Levels I to IV), EU AI Act risk tiering, ISO/IEC 42001 Clause 6.1.4, and Singapore IMDA's *Model AI Governance Framework for Agentic AI* (Dimension 1: Bound Risks Upfront).

Complete this three-minute scoring sheet before connecting AI to a new project workflow so your governance effort matches the actual stakes.

---

## Step 1: Score Four Factors (1 to 4 Points Each)

| Factor | 1 Point (Low) | 2 Points (Moderate) | 3 Points (High) | 4 Points (Critical) | Your Score |
|---|---|---|---|---|---|
| **1. Data Sensitivity** | Public or fictional sandbox data only | Internal process notes with zero client info | Client names, vendor pricing, schedules (even if masked) | Regulated PII, health, HR, finance, or strict NDA data | `[ ]` |
| **2. Decision Reversibility** | Pure local brainstorm; easily discarded | Internal action list reviewed before posting | Executive forecast or client status report | Contractual, hiring, financial, or production cutover call | `[ ]` |
| **3. External Autonomy** | Read-only local files (`00` to `05`), zero connectors | Web lookup / research MCP (read-only public papers) | Internal read-only tracker connector | External email send or write access to live systems (Blocked here) | `[ ]` |
| **4. Blast Radius if Wrong** | Minor rework (< 30 mins) | Misaligned internal sprint task | Client trust hit or missed steering decision | Legal breach, NDA violation, or safety/financial harm | `[ ]` |
| **Total Score (4 to 16)** | | | | | **`[  ]`** |

---

## Step 2: Match Score to Mandatory Governance Level

| Total Score | Impact Level | Mandatory Controls Required Inside This Kit |
|---|---|---|
| **4 to 6** | **Level I (Low Impact)** | Confirm approved workplace tool + basic human read-through before use. |
| **7 to 9** | **Level II (Moderate Impact)** | Level I controls + `project-context.md` + `project-ai-system-card.md` + `04-drafts-for-human-review/` staging + explicit `YES` on file moves. |
| **10 to 12** | **Level III (High Impact)** | Level II controls + mandatory local placeholder masking (`[CLIENT_01]`) + two-step cognitive forcing check (`START-HERE.md` Step 5) + peer review by a second lead before sponsor release + quarterly audit of `ai-change-log.md`. |
| **13 to 16** | **Level IV (Very High / Prohibited for Self-Serve)** | **Stop.** Do not run in a standard project workspace. Escalate to InfoSec, Legal, and Executive Governance Board for formal ISO 42001 / EU AI Act conformity assessment, or remove external connectors and mask data to bring risk down to Level II/III. |

---

## Step 3: Record Your Triage Result
- **Project / Workflow Name:** `______________________`
- **Assessed Date & Reviewer:** `______________________`
- **Assigned Impact Level (I to IV):** `______________________`
- **Decommissioning / Pause Trigger (when to shut off this workflow):** `______________________`
