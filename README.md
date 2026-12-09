# Hi, I'm Nithya 👋

### Applied AI Engineer · Forward-Deployed · Agentic Systems

I build AI systems that check their own work: agents that verify outputs against sources, send uncertain cases to a person, and come with evaluations you can rerun. My background is in business analysis and analytics, so I start from the real workflow and measure whether the system actually helps.

### 🔥 Featured Projects

#### [Access Agent](https://github.com/sainithya-2001/access-agent) · [Live demo](https://access-agent-y65u.onrender.com)
*Python · FastAPI · Meta Muse Spark & SAM 3.1 · Gemini Nano (on-device) · Firebase AI Logic · Playwright · axe-core*

Makes course materials accessible for students with print disabilities: describes every figure, chart and table in a PDF, **verifies each description independently**, and sends only uncertain ones to disability-services staff with a plain-language reason.
- Independent describer, value reader and verifier, plus code checks for numbers, labels and comparisons; the verifier caught **5/5 planted errors with 0 false alarms**.
- Benchmarked over repeated runs plus a **held-out set committed before evaluation**; ~16% of figures routed to a human at ~13¢ per figure.
- Study Helper: answers questions with an on-device model first, and a grounding gate checks every sentence and number against the source; **0 network requests** in on-device evaluation runs.
- **0 axe-core violations** across the review screen, exported HTML and student views.

#### [Proof of Intent](https://github.com/sainithya-2001/agent-receipts) · [Live demo](https://agent-receipts-web.onrender.com)
*Python · FastAPI · Claude API (tool use) · MCP · PayPal Orders/Vault/Disputes · Next.js · SQLite*

The dispute layer for AI purchases: **prevent → record → resolve.**
- A pre-payment guard blocks purchases that break the buyer's confirmed limits before PayPal is called.
- Hash-chained receipts of intent, with the receipt hash **anchored in the PayPal order** so tampering is detectable.
- Adjudicator agent picks only among verdicts that code-derived facts allow, cites a retrieved policy rule, and files the response via PayPal's Disputes API.
- Ledger exposed as an **MCP server**; **286 automated tests** in CI; validated on real PayPal sandbox orders and disputes.

#### [EVENTWEFT](https://github.com/sainithya-2001/eventweft) · [Live demo](https://eventweft.vercel.app)
*Python · FastAPI · Next.js · TypeScript · PostgreSQL · MCP · Hypothesis*

Evidence-grounded incident investigation and cascading-consequence simulation, starting with the January 11, 2023 FAA NOTAM outage.
- Frozen model reproduces **80% of observed excess departure delay**; the backtest **rebuilds hash-identical** from a fresh clone.
- Every number is labelled (observed, modelled, attributed, residual) and every claim carries its source and quote.
- 11-tool read-only **MCP server** lets an agent query the investigation; a companion [Evidence Desk](https://github.com/sainithya-2001/eventweft-evidence-desk) proposes new evidence for human approval.

#### [Job Search Agent](https://github.com/sainithya-2001/job-search-agent)
*Python · Claude API · SQLite · Playwright · Docker · GitHub Actions*

- Searches **8,000+ postings daily across 119 job boards**; two-tier LLM ranking (Haiku → Sonnet) with human-in-the-loop review.
- Citation-verified resume tailoring; **0.68 rank correlation** with 30 human-labelled jobs; recall improved from **44% to 75%**.

#### [Text-to-SQL Assistant](https://github.com/sainithya-2001/text-to-sql-assistant)
*Python · Claude API · FAISS · DuckDB · sqlglot*

- Hybrid schema retrieval (FAISS + keyword), sqlglot safety checks, self-correcting retries.
- Business glossary that asks clarifying questions on ambiguous metrics; scored on a **60-question execution-accuracy eval**.

#### Also built
- **[Cabinet](https://github.com/sainithya-2001/cabinet-m1)** · [Play](https://cabinet-m1.vercel.app): real-time multiplayer social-deduction game (React, TypeScript, Supabase); server-authoritative state with versioned writes; 143 tests.
- **[RULESHIFT](https://github.com/sainithya-2001/ruleshift)**: Snap Spectacles AR Lens where you link objects with live-editable rules; Snap3D + Gemini object recognition; 414-check in-Lens test harness.

### 🛠️ Technical Stack
- **Languages:** Python, TypeScript, JavaScript, SQL
- **AI / LLM:** Claude API, Meta Model API, Gemini, tool-use agents, MCP, RAG (FAISS, BM25), evaluation design, guardrails
- **ML & Data:** PyTorch, TensorFlow, scikit-learn, XGBoost, Pandas, DuckDB, Snowflake, Tableau, Power BI
- **Backend & Web:** FastAPI, Next.js, React, PostgreSQL, Supabase, SQLite, REST APIs
- **Engineering:** Git, Docker, GitHub Actions, Playwright, pytest, Hypothesis, Vitest, Vercel, Render

### 🎓 Education
- **M.S. in Business Analytics & Project Management** (AI Concentration)
- **B.Tech in Electronics & Communication Engineering**

📍 Atlanta, GA · Open to relocation

[LinkedIn](https://www.linkedin.com/in/sainithya-r) · [GitHub](https://github.com/sainithya-2001)
