# Search Sources Guide

**Version**: 1.0.0
**Purpose**: Guide for selecting and using search sources effectively within the academic-deep-research skill.

---

## Available MCP Search Tools

### 1. Google Scholar (`search_google_scholar`)
- **Priority**: 🥇 Primary
- **Strengths**: Broadest academic coverage, citation data, cross-venue
- **Best for**: Initial landscape mapping, citation-rich queries, finding seminal papers
- **Limitations**: No direct PDF access, results may include non-peer-reviewed content
- **Usage**: Use in EVERY search round

### 2. arXiv (`search_arxiv` + `read_arxiv_paper`)
- **Priority**: 🥇 Primary
- **Strengths**: Latest preprints, full text access, CS/Math/Physics/Econ focused
- **Best for**: Cutting-edge work, ML/AI/CS topics, full paper reading
- **Limitations**: No peer review guarantee, CS-heavy bias
- **Usage**: Use in EVERY search round for CS/ML/AI/Math/Physics topics
- **Full paper reading**: Use `read_arxiv_paper` for key papers (max 1-2 per round)

### 3. Web Search (`search_web` via Tavily)
- **Priority**: 🥈 Secondary
- **Strengths**: Broad coverage, blog posts, industry reports, news
- **Best for**: Context, implementation details, industry adoption, tutorial/explainer content
- **Limitations**: Not peer-reviewed, quality varies
- **Usage**: Use when academic sources insufficient, or for industry/practical perspective

### 4. PubMed (`search_pubmed`)
- **Priority**: 🥉 Domain-specific
- **Strengths**: Comprehensive biomedical literature, MeSH indexing
- **Best for**: Biomedical, health, neuroscience, clinical research
- **Limitations**: Limited to biomedical domain
- **Usage**: Only when topic is biomedical/health related

### 5. bioRxiv / medRxiv (`search_biorxiv` / `search_medrxiv`)
- **Priority**: 🥉 Domain-specific
- **Strengths**: Latest bio/med preprints, full text
- **Best for**: Cutting-edge biological/medical research
- **Limitations**: No peer review, specialized domain
- **Usage**: Only for bio/medical topics

---

## Search Strategy Selection

### By Research Domain

| Domain | Primary Sources | Secondary |
|--------|----------------|-----------|
| CS / AI / ML | Google Scholar + arXiv | Web |
| Mathematics | Google Scholar + arXiv | Web |
| Finance / Economics | Google Scholar + arXiv (q-fin) | Web |
| Biomedical | Google Scholar + PubMed | bioRxiv, Web |
| Physics | Google Scholar + arXiv | Web |
| Social Sciences | Google Scholar | Web |
| Engineering | Google Scholar | arXiv, Web |
| Interdisciplinary | Google Scholar + arXiv | Web, PubMed if bio |

### By Research Phase

| Phase | Strategy |
|-------|----------|
| Stage 1 (Broad) | All primary sources in parallel, 10 results each |
| Stage 3 Round 1-2 | Primary sources, focused queries |
| Stage 3 Round 3+ | Targeted queries on specific gaps + full paper reads |
| Deep dive | `read_arxiv_paper` or `read_url_content` for 1-2 key papers |

---

## Paper Reading Strategy

### When to Read Full Papers

Read full text ONLY when:
1. **Seminal paper**: 100+ citations, foundational to the topic
2. **Key evidence**: Paper directly answers an evidence-chain question
3. **Methodology detail**: Need to understand HOW something was done, not just WHAT
4. **Contradiction resolution**: Two papers disagree; need details to judge

### Reading Priority Order
1. Abstract + conclusion (always — from search results)
2. Methodology section (when approach details matter)
3. Results/experiments (when quantitative comparison needed)
4. Full paper (rare — only for truly critical papers)

### Reading Budget
- Stage 1: 0 full papers (abstracts only)
- Stage 3 per round: Max 1-2 full papers
- Total across all rounds: Max 6-8 full papers

---

## Query Construction Best Practices

### For Google Scholar
- Use exact phrases in quotes: `"end-to-end portfolio optimization"`
- Combine with broad terms: `"decision-focused learning" portfolio`
- Add year filter mentally: prioritize results from last 3 years

### For arXiv
- Use category prefixes when possible: `cs.LG`, `cs.AI`, `q-fin.PM`
- Combine method + application: `"reinforcement learning" "portfolio optimization"`
- Check related categories for cross-pollination

### For Web Search
- Add contextual terms: `"[topic] survey 2024"`, `"[topic] tutorial"`
- Target specific venues: `"[topic] site:neurips.cc"` or `"[topic] site:arxiv.org"`

---

## Venue Quality Reference

### Tier 1 (Top Conferences & Journals)
**ML/AI**: NeurIPS, ICML, ICLR, JMLR, IEEE TPAMI
**CV**: CVPR, ICCV, ECCV
**NLP**: ACL, EMNLP, NAACL
**Data Mining**: KDD, WWW, SIGIR
**General**: Nature, Science, PNAS
**Finance**: Journal of Finance, RFS, JFE, Management Science
**OR**: Operations Research, Mathematical Programming

### Tier 2 (Strong Conferences & Journals)
**ML/AI**: AAAI, IJCAI, COLT, UAI, AISTATS
**Applied ML**: WSDM, RecSys, CIKM
**Finance**: Quantitative Finance, Journal of Financial Economics, SIAM J. Financial Math
**Statistics**: JASA, Annals of Statistics, Biometrika

### Leading Research Groups (Signal Boost)
- DeepMind, Google Brain/Research, OpenAI, FAIR (Meta)
- Stanford (HAI, SAIL), MIT (CSAIL), CMU, Berkeley
- Tsinghua, PKU, HKUST, NUS
- ETH Zurich, Max Planck, INRIA
