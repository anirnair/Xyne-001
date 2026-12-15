# AI agents and day-to-day knowledge work in go-to-market (sales, support/success, marketing), as of 15 December 2026

Evidence labels used throughout: **[measured]** = observed data/experiment; **[survey]** = survey or self-reported; **[company claim]** = vendor/company-reported figure; **[anecdote]** = individual practitioner/user account; **[secondary]** = blog/aggregator summary that I could not trace to a primary source. Dates are given where known; items before mid-2026 are flagged "older".

Overall caveat: most granular numbers in this space come from vendors selling into it (Gartner, Salesforce, Five9, Twilio, Zendesk, Intercom, Jasper, Uberall, cold-email tool vendors). Independent, measured outcome data on AI agents in GTM is scarce; the strongest independent measured evidence I found is in marketing (randomized studies on AI search click-through), not support or sales.

## Q1. Customer support: how far has agent resolution gone, what happens to human staff, what did the Klarna-style reversals teach, measured vs claimed outcomes, and how do AI-to-human handoffs work?

### Takeaway
Autonomous resolution is real and is now priced per outcome (Zendesk, Sierra), but published "resolution rates" (roughly 60-80%) are vendor-defined and drop sharply in independent comparisons (roughly 40-50%). Human support jobs are being reshaped more than cut: humans take escalations, run QA on the AI agent, and maintain the knowledge it uses. The weakest point is the AI-to-human handoff, where customers report repeating themselves while leaders believe context is preserved.

### Cited Findings

**Customer behavior and attitudes (Gartner, 2026)**
- [survey] Gartner surveyed 3,566 B2B and B2C customers (fielded Feb-Mar 2026; release dated 4 Aug 2026). 87% say companies using GenAI for service must provide access to a human. 50% say GenAI makes interactions easier. 58% of GenAI users have used it to complete a task on their behalf (74% in B2B). In their most recent service interaction, customers were about 3x more likely to use third-party GenAI (ChatGPT, Gemini, Copilot) than a company chatbot. Customers forced through repeated failed AI attempts before reaching a person are less likely to use the tool again. Gartner's Eric Keller: "Service leaders should not use GenAI as a mandatory first step for every issue." Gartner recommends GenAI "collects information, understands intent and attempts resolution only when confidence is high" — [CMSWire reprint of Gartner release](https://www.cmswire.com/the-wire/gartner-survey-finds-87-of-customers-say-companies-using-genai-for-customer-service/); [Gartner release](https://www.gartner.com/en/newsroom/press-releases/2026-08-04-gartner-survey-finds-87-percent-of-customers-say-companies-using-genai-for-customer-service-must-provide-access-to-a-human-agent0)
- [survey] A Gartner release of 8 July 2026 reports service leaders invested a median 12% of their 2025 budget in AI, the highest of 10 functions assessed. It repeats the finding that customers are 3x more likely to use third-party GenAI than company chatbots. I could not fetch the full page (HTTP 403); figures are from the search snippet — [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-07-08-gartner-survey-finds-customers-are-three-times-more-likely-to-use-third-party-genai-than-company-provided-chatbots-for-customer-service)
- [survey, older: Dec 2025] Gartner survey of 321 service leaders: 85% are expanding human agents' responsibilities, and only 20% had reduced agent staffing because of AI — [Yahoo Finance/Gartner release](https://finance.yahoo.com/sectors/technology/articles/gartner-survey-finds-85-support-073000804.html); [Macha summary](https://www.getmacha.com/blog/ai-customer-service-staffing-statistics). Secondary sites report this survey inconsistently.

**Resolution rates: vendor claims vs. independent comparisons**
- [company claim] Intercom markets Fin at a 76% average resolution rate across 12,000+ businesses. Another Fin page cited 71% across 7,000+ customers, and both were live in 2026 — [Fin vs Sierra page](https://fin.ai/learn/fin-vs-sierra); [My AskAI guide](https://myaskai.com/blog/intercom-fin-ai-agent-complete-guide-2026)
- [secondary] Comparison blogs report independent tests and Intercom's own case studies clustering at 38-53% (another says 42-50%). The gap comes mostly from how "resolution" is defined (for example, whether abandoned conversations count) — [Drag comparison](https://www.dragapp.com/blog/ai-support-agents-compared/); [My AskAI](https://myaskai.com/blog/intercom-fin-ai-agent-complete-guide-2026)
- [company claim/secondary] Sierra publishes no aggregate methodology. Its customer examples include Airtable at about 80%. Decagon publishes no aggregate rate (Substack is cited at above 90%). A "controlled Vanta evaluation" reportedly had Fin at 73% vs Decagon at 49%; it appears in vendor-adjacent comparisons and is unverified — [Drag comparison](https://www.dragapp.com/blog/ai-support-agents-compared/)
- [company claim] Salesforce's own help site (Agentforce as "Customer Zero"): 4.3M inquiries by June 2026, with about 70% resolved without a human, down from a reported 83% in Dec 2024. One analysis attributes the drop to a change in counting method: the later figure includes conversations customers abandon — [Transformation Playbook](https://transformationplaybook.ai/blog/salesforce-agentforce-customer-zero); [Lumiary case](https://lumiary.ai/cases/salesforce-agentforce-help-site)
- [company claim, older: Sep 2025] Marc Benioff said Salesforce's support organization fell from about 9,000 to about 5,000 people after Agentforce. Analysts note this mixes non-backfilling, redeployment and layoffs — [Cloudspress](https://www.cloudspress.com/salesforce-says-ai-agents-helped-reduce-customer-support-headcount-by-4000/)
- [company claim] Zendesk expanded outcome-based pricing at Relate 2026, charging only for "verified" resolutions. Each one is confirmed by a separate AI evaluation model. Later in 2026 it launched the "Outcome AI Platform" and "Zendesk Unlimited" (unlimited seats), moving away from per-seat pricing. Zendesk claims it can automate "up to 84%" of requests — [The Next Web](https://thenextweb.com/news/zendesk-outcome-ai-platform-pay-per-result); [TechRadar](https://www.techradar.com/pro/zendesk-links-ai-pricing-to-verified-resolution-outcomes); [Futurum](https://futurumgroup.com/insights/zendesk-launches-outcome-ai-platform-and-zendesk-unlimited/)
- [company claim] Zendesk's internal "Zen on Zen" deployment reports over 60% autonomous resolution, a 30% cut in manual ticket volume, a 20% CSAT increase and more than double transactional NPS. Futurum warns that outcome pricing "could backfire" if verifiable outcomes don't hold at scale. In Futurum's own survey, 18.7% of respondents who named pricing model as a selection criterion use outcome-based pricing for core software [survey] — [Futurum](https://futurumgroup.com/insights/zendesk-bets-on-autonomous-ai-agents-outcome-pricing-to-upend-service-models/)

**Market and investor signals (support agents)**
- [company claim] Sierra announced a $1.75B Series F at a $30B valuation on 23 Nov 2026, led by Greenoaks and Lightspeed. It had disclosed more than $400M ARR on 30 Oct 2026, about 75x ARR. Its May 2026 round was $950M at about $15.8B. Sierra bills per outcome — [CMSWire](https://www.cmswire.com/contact-center/sierra-hits-30b-valuation-on-175b-series-f/); [TechCrunch, May 2026](https://techcrunch.com/2026/05/04/sierra-raises-950m-as-the-race-to-own-enterprise-ai-gets-serious); [Tech Times](https://techtimes.com/articles/331379/20261124/ai-customer-service-startup-sierra-raising-30b-valuation-75-times-revenue-billing-per-outcome.htm)
- [company claim/secondary] Decagon was valued at $4.5B in Jan 2026 after a $250M Series D led by Coatue and Index. Estimated annualized revenue was about $100M by Aug 2026, up from $44M at the end of 2025 (Sacra estimate). The Information reported in Nov 2026 that Decagon was testing a round at about $6B while weighing interest from potential buyers (single report, unverified) — [Sacra](https://sacra.com/c/decagon/); [Wikipedia](https://en.wikipedia.org/wiki/Decagon_(company)); [NewMarketPitch](https://newmarketpitch.com/blogs/news/agentic-ai-decagon-vs-sierra)

**What happens to human support staff**
- [company claim, older: Nov 2025] Intercom says human support work is shifting "from answering questions to designing and improving the system that answers them." It names new roles: AI operations lead (owns AI performance and prioritizes fixes), knowledge manager (maintains the content the AI relies on), conversation designer (tone and handoff logic), and support automation specialist (builds the actions the AI can execute). Customer examples include a "Fin Ops" specialist at Dotdigital and "Digital Support Engineer" roles at The Access Group. QA moves from reviewing individual conversations to reviewing the AI agent's behavior. Workforce management plans capacity around "automation coverage" — [Intercom blog](https://www.intercom.com/blog/the-customer-service-roles-ai-needs-to-succeed); [Intercom vol. 04](https://www.intercom.com/blog/establish-systems-and-structure-that-sustain-ai-performance)
- [company claim/secondary] AI QA tools (MaestroQA, Playvox) are described as auto-scoring 100% of interactions instead of the traditional 2-5% manual sample. This creates QA analyst work that calibrates the AI scoring. Vendors also describe "AI QA reviewer" roles that monitor flagged responses and tune behavior — [Rework](https://resources.rework.com/libraries/ai-for-customer-service/ai-and-support-team-roles); [Alhena](https://alhena.ai/blog/upskill-support-agents-ai-operator/)

**Klarna-style reversals (older: May 2025)**
- [company claim/press] In May 2025, Klarna's CEO told Bloomberg the company was recruiting human agents again because its AI-first approach had lowered quality; "cheaper" AI was not as good. Klarna says it remains "AI-first" — [Fortune](https://dc.fortune.com/2025/05/09/klarna-ai-humans-return-on-investment/). The new roles are remote, gig-style ("Uber-type") positions aimed at students, rural residents and Klarna users — [TechSpot](https://www.techspot.com/news/107881-klarna-hiring-humans-again-ai-replacements-fail-deliver.html). Fast Company reports satisfaction fell and staff from other departments were pulled in to answer tickets (article date not confirmed) — [Fast Company](https://fastcompany.com/91468582/klarna-tried-to-replace-its-workforce-with-ai)
- I found no 2026 follow-up measuring how Klarna's hybrid model performed.

**Handoffs from AI to human (context loss)**
- [survey] Five9 2026 Business Leaders CX Report (3,600 respondents: 600 business decision-makers and 3,000 consumers; US, UK, Germany), as reported by CMSWire on 5 Aug 2026:
  - 96% of decision-makers say their organization preserves context in AI-to-human handoffs, yet 83% of consumers say they have to repeat themselves after transfer (35% "often or always").
  - Friction points decision-makers report: customers repeat information (37%), agents can't see the prior AI conversation (37%), transfer glitches (35%), context lost across channels (34%), transcript inaccuracies (30%), redaction-driven context loss (30%).
  - 28% of consumers are unlikely to use AI service again because of the transition.
  - Trust that AI can resolve an issue is 55% when a clear human option exists vs 26% without one.
  - Five9's recommendation is to treat the handoff "as a product, not a transfer."
  — [CMSWire](https://www.cmswire.com/customer-experience/customers-the-ai-handoff-is-broken-contact-center-leaders-wont-hear-it/)
- [survey, vendor] Twilio reports 76% of consumers say the human agent they reach has little-to-no context about their issue, and 74% repeat themselves to AI agents — [Twilio](https://www.twilio.com/en-us/blog/insights/ai-to-human-handoff-context)
- [company test] Alhena's 2026 stress test of 15 live deployments found a "handoff cliff" in 4: the AI escalated without passing context, which Alhena argues is worse than no AI because the customer explains twice. Alhena sells handoff tooling — [Alhena](https://alhena.ai/blog/ai-to-human-handoff/)
- [secondary] Five9's analysis names poor integration between service systems and inaccurate AI-generated summaries as the two main sources of context loss — [CRM Buyer](https://www.crmbuyer.com/story/ai-customer-service-when-the-handoff-becomes-the-hang-up-177746.html)
- [anecdote, ~mid-2026] Ask HN "Will low quality AI customer support be the new normal?":
  - Users describe AI-agent "useless loop[s]" until "begging" for a human.
  - A utility voice bot would not take or transfer a downed power line report even after "emergency" and "public hazard."
  - One user got the right Amazon support URL from Gemini after Amazon's own support failed (third-party GenAI as a workaround, matching Gartner's 3x finding).
  - Voice agents struggle with British regional accents.
  - "ai support is the new elevator music."
  — [HN mirror](https://hn.svelte.dev/item/48087925)

### Inferences
- The industry's economics are moving from "seats" (paying per human agent) to "outcomes" (paying per resolved conversation). That makes the definition and verification of "resolved" the main contested point: Salesforce's 83% to 70% re-count and the 76% vs 40-50% Fin gap are both definition fights. Expect auditable resolution to become a buying criterion.
- Customers now often start service in ChatGPT/Gemini and come to the company only to transact (Gartner). The company's AI agent is therefore increasingly the second stop and gets the harder, account-specific cases.
- Human support roles are moving toward three jobs: handling exceptions (escalations), supervising the AI (QA and tuning), and maintaining its knowledge. This works like an editor-and-curator model rather than front-line answering. Staffing changes come mostly through not backfilling roles rather than announced layoffs.
- The handoff is where "agent work tied to a record" matters most. Context loss happens when the AI conversation is not attached, in full, to the ticket the human opens (redaction, channel switches, bad summaries).

### Gaps
- No independent, cross-vendor measured study of resolution rate or CSAT for Sierra, Decagon, Fin, Zendesk or Agentforce. All figures are vendor claims or vendor-adjacent comparisons.
- No 2026 data on the Klarna outcome or other named reversals. Gartner's earlier prediction about organizations abandoning plans to cut service staff was not verified in this pass.
- A reported Salesforce "Senior Agent Manager" job posting (June 2026, owning the Help Agent resolution rate) appeared only in a search summary; I could not trace its source.
- Little non-US data. The Five9 survey covers US/UK/DE, and the Gartner customer survey's geography was not stated in the copy I read.

## Q2. Sales: did AI SDRs work or backfire, how are AEs using agents for research/call prep/CRM hygiene, and what do sellers and buyers complain about?

### Takeaway
Fully autonomous AI SDRs largely disappointed. 11x's credibility crisis, high reported churn, worsening deliverability and buyers who recognize AI outreach pushed teams toward "AI drafts, human sends" and signal-based targeting. The durable seller use cases are research, call prep and CRM updates. Even there, the binding constraint is data quality and disconnected systems, not the model. Buyers want to self-serve but use human reps to check what AI told them.

### Cited Findings

**AI SDRs**
- [press, older: Mar 2025] TechCrunch reported that 11x showed logos of companies that were not customers (ZoomInfo, Airtable). ZoomInfo said its one-month trial "performed significantly worse than our SDR employees." Reporting also alleged inflated ARR: contracts past the three-month trial totaled about $3M against a claimed $14M ARR — [Leadgen Economy summary](https://www.leadgen-economy.com/blog/ai-sdr-cancellation-wave-failure-forensics/); [lemlist review](https://www.lemlist.com/blog/11x-ai-review)
- [secondary] 11x replaced its CEO (CTO Prabhav Jain took over) and was still selling in Sept 2026. Trackers show product launches (a "Campaign Strategist") and an "expanded vision" announcement (14 Oct 2026), plus published proof points (75% pipeline lift, 4x reply rates [company claim]) — [lemlist review](https://www.lemlist.com/blog/11x-ai-review); [Industry Lens tracker](https://industry-lens.com/companies/11x)
- [secondary, partly sourced] AI SDR tool churn of 50-70% a year, about double human SDR turnover, attributed to UserGems (2026). The same article's "50-70% of managed AI SDR contracts cancel within 90 days" is the author's synthesis, not data. 12-18% of AI-generated emails contained a factual error in a controlled test (attributed to a Coldreach 2026 review). Reply-rate, cost-per-meeting and conversion figures in the piece are unsourced — [Leadgen Economy](https://www.leadgen-economy.com/blog/ai-sdr-cancellation-wave-failure-forensics/)
- [conflicting secondary] Artisan and LinkedIn: one account says LinkedIn restricted Ava-driven outreach in Q1 2026 for volume patterns. Another, citing TechCrunch and Artisan's CEO, says the ban was over trademark use and data brokers scraping LinkedIn, not AI spam, and that Artisan was reinstated in Jan 2026. An Amplemarket "0/21 deliverability" audit of Artisan (Mar 2026) is a competitor claim I could not verify — [Death to Cold Emails](https://deathtocoldemails.com/ai-sdr-post-mortem/); [Tomba](https://tomba.io/blog/11x-vs-artisan)
- [measured on vendor platform data; definitions differ] Cold email reply rates in 2026:
  - Instantly: 3.43% average, top performers above 10%, "stable" despite rising volume — [Instantly](https://instantly.ai/cold-email-benchmark-report-2026)
  - SmartReach: about 3.4%, down from about 5% (2025) and 8.5% (2019) — [SmartReach](https://smartreach.io/blog/cold-email-statistics/)
  - Belkins: 0.45% on strict net-new 2025 campaigns, drifting down — [Belkins](https://belkins.io/blog/cold-email-response-rates)
  - Hunter: 4.5% replies per recipient (31M emails, 2025) — [Hunter](https://hunter.io/the-state-of-cold-email)
  - Smartlead: 0.74% for the typical sender — [Smartlead](https://www.smartlead.ai/benchmarks)
- [older, policy] Google and Yahoo bulk-sender rules (Feb 2024, tightened 2025): senders of more than 5,000 messages/day to Gmail must keep spam complaints below 0.3%. This caps high-volume autonomous SDR sending — [Leadgen Economy, citing Google/Yahoo](https://www.leadgen-economy.com/blog/ai-sdr-cancellation-wave-failure-forensics/)
- [secondary/anecdote] Buyers now "pattern-match" AI outreach and delete it faster than old templates. "AI slop" describes emails that look customized but say nothing specific; an r/SaaS commenter in early 2026 said AI first lines read as obviously generated. Vendors now push "AI drafts, human sends" hybrids. One described a fully AI campaign that worked briefly, then died as deliverability tightened — [SalesPipe](https://salespipe.co/blog/ai-for-cold-email-personalization-how-to-use); [FirstSales](https://firstsales.io/blog/ai-drafts-human-sends-hybrid-outbound/); [Forecastable](https://forecastable.com/ai-outbound-sales/)
- [legal, older context] The FTC settled with Air AI on 24 Mar 2026 over business-opportunity marketing claims ($18M judgment, largely suspended). This concerns marketing claims, not AI SDR tooling itself — [Leadgen Economy, citing FTC](https://www.leadgen-economy.com/blog/ai-sdr-cancellation-wave-failure-forensics/)

**Seller use of AI and agents (Salesforce State of Sales, published 3 Feb 2026; fielded Aug-Sep 2025; 4,050 sales pros in 22 countries) [survey, vendor]**
- 54% of sellers have used agents, and nearly 9 in 10 plan to by 2027. 87% of sales orgs use some AI. 55% use AI for prospecting.
- Sellers expect agents to cut prospect research time by 34% and email drafting by 36% once fully implemented (expectation, not measured).
- Sellers spend only 40% of their time selling (Gen Z 35%). 48% lack bandwidth for adequate cold outreach. Nearly half call cold calling the worst part of the job.
- 51% of sales leaders with AI say disconnected systems slow their AI initiatives. 74% are focused on data cleansing. 79% of high performers prioritize data hygiene vs 54% of underperformers.
- 46% rarely get feedback on sales conversations, and 47% lack roleplay before calls.
- [company claim] Salesforce's own agents contacted 130,000 leads and created 3,200 opportunities in four months.
— [Salesforce](https://www.salesforce.com/news/stories/state-of-sales-report-announcement-2026/)

**Buyers (Gartner, 2026) [survey]**
- Release of 20 May 2026 (about 645 B2B buyers, Aug-Sep 2025): 69% turn to sales reps to validate AI-generated insights. Reps beat GenAI by 28 points on moving a purchase forward, 32 on confidence and 39 on understanding needs. 51% say they are more likely to meet misleading information from GenAI vs 49% from reps — [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-20-gartner-survey-finds-sixty-nine-percent-of-b-two-b-buyers-turn-to-sales-reps-to-validate-ai-generated-insights); [Demand Gen Report](https://www.demandgenreport.com/industry-news/news-brief/gartner-ai-is-reshaping-b2b-buying-but-human-sellers-still-close-the-confidence-gap/53046/)
- Release of 9 Mar 2026: 67% of B2B buyers prefer a rep-free experience — [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-03-09-gartner-sales-survey-finds-67-percent-of-b2b-buyers-prefer-a-rep-free-experience)
- Release of 20 May 2026: sales organizations that provide AI-enabled next-best-actions are 2.6x more likely to achieve commercial growth (headline only; correlational) — [Gartner](https://www.gartner.com/en/newsroom/press-releases/2026-05-20-gartner-survey-finds-sales-organizations-that-provide-ai-enabled-next-best-actions-are-two-point-six-times-more-likely-to-achieve-commercial-growth)

**CRM hygiene, call prep, write-back**
- [company claim] Call-recording and revenue tools (Sybill, BuildBetter, Salesman AI and others) now write call data into CRM fields automatically. Sybill claims 30+ fields written to Salesforce, HubSpot, Zoho or Dynamics — [Sybill](https://www.sybill.ai/blogs/how-to-get-sales-team-to-update-crm)
- [anecdote] A G2 reviewer of Clari complains MEDDIC values (a deal-qualification framework) captured from conversation intelligence cannot be written back to Salesforce fields — [Oliv AI roundup](https://www.oliv.ai/blog/best-ai-for-sales-calls)
- [survey, secondary] Validity's 2026 report: 78% of C-suite and 92% of SVP/VP respondents acted on an AI recommendation they later suspected was wrong because of bad underlying data. RevOps governance guidance warns of false "deal at risk" flags drawn from half-heard call comments — [Explorium](https://www.explorium.ai/blog/data-for-gtm/should-you-let-ai-agents-auto-update-your-crm-2026-governance-checklist-for-revops-teams/)
- [practitioner guidance] A common workaround: let AI propose CRM changes and flag discrepancies, but lock certain fields (stage, amount, close date) to human edits — [BuildBetter](https://blog.buildbetter.ai/how-to-automate-crm-updates-after-sales-calls/)

### Inferences
- The "AI replaces the SDR" thesis has moved to "AI expands what one SDR or AE can do." Volume-based outbound runs into hard limits (Gmail/Yahoo spam thresholds, LinkedIn enforcement, buyers recognizing AI copy). Targeting on signals and data quality is where advantage now lies, which favors Clay-style data orchestration over autonomous senders.
- Agent value in sales sits in the record: research and call prep feeding a CRM opportunity, and call notes writing back to fields. Practitioners distrust unsupervised write-back. "Propose, then a human approves" on the record is the emerging norm.
- Buyers use AI for self-education, then use the rep to verify (69% validate). The AE's job shifts toward correcting and adding context to what the buyer's AI already told them, more than delivering information.

### Gaps
- No independent measured data comparing AI SDR outcomes (meetings, pipeline, conversion) with human SDRs. Most figures are vendor or competitor blogs.
- Nothing specific found on Attio, HubSpot Breeze or Gong agent adoption or complaints in 2026. Direct r/sales threads did not surface; buyer-fatigue evidence is mostly secondhand.
- Artisan's 2026 revenue and status are unverified; the LinkedIn ban accounts conflict.

## Q3. Marketing: content volume, AI slop, brand consistency, generative search (GEO/AEO), AI creative production, team restructuring, complaints and hacks

### Takeaway
AI use in marketing is near-universal (about 91%), but proving ROI got harder and review/governance friction grew. Search is changing in measured ways: randomized studies show AI Overviews and AI Mode cut outbound clicks, which is driving GEO spend and tooling. Consumers punish AI-made creative they notice. Teams respond with brand-voice "knowledge bases", prompt libraries and Claude Skills, plus new editor and "content engineer" roles.

### Cited Findings

**Adoption, ROI, governance**
- [survey, vendor] Jasper 2026 State of AI in Marketing (1,400 marketers, fielded late 2025):
  - 91% of teams use AI, up from 63%.
  - Only 41% can demonstrate ROI, down from 49%. 61% of CMOs say they can measure ROI vs 12% of individual contributors.
  - Friction from cross-functional review rose 3.4x year over year, the biggest blocker to scaling.
  - 95% plan to increase AI spend in 2026.
  — [Chief Marketer](https://www.chiefmarketer.com/jasper-state-of-ai-report-marketers-responsibilities-shift-roi-harder-to-prove); [Let's Data Science](https://www.letsdatascience.com/news/marketers-increase-ai-use-but-struggle-roi-bbf0b9bb); [MarTech Edge](https://martechedge.com/news/jaspers-2026-state-of-ai-in-marketing-from-experiment-to-infrastructure); [Worth](https://worth.com/marketing-ai-adoption-growth/)

**Generative search replacing SEO (measured evidence is strongest here)**
- [measured, randomized] An SSRN paper (Apr 2026, revised Jun 2026; 1,065 desktop Chrome users) found AI Overviews cut outbound organic clicks by 39.8% and raised zero-click searches by 34.5%, with no measurable improvement in user-rated search experience — [PPC Land](https://ppc.land/ai-overviews-cut-publisher-clicks-39-8-in-first-randomized-study/)
- [measured, preregistered field experiment] Wang et al. (Aug 2026, about 1,100 users): assignment to Google AI Mode lowered external click-through by 18.8 points; removing AI features raised it by 8.8 points — [TechWyse](https://www.techwyse.com/news/search-seo/google-ai-mode-reduces-publisher-clicks-study-2026)
- [measured, correlational] Ahrefs (Feb 2026, about 300k keywords): AI Overviews associated with about 58% lower position-one click-through, vs about 34.5% in Apr 2025. SISTRIX (Germany, Mar 2026): position-one click-through fell from 27% to 11% when an AI Overview appears. Digital Content Next: median about 10% year-over-year referral decline across 19 publishers — [Zian AI summary](https://zian.ai/reading-2026-zero-click-studies/); [The Next Web](https://thenextweb.com/news/google-ai-overviews-publisher-links-search-traffic)
- [survey, vendor, US-only] Uberall 2026 GEO playbook (200 US B2B marketers): over 95% of marketing leaders say they monitor brand mentions/citations in AI answers, and 68.5% treat share of voice in AI chatbots as a primary KPI. This conflicts with Loudscale's claim that only 16% of brands systematically track AI visibility — [Uberall](https://uberall.com/en-us/resources/reports/local-geo-playbook); [Loudscale](https://loudscale.com/guides/generative-engine-optimization-geo-2026/)
- [company claim/secondary] Profound (AI-visibility monitoring) raised a $96M Series C at a $1B valuation in Feb 2026. Trackers report a later $180M Series D at $1.8B, with figures that conflict across sources. More than 100 AI-visibility tools exist. Adobe's acquisition of Semrush (about $1.9B) reportedly completed Apr 2026 — [WikiAP](https://wikiap.org/en/articles/geo-tool-funding-landscape-profound-series-d-2026); [Gupta GEO market guide](https://guptadeepak.com/geo-compass/guides/geo-tooling-market-2026/)

**AI creative and consumer backlash**
- [survey, vendor] Rival Technologies (13 Aug 2026; 901 Gen Z respondents in US/Canada, fielded Jul 2026):
  - 72% have taken direct action against a brand after encountering AI-generated marketing.
  - 74% react negatively on realizing marketing was AI-made; 8% react positively.
  - 50% unfollowed the brand, 48% unsubscribed, and 43% stopped buying (US 38%, Canada 48%).
  - Framing: "The objection is about people, not pixels" (jobs and uncompensated artists).
  — [PR Newswire](https://www.prnewswire.com/news-releases/the-ai-backlash-nearly-three-in-four-gen-z-have-punished-a-brand-over-ai-marketing-new-rival-technologies-study-shows-302850590.html)
- [survey/secondary] Further 2026 data points:
  - An IAB/Sonata study: 82% of ad executives think Gen Z/Millennials feel positive about AI ads vs 45% of consumers who actually do.
  - Ipsos/Syracuse: only 13% of viewers of an AI ad were confident it was AI.
  - EU AI Act labelling of realistic AI-generated media has applied since 2 Aug 2026.
  - Gucci's Feb 2026 AI campaign drew mockery.
  — [FashionUnited, Dec 2026](https://fashionunited.com/news/fashion/ai-in-fashion-advertising-when-to-use-it-how-to-disclose-it-and-how-to-avoid-a-backlash/2026120776184)
- [survey, vendor] Adobe (Feb 2026): 58% would trust a brand less if it used AI-generated voices in ads — [Adobe](https://www.adobe.com/express/learn/blog/ai-audio-consumer-trust)
- [secondary, unverified] Coca-Cola reportedly dropped generative AI for its 2026 US holiday campaign, and other brands pulled back from AI holiday ads — [Complete AI Training](https://completeaitraining.com/news/brands-abandon-ai-holiday-ads-after-consumer-backlash-and/)

**Restructuring and roles**
- [secondary] 2026 guides describe new roles such as "AI Content Quality Editor" and "Prompt and Workflow Designer," with humans moving to planning, quality control and brand consistency — [Marketing Mary](https://www.marketingmary.ai/blog/marketing-team-structure)
- [opinion] A Forbes Council post (Jan 2026) predicts "content engineers" embedded in marketing teams to systematize brand-voice consistency — [Forbes](https://www.forbes.com/councils/forbescommunicationscouncil/2026/01/13/what-marketers-should-expect-from-ai-this-year-from-teams-to-tools-to-how-work-will-get-done/)
- [recruiter guide] A Dec 2026 recruiter guide says roles are moving toward editing and overseeing AI output, and warns against cutting staff too fast — [EIN Presswire](https://www.einnews.com/pr_news/961911645/digital-marketing-recruiters-releases-guide-to-restructuring-marketing-teams-around-ai)
- [secondary] AI deployments most often fail at the brand-governance layer: high output volume, inconsistent voice — [Booming Venture](https://boomingventure.com/structure-marketing-team-ai-agents-2026/)

**Hacks: brand-voice docs, prompt libraries, Claude Skills**
- [company] Anthropic publishes a "package your brand guidelines in a skill" use case so documents, decks and spreadsheets automatically match brand style. Skills launched in Oct 2025 and work across Claude.ai, Claude Code and the API — [Claude](https://claude.com/resources/use-case/package-your-brand-guidelines-in-a-skill); [ClickUp guide](https://clickup.com/blog/claude-skills-marketing/)
- [anecdote] One marketing team packed brand guidelines, personas, campaign context and tone rules into a skill so they "stopped re-explaining the brand to AI every session" — [DEV Community](https://dev.to/daniel_marin_871e4c78cfc0/our-marketing-team-stopped-re-explaining-the-brand-to-ai-every-session-heres-the-system-we-built-17m0). HubSpot also publishes a guide to building team Claude skills — [HubSpot](https://blog.hubspot.com/marketing/create-claude-skills)
- [secondary] Teams keep version-controlled prompt libraries that act "like brand guidelines for AI tools." Teams without one prompt inconsistently — [Influencers Time](https://www.influencers-time.com/restructure-your-marketing-org-for-ai-native-campaigns/)

### Inferences
- Marketing's core distribution channel (organic search) is being measurably eroded. GEO is turning into a monitoring and measurement discipline before it is a production one: teams can see AI share-of-voice but have weak levers to change it.
- The content bottleneck has moved from production to review and governance (Jasper's 3.4x review friction). That is why brand-voice skills, prompt libraries and editor roles appear: they move the brand "rules" into reusable context instead of re-briefing each chat.
- The consumer penalty depends on noticing AI and on what it signals about people and jobs, not on visual quality. AI therefore flows into back-office production (variants, localization, drafts) more than into visible hero creative.

### Gaps
- No independent measurement of content volume growth or "slop" prevalence. The figure "slop mentions grew 200% in 2025" is from a blog with no primary source and is excluded.
- The "41.5% doing GEO" figure attributed to the Jan 2026 CMO Survey appeared only in a search summary; I could not trace it.
- No hard data on marketing headcount changes in 2026. No comparison of Claude Skills with custom GPTs, Gemini Gems or ChatGPT Projects for brand consistency.

## Q4. Across GTM: where does the work "live" (chat, CRM record, ticket, brief, deal room)? Does agent work tied to a record beat chat-based use? Where do human-agent handoffs break?

### Takeaway
Evidence points, correlationally, toward agents embedded in workflows and records (tickets, CRM opportunities) producing business value, and chat-only use producing individual productivity. In practice, work starts in third-party chat (customers' and sellers' ChatGPT/Claude) and has to finish on a company record. Handoffs break where AI context isn't attached to that record.

### Cited Findings
- [survey/analysis, older: Aug 2025] MIT NANDA "GenAI Divide": general-purpose chat tools raise individual productivity but rarely change P&L. Only about 5% of integrated pilots produced significant value. The tools that succeed are embedded, task-specific, and learn and retain context. Critics note uneven samples and correlational design — [MIT NANDA report PDF](https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf)
- [survey, secondary] TechTarget (Sep 2026): only 37% of organizations report any positive EBIT impact from AI and 6% qualify as "AI high performers." About three-quarters of high performers redesign workflows around AI vs about a quarter of others — [TechTarget](https://www.techtarget.com/news/Enterprise-AI-got-better-but-the-ROI-didnt/846386/)
- [survey] Customers start service in third-party GenAI (3x more often than company chatbots) but "still come to the company when they need to transact" — [CMSWire/Gartner](https://www.cmswire.com/the-wire/gartner-survey-finds-87-of-customers-say-companies-using-genai-for-customer-service/)
- [survey] 51% of sales leaders with AI say disconnected systems are slowing their AI initiatives — [Salesforce](https://www.salesforce.com/news/stories/state-of-sales-report-announcement-2026/)
- [survey] Handoff failures are specifically record and context failures: agents can't see the prior AI conversation (37%), context lost across channels (34%), redaction (30%), transcript inaccuracy (30%) — [CMSWire/Five9](https://www.cmswire.com/customer-experience/customers-the-ai-handoff-is-broken-contact-center-leaders-wont-hear-it/)
- [company claim] Pricing is moving to the record or outcome as the unit: Zendesk charges per verified resolution, Sierra per outcome — [The Next Web](https://thenextweb.com/news/zendesk-outcome-ai-platform-pay-per-result); [Tech Times](https://techtimes.com/articles/331379/20261124/ai-customer-service-startup-sierra-raising-30b-valuation-75-times-revenue-billing-per-outcome.htm)
- [practitioner guidance] In sales, the CRM record is the contested home: AI writes call data to fields, while RevOps locks critical fields and wants review queues — [BuildBetter](https://blog.buildbetter.ai/how-to-automate-crm-updates-after-sales-calls/); [Explorium](https://www.explorium.ai/blog/data-for-gtm/should-you-let-ai-agents-auto-update-your-crm-2026-governance-checklist-for-revops-teams/)
- [company] In marketing, the de facto "home" is becoming a persistent context package (brand skill or knowledge base) rather than a single chat — [Claude](https://claude.com/resources/use-case/package-your-brand-guidelines-in-a-skill); [DEV Community](https://dev.to/daniel_marin_871e4c78cfc0/our-marketing-team-stopped-re-explaining-the-brand-to-ai-every-session-heres-the-system-we-built-17m0)

### Inferences
- Each function has a natural "record" that agent work attaches to: the ticket in support, the opportunity or account in sales, the brief or campaign plus the brand context package in marketing. Agent output that isn't attached to that record (a chat transcript, a Slack thread) is where context is lost at handoff.
- The 96% vs 83% perception gap (Five9) suggests leaders measure handoffs from the system's view ("the transcript was passed") while customers feel them from the person's view ("the human didn't read it"). Attaching context is necessary; making it readable at the moment of pickup is the unsolved part.
- There is no direct A/B evidence that record-tied agents beat chat. The evidence is correlational (MIT NANDA, the high-performer workflow-redesign data) plus outcome-pricing behavior.

### Gaps
- No controlled study found comparing record-embedded agents with chat-based assistants on GTM outcomes.
- No data found on deal rooms (Aligned, Dock, etc.) as a place where agent work lives in 2026.

## Q5. What hacks are GTM teams using (Zapier/n8n/Make/Clay, Slack bots, shared prompt docs, spreadsheet-driven agent runs)? Clay as "spreadsheet as orchestrator"

### Takeaway
The common GTM "agent stack" is a spreadsheet-like enrichment and orchestration layer (Clay) plus no-code glue (Zapier, Make, n8n) that routes results into the CRM and Slack. Clay's growth to a $7.1B valuation and its coining of the "GTM engineer" role show that the hack has become a profession.

### Cited Findings
- [company claim/press] Clay raised a $115M Series D at a $7.1B valuation on 9 Sep 2026, led by Wellington (more than double its 2025 price). It launched a $1M scholarship to train "GTM engineers," a title Clay coined. Clay describes its agents as finding ideal customers, monitoring intent signals and launching campaigns. Its second user conference, Sculpt, was held 8 Oct 2026 — [The Next Web](https://thenextweb.com/news/clay-raises-115m-series-d-7-1bn-valuation-wellington); [Business Wire via Morningstar](https://www.morningstar.com/news/business-wire/20260909828345/clay-raises-115m-to-be-the-ai-growth-engine-for-every-company); [Clay community announcement](https://community.clay.com/x/announcements/msg_OuIE30ozb4hE/clay-raises-115m-series-d-at-71b-valuation-launchi)
- [company, older: 2025] Clay's Series C was $100M at $3.1B, led by CapitalG, framed as "the GTM engineering era begins now." Clay started as a programmable spreadsheet. A Jan 2026 employee tender valued it at $5B — [Clay Series C](https://www.clay.com/series-c); [Taskade history](https://www.taskade.com/blog/history-of-clay)
- [company] Intercom cites Clay's own support org as using "GTM engineer and embedded support engineering" roles, showing the pattern crossing into support — [Intercom](https://www.intercom.com/blog/the-customer-service-roles-ai-needs-to-succeed)
- [secondary] The typical split: Clay as the enrichment and list layer, Zapier/Make/n8n as the workflow "glue." One example pipeline: webhook lead → Clay enrichment via API → score on five custom fields → route to one of three HubSpot pipelines → Slack alert to the right rep. Advice is to start with the AI already in the CRM plus Zapier and add Clay or n8n when a weekly bottleneck appears — [Autobound](https://www.autobound.ai/blog/top-10-workflow-automation-platforms-for-go-to-market-teams-in-2026); [nrev](https://www.nrev.ai/blog/gtm-workflow-automation); [Kevin Payne](https://www.kevintpayne.com/guides/best-ai-tools-for-revops)
- [company claim, unverified] n8n is cited as saying over 80% of workflows on its platform now embed AI agents — [nrev](https://www.nrev.ai/blog/gtm-workflow-automation)
- [practitioner patterns] Shared brand-voice skills and prompt libraries in marketing; "AI drafts, human sends" in outbound; "AI proposes, human approves" on locked CRM fields; customers using ChatGPT/Gemini to get around poor vendor support (see Q1-Q3 for sources).

### Inferences
- The spreadsheet works as the orchestration surface because it makes agent runs visible and auditable row by row (one row per account or lead, one column per AI step) and reruns cheap. It is effectively a batch-job interface that non-engineers can read. This is the inverse of chat: many records, same instructions.
- The "GTM engineer" role is an admission that off-the-shelf GTM products don't connect data, enrichment, AI steps and CRM write-back by themselves. Someone has to wire it.

### Gaps
- No usage data on Slack bots or spreadsheet-driven agent runs outside vendor blogs. No r/RevOps or r/sales primary threads surfaced.
- No independent data on Clay customer outcomes or on Clay's 2026 product launches from Sculpt.

## Q6. What gaps do practitioners, analysts and investors name?

### Takeaway
The named gaps cluster around trust and plumbing rather than model capability: verifiable outcomes, handoff context, connected data and CRM write-back, ROI measurement, GEO levers, and consumer acceptance. Investors are betting heavily on outcome-priced support agents while signs of consolidation appear.

### Cited Findings
- **Outcome verification.** Futurum warns outcome pricing could "backfire" without verifiable, auditable outcomes at scale. Resolution definitions vary (Salesforce re-count; Fin 76% claimed vs 40-50% in independent comparisons) — [Futurum](https://futurumgroup.com/insights/zendesk-bets-on-autonomous-ai-agents-outcome-pricing-to-upend-service-models/); [Transformation Playbook](https://transformationplaybook.ai/blog/salesforce-agentforce-customer-zero); [Drag](https://www.dragapp.com/blog/ai-support-agents-compared/)
- **Handoff as a product.** Five9 urges treating the handoff "as a product, not a transfer" and measuring context retention at every handoff. A perception gap of 96% vs 83% persists — [CMSWire](https://www.cmswire.com/customer-experience/customers-the-ai-handoff-is-broken-contact-center-leaders-wont-hear-it/)
- **Escape hatch to humans.** Gartner advises against making GenAI a mandatory first step. Trust in AI resolution is 55% with a visible human option vs 26% without — [CMSWire/Gartner](https://www.cmswire.com/the-wire/gartner-survey-finds-87-of-customers-say-companies-using-genai-for-customer-service/); [CMSWire/Five9](https://www.cmswire.com/customer-experience/customers-the-ai-handoff-is-broken-contact-center-leaders-wont-hear-it/)
- **Action, not answers.** Customers want GenAI to take actions (book, order, manage subscriptions), but many chatbots were built for FAQ retrieval — [CMSWire/Gartner](https://www.cmswire.com/the-wire/gartner-survey-finds-87-of-customers-say-companies-using-genai-for-customer-service/)
- **Disconnected systems and data quality.** 51% of sales leaders say disconnected systems slow AI. Validity: most senior leaders have acted on AI recommendations built on bad data. Write-back limits persist (MEDDIC fields) — [Salesforce](https://www.salesforce.com/news/stories/state-of-sales-report-announcement-2026/); [Explorium](https://www.explorium.ai/blog/data-for-gtm/should-you-let-ai-agents-auto-update-your-crm-2026-governance-checklist-for-revops-teams/); [Oliv AI](https://www.oliv.ai/blog/best-ai-for-sales-calls)
- **ROI measurement.** Only 41% of marketers can show ROI (down from 49%); 37% of organizations see any positive EBIT impact — [Let's Data Science/Jasper](https://www.letsdatascience.com/news/marketers-increase-ai-use-but-struggle-roi-bbf0b9bb); [TechTarget](https://www.techtarget.com/news/Enterprise-AI-got-better-but-the-ROI-didnt/846386/)
- **Governance and review throughput.** Cross-functional review friction is up 3.4x in marketing — [MarTech Edge/Jasper](https://martechedge.com/news/jaspers-2026-state-of-ai-in-marketing-from-experiment-to-infrastructure)
- **GEO levers and measurement.** Survey claims conflict (95% monitor vs 16% systematically track). The tool market is crowded (100+ vendors) — [Uberall](https://uberall.com/en-us/resources/reports/local-geo-playbook); [Loudscale](https://loudscale.com/guides/generative-engine-optimization-geo-2026/); [Gupta](https://guptadeepak.com/geo-compass/guides/geo-tooling-market-2026/)
- **Outbound quality and data accuracy.** Factual errors in 12-18% of AI emails in one test; data-quality failures (stale titles, imprecise intent data) are named as the root cause of AI SDR failure. Most figures are unsourced — [Leadgen Economy](https://www.leadgen-economy.com/blog/ai-sdr-cancellation-wave-failure-forensics/)
- **Investor signals.** Sierra at about 75x ARR ($30B, Nov 2026) vs Decagon reportedly weighing buyers (Nov 2026). Category concentration is a risk for second-tier vendors — [CMSWire](https://www.cmswire.com/contact-center/sierra-hits-30b-valuation-on-175b-series-f/); [NewMarketPitch](https://newmarketpitch.com/blogs/news/agentic-ai-decagon-vs-sierra)
- **Consumer acceptance.** 74% of Gen Z react negatively to recognized AI marketing. Ad executives overestimate acceptance (82% vs 45%) — [PR Newswire/Rival](https://www.prnewswire.com/news-releases/the-ai-backlash-nearly-three-in-four-gen-z-have-punished-a-brand-over-ai-marketing-new-rival-technologies-study-shows-302850590.html); [FashionUnited](https://fashionunited.com/news/fashion/ai-in-fashion-advertising-when-to-use-it-how-to-disclose-it-and-how-to-avoid-a-backlash/2026120776184)

### Inferences
- Product gaps that recur across all three functions:
  1. A shared, durable "case file" per record (ticket, deal, account, campaign) that agents and humans both read and write, with provenance (who or what wrote each field and why).
  2. Review queues and approval for agent writes to systems of record.
  3. Handoff packets a human can read in seconds.
  4. Neutral, auditable outcome measurement.
  5. Reusable organizational context (brand, ICP, policies) that travels across tools instead of living in individual chats.
- Teams fill these gaps with glue (Clay, n8n, Zapier, Slack alerts, skills and prompt docs) and new hybrid roles (AI ops lead, Fin Ops, GTM engineer, content engineer, AI QA). That is a sign the product layer is unfinished.

### Gaps
- Analyst views (Forrester 2026 CX Index, Gartner hype-cycle placements for agentic AI in CX and sales) were not retrieved in this pass. Gartner's 2026 pages returned HTTP 403 to direct fetches.
- Pavilion, SaaStr, Lenny's Newsletter and The Information practitioner pieces were not fetched (paywalls or not surfaced); practitioner complaint coverage relies on one HN thread and secondhand Reddit quotes.
