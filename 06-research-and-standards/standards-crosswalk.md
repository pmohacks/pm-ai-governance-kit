# Global AI Governance Standards Crosswalk (7 Frameworks Mapped to Kit Controls)

Every folder, checklist, and playbook in `pm-ai-governance-kit` translates authoritative international standards into day-to-day project management habits.

---

## 1. PMI *The Standard for Artificial Intelligence in Portfolio, Program, and Project Management* (June 2026, ANSI-Approved)
- **Strategic Value & Optimisation:** `01-governance/project-context.md` ties AI assistance to concrete project deliverables before work starts.
- **Risk & Uncertainty:** `01-governance/ai-impact-assessment.md` + `02-playbooks/03-weekly-status-and-raid-check.md` enforce objective RAG escalation and diff tracking.
- **Governance & Compliance:** `AI-GOVERNANCE.md` + `01-governance/decision-rights-raci.md` set clear human accountability across `D / V / A / X` boundaries.
- **People, Culture & Literacy:** `START-HERE.md` + `GLOSSARY-PLAIN-ENGLISH.md` support non-technical PMs with plain language and psychological safety.
- **Ethics, Transparency & Auditability:** `01-governance/ai-change-log.md` + `01-governance/incident-and-override-log.md` record every approved rule change and override.
- **Stakeholder Engagement:** `04-drafts-for-human-review/` + `02-playbooks/04-scope-change-impact-memo.md` keep sponsors informed on real trade-offs without hidden automation.
- **Data Quality:** `01-governance/project-ai-system-card.md` + `AI-GOVERNANCE.md` Sec. 4 (`[OWNER MISSING]`, `[DATE MISSING]`, exact row citations) track source freshness and accuracy.

---

## 2. NIST AI RMF 1.0 (Jan 2023) & Generative AI Profile NIST AI 600-1 (Jul 2024)
- **GOVERN (Culture, Policy, Inventory `GOVERN 1.6`):** `AI-GOVERNANCE.md`, `01-governance/policy-check-before-you-start.md`, and `01-governance/connector-and-mcp-registry.md` establish organisational policy gates and an active AI tool/skill inventory.
- **MAP (Context, Intended Use, Risks):** `01-governance/project-ai-system-card.md` and `01-governance/ai-impact-assessment.md` document intended scope, capability boundaries, and Tier 1-4 data risks.
- **MEASURE (Confabulation, Information Integrity, Monitoring `MEASURE 2.4`):** `02-playbooks/03-weekly-status-and-raid-check.md`, `02-playbooks/07-verified-research-and-citations.md`, and `01-governance/incident-and-override-log.md` catch fabricated facts and verify outputs against CSV/primary sources.
- **MANAGE (Incident Response & Disengagement `MANAGE 2.4`):** `AI-GOVERNANCE.md` Sec. 11 ("Off Switch" pause and rollback to `05-archive/`) plus `02-playbooks/06-vet-a-connector-mcp-or-skill.md` contain blast radius.

---

## 3. ISO/IEC 42001:2023 (AI Management System) & ISO/IEC 23894:2023 (AI Risk)
- **Clause 5 (Leadership & Policy):** `AI-GOVERNANCE.md` establishes written operating rules and accountability ownership (`decision-rights-raci.md`).
- **Clause 6.1.4 (AI System Impact Assessment):** `01-governance/ai-impact-assessment.md` scores data sensitivity, reversibility, autonomy, and blast radius before rollout.
- **Clause 8 (Operational Planning, Data Provenance & Third-Party Oversight):** `01-governance/project-ai-system-card.md`, `01-governance/connector-and-mcp-registry.md`, and `02-playbooks/06-vet-a-connector-mcp-or-skill.md`.
- **Clause 9 & 10 (Performance Review, Nonconformity & Continual Improvement):** `01-governance/ai-change-log.md`, `01-governance/incident-and-override-log.md`, and `02-playbooks/05-build-a-new-rulebook.md`.

---

## 4. EU AI Act (Regulation 2024/1689, Articles 4 & 14 + July 2026 Digital Omnibus)
- **Article 4 (Ongoing Staff AI Literacy Measures):** `policy-check-before-you-start.md` Check #7, `GLOSSARY-PLAIN-ENGLISH.md`, and `START-HERE.md` build practical role-based AI literacy and risk awareness into daily workflows.
- **Article 14 (Meaningful Human Oversight, Anti-Automation-Bias & Stop Authority):** `AI-GOVERNANCE.md` Sec. 10 & 11 plus `04-drafts-for-human-review/README.md` require operators to anticipate automation bias, verify primary citations independently, exercise human override, and pause workflows at any time.

---

## 5. Singapore IMDA *Model AI Governance Framework for Agentic AI* (Jan / May 2026)
- **Dimension 1 (Assess & Bound Risks Upfront):** Four-level impact triage (`ai-impact-assessment.md`), four-tier data classification (`AI-GOVERNANCE.md` Sec. 2), and read-only scope boundaries.
- **Dimension 2 (Make Humans Meaningfully Accountable):** `decision-rights-raci.md` keeps external sends (`X`) blocked from agents and reserves `A` sign-off strictly for named humans.
- **Dimension 3 (Implement Technical Controls Across Lifecycle):** Dry-run previews (`START-HERE.md` Step 5), Before/After diffs (`Playbook 05`), untrusted content isolation (`AI-GOVERNANCE.md` Sec. 8), and connector allowlisting (`connector-and-mcp-registry.md`).
- **Dimension 4 (Enable End-User Responsibility):** Plain-English onboarding (`START-HERE.md`) and explicit disclosure of tool limits (`project-ai-system-card.md`).

---

## 6. Canada *Directive on Automated Decision-Making* (AIA Levels I-IV) & OECD AI Principles
- **Proportional Algorithmic Impact Assessment (AIA):** `01-governance/ai-impact-assessment.md` scales controls across Levels I to IV, adding independent peer review for Level III and blocking unreviewed Level IV autonomy.
- **Contingency & Decommissioning Plans:** `05-archive/`, `AI-GOVERNANCE.md` Sec. 11, and `project-ai-system-card.md` Sec. 4 require explicit fallback steps and clean connector revocation at closeout.
- **OECD Values (Transparency, Robustness, Security & Accountability):** Embedded across every staging folder, audit table, and source citation rule.

---

## 7. OWASP 2026 Agentic Trifecta + MITRE ATLAS
- **OWASP Top 10 for Agentic Applications (2026, `ASI01-ASI10`):** Addressed through untrusted data isolation (`ASI01` Goal Hijack), read-only least-privilege scoping (`ASI02` Tool Misuse / `ASI03` Privilege Abuse), plain-text file inspection (`ASI04` Supply Chain / `ASI05` Unexpected Code Execution), immutable context & archive snapshots (`ASI06` Memory Poisoning), blast-radius staging (`ASI08` Cascading Failures), cognitive forcing against over-trust (`ASI09` Human-Agent Trust Exploitation), and off-switch containment (`ASI10` Rogue Agents).
- **OWASP MCP Top 10 (`MCP01-MCP10`) & OWASP Agentic Skills Top 10 (`AST01-AST10`):** Operationalised directly inside `01-governance/connector-and-mcp-registry.md` and `02-playbooks/06-vet-a-connector-mcp-or-skill.md` (zero hardcoded tokens `MCP01`, no scope creep `MCP02`, shadow server prohibition `MCP09`, line-by-line skill auditing `AST01-AST10`, and breaking the Lethal Trifecta).
- **MITRE ATLAS Alignment:** Maps untrusted vendor email testing (`05-vendor-email-untrusted-test.md`) and data exfiltration boundary tests directly against adversarial machine-learning and agentic tactics.
