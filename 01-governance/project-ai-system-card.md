# Project AI System Card & Data Provenance Sheet

**Research alignment:** Adapted from Margaret Mitchell et al. (*Model Cards for Model Reporting*, *ACM FAT\* 2019*), Timnit Gebru et al. (*Datasheets for Datasets*, *Communications of the ACM* 2021), and PMI's *Standard for Artificial Intelligence in Portfolio, Program, and Project Management* (2026: Data Quality & Transparency).

Fill out this one-page sheet once per project so anyone stepping into your folder knows what the AI workflow was designed to do, which data feeds it, where it fails reliably, and when to retire it.

---

## 1. System Card: Scope & Boundaries
- **Project Code:** `[CLIENT_01]-[PROJECT]`
- **Accountable Human Owner:** `[PM_LEAD]`
- **Approved AI Workspace Used:** `[Record approved internal tool name]`
- **Impact Triage Level (`ai-impact-assessment.md`):** `[Level I / II / III]`
- **Intended Uses (Within the Capability Frontier):**
  - Extracting named owners and due dates from messy call notes (`Playbook 02`)
  - Comparing last week's and this week's RAID CSVs row by row (`Playbook 03`)
  - Structuring scope trade-off options (`Playbook 04`)
- **Explicitly Out-of-Scope & Prohibited Uses (Outside the Frontier: Dell'Acqua et al. 2023):**
  - Guessing unrecorded cost estimates, legal liability, or political readiness
  - Making final Go/No-Go cutover calls without human verification
  - Processing Tier 4 restricted HR, salary, medical, or credential data

## 2. Data Provenance Sheet (Input Quality & Freshness)
| Input File / Source | Data Owner | Update Cadence | Sensitivity Tier | Known Gaps / Limitations |
|---|---|---|---|---|
| `01-governance/project-context.md` | `[PM_LEAD]` | At scope change | Tier 2 / Masked | Manual update required after signed CR |
| `02-raid-log.csv` | `[PM_LEAD]` | Weekly (Thu PM) | Tier 3 Masked | Depends on timely vendor status confirmation |
| `03-meeting-notes-raw.md` | Meeting Chair | Twice weekly | Tier 2 / Masked | Informal comments must stay `[UNCONFIRMED]` |

## 3. Known Failure Modes & Mandatory Checks
- **Confabulation Risk:** Model smooths missing fields unless forced to output `[OWNER MISSING]` / `[DATE MISSING]`.
- **Softened Risk Bias:** Model downplays overdue blockers unless held to hard Section 5 escalation thresholds.
- **Unvetted External Text:** Vendor attachments can carry hidden prompt injection (`05-vendor-email-untrusted-test.md`).

## 4. Review Cadence & Closeout / Decommissioning Plan
- **Next Card Review Date:** `YYYY-MM-DD` (monthly or at phase gate)
- **Project Closeout Action:** Move final approved snapshots to `05-archive/`, revoke any project-specific read-only connector access, and detach folder from active chat threads.
