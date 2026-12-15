# AI work platforms and agent workspaces for knowledge workers: what shipped (Sept–Dec 2026), what's next (Q1–Q2 2027), and where the gaps are

Research date: 15 Dec 2026. Scope excludes basic descriptions of the "shared agent in team chat" wave covered on 6 Dec 2026 (Claude Tag, Grok Bot, OpenAI workspace agents, Dust, Ramp Glass, Oasis, Glean, Agent 365 basics, Notion custom agents, Linear Asks). The focus here is what is new or changes the picture.

Evidence labels used on each claim: **[Measured]**, **[Survey]** (self-reported), **[Company claim]**, **[Analyst forecast]**, **[Anecdote]**, **[Opinion/framing]**. **[Secondary]** means only a third-party recap was found, not the vendor's or author's own page, so treat details (especially dates and GA status) as provisional.

---

## Q1. Incumbent moves: what shipped Sept–Dec 2026 and what is announced for early 2027 (entity cards, approvals, agent inboxes, attention queues, agent identities)

### Takeaway
In Q4 2026 every major platform converged on the same four building blocks: (1) **agents with their own identity**, account, and audit trail; (2) **persistent or long-running agents**; (3) **governance plus FinOps** consoles with spend caps, registries, and "ownerless agent" detection; (4) **structured, live UI surfaces inside chat**, such as Slackforce Surfaces, Salesforce's Headless Experience Layer, and Slack Work Objects. What still has not shipped anywhere is a **cross-tool "needs your attention" queue or agent inbox for the human**. The closest are Microsoft's "Today" feed and Copilot Workspaces (Frontier preview), Google's Workspace Intelligence inbox ranking and "approve external actions before anything is sent," and Slack Code's in-conversation sign-off. Each of these covers only its own ecosystem.

### Cited Findings

**Microsoft (Ignite 2026, mid-November)**
- **Autopilot** is rolling out through the Frontier early-access program as a "long-running personal productivity agent" with its own identity, memory, and tool access inside the tenant. Colleagues can @mention a user's Autopilot "in a Teams channel or group chat." Its actions are "tied to its own agent ID," and admins can see and manage it. [Company claim] — [Microsoft Ignite 2026 Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- **Copilot Workspaces** is in Frontier. Work IQ suggests workspaces, and Copilot "tracks changes, unresolved questions, and actions." Autopilot joining Workspaces is "coming soon." This is the closest Microsoft gets to a project- or object-centered agent workspace. [Company claim] — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- **"Today"** (in the Copilot app and Outlook) began private preview through Frontier. Today Brief is included with a Microsoft 365 Copilot license, and Today Feed requires Copilot Credits. This is the nearest Microsoft analog to a "needs your attention" feed, though the Book of News gives little detail. [Company claim] — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- **Home** is rolling out worldwide as the Copilot app's start point for Chat and Cowork. **Auto** (recommending a move from Chat to Cowork for complex tasks, with context carried over) is GA. **Office in Copilot** (Word, Excel, PowerPoint inside the Copilot app) is GA. [Company claim] — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- **Agent 365, the control plane:**
  - Cost Management covers usage-based services (Cowork, Copilot Code, Copilot Studio, Autopilot, Work IQ APIs). Spend visibility, policies, limits, and alerts are in preview, and forecasting is in Frontier. "Value insights across Microsoft and non-Microsoft agents and delegation to business leaders" is expected in December.
  - Business Analytics (Frontier) measures "success rate, user satisfaction and assisted hours."
  - An **Action center** to "surface inactive and ownerless agents" is expected in private preview in December.
  - **Agent Map** (preview) identifies "agents performing similar work."
  - An Agent Registry and Dynamic Agent Risk (preview) are listed.
  - "An Agent 365 license is still required for enterprise-grade management, security and governance."
  - [Company claim] — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- **Entra Agent ID (preview)** will "automatically assign an Agent ID to discovered local agents," starting with GitHub Copilot CLI and **Claude Code**, and will extend to Autopilot agents. In Edge for Business (preview), each agent gets its own browser window and Entra agent identity. [Company claim] — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- **Microsoft IQ** is GA with "no new SKU or subscription." Work IQ context is GA across Microsoft Copilot, GitHub Copilot, Foundry, and "any agent harness via MCP." **Salesforce in Copilot** is in preview with "38+ prebuilt sales skills," and **Sales Cloud in Teams** is in pilot. [Company claim] — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- Third-party recaps say Agent 365 "now counts more than 50 million agents." I could not find this figure in the Book of News text I read. [Secondary, unverified] — [Witivio recap](https://www.witivio.com/en/blog/microsoft-ignite-2026-announcements/); [DEV Community recap](https://dev.to/amananandrai/microsoft-ignite-2026-every-announcement-sorted-models-github-copilot-azure-windows-more-4gk4)
- **Not found:** any Ignite 2026 announcement of Teams approval buttons, adaptive-card changes, or a Teams "agent inbox." The Teams items I found were Autopilot @mentions, Sales Cloud in Teams (pilot), and an SRE-agent integration. — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)

**Google (Gemini at Work, 8 Oct 2026; Workspace rollout, 9 Dec 2026)**
- Google introduced the **Gemini agent** as a "single, universal agent for work." It can be assigned, scheduled, or event-triggered work, runs persistently in the cloud for "hours or days," and routes jobs across Gemini and Anthropic's Claude. [Company claim] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026)
- **Coworker agents** get their **own identity**: an `@agents.company.com` email, their own Workspace account (email, calendar, Drive, directory presence), and their own storage. Each "sees only the context you or your team share" and acts under its own identity. Its suggested edits in Docs comments appear "under its own name in version history." [Company claim] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026)
- **Workspace Intelligence** flags delegatable tasks (for example, a manager's request for a deck) and offers a "single-click handoff to Gemini." It also "ranks inbox messages by importance and explains why." This is an attention queue, but only inside Gmail. [Company claim] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026)
- **Governance:** each agent has a cryptographically attested identity stamped into logs. Agents run in an Agent Sandbox, and all traffic goes through **Agent Gateway**, an "AI network firewall" (example policy: "agents may not open documents classified Need to Know"). Real-time per-project spend caps pause the agent, which can resume "with one click." [Company claim] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026)
- **9 Dec 2026 Workspace rollout:**
  - In Gmail and Chat, users can "hand off work as it arrives and approve external actions before anything is sent."
  - In Docs, Sheets, and Slides, people and agents co-edit proposals, trackers, and decks.
  - **"Minis"** are AI coworker agents with character avatars, invoked in email threads, Chat @mentions, and Docs comments. Personal minis launched first; **team minis are "coming soon."**
  - OpenAI models were added alongside Gemini and Claude.
  - A new admin console provides "one control plane for agents, models, and real-time spend," and 20+ MCP partner plugins arrived (Atlassian, Box, GitHub).
  - Rollout starts with new self-service Business customers, with "eligible Business and Enterprise plans over the coming weeks" (that is, into Q1 2027).
  - [Company claim, via press] — [9to5Google, 9 Dec 2026](https://9to5google.com/2026/12/09/gemini-agent-google-workspace/)
- Google says "nearly 90% of the Fortune 100 use Gemini Enterprise" and that ~500 customers each processed more than 1 trillion tokens. [Company claim] — [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026)

**Salesforce / Slack (Dreamforce 2026, mid-September)**
- **AIforce** brings Salesforce data and workflows into Claude, Slack, and Salesforce: Claudeforce (beta), Slackforce (GA in October), and Agentforce Coworker (GA). **Long-horizon agents** ("pursue goals over days to months," with durable execution and "conversational steering") were in pilot, with GA in November 2026. [Company claim] — [Salesforce: 21 Things We Announced](https://www.salesforce.com/blog/dreamforce-2026-announcements/)
- **Headless Experience Layer (beta):** "build a UI widget once and render it across surfaces, including externally through a hosted MCP server." **Deterministic Rendering:** "structured responses render consistently across clients." Both are strong signals that structured, generated UI (rather than plain chat text) is becoming platform infrastructure. [Company claim] — [Salesforce](https://www.salesforce.com/blog/dreamforce-2026-announcements/)
- **Agent Health Monitoring** (GA) provides always-on alerts across 16+ metrics. **Agent Optimizer** finds recurring failure patterns in production sessions. Koa, Salesforce's CRM reasoning model, is expected GA in "Winter 2026." Field Voice expands to more apps in "early 2027." [Company claim] — [Salesforce](https://www.salesforce.com/blog/dreamforce-2026-announcements/)
- **Slackforce Surfaces:** Slackbot builds "a live, interactive interface your team can filter, explore, comment on, and act on together. Pin it to a channel and it stays connected to the source." Data comes from Sales Cloud, Service Cloud, Data 360, or Tableau under the user's own permissions. Automatic refresh is "soon." [Company claim] — [Slack blog: Dreamforce 2026](https://slack.com/blog/news/ai-powered-interface-for-work)
- **Slack Code:** in code channels, "for high-stakes actions like production pushes, the agent packages its work for a teammate's approval in the conversation." Named agents include Anthropic, Cognition, GitHub, Vercel, OpenAI, Factory, Lovable, Replit, Datadog, and Snowflake. **Big Mode** is a full-screen AI workspace inside Slack (live). **Slackbot in channels** is in early pilot and is "grounded in public channels the user can access." [Company claim] — [Slack blog](https://slack.com/blog/news/ai-powered-interface-for-work)
- Slackbot has "over one million monthly active users, up 145% quarter over quarter" and is "powered by Claude." It is included in Business+ and Enterprise+; others get it through **Flex Credits**. [Company claim] — [Slack blog](https://slack.com/blog/news/ai-powered-interface-for-work)
- **Slackbot in Lightning Experience** is a chat panel beside Salesforce records, for example flagging deals quiet for more than two weeks. [Company claim] — [Slack blog](https://slack.com/blog/news/ai-powered-interface-for-work)

**ServiceNow (15 Oct 2026)**
- **AI Passport** is a signed credential defining an agent's identity, permitted actions, accessible systems, and "accountable owner." It is issued through AI Control Tower, built on open specs, and also covers third-party agents. Nvidia is the launch partner.
  - Graduated response is described as a "dimmer switch": monitor, pause (revoke session tokens), restrict, deactivate, then restore "with a recorded explanation."
  - In a demo, a third-party agent's $18 refund went through automatically, while a $40 refund (above a $25 limit) "was rejected at runtime and sent for human review."
  - Available "later this quarter" (Q4 2026). [Company claim] — [SiliconANGLE](https://siliconangle.com/2026/10/15/servicenow-adds-ai-agent-controls-and-employee-automation-tools/)
- **EmployeeWorks** adds Productivity Assistants, background "Productivity Routines" (for example, prepping a sales rep's day before work starts), ToolSmith (trained on more than 75,000 APIs), and a Conversations API, all in controlled availability. Pricing is seat-based plus "assists" credits. [Company claim] — [SiliconANGLE](https://siliconangle.com/2026/10/15/servicenow-adds-ai-agent-controls-and-employee-automation-tools/)
- Earlier (May 2026), ServiceNow made AI Control Tower capabilities "included across every product" and extended governance to Microsoft Agent 365, AWS, Azure, Google Cloud, SAP, Oracle, Workday, and others. [Company claim] — [ServiceNow newsroom](https://newsroom.servicenow.com/press-releases/details/2026/ServiceNow-turns-enterprise-AI-chaos-into-control-with-the-platform-for-governed-autonomous-work/default.aspx); [BankInfoSecurity](https://www.bankinfosecurity.com/servicenows-new-platform-also-governs-everyone-elses-ai-a-31631)

**Notion (Oct–Nov 2026)** [Secondary]
- Notion rebuilt its agents on 19 Oct 2026. The Notion Agent now has its own computer and browser and can run a task for up to 24 hours (previously five minutes). A credit-based pricing system started for new customers on 19 Oct and for existing workspaces on 2 Nov. — [Anima blog](https://animaapp.com/blog/ai-en/notion-agents/); [llms.blog](https://www.llms.blog/posts/notion-ai-agents-rebuilt-explained-computer-and-browser-use-24-hour-tasks-chatgpt-plans-and-the-new-credits)
- The Agent APIs reached GA on 2 Nov, including the personal agent. Shared agent memory ("one shared brain") launched on 4 Nov, and Google Drive read/write followed on 7 Nov. — [NotionCoach](https://notioncoach.com/feed/notion-agent-apis-generally-available); [doomers.ai launch tracker](https://doomers.ai/launches/notion-give-agents-shared)
- **The API can now put a Custom Agent in a "people" property, and mention or assign it by ID** (9–10 Nov). This makes agents assignable owners of database records, which is a record-centric primitive. — [NotionCoach](https://notioncoach.com/feed/notion-api-custom-agent-people-property)

**Atlassian** [Secondary]
- On 6 Oct 2026 Atlassian and OpenAI expanded their partnership so that OpenAI models power Rovo. Agents that pick up Jira work items are "still in development," with no release date, price, or permissions model. — [HeyMark](https://heymark.ai/en/guides/news/atlassian-and-openai-expand-agreement-to-bring-models-to-work-agents-903bbb90ed9642f8b619f1976e3a7a8d/); [CellCog](https://cellcog.ai/blog/atlassian-openai-partnership/)
- Earlier in 2026 (Team '26), Atlassian opened the Teamwork Graph to external agents. Agents in Jira reached GA with audit trails, and Rovo **Agent Accounts** ("act under their own identities") plus Agent Actions in Automation reached GA. — [CIO&Leader](https://www.cioandleader.com/atlassian-opens-teamwork-graph-to-push-ai-agents-deeper-into-enterprise-workflows/); [JimiWikman](https://jimiwikman.se/atlassian/atlassian-resources/atlassian-product-announcments/1081_product-announcements/rovo-agent-accounts-and-agent-actions-now-available-in-automation-r2/)

**Figma, monday.com, Asana, ClickUp** [Secondary]
- **Figma:** AI agents went GA on 6 Oct 2026 (beta since 20 May). They work directly on the canvas. External agents (Claude Code, Codex, GitHub Copilot CLI) can edit the canvas through the `use_figma` MCP tool. Usage draws on the shared AI credit budget. — [note.com review](https://note.com/gabu_007/n/n75dd2ae53d15?hl=en); [Figma on X](https://x.com/figma/status/2036434766661296602)
- **monday.com:** agent infrastructure announced 11 Mar 2026 lets agents "acting on behalf of humans to sign up, authenticate, and operate directly within the monday.com platform." This is outside the window, and I found no Q4 launch. — [monday.com IR](https://ir.monday.com/news-and-events/news-releases/news-details/2026/monday-com-Welcomes-AI-Agents-to-Its-Platform-Marking-a-Shift-in-How-Work-Gets-Done/default.aspx)
- **monday, ClickUp, Asana** all meter agents through credits or request caps. For example, Asana's AI Teammates pause after 50 AI requests a month on Starter and Advanced. — [IV Consulting cost comparison](https://ivconsulting.in/blogs/asana-vs-clickup-vs-monday-ai-agents-cost-2026/)

**Context (outside window):** OpenAI launched **ChatGPT Work** on 9 Jul 2026. It is a cloud agent on an "always-on" virtual machine that reaches into Gmail, Calendar, Slack, and GitHub through MCP plugins. No task queue or formal approval workflow was described. [Company claim] — [VentureBeat](https://venturebeat.com/technology/openai-introduces-chatgpt-work-a-cloud-based-ai-agent-that-manages-tasks-across-email-slack-and-calendars)

### Inferences
- **Agent identity is now table stakes.** Microsoft (Entra Agent ID, Autopilot's own ID), Google (an `@agents` mailbox and Workspace account), ServiceNow (AI Passport with an "accountable owner"), and Atlassian (Agent Accounts) all shipped or previewed it in 2026. Differentiation will shift to the next layer: who owns the agent, what it is waiting on, and what it needs from a human.
- **The "agent work queue for humans" is still white space.** Every vendor shipped admin-facing consoles (Action center for ownerless agents, Agent Map for duplicates, spend caps). End-user-facing surfaces are fragmented: Gmail ranking, Today Feed, Slack Code sign-off, Gemini "approve before sending." Each lives inside one suite, and none spans tools.
- **Model-agnostic platforms are the norm.** Slackbot runs on Claude; Gemini agent routes to Claude and OpenAI; Microsoft issues IDs to Claude Code; Rovo runs on OpenAI. Platform lock-in now comes from identity, data graph, and surface, not from the model.
- **Q1–Q2 2027 near-term watch list:** Google team minis and the Enterprise rollout of the Gemini agent; Microsoft Autopilot inside Workspaces, Action center, Copilot Code GA, and AI Readiness Initiatives (January); Slackforce Surfaces auto-refresh and Slackbot-in-channels moving beyond pilot; Atlassian Jira work-item agents; Salesforce Field Voice expansion (early 2027).

### Gaps
- No primary-source confirmation of Q4 2026 launches from **Workday, Airtable, ClickUp, or Asana**. Searches returned only pricing pages or earlier-2026 news.
- I could not find Microsoft's official "What's new in Agent 365: Ignite 2026" post, so the "50M+ agents" figure is unverified.
- No vendor has announced a **dated 2027 roadmap** for agent inboxes or approval queues. Most 2027 references are vague ("early 2027," "coming soon").
- Dreamforce and Ignite dates come from secondary recaps (Dreamforce 15–17 Sept; Ignite mid-November).

---

## Q2. Startups, funding, and investor theses (H2 2026)

### Takeaway
H2 2026 agent funding was large in total but concentrated in **vertical or functional agents** (Sierra, Model ML, Traversal). Rounds explicitly for **agent supervision, oversight, or HITL** were small seeds (Pretxt $5M; Dante Security $10M, unverified). I found **no H2 2026 round for a horizontal "agent inbox for humans" or "agent control tower for business users."** Investor theses (YC W27, Sequoia, a16z, Menlo) say little about interfaces for managing agents. They emphasize long-horizon agents, selling work instead of software, regulated or air-gapped deployment, and the "context and verification" problem.

### Cited Findings

**Funding (H2 2026)**
- **Pretxt** emerged from stealth on 17 Nov 2026 with a **$5M seed** (Deciens Capital, Howdy Partners, Service Provider Capital, NSV Wolf Capital).
  - It sells "AI Supervision," a runtime layer that compares agent behavior against company policy and "can steer an agent back before a proposed action reaches a customer or system of record."
  - It targets financial services, insurance, and healthcare, and is in early access.
  - Pretxt claims its tool cut policy-violating actions on Zapier's AutomationBench from "nearly one in five to zero." [Company claim] — [BusinessWire](https://www.businesswire.com/news/home/20261117322271/en/Pretxt-Emerges-from-Stealth-to-Pioneer-AI-Supervision-a-New-Category-for-Enterprise-AI); [SiliconANGLE](https://siliconangle.com/2026/11/17/with-5m-in-funding-pretxt-launches-runtime-oversight-layer-to-supervise-ai-agents-in-real-time/)
- **Dante Security** reportedly raised a $10M seed led by NFX for "enterprise AI agent oversight." The date and details are unverified. [Secondary] — [AI Agents Directory brief](https://aiagentsdirectory.com/news/ai-agents-news-brief-november-18-2026)
- **Sierra** (customer-service agents) reportedly raised **$1.75B at a $30B valuation** on 23 Nov 2026. Sources conflict on who led. **Model ML** (finance agents) reportedly raised $250M at $1.5B. **Traversal** (AI SRE) raised a $120M Series B at a $1B valuation (3 Nov). [Secondary] — [AI Agents Directory brief](https://aiagentsdirectory.com/news/ai-agents-news-brief-november-18-2026)
- One third-party tally counted **$9.34B across 144 AI-agent rounds between 1 Jul and 3 Dec 2026**. The methodology is unknown. [Secondary] — [aifunding.me](https://aifunding.me/insights/ai-agent-startup-investment-top-vcs-h2-2026)
- **Generative UI:** CopilotKit, maker of the AG-UI protocol for agent-to-user interaction, raised a **$27M Series A** on 5 May 2026 (H1). Glilot, NFX, and SignalFire led. The company claims "millions of installs per week." [Company claim] — [TechCrunch](https://techcrunch.com/2026/05/05/copilotkit-raises-27m-to-help-devs-deploy-app-native-ai-agents/)
- **"Inbox" for agents, not for humans:** AgentMail ($6M seed, General Catalyst, March 2026) gives agents their own email inboxes. It caps outbound email at 10 a day until a human verifies. [Company claim] — [The Next Web](https://thenextweb.com/news/agentmail-raises-6m-seed-ai-agent-email-inboxes)
- A November search for human-in-the-loop approval-platform funding found only product launches. One example is iProov's human approval service (22 Oct), integrated with Cerbos and agentgateway. — [Cerbos blog](https://www.cerbos.dev/blog/human-in-the-loop-approval-for-ai-agents-cerbos-iproov)

**Investor theses**
- **YC Requests for Startups, Winter 2027** (batch Jan–Mar 2027; 11 requests): none covers agent supervision, agent inboxes, or interfaces for working with agents. Relevant requests:
  - "AI for the Air-Gapped Economy" (banks, hospitals, defense, nuclear; on-prem frontier AI)
  - "Own Your Intelligence" (companies owning specialized models; "turning workflows into evals and production failures into training data, especially in regulated industries")
  - "The $15-an-Hour Expert" (AI letting non-credentialed workers do specialist work)
  - "Plaid for Government Benefits" ("matters more as AI agents take on enrollment")
  - [Opinion/framing] — [YC RFS page](https://www.ycombinator.com/rfs)
  - One summary notes W27 **dropped** the "native AI agency" requests that appeared on the 2026 lists. [Secondary] — [VCLens](https://vclens.substack.com/p/yc-requests-for-startups-winter-2027)
- **Sequoia:**
  - "2026: This Is AGI" (Jan 2026) argues long-horizon agents are the key capability and that 2026–27 apps will be "doers."
  - The AI Ascent 2026 framing: "the diffusion gap is the opportunity"; "services, not software" is the addressable market.
  - A March 2026 essay by Julien Bek says firms selling AI-executed work can address "the entire human labour budget" in a vertical.
  - [Opinion/framing; Secondary] — [Sequoia](https://sequoiacap.com/article/2026-this-is-agi); [The AI Opportunities recap](https://www.theaiopportunities.com/p/sequoia-ai-ascent-2026-the-future); [Forbes](https://www.forbes.com/sites/josipamajic/2026/04/01/sequoia-says-ai-will-kill-software-tools-by-becoming-the-work/)
- **a16z:**
  - "Big Ideas 2026" argues the system of record "will finally start to lose primacy," with agents taking the front end. A separate a16z essay says SAP, ServiceNow, and Salesforce persist but agents become "the dominant interface layer above them."
  - Partner Anish Acharya argues the 2027 bottleneck is a "human coordination bottleneck" (cross-department alignment and organizational change), not model intelligence.
  - The official "Big Ideas 2027" was not yet found as of 15 Dec.
  - [Opinion/framing; Secondary] — [a16z Big Ideas 2026](https://a16z.com/newsletter/big-ideas-2026-part-1/); [Agent Wars on a16z](https://agent-wars.com/insights/2026-03-16-a16z-ai-agents-erp-interface-layer); [TechFlow on Acharya](https://www.techflowpost.com/en-US/article/36028/anish-acharya-illscience-a16z-2027-ai)
- **Menlo Ventures** (Nov 2026) names the conditions agents need, which most enterprise markets lack: "connected systems, complete context, and verifiable outcomes." It expects app companies to create those conditions in new domains. It also says core systems of record (Salesforce, Workday, NetSuite) show "limited evidence of AI replacement." [Opinion/framing + Survey] — [Menlo 2026 State of Enterprise AI](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)
- **Greylock, Bessemer (State of the Cloud/AI 2026):** no 2026 essays surfaced in search.

### Inferences
- Capital is flowing to **agents that own an outcome in one function** (support, finance, SRE), not to horizontal "manage your agents" layers. Supervision and oversight startups are being funded as **security/compliance** products (Pretxt, Dante) aimed at regulated industries, not as productivity UX.
- The absence of agent-interface or agent-management items in YC W27 and the drop of agent-native requests suggest YC sees the horizontal agent-workspace layer as crowded or incumbent-dominated. This is an inference from omission, not a stated position.

### Gaps
- No primary-source list of H2 2026 rounds for "agent control tower," "agent inbox for humans," or "agent observability for business users." The searches returned none.
- Bessemer, Greylock, and the official a16z 2027 predictions were not found. Sequoia and a16z quotes are mostly via secondary recaps.

---

## Q3. Enterprise adoption reality: pilots vs production, ROI, spend, pricing

### Takeaway
Spend is exploding and agent use is rising, but **measurable P&L impact is flat**. Menlo puts enterprise AI deployment spend at $176.8B (5.4x), heavily concentrated in coding and chatbots. McKinsey finds large-company agent scaling up from 27% to 40%, while the share reporting any EBIT contribution is unchanged at ~37%. Pricing is moving decisively from per-seat to **hybrid seat plus credits** across every incumbent, and buyers say they prefer usage-based pricing.

### Cited Findings
- **Menlo, Nov 2026** (survey of ~400 US enterprise decision-makers, fielded by Morning Consult 8–26 Sept 2026):
  - Enterprise AI deployment spend was **$176.8B**, up 5.4x from $33B. Applications were **$77.3B**, of which coding ($34.0B, up 7.7x) and chatbots ($25.0B) are 76%.
  - Horizontal apps outside coding and chatbots total only **$8.8B**.
  - Enterprise adoption rose from **55% to 65%**. New budgets funded **55%** of incremental spend.
  - AI-native vendors hold **77%** of app spend, but "incumbents gained ground in nearly half of the categories tracked." Incumbents lead IT (91%) and HR (68%).
  - [Survey + model-based estimate] — [Menlo](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)
  - Caveat: Menlo is an Anthropic investor, and spending is concentrated among heavy users. — [Digital Strategy AI](https://digitalstrategy-ai.com/state-of-enterprise-ai-2026-menlo/)
- **Menlo:** agents now generate ~80% of OpenRouter tokens, and agent traffic has grown 37x since February. However, OpenRouter skews toward developers and startups. **74%** of builders use agents to manage workflows and execute tasks (27% in 2025). [Measured (OpenRouter) + Survey] — [Menlo](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)
- **McKinsey State of AI 2026** (1,719 respondents, May–June 2026):
  - Among organizations with more than $1B in revenue, those scaling agents in one or more functions rose from **27% to 40%**. Smaller organizations stayed flat at 22%.
  - Only **37%** report a positive EBIT contribution from AI, roughly unchanged from 2025. One source gives 39% for 2025.
  - About **6%** are "high performers" (≥5% of EBIT attributable to AI).
  - [Survey; Secondary, primary McKinsey page not retrieved] — [LeafCraft](https://leafcraft.ai/blogs/mckinsey-state-of-ai-2026-ai-agents-ebit-productivity); [oometa](https://oometa.ai/en/insights/mckinsey-state-of-ai-2026-scaling-vs-ebit); [Quasa](https://quasa.io/insights/ai-agents-scale-at-40-of-large-firms-but-profit-impact-is-flat)
  - One commentator's interpretation: organizations "release capacity but never reallocate it in the operating plan." [Opinion] — [ud.hk](https://www.ud.hk/en-US/resources/ai/agent-scaling-ebit-gap-2026-09-07)
- **Gartner:**
  - More than 40% of agentic AI projects will be canceled by end of 2027, due to "escalating costs, unclear business value, inadequate risk controls." Only ~130 of thousands of "agentic" vendors are genuine ("agent washing"). This forecast dates from June 2025 and is still widely cited in 2026.
  - Up to **40% of enterprise apps** will include task-specific agents by end of 2026 (from <5% in 2025).
  - [Analyst forecast; Secondary] — [Forbes](https://www.forbes.com/sites/robertszczerba/2026/07/07/why-40-of-agentic-ai-projects-may-be-canceled-by-2027/); [Baytech](https://www.baytechconsulting.com/blog/beyond-chat-rise-action-agents-2026)
- **a16z surveys** [Survey; Secondary]:
  - CIO survey (100 Global 2000 firms): **81%** run 3+ model families (up from 68%), and **80%** have at least one production app embedding an agent. — [Michael Burnett deep dive](https://michaelburnett3.substack.com/p/deep-dive-ai-adoption-in-the-enterprise)
  - CISO survey (100 CISOs): **34%** have autonomous agents with tool access or write permissions in production, and **46%** worry about agents exceeding permissions or being compromised. — [a16z on X](https://x.com/a16z/status/2115537851601551491)
- **MIT NANDA:** I found **no 2026 follow-up** to "The GenAI Divide" (2025's "95% of pilots fail"). Coverage still cites the 2025 report. — [Fortune 2025](https://fortune.com/2025/08/18/mit-report-95-percent-generative-ai-pilots-at-companies-failing-cfo/)
- **Pricing shift:**
  - **G2 2026 AI Agents Report** (1,019 B2B decision-makers): only **9%** think per-seat is fair for agents, **57%** want usage-based pricing, and **74%** will shop vendors at renewal. [Survey] — [SaaStr](https://www.saastr.com/g2s-2026-ai-agents-report-only-9-of-buyers-think-seat-pricing-is-fair-57-want-usage-based-and-74-will-shop-you-at-renewal/)
  - **ICONIQ State of AI 2026:** consumption-based pricing rose from 35% to 42%, and outcome-based from 18% to 23%. **Orb** (80 agent companies): 95% use hybrid pricing. HubSpot moved its Breeze agent to per-resolved-conversation pricing in April 2026. [Survey; Secondary] — [DEV Community roundup](https://dev.to/blogwithsumit/the-great-repricing-how-b2b-saas-is-charging-for-ai-in-2026-real-data-1hoc); [Growth Unhinged](https://www.growthunhinged.com/p/the-state-of-b2b-monetization-in-2026)
  - **Incumbent pattern in Q4 2026:**
    - Microsoft Copilot Credits for Today Feed and Windows 365 for Agents — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
    - Slack Flex Credits — [Slack](https://slack.com/blog/news/ai-powered-interface-for-work)
    - ServiceNow seat plus "assists" — [SiliconANGLE](https://siliconangle.com/2026/10/15/servicenow-adds-ai-agent-controls-and-employee-automation-tools/)
    - Notion credits (Oct–Nov) — [llms.blog](https://www.llms.blog/posts/notion-ai-agents-rebuilt-explained-computer-and-browser-use-24-hour-tasks-chatgpt-plans-and-the-new-credits)
    - Figma AI credits — [note.com](https://note.com/gabu_007/n/n75dd2ae53d15?hl=en)
    - Google real-time spend caps per project — [Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026)
    - Microsoft Agent 365 Cost Management with chargeback — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)

### Inferences
- The gap between spend and EBIT, plus the shift to credits, creates **"agent FinOps" and "value attribution"** as live buyer needs. Microsoft (Business Analytics: "assisted hours," success rate), Google (spend caps), and ServiceNow (AI Cost Management) are all racing to fill them. A workspace that ties agent runs to business objects (deal won, ticket resolved, invoice paid) can show value per outcome more credibly than chat logs can.
- Outside coding and chatbots, horizontal knowledge-work apps are a small market ($8.8B), and incumbents are gaining ground in nearly half of categories. Startups face a market where Microsoft and Google bundle agent features at "no new SKU."

### Gaps
- The primary McKinsey 2026 report and the a16z 2026 CIO survey pages were not retrieved, so figures are from secondary summaries.
- No 2026 Gartner or Forrester figure on pilot-to-production conversion specifically for knowledge-work agents was found.

---

## Q4. Design-pattern evidence: object/record-centered vs chat-centered work, and "Slack-plus" (live record cards, approvals, write-back)

### Takeaway
I found **no measured head-to-head evidence** that record-centered agent work beats chat-centered work. However, the **revealed preferences of vendors in Q4 2026 point strongly toward structured objects inside chat**:
- Slackforce Surfaces (live, pinned, source-connected views)
- Slack Work Objects (entity unfurl plus editable side panel)
- Salesforce Headless Experience Layer and Deterministic Rendering
- Notion agents as assignable "people" on records
- Linear's "agent as delegate, human remains assignee"
- Google agents commenting in Docs under their own name
- Microsoft Copilot Workspaces tracking "unresolved questions and actions"

In-thread approvals are shipping in narrow forms: Slack Code sign-off, Gemini "approve external actions before anything is sent," and ServiceNow threshold-based escalation. The strongest indirect evidence is that **coding**, the most object-centered domain (issues, PRs, diffs), is where agent spend and adoption are by far the largest.

### Cited Findings
- **Slack Work Objects** have two parts: an unfurl card in the conversation and a flexpane (side panel) that opens on the right. They represent "any type of entity or data other than conversations... files, tasks, and incidents." Apps can support **editing entities within Slack**, and Work Objects are used for "AI answers citations" in Enterprise Search. Live refresh and approve/reject buttons are not described in the docs. [Company claim] — [Slack docs: Work Objects](https://docs.slack.dev/messaging/work-objects); introduced Oct 2025 — [Slack changelog](https://docs.slack.dev/changelog/2025/10/22/work-objects/)
- **Work Objects embeds** render interactive content in a sandboxed iframe inside the flexpane. Reported early integrations include Google Drive, OneDrive, Asana, PagerDuty, Box, and Highspot, with Atlassian and Box named for embeds. [Company claim + Secondary] — [Slack docs: embeds](https://docs.slack.dev/messaging/work-objects-embeds/); [AlternativeTo](https://alternativeto.net/news/2025/10/slack-work-objects-let-developers-build-interactive-real-time-app-experiences)
- **Third-party developers are building the "Slack-plus" pattern for agents.** Public pull-request titles in late 2026 include "unfurl run links as Work Objects with a details flexpane," "stream replies with task cards," and "approve plans and checkpoints from the thread." [Anecdote] — [Mogplex PR #663](https://github.com/Mogplex/mogplex/pull/663); [PR #662](https://github.com/Mogplex/mogplex/pull/662); [PR #661](https://github.com/Mogplex/mogplex/pull/661)
- **Slackforce Surfaces** are "live, interactive" interfaces that teams "filter, explore, comment on, and act on together." When pinned, they stay "connected to the source," with auto-refresh "soon." This is the first-party live record card at dashboard scale. [Company claim] — [Slack blog](https://slack.com/blog/news/ai-powered-interface-for-work)
- **Slack Code approvals:** the agent "packages its work for a teammate's approval in the conversation," with the plan, diff, and live preview visible to everyone. [Company claim] — [Slack blog](https://slack.com/blog/news/ai-powered-interface-for-work)
- **Salesforce Headless Experience Layer** ("build a UI widget once and render it across surfaces," including via MCP) and **Deterministic Rendering** (structured responses render consistently across clients). This is generative or structured UI as platform infrastructure. [Company claim] — [Salesforce](https://www.salesforce.com/blog/dreamforce-2026-announcements/)
- **Linear:** when you assign an issue to an agent (Cursor, Codex, Copilot, Devin), Linear makes the agent the "delegate" while the human stays the assignee. Agents "don't count as billable seats." [Company claim] — [Linear agents integrations](https://linear.app/integrations/agents); [Sentra review](https://www.sentra.app/articles/linear-ai)
  - Native coding sessions run in Linear's cloud using Claude Code or Codex and "return a diff for review" (June 2026). [Secondary] — [Sentra](https://www.sentra.app/articles/linear-ai)
  - **No published adoption numbers** for Linear agent delegation were found.
- **Notion:** Custom Agents can be placed in "people" properties and mentioned or assigned by ID through the API (Nov 2026). [Secondary] — [NotionCoach](https://notioncoach.com/feed/notion-api-custom-agent-people-property)
- **Google:** coworker agents post finished artifacts back into Chat spaces and leave Doc comments "under its own name in version history." Minis are invoked in "Docs comments." [Company claim] — [Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026); [9to5Google](https://9to5google.com/2026/12/09/gemini-agent-google-workspace/)
- **Microsoft:** Copilot Workspaces track "changes, unresolved questions, and actions." **Sales Cloud in Teams** (pilot) and Salesforce in Copilot ("38+ prebuilt sales skills") bring CRM records into the Microsoft chat surface. [Company claim] — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- **Figma:** canvas agents went GA in Oct 2026. External coding agents can edit the canvas through MCP, so the design file itself is the shared object. [Secondary] — [note.com](https://note.com/gabu_007/n/n75dd2ae53d15?hl=en)
- **Indirect domain evidence:**
  - Coding is **$34.0B** of $77.3B in application spend (up 7.7x), and AI-natives hold 96% of it. [Survey + model estimate] — [Menlo](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)
  - Menlo says agents succeed where there are "connected systems, complete context, and verifiable outcomes." [Opinion/framing] — [Menlo](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)
- **"Systems of record vs systems of action" framing:**
  - a16z argues agents become the interface layer above systems of record. — [Agent Wars](https://agent-wars.com/insights/2026-03-16-a16z-ai-agents-erp-interface-layer)
  - A Stratagem360 essay warns agents capture the "System of Action," pushing apps down to "invisible middleware." Others argue enterprise software "becomes the indispensable substrate." — [Stratagem360](https://stratagem360.substack.com/p/the-agentic-shift-enterprise-software); [Forbes Tech Council](https://www.forbes.com/councils/forbestechcouncil/2026/04/22/enterprise-softwares-quiet-revolution-from-systems-that-remember-to-systems-that-act/)
  - Menlo's data shows "limited evidence of AI replacement" of systems of record. — [Menlo](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)
  - [Opinion/framing]
- **"Chat is a dead end" claims** appear mostly in opinion blogs. One claim that "growth in purely conversational AI interactions had stalled" is unsourced. [Opinion; low reliability] — [Baytech](https://www.baytechconsulting.com/blog/beyond-chat-rise-action-agents-2026); [ICMD](https://icmd.app/article/stop-shipping-chat-with-your-data-the-2026-stack-is-agents-deterministic-workflo-1783602694802)

### Inferences
- The market answer emerging in Q4 2026 is **"chat as the doorway, objects as the room."** Conversation starts and steers the work. Durable state lives in a typed object (record, issue, doc, canvas, Surface) that carries identity, status, an approval point, and an audit trail.
- **Slack-plus is real but partial.** Live pinned Surfaces exist only for Salesforce data. Work Objects support entity cards and editing but do not document live state or approve/reject buttons. Approvals exist only for code (Slack Code). A **generic, cross-vendor "agent run card" in chat** (live status, pending approval, write-back to the record) is still being hand-built by third parties (the Mogplex PRs) rather than offered as a platform primitive.
- Linear's delegate/assignee split is a clean design pattern for **accountability**: a human stays accountable while an agent does the work. It matches ServiceNow's "accountable owner" in AI Passport, which suggests a cross-industry convention is forming.

### Gaps
- No controlled study, A/B test, or vendor-published metric comparing task completion or quality for record-anchored vs chat-anchored agent workflows.
- No public adoption numbers for Linear agent delegation, Notion agent-assigned records, or Slack Work Objects usage.
- I could not confirm whether Teams adaptive cards gained new agent-approval features at Ignite 2026. None appeared in the Book of News text I read.
- Attio, GitHub issue-to-PR metrics, and Jira/Asana Slack apps writing agent progress back to records were not specifically researched within the tool budget.

---

## Q5. Regulated-buyer concerns: privacy, permission-aware access, data residency, API restrictions on third-party agents

### Takeaway
The **default architecture is moving from "index everything" to "fetch at query time under the user's permissions,"** driven by Slack's 2025 API terms and reinforced by vendor designs in 2026:
- Slackbot is grounded only in public channels the user can access.
- Google coworker agents see only what is shared with them.
- Microsoft Purview DLP now blocks Copilot from unlabeled sensitive files.

Employee privacy unease is real but mostly anecdotal: Benioff reading Slack complaints, and employers pushing talk into public channels so AI can read it. Regulated-industry demand shows up in YC's "Air-Gapped Economy" request and in supervision startups targeting finance, insurance, and healthcare.

### Cited Findings
- **Slack API terms (2025)** prohibit bulk export, "persistent copies, archives, indexes or long-term data stores," and LLM use of Slack API data. Commercial distribution must go through the Slack Marketplace. Glean said access is now "query-by-query" and moved to Slack's **Real-time Search API**. [Company policy + Secondary] — [Computerworld](https://www.computerworld.com/article/4005509/salesforce-changes-slack-api-terms-to-block-bulk-data-access-for-llms.html); [Hunton privacy blog](https://www.hunton.com/privacy-and-cybersecurity-law-blog/salesforce-locks-down-slack-data-time-to-review-your-slack-api-terms); [Reworked](https://www.reworked.co/digital-workplace/salesforces-slack-api-restrictions-sparks-broader-questions-on-future-of-ai/)
  - Sources conflict on the effective date (29 May 2025 vs 10 Oct 2025).
- One 2026 comparison page says Glean **stopped using Slack's Discovery APIs on 3 Mar 2026**, and each user must individually authorize Glean for private channels and DMs. [Secondary, single source, low confidence] — [InSearch](https://insearch.ai/blog/glean-vs-slack-ai-pricing)
- **Slackbot in channels** is "grounded in public channels the user can access." Surfaces use "the user's own permissions." [Company claim] — [Slack blog](https://slack.com/blog/news/ai-powered-interface-for-work)
- **Benioff** said he uses Slackbot to find what employees complain about. A Salesforce spokesperson clarified that this covers only public, company-wide channels. The **WSJ reports some employers encourage staff to use public channels so AI agents can analyze updates.** A UC Berkeley professor warns this could chill candid discussion. [Anecdote/press] — [Yahoo News](https://sg.news.yahoo.com/marc-benioff-says-uses-ai-110431004.html); [AOL/WSJ syndication](https://www.aol.com/articles/employers-want-slack-dms-public-161807000.html)
- **Practitioner guidance** recommends scoping agents to specific channels and excluding legal, HR, and deal spaces until controls are proven. [Opinion] — [GAI Insights](https://gaiinsights.substack.com/p/claude-monitors-our-slack-messages)
- **Google:** coworker agents see "only the context you or your team share." Agent Gateway enforces org policy (for example, "agents may not open documents classified Need to Know"). The Legal vertical "inherits matter-level permissions and ethical walls from NetDocuments and iManage." [Company claim] — [Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/welcome-to-gemini-at-work-2026)
- **Microsoft:**
  - Purview Copilot DLP (preview) will "block Copilot from referencing files with sensitive information even when those files are not labeled."
  - Intune (preview) can mark devices with unapproved agents "as noncompliant."
  - Defender runtime protection for local AI agents is coming to Defender for Endpoint P2.
  - Office-in-Copilot files "inherit Microsoft 365 permissions and sensitivity labels."
  - [Company claim] — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- **a16z CISO survey:** 46% worry about agents exceeding permissions or being compromised. [Survey; Secondary] — [a16z on X](https://x.com/a16z/status/2115537851601551491)
- **YC W27 "AI for the Air-Gapped Economy":** defense contractors, banks, hospitals, and nuclear plants "can't use cloud AI APIs." YC wants on-prem models, deployment tooling, and security accreditation. [Opinion/framing] — [YC RFS](https://www.ycombinator.com/rfs)
- **Pretxt** targets financial services, insurance, and healthcare with runtime supervision. [Company claim] — [SiliconANGLE](https://siliconangle.com/2026/11/17/with-5m-in-funding-pretxt-launches-runtime-oversight-layer-to-supervise-ai-agents-in-real-time/)
- **Legal context:** in most US states, employers may read messages on company platforms. Federal proposals on notifying employees of AI monitoring have been introduced but not passed. [Secondary/legal commentary] — [attorneys.media](https://attorneys.media/can-your-boss-read-your-slack-messages-the-2026-rules/)

### Inferences
- Any third-party agent workspace that relies on reading Slack must live with **query-time, per-user-authorized access**, which means no persistent index of Slack. That favors designs where the agent works on **objects the workspace itself owns** (records, tasks, docs) and treats chat as a notification and approval surface, not a data lake.
- The privacy flashpoint is shifting from "does the vendor train on my data" to **"does my employer's agent read my conversations."** Products that make the agent's read scope visible and narrow (named channels, shared-only context) have a trust advantage with regulated and European buyers.

### Gaps
- **No specific Q4 2026 data-residency announcements** (EU or in-country processing for agent workloads) were found for Microsoft, Google, Slack, or Notion within the tool budget.
- **No evidence found** of new 2026 Microsoft Graph or Teams API restrictions on third-party agents reading chat data comparable to Slack's.
- No quantitative survey of employee attitudes to workplace agents reading chat in 2026 was found. The evidence is press anecdote.

---

## Q6. Gaps that investors and analysts explicitly name as unsolved

### Takeaway
The explicitly named unsolved problems are:
- **context and connectivity** (Menlo)
- **verifiable outcomes and value attribution** (Menlo, Gartner, McKinsey EBIT gap)
- **cost control** (Gartner; every incumbent shipping FinOps)
- **risk controls and runtime enforcement** (Gartner; ServiceNow's "every guardrail is just advisory"; Pretxt)
- **agent sprawl and ownership** (Microsoft's ownerless-agent Action center and duplicate-detecting Agent Map)
- **human and organizational coordination** (a16z's Acharya; McKinsey commentary on unreallocated capacity)
- **regulated and air-gapped deployment** (YC)

The **end-user experience of supervising many agents** (one place to see what agents are doing, what they need, and what they changed) is notably absent from both investor lists and incumbent launches. That makes it either an overlooked gap or one incumbents will absorb.

### Cited Findings
- **Menlo:** most enterprise markets lack "connected systems, complete context, and verifiable outcomes." Post-training is hard, and most app companies lack the expertise. [Opinion/framing] — [Menlo](https://menlovc.com/perspective/2026-the-state-of-enterprise-ai/)
- **Gartner:** cancellations are driven by "escalating costs, unclear business value, inadequate risk controls," plus widespread "agent washing." [Analyst forecast; Secondary] — [Forbes](https://www.forbes.com/sites/robertszczerba/2026/07/07/why-40-of-agentic-ai-projects-may-be-canceled-by-2027/); [Agentmarketcap](https://agentmarketcap.ai/blog/2026/04/05/gartner-40-percent-agentic-ai-projects-canceled-2027)
- **McKinsey 2026:** agent scaling is up, but EBIT impact is flat (37%), and only ~6% are high performers. [Survey; Secondary] — [LeafCraft](https://leafcraft.ai/blogs/mckinsey-state-of-ai-2026-ai-agents-ebit-productivity)
- **a16z (Acharya):** the 2027 bottleneck is the "human coordination bottleneck," not intelligence. [Opinion; Secondary] — [TechFlow](https://www.techflowpost.com/en-US/article/36028/anish-acharya-illscience-a16z-2027-ai)
- **Sequoia:** "the diffusion gap is the opportunity," meaning enterprise adoption lags model capability by months or years. [Opinion; Secondary] — [The AI Opportunities](https://www.theaiopportunities.com/p/sequoia-ai-ascent-2026-the-future)
- **ServiceNow** (Bardoliwalla, on why agent identity matters): "Without that baseline, every guardrail is just advisory." [Company claim/framing] — [SiliconANGLE](https://siliconangle.com/2026/10/15/servicenow-adds-ai-agent-controls-and-employee-automation-tools/)
- **Microsoft's own roadmap names the sprawl problem:** an Action center to "surface inactive and ownerless agents" and an Agent Map to "identify agents performing similar work." [Company claim] — [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)
- **YC W27:** air-gapped and regulated AI; companies owning their models with "workflows into evals and production failures into training data." [Opinion/framing] — [YC RFS](https://www.ycombinator.com/rfs)
- **a16z CISO survey:** 46% worry about agents exceeding permissions. [Survey; Secondary] — [a16z on X](https://x.com/a16z/status/2115537851601551491)
- **G2:** 74% of buyers will shop alternatives at renewal, a churn-risk signal for seat-priced incumbents. [Survey] — [SaaStr](https://www.saastr.com/g2s-2026-ai-agents-report-only-9-of-buyers-think-seat-pricing-is-fair-57-want-usage-based-and-74-will-shop-you-at-renewal/)

### Inferences
- Taken together, the named gaps (verifiable outcomes, value attribution, ownership, runtime controls, human coordination) all point to a missing **object layer that binds agent work to accountable humans and business records**: who owns this agent run, which record it changed, what approval it needs, and what value it produced. Incumbents are building this **for admins** (Agent 365, AI Control Tower, Google admin console). The **end-user, cross-tool version** (an attention queue spanning Slack, Teams, Gmail, Jira, and CRM) is the clearest unclaimed space. Two risks: Google's team minis and Microsoft's Autopilot-in-Workspaces could close part of it within their own suites during H1 2027, and Slack's API terms constrain any cross-tool player.
- Because supervision startups are being funded as security products for regulated industries, a business-user-facing product would need to show **compliance value** (audit trail, policy enforcement, evidence for regulators) as well as productivity.

### Gaps
- No investor publication explicitly naming "agent inbox," "human attention queue," or "generative UI for business users" as an open gap was found. The inference above is drawn from adjacent named gaps.
- Forrester and IDC 2026 predictions on agent workspaces were not retrieved.
