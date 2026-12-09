# Playbook 07: Verified Scientific Research & Fact-Checked Citations

**Purpose:** Ensure any research summary, executive business case, or AI governance brief relies strictly on verifiable peer-reviewed studies and primary standards rather than confabulated paper titles or guessed statistics.

---

## Step 1: Apply the Four-Tier Source Hierarchy
When building evidence for a steering memo, policy proposal, or executive presentation, rank sources strictly in this order:
1. **Tier 1 (Primary Peer-Reviewed & Preprint Literature):** Published journal articles, ACM/IEEE proceedings, and archived preprints verified by exact DOI or arXiv identifier across open scholarly indexes (OpenAlex, Crossref, Semantic Scholar, arXiv).
2. **Tier 2 (Official Standards & Statutory Texts):** Published documents from PMI, NIST, ISO/IEC, OWASP, OECD, government directives, and enacted regulations.
3. **Tier 3 (Reputable Empirical Policy & Audit Reports):** Named empirical studies from research institutes (such as RAND Corporation or university working papers) stating sample size (`N`), year, and method.
4. **Tier 4 (Secondary Commentary: Contextual Only):** Vendor blog posts or opinion pieces; never cite as primary scientific proof without tracing the underlying paper or standard first.

## Step 2: Mandatory Citation Elements
Every study or standard cited in a deliverable inside `04-drafts-for-human-review/` must state:
- **Exact Author(s) / Standards Body**
- **Year of Publication**
- **Document Title & Venue**
- **Concrete Scope / Sample Size** (when citing an empirical study)
- **Verified Identifier or Official Domain** (DOI, arXiv ID, ISO number, or NIST publication code)

If any identifier cannot be confirmed directly from opened source files or a read-only scholarly lookup, mark the sentence **`[SOURCE VERIFICATION REQUIRED]`** instead of smoothing over the gap.

## Step 3: Safe Research Separation Rule
When using an approved read-only academic research MCP (such as OpenAlex, Crossref, or Semantic Scholar) to inspect papers:
- Run scholarly searches inside a **clean public-research session** with zero Tier 3 or Tier 4 client files attached (keeping the Three-Wire Exposure Rule satisfied).
- Save verified source notes in `06-research-and-standards/` or your bibliography file, verify key claims manually against the abstract/text, and bring only verified summaries into project deliverables.
