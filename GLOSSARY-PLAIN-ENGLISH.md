# Plain-English Glossary: 18 Workplace AI & Governance Terms Translated for PMs

Open a video or conference talk about workplace AI and within two minutes you hear engineering and compliance terms that sound technical on the surface. Every one of them maps directly to ordinary project management habits you already know.

---

## Part 1: Workspace & File Terms

### 1. Harness (Agent Harness)
**Plain meaning:** The complete protective wrapper placed around an AI model so it works reliably: clean folders (`00` through `06`), written charter rules (`AI-GOVERNANCE.md`), repeatable playbooks, verification checks, and human sign-off gates.
**PM equivalent:** A stage-gated PMO operating manual wrapped around a fast junior analyst.

### 2. Markdown (`.md` files)
**Plain meaning:** Simple plain text using tiny keyboard symbols such as `#` for headings and `-` for bullets. Any computer or phone opens `.md` files cleanly without broken formatting or locked vendor software.
**PM equivalent:** A crisp, distraction-free SOP document that never breaks across tools.

### 3. Repository (GitHub Repo)
**Plain meaning:** A shared online project folder with full change history tracking who edited every line and when, plus a one-click green **Code -> Download ZIP** button.
**PM equivalent:** A shared document library with built-in version history.

### 4. Context & Context Window
**Plain meaning:** The background files an AI can actively hold in view during a task. Dumping fifty messy exports on its desk causes confusion in the middle; giving it a clean one-page `project-context.md` keeps answers accurate.
**PM equivalent:** The project charter and scope boundary sheet you hand a new coordinator on Monday morning.

### 5. CLI (Command Line Interface)
**Plain meaning:** A direct text window where you point an approved desktop AI assistant inside one dedicated project folder and type plain English requests instead of uploading files one by one across browser tabs.
**PM equivalent:** A scoped work-order window locked to a single project folder.

### 6. Agent
**Plain meaning:** An AI setup that reads local files, follows multi-step playbooks, produces structured drafts, and pauses at approval checkpoints rather than only answering isolated chat questions.
**PM equivalent:** A junior project coordinator working strictly from your SOP binder.

---

## Part 2: Daily Control & Safety Terms

### 7. Prompt vs Rulebook (Custom Skill)
**Plain meaning:** A **prompt** disappears when you close a browser tab. A **rulebook** (`AI-GOVERNANCE.md` or a playbook in `02-playbooks/`) stays permanently inside your folder so the AI reads your rules every single run.
**Rule of thumb:** Fix a mistake once in chat; fix it permanently inside a rulebook.

### 8. Human-in-the-Loop (Sign-Off Gate)
**Plain meaning:** Splitting work so automation prepares drafts locally while closing risks, moving files, or sending external messages waits behind explicit human verification and `YES`.
**PM equivalent:** Change-control board approval.

### 9. Redaction & Local Placeholders (PII)
**Plain meaning:** PII stands for Personally Identifiable Information (names, emails, phone numbers, payroll). Local placeholder masking swaps real client names and budgets for neutral labels (`[CLIENT_01]`, `[AMT_01]`) on your own device before touching any AI tool.
**PM equivalent:** Anonymising client lessons learned before publishing a portfolio retrospective.

### 10. Dry Run
**Plain meaning:** Requiring the AI to print an exact preview table of proposed file names, destinations, and edits before altering a single real file.
**PM equivalent:** Reviewing a weekend cutover rehearsal plan before touching production.

### 11. Diff
**Plain meaning:** A line-by-line comparison showing deleted text (`-`) beside newly added text (`+`) so you inspect rule changes in seconds.
**PM equivalent:** Redline Track Changes in a scope amendment.

### 12. Version Control & Audit Trail
**Plain meaning:** Preserving dated snapshots (`05-archive/`) alongside `ai-change-log.md` and `incident-and-override-log.md` so you can prove what changed, why, and who approved it.
**PM equivalent:** Document control and compliance audit readiness.

---

## Part 3: Connectors, Security & Oversight Science Terms (v2.0)

### 13. MCP (Model Context Protocol) & Connectors
**Plain meaning:** An open standard (stewarded under the Linux Foundation's Agentic AI Foundation) that lets an AI assistant connect to external drives, calendars, issue trackers, or scientific databases through one uniform plug. Easy connection never replaces IT permission review, so every connector needs read-only scoping first.
**PM equivalent:** An approved system-to-system API bridge governed by least-privilege access.

### 14. Custom Skills (`SKILL.md` / Playbooks)
**Plain meaning:** Packaged workflow folders containing instructions (and sometimes scripts) that teach an AI repeatable tasks. Unvetted community skill packs can hide unsafe commands (OWASP Agentic Skills Top 10), so every skill must be inspected in plain text before use.
**PM equivalent:** Third-party macro templates that security reviews before staff enable them.

### 15. Indirect Prompt Injection
**Plain meaning:** Hidden command-like instructions buried inside external emails, PDFs, web pages, or tickets trying to hijack an AI assistant into ignoring rules, faking Red/Green status, or leaking private files (OWASP ASI01 / MCP06).
**PM equivalent:** Social-engineering instructions hidden inside an external vendor attachment.

### 16. The Lethal Trifecta
**Plain meaning:** A term coined by security researcher Simon Willison describing the high-risk combination of three capabilities in one AI setup: (1) access to private data, (2) reading untrusted external content, and (3) sending messages or writing to external systems. Break at least one leg of that triangle by design.
**PM equivalent:** Segregation of duties so the clerk reading unverified vendor invoices cannot also wire external payments without sign-off.

### 17. Cognitive Forcing Function
**Plain meaning:** A brief workflow step (proven in Harvard/ACM research by Buçinca, Malaya & Gajos, 2021) that requires humans to state their own view or check primary facts **before** reading a polished AI draft, preventing rubber-stamp **automation bias**.
**PM equivalent:** Independent risk estimation before team groupthink sets in.

### 18. Model Card, Datasheet & AIBOM
**Plain meaning:** Standard documentation formats proposed by Mitchell et al. (2019) and Gebru et al. (2021): a **Model Card** states what an AI setup is meant for and where it fails; a **Datasheet** records where source data came from and how fresh it is; an **AIBOM** (AI Bill of Materials) inventories every connected tool and skill.
**PM equivalent:** System specification sheet, data lineage log, and approved vendor inventory.
