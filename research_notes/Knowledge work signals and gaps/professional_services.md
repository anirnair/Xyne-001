# AI agents and day-to-day knowledge work in professional services (legal, finance & accounting incl. finance ops, consulting), as of 15 Dec 2026

Labels used on every claim: **[Measured]** = operating or administrative data (billing data, NALP counts, court records, company financials); **[Survey]** = survey or self-report; **[Company claim]** = vendor or firm marketing, press release or executive statement; **[Reported]** = journalism that relies on unnamed or secondary sources; **[Anecdote]** = a single case or quote; **[Secondary/unverified]** = an aggregator or vendor blog whose original source I could not check. Dates are given so older (pre-mid-2026) items can be told apart. Unless noted, items are US-centric.

Access note: Reddit is blocked to my crawler, and I found no Hacker News threads with substantive practitioner discussion. Practitioner complaints and hacks therefore come from trade press, surveys and practitioner-written articles, not forums. This is a known gap.

---

## 1. Legal: what lawyers, paralegals and in-house counsel use agents for in late 2026, and what changed in billing, junior work, verification and collaboration

### Takeaway
By late 2026 generative AI is close to universal in law firms. The most widely deployed tool is still general-purpose Microsoft Copilot; Harvey, Legora and CoCounsel are deep inside large firms. "Agents" (multi-step workflows) shipped across all major vendors in 2026. The billable hour has not broken. Billed hours and rates both rose in 2026, while banks and in-house teams push for AI savings. Entry-level hiring has started to shrink. Fake-citation incidents reached a Big Law firm (Sullivan & Cromwell) and settled at hundreds of court decisions per quarter.

### Cited Findings

**Adoption and tool mix**
- ILTA 2026 Technology Survey (500+ member firms, 12 countries, ~140,000 lawyers; reported 14 Sep 2026): 94% of firms are using or exploring genAI, up from 80% a year earlier. "Using or exploring" rates: Microsoft 365 Copilot 76%, CoCounsel 44%, Claude 44%, Harvey 43%, Lexis+AI 26%, ChatGPT Enterprise 22%, Legora 16%. Only two products are fully deployed to at least half a firm's lawyers: Copilot (52% of firms) and Westlaw Advantage (50%). Top uses (73–79% of firms) are first drafts, meeting notes and summaries, legal research, and summarising long documents. **[Survey]** — [LawSites/LawNext](https://www.lawnext.com/2026/09/which-ai-product-is-most-popular-among-law-firms-findings-of-iltas-tech-survey-may-surprise-you.html)
- Firm size splits the market. At firms with 700+ lawyers: Copilot 88%, Harvey 84%, Claude 64%, Legora 47%, CoCounsel 43%. At firms under 50 lawyers: Copilot 59%, Claude 42%, CoCounsel 40%, Harvey 22%, Legora 6%. GenAI entered firms' list of top security challenges for the first time, at #2 behind user behaviour. **[Survey]** — [LawSites/LawNext](https://www.lawnext.com/2026/09/which-ai-product-is-most-popular-among-law-firms-findings-of-iltas-tech-survey-may-surprise-you.html); [ILTA](https://iltanet.org/resources/publications/surveys/ts26)
- Thomson Reuters Future of Professionals 2026 (n=1,816 across law, tax, audit, accounting, compliance, risk and trade; 62 countries; fielded Mar–Apr 2026; released 22 Jun 2026):
  - 74% use AI weekly, and 91% say their organisation falls short of what AI can deliver.
  - About one-third use AI their organisation hasn't sanctioned. This rises to 41% among those who say their organisation moves too slowly.
  - 41% lack access to "professional-grade" tools. 94% require verified, authoritative content and 90% need outputs they can explain and defend.
  - 35% say their organisation's AI ambitions aren't reflected in day-to-day work.
  - **[Survey]** — [Thomson Reuters press release](https://www.thomsonreuters.com/en/press-releases/2026/june/ai-is-ready-but-firms-are-not-how-falling-behind-on-ai-implementation-is-costing-clients-and-talent.html)
- Same TR study, client side: 78% of corporate clients call AI-enabled quality improvements very important or essential, but only 6% say most of their providers deliver them. 32% will reconsider provider relationships within 12 months, which TR sizes at about $143bn of US legal and accounting revenue "under active reconsideration". **[Survey; dollar figure is TR's own extrapolation]** — [Thomson Reuters](https://www.thomsonreuters.com/en/press-releases/2026/june/ai-is-ready-but-firms-are-not-how-falling-behind-on-ai-implementation-is-costing-clients-and-talent.html)
- Clio 2026 Solo & Small Firm report: 71% of solos and 75% of small firms use AI for legal work, but only about a third report revenue growth. **[Survey]** — [Clio press release](https://www.clio.com/about/press/2026-solo-small-firm-report/); [Law360](https://law360.com/pulse/articles/2473002)
- Deloitte survey of 121 senior in-house legal leaders (Apr–May 2026), as relayed by Modern Counsel: 61% of legal departments are in AI deployment phases and 10% say AI is fully embedded in daily work. **[Survey, secondary relay]** — [Modern Counsel, 3 Sep 2026](https://modern-counsel.com/2026/wall-street-wants-its-share-of-big-laws-ai-savings/)

**Vendors and agents in 2026** (all **[Company claim]** unless noted)
- **Harvey** raised $550m at a $15.5bn valuation on 9 Sep 2026, up from $8bn in Dec 2025, then added $50m. The Inference reports:
  - Revenue of roughly $400m and about 1,500 employees.
  - Harvey says it is used by 80% of the top-100 US firms (unverified).
  - Iberdrola is rolling it out to 300+ legal and tax professionals across dozens of jurisdictions.
  - [The Inference, 2 Oct 2026](https://theinference.org/article/harvey-sells-to-big-law-hires-22-of-its-lawyers-signs-iberdrola-for-300-seats)
- Harvey describes two kinds of agent. "Repeatable" agents follow structured steps, such as contract-review checklists. "Long-horizon" agents plan across many steps, such as memo drafting or diligence extraction. — [Harvey blog](https://harvey.ai/blog/two-types-of-legal-work-one-agentic-platform)
- Search snippets from Harvey's site also show an "Agent Builder" post dated 9 Mar 2026 and a claim that agents "inherit the context of your matters and projects, along with a memory of how you work". **[Company claim; I could not fetch the page to confirm]** — [Harvey agents page](https://www.harvey.ai/resources/videos/harvey-agents)
- **Legora** raised a $550m Series E at an $8.8bn valuation on 21 Oct 2026. It claims:
  - ARR above $200m: $1m→$100m in under 18 months, then the next $100m in under 6 months.
  - 140,000+ users and 2,400+ firms and legal teams in 80+ markets, including more than half of the AmLaw 50. The US is now its largest market.
  - In-house teams were more than 40% of new customers in Q3 2026, versus "a small fraction" a year earlier.
  - It pitches "the Legora aOS… the agentic operating system that lawyers and their agents work in", with products named Workflows, Tabular Review, Lists, Intake, Monitors and Editor.
  - On 14 Dec 2026 it announced a PERSUIT partnership adding a legal-ops agent plus market pricing data.
  - [Legora newsroom](https://legora.com/newsroom/legora-raises-550-million-series-e-at-8.8-billion-valuation-to-accelerate-growth)
- Earlier 2026 Legora round: a $550m Series D at $5.55bn (Mar 2026), extended to $600m at $5.6bn with Atlassian and NVentures (Apr 2026). — [TNW](https://thenextweb.com/news/legora-series-d-550m-legal-ai-us-expansion); [Tech.eu](https://tech.eu/2026/04/30/legora-extends-series-d-to-600m-with-backing-from-atlassian-and-nventures-reaching-56b-valuation/)
- **Thomson Reuters** made "next-generation" CoCounsel Legal generally available on 20 Aug 2026 as a "fully agentic" product, with an expanded CoCounsel Legal MCP connector to Claude. Greenberg Traurig announced deployment on 26 Aug 2026. Agentic tax and compliance workflows were announced on 17 Nov 2026 for rollout in 2027. — [TR Aug 2026 release](https://www.thomsonreuters.com/en/press-releases/2026/august/thomson-reuters-launches-next-generation-of-cocounsel-legal-the-ai-ecosystem-built-for-legal-professionals); [TR Nov 2026 release](https://www.thomsonreuters.com/en/press-releases/2026/november/thomson-reuters-brings-cocounsel-agentic-ai-to-the-tax-and-compliance-products-professionals-trust)
- **Client collaboration products.** Legora "Portal" is a white-label, client-facing workspace announced Nov 2025, with design partners including Linklaters, Cleary and Goodwin and GA slated for early 2026. Harvey "Shared Spaces" let firms, clients and co-counsel work together behind ethical walls; PwC reportedly piloted them on deal transactions. **[Secondary/unverified: vendor-comparison blogs]** — [Rework comparison](https://resources.rework.com/tools/ai-agents/harvey-vs-legora); [Layer3 Labs](https://www.layer3labs.io/comparisons/harvey-vs-legora)
- Legora reportedly moved its "Agent Pro" tier to consumption-based pricing in June 2026. **[Secondary/unverified]** — [SRA comparison](https://www.srahq.com/post/legora-vs-harvey-ai-what-us-law-firms-should-actually-know-in-2026)

**Billing: the billable hour bends but holds**
- Clio 2026 Legal Trends Report, Clio customer data as summarised by Above the Law (28 Oct 2026):
  - Average utilisation is projected at 42.2% for 2026, up from 39.1% in 2025. That would be the largest one-year jump in the report's history.
  - AI adopters bill about 8% more revenue per lawyer (~$1,772/month). Firms using AI for both legal and business work show +10% revenue and +6.5% billable hours.
  - Hourly-billing firms were least likely to say AI improved revenue; alternative-fee firms were most likely.
  - 57% of consumers say faster work should cost less, and 47% say AI reduces the value of legal services.
  - 59% of in-house counsel have not noticed any savings from their outside firms' AI use; 7% saw lower matter costs.
  - Clio's own caveats: data covers Clio customers only, the analysis is observational, and the 2026 figure is a projection from H1 data.
  - **[Measured (Clio platform data) + Survey]** — [Above the Law](https://abovethelaw.com/2026/10/clio-says-ai-is-boosting-billable-hours-maybe-i-was-wrong-or-maybe-not/)
- Citi Law Firm Group:
  - Billable hours rose 4.2% in H1 2026, against a long-run norm of 1.5–2%.
  - About half of 57 large firms say AI has already affected the billable hour, and three-quarters expect it to by 2028.
  - Associates use AI daily at two-thirds of firms.
  - **[Measured (Citi panel) + Survey]** — [Best Law Firms, 10 Nov 2026](https://www.bestlawfirms.com/articles/big-law-partner-hiring-first-year-classes-shrinking/8616)
- Rates keep rising:
  - The average associate rate at the largest US firms is ~$798/hour in 2026, 33% above 2023; partner rates are up 29% (FT, relayed). **[Measured (Persuit/FT), secondary relay]** — [Modern Counsel](https://modern-counsel.com/2026/wall-street-wants-its-share-of-big-laws-ai-savings/)
  - A Law.com survey of Am Law 100 firms (Aug 2026): firms name AI and innovation as their biggest expense category. ~70% say AI/innovation spend rose more than 5% through Q2, and more than a quarter expect a rise above 15% by year-end. Most report no change in client pushback on rate increases. A LawVision principal says steep rate rises are partly funding AI. **[Survey]** — [ABA Journal, 11 Aug 2026](https://www.abajournal.com/news/article/rising-ai-expenses-could-hinder-biglaw-performance-new-survey-shows)
- Client pushback from banks (FT reporting relayed 3 Sep 2026):
  - Citigroup asks bidding firms to quantify their AI savings.
  - Morgan Stanley plans more competitive tendering and alternative fee arrangements, including fixed fees. Its GC Eric Grossman said most external work would be tendered by end-2026.
  - Goldman is examining how AI efficiencies should show up in bills.
  - **[Reported]** — [Modern Counsel](https://modern-counsel.com/2026/wall-street-wants-its-share-of-big-laws-ai-savings/); [Data Phoenix](https://dataphoenix.info/news/wall-street-banks-demand-ai-legal-fee-cuts)
- Deloitte GC data (secondary relay): 85% of GCs expect AI to change law-firm pricing, yet 58% say their providers rarely or never raise AI benefits, only 4% have directly experienced a benefit, and 28% changed pricing structure because of AI. **[Survey, secondary relay; original not checked]** — [Frank.legal](https://frank.legal/newsroom/ai-in-legal-services-what-the-2026-data-says-about-cost)
- UK: the Law Society 2026 Financial Benchmarking survey found median fee income up 11.2%, the highest in 15+ years. **[Survey]** — [Modern Counsel](https://modern-counsel.com/2026/wall-street-wants-its-share-of-big-laws-ai-savings/)
- Vendor positioning: Legora says it "does not reduce billable hours" but reduces write-offs and non-billable time. Its blog also floats a markup model on agent-performed work. **[Company claim]** — [Legora blog](https://legora.com/blog/the-billable-hour-isnt-dying-but-ai-is-transforming-it)

**Junior associates and the pyramid**
- NALP data (via Reuters, 5 Aug 2026): firms with 500+ lawyers hired about 540 fewer entry-level associates from the class of 2025, a 7.5% drop and the first decline in more than a decade. The median number of summer-associate offers per firm fell to 4, an all-time low. NALP lists genAI as *one of several* factors, alongside the federal hiring freeze and public-interest funding cuts. **[Measured]** — [Best Law Firms](https://www.bestlawfirms.com/articles/big-law-partner-hiring-first-year-classes-shrinking/8616)
- Citi summer 2026 survey: two-thirds of 57 large firms expect fewer first-years in 2028 than in 2025. Lateral partner hiring hit a six-year high in Q1 2026. **[Survey]** — [Best Law Firms](https://www.bestlawfirms.com/articles/big-law-partner-hiring-first-year-classes-shrinking/8616)
- Cuts so far mostly land on non-lawyer staff. Baker McKenzie cut 600–1,000 business-services roles (research, knowledge management, secretarial, design) in Feb 2026; Clifford Chance cut UK business services ~10% (late 2025); Irwin Mitchell eliminated litigation-assistant roles. Legal-ops roles covering AI integration, output quality and audit trails are growing. US legal employment was ~1.24m in Jan 2026, a 10-year high. **[Reported/Measured]** — [TechTimes summarising FT, 19 Jul 2026](https://www.techtimes.com/articles/320986/20260719/ai-reshapes-entry-level-pipeline-across-law-finance-consulting.htm)
- Associates are moving to vendors. Per Firm Prospects, 46 Am Law 200 lawyers moved to AI companies in H1 2026 (40 associates, 15 took "legal engineer" titles). Harvey hired 22, Anthropic 8, OpenAI 5, Legora 5. That is small against ~16,000 total Am Law 200 moves. **[Measured]** — [The Inference](https://theinference.org/article/harvey-sells-to-big-law-hires-22-of-its-lawyers-signs-iberdrola-for-300-seats)
- Firms are formalising AI time:
  - Ropes & Gray first let first-years count up to 400 of 1,900 hours toward AI work, then (Oct 2026) let all associates count up to 100 hours of AI experimentation as billable.
  - Polsinelli (Mar 2026) made AI training mandatory but gave **no** billable credit for it.
  - **[Company claim/Reported]** — [ATL Oct 2026](https://abovethelaw.com/2026/10/biglaw-firm-will-pay-associates-to-be-bad-at-ai-for-a-while-100-hours-to-be-precise/); [ATL Mar 2026](https://abovethelaw.com/2026/03/ai-training-is-a-must-at-this-biglaw-firm-but-lawyers-wont-receive-any-billable-hours-for-it/)
- TR 2026 respondents: 48% fear a negative impact on how independent judgment develops. **[Survey]** — [TR report page](https://www.thomsonreuters.com/en/institute/future-of-professionals-2026/report)

**Verification and hallucinated-citation sanctions**
- Damien Charlotin's database had more than 1,400 cases by May 2026, about 90 a year earlier. Growth flattened to roughly 350–400 decisions a quarter. Example: the Alabama Supreme Court sanctioned an attorney in Apr 2026 who cited a nonexistent case "at the end of the very next sentence" after promising to stop. **[Measured (court decisions)]** — [Scientific American, 22 May 2026](https://www.scientificamerican.com/article/why-lawyers-keep-citing-fake-cases-invented-by-ai/); [Bloomberg Law op-ed, 23 Apr 2026](https://news.bloomberglaw.com/legal-ops-and-tech/sullivan-cromwell-legal-snafu-shreds-ais-hype-gautam-mukunda)
- **Sullivan & Cromwell** (Apr 2026) apologised to Chief Judge Martin Glenn (SDNY Bankruptcy, Prince Global Holdings) for filings with AI-generated wrong or fake citations. The co-head of restructuring said the firm's "comprehensive" AI policies and training were not followed and a secondary review also failed. This was the first prominent Big Law case. **[Reported/Measured]** — [Bloomberg Law](https://news.bloomberglaw.com/business-and-practice/sullivan-cromwell-apologizes-to-judge-for-ai-hallucinations); [Bloomberg Law op-ed](https://news.bloomberglaw.com/legal-ops-and-tech/sullivan-cromwell-legal-snafu-shreds-ais-hype-gautam-mukunda)
- One tracker counts 2,097 decisions by 30 Sep 2026, up from 719 in January. Other trackers report per-attorney fines reaching $15k at a federal appeals court, Ninth Circuit six-month suspensions, and Sixth Circuit sanctions (Mar 2026). Counts conflict across trackers. **[Secondary/unverified]** — [AdvoCentral tracker](https://www.advocentral.com/blog/ai-hallucination-sanctions-tracker); [PAICE](https://paice.substack.com/p/ai-hallucinated-citations-courts)
- Courts sanction the failure to verify, not AI use itself. Some courts amended rules in 2026 to require independent verification of every citation. **[Secondary]** — [GC.ai tracker](https://gc.ai/blog/ai-hallucination-legal-cases)
- Why it persists: "cognitive surrender" (Wharton), time pressure, and users checking less as models improve. Warnings help only modestly (Boston University study). **[Research cited in press]** — [Scientific American](https://www.scientificamerican.com/article/why-lawyers-keep-citing-fake-cases-invented-by-ai/)

**Complaints**
- Cost and ROI: 41% of firms name cost/ROI as a top concern (ILTA 2026). **[Survey]** — [The Inference](https://theinference.org/article/harvey-sells-to-big-law-hires-22-of-its-lawyers-signs-iberdrola-for-300-seats)
- Under the billable hour, AI is a "loss on investment" for hourly firms. Some of Clio's gains may reflect better time capture or a backlog of deferred work rather than lasting productivity. **[Practitioner opinion: Stephen Embry]** — [Above the Law](https://abovethelaw.com/2026/10/clio-says-ai-is-boosting-billable-hours-maybe-i-was-wrong-or-maybe-not/)
- Clients doubt the savings are passed on: 59% of in-house counsel see no savings (Clio), and only 4% of GCs report a benefit (Deloitte, secondary). See citations above.
- Other complaints: renewal uplifts of 10–25% without caps, partners paying for seats that associates use, and output that "degrades… on multi-step transactional work" and needs more review than marketing implies. **[Secondary/unverified: competitor-run blogs, unnamed sources]** — [Ragbase](https://ragbase.ai/blog/harvey-ai-problems-complaints-law-firms); [eesel](https://www.eesel.ai/blog/harvey-ai-pricing)
- Agent risk: limited logging, no reliable "kill switch", and unclear accountability when an intake agent sends a wrong client communication. **[Practitioner opinion, citing an MIT-led study]** — [Above the Law, 3 Mar 2026](https://abovethelaw.com/2026/03/autonomous-ai-in-law-firms-what-could-possibly-go-wrong/)

### Inferences
- **Then vs now (Dec 2025 → Dec 2026):** In late 2025 the norm was single-shot drafting, research and summarisation in a chat or assistant. In late 2026 every major vendor ships "agents" or "workflows" (Harvey Agent Builder, CoCounsel's agentic GA, Legora aOS). But reported uses are still dominated by drafts, summaries and research. The most fully deployed tool is general-purpose Copilot, so much day-to-day legal AI use still happens inside Outlook, Word and Teams rather than in matter-structured agent workflows.
- The economics are contradictory. Hours, rates and AI spend are all up, while clients (banks, in-house teams) increasingly demand a share of the savings. The pressure point is routine work (NDAs, diligence, standard filings) moving to fixed or capped fees, while complex work stays hourly.
- Junior impact shows first in hiring *volume* (fewer summer offers and first-years) and in non-lawyer staff cuts, not in associate layoffs.
- Verification is now a governance problem, not just individual carelessness. S&C had policies and a second review, and both failed. That suggests demand for structural verification (citation-checking steps built into the workflow and recorded on the matter) rather than training alone.
- In-house legal is the fastest-growing buyer segment (Legora's Q3 mix), and in-house teams are also the ones asking firms to show AI savings.

### Gaps
- No independent measurement of time saved per task or error rates for Harvey, Legora or CoCounsel agents. All capability claims are vendor-reported.
- Reddit and HN practitioner threads were not accessible, so the frequency of paralegal and associate complaints is unquantified.
- No reliable 2026 data on paralegal headcount or role change (only Irwin Mitchell's litigation assistants and Baker McKenzie's business services).
- The Clio 2026 Legal Trends press page returned 403. Figures come via Above the Law's summary.
- I could not confirm GA dates or adoption of Legora Portal and Harvey Shared Spaces (comparison blogs only), or Legora's consumption pricing.
- India legal: no evidence found.

---

## 2. Finance & accounting (close, reconciliation, AP/AR, FP&A, audit, payments-ops exceptions): what changed, where humans sit, what teams complain about

### Takeaway
Agent adoption in finance roughly doubled in a year: 24% to 41% of US organisations have finance agents (Zapier, Sep 2026). Adoption concentrates on extraction, coding, matching and drafting (AP coding, reconciliations, flux and variance commentary, audit-file drafting). Humans hold the approval gate before anything posts to the general ledger or is signed off. Trust is the binding constraint. Only 14% of mid-market CFOs fully trust AI-generated accounting data, 86% have seen hallucinated data, and "we'll trust it when we can audit it" is the dominant refrain. Capital flowed to AI-native ledgers and agents (Rillet, Basis, Rogo), and the Big Four are embedding agents in audit platforms while cutting graduate intake.

### Cited Findings

**Adoption, autonomy and the human approval gate**
- Zapier survey (n=513 US business leaders, 16–21 Sep 2026):
  - Finance-department use of AI agents is 41% in 2026, up from 24% in 2025. That is the largest jump of any function; finance had been the least likely function to use agents in 2025.
  - Organisations with agents in production went from 40% to 71%.
  - Only 30% say their agents complete more than 60% of assigned tasks without human intervention.
  - Top barriers: data privacy, security and compliance (27%) and accuracy and reliability (24%).
  - **[Survey]** — [CFO Dive, 17 Nov 2026](https://www.cfodive.com/news/finance-teams-ramp-agentic-ai-adoption-zapier-survey/874855/)
- Zapier's own CFO: month-end runs largely through an AI system, but "Nothing hits the general ledger ever without a human clicking approved." **[Anecdote/Company practice]** — [CFO Dive](https://www.cfodive.com/news/finance-teams-ramp-agentic-ai-adoption-zapier-survey/874855/)
- Maximor survey (100 CFOs at companies with $50m–$500m revenue; reported Feb 2026):
  - 79% say at least 25% of their accounting and finance workload is handled by agentic AI, and 28% say at least half.
  - 14% completely trust AI to deliver accurate data, 41% mostly trust it.
  - 86% have encountered inaccurate or hallucinated data.
  - About two-thirds say human oversight is extremely or very critical.
  - The report's line: "Finance leaders will trust AI when they can audit it."
  - **[Survey, vendor-commissioned]** — [Journal of Accountancy, 9 Feb 2026](https://www.journalofaccountancy.com/news/2026/feb/agentic-ai-is-handling-more-finance-work-but-can-cfos-trust-it/); see also [CFO Dive](https://www.cfodive.com/news/cfos-insist-human-oversight-ai-accounting-study-finds/810786/)
- The same JoA article cites a separate global study finding that nearly 40% of AI's promised productivity is lost to rework. **[Survey, secondary]** — [Journal of Accountancy](https://www.journalofaccountancy.com/news/2026/feb/agentic-ai-is-handling-more-finance-work-but-can-cfos-trust-it/)
- Accounting Seed (n=128 finance professionals): 63% are exploring AI tools, but only 16% have implemented AI in day-to-day accounting workflows. **[Survey]** — [Accounting Seed](https://www.accountingseed.com/resources/the-state-of-ai-in-accounting-2026/)
- Gartner, three surveys:
  - n=204, Mar 2026: 45% of finance AI investments lean toward productivity, 20% toward decision quality. **[Survey]** — [Gartner, 20 Jul 2026](https://www.gartner.com/en/newsroom/press-releases/2026-07-20-gartner-survey-shows-45-percent-of-cfos-say-their-ai-investments-lean-towwards-productivity-while-20-percent-say-these-investments-lean-towards-decision-quality)
  - n=160, Jan–Apr 2026: data extraction, AP/AR automation and report creation pay back within 9–10 months. **[Survey]** — [Gartner, 24 Sep 2026](https://www.gartner.com/en/newsroom/press-releases/2026-09-24-gartner-says-cfos-must-take-a-more-disciplined-approach)
  - Gartner's 2025 data (older): 84% of finance organisations implemented or planned AI, but only 7% report high impact. **[Survey, older]** — [Gartner, 8 Jun 2026](https://www.gartner.com/en/newsroom/press-releases/2026-06-08-gartner-says-cfos-need-structured-finance-ai-roadmaps)

**Vendors: where agents now sit in the stack** (all **[Company claim]**)
- **Ramp:**
  - AP agents launched Oct 2025 (older). They code invoices, check for fraud, recommend approvals and pay by card, drawing on contracts, email history, prior payments and POs. Ramp claims ~85% of fields are coded correctly on first pass and that early-access users had more than $1m of fraudulent invoices flagged in 90 days. — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2025/10/07/ramp-launches-accounts-payable-agents/170422/)
  - An accounting/bookkeeping agent followed in Feb 2026. — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2026/02/12/ramp-unveils-accounting-agent-to-streamline-bookkeeping/177952/)
  - Procurement agents launched 29 Apr 2026, which the CEO called a "first step toward a fully autonomous back office". — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2026/05/01/ramp-rolls-out-ai-agents-for-procurement/182627/)
- **Rillet** (AI-native general ledger) raised $100m at $1bn on 18 Aug 2026, led by ICONIQ: 600+ customers, ~40% outside tech; an EY alliance "with risk and controls built in"; partner to more than half of Accounting Today's top-20 CPA firms. It claims Mercor runs a business scaling past $2bn ARR with a three-person finance team (unverified). An investor says customers are "closing their books continuously". CEO: "Our message is not that we're coming after jobs." — [Fortune](https://fortune.com/2026/08/18/rillet-unicorn-1-billion-valuation-series-c-nicolas-kopp-accounting-ai/); [TNW](https://thenextweb.com/news/rillet-100m-series-c-1bn-accounting-ai)
- **Basis** (agents for accounting firms that work "hours at a time" on complex workflows) raised $100m at $1.15bn (Accel), Feb 2026. — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2026/02/24/basis-raises-100-million-to-deploy-ai-agents-for-accounting-firms/); [Bloomberg Tax](https://news.bgov.com/financial-accounting/ai-for-accounting-startup-basis-hits-1-15-billion-valuation)
- CPA Trendlines frames 2026 as a fight over where AI belongs: inside the system of record (Rillet), in agents working across existing systems, or in a new layer around the ERP (Oracle, SAP, Workday and NetSuite defending). **[Analyst framing]** — [CPA Trendlines, 24 Aug 2026](https://cpatrendlines.com/2026/08/24/rillets-raise-100-million-bets-on-fewer-accountants/)
- **Rogo** (investment-banking analyst agent "Felix"):
  - $160m Series D in Apr 2026 at ~$2bn, reportedly used at Rothschild, Jefferies, Lazard, Moelis and Nomura. **[Secondary/unverified]** — [BERI](https://www.beri.net/article/rogo-160m-series-d-investment-banking-ai-agents-2026)
  - A Bloomberg headline (18 Nov 2026) reports a "$3.75 billion valuation". — [Bloomberg Government](https://news.bgov.com/private-equity/ex-junior-bankers-ai-startup-leaps-to-3-75-billion-valuation)
  - The Information reports that Rogo's and Hebbia's revenue is rising "as Claude finance threat looms". **[Reported, paywalled]** — [Dealroom summary of The Information](https://dealroom.co/news/info-mvrieu-rogo-hebbia-revenue-rises-as-claude-finance-threat-looms/)
- **FP&A in Excel** (practitioner article, 5 Jun 2026): Claude, Copilot and ChatGPT all now work inside Excel. ChatGPT for Excel entered beta in Mar 2026 and Copilot's agent mode went GA in Apr 2026; Copilot "Finance agents" connect to ERPs for reconciliation and variance work. AI drafts variance commentary and the controller reviews it and adds the context the tool lacks. **[Practitioner/advisory]** — [James Moore & Co.](https://www.jmco.com/articles/daniel-shorstein/how-finance-teams-are-using-claude-copilot-and-chatgpt-inside-excel/)

**Audit (Big Four)**
- EY launched agentic AI in audit globally on 7 Apr 2026, inside EY Canvas, its global audit platform. Per EY, Canvas handles 160,000+ engagements and up to 1.4tn journal-entry lines a year. Agents were phased in:
  - research agents (2025);
  - project-management and admin agents (spring 2026);
  - drafting and review-support agents (summer 2026).

  Each of ~130,000 assurance staff is "the human in the loop" responsible for reviewing outputs. EY built agent audit trails of steps and logic, a chat interface for querying an agent's process, runtime monitoring, certification of agents, and an orchestrator that routes tasks. A UK partner said: "You can't delegate authority to an artificial intelligence." EY expects agents to support all end-to-end audit work by 2028. **[Company claim]** — [ICAEW, Sep 2026](https://www.icaew.com/insights/viewpoints-on-the-news/2026/sep-2026/how-ey-embedded-ai-agents-into-its-audit-operations); [EY press release](https://www.ey.com/en_ca/newsroom/2026/04/ey-launches-enterprise-scale-agentic-ai-to-redefine-the-audit-experience-for-the-ai-era)
- KPMG Workbench reportedly connects ~50 agents with ~1,000 in development, and PwC reportedly has 25,000 agents. **[Secondary/unverified]** — [Financial World](https://www.financial-world.org/news/news/financial/30088/deloitte-ey-pwc-and-kpmg-scale-ai-agents-across-audit-tax-and-consulting/)
- KPMG's global AI workforce lead: "We want juniors to become managers of agents." PwC's AI assurance leader: new joiners will be "almost instantaneously becoming reviewers and supervisors." **[Company statements]** — [TechTimes/FT](https://www.techtimes.com/articles/320986/20260719/ai-reshapes-entry-level-pipeline-across-law-finance-consulting.htm)
- Graduate intake:
  - PwC US planned to cut entry-level audit and assurance hiring 32–39% between 2025 and 2028, citing AI among the reasons (Business Insider, internal documents, 2025). **[Reported]** — [TechTimes/FT](https://www.techtimes.com/articles/320986/20260719/ai-reshapes-entry-level-pipeline-across-law-finance-consulting.htm)
  - UK 2025 graduate cuts: KPMG −29%, Deloitte −18%, EY −11%, PwC −6%. Figures conflict across outlets. **[Secondary]** — [BM Magazine](https://bmmagazine.co.uk/news/big-four-cut-graduate-jobs-ai/)
  - TR 2026: 49% of tax and audit firm professionals expect entry-level roles to shrink within 2–3 years. **[Survey]** — [TR tax & accounting report](https://www.thomsonreuters.com/en/institute/future-of-professionals-2026/report-tax-and-accounting)
- PwC UK (FY to Jun 2026): revenue −3% to £6.2bn, the first fall in at least a decade; headcount down more than 4,000 (~12%); average partner pay £935k. The article does **not** attribute the cuts to AI; it cites the Middle East slowdown. **[Measured]** — [Irish Times, 16 Sep 2026](https://www.irishtimes.com/business/2026/09/16/pwc-uk-revenues-slide-for-first-time-in-more-than-a-decade/)

**Payments operations and exception queues (incl. India)**
- **India:**
  - Razorpay launched "Agent Studio" on 12 Mar 2026 (FTX, Bengaluru), built on Anthropic's Claude SDK. Its agents cover cart recovery, chargeback and dispute handling, and settlement reconciliation. The reconciliation agent ingests bank statements, matches them to settlement reports and flags outstanding items for human review. For disputes, the agent checks payment status, the order platform (e.g. Shopify) and the logistics provider for proof of delivery. Pricing is token-based by task complexity. Razorpay processes about 1bn transactions a quarter. **[Company claim]** — [Business Today](https://www.businesstoday.in/latest/corporate/story/idea-is-to-evolve-razorpay-beyond-a-payments-provider-into-a-financial-operating-system-for-businesses-says-harshil-mathur-520358-2026-03-12); [India Gazette](http://www.indiagazette.com/news/278917512/world-first-platform-built-on-top-of-payments-razorpay-ceo-harshil-mathur-on-ai-agent-studio-for-autonomous-operational-tasks)
  - Razorpay and NPCI announced an agentic payments pilot on Claude (UPI Reserve Pay) on 20 Feb 2026 with Zomato, Swiggy and Zepto. A payments CLI for finance-team reconciliation followed in May 2026. **[Company claim]** — [Razorpay newsroom](https://razorpay.com/newsroom/razorpay-brings-payment-command-line-interface-to-india-built-for-developers-and-the-ai-agent-era/)
  - India GCCs: hiring projected at 510,452 roles in 2026, with 64% of new roles requiring AI, data or automation skills. Finance & accounting is 6% of GCC hiring and BFSI ops & shared services 9%. Shared-services work is described as shifting "from processing to exception handling and control", with some roles "not backfilled but shared between existing employees and agents". **[Industry report/Reported]** — [Business Today, 1 Jul 2026](https://www.businesstoday.in/jobs/story/at-5-1-lakh-jobs-indias-global-capability-centre-hiring-boom-scales-new-peak-540328-2026-07-01); [Business Standard, Jul 2026](https://www.business-standard.com/technology/tech-news/gccs-struggle-to-go-beyond-cost-arbitrage-in-ai-era-shows-data-126071401063_1.html) (page 403 for me; detail from search summary)
- Bank case study (vendor, 3 Jul 2026): before AI, teams lost about 3 hours a day each to manual reconciliation of failed ISO 20022 messages. Agents now check failures against downstream databases, identify exception causes, trigger resubmissions and alert ops staff. **[Company claim (Cognizant)]** — [Cognizant](https://www.cognizant.com/us/en/insights/insights-blog/ai-agents-for-iso-20022-reconciliation-challenges)
- Outsourced F&A: HFS's 2026 "F&A Services-as-Software" report says about 50% of F&A work is now under non-FTE commercial models (subscriptions, outcomes). **[Analyst, relayed by vendor Genpact]** — [Genpact/HFS](https://www.genpact.com/insight/hfs-research-names-genpact-a-market-leader-in-F-A-services-as-software)

**Complaints**
- Trust and accuracy: 86% have hit hallucinated data, and only 14% fully trust it (Maximor). Accuracy is a top barrier for 24% (Zapier). See citations above.
- Auditability: auditors increasingly ask for a step-by-step reasoning trace per autonomous decision, a data snapshot locked at cutoff, and stored drafts with model version. **[Secondary/vendor guidance]** — [Rework](https://resources.rework.com/tools/ai-agents/best-ai-agents-for-accounting-2026)
- A frequently cited control finding: AI touching ERP data through a shared service account, with no record of which finance employee initiated the work. **[Company claim (Kognitos)]** — [Kognitos](https://www.kognitos.com/blog/sox-auditor-questions-ai-automation/)
- Specific failure modes: an agent "clearing" a stale reconciling item with a plug entry, which becomes an audit finding. **[Secondary]** — [Rework](https://resources.rework.com/tools/ai-agents/best-ai-agents-for-accounting-2026)
- Cost overruns: agent API calls running ~600 per client per month against 80 modelled. **[Secondary/vendor]** — [Enterprise DNA](https://enterprisedna.co/resources/insights/accounting-ai-agent-api-traffic-costs/)
- Data privacy, security and compliance is the #1 barrier (27%, Zapier). FP&A advisers say client records, employee data and credentials should never go into the tools, and that free-tier defaults differ from enterprise plans. — [CFO Dive](https://www.cfodive.com/news/finance-teams-ramp-agentic-ai-adoption-zapier-survey/874855/); [James Moore & Co.](https://www.jmco.com/articles/daniel-shorstein/how-finance-teams-are-using-claude-copilot-and-chatgpt-inside-excel/)
- Value vs activity: Gartner repeatedly warns CFOs against "mistaking finance AI deployment for value creation" (May 2026). — [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-28-gartner-says-cfos-must-stop-mistaking-finance-ai-deployment-for-value-creation)

### Inferences
- **Then vs now:** A year ago, finance agents were early access (Ramp's AP agents, Oct 2025) and finance was the laggard function. By late 2026 agents are in production at about two-fifths of US finance departments. The shape of the work moved from "people do, software records" to "agents prepare, people approve exceptions and sign off". The approval click before a GL posting and the auditor's review are the fixed human checkpoints.
- Finance agents are most credible where the work is already an *owned record with a status*: an invoice, a reconciliation line, a journal entry, a failed payment message, an audit engagement in Canvas. Vendors that sit inside the ledger or audit platform (Rillet, EY Canvas) say auditability is a by-product. Chat-in-Excel tools leave the audit trail to the human.
- The trust gap is about provenance, not raw accuracy. CFOs say they'll trust AI "when they can audit it", and EY built query-the-agent interfaces and step logs. Explaining an agent's decision to an external auditor is the product gap most often named.
- Junior accounting work is being compressed at entry level (PwC US −32–39% planned; UK cuts), while firms rename the remaining junior role "reviewer" or "manager of agents". India GCC finance ops show the same pattern: processing moves to agents, humans keep exceptions and controls.

### Gaps
- No independent, measured close-time or reconciliation-accuracy data. All "10-day to 3-day close" figures are vendor marketing.
- No direct auditor or regulator (PCAOB/FRC) guidance on agent-prepared work was found. A vendor claim that PCAOB amendments take effect for fiscal years starting on or after 15 Dec 2026 is unverified.
- Brex, Numeric, Concourse, Intuit and Hebbia 2026 specifics were not researched in depth (time limits). The Numeric round was not found.
- Payments-ops exception-queue metrics (dispute win rates, exception clearance times) from banks or fintechs: none independent. Razorpay accuracy and adoption are unverified.
- AR and collections agents: little 2026-specific evidence found.

---

## 3. Consulting and professional services: pyramid, pricing, junior work, reported 2026 cuts

### Takeaway
Consulting's 2026 story is a pyramid narrowing at the base and in support functions while client-facing roles grow. McKinsey's "25 squared": client-facing roles +25%, non-client-facing −25%, with ~25,000 agents alongside ~40,000 people. Pricing is shifting slowly toward outcome-linked and productised fees: about a quarter of McKinsey fees are outcome-based, and Big Four outsourcing moves to "services-as-software". Firms are redesigning junior roles around supervising AI, including AI-based interviews, rather than eliminating them outright. Evidence on hard 2026 junior-headcount cuts at MBB is thin and conflicting.

### Cited Findings
- **McKinsey** (CEO Bob Sternfels at CES, Jan 2026):
  - 40,000 humans and 25,000 AI agents, up from a few thousand agents about 18 months earlier. He expects roughly as many agents as humans by end-2026.
  - Client-facing roles are up ~25%; non-client-facing roles are down ~25% while their output rose ~10%.
  - AI saved 1.5m hours of search and synthesis in 2025, and consultants are "moving up the stack".
  - **[Company claim]** — [Business Insider via Yahoo, 7 Jan 2026](https://finance.yahoo.com/news/mckinseys-ceo-breaks-down-ai-100301404.html)
- McKinsey leadership discussed cutting ~10% of non-client-facing staff ("a few thousand") over 18–24 months while still hiring consultants. **[Reported, Bloomberg Dec 2025 (older)]** — [Bloomberg Law](https://news.bloomberglaw.com/daily-labor-report/mckinsey-bosses-plot-thousands-of-job-cuts-with-fees-under-fire)
- Hiring signals conflict. One outlet reports McKinsey increasing North American graduate hiring 12% for 2026; another claims a 3,000–4,000 cut. **[Secondary, conflicting]** — [TechTimes](https://www.techtimes.com/articles/320986/20260719/ai-reshapes-entry-level-pipeline-across-law-finance-consulting.htm); [Outsource Accelerator](https://news.outsourceaccelerator.com/mckinsey-layoffs-ai-consulting/)
- Recruiting is changing. Since Jan 2026, McKinsey business-analyst final-round candidates in a pilot use Lilli to analyse a case, and are assessed on prompting, output evaluation and judgment. BCG is developing an AI interview component (summer 2026), and Bain reportedly plans one. **[Reported]** — [TechTimes/FT](https://www.techtimes.com/articles/320986/20260719/ai-reshapes-entry-level-pipeline-across-law-finance-consulting.htm)
- MBB froze starting salaries for a third consecutive year. **[Reported, FT via Slashdot, Dec 2025]** — [Slashdot](https://tech.slashdot.org/story/25/12/01/1241232/top-consultancies-freeze-starting-salaries-as-ai-threatens-pyramid-model)
- **Pricing:**
  - About a quarter of McKinsey's global fees are outcome-based (UK MP Michael Birshan, Nov 2025). **[Company statement, older]** — [TheStreet via Yahoo, 26 May 2026](https://finance.yahoo.com/sectors/technology/articles/ai-forcing-mckinsey-bcg-bain-093300265.html)
  - BCG's CEO guided AI work to ~40% of 2026 revenue (from ~20% in 2024).
  - Bain's AI and tech-enabled revenue is ~30% of consulting, with a 50% target. **[Company claims, relayed]** — [TheStreet via Yahoo](https://finance.yahoo.com/sectors/technology/articles/ai-forcing-mckinsey-bcg-bain-093300265.html)
  - EY's Tushar Sharma described "service-as-a-software", where clients pay for results rather than hours. **[Company statement, relayed]** — same source
  - KPMG's consulting head says clients want outcomes "but still compare hourly rates". **[Company statement]** — [MarketScale](https://www.marketscale.com/industries/business-services/kpmg-consulting-head-says-clients-want-outcomes-but-still-compare-hourly-rates.md)
  - Consultancy.uk (Mar 2026) describes productised advisory with subscription and per-query fees as an emerging model. **[Trade press]** — [Consultancy.uk](https://www.consultancy.uk/news/43610/the-future-of-consulting-from-billing-by-the-hour-to-productised-advisory)
- McKinsey's Lilli handles over 500,000 prompts a month, with consultants reporting up to 30% time savings on knowledge work. **[Company claim via Hunt Scanlon]** — [TheStreet via Yahoo](https://finance.yahoo.com/sectors/technology/articles/ai-forcing-mckinsey-bcg-bain-093300265.html)
- About 150 former MBB consultants were contracted to train AI models on entry-level consulting tasks. **[Reported, Bloomberg Oct 2025 (older)]** — same source
- **Accenture** (older, Sep 2025): an $865m restructuring and ~11,000+ exits; staff "we cannot reskill will be exited", while the firm guided to headcount growth in FY2026. **[Measured/Company statement]** — [Yahoo/Fortune](https://finance.yahoo.com/news/accenture-cutting-staff-cant-retrain-063900475.html)
- **PwC:**
  - Global headcount fell 5,600 to ~364,000 in FY2025 (older), the first fall since 2010, and the firm dropped its 100k-hire target. **[Measured]** — [City AM](https://www.cityam.com/pwc-shrinks-global-headcount-amid-1-5bn-ai-drive/)
  - PwC UK fell more than 4,000 (~12%) in FY2026, not explicitly attributed to AI. **[Measured]** — [Irish Times](https://www.irishtimes.com/business/2026/09/16/pwc-uk-revenues-slide-for-first-time-in-more-than-a-decade/)
  - PwC planned an overhaul of its global consulting business (Apr 2026). **[Reported]** — [Irish Times](https://www.irishtimes.com/business/2026/04/15/pwc-plans-overhaul-of-global-consulting-business/)
- **Quality failures as precedent** (older, 2025): Deloitte Australia partially refunded an A$440k government report that contained fabricated references produced with GPT-4o. An outside academic found the errors, not Deloitte's controls. A Deloitte report for a Canadian province (~CA$1.6m) was also found to contain likely AI-generated errors. **[Measured/Reported]** — [Fortune](https://fortune.com/2025/10/07/deloitte-ai-australia-government-report-hallucinations-technology-290000-refund/); [Fortune](https://fortune.com/2025/11/25/deloitte-caught-fabricated-ai-generated-research-million-dollar-report-canada-government/)
- **AI-enabled roll-ups** of services firms:
  - General Catalyst's model pairs AI with acquiring service businesses; its Accrual raised $75m (Feb 2026) for accounting-firm prep and review workflows. **[Company claim]** — [General Catalyst](https://www.generalcatalyst.com/stories/the-future-of-services); [Accounting Today](https://www.accountingtoday.com/articles/general-catalyst-backed-startup-raises-75m-to-bring-ai-to-accounting)
  - Thrive-backed Crete plans a $500m accounting roll-up. **[Reported]** — [AOL/Reuters](https://www.aol.com/news/thrive-backed-accounting-firm-crete-130200514.html)
  - Skeptics note that roll-up returns are untested. — [TechCrunch](https://techcrunch.com/2025/09/28/the-ai-services-transformation-may-be-harder-than-vcs-think/)
- FT analysis (Jul 2026): law, consulting and banking firms are redesigning junior roles around AI rather than simply cutting them. AI absorbs an estimated 60–70% of junior time (review, research synthesis, modelling, first drafts), and juniors are expected to direct AI, check output and communicate findings. MIT's Andrew McAfee asks how juniors will learn "except via on-the-job learning". **[Reported analysis + expert opinion]** — [TechTimes/FT](https://www.techtimes.com/articles/320986/20260719/ai-reshapes-entry-level-pipeline-across-law-finance-consulting.htm)

### Inferences
- **Then vs now:** In late 2025 the consulting AI story was internal knowledge assistants (Lilli) plus headline restructurings (Accenture, the McKinsey support-function plan). In 2026 firms count agents as part of the workforce, test AI fluency in recruiting, and report revenue mix by "AI work". Pricing change is real but partial: about a quarter of McKinsey's fees are outcome-based, and Big Four outsourcing is moving to non-FTE models, but hourly comparison persists.
- The pyramid is becoming more of a "diamond": fewer support staff and fewer pure-production juniors, more mid-level client-facing people supervising agents. This mirrors law (business-services cuts, fewer first-years) and audit (graduate cuts, "managers of agents").
- Consulting deliverables carry the same verification risk as legal briefs (the Deloitte refunds). Outcome-based fees raise the stakes of unverified agent output, because the firm bears more performance risk.

### Gaps
- No verified 2026 headcount data for McKinsey, BCG or Bain junior classes. Reports conflict.
- No 2026 data on how outcome-based contracts are structured or measured, or on client satisfaction with them.
- Smaller consultancies and boutiques: no concrete 2026 evidence found.
- India IT services and consulting (TCS, Infosys, Wipro) workforce changes from agents were not researched in depth.

---

## 4. Where work "lives" (chat thread, document, ticket/case, matter file, system-of-record record), and whether record-centred work suits agents better than chat

### Takeaway
The evidence is directional, not experimental. In every domain the 2026 product move is from chat toward agents embedded in an owned object: the matter (Harvey and Legora workspaces, matter context), the engagement file (EY Canvas), the ledger or transaction record (Rillet, Ramp, Razorpay), the exception ticket (ISO 20022 failed messages). The strongest human controls also attach to records: approval before a GL posting, reviewer sign-off per audit step. Meanwhile much real usage is still in general chat or assistants (Copilot is the #1 legal tool, and a third of professionals use unsanctioned AI). That use outside the record is where verification failures and audit gaps cluster. I found no controlled study directly comparing record-centred and chat-based agent use.

### Cited Findings
- **Chat or assistant use is still dominant.** Copilot is the most-used and most fully deployed legal AI (76% using or exploring; 52% fully deployed), ahead of matter-centric tools. **[Survey]** — [LawSites](https://www.lawnext.com/2026/09/which-ai-product-is-most-popular-among-law-firms-findings-of-iltas-tech-survey-may-surprise-you.html)
- **Shadow use outside systems:** about one-third of professionals use unsanctioned AI, and 35% say AI ambitions aren't reflected in day-to-day work. **[Survey]** — [Thomson Reuters](https://www.thomsonreuters.com/en/press-releases/2026/june/ai-is-ready-but-firms-are-not-how-falling-behind-on-ai-implementation-is-costing-clients-and-talent.html)
- **Matter-centric legal agents.** Harvey claims its agents inherit matter and project context and keep a memory of how the user works **[Company claim, snippet only]** — [Harvey](https://www.harvey.ai/resources/videos/harvey-agents). Legora positions an "agentic operating system that lawyers and their agents work in", with intake, monitors and workflows **[Company claim]** — [Legora](https://legora.com/newsroom/legora-raises-550-million-series-e-at-8.8-billion-valuation-to-accelerate-growth). Shared, client-facing matter spaces (Portal, Shared Spaces) are the collaboration answer **[Secondary]** — [Rework](https://resources.rework.com/tools/ai-agents/harvey-vs-legora)
- **Engagement-centric audit.** EY's agents run inside the audit-engagement platform. An orchestrator routes tasks, each agent accesses only the data and tools its task needs, every step is logged, and the auditor can query the agent. **[Company claim]** — [ICAEW](https://www.icaew.com/insights/viewpoints-on-the-news/2026/sep-2026/how-ey-embedded-ai-agents-into-its-audit-operations)
- **Record-centric finance.**
  - Approvals attach to the GL posting ("nothing hits the general ledger without a human clicking approved"). **[Anecdote]** — [CFO Dive](https://www.cfodive.com/news/finance-teams-ramp-agentic-ai-adoption-zapier-survey/874855/)
  - Rillet claims agents inside the ledger give a "complete audit trail". **[Company claim]** — [Fortune](https://fortune.com/2026/08/18/rillet-unicorn-1-billion-valuation-series-c-nicolas-kopp-accounting-ai/)
  - The industry debate is explicitly about whether AI belongs inside the system of record, across systems, or in a layer around them. **[Analyst framing]** — [CPA Trendlines](https://cpatrendlines.com/2026/08/24/rillets-raise-100-million-bets-on-fewer-accountants/)
- **Exception queues as the unit of work.** The Razorpay reconciliation agent flags outstanding items for humans **[Company claim]** — [India Gazette](http://www.indiagazette.com/news/278917512/world-first-platform-built-on-top-of-payments-razorpay-ceo-harshil-mathur-on-ai-agent-studio-for-autonomous-operational-tasks). The bank ISO 20022 agent detects failed messages, triggers resubmission and alerts ops **[Company claim]** — [Cognizant](https://www.cognizant.com/us/en/insights/insights-blog/ai-agents-for-iso-20022-reconciliation-challenges)
- **Why chat-only struggles (older, 2025).** MIT NANDA's "GenAI Divide" attributes most failed enterprise pilots to tools that don't retain context, adapt or learn, and to poor workflow integration. It singles out ChatGPT-style tools: "it forgets context, doesn't learn, and can't evolve." Its methodology is interview-based and preliminary. **[Survey/interviews, Jul–Aug 2025]** — [Fortune via Yahoo](https://finance.yahoo.com/news/mit-report-95-generative-ai-105412686.html); [Virtualization Review](https://virtualizationreview.com/articles/2025/08/19/mit-report-finds-most-ai-business-investments-fail-reveals-genai-divide.aspx)
- **Governance attaches to records.** Courts and auditors ask to *reconstruct* who did what from which inputs. Guidance says if an AI decision produced a journal entry, the audit trail must link the two. **[Secondary/vendor]** — [Kognitos](https://www.kognitos.com/blog/ai-audit-trail-requirements-2026-checklist/). The Above the Law agent-risk piece: "if you cannot reconstruct the sequence of actions, you cannot defend them or correct them." **[Practitioner opinion]** — [Above the Law](https://abovethelaw.com/2026/03/autonomous-ai-in-law-firms-what-could-possibly-go-wrong/)

### Inferences
- The S&C failure (policy plus secondary review both missed fake cites) and the Deloitte refunds both happened in document-and-chat workflows, where verification is a human habit rather than a recorded step on the matter. Record-centred designs (EY's step logs and reviewer per output; the GL approval gate) make verification and accountability structural. This is the main argument that owned objects (status, owner, approvals) suit agents better than chat threads. It is supported by the direction of every major vendor and Big Four platform, but **not** by a head-to-head study.
- Practitioners still default to chat because it is where they already are (Outlook, Word, Excel, Copilot). The open design problem is linking chat-style interaction to a durable record: the matter, engagement, journal entry or exception ticket that carries status, owner, approvals and evidence.
- Multi-party work (client and firm, auditor and client, co-counsel) is where chat breaks down most. That is why Portal and Shared Spaces style products, and auditors' demands for evidence, are converging on shared, permissioned records.

### Gaps
- No controlled or comparative study (2025–2026) measuring outcomes of agent work organised around cases or records versus chat threads. The claim rests on vendor architecture and governance logic.
- No usage telemetry was found showing what share of professional AI interactions happen inside matter or record tools versus general chat.

---

## 5. Hacks and workarounds practitioners use

### Takeaway
Workarounds cluster in four groups: (1) verification checklists and second-review steps, sometimes with dedicated citation checkers; (2) shared prompt libraries and templates with built-in guardrails; (3) using Excel or tabular grids as the control surface for agents (threshold flags, cell references, tabular review); (4) organisational hacks such as billable credit for AI time, embedded "legal engineers", and individuals bringing their own unsanctioned tools.

### Cited Findings
- **Verification checklists.** Clio publishes a legal AI QC checklist tied to ABA Model Rule 1.1 and Formal Opinion 512: whoever owns a task owns verification of its AI output. Many firms lack a written policy. **[Vendor guidance]** — [Clio](https://www.clio.com/resources/ai-for-lawyers/verify-legal-ai-output/)
- **Mandatory QA rule:** no AI-touched document leaves the firm without verified citations and attorney sign-off. Shared prompt libraries and template repositories set common prompting standards. **[Vendor guidance]** — [Spellbook](https://spellbook.com/learn/prompting-best-practices-for-lawyers)
- **Guardrails written into every prompt:** forbid fabricated citations, require pinpoint cites, ask the model to flag uncertainty. — [Thomson Reuters Institute](https://www.thomsonreuters.com/en/institute/articles/ai-generated-legal-work)
- **An ABA book on prompting** has chapters on building a prompt library and integrating it with document-management systems. — [ABA TOC](https://www.americanbar.org/content/dam/aba-cms-dotorg/products/inv/book/458897109/5110861_TOC.pdf)
- **Dedicated citation checkers.** Charlotin built "Pelaikan", an AI reference checker. Courts in some jurisdictions now require verification of every citation. — [Scientific American](https://www.scientificamerican.com/article/why-lawyers-keep-citing-fake-cases-invented-by-ai/); [GC.ai](https://gc.ai/blog/ai-hallucination-legal-cases)
- **Governance in practice.** Among firms with agentic deployments, 68% document human-in-the-loop boundaries in policy, and an audit trail is maintained at 76% of Am Law 50 firms vs 61% of Am Law 51–200. In a separate n=214 survey, nearly 4 in 10 organisations lack a written policy requiring attorney review of AI output. **[Survey by a commercial research outfit; treat cautiously]** — [The Legal Stack (task boundaries)](https://www.thelegalstack.org/research/the-legal-ai-agentic-task-boundary-report-2026-what-law); [The Legal Stack (supervision gap)](https://www.thelegalstack.org/research/the-legal-ai-supervision-gap-report-2026-how-law-firms-and)
- **Excel as the control panel (FP&A and controllers):**
  - ask for variance flags above a threshold and write commentary only for the items that pass;
  - require cell-level references with each formula fix so reviewers can check each change;
  - carry context from workbook to memo or deck in Claude rather than re-explaining;
  - classify data before use (what's safe, what needs caution, what never goes in).
  - **[Practitioner]** — [James Moore & Co.](https://www.jmco.com/articles/daniel-shorstein/how-finance-teams-are-using-claude-copilot-and-chatgpt-inside-excel/)
- **Spreadsheet-like grids in legal and finance products.** Legora "Tabular Review" and "Lists" turn a document set into rows the agent fills and the lawyer checks. **[Company product names]** — [Legora](https://legora.com/newsroom/legora-raises-550-million-series-e-at-8.8-billion-valuation-to-accelerate-growth)
- **Auditor-facing tactics:** lock the data snapshot at cutoff, store every AI draft with timestamp and model version, and involve auditors in the pilot before year-end. **[Secondary/vendor guidance]** — [Rework](https://resources.rework.com/tools/ai-agents/best-ai-agents-for-accounting-2026)
- **Start in rules-based, verifiable areas.** Zapier's CFO says accounting is a good starting point because outputs can be verified. **[Anecdote]** — [CFO Dive](https://www.cfodive.com/news/finance-teams-ramp-agentic-ai-adoption-zapier-survey/874855/)
- **Organisational hacks:**
  - Ropes & Gray counts AI experimentation as billable (up to 100 hours for all associates). — [ATL](https://abovethelaw.com/2026/10/biglaw-firm-will-pay-associates-to-be-bad-at-ai-for-a-while-100-hours-to-be-precise/)
  - Vendors embed paid "legal engineers" in client firms; Harvey began certifying its own legal engineers in Aug 2026. — [The Inference](https://theinference.org/article/harvey-sells-to-big-law-hires-22-of-its-lawyers-signs-iberdrola-for-300-seats)
  - Shadow AI: a third of professionals use unsanctioned tools, 41% where the organisation is slow. — [Thomson Reuters](https://www.thomsonreuters.com/en/press-releases/2026/june/ai-is-ready-but-firms-are-not-how-falling-behind-on-ai-implementation-is-costing-clients-and-talent.html)
- **Input via inbox and statements.** Ramp's AP agents read email history and vendor contracts. Razorpay's reconciliation agent works from uploaded bank statements. **[Company claim]** — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2025/10/07/ramp-launches-accounts-payable-agents/170422/); [India Gazette](http://www.indiagazette.com/news/278917512/world-first-platform-built-on-top-of-payments-razorpay-ceo-harshil-mathur-on-ai-agent-studio-for-autonomous-operational-tasks)

### Inferences
- Most hacks re-create, by hand, features missing from the tools: a verification step, a reviewer, a record of inputs and versions, a permission boundary. Prompt libraries and checklists are coordination substitutes for shared, versioned workflows.
- Excel and tabular grids are popular control surfaces because each row is a checkable unit with an owner and a status: a lightweight case or record.

### Gaps
- No first-hand forum evidence (Reddit or HN blocked or empty) on "email-forwarding to agents", spreadsheets as agent control panels, or shared Claude/ChatGPT projects as team workspaces. These practices are plausible but **not evidenced** here beyond vendor features.
- No survey quantifies how many firms use formal prompt libraries or verification checklists.

---

## 6. Gaps practitioners, analysts and investors name in current products

### Takeaway
The named gaps are consistent across domains:
- reconstructable audit trails tied to an accountable person;
- permissioned approvals and checkpoints for agent actions, plus a kill switch;
- verification built into the workflow rather than left to habit;
- client and multi-party collaboration and value-sharing (clients don't see savings);
- training and apprenticeship for juniors;
- cost, ROI and access to professional-grade tools.

Model quality is rarely named as the primary blocker any more.

### Cited Findings
- **Audit trail and accountability.**
  - "Finance leaders will trust AI when they can audit it"; "verifiable, traceable, and explainable outputs are non-negotiable." **[Survey report]** — [Journal of Accountancy](https://www.journalofaccountancy.com/news/2026/feb/agentic-ai-is-handling-more-finance-work-but-can-cfos-trust-it/)
  - Agent logs often can't say which person is accountable for an action. **[Vendor opinion]** — [Kiteworks](https://www.kiteworks.com/cybersecurity-risk-management/ai-agents-governance-law-firms/)
  - 90% of professionals need outputs they can explain and defend. **[Survey]** — [Thomson Reuters](https://www.thomsonreuters.com/en/press-releases/2026/june/ai-is-ready-but-firms-are-not-how-falling-behind-on-ai-implementation-is-costing-clients-and-talent.html)
- **Permissions, approvals, stop controls.**
  - "Most law firms have no permission model, no approval workflow, and no audit trail capable of governing software that acts on their behalf." **[Vendor blog opinion]** — [LawAccounting](https://lawaccounting.com/resources/blog/agentic-legal-ai-2026-permissions-guardrails-law-firm-system-of-record)
  - An MIT-led study finds many agent systems lack monitoring, disclosure and reliable stop controls; vendors publish little on how agents are constrained. **[Research via practitioner article]** — [Above the Law](https://abovethelaw.com/2026/03/autonomous-ai-in-law-firms-what-could-possibly-go-wrong/)
  - Agents are often set up to share matter files without a confirmation step. **[Vendor opinion]** — [Kiteworks](https://www.kiteworks.com/cybersecurity-risk-management/ai-agents-governance-law-firms/)
- **Handoff and autonomy limits.** Only 30% of agent users say agents finish more than 60% of tasks without a human, so most work is a human–agent handoff. **[Survey]** — [CFO Dive](https://www.cfodive.com/news/finance-teams-ramp-agentic-ai-adoption-zapier-survey/874855/). About 40% of promised AI productivity is lost to rework. **[Survey, secondary]** — [Journal of Accountancy](https://www.journalofaccountancy.com/news/2026/feb/agentic-ai-is-handling-more-finance-work-but-can-cfos-trust-it/)
- **Verification at scale.** S&C's policies and secondary review both failed. **[Reported]** — [Bloomberg Law](https://news.bloomberglaw.com/legal-ops-and-tech/sullivan-cromwell-legal-snafu-shreds-ais-hype-gautam-mukunda). Decisions have plateaued at roughly 350–400 a quarter rather than falling. **[Measured]** — [Scientific American](https://www.scientificamerican.com/article/why-lawyers-keep-citing-fake-cases-invented-by-ai/)
- **Client collaboration and value sharing.**
  - Only 6% of corporate clients say most providers deliver AI-enabled quality improvements. **[Survey]** — [Thomson Reuters](https://www.thomsonreuters.com/en/press-releases/2026/june/ai-is-ready-but-firms-are-not-how-falling-behind-on-ai-implementation-is-costing-clients-and-talent.html)
  - 59% of in-house counsel see no savings from firms' AI. **[Survey]** — [Above the Law/Clio](https://abovethelaw.com/2026/10/clio-says-ai-is-boosting-billable-hours-maybe-i-was-wrong-or-maybe-not/)
  - Banks demand firms quantify AI savings. **[Reported]** — [Modern Counsel](https://modern-counsel.com/2026/wall-street-wants-its-share-of-big-laws-ai-savings/)
  - Legora's PERSUIT tie-up (Dec 2026) adds pricing data and a legal-ops agent, a sign that vendors see pricing transparency as a gap. **[Company claim]** — [Legora](https://legora.com/newsroom/legora-raises-550-million-series-e-at-8.8-billion-valuation-to-accelerate-growth)
- **Talent and apprenticeship.** 48% fear AI harms how judgment develops **[Survey]** — [TR](https://www.thomsonreuters.com/en/institute/future-of-professionals-2026/report). Harvey's own Jan 2026 roundtable said the "most animated" topic was how lawyers develop judgment with AI **[Company recap]** — [Harvey](https://www.harvey.ai/en-US/blog/the-conversations-shaping-legal-ai-next-chapter). McAfee's apprenticeship warning **[Expert opinion]** — [TechTimes](https://www.techtimes.com/articles/320986/20260719/ai-reshapes-entry-level-pipeline-across-law-finance-consulting.htm)
- **Cost, ROI and access.**
  - 41% of law firms cite cost/ROI (ILTA). **[Survey]** — [The Inference](https://theinference.org/article/harvey-sells-to-big-law-hires-22-of-its-lawyers-signs-iberdrola-for-300-seats)
  - 41% of professionals lack professional-grade tools. **[Survey]** — [Thomson Reuters](https://www.thomsonreuters.com/en/press-releases/2026/june/ai-is-ready-but-firms-are-not-how-falling-behind-on-ai-implementation-is-costing-clients-and-talent.html)
  - Gartner: deployment is being mistaken for value. **[Analyst]** — [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-28-gartner-says-cfos-must-stop-mistaking-finance-ai-deployment-for-value-creation)
  - Only ~a third of small firms that use AI grow revenue. **[Survey]** — [Clio](https://www.clio.com/about/press/2026-solo-small-firm-report/)
- **Investor and analyst framing.**
  - The "where should AI live" fight: system of record vs agents across systems vs a layer around the ERP. — [CPA Trendlines](https://cpatrendlines.com/2026/08/24/rillets-raise-100-million-bets-on-fewer-accountants/)
  - Vertical finance AI (Rogo, Hebbia) faces frontier-lab competition ("Claude finance threat"). — [Dealroom/The Information](https://dealroom.co/news/info-mvrieu-rogo-hebbia-revenue-rises-as-claude-finance-threat-looms/)
  - Gartner's Bullseye: agents attract high investment intent "despite moderate current value and early adoption". — [Gartner (via search summary)](https://www.gartner.com/en/finance/trends/finance-transformation-leader-agenda)

### Inferences
- The gaps point to a missing layer between the agent and the professional's accountable record: per-action provenance (inputs, model and version, steps), a named human owner, approval gates on sensitive actions, multi-party access (client, auditor, co-counsel), and verification steps recorded on the matter, engagement or transaction. Incumbent platforms build this inside their own walls (EY Canvas, AI-native ledgers). General chat tools, which most practitioners actually use, mostly lack it.
- Value-sharing with clients is an under-served gap. Clients can't see what the agent did or what it saved, so they can't agree to new pricing. Shared, inspectable work records would support both trust and fixed or outcome pricing.

### Gaps
- No investor memo (e.g., a16z, Sequoia, Bessemer) explicitly naming "handoff between people and agents" or "multi-party review" as the gap was retrieved and verified in this pass. The investor-side framing above is limited to the CPA Trendlines and The Information summaries.
- Practitioner-forum voices on these gaps are unavailable (Reddit blocked).
- India-specific gap statements (e.g., RBI expectations on agent auditability in payments ops) were not found in this pass.
