# Post-retreat job shortlist: 2026-12-07

Prepared by Career for Ryan (requested by Chief of Staff, Dec 7 2026). Scope: openings that came in since 2026-11-24, plus previously surfaced roles that are still open. Nothing has been submitted and no employer has been contacted.

## Scoring method (JEV, as defined in rmcphedr/job-hunter)

Source: `src/scoring/jev.ts` (questions and levels), `src/scoring/composite.ts` (composite), `src/config.ts` (weights and tiers), main @ b9c9afc (Nov 20 2026).

- Five questions, each answered on a 0–4 level scale: **scope** (is it the applied ML / DS / research-scientist work he wants?), **company**, **pay** (level 1 when no salary is posted), **level** (seniority match for ~9 years of research; "not entry-level and not staff/principal/manager"), **fit** (does his real experience match the requirements?). Plus a **canTake** choice (in Canada / remote open to Canada / sponsors / unclear / not_possible).
- Each level is normalized: `norm(s) = round(s/4 × 1000)/10`, so 0/1/2/3/4 → 0/25/50/75/100.
- Composite = weighted sum with weights scope 0.26, company 0.20, pay 0.16, level 0.10, fit 0.28. Then −5 if canTake = unclear, −25 if the level score is < 40. not_possible jobs go in a separate later group. Cutoff 60; tiers: top ≥ 80, middle ≥ 70.
- Caveat: in the app a model (OpenRouter `typesafe/jev-router`) assigns the 0–4 levels. Here I applied the same rubric by hand to each posting's text, so treat the levels as my judgment under the repo's rules.
- Resume default in the repo: two_page (`resume.tex`).

## Top picks

| # | Role | Company | Location | JEV composite | Tier | Deadline |
|---|------|---------|----------|---------------|------|----------|
| 1 | Research Machine Learning Scientist (R_1440764) | Layer 6 (TD) | Toronto, ON (office-focused; hybrid per listings) | **89** | top | **2026-12-31** (Workday end date) |
| 2 | Applied ML Research Scientist | Flowstate Studio | Remote (Canada); listed under Toronto | **79** | middle | none listed |
| 3 | Senior Data and Applied Scientist | SAP (Concur Spend AI) | Vancouver, BC | **80** | top | none listed |
| 4 | Senior Applied Machine Learning Scientist, Generative AI Model Validation (ATH# 5480) | TD | Montreal, QC | **78** | middle | none listed |
| 5 | Senior Applied Scientist (NLP) | Coveo | Greater Montreal | **67** | below middle | none listed |

Flowstate (79) is ranked above SAP (80) because it is remote from Montreal and a pure research-scientist role, while SAP is on-site in Vancouver.

### 1. Research Machine Learning Scientist: Layer 6 / TD, Toronto
- Link: https://td.wd3.myworkdayjobs.com/TD_Bank_Careers/job/Toronto-Ontario/Research-Machine-Learning-Scientist_R_1440764 (also https://layer6.ai/careers/)
- Status: Workday shows startDate 2026-11-25, endDate 2026-12-31, canApply true. This counts as new since Nov 24 (reposted).
- Pay: $140,000–$250,000 CAD (posted).
- JEV: scope 4 (100), company 4 (100), pay 3 (75), level 4 (100), fit 3 (75); canTake = in Canada. **Composite 89.**
- Fit and why: This is a PhD-level research-scientist IC role that asks for "2+ years of research experience with publication record" and lists LLM post-training as preferred. Both map onto his Mila postdoc (ML on large fMRI consortia, LLM fine-tuning). His application pack is already drafted: `/workspace/job-search/layer6-td/LAYER6_APPLICATION_PACK.md`.
- Resume: **2-page.** It is a research role where publications and research depth matter.

### 2. Applied ML Research Scientist: Flowstate Studio, remote (Canada)
- Link: https://www.linkedin.com/jobs/view/4497324058/
- Status: LinkedIn "4 days ago"; no closed marker. New since Nov 24.
- Pay: $142,609–$213,913 CAD base + bonus + pre-IPO equity (posted).
- Deadline: none listed.
- JEV: scope 4 (100), company 2 (50), pay 3 (75), level 4 (100), fit 3 (75); canTake = remote open to Canada ("must be residing in and eligible to work in Canada"). **Composite 79.**
- Fit and why: The role is PhD-level ML research (video representation learning, causal modeling, RL/agentic closed-loop optimization) with real modeling depth, and it is remote in Canada. The risk is a minimum asking for "one or more publications ... in top-tier ML conferences (e.g., ICML, CVPR, NeurIPS, ICLR)". His record is neuroscience-leaning, and Flowstate is a small, early-stage company.
- Resume: **2-page**, to show research output.

### 3. Senior Data and Applied Scientist: SAP (Concur Spend AI), Vancouver
- Link: https://www.linkedin.com/jobs/view/4495774538/
- Status: LinkedIn "3 days ago"; no closed marker. New since Nov 24.
- Pay: CA$108,100–CA$222,800 (posted).
- Deadline: none listed.
- JEV: scope 3 (75), company 4 (100), pay 3 (75), level 3 (75), fit 3 (75); canTake = in Canada. **Composite 80.**
- Fit and why: The work is applied ML with LLM/agent evaluation, and LLM fine-tuning is preferred, which matches his postdoc LLM work. It is a "seasoned" senior IC at a top-tier employer, but it is in Vancouver, outside his Montreal/Toronto preference.
- Resume: **2-page.**

### 4. Senior Applied Machine Learning Scientist, Generative AI Model Validation: TD, Montreal
- Link: https://www.linkedin.com/jobs/view/4483303282/
- Status: LinkedIn "2 days ago"; no closed marker. New since Nov 24.
- Pay: $156,500–$190,000 CAD (posted).
- Deadline: none listed.
- JEV: scope 3 (75), company 4 (100), pay 3 (75), level 2 (50), fit 3 (75); canTake = in Canada. **Composite 78.**
- Fit and why: The role leads R&D on GenAI/LLM/agent evaluation and testing, in Montreal, which is his preferred location. It also asks him to lead a small team of ML scientists (2+ years leading), which is why the level score is only a stretch.
- Resume: **2-page.**

### 5. Senior Applied Scientist (NLP): Coveo, Greater Montreal
- Link: https://www.linkedin.com/jobs/view/4496133180/
- Status: LinkedIn "3 days ago"; no closed marker. New since Nov 24.
- Pay: not posted, so JEV pay = level 1. Estimated floor CAD 90–110k (**estimate**, per repo salary rule).
- Deadline: none listed.
- JEV: scope 3 (75), company 3 (75), pay 1 (25), level 3 (75), fit 3 (75); canTake = in Canada (work modes: in-person/hybrid/remote). **Composite 67.**
- Fit and why: This is a Montreal applied-science role on RAG, semantic search and agentic systems, with LLM evaluation (test sets, LLM-as-judge), and it fits his LLM and eval experience. It asks for "at least 4 years of industry experience applying NLP to production systems", which is the main gap.
- Resume: **2-page.**

## Runners-up
- **Altis Labs, Senior Machine Learning Scientist (CA)**, Toronto on-site, CA$175K–$300K + equity. JEV 78 (scope 4, company 3, pay 4, level 3, fit 2). Still listed on Ashby (published 2026-07-21), so it is not new since Nov 24. Health AI is a strong domain fit, but it wants 7+ years of ML with substantial 3D vision / medical imaging. https://jobs.ashbyhq.com/Altis%20Labs/08f9ea1b-1fb1-4d25-8839-dfc36e515d7a
- **Sprout Social, Senior Applied AI/ML Scientist**, remote, CA$140,700–$177,900. JEV 76 after the −5 unclear penalty. The posting says remote candidates "must be based in either Alberta, British Columbia or Ontario", so it is only viable if he relocates. https://www.linkedin.com/jobs/view/4496670712/
- **Cohere, Member of Technical Staff, Integration/RL Team (Research Engineer)**, Montreal / remote-friendly. JEV 65. LLM post-training is relevant, but it is engineering-heavy (distributed RL, "extremely strong software engineering"). https://www.linkedin.com/jobs/view/4288031340/
- **Morgan Stanley, Data Scientist (NLP Specialist)**, Montreal hybrid. JEV 65. Associate level, 6+ years of NLP, French and English required, no salary posted. https://www.linkedin.com/jobs/view/4489835411/
- **National Bank, Senior Data Scientist (Financial Crime)**, Montreal hybrid. JEV 54 (below the 60 cutoff). Requires fraud-domain experience. https://www.linkedin.com/jobs/view/4497744086/

## Screened out
- Bombardier "Analyst, Data Science & AI developer" (Dorval, Dec 7 alert): software/full-stack heavy (React, SAP S/4HANA integration), analyst level.
- McKesson 4497632719: the page is a "GenAI Enablement Specialist", not a DS role.
- Terminal/Latica Senior DS: contract, data-engineering/BI heavy. Roche Principal Scientist (protein engineering): Principal, biotech industry. Amii ML Resident: 12-month residency. RI-MUHC Research Associate: wet lab. Mila senior AI app developer: backend engineering.
- McGill/Mila NeuroGalaxy Research Associate: closed (deadline 2026-08-12). Valence Labs Greenhouse board shows "no current openings".
- Closed/rejected earlier and not reposted: Cortical Labs, Charles River Laval, Genentech Sr DS, Sensifai, TobogganLabs.

## Pipeline / email activity since Nov 24
- No replies or outreach from Valence/Recursion, Thales/Tesha, Innodata, Layer 6/TD or Altis Labs in Gmail since Nov 23.
