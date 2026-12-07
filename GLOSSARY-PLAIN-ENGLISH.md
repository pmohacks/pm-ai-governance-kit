# Plain-English Glossary: Workplace AI & Governance Terms Translated for PMs

Technical blogs and videos throw around heavy engineering vocabulary for basic office filing and approval controls. Every term below maps directly to project management habits you already run.

---

## Part 1: Workspace & File Terms

### 1. Harness (Agent Harness)
**Plain meaning:** Wrapping tidy folders (`00` through `06`), a plain-text rulebook (`AI-GOVERNANCE.md`), repeatable step-by-step playbooks, and human approval checkpoints around an AI assistant so it stops guessing wildly.
**PM equivalent:** A stage-gated PMO handbook paired with a fast junior coordinator.

### 2. Markdown (`.md` files)
**Plain meaning:** Plain text files using tiny symbols like `#` for headings and `-` for bullets. On Windows open them in Notepad, on Mac open them in TextEdit, or upload them directly into your approved AI chat without converting anything.
**PM equivalent:** A clean, distraction-free SOP sheet that never loses formatting.

### 3. Repository (GitHub Repo)
**Plain meaning:** A shared online project folder that records who edited every line and when, with a green **Code -> Download ZIP** button so you can download the whole folder in two clicks without knowing code.
**PM equivalent:** A shared project drive with built-in change history.

### 4. Context & Context Window
**Plain meaning:** The active background documents an AI holds in view during one chat. Drowning it in fifty unsorted exports hurts accuracy; giving it `AI-GOVERNANCE.md` and a crisp `project-context.md` keeps answers sharp.
**PM equivalent:** Handing a new team member your 1-page charter before Monday's delivery call.

### 5. CLI (Command Line Interface)
**Plain meaning:** Typing short text commands into a terminal window instead of clicking folders with a mouse. Optional for project managers: attaching starter files in browser chat or pointing a desktop app at your unzipped folder works without opening a terminal.
**PM equivalent:** Keyboard shortcuts for technical admins when menus aren't needed.

### 6. Agent
**Plain meaning:** An AI setup configured to read multi-step instructions (`START-HERE.md` and `02-playbooks/`), produce structured drafts, and pause at approval stops rather than only answering isolated one-off questions.
**PM equivalent:** A junior coordinator running your checklist in order.

---

## Part 2: Daily Control & Accuracy Terms

### 7. Prompt vs Rulebook (Custom Skill)
**Plain meaning:** A **prompt** vanishes when you close a browser window. A **rulebook** (`AI-GOVERNANCE.md` or `02-playbooks/`) stays inside your folder so the AI reads your standing standards on every run.
**Rule of thumb:** Fix an error once in chat; write a permanent line in a playbook so you never repeat yourself.

### 8. Confabulation (Hallucination)
**Plain meaning:** When an AI smoothly invents a missing name, owner, date, percentage, or study citation just to look helpful instead of admitting it does not know. Our Charter forces `[OWNER MISSING]`, `[DATE MISSING]`, and `[SOURCE VERIFICATION REQUIRED]` to block polite guesswork.
**PM equivalent:** A team member making up an unconfirmed launch date in a steering slide rather than flagging TBD.

### 9. Human-in-the-Loop (Sign-Off Gate)
**Plain meaning:** Keeping drafting local while blocking file moves, risk closures, and external sends behind explicit human inspection and a written `YES`.
**PM equivalent:** Change-Control Board sign-off before touching the baseline.

### 10. Redaction & Pseudonymisation (`[CLIENT_01]`)
**Plain meaning:** Replacing real customer or staff names on your computer with neutral codes (`[CLIENT_01]`, `[VENDOR_A]`) before sharing text. Useful for limiting exposure, **never** a legal substitute for written client NDA sign-off.
**PM equivalent:** Removing company logos before an internal lessons-learned session.

### 11. Dry Run & Diff
**Plain meaning:** Requiring the AI to display a 3-column preview table (`File | Proposed Folder | Plain Reason`) or a line-by-line Before (`-`) / After (`+`) change block before anything changes.
**PM equivalent:** Cutover rehearsal plan and Track Changes redline.

### 12. Audit Trail & MIT Licence
**Plain meaning:** Keeping prior snapshots (`05-archive/`) alongside `ai-change-log.md` and `incident-and-override-log.md` demonstrates what changed and who approved it. **MIT Licence** simply means our starter files are free (`$0`) to copy, edit, and share inside your own company with zero fees or lock-in.
**PM equivalent:** Controlled document register using an open public-domain company template.

---

## Part 3: Connectors & Risk Terms

### 13. Connectors & MCP (Model Context Protocol)
**Plain meaning:** Standardised plugs letting an AI read or update external drives, calendars, issue trackers, or research indexes. Convenient later, high-risk early: start with zero external write connectors and inspect every integration with IT first.
**PM equivalent:** An API bridge into live company systems requiring IT permission and read-only limits.

### 14. Custom Skills (`SKILL.md`)
**Plain meaning:** Packaged instruction folders shared online to teach AIs recurring tasks. Independent security audits (Snyk ToxicSkills, 2026) found flaws in over a third of public community skills, so always open plain files and get IT approval before enabling external packs.
**PM equivalent:** Macros downloaded from the internet that IT must inspect before touching work spreadsheets.

### 15. Indirect Prompt Injection
**Plain meaning:** Hidden command text tucked inside a vendor email, PDF, or ticket trying to trick an AI into ignoring your rules, closing open risks prematurely, or leaking files.
**PM equivalent:** Malicious social-engineering instructions slipped inside an outside vendor invoice.

### 16. The Lethal Trifecta
**Plain meaning:** Combining three dangerous powers in one session: (1) private data access, (2) untrusted outside messages/web pages, and (3) any outbound escape channel (email send, team chat posting, ticket updates, or live web/URL fetching). Keep at least one leg turned off.
**PM equivalent:** Segregation of duties preventing the same clerk who opens unverified vendor mail from wiring funds unapproved.

### 17. Cognitive Forcing Function (Anti-Autopilot Check)
**Plain meaning:** A brief structured pause requiring you to form your own risk judgement or spot-check raw rows **before** accepting polished AI summaries.
**PM equivalent:** Independent risk estimation before team groupthink sets in.

### 18. AI System Card & Inventory
**Plain meaning:** A one-page project sheet (`project-ai-system-card.md`) documenting purpose, input sources, known weak spots, and human sign-off boundaries beside a central list (`connector-and-mcp-registry.md`) of any approved plugins.
**PM equivalent:** System boundary spec sheet and vendor integration register.
