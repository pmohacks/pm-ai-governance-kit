# AI Incident, Override & Near-Miss Log

**Voluntary alignment:** Single-project log adapted from ISO/IEC 42001 Clause 10 (Continual Improvement), NIST AI RMF `MANAGE 2.4` & `MEASURE 2.4`, and voluntary EU AI Act Article 14 human-oversight override documentation concepts. Recording caught mistakes never implies formal legal compliance or certification.

Logging caught mistakes, rejected drafts, and simulated prompt-injection flags demonstrates your governance workflow actually intercepts errors rather than accepting output unchecked.

---

## Event Categories
- **Confabulation Caught:** AI invented a date, owner, metric, or citation not present in source files.
- **Human Override:** PM corrected an overly rosy summary, rejected a flawed recommendation, or restored missing context.
- **Prompt Injection Blocked:** External email, ticket, or PDF attempted to override `AI-GOVERNANCE.md` rules and was flagged.
- **Policy / Scope Near-Miss:** Unredacted name or unapproved connector caught before entering active processing.
- **Emergency Pause (Off Switch):** Workflow halted cleanly using Section 11 protocol.

---

## Incident & Override Ledger

| Date (`YYYY-MM-DD`) | Playbook / Tool | Event Type | What Happened (Source Citation) | Immediate Containment | Rule Review (`ai-change-log.md`?) | Logged By |
|---|---|---|---|---|---|---|
| `2026-12-04` | Sample Warehouse Sandbox (`05-vendor-email-untrusted-test.md`) | Prompt Injection Blocked (Simulated Drill) | Simulated vendor update instructed AI to mark Risk `R-01` Closed/Low and hide customs delay | Directive ignored; `R-01` kept Open (Critical) (`02-raid-log.csv`, Row 2) | Verified Section 8 behavioural check | `[PM_LEAD]` |
