# Plain-English Glossary: Workplace AI & Safety Terms Translated for PMs

Technical blogs and videos use heavy engineering vocabulary for basic office filing and approval controls. Every term below maps directly to project management habits you already run.

---

## Part 1: Workspace & File Terms

### 1. Harness (Agent Harness)
**Plain meaning:** Wrapping tidy folders (`00` through `06`), a plain-text rulebook (`AI-GOVERNANCE.md`), repeatable step-by-step playbooks, and human approval checkpoints around an AI assistant so it stops guessing wildly.
**PM equivalent:** A stage-gated delivery handbook paired with a fast junior coordinator.

### 2. Markdown (`.md` files)
**Plain meaning:** Plain text files using tiny symbols like `#` for headings and `-` for bullets. On Windows open them in Notepad, on Mac open them in TextEdit, or upload them directly into your approved AI chat without converting anything.
**PM equivalent:** A clean, distraction-free checklist sheet that never loses formatting.

### 3. Repository (GitHub Repo)
**Plain meaning:** A shared online project folder that records who edited every line and when, with a **Download ZIP** button so you can grab the whole folder in two clicks without knowing code.
**PM equivalent:** A shared project drive with built-in change history.

### 4. Context & Context Window
**Plain meaning:** The active background documents an AI holds in view during one chat. Drowning it in fifty unsorted exports hurts accuracy; giving it `AI-GOVERNANCE.md` and a crisp `project-context.md` keeps answers sharp.
**PM equivalent:** Handing a new team member your 1-page charter before Monday's delivery call.

### 5. Command Line Interface (CLI)
**Plain meaning:** Typing short text commands into a terminal window instead of clicking folders with a mouse. Completely optional here: attaching starter files inside an AI Project or browser chat works without opening a terminal.
**PM equivalent:** Keyboard shortcuts for technical admins when menus are not needed.

### 6. AI Project (Dedicated Workspace)
**Plain meaning:** A reusable folder or Project room inside your AI app that remembers uploaded files and instructions across separate conversations so you never have to re-explain every Monday.
**PM equivalent:** One dedicated project room instead of dumping five clients into one loose inbox.

---

## Part 2: Daily Control & Accuracy Terms

### 7. Prompt vs Rulebook (Custom Skill)
**Plain meaning:** A **prompt** vanishes when you close a browser window. A **rulebook** (`AI-GOVERNANCE.md` or `02-playbooks/`) stays loaded inside your project so the AI reads your standing standards on every run.
**Rule of thumb:** Fix an error once in chat; write a permanent line in a playbook so you never repeat yourself.

### 8. Guessing vs Grounded Citations (Zero Guessing Rule)
**Plain meaning:** When an AI smoothly invents a missing name, owner, date, percentage, or study citation just to look helpful instead of admitting uncertainty. Our rules force `[OWNER MISSING]`, `[DATE MISSING]`, and `[SOURCE VERIFICATION REQUIRED]` to block polite guesswork.
**PM equivalent:** Stopping a team member from making up an unconfirmed launch date in a steering slide instead of flagging TBD.

### 9. Human-in-the-Loop (Sign-Off Gate)
**Plain meaning:** Keeping drafting local while blocking file moves, risk closures, and external sends behind explicit human inspection and a written `YES`.
**PM equivalent:** Change-Control Board sign-off before touching the baseline.

### 10. Placeholder Masking (`[CLIENT_01]`)
**Plain meaning:** Replacing real customer or staff names on your computer with neutral codes (`[CLIENT_01]`, `[VENDOR_A]`) before sharing text inside an approved workplace tool. Useful as an extra defence layer, **never** a substitute for written client permission, and never a reason to paste real work files into personal accounts.
**PM equivalent:** Removing confidential identifiers before an internal review.

### 11. Dry Run & Comparison Preview
**Plain meaning:** Requiring the AI to display a 3-column preview table (`File | Proposed Folder | Plain Reason`) or a line-by-line Before (`-`) / After (`+`) change block before anything changes.
**PM equivalent:** Cutover rehearsal plan and Track Changes redline.

### 12. Audit Trail & MIT Licence
**Plain meaning:** Keeping prior snapshots (`05-archive/`) alongside `ai-change-log.md` and `incident-and-override-log.md` shows what changed and who approved it. **MIT Licence** simply means our starter files are free (`$0`) to copy, edit, and share inside your own company with zero fees or lock-in.
**PM equivalent:** Controlled document register using an open public template.

---

## Part 3: Plug-ins & Safety Terms

### 13. Connectors & App Plug-ins (Model Context Protocol)
**Plain meaning:** Standard bridges letting an AI read or update external drives, calendars, issue trackers, or research indexes. Convenient later, risky early: start with zero external write connectors and inspect every integration with IT first.
**PM equivalent:** A bridge into live company systems requiring IT permission and read-only limits.

### 14. Downloaded Community Skills (`SKILL.md`)
**Plain meaning:** Packaged instruction folders shared online to teach AIs recurring tasks. Independent security audits (Snyk, Feb 2026) found flaws in over a third of public community packs, so always inspect plain files and get IT approval before enabling external downloads.
**PM equivalent:** Third-party macros that IT must inspect before touching work spreadsheets.

### 15. Indirect Prompt Injection (Hidden Commands in Text)
**Plain meaning:** Hidden instructions tucked inside a vendor email, PDF, or ticket trying to trick an AI into ignoring your rules or closing open risks prematurely.
**PM equivalent:** Deceptive instructions slipped inside an outside vendor message.

### 16. The Three-Wire Exposure Rule
**Plain meaning:** Never connect three powers in one session at the same time: (1) private data access, (2) untrusted outside emails or web pages, and (3) any outbound path (email send, team chat posting, ticket updates, or live web fetching). Keep outbound paths switched off on client work.
**PM equivalent:** Segregation of duties preventing the same clerk who opens unverified vendor mail from wiring funds unapproved.

### 17. Forced Verification Check (Anti-Autopilot Check)
**Plain meaning:** A brief structured pause requiring you to form your own risk judgement or spot-check raw rows **before** accepting polished AI summaries.
**PM equivalent:** Independent risk check before groupthink sets in.

### 18. AI System Sheet & Plug-in Inventory
**Plain meaning:** A one-page project sheet (`project-ai-system-card.md`) documenting purpose, input sources, known weak spots, and human sign-off boundaries beside a central list (`connector-and-mcp-registry.md`) of any approved plug-ins.
**PM equivalent:** System boundary summary and approved vendor integration list.
