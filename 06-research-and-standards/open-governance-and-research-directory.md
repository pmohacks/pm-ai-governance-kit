# Open-Source AI Governance Toolkits & Scientific Research Directory

This reference lists reputable open-source governance repositories and open scientific literature tools that complement `pm-ai-governance-kit` when building business cases, checking regulations, or scaling across an enterprise PMO.

---

## Safety Gate Before Using External Repositories or Research Connectors

1. Treat every external repository, custom skill, or MCP connector as **untrusted third-party software** until vetted via `02-playbooks/06-vet-a-connector-mcp-or-skill.md`.
2. Never install executable packages or external MCP servers on a corporate laptop without IT / InfoSec sign-off (`01-governance/connector-and-mcp-registry.md`).
3. Run public academic research lookups in a **separate read-only session** with zero confidential client files open, keeping Simon Willison's Lethal Trifecta broken.

---

## Part 1: Open-Source AI Governance Frameworks & Threat Catalogues (GitHub)

1. **FINOS AI Governance Framework (`finos/ai-governance-framework`)**
   - *URL:* `https://github.com/finos/ai-governance-framework`
   - *What it covers:* Vendor-neutral, open-source risk and mitigation catalogue originally built for regulated financial institutions, structured in readable Markdown + YAML and mapped against NIST and ISO frameworks for both generative and agentic AI.

2. **OWASP Top 10 for Agentic Applications, MCP Top 10 & Agentic Skills Top 10 (`OWASP`)**
   - *URLs:* `https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/`, `https://github.com/OWASP/www-project-mcp-top-10`, and `https://github.com/OWASP/www-project-agentic-skills-top-10`
   - *What they cover:* Peer-reviewed risk taxonomies (`ASI01-ASI10`, `MCP01-MCP10`, `AST01-AST10`) covering prompt injection, tool poisoning, scope creep, shadow servers, and malicious `.md` skill packs with actionable defensive checklists.

3. **CarbeneAI Open AI Governance Toolkit (`CarbeneAI/AI-Governance-Toolkit`)**
   - *URL:* `https://github.com/CarbeneAI/AI-Governance-Toolkit`
   - *What it covers:* Open-source Markdown maturity self-assessment and enterprise framework templates grounded in NIST AI RMF 1.0, ISO/IEC 42001:2023, and NIST SP 800-53 overlays.

4. **Awesome AI Governance & AI Regulation Directories**
   - *URLs:* `https://github.com/agentrust-io/awesome-ai-governance` and `https://github.com/EthicalML/awesome-artificial-intelligence-regulation`
   - *What they cover:* Regularly maintained community catalogues tracking open-source evaluation tools, policy templates, regulatory timelines, and global governance standards.

---

## Part 2: Scientific Literature Indexes & Open Research MCP Servers

Use these scholarly databases and open-source read-only research connectors alongside `02-playbooks/07-verified-research-and-citations.md` whenever an executive business case or PMO policy proposal requires verified peer-reviewed proof instead of guessed numbers:

1. **OpenAlex (`cyanheads/openalex-mcp-server`)**
   - *GitHub:* `https://github.com/cyanheads/openalex-mcp-server`
   - *What it indexes:* Over 270 million open scholarly publications, citation counts, author affiliations, and open-access links with free public metadata.

2. **Crossref & Semantic Scholar Unified Research Servers (`openags/paper-search-mcp`, `smaniches/semantic-scholar-mcp`, `AiAgentKarl/crossref-academic-mcp-server`)**
   - *GitHub examples:* `https://github.com/openags/paper-search-mcp` | `https://github.com/smaniches/semantic-scholar-mcp`
   - *What they verify:* Exact DOIs, publication venues, abstracts, and citation graphs across Crossref, Semantic Scholar, OpenAlex, and arXiv so every citation in `04-drafts-for-human-review/` can be cross-checked before publication.

3. **arXiv Local Reading Server (`blazickjp/arxiv-mcp-server`)**
   - *Why PMs use it:* Reads open technical preprints cleanly section by section in plain text (useful when verifying technical AI safety and MCP architecture papers such as `arXiv:2511.20920`). *Note:* Vet Python/uvx execution with IT before installing locally.

4. **Zotero Reference Library Bridge (`54yyyu/zotero-mcp`)**
   - *Why teams use it:* Connects a personal or team reference library in read-only local mode so verified PDFs and saved citation metadata stay grounded inside an approved literature collection rather than inventing references from memory.

5. **PMI Official Standards & Digital Guides**
   - *URL:* `https://www.pmi.org/standards/artificial-intelligence`
   - *Why PMs track it:* Authoritative primary source for PMI's ANSI-approved *Standard for Artificial Intelligence in Portfolio, Program, and Project Management* (2026) and `PMBOK` updates.
