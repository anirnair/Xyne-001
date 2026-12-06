# Evidence and Counter-Evidence: Do AI Agents Actually Make Knowledge Workers and Teams More Productive? (as of Dec 2026)

Note on sourcing: Items marked [verified this session] were checked against the primary page or a close secondary write-up during this research. Items marked [prior knowledge] are well-known published studies cited from the researcher's training knowledge, with their canonical URLs; they were not re-fetched this session, so the report writer should treat their exact figures as reliable but worth spot-checking. Several 2026 figures came only through secondary summaries; this is flagged where it applies.

## Controlled studies: what do RCTs and field studies show?

### Takeaway
Controlled studies point both ways, and the split follows a pattern. Well-scoped, self-contained tasks, novices, and greenfield work show big speedups: 15-56% faster, and up to about 50% more output per worker. Experienced experts working on large, mature codebases they know well show little or no gain, or even a slowdown. That was METR's 2025 finding of about 19% slower, and METR's 2026 follow-up was too damaged by selection bias to settle the question. The benchmark capability trend (METR time horizons doubling about every 3.6 months) is real, but it measures benchmark tasks, not workplace productivity.

### Cited Findings

**METR developer RCTs**
- [prior knowledge] METR's Feb-Jun 2025 RCT covered 16 experienced open-source developers doing 246 real tasks on mature repos they knew well (averaging 22k+ stars and 1M+ lines). Developers using early-2025 tools (mostly Cursor with Claude 3.5/3.7 Sonnet) took about 19% longer. Before starting, they expected to be 24% faster, and afterwards they still believed AI had sped them up by about 20%. That gap between how fast people feel and how fast they are is a key methodological lesson. — [METR blog, Jul 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/); [arXiv 2507.09089](https://arxiv.org/abs/2507.09089)
- [verified this session] METR's Feb 24, 2026 update reported a follow-up from August 2025 with 57 developers (10 returning, 47 new). New recruits: about 4% speedup (CI -15% to +9%). Returning developers: about 18% speedup per METR's sign convention, with a wide CI that crosses zero. Some secondary sources flip the sign, so check METR's text before quoting a direction. — [METR uplift update](https://metr.org/blog/2026-02-24-uplift-update/); sign confusion noted in [braindetox.kr](https://braindetox.kr/en/posts/metr_developer_study_unreliable_signal_2026.html) and [DEV Community](https://dev.to/gabrielanhaia/metrs-ai-coding-speed-study-broke-too-many-developers-wouldnt-work-without-ai-5afm)
- [verified this session] METR calls the follow-up a weak signal because of severe selection effects. Developers had higher expectations of AI uplift and lower pay ($50/hr vs $150/hr). A reported 30-50% of developers held back some tasks because they didn't want to do them without AI, and METR is likely missing the heaviest AI adopters. METR nonetheless believes developers in early 2026 were more sped up than in early 2025, and it is redesigning the study (more intensive experiments, observational data). — [METR uplift update](https://metr.org/blog/2026-02-24-uplift-update/); [DEV Community summary](https://dev.to/gabrielanhaia/metrs-ai-coding-speed-study-broke-too-many-developers-wouldnt-work-without-ai-5afm)
- Unconfirmed: one blog claims the planned 2026 METR follow-up was shelved outright. This conflicts with METR's own "redesigning" language. — [DEV Community](https://dev.to/gabrielanhaia/metrs-ai-coding-speed-study-broke-too-many-developers-wouldnt-work-without-ai-5afm) vs [METR](https://metr.org/blog/2026-02-24-uplift-update/)

**METR task time-horizon trend (capability, not productivity)**
- [verified this session] METR's Nov 20, 2026 Q4 update puts the 50% time horizon at about 40 hours for GPT-6 Astra (95% CI 13-2645 h) and about 39 hours for Opus 5.5 (CI 12-1253 h). Under alternative time estimates both fall to about 29-32 h, and the verifiable TH2 subset reaches up to about 27 h. Doubling time is about 3.61 months (CI 2.08-4.94), roughly 110 days. — [METR Q4 2026 capability update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)
- [verified this session] Caveats from METR itself:
  - TH1.1 is saturated.
  - Only 9% of time estimates come from real human baselines; the rest are "quite speculative" researcher estimates.
  - Results are sensitive to methodology, and the confidence intervals are enormous.
  - Models do worse on higher-cost-to-build tasks and show weaker judgment than experts on hard-to-verify tasks.
  - The post explicitly does not measure real-world productivity and says it cannot determine how much AI currently speeds up AI R&D.
  — [METR Q4 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)
- [verified this session] METR's modelling note says reasonable alternative fits cut 50% horizons by up to 35%, and excluding public tasks cut Opus 4.6's horizon by 40%. — [METR note, Mar 2026](https://metr.org/notes/2026-03-20-impact-of-modelling-assumptions-on-time-horizon-results/)
- [verified this session] Earlier reference points: Opus 4.5 is about 320 minutes on TH1.1 (CI 170-729). Opus 4.6 is about 14.5 h, which METR said is "beyond the ability of METR to accurately measure" with that suite. — [METR time horizons](https://metr.org/time-horizons/); [LessWrong estimate](https://www.lesswrong.com/posts/WacuyurbABwNv8ziq/estimating-metr-time-horizons-for-claude-opus-4-6-and-gpt-5)

**Google / Microsoft / Accenture / GitHub Copilot**
- [prior knowledge] Peng et al. (2023), a GitHub Copilot lab RCT with 95 developers writing an HTTP server in JavaScript: the Copilot group finished 55.8% faster. It was a small, greenfield, self-contained task. — [arXiv 2302.06590](https://arxiv.org/abs/2302.06590)
- [prior knowledge] Cui, Demirer, Jaffe, Musolff, Peng & Salz ran three field RCTs at Microsoft, Accenture, and an anonymous Fortune 100 firm, with about 4,867 developers. Copilot access raised completed tasks (PRs) by about 26% on a pooled basis. Gains were larger for junior and short-tenure developers, and the estimates were noisy, with Accenture imprecise. — [SSRN/MIT "Effects of Generative AI on High-Skilled Work"](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf)
- [prior knowledge] Google internal RCT (Paradis et al. 2024), about 96 Google engineers on an enterprise-grade task: about 21% faster with AI features, with a wide CI. — [arXiv 2410.12944](https://arxiv.org/abs/2410.12944)
- [verified this session] Dillon, Jaffe, Immorlica & Stanton ran a 6-month cross-industry RCT of Microsoft 365 Copilot with 7,137 knowledge workers, half given access. It measured shifts in work patterns (e.g., less time on email) rather than a large output jump. — [NBER w33795](https://www.nber.org/system/files/working_papers/w33795/w33795.pdf)

**Customer support (Brynjolfsson, Li, Raymond)**
- [verified this session / prior knowledge] 5,179 customer-support agents at a Fortune 500 software firm, using a staggered rollout. AI assistance raised issues resolved per hour by 14-15%. Novice and low-skill agents gained about 34%, and the most experienced and skilled saw little gain or slight quality declines. Customer sentiment improved and attrition fell. Published in QJE 2025. — [MIT-hosted QJE version](https://economics.mit.edu/sites/default/files/2026-11/GenerativeAIatWork_qjae044.pdf); [NBER w31161](https://www.nber.org/papers/w31161)

**BCG "jagged technological frontier"**
- [prior knowledge] Dell'Acqua et al. (2023): 758 BCG consultants used GPT-4. On 18 tasks inside the frontier they completed 12.2% more tasks, 25.1% faster, with more than 40% higher quality, and bottom-half performers gained most (+43% vs +17%). On a task deliberately chosen to sit outside the frontier, AI users were 19 percentage points less likely to get the right answer. — [HBS Working Paper 24-013](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700)
- [verified this session] Dell'Acqua et al., "Cybernetic Teammate": a pre-registered field experiment with 776 Procter & Gamble professionals. Individuals with AI matched the performance of two-person teams without AI; published in Organization Science, June 2026. — [NBER w33641](https://www.nber.org/papers/w33641)
- [verified this session] Ju & Aral, "Collaborating with AI Agents": 2,234 participants randomized to human-human or human-AI-agent teams produced 11,024 ads. The Feb 2026 version reports about 50% more ads per worker and higher text quality for human-AI teams. Figures have changed across revisions. — [arXiv 2503.18238](https://arxiv.org/abs/2503.18238)

**Longitudinal enterprise study (late 2026)**
- [verified this session] He, Agarwal, Denisov-Blanch, Azaletskiy, Koyejo & Vasilescu, "AI Writes Faster Than Humans Can Review" (arXiv 2607.01904, v4 Dec 2026). A panel of 802 developers and 196,212 PRs from Jan 2024 to Apr 2026 at a mid-sized firm whose CTO mandated "2x merged PRs per engineer" in June 2025.
  - PR throughput barely moved at the mandate date, rose about 12% when each developer began using AI, and kept climbing; the 2x target was reached only in month 10.
  - Extra working days explain at most one-fifth of the increase.
  - PRs grew larger and skewed toward features and bug fixes.
  - Gains were similar across seniority and larger in repos created since 2022.
  - Load per reviewer doubled, and automated review overtook human review in coverage within months.
  - The design is observational, and throughput is only a proxy for productivity.
  — [arXiv 2607.01904](https://arxiv.org/abs/2607.01904)

**DORA 2025 (survey, correlational)**
- [verified this session] Nearly 5,000 respondents, 90% of whom use AI at work. Unlike 2024, AI adoption is now positively associated with delivery throughput and product performance, but still associated with higher delivery instability. In 2024, every 25% increase in AI adoption went with -1.5% throughput and -7.2% stability. DORA's framing: AI is an "amplifier" that exposes downstream weaknesses, and teams are speeding up faster than their systems can safely absorb. Higher AI adoption also went with higher individual effectiveness but similar burnout and friction. — [DORA 2025 report PDF](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf); [InfoQ](https://www.infoq.com/news/2025/09/dora-state-of-ai-in-dev-2025); [RedMonk](https://redmonk.com/rstephens/2025/12/18/dora2025/)

**Telemetry: Faros AI**
- [verified this session] Faros 2025 "AI Productivity Paradox", about 10,000 developers. High-adoption teams completed 21% more tasks and merged 98% more PRs, but PR review time rose 91%. Bugs per developer rose about 9% and PR size about 154%. There was no measurable company-level improvement. — [Faros 2025](https://www.faros.ai/blog/ai-productivity-paradox-report-2025)
- [verified this session] Faros 2026 "Acceleration Whiplash" covers 22,000 developers on more than 4,000 teams over two years, comparing each organization's lowest- vs highest-adoption periods.
  - Throughput: epics per developer +66%, task throughput +33.7%, PR merge rate +16.2%.
  - Code acceptance: AI code acceptance went from 20% to 60%.
  - Churn: the deleted-to-added line ratio rose 861%.
  - Incidents: incidents-to-PR ratio +242.7%, monthly incidents +57.9%.
  - Bugs: bugs per developer +54%.
  - Review: median time to first review +156.6%, average review time +199.6%, median time in review +441.5%.
  - Unreviewed merges: up 31.3%.
  - Workflow: daily PR contexts per developer +67.4%, stale in-progress tasks +26%.
  - Caveat: Faros sells the measurement platform, so there is a vendor conflict of interest, and the incident ratio is not a probability. — [Faros 2026 takeaways](https://faros.ai/blog/ai-acceleration-whiplash-takeaways)

### Inferences
- The "10x" claim has no support in any controlled study found. The largest rigorous effects are about 15-55% on bounded tasks, and up to about 2x on throughput proxies after months of adoption, for example the enterprise 2x mandate study taking 10 months.
- Individual speed gains are increasingly real by late 2026. METR itself now believes the slowdown has likely reversed. But team and organizational throughput is limited by review, integration, and stability, which looks like a classic "theory of constraints" bottleneck shift (DORA, Faros, arXiv 2607.01904 all converge on this).
- Self-reported speedups are unreliable. METR found a gap of about 40 percentage points between how fast developers felt and how fast they measured.
- Capability benchmarks (time horizons) are rising fast, but they do not translate one-to-one into productivity. METR says explicitly that it does not measure that.

### Gaps
- No clean 2026 RCT of autonomous coding agents (Claude Code, Codex-style agents) on experienced developers in real repos was found. METR's redesign results had not been located as of this research.
- The full Faros 2026 report PDF was not read; PR-size figures for 2026 were not confirmed.
- No independent replication of the vendor telemetry was found.

## Organizational-level outcomes: ROI, adoption, macro productivity

### Takeaway
At the firm and economy level, measured gains are modest. About 20% of US firms report using AI in a business function. Self-reported time savings come to about 2% of work hours, which implies roughly a 1-1.3% productivity lift, not visible in official statistics. Headline failure claims like "95% of pilots get zero return" are methodologically weak. And low-quality AI output ("workslop") imposes real hidden costs.

### Cited Findings
- [verified this session] MIT NANDA's "GenAI Divide: State of AI in Business 2025" claims 95% of organizations get zero return from GenAI despite $30-40B in spending. Critics note:
  - The 95% figure is offered with little explanation of how it was calculated.
  - The sample is described inconsistently: 52 structured interviews, a survey of 153 or 350 people, and about 300 public deployments.
  - Success definitions vary across organizations.
  - There are potential conflicts, since NANDA promotes agentic protocols.
  — [HPCwire critique](https://www.hpcwire.com/bigdatawire/2025/09/04/mit-report-flags-95-genai-failure-rate-but-critics-say-it-oversimplifies/); [The Register](https://www.theregister.com/2025/08/18/generative_ai_zero_return_95_percent); [AI Realist Substack](https://msukhareva.substack.com/p/genai-has-little-to-no-return-on)
- [verified this session] Workslop (Stanford Social Media Lab + BetterUp, published in HBR, Sept 2025). Of 1,150 US full-time workers, 40% received AI "workslop" in the past month. Each incident takes about 1 h 56 min to fix, costing about $186 per worker per month, or about $9M a year for a 10,000-person firm. All figures are self-reported. Recipients rated senders as less capable and less trustworthy. — [Axios](https://www.axios.com/2025/09/24/ai-workslop-workplace-efficiency-study); [BetterUp](https://www.betterup.com/workslop); [Entrepreneur](https://www.entrepreneur.com/business-news/ai-workslop-is-a-9-million-issue-stanford-betterup-study/497483)
- [verified this session] A June 2026 HBR follow-up warns that workslop causes "knowledge decay" inside firms. — [The Next Web](https://thenextweb.com/news/ai-workslop-knowledge-decay-harvard-business-review-productivity)
- [verified this session] Census BTOS: the national AI use rate was 19.8% as of May 3, 2026. Information was 39.7%, Finance and Insurance 33.9%, firms with 250+ employees 37%, and the smallest firms under 20%. Growth since December 2025 was concentrated in firms with at least 20 employees. — [Census, May 2026](https://census.gov/library/stories/2026/05/ai-use-businesses.html)
- [verified this session] In Nov 2025 the BTOS question changed from AI use "in producing goods or services" to use "in any business function", roughly doubling the measured rate. Pre- and post-change figures are not comparable. — [Fed FEDS Note, Apr 2026](https://www.federalreserve.gov/econres/notes/feds-notes/monitoring-ai-adoption-in-the-u-s-economy-20260403.html); [Minneapolis Fed](https://www.minneapolisfed.org/article/2026/ai-adoption-in-business-grows-steadily-but-unevenly)
- [verified this session] A Census working paper finds 18% of firms use AI, or 32% weighted by employment. About 96% of AI-using firms report no change in headcount. — [CES-WP-26-25](https://www.census.gov/library/working-papers/2026/adrm/CES-WP-26-25.html); [Minneapolis Fed](https://www.minneapolisfed.org/article/2026/ai-adoption-in-business-grows-steadily-but-unevenly)
- [verified this session] St. Louis Fed (Bick, Blandin, Deming): 1.3-5.4% of work hours were GenAI-assisted, and self-reported time savings imply about a 1.1% aggregate productivity gain, about 33% more productive per hour of use. — [St. Louis Fed, Feb 2025](https://www.stlouisfed.org/on-the-economy/2025/feb/impact-generative-ai-work-productivity)
- [verified this session] The St. Louis Fed tracker (Aug 2026) shows weekly work use of GenAI rising from 28.2% (Q3 2024) to 39.2% (Q2 2026). Hours saved rose from 1.6% to 2.2% of work hours. These are self-reported and may overstate gains if saved time isn't redeployed. — [FRED Blog, Aug 2026](https://fredblog.stlouisfed.org/2026/08/does-generative-ai-save-time-at-work/)
- [verified this session] ITIF notes that official productivity statistics show no marked AI-driven increase yet. — [ITIF](https://itif.org/publications/2025/05/09/frequent-generative-ai-users-report-saving-hours-weekly-at-work/)
- [verified this session] Anthropic Economic Index.
  - Sept 2025: 77% of business API use was automation-pattern, vs about 50% on Claude.ai.
  - Jan 2026 (Nov 2025 data): augmentation edged above half of Claude.ai conversations, and the top 10 API tasks rose to 32% of traffic. One secondary summary puts enterprise API use at about 75% automation; this was not confirmed from the primary source.
  - Mar 2026 (Feb 2026 data): augmentation rose slightly on both surfaces, and automation dropped sharply in first-party API data, partly an artifact of Claude Code splitting coding into many smaller calls.
  — [AEI Sept 2025](https://www.anthropic.com/research/anthropic-economic-index-september-2025-report); [AEI Jan 2026](https://www.anthropic.com/research/anthropic-economic-index-january-2026-report); [AEI Mar 2026](https://www.anthropic.com/research/economic-index-march-2026-report)
- [prior knowledge] OpenAI/NBER "How People Use ChatGPT" (Chatterji et al., Sept 2025), using privacy-preserving classification of about 1.5M conversations. Non-work messages grew to about 73% by mid-2025. Messages split into about 49% "Asking", 40% "Doing", and 11% "Expressing". Work use concentrates on writing, and on decision support for educated professionals. — [NBER w34255](https://www.nber.org/papers/w34255)

### Inferences
- Adoption is broad among individuals (about 40% weekly work use) but shallow among firms (about 20%). The aggregate productivity signal (about 1-1.3%, self-reported) is real but an order of magnitude away from "10x".
- The 95% failure stat should not be cited as solid evidence. Its opposite, sweeping ROI claims from vendor surveys, is similarly weak. The best organizational evidence is the Census, Fed, and telemetry data, which show modest, uneven gains.
- Anthropic and OpenAI usage data show that much use is augmentation or advice-seeking rather than full delegation to an agent, though API and agentic use leans toward automation.

### Gaps
- No rigorous 2026 study of firm-level ROI from agent deployments (causal, not survey) was found.
- 2026 updates to MIT NANDA, and independent replications, were not found.
- The OpenAI figures were not re-verified this session.

## Hidden costs: review burden, quality and security, deskilling, cognitive offloading, burnout, trust

### Takeaway
The costs move downstream. More code and more documents create more review load, more instability and incidents, more security flaws, and lower-quality "slop". There is early (small-sample) evidence of reduced cognitive engagement and over-trust. Trust and coordination costs show up in teams as well as individuals.

### Cited Findings
- [verified this session] Review bottleneck figures:
  - The 2x-mandate study found load per reviewer doubled, and automated review overtook human review. — [arXiv 2607.01904](https://arxiv.org/abs/2607.01904)
  - Faros 2026: median time in review +441.5%, unreviewed merges +31.3%, incidents per PR +242.7%. — [Faros 2026](https://faros.ai/blog/ai-acceleration-whiplash-takeaways)
- [verified this session] DORA 2025: AI adoption is still associated with increased delivery instability. — [DORA 2025](https://services.google.com/fh/files/misc/2025_state_of_ai_assisted_software_development.pdf)
- [verified this session] Veracode 2025 tested 80 curated coding tasks across 100+ LLMs. AI-generated code had security flaws in 45% of cases, Java over 70%. Models failed to defend against XSS 86% of the time and log injection 88%. Newer or larger models were not more secure. This is a benchmark of isolated tasks, not production code. — [Veracode press release](https://www.veracode.com/press-release/ai-generated-code-poses-major-security-risks-in-nearly-half-of-all-development-tasks-veracode-research-reveals/); [Help Net Security](https://www.helpnetsecurity.com/2025/08/07/create-ai-code-security-risks/)
- [verified this session] MIT Media Lab, "Your Brain on ChatGPT" (Kosmyna et al., arXiv 2506.08872, not peer-reviewed). 54 participants wrote essays in LLM, search, or brain-only conditions, and 18 completed session 4. The LLM group showed the weakest EEG connectivity and poorer recall of their own essays. Scientific American cautions that it is a few dozen people over a short time and says nothing about long-term effects. — [MIT Media Lab](https://www.media.mit.edu/publications/your-brain-on-chatgpt/); [Scientific American](https://www.scientificamerican.com/article/does-using-chatgpt-really-change-your-brain-activity/)
- [prior knowledge] Microsoft Research and CMU (Lee et al., CHI 2025) surveyed 319 knowledge workers about 936 tasks. Higher confidence in GenAI was associated with less critical thinking, while higher self-confidence was associated with more. — [Microsoft Research](https://www.microsoft.com/en-us/research/publication/the-impact-of-generative-ai-on-critical-thinking-self-reported-reductions-in-cognitive-effort-and-confidence-effects-from-a-survey-of-knowledge-workers/)
- [prior knowledge] BCG frontier study: on the out-of-frontier task, consultants using AI were 19 percentage points less likely to be correct. This is evidence of over-trust when AI is confidently wrong. — [HBS WP 24-013](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700)
- [verified this session] Workslop damages team trust: recipients view senders as less capable and reliable, and each incident costs about 2 hours of rework. — [BetterUp](https://www.betterup.com/workslop); [Axios](https://www.axios.com/2025/09/24/ai-workslop-workplace-efficiency-study)
- [verified this session] Faros 2026 workflow signs: context switching up, with daily PR contexts per developer +67.4%, work restarts +13.8%, and stale tasks +26%. This is consistent with the attention fragmentation and coordination costs of "running many agents". — [Faros 2026](https://faros.ai/blog/ai-acceleration-whiplash-takeaways)
- [verified this session] DORA 2025: higher AI adoption is associated with similar burnout levels, neither better nor worse. — [Splunk DORA review](https://splunk.com/en_us/blog/learn/state-of-devops.html)
- [verified this session] METR found 30-50% of developers unwilling to do some tasks without AI. This suggests dependence or habituation, and possibly preference rather than deskilling. — [DEV Community summary of METR](https://dev.to/gabrielanhaia/metrs-ai-coding-speed-study-broke-too-many-developers-wouldnt-work-without-ai-5afm)

### Inferences
- The strongest hidden-cost evidence is in software, where telemetry exists: review time, churn, incidents, and unreviewed merges. In other knowledge work, the evidence is mostly self-reported (workslop) or small-sample (EEG).
- Organizations that measure only output (PRs, documents) will overstate gains. Net productivity requires subtracting verification and rework costs, which current studies rarely do.
- The burnout evidence specific to "always running agents" pressure is thin. DORA shows no burnout change, while the Faros context-switching metrics hint at strain.

### Gaps
- No large rigorous study of long-term deskilling (e.g., junior developer skill formation over 1+ years) was found this session.
- No peer-reviewed study specifically on burnout from agent-supervision workloads was found.
- The security of agent-written code in production (as opposed to benchmark tasks) was not covered by a located 2026 study.

## Where the gains are real and large

### Takeaway
The gains are largest for novices and lower performers, for well-defined, self-contained, or greenfield tasks inside the model's "frontier", for writing, ideation, and content production, and for customer support. Gains are small, zero, or negative for experts on complex, familiar, mature systems, and for tasks outside the frontier where AI is confidently wrong.

### Cited Findings
- [verified this session / prior knowledge] Customer support: +14-15% overall, about +34% for novices, little gain for top agents. — [Brynjolfsson et al., QJE](https://economics.mit.edu/sites/default/files/2026-11/GenerativeAIatWork_qjae044.pdf)
- [prior knowledge] BCG consultants: inside the frontier, +12.2% tasks, +25.1% speed, more than 40% quality, with bottom-half performers gaining about 43% vs about 17% for the top half. Outside the frontier, accuracy fell 19 percentage points. — [HBS WP 24-013](https://www.hbs.edu/faculty/Pages/item.aspx?num=64700)
- [prior knowledge] Copilot field RCTs: about 26% more completed tasks, with larger gains for junior and short-tenure developers. — [Cui et al.](https://economics.mit.edu/sites/default/files/inline-files/draft_copilot_experiments.pdf)
- [prior knowledge] Greenfield lab task: 55.8% faster. — [Peng et al. 2023](https://arxiv.org/abs/2302.06590)
- [verified this session] In the 2x-mandate panel, gains were similar across seniority (which goes against the novices-gain-most pattern for agentic-era coding) and larger in newer repos created since 2022. — [arXiv 2607.01904](https://arxiv.org/abs/2607.01904)
- [prior knowledge] METR 2025: experienced experts on their own large mature repos were about 19% slower, the strongest counter-case. — [METR 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- [verified this session] Teams: individuals with AI matched non-AI teams at P&G, and human-AI-agent teams produced about 50% more ads per worker. — [NBER w33641](https://www.nber.org/papers/w33641); [arXiv 2503.18238](https://arxiv.org/abs/2503.18238)
- [verified this session] Sector concentration: Information (39.7%) and Finance (33.9%) lead firm adoption. — [Census](https://census.gov/library/stories/2026/05/ai-use-businesses.html)

### Inferences
- The leveling effect, where novices gain most, is robust in the copilot and chat-assistant era (2023-2025). The 2026 agentic-era panel suggests gains may be spreading more evenly across seniority, which is a possible shift worth flagging as tentative (one observational study).
- The best-supported summary: AI reliably compresses the time for well-specified, verifiable sub-tasks. Whether that becomes team or organizational productivity depends on whether review, integration, and quality systems scale. Most evidence says they currently do not, at least not automatically.

### Gaps
- Strong evidence for non-software knowledge work in the agentic era (2026: legal, finance, research analysts using autonomous agents) from causal studies was not found.
- Little rigorous evidence was found on which specific agent workflows (parallel agents, background agents) produce net gains after review costs.
