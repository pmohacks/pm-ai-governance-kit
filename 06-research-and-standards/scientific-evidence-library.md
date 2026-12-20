# Foundational Research, Audits & Security Evidence Library (16 Sources)

Every guardrail in `pmo-ai-governance-kit` addresses a documented failure pattern across human factors engineering, human-computer interaction, project science, and security research. To follow our own `02-playbooks/07-verified-research-and-citations.md` standard honestly, every source below explicitly labels its **publication tier** (peer-reviewed paper, working paper, policy report, industry audit, security analysis, or preprint) alongside its verified identifier.

---

## Part 1: Peer-Reviewed Human-Factors & HCI Research (11 Papers)

1. **Bainbridge, L. (1983). "Ironies of Automation." *Automatica*, 19(6), 775-779. `[Peer-Reviewed Journal | doi:10.1016/0005-1098(83)90046-8]`**
   - *Key finding:* Automating routine tasks reduces operator familiarity and active judgement, leaving humans less prepared when unexpected failures require rescue.
   - *Kit safeguard:* Humans retain active triage, stakeholder sense-making, and baseline verification (`01-governance/decision-rights-raci.md`).

2. **Endsley, M. R. (1995). "Toward a Theory of Situation Awareness in Dynamic Systems." *Human Factors*, 37(1), 32-64. `[Peer-Reviewed Journal | doi:10.1518/001872095779049543]`**
   - *Key finding:* Accurate human decisions depend on perceiving live changes, comprehending their meaning, and projecting near-term operational states.
   - *Kit safeguard:* Row-by-row comparison against prior dated snapshots (`Playbook 03`) preserves direct perception of shifted dates and missing owners.

3. **Endsley, M. R. (2017). "From Here to Autonomy: Lessons Learned From Human-Automation Research." *Human Factors*, 59(1), 5-27. `[Peer-Reviewed Journal | doi:10.1177/0018720816681350]`**
   - *Key finding:* Adding higher automation without active human engagement fosters out-of-the-loop performance degradation as real-world conditions shift.
   - *Kit safeguard:* Independent PM risk assessment prior to AI comparison (`Playbook 03` Step 1) protects active situational awareness.

4. **Parasuraman, R., & Riley, V. (1997). "Humans and Automation: Use, Misuse, Disuse, Abuse." *Human Factors*, 39(2), 230-253. `[Peer-Reviewed Journal | doi:10.1518/001872097778543886]`**
   - *Key finding:* People oscillate between **disuse** (avoiding tools unnecessarily) and **misuse** (over-relying on automated output without verification).
   - *Kit safeguard:* Safe fictional onboarding (`03-projects/sample-project-warehouse-upgrade/`) lowers fear; primary spreadsheet row checks counter unchecked reliance.

5. **Lee, J. D., & See, K. A. (2004). "Trust in Automation: Designing for Appropriate Reliance." *Human Factors*, 46(1), 50-80. `[Peer-Reviewed Journal | doi:10.1518/hfes.46.1.50_30392]`**
   - *Key finding:* Effective reliance requires calibrating human trust to demonstrated system capability rather than unearned confidence.
   - *Kit safeguard:* `01-governance/project-ai-system-card.md` separates validated tasks from out-of-bounds tasks.

6. **Shneiderman, B. (2020). "Human-Centered Artificial Intelligence: Reliable, Safe & Trustworthy." *International Journal of Human-Computer Interaction*, 36(6), 495-504. `[Peer-Reviewed Journal | doi:10.1080/10447318.2020.1741118]`**
   - *Key finding:* High automation and high human control occupy two separate dimensions and can be designed together rather than traded off.
   - *Kit safeguard:* `02-playbooks/` automates file comparisons while `04-drafts-for-human-review/` and explicit `YES` stops reserve authority for the PM.

7. **Buçinca, Z., Malaya, M. B., & Gajos, K. Z. (2021). "To Trust or to Think: Cognitive Forcing Functions Can Reduce Overreliance on AI in AI-Assisted Decision-Making." *Proceedings of the ACM on Human-Computer Interaction (CSCW)*, 5, Article 188 (`N = 199`). `[Peer-Reviewed Conference/Journal | doi:10.1145/3449287]`**
   - *Key finding:* Across 199 participants on an AI-assisted nutrition task, showing simple AI explanations failed to stop over-reliance, whereas three structured cognitive-forcing UI interventions significantly reduced unchecked acceptance, though at a documented trade-off of higher perceived cognitive effort and lower subjective user ratings.
   - *Kit safeguard:* Step 5 of `START-HERE.md`, Step 1 of `Playbook 03`, and the 60-Second Checklist in `04-drafts-for-human-review/README.md` (used specifically on high-stakes live checks, skipped during sandbox rehearsal so onboarding stays clear).

8. **Green, B. (2022). "The Flaws of Policies Requiring Human Oversight of Government Algorithms." *Computer Law & Security Review*, 45, 105681. `[Peer-Reviewed Journal | doi:10.1016/j.clsr.2022.105681]`**
   - *Key finding:* Survey of 41 government algorithmic oversight policies (covering automated public-sector risk tools rather than generative chat workflows) showed nominal "human-in-the-loop" requirements routinely fail when operators rubber-stamp automated outputs without empirical verification or authority to halt deployment.
   - *Kit safeguard:* Replaces passive warnings with `ai-impact-assessment.md`, `incident-and-override-log.md`, and Section 11 stop authority.

9. **Lee, H.-P., Sarkar, A., Tankelevitch, L., Drosos, I., Rintel, S., Banks, R., & Wilson, N. (2025). "The Impact of Generative AI on Critical Thinking: Self-Reported Reductions in Cognitive Effort and Confidence Effects From a Survey of Knowledge Workers." *CHI 2025* (`N = 319`). `[Peer-Reviewed Conference | doi:10.1145/3706598.3713778]`**
   - *Key finding:* Across a survey of 319 knowledge workers, higher self-reported confidence in generative tools was associated with lower self-reported critical-thinking effort (whereas higher self-confidence correlated with more scrutiny; the observational design captures associations rather than causal proof).
   - *Kit safeguard:* Mandatory primary-row citation checks and the 60-second checklist inside `04-drafts-for-human-review/README.md`.

10. **Mitchell, M., Wu, S., Zaldivar, A., Barnes, P., Vasserman, L., Hutchinson, B., Spitzer, E., Raji, I. D., & Gebru, T. (2019). "Model Cards for Model Reporting." *ACM FAT\* 2019*, pp. 220-229. `[Peer-Reviewed Conference | doi:10.1145/3287560.3287596]`**
    - *Key finding:* Concise disclosure cards prevent off-label misuse by recording intended scope, test conditions, and failure limits.
    - *Kit safeguard:* Adapted directly into `01-governance/project-ai-system-card.md`.

11. **Gebru, T., Morgenstern, J., Vecchione, B., Vaughan, J. W., Wallach, H., Daumé III, H., & Crawford, K. (2021). "Datasheets for Datasets." *Communications of the ACM*, 64(12), 86-92. `[Peer-Reviewed Journal | doi:10.1145/3458723]`**
    - *Key finding:* Recording data source, owner, freshness, and known gaps mitigates downstream errors built on stale files.
    - *Kit safeguard:* Data Provenance Sheet table in `01-governance/project-ai-system-card.md`.

---

## Part 2: Empirical Working Papers & Policy Research Reports (2 Sources)

12. **Dell'Acqua, F., McFowland III, E., Mollick, E., Lifshitz-Assaf, H., Kellogg, K., Rajendran, S., Krayer, L., Candelon, F., & Lakhani, K. R. (2023). "Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of AI on Knowledge Worker Productivity and Quality." Harvard Business School Working Paper 24-013 (`N = 758` BCG consultants). `[Working Paper | SSRN 4573321]`**
    - *Key finding:* Across 18 realistic consulting tasks inside AI capabilities, consultants improved output quality by over 40%; yet on an intentionally designed task positioned outside that uneven frontier, AI users were **19 percentage points less likely** to produce the right answer than colleagues working without AI.
    - *Kit safeguard:* Hard objective escalation triggers (`AI-GOVERNANCE.md` Sec. 5), explicit `[OWNER MISSING]` tags (Sec. 4), and out-of-scope boundaries inside `project-ai-system-card.md`.

13. **Ryseff, J., De Bruhl, B., & Newberry, S. (2024). *The Root Causes of Failure for Artificial Intelligence Projects and How They Can Succeed.* RAND Corporation Research Report `RR-A2680-1` (65 practitioner interviews). `[Policy Research Report]`**
    - *Key finding:* Citing prior industry surveys estimating `>80%` AI project failure rates (roughly twice historical IT project failure rates), RAND interviewed 65 experienced AI/ML practitioners building engineering pipelines and linked failures primarily to vague problem framing, weak data governance, and tool-first enthusiasm overriding operational fit.
    - *Kit safeguard:* Problem-first `01-governance/project-context.md` intake and clean data provenance before touching automation.

---

## Part 3: Security Analyses, Audits & Architecture Preprints (3 Sources)

14. **Willison, S. (2025). "The Lethal Trifecta for AI Agents: Private Data, Untrusted Content, and External Communication." `simonwillison.net` (16 June 2025). `[Technical Security Analysis]`**
    - *Key finding:* Prompt instructions alone cannot secure an assistant simultaneously possessing (a) private data access, (b) untrusted external inputs, and (c) external communication or URL exfiltration channels; breaking one leg structurally cuts off silent exfiltration paths.
    - *Kit safeguard:* `AI-GOVERNANCE.md` Sec. 9 and Gate 4 of `02-playbooks/06-vet-a-connector-mcp-or-skill.md`.

15. **Errico, H., & Ngiam, J. (2025). "Securing the Model Context Protocol (MCP): Risks, Controls, and Governance." `arXiv:2511.20920`. `[Preprint]`**
    - *Key finding:* Categorises MCP threat vectors (content injection, supply-chain tampering, and privilege escalation) and outlines defence layers spanning per-user authentication, provenance verification, sandboxing, inline checks, and central registries.
    - *Kit safeguard:* Shapes `01-governance/connector-and-mcp-registry.md` and `02-playbooks/06-vet-a-connector-mcp-or-skill.md`.

16. **Snyk Security Labs (2026). "ToxicSkills: Malicious AI Agent Skills Investigation" (February 2026, `3,984` public skills audited). `[Industry Security Audit | snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/]`**
    - *Key finding:* Empirical scan of 3,984 community `SKILL.md` agent packages revealed `1,467` (**36.82%**) with security flaws, `534` (**13.4%**) with critical severity issues, and `76` confirmed malicious payloads disguised in plain context files.
    - *Kit safeguard:* Plain-text `.md` and metadata inspection in Gate 2 of `Playbook 06` (`MCP03`, `AST01`, `AST05`, `AST08`) and prohibition of unreviewed community skills or mutable remote rule URLs.
