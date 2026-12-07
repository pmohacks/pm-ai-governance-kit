# Open-Source AI Governance Toolkits & Research Directory

This directory lists open-source governance frameworks and community research connectors that complement `pm-ai-governance-kit` when an IT team evaluates enterprise scaling or verified citation workflows.

---

## Mandatory Security Gate Before Using Any External Repository or MCP Connector

1. Treat every external repository, custom skill, or MCP connector as **unverified third-party software** until reviewed by InfoSec (`02-playbooks/06-vet-a-connector-mcp-or-skill.md`).
2. Never install third-party scripts or community MCP servers on a corporate laptop without IT approval, read-only permissions, and **commit-SHA / version pinning** recorded in `01-governance/connector-and-mcp-registry.md` (`OWASP MCP04`).
3. Run public academic lookups inside an **isolated clean session** with zero Tier 2 or Tier 3 company/client files open, keeping Simon Willison's Lethal Trifecta broken.

---

## Part 1: Open-Source AI Governance Frameworks & Security Catalogues (GitHub)

1. **FINOS AI Governance Framework (`finos/ai-governance-framework`)**
   - *URL:* `https://github.com/finos/ai-governance-framework`
   - *Classification:* Industry open-source framework (Markdown + YAML). Covers vendor-neutral risk and mitigation controls mapped against NIST and ISO governance structures.

2. **OWASP Top 10 for Agentic Applications, MCP Top 10 & Agentic Skills Top 10 (`OWASP`)**
   - *URLs:* `https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/`, `https://github.com/OWASP/www-project-mcp-top-10`, and `https://github.com/OWASP/www-project-agentic-skills-top-10`
   - *Classification:* Community-maintained open security taxonomies (`ASI01-ASI10`, `MCP01-MCP10`, `AST01-AST10`) documenting indirect prompt injection, tool poisoning, scope creep, shadow servers, and unsafe `.md` skills.

3. **CarbeneAI Open AI Governance Toolkit (`CarbeneAI/AI-Governance-Toolkit`)**
   - *URL:* `https://github.com/CarbeneAI/AI-Governance-Toolkit`
   - *Classification:* Open-source Markdown self-assessment and enterprise governance templates anchored to NIST AI RMF 1.0, ISO/IEC 42001:2023, and NIST SP 800-53 overlays.

4. **Awesome AI Governance & AI Regulation Directories**
   - *URLs:* `https://github.com/agentrust-io/awesome-ai-governance` and `https://github.com/EthicalML/awesome-artificial-intelligence-regulation`
   - *Classification:* Community-maintained reference catalogues tracking open evaluation suites, policy templates, and regulatory frameworks.

---

## Part 2: Official Academic Literature Databases & Third-Party Research MCP Connectors

When running `02-playbooks/07-verified-research-and-citations.md`, query official academic APIs/web indexes first (`openalex.org`, `api.crossref.org`, `semanticscholar.org`, `arxiv.org`). The MCP wrappers below are **unofficial third-party community repositories** included strictly as examples for IT InfoSec audit, pin-by-SHA review, and isolated public-research sessions:

1. **OpenAlex Database (`openalex.org` | Example third-party wrapper: `cyanheads/openalex-mcp-server`)**
   - *Security warning:* Unofficial community repository; audit source code and pin commit SHA via IT before corporate deployment.
   - *What the official OpenAlex API indexes:* Over 270 million open scholarly works, DOIs, author affiliations, and citation graphs.

2. **Crossref & Semantic Scholar APIs (`crossref.org`, `semanticscholar.org` | Example third-party wrappers: `openags/paper-search-mcp`, `smaniches/semantic-scholar-mcp`, `AiAgentKarl/crossref-academic-mcp-server`)**
   - *Security warning:* Unofficial community wrappers; never assume verification without IT code inspection.
   - *What the official APIs verify:* Exact DOIs, venues, abstracts, and citation metadata so zero invented references enter `04-drafts-for-human-review/`.

3. **arXiv (`arxiv.org` | Example third-party wrapper: `blazickjp/arxiv-mcp-server`)**
   - *Security warning:* Unofficial community wrapper executing local Python/uvx packages; requires explicit IT sandbox approval before use.
   - *What the official database covers:* Open technical preprints (always classify preprints honestly rather than equating them with peer-reviewed journals).

4. **Zotero Local Reference Bridge (`zotero.org` | Example third-party wrapper: `54yyyu/zotero-mcp`)**
   - *Security warning:* Unofficial community bridge; audit read-only scope before attaching to local team collections.

5. **PMI Official AI Standards Portal**
   - *URL:* `https://www.pmi.org/standards/artificial-intelligence`
   - *Official primary source:* ANSI-approved *Standard for Artificial Intelligence in Portfolio, Program, and Project Management* (9 June 2026, ISBN `9781628258912`).
