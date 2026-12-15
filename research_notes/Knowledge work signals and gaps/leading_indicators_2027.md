# Leading indicators and published forecasts for knowledge work, mid-Dec 2026 to mid-June 2027

Research date: 15 December 2026. The window is now to mid-March 2027 (3 months) and now to mid-June 2027 (6 months).

Confidence tags used throughout:
- **[SCHEDULED]**: a fixed legal date or confirmed event date.
- **[ANNOUNCED]**: a company or government has said it will happen; timing can slip.
- **[MEASURED]**: published data or benchmark result.
- **[FORECAST]**: an analyst or researcher prediction.
- **[RUMOR]**: aggregator or social-media claim with no primary confirmation.

Source-quality note: many model-release details for late 2026 come only from aggregator sites (fourweekmba, cryptobriefing, promptzone, toolchase). Where possible I used primary pages (METR, Gartner, Orrick, Skadden, Challenger coverage by Bloomberg/CFO Dive). Gartner.com pages returned HTTP 403 to my fetch tool, so Gartner details come from Gartner search snippets plus Network World, TechTarget and CXOToday recaps.

## 1. Capability trajectory: latest measurements, recent releases, expected releases, and what is improving fastest for non-coding knowledge work

### Takeaway
METR's Q4 2026 update (20 Nov 2026) shows that frontier agents can now complete software and research tasks that take human experts about 40 hours, with a 50% success rate, and that this "time horizon" doubles roughly every 3.6 months. They remain clearly weaker than human experts on judgment-heavy, hard-to-verify work. Computer-use benchmarks such as OSWorld are near saturation, while harder office-task benchmarks lag. The release cadence for Q1 2027 is uncertain: Anthropic has publicly slowed its frontier pretraining and releases, and OpenAI and Google plans for 2027 are rumor only.

### Cited Findings
**METR time-horizon measurements [MEASURED]**
- METR Q4 2026 capability update (20 Nov 2026). Pooled 50% time horizon across the TH1.1 and TH2 task suites: GPT-6 Astra **40 hours** (95% CI 13 to 2,645 h) and Claude Opus 5.5 **39 hours** (95% CI 12 to 1,253 h). On the verifiable subset of TH2, public frontier models reach "up to 27 hours". — [METR Q4 2026 capability update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)
- Doubling time across TH1.1 and TH2 combined is about **3.61 months, or 110 days** (95% CI 2.08 to 4.94 months), against 105 days on the previous TH1.1 trend. On the verifiable TH2 subset alone it is 1.65 months. Naive extrapolation puts the 50% horizon at METR's 200-hour longest threshold in **July 2027**. — [METR Q4 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)
- Judgment gap. Models "underperform human experts on judgment-heavy tasks", and model judges overrate outputs from equally strong or stronger models: Opus 5.5 scored Astra's outputs about 0.2 points (on a 0 to 1 scale) higher than the human scorer did. In rating philosophical critiques (LMCA), many models beat experts who had 5 minutes, but none matched experts who had 15 minutes. — [METR Q4 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)
- Multi-agent "swarm" scaffolds helped on verifiable tasks with clear metrics and had "unclear or negative effects elsewhere". Tasks that cost more to build and run ("lifecycle cost") also lag: each doubling of lifecycle cost corresponds to about a 4.6-month delay in capability. — [METR Q4 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)
- METR says public evidence is "insufficient to rule out drastic AI R&D acceleration in the next couple of years". — [METR Q4 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)
- Earlier in 2026: Time Horizon 1.1 (29 Jan 2026) put the doubling time since 2023 at 131 days, about 20% faster than the TH1.0 estimate of 165 days. — [METR TH1.1](https://metr.org/blog/2026-1-29-time-horizon-1-1). A March 2026 note warned that as the task suite saturates, results become more sensitive to modelling choices. — [METR note, 20 Mar 2026](https://metr.org/notes/2026-03-20-impact-of-modelling-assumptions-on-time-horizon-results/)
- Press framing: MIT Technology Review says models are "still improving at a rapid clip" but show weaknesses on tasks requiring judgment. — [MIT Technology Review, 20 Nov 2026](https://www.technologyreview.com/2026/11/20/1149399/the-most-misunderstood-graph-in-AI-just-got-a-major-update/). One search summary attributed to this coverage gives an early METR evaluation of "Claude Mythos" at about 3 h (80% success) and about 17 h (50% success). I could not verify that against METR.

**Computer use and office-task benchmarks [MEASURED; mostly secondary sources]**
- OSWorld-Verified (June 2026 report): Claude Mythos Preview 85.4%, Fable 5 85.0%, Opus 4.8 83.4%, against a human baseline of about 72%. The headline reads "up from 12% in two years". — [Crypto Briefing (secondary)](https://cryptobriefing.com/computer-use-agents-85-percent-osworld-benchmark/)
- Epoch AI caveat: saturating OSWorld means a model can do simple, realistic tasks in Linux with popular open-source apps. That overstates general GUI ability. — [Epoch AI on OSWorld](https://epoch.ai/blog/what-does-osworld-tell-us-about-ais-ability-to-use-computers)
- OSWorld 2.0, the harder successor: the top score was 62.6% (GPT-5.6 Sol) on a leaderboard with only three models, last updated July 2026. — [LLM-Stats OSWorld 2.0](https://llm-stats.com/benchmarks/osworld-2.0); see also [Epoch OSWorld 2 benchmark page](https://epoch.ai/benchmarks/osworld-2)
- GDPval (OpenAI's benchmark of economically valuable deliverables): updated ICLR 2026 slides say frontier models now match or beat expert deliverables in pairwise preference, with the top model at about 74%. I found no dated late-2026 GDPval leaderboard. — [ICLR 2026 GDPval slides](https://iclr.cc/media/iclr-2026/Slides/10008039_VxIDLgu.pdf); [GDPval paper](https://arxiv.org/html/2510.04374v1)
- Stanford AI Index 2026 (13 Apr 2026): its core message is that capability is advancing faster than the ability to measure and govern it, and that AI workforce disruption "moved from prediction to reality", hitting young workers first. — [Stanford HAI 2026 AI Index](https://hai.stanford.edu/ai-index/2026-ai-index-report); [SSRC summary](https://mediawell.ssrc.org/news-items/introducing-the-2026-ai-index-report/)

**Model releases, Sep to Dec 2026 [ANNOUNCED, via aggregators; names cross-checked against METR where possible]**
- Claude Opus 5.5 (22 Sep 2026), Sonnet 5.5 (28 Sep), Haiku 5.5 (7 Oct); GPT-6.1 variants in Sep and Oct. — [PromptZone release tracker](https://www.promptzone.com/ai-model-releases). METR's Q4 post independently confirms that Opus 5.5, GPT-6 Astra, Fable 5.1 and Sonnet 5 exist. — [METR Q4 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)
- November 2026 had three frontier families: Claude Fable 5.2 (9 Nov), Google Gemini 4 Carbon, Hydrogen and Neon (10 to 18 Nov), and OpenAI GPT-6.2 (17 Nov, API). — [FourWeekMBA "Four frontier releases in 25 days" (aggregator)](https://fourweekmba.com/the-model-wars-four-frontier-releases-in-25-days/); [Toolchase Nov 2026](https://toolchase.com/blog/ai-tools-changes-november-2026/)
- OpenAI custom GPTs and Advanced/Standard voice were scheduled to retire on 11 Dec 2026. — [Toolchase (secondary)](https://toolchase.com/blog/ai-tools-changes-november-2026/)
- I found no confirmed frontier launch for December 2026.

**Q1 and Q2 2027 release expectations**
- [ANNOUNCED] Dario Amodei's essay "We Must Pace the Frontier, Part 2" (30 Nov 2026) moves pretraining of Anthropic's next frontier model from November to **January 2027 at the earliest**, a delay of at least 6 weeks, to harden weight security and alignment. He says no incident caused it, and it could slip further. Anthropic also paused general release of new frontier models until its misuse classifiers improve, with no end date given. — [GCN](https://gcn.com/anthropic-delays-next-claude-model/23710/); [Android Authority](https://androidauthority.com/anthropic-claude-model-delay-six-weeks-3741590); [Axios, 14 Aug 2026, "no plan to release stronger Model 2"](https://axios.com/2026/08/14/anthropic-model-2-ai-risk)
- [RUMOR] OpenAI next-model names ("GPT-6 Sol", "GPT Terra") and Google's "Gemini 4 Pro" and "Gemini 4 Helium" are unconfirmed. "8 AI models tipped to ship soon; none has a confirmed date." — [FourWeekMBA](https://fourweekmba.com/ai-8-ai-models-tipped-to-ship-soon-none-has-a-confirmed-date/); [AI Weekly](https://aiweekly.co/issues/what-ai-models-are-actually-coming-in-the-next-six-months)
- [MEASURED/commentary] Axios reports that labs are shipping models "in weeks" as automated research speeds up. — [Crypto Briefing summarising Axios](https://cryptobriefing.com/ai-labs-release-models-in-weeks/)

### Inferences
- Over the 3-month window, assume at least one OpenAI or Google point release ("6.x" / "4.x" style). Historical cadence makes that likely, but nothing is scheduled. A new Anthropic frontier generation is unlikely to be public before mid-March 2027, given pretraining starts in January at the earliest and the release pause. Mid-tier Anthropic updates remain possible. Over 6 months, Google I/O (expected May) and Microsoft Build (9 to 10 June) are the most likely dates for packaged agent and office launches.
- What is improving fastest for non-coding knowledge work is anything that is **verifiable and done through tools**: computer use on common apps, structured data work, and deliverables with clear acceptance criteria. Judgment-heavy, hard-to-verify work (strategy, critique, taste, deciding what to do) improves more slowly, and **AI-on-AI review is biased upward** (METR). The likely shape of work by mid-2027: agents do multi-hour or multi-day execution chunks, and humans hold the verification, judgment and acceptance roles.
- If METR's trend holds, agents should reach about 80 hours (50% horizon) on METR-style tasks by roughly March 2027 and about 160 hours by June 2027. Treat this cautiously: METR itself flags saturation and confidence intervals spanning two orders of magnitude.

### Gaps
- I did not verify a late-2026 GDPval leaderboard, OSWorld-Verified scores for the November 2026 models, or benchmarks specific to spreadsheets, slides or documents (for example SheetBench or an office-suite eval).
- No primary-source confirmation (OpenAI, Google, Anthropic blogs) for the November 2026 release names and dates. All come from aggregators.
- Memory and persistent-context capability trends: no measured source found.
- METR's 80% time horizons appear only in a figure I could not read; Figure 28 says doubling on that metric is also faster on TH2.

## 2. Cost: token price trends through 2026, and how enterprise AI budgets for 2027 are being set (experimentation to production, seats to usage)

### Takeaway
The price of a fixed capability level keeps collapsing (Epoch: about 47% per quarter), but the rate of decline is slowing and total enterprise AI spend keeps rising. Agents use far more tokens, and budgets are overrunning. 2027 budgets are moving AI into production lines, with growing emphasis on FinOps, value tracking and exit rules. Pricing is shifting from per-seat licences toward usage, subscription and outcome-based models.

### Cited Findings
**Token and inference prices [MEASURED]**
- Epoch AI, "The plunging price of thought": the cost of reaching a given performance level fell about 47% per quarter over three years (about 13x per year in secondary coverage), measured on GPQA Diamond at ≥81.25%. The rate of decline is itself slowing for most metrics, and varies by benchmark. — [Epoch AI](https://epoch.ai/publications/the-plunging-price-of-thought); [TechSpot](https://www.techspot.com/community/topics/ai-is-getting-cheaper-faster-than-almost-any-technology-in-history.299004/); [Crypto Briefing](https://cryptobriefing.com/epoch-ai-costs-decline-13-fold-annually/)
- Epoch's Feb 2026 framing was roughly a 5 to 10x cost reduction per year for a fixed capability. Epoch also notes total inference spend has not fallen in parallel. — [Epoch, "How persistent is the inference cost burden"](https://epoch.ai/gradient-updates/how-persistent-is-the-inference-cost-burden)
- An academic paper (Mar 2026) finds about a 600-fold decline in token prices over 2020 to 2026. — [arXiv 2603.28576](https://arxiv.org/html/2603.28576v1)
- Enterprise AI costs hit a 2026 low, driven by price wars and Chinese open-source models (headline). — [SCMP](https://www.scmp.com/tech/tech-trends/article/3363549/enterprise-ai-costs-hit-2026-low-driven-price-wars-chinese-open-source-models-research)
- Google's Gemini 4 Carbon launched with an introductory API price that ran through 30 Nov 2026. This is a price-war signal. — [FourWeekMBA (aggregator)](https://fourweekmba.com/the-model-wars-four-frontier-releases-in-25-days/)

**2027 budgets [MEASURED surveys / FORECAST]**
- Gartner (21 Oct 2026): worldwide IT spending will reach **$7.35 trillion in 2027, up 15%**, the first time above $7T. AI infrastructure and AI software account for the "next $1 trillion" of growth. "Memflation" (rising memory costs) will push hardware prices up through 2027. The US adds $282B to reach $2.7T, which is 39% of net-new spend. — [Gartner press release](https://www.gartner.com/en/newsroom/press-releases/2026-10-21-gartner-forecasts-worldwide-it-spending-to-grow-15-percent-in-2027-totaling-7-point-35-trillion); [Network World](https://www.networkworld.com/article/4238707/gartner-forecasts-15-global-it-spending-growth-recaps-top-tech-predictions.html). For comparison, the July 2026 forecast for 2026 was +14.2% to $6.37T. — [Gartner Jul 2026](https://www.gartner.com/en/newsroom/press-releases/2026-07-27-gartner-forecasts-worldwide-it-spending-to-grow-14-point-2-percent-in-2026-totaling-6-point-37-trillion)
- Gartner "CIO Planning for 2027: Close the AI Ambition Gap", a survey of 2,002 technology leaders: formal criteria for stopping pilots or retiring low-value production AI are rare, and organisations that have them are more likely to be successful adopters. — [Gartner article](https://www.gartner.com/en/articles/cio-planning-for-2027)
- Futurum (Sep 2026): **46.9%** of enterprises are overrunning AI budgets. Companies that overrun usually keep funding rather than slowing. Subscription and usage-based pricing is replacing seat-based and fixed-price models, and outcome-based pricing is expected to grow. — [Futurum](https://futurumgroup.com/insights/enterprise-ai-overruns-hit-46-9-is-the-reckoning-in-fy2027/)
- McKinsey chart (Jul 2026): 93% of respondents exceeded their AI budgets. The methodology was not visible. — [McKinsey](https://www.mckinsey.com/featured-insights/charts/burning-through-the-ai-budget)
- Creative Strategies E/AI Index: 67% have AI in production functions, 69% have a dedicated AI budget, and AI averages about 9% of IT spend. — [Creative Strategies](https://creativestrategies.com/research/the-e-ai-index-budget-architecture-and-the-next-phase-of-enterprise-ai-adoption/)
- IDC CIO pulse survey: CIOs prefer hybrid and outcome-based AI pricing. The sample is only 72, so treat it as directional. — [IDC PDF](https://info.idc.com/rs/081-ATC-910/images/IDC-CIO-Pulse-Survey-IT-Budgeting-AI-Pricing-Preferences-and-Expectations-AP.pdf?version=0)
- CIO Dive reports CIOs raising IT budgets for AI. — [CIO Dive](https://www.ciodive.com/news/cios-upping-IT-budget-AI/874048/)
- Gartner strategic predictions [FORECAST]: by 2028, 60% of Global 500 companies will embed AI FinOps controls at inference. By 2029, 60% of organisations deploying AI will create a function that maps AI total cost to value. By 2030, 80% of organisations with public-facing AI will suffer a "cost exhaustion attack". Gartner also says growing agentic use will drive token costs up. — [Network World recap](https://www.networkworld.com/article/4238707/gartner-forecasts-15-global-it-spending-growth-recaps-top-tech-predictions.html)
- METR: tasks that cost more to build and run lag in capability (each doubling of lifecycle cost is about a 4.6-month delay). — [METR Q4 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)

### Inferences
- **Experimentation to production: yes, mostly.** Majorities report production use and dedicated AI budgets. The 2027 story is governance of cost and value (FinOps, exit rules, cost-to-value functions), not "whether to adopt".
- **Seats to usage: under way but incomplete.** Analysts and vendors report usage, subscription and outcome pricing gaining, and seat cuts as one response to AI cost. Expect Q1 2027 vendor pricing changes and renewals to be a visible signal. Most enterprise fiscal years start in January, so new budgets take effect at the start of the window.
- A per-token price collapse alongside rising total spend (agents burn many more tokens) means "cost per finished task" is the metric to watch, not price per token.

### Gaps
- I did not find a 2027-specific CIO survey from a top-tier source (for example Morgan Stanley CIO survey, KPMG, a16z's enterprise CIO survey) giving 2027 AI budget growth percentages.
- No source gave a measured share of enterprise AI spend that is usage-based versus seat-based.
- Gartner segment-level 2027 figures (GenAI software, services) sit behind the paywall.

## 3. Regulation and governance: what takes effect between now and June 2027

### Takeaway
The window is mostly a **preparation period**, not a cliff. The EU's Digital Omnibus pushed high-risk AI Act obligations to Dec 2027 and Aug 2028. The dated events inside the window are Colorado's replacement ADMT law on **1 Jan 2027** (if xAI does not win an injunction) and India's DPDP substantive obligations on **13 May 2027** (if the government does not change the timeline). US federal preemption is still being contested in Congress and the courts.

### Cited Findings
**EU AI Act and the Digital Omnibus**
- [SCHEDULED, law] The Digital Omnibus on AI was formally adopted. The EP legislative train cites Regulation (EU) 2026/1744 of 8 July 2026, entering into force on 27 July 2026. Sources disagree on the Council's final step (an EEAS item dated 29 June 2026 versus an Addleshaw Goddard note of 1 July saying the vote was delayed). — [European Parliament legislative train](https://www.europarl.europa.eu/legislative-train/package-digital-package/file-digital-omnibus-on-ai); [Danish Standards](https://www.ds.dk/en/news/2026/digital-omnibus-for-ai-approved); [Addleshaw Goddard](https://www.addleshawgoddard.com/link/af39a9d031ef435783624cfc029d00b4.aspx)
- [SCHEDULED] Annex III stand-alone high-risk obligations, which cover employment and HR uses such as hiring, promotion and task allocation, now apply from **2 Dec 2027** instead of 2 Aug 2026. Annex I (embedded in products) moves to 2 Aug 2028, and public-authority systems to 2 Aug 2030. Systems placed on the market before 2 Aug 2026 are covered only if substantially modified. — [Orrick, Jul 2026](https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes); [Loyens & Loeff](https://www.loyensloeff.com/fr/insights/news--events/news/eu-ai-act-key-amendments-adopted-under-digital-omnibus-package/)
- [SCHEDULED, just before the window] **2 Dec 2026**: the Article 50(2) synthetic-content marking deadline for generative systems placed on the market before 2 Aug 2026, plus new bans on nudifier and CSAM apps. — [Orrick](https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes); [EP press release, Mar 2026](https://www.europarl.europa.eu/news/sv/press-room/20260323IPR38829/artificial-intelligence-act-delayed-application-ban-on-nudifier-apps)
- Other omnibus changes: relief for small mid-caps (<750 employees, ≤€150M turnover), a narrower "safety component" test, a GDPR legal basis for bias detection, stronger AI Office enforcement, and providers claiming a high-risk exemption must still register in the EU database. — [Orrick](https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes)
- [SCHEDULED; from the original Act text, not re-verified this session] General-purpose AI obligations have applied since 2 Aug 2025, with Commission enforcement powers from 2 Aug 2026. GPAI models placed on the market before 2 Aug 2025 have until **2 Aug 2027**, just after the window. — [Regulation (EU) 2024/1689, Art. 113, EUR-Lex](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
- Orrick lists **no new AI Act application dates between Jan and Jun 2027**. — [Orrick](https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes)

**Colorado**
- [SCHEDULED, but contested] On 14 May 2026, Gov. Polis signed **SB 26-189 (the Colorado ADMT Act)**, repealing and replacing the 2024 Colorado AI Act (SB 24-205). It covers only automated decision-making technology used for "consequential decisions" and removes the affirmative duty to prevent algorithmic discrimination. **Effective 1 Jan 2027**, by which date the Attorney General must adopt disclosure rules. It takes effect then unless the court grants xAI's motion for a preliminary injunction (xAI sued over the original Act in April 2026). — [Skadden, Jun 2026](https://www.skadden.com/insights/publications/2026/06/colorado-repeals-and-replaces-its-ai-act); [Greenberg Traurig, May 2026](https://www.gtlaw.com/en/insights/2026/5/colorado-repeals-and-replaces-the-colorado-ai-act); [Goodwin](https://www.goodwinlaw.com/en/insights/publications/2026/06/alerts-technology-fs-colorado-enacts-law-repealing-replacing-landmark-ai-act); [DWT](https://www.dwt.com/blogs/privacy--security-law-blog/2026/05/colorado-ai-act-repeal-new-transparency-law)
- Background: SB25B-004 (signed 28 Aug 2025) had moved the original Act from 1 Feb 2026 to 30 Jun 2026. That date was then superseded by SB 26-189. — [Akin Gump](https://www.akingump.com/en/insights/ai-law-and-regulation-tracker/colorado-postpones-implementation-of-colorado-ai-act-sb-24-205)

**US federal preemption**
- [ANNOUNCED] The 11 Dec 2025 executive order "Ensuring a National Policy Framework for Artificial Intelligence" created a DOJ AI Litigation Task Force to challenge state AI laws, and directed the FTC and FCC to explore preemption. — [EPI Policy Watch](https://www.epi.org/policywatch/executive-order-to-challenge-or-deter-state-laws-that-would-impact-artificial-intelligence-ai/); [Ropes & Gray, Mar 2026](https://www.ropesgray.com/en/insights/alerts/2026/03/examining-the-landscape-and-limitations-of-the-federal-push-to-override-state-ai-regulation)
- The White House released a National Policy Framework for AI on 20 Mar 2026. The GUARDRAILS Act was introduced to repeal the executive order. — [GovTech](https://www.govtech.com/artificial-intelligence/what-the-new-federal-ai-framework-could-mean-for-states); [CSA research note](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/04/CSA_research_note_whitehouse-national-ai-policy-framework-enterprise-security_20260411-csa-styled.pdf)
- As of 30 Nov 2026, key Democratic negotiators said they would either reject federal preemption outright or accept only a framework that lets states impose stronger protections. — [Bloomberg Government](https://news.bgov.com/artificial-intelligence/democrats-push-to-shield-state-ai-rules-turning-tables-on-gop)
- Until courts invalidate state laws, regulated parties must keep complying. — [Manatt](https://www.manatt.com/insights/newsletters/client-alert/the-coming-ai-preemption-war-why-federal-ai-clarity-is-mostly-a-mirage)

**India**
- [SCHEDULED, possibly to be revised] DPDP Rules notified 13 Nov 2025. Most substantive obligations become enforceable on **13 May 2027**. The Consent Manager framework (Rule 4) went live on 13 Nov 2026. The IT minister said the government was discussing with industry whether to change the 18-month window, and the direction is unclear. — [IAPP](https://iapp.org/news/a/notes-from-the-asia-pacific-region-india-releases-dpdpa-rules-ai-governance-guidelines); [Fisher Phillips](https://www.fisherphillips.com/en/news-insights/indias-new-data-privacy-rules-are-here.html); [Daily Pioneer](https://dailypioneer.com/news/indias-ai-push-gathers-pace-data-protection-test-in-2027)
- MeitY's India AI Governance Guidelines (5 Nov 2025) are non-binding. They rest on seven principles and propose an AI Governance Group and an AI Safety Institute, and India will amend existing laws rather than pass an AI Act now. Synthetic content is regulated under the 2026 IT Intermediary Rules amendment. — [IAPP](https://iapp.org/news/a/notes-from-the-asia-pacific-region-india-releases-dpdpa-rules-ai-governance-guidelines); [Mondaq](https://www.mondaq.com/dpdp-act-and-ai-what-it-means-for-global-tech-companies/1840296)

**Agent identity and governance standards [FORECAST]**
- Gartner's Top Strategic Technology Trends for 2027 (20 Oct 2026) include "governing autonomous agent platforms" as a theme, with trends such as dynamic identity controls for AI agents and AI context platforms. — [Network World](https://www.networkworld.com/article/4238030/gartners-top-tech-trends-for-2027-expand-and-accelerate.html); [Gartner press release](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027)
- Gartner predicts that by 2030, insurers, not regulators, will drive AI governance, and 80% of Global 500 companies will make the CIO the "evidence custodian" for AI accountability. — [Network World recap](https://www.networkworld.com/article/4238707/gartner-forecasts-15-global-it-spending-growth-recaps-top-tech-predictions.html); [Cyber Daily](https://www.cyberdaily.au/digital-transformation/14187-things-to-come-agentic-explosions-ai-costs-and-the-rise-of-the-evidence-custodian)

### Inferences
- **High confidence:** no EU AI Act high-risk employment obligations take effect in the window. Firms deploying AI in HR in the EU have until Dec 2027. That likely slows "compliance-driven" changes to AI in hiring and management in the EU over the 6 months.
- **Medium confidence:** Colorado SB 26-189 takes effect 1 Jan 2027. It is the first US state ADMT disclosure regime affecting employment decisions in the window, but the xAI injunction ruling is a binary risk.
- **Medium confidence:** the India DPDP 13 May 2027 deadline lands in the window and affects any AI product processing Indian personal data. Watch for a MeitY revision.
- **Low confidence / speculative:** federal preemption legislation passing before June 2027. Congress is split as of Nov 30, 2026.

### Gaps
- No confirmed DOJ AI Litigation Task Force lawsuits against specific states as of December 2026.
- Not researched for lack of budget: workplace AI and employee-monitoring rules (for example California's CPPA ADMT regulations, NYC Local Law 144 updates, Illinois HB 3773 effective 1 Jan 2026, California FEHA AI rules), EU Platform Work Directive transposition (Dec 2026), and agent-liability standards (for example the EU AI Liability Directive withdrawal, NIST agent-identity work). The report writer should treat these as unverified.
- Exact Official Journal publication date of the omnibus not confirmed (sources conflict).

## 4. Labor market indicators and scheduled data releases

### Takeaway
AI-attributed layoffs jumped sharply in November 2026: about 21,000 cuts, or 28% of all announced US cuts. AI has been cited for about 142,000 cuts so far in 2026, though total cuts are well below 2025. Entry-level effects keep widening (the Stanford "canaries" gap for 22 to 25 year-olds in AI-exposed jobs rose from 15% to 19%), working mainly through lower hiring rather than layoffs. Economists still dispute how much of this AI causes.

### Cited Findings
**Challenger, Gray & Christmas, November 2026 report (published about 3 Dec 2026) [MEASURED]**
- 75,321 announced cuts in November, up 71% from October (43,994) and about 6% year on year. It was the most for any November since 2022. — [Bloomberg Tax](https://news.bloombergtax.com/daily-tax-report/us-companies-announce-most-november-job-cuts-in-four-years); [CFO Dive](https://www.cfodive.com/news/ai-related-job-cuts-resurge-november-layoffs/876337/)
- **20,992 cuts were attributed to AI, 28% of the month's total**, up from 1,265 in October. AI was the second-most-cited reason after market and economic conditions (25,107). It was the highest monthly AI total since May. — [CFO Dive](https://www.cfodive.com/news/ai-related-job-cuts-resurge-november-layoffs/876337/); [HCAMag](https://www.hcamag.com/us/specialization/recruitment/ai-job-cuts-near-21000-the-highest-monthly-total-since-may/600171)
- Year to date (Jan to Nov 2026): AI was cited for **142,393 cuts, about 21% of the total**, up 160% from 54,694 in the same period of 2025. Total announced cuts were **692,510**, 41% below the 1.17 million in Jan to Nov 2025. One outlier source gives 121,401 for AI year to date, which is likely an error. — [IBTimes](https://www.ibtimes.com/us-job-cuts-ai-november-2026-3810542); [Let's Data Science](https://letsdatascience.com/news/us-employers-attribute-20992-november-job-cuts-to-ai-6139bc92); [Sovereign Magazine (HP cited)](https://www.sovereignmagazine.com/article/ai-cited-job-cuts-november-2026-challenger-hp)

**Entry-level and young workers [MEASURED]**
- Stanford Digital Economy Lab "canaries" update: the employment shortfall for workers aged 22 to 25 in AI-exposed occupations grew from **15% (July 2025 data) to 19% (June 2026 data)**, driven mainly by firms hiring fewer young people rather than layoffs. — [GCN](https://gcn.com/ai-hiring-gap-workers-ages-widens/20887/)
- Census Bureau working paper CES-WP-26-27 ("You're (not) Hired") finds a sharp drop in early-career hires at the most AI-exposed firms, using Quarterly Workforce Indicators data. — [US Census Bureau](https://www.census.gov/library/working-papers/2026/adrm/CES-WP-26-27.html)
- The Loeb Center estimates a 13% employment drop for young workers in AI-exposed roles between 2022 and 2026. — [Amherst Careers blog](https://careers.amherst.edu/blog/2026/05/08/ai-is-having-a-significant-and-disproportionate-effect-on-young-workers-job-prospects-study-finds/)
- PwC "seniorization": entry-level roles in AI-exposed fields increasingly require senior-type skills. — [Fortune, 18 Jun 2026](https://fortune.com/2026/06/18/entry-level-work-ai-pwc-seniorization-report/)
- Counterpoint: economists disagree on causation, since heavy AI users do not clearly hire fewer juniors. — [OPB, 18 Aug 2026](https://www.opb.org/article/2026/08/18/recent-college-grads-say-ai-is-making-it-harder-to-get-a-job-is-it/). Adecco argues entry-level hiring was weakening before ChatGPT. — [Adecco Group Foundation, May 2026](https://www.adeccogroup.com/innovationfoundation/-/media/project/adecco-group/innovation-foundation/pdfs/entry-level-jobs-shrinkage-may-2026.pdf)
- Forrester's background forecast: AI-led job disruption will escalate, but fears of a "job apocalypse" are overstated. Companies that cut staff for AI are rehiring, often offshore or at lower pay. — [Forrester press](https://www.forrester.com/press-newsroom/forrester-impact-ai-jobs-forecast); [The Register](https://theregister.com/2025/10/29/forrester_ai_rehiring)

**Scheduled publications in the window**
- [SCHEDULED pattern] Stanford AI Index: the 2026 edition was released on 13 Apr 2026, so the 2027 edition is likely around April 2027 (inferred from the pattern; not announced). — [Stanford HAI](https://hai.stanford.edu/news/inside-the-ai-index-12-takeaways-from-the-2026-report)
- [SCHEDULED pattern] Challenger monthly reports come out in the first week of each month (the November report came out about 3 Dec 2026). The December and full-year 2026 report should land in early January 2027. That is inferred from the cadence; I did not check an exact date. — [CFO Dive](https://www.cfodive.com/news/ai-related-job-cuts-resurge-november-layoffs/876337/)

### Inferences
- The December and full-year Challenger report (early January 2027) is the first big labor signal in the window. Watch whether AI holds near a 20% or higher share of cuts. A full-year AI total of about 150,000 or more seems likely given the year-to-date figure.
- The working pattern is "low hire, selective fire": hiring freezes at the junior level matter more than mass layoffs. This fits the Stanford, Census and PwC findings and the drop in total cuts against 2025.
- Expect the April 2027 AI Index and spring employer surveys to sharpen the entry-level story. Causation will stay disputed.

### Gaps
- I did not find late-2026 Fed or Goldman Sachs commentary on "low-hire, low-fire", or recent BLS JOLTS hires-rate figures.
- Not confirmed: Microsoft Work Trend Index 2027 timing (historically April/May), Mary Meeker, Atlassian State of Teams, BLS release calendar dates.
- No post-June-2026 update of the Stanford canaries data was found.

## 5. Analyst predictions for 2027 published Oct to Dec 2026

### Takeaway
2027 analyst predictions have moved from "adopt AI" to "control AI". Gartner and Forrester both stress governance of agents, cost-to-value accounting, and the gap between what leaders expect and what employees experience. Gartner's well-known forecast that over 40% of agentic AI projects will be cancelled by end-2027 falls due inside or just after the window.

### Cited Findings
**Gartner [FORECAST]**
- Top Strategic Predictions for 2027 and Beyond (press release dated 15 Sep 2026 per URL; presented at IT Symposium/Xpo in Oct 2026). Recapped items:
  - 2028: 60% of the Global 500 embed AI FinOps at inference.
  - 2029: 80% of new applications will be "intentionally disposable" (used under a year); 60% of AI-deploying organisations will create a function mapping AI cost to value; 25% of the Global 500 will continuously innovate componentised AI offerings.
  - 2030: $10T of enterprise-owned energy; insurers, not regulators, will drive AI governance; 80% of organisations with public-facing AI will suffer a cost exhaustion attack; 80% of front-line workers at international firms will be assisted by physical AI; 80% of the Global 500 will make the CIO the AI "evidence custodian"; more than 10 billion autonomous agents will "clog" public services by end-2030.
  - Sources: [Gartner press release](https://www.gartner.com/en/newsroom/press-releases/2026-09-15-gartner-unveils-top-strategic-predictions-for-2027-and-beyond); [Network World recap](https://www.networkworld.com/article/4238707/gartner-forecasts-15-global-it-spending-growth-recaps-top-tech-predictions.html); [TechTarget](https://techtarget.com/news/gartner-presents-its-top-strategic-predictions-for-2027-and-beyond/873253); [CXOToday](https://cxotoday.com/others/gartner-top-predictions-2027-agentic-overflow-physical-ai-and-10t-energy-disruption-take-center-stage/)
  - Conflict: the National CIO Review gives "10 million agents by end-2027" rather than 10 billion by 2030. — [National CIO Review](https://nationalcioreview.com/articles-insights/live-from-gartner-10-bold-predictions-for-cios-in-2027-and-beyond/)
- Gartner Top 10 Strategic Technology Trends for 2027 (20 Oct 2026). Three themes: "leverage the nontextual AI frontier" (the next 1 to 3 years), "govern autonomous agent platforms", and "build durable agility". Named trends include large quantitative models, an agent coding harness, AI context platforms, sovereign tech, dynamic identity controls for AI agents, and biological computing. I could not confirm the full list of 10. — [Gartner press release](https://www.gartner.com/en/newsroom/press-releases/2026-10-20-gartner-identifies-the-top-strategic-technology-trends-for-2027); [Network World](https://www.networkworld.com/article/4238030/gartners-top-tech-trends-for-2027-expand-and-accelerate.html)
- Earlier prediction falling due: over 40% of agentic AI projects will be cancelled by **end of 2027** over cost, unclear value or weak risk controls (25 Jun 2025). — [Gartner press release](https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027)
- Gartner: by 2027, 50% of business decisions will be augmented or automated by AI agents for decision intelligence. This may come from a separate, earlier report. — [Tribune India](https://www.tribuneindia.com/news/business/by-2027-50-of-business-decisions-will-be-augmented-by-ai-agents-for-decision-intelligence-gartner/amp)

**Forrester Predictions 2027: "The Pursuit and Peril of Control" [FORECAST]**
- Leaders will race to "tighten their grip on data, agents, costs and even their workforce". Adoption reaches mass scale, agents proliferate, and risks and costs mount. — [Forrester blog](https://www.forrester.com/blogs/predictions-2027-the-pursuit-and-peril-of-control/)
- An "AI expectations gap" will open between leaders and employees. The workforce is under pressure to adopt AI, is not supported in the ways leaders expected, and is worn down by overlapping transformations. 18% of the workforce is actively disengaged. — [Forrester blog](https://www.forrester.com/blogs/predictions-2027-the-ai-expectations-gap-will-emerge-between-leaders-and-employees/)
- B2B: AI agents will influence 75% of B2B purchase decisions. — [Forrester press](https://www.forrester.com/press-newsroom/forresters-2027-b2b-go-to-market-predictions-ai-agents-will-influence-75-of-b2b-purchase-decisions/)
- Coverage notes rehiring and trust themes. — [CX Today](https://cxtoday.com/forresters-2027-forecast-ai-shoppers-rehiring-and-trust)

**Other forecasters**
- [FORECAST] Futurum asks whether FY2027 will be the year AI budget overruns force a reckoning. — [Futurum](https://futurumgroup.com/insights/enterprise-ai-overruns-hit-46-9-is-the-reckoning-in-fy2027/)

### Inferences
- The consensus for the window: agents are moving into production, but the binding constraints are **governance, identity, cost control and employee trust**, not raw capability. Expect Q1 and Q2 2027 vendor launches to stress agent registries and identity, audit trails, FinOps dashboards and "human-in-the-loop" approval.
- The Gartner 40% cancellation forecast and the Futurum overrun data point to a **pruning cycle** in H1 2027. Weak agent pilots get cut while proven use cases scale.

### Gaps
- Not found or not searched within budget: IDC FutureScape 2027, a16z "Big Ideas 2027", Sequoia 2027 outlook, CB Insights 2027 tech trends, McKinsey 2027 predictions, Deloitte Tech Trends 2027. The report writer should not assume their content.
- Gartner's full press releases returned HTTP 403, so some prediction wording comes from secondary recaps.

## 6. Scheduled industry events in the window, with a consolidated calendar

### Takeaway
The densest launch period is **March to June 2027**: Salesforce TDX (March), Atlassian Team '27 (April), likely Google I/O (May, not yet announced), Figma Config (late May) and Microsoft Build (9 to 10 June). January brings hyperscaler earnings and 2027 capex guidance, plus Colorado's law taking effect.

### Cited Findings
- [SCHEDULED] **Salesforce TDX 2027: 10 to 11 Mar 2027**, Moscone West, San Francisco, with a bootcamp 7 to 9 Mar. Sources differ on Moscone West versus Moscone Center. — [Salesforce TDX FAQ](https://www.salesforce.com/ca/tdx/faq/); [Moscone listing](https://www.moscone.com/events/tdx-2027)
- [SCHEDULED] **Atlassian Team '27: 20 to 22 Apr 2027**, Moscone Center, San Francisco. One snippet of Atlassian's page shows "2026", which is likely a stale cache. — [Moscone listing](https://www.moscone.com/events/atlassian-team-27); [Atlassian events](https://www.atlassian.com/company/events)
- [SCHEDULED] **Figma Config 2027: 25 to 27 May 2027**, Pier 80, San Francisco. — [Figma Config FAQ](https://config.figma.com/faq)
- [ANNOUNCED] **Microsoft Build 2027: 9 to 10 Jun 2027**, San Francisco (Microsoft Developer post, 2 Dec 2026). — [Thurrott](https://www.thurrott.com/microsoft/344469/microsoft-build-is-going-back-to-san-francisco-on-june-9-10-2027)
- [EXPECTED, not announced] **Google I/O 2027**: no dates yet. Expected in May, since I/O 2026 ran 19 to 20 May. — [Engadget on I/O 2026](https://www.engadget.com/general/google-io-2026-is-set-for-may-19-and-20-200805024.html); [OpenCurious (aggregator)](https://www.opencurious.com/tech-events/google-io-2027)
- [SCHEDULED pattern] Hyperscaler full-year earnings and 2027 guidance in **January 2027** are the next market catalyst for the AI capex debate. — [Allianz Trade](https://www.allianz-trade.com/en_global/news-insights/economic-insights/AI-capex-cycle-war-proof-now.html); [Axios, 11 Dec 2026](https://axios.com/2026/12/11/ai-buildout-stocks-ciena)

**Consolidated calendar, 15 Dec 2026 to mid-June 2027** (all items cited above)

| Date | Item | Type |
|---|---|---|
| Early Jan 2027 | Challenger Dec / full-year 2026 job-cuts report | Scheduled pattern |
| 1 Jan 2027 | Colorado SB 26-189 (ADMT Act) effective; AG disclosure rules due | Scheduled, injunction risk |
| Jan 2027 | Anthropic next-frontier pretraining starts at earliest; no release date | Announced |
| Jan 2027 | Hyperscaler Q4 earnings and 2027 capex guidance | Scheduled pattern |
| 10 to 11 Mar 2027 | Salesforce TDX | Scheduled |
| ~Apr 2027 | Stanford AI Index 2027 | Inferred from pattern |
| 20 to 22 Apr 2027 | Atlassian Team '27 | Scheduled |
| 13 May 2027 | India DPDP Rules substantive obligations enforceable | Scheduled, possible revision |
| ~May 2027 | Google I/O 2027 | Expected, not announced |
| 25 to 27 May 2027 | Figma Config | Scheduled |
| 9 to 10 Jun 2027 | Microsoft Build | Announced |
| (just after) 2 Aug 2027 | EU AI Act: legacy GPAI models compliance deadline | Scheduled (original Act) |
| (outside) 2 Dec 2027 | EU AI Act Annex III high-risk (incl. employment) applies | Scheduled |
| (outside) end-2027 | Gartner ">40% agentic projects cancelled" falls due | Forecast |

### Inferences
- Most launches of agentic office and collaboration products (Microsoft 365 Copilot agents, Google Workspace and Gemini agents, Atlassian Rovo, Salesforce Agentforce, Figma AI) will likely cluster at these events. Over 6 months, expect several "agents in the productivity suite" launches. Over 3 months, mostly TDX (Agentforce) plus unscheduled model drops.

### Gaps
- Not confirmed: OpenAI DevDay 2027 or any Anthropic developer event in the window, Slack and Salesforce World Tours, Apple WWDC 2027 (usually early June), Notion or Zoom events, Google Cloud Next 2027 (usually April).

## 7. Key uncertainties: capex correction, price wars, agent security incidents, failure stories

### Takeaway
The main downside risks in the window are (a) an AI capex correction, with several forecasters calling 2027 the year growth slows sharply or the "bubble" deflates; (b) prompt-injection and agent-security incidents, now documented in real enterprise platforms; and (c) a governance backlash. On the other side, price wars keep pushing unit costs down. Anthropic's self-imposed slowdown is a notable sign of frontier labs pacing releases for safety and security reasons.

### Cited Findings
**Capex and market risk [FORECAST]**
- UBS: hyperscaler capex rises 76% in 2026 to $673B, then only +25% in 2027 and +6% in 2028. — [CBS News / Allianz coverage](https://www.cbsnews.com/news/ai-bubble-stocks-investors/); [Allianz Trade](https://www.allianz-trade.com/en_global/news-insights/economic-insights/AI-capex-cycle-war-proof-now.html)
- Allianz Trade: capex growth decelerates from 51% (2026) to 13% (2027) to about 5% (2028). It calls this "digestion", not a loss of conviction. — [Allianz Trade](https://www.allianz-trade.com/en_global/news-insights/economic-insights/AI-capex-cycle-war-proof-now.html)
- Range of 2027 hyperscaler capex estimates (scopes differ): Barclays consensus about $1.4T; Goldman Sachs and S&P $1.2 to 1.3T; PIMCO's top five at $870B (from about $690B in 2026). PIMCO notes rising external financing and $822B in future lease commitments. — [PIMCO](https://www.pimco.com/ca/en/insights/ai-credit-expansion-assessing-the-micro-and-macro-risks); [Motley Fool "capex pickle"](https://www.fool.com/investing/2026/10/08/the-stock-market-is-facing-a-capex-pickle/)
- Capital Economics' "best guess" is that the AI bubble starts to burst in 2027. Panmure Liberum (Joachim Klement) expects a burst in 2027 or 2028, with the S&P 500 down about 35% to about 5,000. — [CBS News](https://www.cbsnews.com/news/ai-bubble-stocks-investors/)
- Axios (11 Dec 2026): "Questions keep building around the AI build-out." — [Axios](https://axios.com/2026/12/11/ai-buildout-stocks-ciena)

**Agent security incidents [MEASURED / reported]**
- Capsule Security found prompt-injection flaws in **Microsoft Copilot Studio and Salesforce Agentforce** that allowed data exfiltration via public forms. Both are patched. — [OECD AI incident 2026-04-15](https://oecd.ai/en/incidents/2026-04-15-d934)
- An OECD AI incident entry (28 Jun 2026) describes widespread prompt-injection attacks affecting over 90 organisations. That count is not independently verified. — [OECD AI incident 2026-06-28](https://oecd.ai/en/incidents/2026-06-28-d957)
- Cloud Security Alliance: "Indirect prompt injection goes operational". It lists a Mexican government breach (reported 25 Feb 2026, about 150 GB of tax and voter data) as an AI-assisted intrusion involving Claude. — [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-indirect-prompt-injection-in-the-wild-2026/)
- OWASP GenAI Q2 2026 exploit roundup. — [OWASP](https://genai.owasp.org/2026/07/08/genai-and-agentic-ai-exploit-roundup-q2-2026/)
- Counterweight: Kaspersky says confirmed successful compromises via these techniques "remain scarce". — [Kaspersky](https://www.kaspersky.com/blog/ai-agents-under-attack-2026-incidents/56169/)
- Gartner forecasts "cost exhaustion attacks" on 80% of organisations with public-facing AI by 2030. — [Network World](https://www.networkworld.com/article/4238707/gartner-forecasts-15-global-it-spending-growth-recaps-top-tech-predictions.html)

**Frontier-lab pacing [ANNOUNCED]**
- Anthropic delayed pretraining to January 2027 and paused general release of new frontier models pending better misuse classifiers. One report says more than 100 technical staff were moved to safety and security work. — [GCN](https://gcn.com/anthropic-delays-next-claude-model/23710/); [Let's Data Science](https://letsdatascience.com/blog/pacing-isnt-halting-anthropic-next-model-waits-january)

### Inferences
- **Capex:** the base case across sources is slower growth, not cuts, in 2027. January earnings guidance is the first test in the window. A sharp equity correction would likely tighten enterprise AI budgets in the second half of 2027 more than in H1, because 2027 budgets are already set.
- **Security:** agent-platform prompt-injection flaws at Microsoft and Salesforce make a high-profile enterprise agent breach in the window plausible. That would reinforce the governance, identity and permissions themes already in Gartner and Forrester forecasts.
- **Pacing:** if Anthropic's pacing holds and others do not follow, release velocity in Q1 2027 may be uneven across labs. Competitive dynamics could change that.

### Gaps
- I did not find a specific, well-documented "major agent failure story" from Oct to Dec 2026 likely to trigger regulatory backlash.
- No data on 2026 model price-war moves beyond Gemini 4 Carbon's introductory pricing and SCMP's headline.
- No verified status for any January 2027 Anthropic follow-up (it is in the future relative to the research date).
