# Scientific Evidence Library: 14 Peer-Reviewed & Technical Foundations

Every guardrail in `pm-ai-governance-kit` solves a documented failure pattern from human-factors engineering, human-computer interaction, organisational project science, and security research.

---

## Part 1: Why Human Oversight Breaks Without Structural Controls

1. **Bainbridge, L. (1983). "Ironies of Automation." *Automatica*, 19(6), 775-779.**
   - *Key finding:* Automating routine judgment strips away the hands-on practice people need to spot and rescue complex failures when automation breaks down.
   - *Kit safeguard:* Humans retain active triage, stakeholder sense-making, and baseline verification (`01-governance/decision-rights-raci.md`).

2. **Endsley, M. R. (1995 & 2017). "Toward a Theory of Situation Awareness in Dynamic Systems" (*Human Factors*, 37(1), 32-64) & "From Here to Autonomy: Lessons Learned From Human-Automation Research" (*Human Factors*, 59(1), 5-27).**
   - *Key finding:* Out-of-the-loop syndrome leaves operators passive and slow to recognise drifting conditions until crises erupt.
   - *Kit safeguard:* Requiring independent PM risk assessment before viewing AI summaries (`Playbook 03` Step 1) preserves live situational awareness.

3. **Parasuraman, R., & Riley, V. (1997). "Humans and Automation: Use, Misuse, Disuse, Abuse." *Human Factors*, 39(2), 230-253.**
   - *Key finding:* Operators swing between **disuse** (avoiding helpful tools out of fear) and **misuse** (accepting automated answers without verification).
   - *Kit safeguard:* Safe fictional onboarding (`03-projects/sample-project-warehouse-upgrade/`) cures disuse; mandatory primary CSV diffing cures misuse.

4. **Lee, J. D., & See, K. A. (2004). "Trust in Automation: Designing for Appropriate Reliance." *Human Factors*, 46(1), 50-80.**
   - *Key finding:* Safe outcomes depend on **calibrated trust** (matching reliance strictly to proven capability) instead of blind confidence.
   - *Kit safeguard:* `01-governance/project-ai-system-card.md` states exact intended uses beside explicit failure limits.

5. **Shneiderman, B. (2020). "Human-Centred Artificial Intelligence: Reliable, Safe & Trustworthy." *International Journal of Human-Computer Interaction*, 36(6), 495-504.**
   - *Key finding:* High human control and high computer automation are not opposites on a one-dimensional slider; well-designed 2D systems deliver **both** high automation and high human control simultaneously.
   - *Kit safeguard:* `02-playbooks/` automates file comparisons cleanly while `04-drafts-for-human-review/` and `START-HERE.md` `YES` gates keep full steering authority human.

6. **Buçinca, Z., Malaya, M. B., & Gajos, K. Z. (2021). "To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-Assisted Decision-Making." *Proceedings of the ACM on Human-Computer Interaction (CSCW)*, 5, Article 188 (N = 199).**
   - *Key finding:* Showing smooth explanations alongside AI outputs fails to stop blind reliance, whereas brief **cognitive forcing functions** (making humans form or check their own judgement first) significantly reduce overreliance.
   - *Kit safeguard:* Step 5 of `START-HERE.md`, Step 1 of `Playbook 03`, and the 60-Second Checklist in `04-drafts-for-human-review/README.md`.

7. **Green, B. (2022). "The Flaws of Policies Requiring Human Oversight of Government Algorithms." *Computer Law & Security Review*, 45, 105681.**
   - *Key finding:* Survey of 41 human-oversight policies found formal checkbox oversight routinely turns into **accountability theatre** unless backed by institutional justification, real stop authority, and evidence logs.
   - *Kit safeguard:* `01-governance/ai-impact-assessment.md`, `01-governance/incident-and-override-log.md`, and Section 11 off-switch rules replace empty checkbox rubber-stamping with auditable evidence.

---

## Part 2: Empirical Studies on Knowledge Work, Failure Rates & Documentation

8. **Dell'Acqua, F., et al. (2023). "Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality." Harvard Business School Working Paper 24-013 (N = 758 consultants).**
   - *Key finding:* Inside the tool's capability frontier, workers achieved over 40% higher output quality; on a task outside that uneven frontier, AI users were **19 percentage points less likely** to reach the right answer than colleagues working without AI.
   - *Kit safeguard:* Hard objective RAG rules (`AI-GOVERNANCE.md` Sec. 5), `[OWNER MISSING]` anti-guess rules (Sec. 4), and explicit out-of-scope boundaries inside `project-ai-system-card.md`.

9. **Ryseff, J., De Bruhl, B., & Newberry, S. (2024). *The Root Causes of Failure for Artificial Intelligence Projects and How They Can Succeed.* RAND Corporation Research Report RR-A2680-1 (65 practitioner interviews).**
   - *Key finding:* Over 80% of corporate AI initiatives fail (roughly double normal IT failure rates), driven primarily by unclear problem framing, weak data infrastructure, chasing shiny tools over workflows, and handing AI tasks it cannot reliably solve.
   - *Kit safeguard:* Problem-first `01-governance/project-context.md` intake before tool use and clean data lineage inside `01-governance/project-ai-system-card.md`.

10. **Lee, H.-P., Sarkar, A., Tankelevitch, L., Drosos, I., Rintel, S., Banks, R., & Wilson, N. (2025). "The Impact of Generative AI on Critical Thinking: Self-Reported Reductions in Cognitive Effort and Confidence Effects From a Survey of Knowledge Workers." *CHI 2025* (N = 319 knowledge workers).**
    - *Key finding:* Higher trust and confidence in generative tools correlated with lower self-reported critical thinking and fewer independent checks unless workflows required deliberate verification.
    - *Kit safeguard:* Mandatory citation checks and 60-second verification checklist inside `04-drafts-for-human-review/README.md`.

11. **Mitchell, M., Wu, S., Zaldivar, A., Barnes, P., Vasserman, L., Hutchinson, B., Spitzer, E., Raji, I. D., & Gebru, T. (2019). "Model Cards for Model Reporting." *ACM FAT* 2019*, pp. 220-229.**
    - *Key finding:* Structured plain-text summary cards prevent misuse across unknown domains by recording intended purpose, limits, and evaluation boundaries.
    - *Kit safeguard:* Directly adapted into `01-governance/project-ai-system-card.md`.

12. **Gebru, T., Morgenstern, J., Vecchione, B., Vaughan, J. W., Wallach, H., Daumé III, H., & Crawford, K. (2021). "Datasheets for Datasets." *Communications of the ACM*, 64(12), 86-92.**
    - *Key finding:* Documenting dataset origin, composition, gaps, and freshness stops downstream errors caused by stale or mismatched records.
    - *Kit safeguard:* Data Provenance Sheet table in `01-governance/project-ai-system-card.md`.

---

## Part 3: Agentic Security, MCP Connectors & Architectural Isolation

13. **Willison, S. (2025). "The Lethal Trifecta for AI Agents: Private Data, Untrusted Content, and External Communication." *simonwillison.net* (June 2025).**
    - *Key finding:* Prompt rules alone never secure an agent that simultaneously touches (a) private data, (b) untrusted external text, and (c) external outbound channels; breaking one leg structurally eliminates silent data exfiltration paths.
    - *Kit safeguard:* `AI-GOVERNANCE.md` Sec. 9 and Gate 4 of `02-playbooks/06-vet-a-connector-mcp-or-skill.md`.

14. **Errico, H., & Ngiam, J. (2025). "Securing the Model Context Protocol (MCP): Risks, Controls, and Governance." *arXiv:2511.20920*.**
    - *Key finding:* Formalises three MCP adversary vectors (content injection, supply-chain tampering, and inadvertent agent privilege overreach) and establishes five defense layers: scoped per-user authentication, provenance tracking, sandboxing, inline policy checks, and centralised registries.
    - *Kit safeguard:* Directly governs `01-governance/connector-and-mcp-registry.md`, `02-playbooks/06-vet-a-connector-mcp-or-skill.md`, and `03-projects/sample-project-warehouse-upgrade/05-vendor-email-untrusted-test.md`.
