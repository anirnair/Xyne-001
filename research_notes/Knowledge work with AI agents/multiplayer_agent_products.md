# Multiplayer / Team-Level and Enterprise AI Agent Products (as of Dec 6, 2026)

Research scope note: 16 web searches/fetches done on Dec 6, 2026. Many figures come from secondary aggregators that repeat company press releases; these are flagged. Items I could not check against a source are in the Gaps sections. Some background (pre-2026 product history) comes from my training data (cutoff June 2026); I mark it "[prior knowledge, not re-verified]" and keep it out of the Cited Findings lists.

---

## 1. Ramp "Glass": what it is, what problem it states, how Ramp uses AI internally

### Takeaway
Glass is Ramp's internal "AI workspace for every employee." Ramp opened it to outside businesses in early access on Oct 13, 2026. Its stated problem is that good AI work stays stuck in each person's chat history. Its answer is shared, reusable "skills", company definitions, and sessions colleagues can join. The usage numbers Ramp gives are all its own, and none is a productivity audit.

### Cited Findings
- Ramp opened Glass to outside businesses on **Oct 13, 2026**, in early access. Co-CEO Eric Glyman said Ramp is onboarding the first businesses personally. — [Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/); [Crypto Briefing](https://cryptobriefing.com/ramp-launches-glass-ai-workspace/)
- **Stated problem:** useful AI work stayed in individual chat histories instead of reaching colleagues. Glass gives everyone the setups that Ramp's most advanced AI users had built for themselves. — [Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/)
- **What it does:** employees save workflows and company-specific definitions that colleagues reuse. It connects Linear, Notion, Google, Slack and Gong, and supports open and closed models. Colleagues can join the same session, for example a support agent pulling an engineer into a ticket with the context already there. Requests go through "Ramp Router" for model selection. — [Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/)
- Reportedly built on **Anthropic's Claude Agent SDK**, and ships with about **350 pre-built reusable skills**. These come from secondary coverage; Implicator does not mention the SDK. — [KuCoin news summary](https://www.kucoin.com/news/flash/ramp-launches-ai-workspace-glass-for-enterprise-teams); [BuildBetter explainer](https://blog.buildbetter.ai/what-is-ramp-glass/)
- **Cost control as a design feature:** each project has a spending meter and limits. Ramp Router launched publicly on **Aug 19, 2026** and shows model, service tier, token usage and cost. — [Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/)
- **How Ramp uses AI internally (Ramp's own figures):** it spent **$1.5M on AI tokens in one week in May 2026**. **323 employees** made **more than 6,500 edits** to Glass's shared knowledge. Feature requests captured per month rose from about 300 manual Salesforce entries to **about 20,000**. One saved prompt emailed more than 5,000 customers when features they had asked for shipped. Finance's saved definition of "U.K. customers" let others run queries without explaining it again. — [Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/)
- Ramp claims a **30% bill reduction** after moving work to Router. No baseline or workload-controlled comparison was given, so this is not independently verified. — [Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/)
- Company context: annualized revenue above **$2B** with positive cash flow (Oct 1, 2026). A **$1.85B** primary round led by Dragoneer at a **$60B valuation** (Oct 15, 2026). — [Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/)
- Commentary frames the move as a fintech becoming an AI-workspace vendor: Glass "makes the entire company smarter." — [Simon Taylor on X](https://x.com/sytaylor/status/2110112699892048252)

### Inferences
- Glass's thesis: a company's AI advantage comes from **compounding shared context**: definitions, skills and joinable sessions. Model choice matters less. The "323 people made 6,500 edits" figure points to something wiki-like, written by many people.
- Spend meters, a router and per-project caps are built in. That suggests that once agents run at company scale, **token cost governance** becomes a main product feature, not just an admin setting.
- Ramp sells spend management, so Glass also works as a distribution play: it puts Ramp in the daily AI workflow.

### Gaps
- No Glass pricing has been published. I found no primary Ramp blog post (only secondary coverage), and no named external customers.
- The permissions model (who can see or edit which skills and definitions, and how agent access maps to user access) is not described in the sources I read.
- Claude Agent SDK use and the 350-skill count come from secondary sources only.

---

## 2. Glean (enterprise search → Glean Agents, the "Work AI" thesis)

### Takeaway
Glean is the leading company to come from "enterprise search." Its bet is that a permission-aware index of all company data is the moat that agents need. It has the clearest revenue scale of the independents, though all figures are third-party estimates.

### Cited Findings
- About **$100M ARR in early 2025, $200M later in 2025, and $300M in May 2026** (reported). One unverified source says more than $350M by Sept 2026. — [ValueAddVC](https://valueaddvc.com/blog/glean-valuation-revenue-2026-300m-arr-enterprise-ai-search); [LeadWave](https://getleadwave.io/dossier/glean)
- Latest valuation: **$7.2B** (Series F, $150M, June 2025). No newer round confirmed as of Nov 2026. — [Teahose](https://www.teahose.com/guides/glean-valuation); [Okara](https://okara.ai/blog/glean-revenue-growth)
- Part of the ARR is reportedly a **consumption run-rate** tied to use of the assistant and agents, which is more volatile than per-seat revenue. — [ValueAddVC](https://valueaddvc.com/blog/glean-valuation-revenue-2026-300m-arr-enterprise-ai-search)
- Positioned as an "enterprise knowledge agent" competing with Microsoft Copilot. — [AgentMarketCap](https://agentmarketcap.ai/blog/2026/04/25/glean-7b-enterprise-knowledge-agent-unicorn-2026)

### Inferences
- Glean's thesis is **"context is the product"**: agents are only as good as the permission-aware enterprise graph underneath them. It is threatened from two sides. Model labs now offer "company knowledge" connectors (see OpenAI, Anthropic), and Microsoft owns the M365 graph.
- [Prior knowledge, not re-verified] Glean launched Glean Agents and an agent builder in 2025. Its connectors carry over source-system permissions (ACLs, meaning access-control lists). Its "Work AI" branding casts it as a horizontal assistant plus agent platform.

### Gaps
- I did not fetch Glean's own 2026 product announcements (agent counts, agent-in-Slack features, pricing). Every financial figure is a third-party estimate. Glean is private.

---

## 3. Dust (dust.tt): the explicitly "multiplayer" company

### Takeaway
Dust has built its whole brand on the word "multiplayer." It argues enterprise AI is stuck in a "single-player" mode (one person, one prompt, no compounding) and sells shared, governed agents that both humans and agents work from. It reports strong adoption numbers but has not disclosed revenue.

### Cited Findings
- Tagline: "Multiplayer AI for human-agent collaboration." — [dust.tt](https://dust.tt/)
- **$40M Series B, May 18, 2026**, co-led by Abstract and Sequoia, with Snowflake and Datadog participating. Total raised is more than $60M, including a $16M Series A (June 2024, Sequoia). — [TheNextWeb](https://thenextweb.com/news/dust-series-b-40-million-multiplayer-ai-enterprise); [Tech.eu](https://tech.eu/2026/05/18/dust-raises-40m-series-b-to-build-the-multiplayer-operating-system-for-enterprise-ai/)
- **Thesis quotes:** CEO Gabriel Hubert: "It's going to be a completely new type of system that gives humans and agents shared, governed access to the same information and capabilities so they become true collaborators." Sequoia's Konstantine Buhler: "Most enterprise AI today is single-player: one person, one prompt, no compounding." — [TheNextWeb](https://thenextweb.com/news/dust-series-b-40-million-multiplayer-ai-enterprise)
- **Product:** a shared workspace where agents and employees draw on the same projects, conversations, files, notifications and to-do lists. It has central governance, 100+ data connectors, memory, agent analytics, SOC 2 Type II, and EU/US data residency. It also promotes a new role, the **"AI Operator"**: an internal builder in Ops, Support, Marketing or Sales who configures and runs fleets of agents. — [TheNextWeb](https://thenextweb.com/news/dust-series-b-40-million-multiplayer-ai-enterprise)
- **Traction (company-reported):** 3,000+ organizations, **41,000 MAU** (April 2026), **300,000+ agents deployed**, 70% weekly active usage, and zero customer churn in 2025. — [TheNextWeb](https://thenextweb.com/news/dust-series-b-40-million-multiplayer-ai-enterprise)
- **Customer claims:** Vanta's 46-person revenue team estimates 400+ hours saved per week. Qonto reports about 50,000 hours a year saved, with 50+ agents and 1,000+ daily users. At Watershed, a data-mapping job dropped from 2–3 hours to minutes, with a 78% success rate. — [TheNextWeb](https://thenextweb.com/news/dust-series-b-40-million-multiplayer-ai-enterprise)
- **ARR:** one outlet says $20M. TheNextWeb says run-rate revenue was **not disclosed**, so treat $20M as unverified. — [AI Insiders](https://aiinsiders.net/article/dust-40m-series-b-sequoia); contradicted by [TheNextWeb](https://thenextweb.com/news/dust-series-b-40-million-multiplayer-ai-enterprise)

### Inferences
- 300K agents across 41K MAU works out to about 7 agents per active user. That points to **agent sprawl** as a real issue. Third-party coverage frames Dust's pitch as ending it ([Beri](https://www.beri.net/article/dust-40m-multiplayer-ai-end-agent-sprawl-2026)).
- The "AI Operator" role is a concrete claim about org design: agents need dedicated human builders and maintainers inside each function, similar to how Salesforce admins grew up around CRM.
- The customer savings figures are self-estimated hours, not audited outcomes.

### Gaps
- Details of Dust's permission model (its "spaces" and access-controlled data) and how its Slack integration works were not covered in the sources I read. [Prior knowledge, not re-verified: Dust has "Spaces" for access control and lets you call agents from Slack.]

---

## 4. "Oasis": identifying the right product (ambiguous name)

### Takeaway
The most relevant "Oasis" is **Oasis (joinoasis.com)**: a very early (2026, about 5 people, New York) a16z speedrun company building "the hybrid workspace for human-agent teams." Its rooms are group chats for humans and agents. The name is ambiguous, and the evidence is thin and mostly from directory listings.

### Cited Findings
- a16z speedrun profile: founded 2026, **5 employees**, New York, in **Residency 006**. It calls itself "an AI-native organization" building "the hybrid workspace for human-agent teams." Founders are **Stefano Fantini Delmanto (CEO)** and **Naveen Sharma (CTO)**, both former Palantir forward-deployed engineers. The CEO's bio mentions building "Mercury," for running multi-agent teams with no code. No funding amount is disclosed. — [a16z speedrun](https://speedrun.a16z.com/companies/oasis)
- Product Hunt tagline: "Where humans and agents come to work." It describes rooms as group chats for humans and agents. — [Product Hunt](https://www.producthunt.com/products/oasis-6)
- Directory listings say you can @-mention agents to delegate work and share agents across the org, and can bring your own agent (for example, run Claude Code on your own machine and bring it into Oasis). Chosen actions pause for human approval, and memory and policies are shared. — [ChatGate](https://chatgate.ai/post/oasis); [ToolIndex](https://toolindex.net/tools/oasis)
- **Ambiguity:** "Oasis" is also Decart/Etched's 2024 AI-generated Minecraft clone, which is not relevant. — [Wikipedia](https://en.wikipedia.org/wiki/Oasis_(Minecraft_clone)). Another listing, "Oasis HQ", also exists. — [aat.ee](https://www.aat.ee/projects/oasis-hq)

### Inferences
- Oasis's "bring your own agent into a shared room" model (including local Claude Code) treats the workspace as **neutral ground for many vendors' agents**, rather than a single-vendor agent. It is a startup counter-bet to the platform players.

### Gaps
- I could not confirm whether the caller meant this Oasis or another product. The feature, pricing and traction claims come from AI-tool directories that repeat marketing copy. I did not fetch joinoasis.com directly.

---

## 5. xAI: Grok Business / Enterprise and Grok Bot (Slack/Teams)

### Takeaway
xAI entered enterprise late (Dec 30, 2025) with ordinary seat plans. It moved to "multiplayer" with **Grok Bot 1.0 (Nov 11, 2026)**: shared Team Bots that join Slack, Teams and meetings and keep context across users. The claims are vendor-only, with open questions about memory, governance and training-data use.

### Cited Findings
- **Grok Business** ($30/user/month, self-serve) and **Grok Enterprise** (custom pricing, optional "Vault" isolation) launched **Dec 30, 2025**. At launch they had a Google Drive connector, and Slack/M365 connectors were on the roadmap. — [VentureBeat](https://venturebeat.com/technology/musks-xai-launches-grok-business-and-enterprise-with-compelling-vault-amid); [MediaNama](https://www.medianama.com/2026/01/223-xai-launches-grok-enterprise-and-business-plans/)
- The launch happened during the Grok deepfake controversy. — [VentureBeat](https://venturebeat.com/technology/musks-xai-launches-grok-business-and-enterprise-with-compelling-vault-amid)
- **Grok Bot 1.0 (Nov 11, 2026):** xAI frames it as "upgrading its AI assistant into a shared team teammate." **Team Bots** give multiple employees the same assistant and its accumulated context. Bots join Slack, Microsoft Teams and video meetings, track unfinished work, flag deadlines, can volunteer for work in channels, and generate editable Pages and decks. — [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-1-0-joins-slack-and-teams-to-run-your-whole-workplace)
- **Memory and permissions:** corrections from one person carry over to others. Bots "inherit each user's permissions," ask for approval before sensitive actions, and judge whether information suits a public channel. xAI does **not** explain how memory is stored or retained, or whether it is used for training. No independent tests exist. — [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-1-0-joins-slack-and-teams-to-run-your-whole-workplace)
- Team Bots are on the Team and Enterprise plans. No Bot pricing is published. — [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-1-0-joins-slack-and-teams-to-run-your-whole-workplace)
- Release dates conflict across sources (some cite an initial release on Aug 11, 2026). — [Pasquale Pillitteri](https://pasqualepillitteri.it/en/news/32587/grok-bot-1-0-shared-bots-slack-teams-meetings)

### Inferences
- Grok Bot's feature list (shared bot, channel memory, volunteering for work, approvals) closely matches Claude Tag (June 2026) and OpenAI workspace agents in Slack (April 2026). By late 2026, "a shared agent in Slack with team memory" has become **standard across vendors** rather than a point of difference.

### Gaps
- No enterprise adoption numbers for Grok Business or Bots. I found no independent reviews.

---

## 6. Anthropic Claude (Enterprise, Claude Tag in Slack, Cowork, skills, Agent SDK)

### Takeaway
Anthropic's team play has several layers: **Claude Tag** (June 2026 beta), a shared @Claude in Slack with channel memory and its own org-level identity and accounts; **Cowork** (background agents on web and mobile); **Skills** (reusable packaged instructions); and the **Agent SDK**, which other companies (reportedly including Ramp Glass) build on. Its revenue scale is by far the largest of any vendor here, though the exact figures conflict across sources.

### Cited Findings
- **Claude Tag** launched **June 23, 2026** in beta for Claude Team and Enterprise customers, replacing the older "Claude in Slack" app. — [DataCamp](https://www.datacamp.com/blog/claude-tag); [DEV Community](https://dev.to/damogallagher/anthropic-launches-claude-tag-a-slack-based-team-agent-for-enterprise-and-team-customers-4i3m)
- **Memory scopes:** three in total, including **channel memory** ("what Claude builds from the channels it is in"). InfoWorld describes it as shared team memory across channels. — [Claude Tag docs](https://claude.com/docs/claude-tag/concepts/how-it-works.md); [InfoWorld](https://www.infoworld.com/article/4189057/anthropics-claude-tag-aims-to-turn-workplace-ai-from-a-personal-assistant-into-a-teammate-2.html)
- **Configuration and identity:** teams shape Claude's behavior per channel with skills and instructions. Admins set each channel's connections, and the agent uses **its own accounts**. The old integration had no shared channel memory. Tag adds channel memory, an org-level identity, and org billing for channel work. — [claude.com/tag](https://www.claude.com/tag); [DataCamp](https://www.datacamp.com/blog/claude-tag)
- **Anthropic's org-design thesis:** human-agent teams should share one roster, one set of artifacts and one working space, and agents should have their own credentials, skills and tool access. — [Anthropic: Building effective human-agent teams](https://claude.com/blog/building-effective-human-agent-teams)
- Slack itself is a showcase customer for "turning conversation into knowledge." — [Claude blog / Slack case](https://claude.com/blog/turning-conversation-into-knowledge-how-slack-builds-human-agent-teams)
- **Cowork** expanded to web, iOS and Android on **July 7, 2026**, so agents can run background tasks with no device online. — [Enera Labs](https://www.eneralabs.com/blog/anthropic-enterprise-revenue-lead-claude-cowork-mobile-2026/)
- Microsoft's Agent 365 now has cost controls covering "Cowork", and it discovers local agents such as **Claude Code** as "shadow agents." — [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)
- **Revenue (conflicting figures):** $14B run-rate (Feb 2026). Above $30B (April 2026), with 1,000+ customers spending over $1M a year. About $65B (end of July, per investor figures). About **$81B as of Oct 31, 2026 per an S-1/A** (cited secondhand). One report claims $100B+, which is unverified and conflicts with the S-1/A figure. — [AI Magazine](https://aimagazine.com/news/anthropic-claude-enterprise-ai-agents-and-965bn-valuation); [SQ Magazine](https://sqmagazine.co.uk/claude-ai-statistics/); [Enterprise DNA](https://enterprisedna.co/resources/news/anthropic-100-billion-revenue-run-rate-ipo-november-2026/)

### Inferences
- The fact that Tag's agent has **its own accounts and org identity** matters: the agent is a member of the team, not a stand-in acting as one user. That differs from Grok's "inherits each user's permissions" approach.
- Anthropic is both a **platform** (the Agent SDK underneath Glass and others) and a **competitor** to those builders (Cowork, Tag). That is the same channel conflict OpenAI has.
- Observation from this research environment (not a public source): the tooling here refers to Claude Tag sessions tied to Slack channels and threads, plus project sessions, shared skills and cloud Claude Code sessions. That fits the public description. It is not cited evidence.

### Gaps
- No public adoption numbers for Tag or Cowork. "Projects", shared org skills and memory admin controls were not re-verified for 2026 changes. The S-1/A figure is cited secondhand, and I did not read the filing itself.

---

## 7. OpenAI (ChatGPT Enterprise, workspace agents, Codex cloud, company knowledge)

### Takeaway
OpenAI's main team product in 2026 is **workspace agents** (April 22, 2026). These are shared, Codex-powered cloud agents that evolved from GPTs. They run on schedules or sit in Slack channels, and admins control who can build or share them. Pricing is moving from seats to **credits and tokens**, including Codex-only seats with no fixed fee.

### Cited Findings
- **Workspace agents launched Apr 22, 2026** for ChatGPT Business, Enterprise and Edu. OpenAI calls them an evolution of GPTs, and GPTs can be converted into them. They can run on a schedule or be **deployed in Slack channels** to pick up requests. Admins control which tools and actions each user group can access, and who can use, build and share agents. They are off by default for Enterprise. They were free until May 6, 2026, then credit-based. — [OpenAI](https://openai.com/index/introducing-workspace-agents-in-chatgpt/); [OpenAI Help](https://help.openai.com/en/articles/20001143-workspace-agents-in-chatgpt)
- OpenAI's internal example: a "Product Feedback Router" that watches Slack, support channels and forums, then produces prioritized tickets and weekly summaries. — [OpenAI](https://openai.com/index/introducing-workspace-agents-in-chatgpt/)
- Workspace agents run persistently in the cloud and are shared across the org. People without a seat can receive agent output but cannot build or edit agents. — [Enterprise DNA](https://enterprisedna.co/resources/news/openai-workspace-agents-chatgpt-enterprise-2026/); [Guide](https://baeseokjae.github.io/posts/chatgpt-workspace-agents-guide-2026/)
- **Pricing shift:** Codex-only seats have "no fixed cost per user per month," and their usage draws on workspace credits. Codex moved to token metering in April 2026. Enterprise seat minimums are not published (about 150 is commonly reported). — [ChatGPT Business release notes](https://help.openai.com/en/articles/11391654-chatgpt-business-release-notes); [CloudZero](https://www.cloudzero.com/blog/chatgpt-enterprise-pricing/)
- Codex Cloud permissions govern delegated cloud tasks. — [ChatGPT Enterprise release notes](https://help.openai.com/en/articles/10128477-chatgpt-enterprise-and-edu-release-notes)

### Inferences
- OpenAI built its team agents on Codex, the coding agent. That suggests the vendor view that **a general knowledge-work agent is a coding agent in a sandbox** (the same idea behind Anthropic's Claude Agent SDK, which grew out of Claude Code).
- Moving from seats to credits and tokens matches the cost meters in Ramp Glass and Microsoft Agent 365. **Usage-based pricing is replacing per-seat pricing** for agent work.

### Gaps
- I did not verify 2026 "company knowledge" connector details, AgentKit updates, or ChatGPT Enterprise seat counts. [Prior knowledge, not re-verified: OpenAI launched AgentKit and "company knowledge" in October 2025 and reported millions of business users in 2025.]

---

## 8. Microsoft (Copilot, Agent 365, "Frontier Firm")

### Takeaway
Microsoft's thesis is about the **control plane**: agents are managed like employees, with identity, registry, security and cost governance, through **Agent 365** (launched May 2026). It claims **more than 50 million registered agents**, a figure that measures registrations, not useful work.

### Cited Findings
- More than **50 million agents registered in Agent 365** since its May 2026 launch (Microsoft/Nadella at Ignite, Nov 17, 2026). — [Official Microsoft Blog](https://blogs.microsoft.com/blog/2026/11/17/ignite-2026-building-the-frontier-ecosystem/)
- Agent 365 is a "control plane" that extends existing identity, security and governance to agents. Ignite 2026 added **Business Analytics** (usage, spend forecasting, ROI), **Cost Management** (spending limits and alerts across Cowork, Autopilot, Copilot Studio and Work IQ APIs), and discovery of **shadow agents** (local Claude Code and GitHub Copilot CLI, found through Defender and Global Secure Access). Many features are Frontier-program preview only. — [Microsoft Tech Community](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753); [Witivio recap](https://www.witivio.com/en/blog/microsoft-ignite-2026-announcements/)
- "Autopilot" began rolling out to Frontier customers at Ignite, with no GA date. Agents moved further into Teams. — [UC Today](https://uctoday.com/microsoft-ignite-2026-day-1-agents-teams-roundup); [Logic20/20](https://logic2020.com/insight/microsoft-ignite-2026-new-ai-tools/)

### Inferences
- Microsoft lists "Cowork" in its own cost controls and finds Claude Code as a shadow agent. That shows Microsoft positioning to **govern other vendors' agents**: the identity and registry layer, rather than the agent itself.
- [Prior knowledge, not re-verified] "Frontier Firm" comes from Microsoft's 2025 Work Trend Index. It describes firms built around "human-agent teams," where each person acts as an "agent boss." This is the clearest statement of the org-chart thesis.

### Gaps
- I found no 2026 primary definition of "Frontier Firm," no M365 Copilot seat numbers, and nothing separating registered agents from active ones.

---

## 9. Notion, Slack, Linear: agents inside the system of record

### Takeaway
Workspace tools are adding agents that **live in their own data and reach out through MCP** (Model Context Protocol, an open standard for connecting agents to tools). Notion Custom Agents (Feb 2026) run on schedules and triggers across Slack, Mail and Calendar. Linear has request-intake agents in Slack. Slack is the shared surface where everyone else's agents show up.

### Cited Findings
- **Notion 3.3 "Custom Agents"** launched **Feb 24, 2026**. They run on schedules and triggers across Notion, Slack, Mail, Calendar and MCP tools (Linear, Figma, Ramp, HubSpot, Wiz), and they "watch, triage, prep, schedule, and follow up." — [Notion on X](https://x.com/NotionHQ/status/2026356464537972900); [Notion on X (integrations)](https://x.com/NotionHQ/status/2026725015606186414)
- Reportedly **21,000 custom agents built in beta**. — [Y Build](https://ybuild.ai/en/blog/notion-custom-agents-autonomous-ai-teammates-2026)
- They were free through May 3, 2026, then billed in Notion credits (reportedly $10 per 1,000 monthly credits). Agents could read and reply in private Slack channels and DMs from about May 1, 2026. — [Pravin Kumar blog](https://www.pravinkumar.co/blog/notion-custom-agents-linear-asks-slack-saas-gtm-2026); [eesel review](https://www.eesel.ai/blog/notion-ai-review)
- **Linear Asks** (May 21, 2026): tag "@Linear Asks" in a Slack thread and Linear opens a tracked issue with the thread's context. — [Pravin Kumar blog](https://www.pravinkumar.co/blog/notion-custom-agents-linear-asks-slack-saas-gtm-2026)
- Slack is the venue where Claude Tag, OpenAI workspace agents, Grok Bot and Notion agents all show up. — [OpenAI](https://openai.com/index/introducing-workspace-agents-in-chatgpt/); [claude.com/tag](https://www.claude.com/tag); [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-1-0-joins-slack-and-teams-to-run-your-whole-workplace)

### Inferences
- Slack's strategic position is that of **neutral host for agents**. Every vendor's "teammate" agent lives there, which makes Slack's message history (and its API access terms) valuable shared context. [Prior knowledge, not re-verified: Salesforce/Slack tightened third-party API and data-access terms in 2025 and launched its own Agentforce-in-Slack and a "Slackbot" agent.]
- [Prior knowledge, not re-verified] Linear launched "Linear for Agents" in 2025. Agents (Cursor, Devin, Codegen and others) can be assigned issues like any teammate and appear as app users with their own identity. This is the cleanest example of the **agent-as-assignee** pattern.

### Gaps
- I did not fetch Slack's 2026 agent platform announcements (Dreamforce 2026), Linear's official changelog, or Notion's own adoption numbers.

---

## 10. Cursor (background agents / Bugbot) and Cognition (Devin)

### Takeaway
Coding is where team agents are most mature and earn the most: async cloud agents that take tickets, open PRs and review code. Revenue numbers are huge, but sources conflict sharply, including over Cursor's reported SpaceX acquisition.

### Cited Findings
- **Cursor:** about $3B ARR (May 2026), per Wikipedia. Other sources say about $2B in early 2026. Wikipedia reports a SpaceX acquisition that closed **Aug 14, 2026**. Valuation figures conflict ($29.3B, $50B, $60B). — [Wikipedia: Cursor](https://en.wikipedia.org/wiki/Cursor_(company))
- **Cognition (Devin + Windsurf):** $26B valuation on about $492M run-rate (May 2026). Reportedly $2B raised at **$48B (Sept 2026)** on about $900M ARR, aiming for $1B ARR by year-end. — [AI Insiders](https://aiinsiders.net/article/cognition-raises-dollar1b-at-dollar26b-valuation-as-devin); [ReadSignal](https://www.readsignal.io/article/cognition-devin-48-billion-autonomous-coding-agents-enterprise-2026); [Wikipedia: Cognition](https://en.wikipedia.org/wiki/Cognition_AI)

### Inferences
- In coding, the "multiplayer" pattern is already normal: an agent is assigned a ticket (Linear/Jira), works in the cloud, and hands a PR to humans for review (human-in-the-loop through code review). This **ticket → agent → review** loop is the template other knowledge-work tools are copying (for example, Linear Asks and Ramp's feature-request capture).
- [Prior knowledge, not re-verified] Cursor's Background Agents (2025) run in cloud sandboxes and can be launched from Slack and Linear. Bugbot reviews PRs automatically. Devin is used through Slack, Linear and Jira.

### Gaps
- The Cursor/SpaceX deal and the valuation figures need Bloomberg or The Information to confirm. Many of these sources are low-quality aggregators.

---

## 11. Common patterns, which products are truly multiplayer, and comparing the theses

### Takeaway
By late 2026 the vendors have settled on a common design: **a shared agent in Slack or Teams, channel- or team-scoped memory, org-wide skills, agents with their own identity, approval gates, and usage-based pricing**. The real split is about **where shared context lives**: in a vendor's own workspace (Dust, Glass, Oasis, Notion), in an index (Glean), in the chat surface (Claude Tag, Grok Bot, OpenAI in Slack), or in a governance control plane (Microsoft Agent 365).

### Cited Findings (pattern evidence)
- **Agents as teammates in Slack:** OpenAI workspace agents (Apr 2026), Claude Tag (Jun 2026), Grok Bot 1.0 (Nov 2026), Notion agents in Slack (May 2026), Linear Asks (May 2026). — [OpenAI](https://openai.com/index/introducing-workspace-agents-in-chatgpt/); [DataCamp](https://www.datacamp.com/blog/claude-tag); [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-1-0-joins-slack-and-teams-to-run-your-whole-workplace); [Pravin Kumar](https://www.pravinkumar.co/blog/notion-custom-agents-linear-asks-slack-saas-gtm-2026)
- **Shared memory:** Claude Tag channel memory; Grok Team Bots' accumulated context; Dust memory; Oasis shared memory. — [Claude Tag docs](https://claude.com/docs/claude-tag/concepts/how-it-works.md); [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-1-0-joins-slack-and-teams-to-run-your-whole-workplace); [TheNextWeb](https://thenextweb.com/news/dust-series-b-40-million-multiplayer-ai-enterprise); [ChatGate](https://chatgate.ai/post/oasis)
- **Org-wide skills and playbooks:** Glass's saved workflows and definitions (about 350 skills); Claude skills per channel; GPTs converted into workspace agents. — [Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/); [claude.com/tag](https://www.claude.com/tag); [OpenAI](https://openai.com/index/introducing-workspace-agents-in-chatgpt/)
- **Agent identity and permissions, two models:** (a) the agent has **its own identity and accounts** (Claude Tag; Anthropic's "agents have their own credentials"; Microsoft Agent 365 registry). (b) The agent **inherits the user's permissions** (Grok Team Bots). — [claude.com/tag](https://www.claude.com/tag); [Anthropic](https://claude.com/blog/building-effective-human-agent-teams); [Microsoft](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753); [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-1-0-joins-slack-and-teams-to-run-your-whole-workplace)
- **Human-in-the-loop approval:** Grok asks before sensitive actions; Oasis pauses chosen actions for approval; OpenAI admins gate actions by group. — [AlphaSignal](https://alphasignal.ai/news/xai-s-grok-bot-1-0-joins-slack-and-teams-to-run-your-whole-workplace); [ChatGate](https://chatgate.ai/post/oasis); [OpenAI](https://openai.com/index/introducing-workspace-agents-in-chatgpt/)
- **Pricing moving from seats to usage:** Codex-only seats with no fixed fee; workspace agents on credits; Notion credits; Glass per-project spend meters; Agent 365 cost management; Glean's partial consumption ARR. Grok Business is still $30/seat. — [OpenAI release notes](https://help.openai.com/en/articles/11391654-chatgpt-business-release-notes); [eesel](https://www.eesel.ai/blog/notion-ai-review); [Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/); [Microsoft](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753); [ValueAddVC](https://valueaddvc.com/blog/glean-valuation-revenue-2026-300m-arr-enterprise-ai-search); [VentureBeat](https://venturebeat.com/technology/musks-xai-launches-grok-business-and-enterprise-with-compelling-vault-amid)
- **Agent sprawl and shadow agents as a new problem:** Dust's 300K agents; Microsoft discovering unmanaged Claude Code and Copilot CLI agents. — [TheNextWeb](https://thenextweb.com/news/dust-series-b-40-million-multiplayer-ai-enterprise); [Microsoft](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)

### Inferences: how multiplayer is each product?
Rough tiering. "Multiplayer" here means many humans and many agents sharing persistent context, not just shared access to one bot.
- **Genuinely multiplayer by design:** Dust (shared projects, files and to-dos for humans and agents, AI Operators running fleets); Ramp Glass (joinable sessions, a jointly edited knowledge base with 323 contributors); Oasis (rooms with multiple humans and multiple agents, bring-your-own agent; still very early); Claude Tag (channel memory plus its own org identity in a shared channel).
- **Shared agents, multiplayer through the chat surface:** OpenAI workspace agents, Grok Team Bots, Notion Custom Agents, Linear Asks. One agent is shared by many people, but the shared memory is shallow or unclear (Grok explicitly does not say).
- **Infrastructure, not the room itself:** Glean (shared context index, permission-aware), Microsoft Agent 365 (identity, governance, cost), Claude Agent SDK (a harness others build on).
- **Single-player at heart, with team features bolted on:** classic seat-based assistants such as Grok Business at launch and per-user ChatGPT/Claude chats. Coding agents (Cursor, Devin) are mostly single-assignee per task, but they run inside multiplayer workflows (tickets, PR review).

### Inferences: the theses side by side
| Product | Thesis in one line | Where shared context lives | Identity model |
|---|---|---|---|
| Ramp Glass | Spread the best AI users' setups to everyone; knowledge compounds | Shared skills, definitions, joinable sessions | Unclear |
| Glean | Permission-aware company graph is the moat | Search index + connectors | User ACLs (prior knowledge) |
| Dust | End "single-player" AI; humans and agents work from the same shared state | Dust workspace + 100+ connectors | Governed spaces (prior knowledge) |
| Oasis | Rooms where humans and anyone's agents work together | Rooms, shared memory and policies | Unclear |
| xAI Grok Bot | Assistant becomes a proactive team teammate | Team Bot accumulated context | Inherits user permissions |
| Anthropic | Agents are team members with their own credentials, skills and tools | Channel memory, skills, Projects | Agent's own accounts, org identity |
| OpenAI | GPTs grow into shared cloud agents built on Codex | Workspace agents + connectors | Admin-gated group permissions |
| Microsoft | Govern agents like employees (Frontier Firm) | M365 graph / Work IQ | Agent registry identity |
| Notion / Linear | Agents live in the system of record | Notion pages, Linear issues | Workspace-native |
| Cursor / Devin | Agents take tickets, humans review | Repo + ticket | Bot user in repo / tracker |

### Inferences: where knowledge work is heading
- **Tacit know-how is turning into shared, versioned artifacts:** skills, definitions and playbooks. Glass's 6,500 edits and Anthropic's per-channel skills both point to a "wiki for agents" layer that the whole company maintains.
- **New roles:** "AI Operator" (Dust), the "agent boss" (Microsoft, prior knowledge). The job shifts from doing tasks to configuring, supervising and reviewing agents.
- **The ticket → agent → review loop from coding is spreading** into support, sales and finance.
- **Cost and governance are becoming main features** (token budgets, shadow-agent discovery), because agent spend now runs into the millions (Ramp spent $1.5M in one week).
- **Caution:** almost every traction metric is self-reported: hours saved, agents "registered" or "deployed." Independent outcome evidence is close to nil. The only rigorous study cited (NBER 2023, support agents, about 14% productivity gain) is about an older assistant, not these products ([Implicator](https://www.implicator.ai/ramp-glass-ai-workspace-token-spending/)).

### Gaps
- I did not reach analyst reports (Menlo Ventures' 2025/2026 State of Generative AI in the Enterprise, a16z enterprise CIO survey, Sequoia), which would give independent market-share and spending data.
- No source compares memory implementations (retention, deletion, scope) across vendors. This is a key open question for multiplayer agents.
- Per-agent pricing benchmarks across vendors are not available. Most enterprise pricing is quote-only.
