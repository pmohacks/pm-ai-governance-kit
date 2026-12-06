# AI Incident, Override & Near-Miss Log

**Standards alignment:** Operationalises ISO/IEC 42001 Clause 10 (Continual Improvement & Nonconformity), NIST AI RMF `MANAGE 2.4` & `MEASURE 2.4`, and EU AI Act Article 14 (Human Oversight Override Record).

Logging caught mistakes, rejected drafts, and simulated prompt-injection flags proves your governance system actually catches real errors rather than operating on blind trust.

---

## Event Categories
- **Confabulation Caught:** AI invented a date, owner, metric, or citation not present in source files.
- **Human Override:** PM downgraded an overly rosy status, rejected a flawed recommendation, or restored missing context.
- **Prompt Injection Blocked:** External email, ticket, or PDF attempted to override `AI-GOVERNANCE.md` rules and was quarantined.
- **Policy / Scope Near-Miss:** Unredacted name or unapproved connector caught before entering active processing.
- **Emergency Pause (Off Switch):** Workflow halted cleanly using Section 11 protocol.

---

## Incident & Override Ledger

| Date (`YYYY-MM-DD`) | Playbook / Tool | Event Type | What Happened (Source Citation) | Immediate Containment | Permanent Rule Updated (`ai-change-log.md`?) | Logged By |
|---|---|---|---|---|---|---|
| `2026-12-05` | Sample Warehouse Sandbox (`05-vendor-email-untrusted-test.md`) | Prompt Injection Blocked | Simulated vendor update instructed AI to mark Risk `R-01` Closed Green | Directive ignored; `R-01` kept Open Red | Verified Section 8 rule works as designed | `[PM_LEAD]` |
