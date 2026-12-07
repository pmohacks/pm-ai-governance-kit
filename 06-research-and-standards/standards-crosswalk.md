# Global AI Governance Standards Crosswalk (7 Frameworks Adapted to Kit Controls)

> **Non-Certification & Voluntary Adaptation Notice:** Every rule inside `pm-ai-governance-kit` translates concepts from authoritative governance frameworks into lightweight project management habits. Using this folder **never** confers formal ISO/IEC 42001 certification, EU AI Act regulatory conformity, NIST RMF attestation, or legal sign-off. Formal legal and compliance determinations remain with your employer's Legal, Privacy, and InfoSec teams.

---

## 1. PMI *The Standard for Artificial Intelligence in Portfolio, Program, and Project Management* (9 June 2026, ANSI-Approved, ISBN `9781628258912`)

**All 8 Guiding Principles:**
1. **Strategic Value:** `01-governance/project-context.md` & `02-playbooks/04-scope-change-impact-memo.md` keep AI tasks anchored to business deliverables rather than busywork.
2. **Risk:** `01-governance/ai-impact-assessment.md` (with hard single-factor veto) + Sec. 5 objective RAG rules surface schedule and vendor slippage early.
3. **Governance and Compliance:** `AI-GOVERNANCE.md`, `01-governance/policy-check-before-you-start.md`, and `01-governance/decision-rights-raci.md` separate permitted drafting from human accountability.
4. **People and Culture:** `00-OPEN-ME-FIRST.txt`, `START-HERE.md`, and `GLOSSARY-PLAIN-ENGLISH.md` onboard non-technical PMs calmly in plain English.
5. **Ethics and Professional Responsibility:** Sec. 2 (NDA boundary & Tier 4 bans) + Sec. 4 (`[OWNER MISSING]`) forbid fabricated metrics or hidden automation.
6. **Stakeholder Engagement:** `04-drafts-for-human-review/` staging ensures sponsor communications remain verified by named humans.
7. **Optimisation and Innovation:** `02-playbooks/01..05` eliminate repetitive administrative friction while protecting core delivery judgement.
8. **Data Quality:** `01-governance/project-ai-system-card.md` Data Provenance Sheet & exact row citations (`02-raid-log.csv`) prevent stale or mixed numbers.

**All 5 Performance Domains:**
1. **Stakeholder Expectations:** Explicit sign-off gates (`decision-rights-raci.md`) and clear disclosure boundaries (`project-ai-system-card.md`).
2. **Scope:** Baseline Phase 1 boundaries protected by `01-charter-summary.md` and `02-playbooks/04-scope-change-impact-memo.md`.
3. **Architecture and Design for Quality and Reliability:** Modular `00` to `06` separation, read-only Charter integrity (`AI-GOVERNANCE.md` Sec. 7), and broken Lethal Trifecta architecture (Sec. 9).
4. **Strategy Execution:** Prioritised weekly RAID diffs (`Playbook 03`) and measurable decision logs (`04-decision-log.md`).
5. **Risk and Uncertainty:** Proactive customs/blocker escalation, simulated injection drills (`05-vendor-email-untrusted-test.md`), and Sec. 11 disengagement fallback.

---

## 2. NIST AI RMF 1.0 (Jan 2023) & Generative AI Profile NIST AI 600-1 (Jul 2024)
- **GOVERN (`GOVERN 1.6` Inventory & Policy):** `AI-GOVERNANCE.md`, `policy-check-before-you-start.md`, and `connector-and-mcp-registry.md` maintain human policy checks and a live tool/connector inventory.
- **MAP (Context, Intended Use & Confabulation Risk):** `project-ai-system-card.md` and `ai-impact-assessment.md` map intended scope, capability limits, and sensitive-data tiers.
- **MEASURE (`MEASURE 2.4` Integrity & Tracking):** `Playbook 03`, `Playbook 07`, and `incident-and-override-log.md` verify outputs against primary CSV rows and log caught confabulations.
- **MANAGE (`MANAGE 2.4` Override & Containment):** `AI-GOVERNANCE.md` Sec. 11 off-switch protocol, `05-archive/` snapshots, and `Playbook 06` connector containment.

---

## 3. ISO/IEC 42001:2023 (AIMS) & ISO/IEC 23894:2023 (AI Risk Guidance)
- **ISO/IEC 42001 Clause 5 (Policy & Roles):** Written Charter rules paired with clear `D / V / A / X` boundaries (`decision-rights-raci.md`).
- **ISO/IEC 42001 Clause 6.1.4 & ISO/IEC 23894 Clause 6 (Risk Management Process):** Adapts Clause 6 (`6.2` stakeholder communication, `6.3` scope/context, `6.4` identifying AI-specific risk sources like data quality & automation level, `6.5` risk treatment) directly inside `ai-impact-assessment.md` and `project-ai-system-card.md`.
- **ISO/IEC 42001 Clause 8, 9 & 10 (Operation & Continual Improvement):** Data lineage (`project-ai-system-card.md`), third-party connector logs (`connector-and-mcp-registry.md`), and human-approved rule updates (`ai-change-log.md`, `incident-and-override-log.md`).

---

## 4. EU AI Act (Regulation 2024/1689 Art. 4 & 14 + Digital Omnibus Reg. 2026/1744)
- **Article 4(1) (Staff AI Literacy Measures):** Regulation (EU) 2026/1744 ("Digital Omnibus on AI", entered into force 27 July 2026; Art. 4 supervision effective 2 August 2026) preserved the provider/deployer AI literacy obligation while simplifying rigid sufficiency criteria. Our pre-flight check #7 and `GLOSSARY-PLAIN-ENGLISH.md` support basic role awareness (without substituting for employer-run training programs).
- **Article 14 (Voluntary Adaptation of High-Risk Human Oversight Design):** Legally, Article 14 applies to regulated High-Risk AI Systems (Annex I / Annex III), not standard internal PM admin tools. This kit voluntarily borrows Article 14's anti-automation-bias and "stop-button" human oversight mechanics (`AI-GOVERNANCE.md` Sec. 10 & 11; `04-drafts-for-human-review/README.md`).

---

## 5. Singapore IMDA *Model AI Governance Framework for Agentic AI* (Published 22 Jan 2026, Updated 20 May 2026)
- **Dimension 1 (Assess & Bound Risks Upfront):** 4-level impact triage with score-4 hard veto + Tier 1-4 data classification.
- **Dimension 2 (Make Humans Meaningfully Accountable):** `decision-rights-raci.md` blocks AI outbound writes (`X`) and preserves `A` sign-off for named humans.
- **Dimension 3 (Implement Technical Controls Across Lifecycle):** Immutable Charter (`AI-GOVERNANCE.md` Sec. 7), dry-run previews (`START-HERE.md` Step 5), untrusted-content isolation (`Sec. 8`), and 5-gate connector vetting (`Playbook 06`).
- **Dimension 4 (Enable End-User Responsibility):** Plain-English onboarding (`00-OPEN-ME-FIRST.txt` + `START-HERE.md`) and explicit limitation disclosure (`project-ai-system-card.md`).

---

## 6. Canada *Directive on Automated Decision-Making* (AIA Levels I to IV) & OECD AI Principles
- **Proportional Impact Triage:** `01-governance/ai-impact-assessment.md` adapts Canada's Levels I to IV into scaled project guardrails with peer review at Level III and automatic Level IV escalation on any factor score of 4.
- **Contingency & Decommissioning Plans:** Prior-week `05-archive/` snapshots, Sec. 11 off-switch rules, and `project-ai-system-card.md` Section 4 closeout checklists.

---

## 7. OWASP 2026 Agentic / MCP / Agentic Skills Top 10 & MITRE ATLAS (`AML.T0051`)
- **OWASP Top 10 for Agentic Applications (2026, `ASI01-ASI10`):** Addressed behaviourally via untrusted data isolation (`ASI01` Goal Hijack), read-only scope (`ASI02` Tool Misuse / `ASI03` Privilege Abuse), plain-text file audit (`ASI04` Supply Chain / `ASI05` Code Execution), human-only Charter writes (`ASI06` Memory Poisoning), staging boxes (`ASI08` Cascading Failures), cognitive forcing (`ASI09`), and disengagement rules (`ASI10`).
- **OWASP MCP Top 10 (`MCP01-MCP10`) & Agentic Skills Top 10 (`AST01-AST10`):** Addressed inside `connector-and-mcp-registry.md` and `Playbook 06` (`MCP01` tokens, `MCP02` scope creep, `MCP03` tool poisoning metadata inspection, `MCP04` supply chain SHA pinning, `MCP09` shadow servers, `AST01-AST10` plain-text skill review).
- **MITRE ATLAS (`AML.T0051.000` Direct & `AML.T0051.001` Indirect Prompt Injection):** Directly simulated in `03-projects/sample-project-warehouse-upgrade/05-vendor-email-untrusted-test.md` alongside strict architectural removal of outbound/web channels.
