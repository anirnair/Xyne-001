# How AI agents are changing day-to-day work for designers, PMs, researchers/analysts and internal ops teams (as of 15 Dec 2026)

Evidence labels used throughout:
- **[measured]**: counted data such as job-postings or hires data, or citation audits
- **[survey]**: self-reported survey data
- **[company claim]**: a vendor's own statement or marketing
- **[anecdote/opinion]**: a practitioner essay, a blog or a single listing
- **[secondary]**: a figure relayed by an aggregator that I did not verify at the primary source

All dates are 2026 unless noted. Anything dated before mid-2026 is flagged as older.

---

## 1. Design: how designers work now, whether they ship code, what happened to handoff, design systems and review, their complaints, and generative UI

### Takeaway
By late 2026 the main design tools are agent-first and code-adjacent:
- Figma's agent is in open beta on paid plans.
- "Code layers" put real code on the canvas.
- Claude Design creates prototypes and design-system-aware mockups for designers and for non-designers.

Designers in Figma's survey report large gains in speed and quality. The hiring data, however, shows design and UX research openings and hires at record lows while PM demand rises. Practitioners complain about:
- generic "AI look" output
- vibe-coded prototypes being mistaken for shippable product
- craft erosion

Generative UI exists in consumer AI surfaces from Google. I found no evidence that it is common in ordinary enterprise products.

### Cited Findings

**Tools and capabilities (company claims)**
- **Figma Config 2026 (keynote 24 June 2026).** [company claim]
  - The Figma agent moved to **open beta for all paid plans**. It can "generate and remix designs, automate routine tasks, and give design feedback."
  - Users can guide it by attaching files, adding skills and connecting third-party tools.
  - **Agent chats are now visible to collaborators in a file.**
  - Source: [Figma Forum – Everything announced at Config 2026](https://forum.figma.com/product-updates-3/everything-announced-at-config-2026-55221)
- **Also announced at Config 2026.** [company claim] Source: [Figma Forum](https://forum.figma.com/product-updates-3/everything-announced-at-config-2026-55221)
  - **Generative plugins**: describe a tool and the agent builds a reusable plugin inside the file, with no code needed.
  - **Figma Motion**: timeline animation, with "dev-ready" output.
  - **WebGPU shaders**, which can be exported via MCP.
  - **Weave** AI image tools.
  - **Coming soon (waitlist)**: **Code layers** ("work with code on the canvas... clone a repository") and the agent in FigJam and Slides.
- **Conflicting secondary detail.** One recap says Code Layers were "landing in July" and run on Figma Make, with branching and GitHub/local-folder import. Another reports that on 28 May Figma added Make capabilities to "visually edit production codebases without leaving the canvas," plus a git workflow (branches, reverting commits). [secondary] Sources: [CMSWire](https://www.cmswire.com/digital-experience/figma-launches-code-layers-motion-at-config-2026/); [dragdropship recap](https://dragdropship.com/blog/figma-config-2026-what-it-actually-means-for-no-code-and-the-web). The official forum post lists Code layers as "coming soon", so GA timing is unconfirmed.
- **Claude Design.** [company claim + press] Sources: [Anthropic – Introducing Claude Design](https://www.anthropic.com/news/claude-design-anthropic-labs); [MacRumors](https://www.macrumors.com/2026/04/17/anthropic-claude-design/); [Fast Company update](https://www.fastcompany.com/91561193/anthropics-updated-claude-design-gives-vibe-coders-more-control)
  - Launched **17 April 2026** by Anthropic Labs as a research preview for Pro, Max, Team and Enterprise. It is off by default for Enterprise.
  - It generates design systems, prototypes, interactive sites, slide decks and one-pagers.
  - Anthropic pitches it as letting PMs "sketch out feature flows and hand them off to Claude Code for implementation." A marketing line reads "Turn a static mockup into a shareable, interactive prototype... No PRs, no code review."
  - Exports: PDF, PPTX and HTML. Integrations include Canva, Lovable, Miro, Replit and Vercel.
  - A later update (Fast Company) improved how design systems are applied to generated prototypes.

**How designers feel about AI (survey)**
- **Figma State of the Designer 2026.** [survey] Source: [Figma blog](https://www.figma.com/blog/state-of-the-designer-2026/)
  - 906 digital designers, surveyed with NewtonX across NA, APAC, Europe, LATAM and the Middle East. Field dates were not stated.
  - **91%** say new AI tools improve their designs, **89%** say they work faster and **80%** say they collaborate better.
  - Designers who lean into AI are **25% more likely** to be satisfied at work.
  - How designers define "craft": visual polish 58%, thoughtful problem solving 47%, clear UX 36%, emotion and delight 35%.
  - Non-designers are "increasingly joining the design process", but no number is given.
- **Secondary figures on the same report.** [secondary] These are from aggregators, not the Figma page I fetched. Sources: [mikegingerich.com](https://www.mikegingerich.com/blog/figma-72-of-designers-use-generative-ai-in-2026/); [creativeainews](https://www.creativeainews.com/blog/figma-state-of-design-2026-ai-impact/)
  - **72%** of designers use generative AI. One aggregator says 73%.
  - The profession is split: 36% say it improved, 35% worse, 29% unchanged.
  - About a third name burnout or workload as a top challenge.

**Hiring (measured, global and US)**
- **Lenny Rachitsky, "State of the tech job market: late 2026" (10 Nov 2026).** Data from TrueUp (global postings at 9,000+ tech companies) and Live Data Technologies (US hires). [measured] Source: [Lenny's Newsletter](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late)
  - About **1,900 open product design roles** globally, a **record low** and **down 28% YoY**.
  - US product-designer hires: about **12,600** in the past 12 months, versus **27,600 in 2022**.
  - Only **108 open UX researcher roles** globally. US UXR hires were about 1,800, **down 66% from 2022**.
  - The PM-to-design openings ratio is **3.8:1**, up from 2.6 earlier in 2026 and 1.9 in early 2023.
- **Other declines from the same report.** [measured] Front-end engineer openings fell 51% and iOS/Android 46%, which suggests UI-building work is being absorbed. Source: [Lenny on X](https://x.com/lennysan/status/2120640209779884381)

**Practitioner complaints (anecdote/opinion, March to July 2026)**
- Designers say AI-assisted coding makes shipping much faster but "first-release quality suffers." A vibe-coded prototype is not production code and can create problems for the team. [anecdote] Source: [Ron Goldin – 9 designers open up about AI-assisted coding](https://rongoldin.substack.com/p/9-designers-open-up-about-ai-assisted)
- Leaders treat a vibe-coded prototype as a ship date, and engineering often throws the code away and rebuilds. [opinion] Source: [Medium/Design Bootcamp](https://medium.com/design-bootcamp/ai-isnt-replacing-designers-but-vibe-coding-is-already-failing-them-265950813edb)
- **Sameness, or the "AI look".** [opinion] Sources: [skillsui.app](https://skillsui.app/blog/the-vibe-coders-guide-to-ui-design); [Medium/Design Bootcamp](https://medium.com/design-bootcamp/vibe-coding-is-taking-over-design-but-is-it-actually-good-for-product-0ab6299d7126)
  - Without direction, AI falls back on "the most average UI", such as Tailwind defaults and Inter everywhere.
  - One designer said the AI "kept normalizing the layout" and went back to sketching on paper.
- **Skill erosion.** "Vibe coding makes you a bad designer." AI lowers the cost of execution but not the need for judgment. [opinion] Source: [UX Planet](https://uxplanet.org/vibe-coding-makes-you-a-bad-designer-a2e557635652?gi=a7de4ad9ae39)
- **Value shift.** Generic UI iteration is among the design work "now worth less" because AI does it quickly. [opinion] Source: [Mantlr](https://mantlr.com/blog/vibe-coding-paradox-designer-value)

**Generative UI (interfaces generated on the fly)**
- **Older (Nov 2025).** Google launched "dynamic view" in the Gemini app as an experiment. It uses agentic coding to "design and code fully customized interactive responses for each prompt." [company claim] Source: [9to5Google](https://9to5google.com/2025/11/18/gemini-3-launch/)
- **2026.** Generative UI in Google Search/AI Mode was announced at I/O 2026. A summer 2026 free rollout is reported only by secondary sources. [secondary] Sources: [Wikipedia – Google I/O](https://en.wikipedia.org/wiki/Google_I/O); [Eleken](https://www.eleken.co/blog-posts/generative-ui)
- The terminology has not settled. "Generative UI", "generative interfaces" and "dynamic view" are used interchangeably. [opinion] Source: [Eleken](https://www.eleken.co/blog-posts/generative-ui)

### Inferences
- **Two signals point in opposite directions.**
  - Designers who use AI report high satisfaction and speed [survey].
  - Market demand for dedicated designers and UX researchers is at record lows [measured].
  - A likely reading is that design work is being spread across PMs, engineers and agents rather than vanishing. The survey sample (employed designers) may also over-represent people who are thriving.
- **Where design work happens is moving.** Tools that put code on the canvas (Code layers, Make editing production codebases), Claude Design's PM-to-Claude-Code handoff and Figma's "dev-ready" Motion all aim to remove the classic static-mock-to-engineer handoff. Design systems are becoming the constraint that makes agent output on-brand. Both Claude Design's update and Figma's "skills" point that way.
- **Visible agent chats are a review artifact.** Making Figma agent chats visible to collaborators in a file suggests that critique is starting to include reviewing the prompt and agent history, not only the pixels.
- **"AI look" and generative UI are the same tension.** If interfaces are generated per user, the design system and its constraints become the real deliverable. I found no evidence that generative UI has spread beyond Google's own AI surfaces into mainstream enterprise apps.

### Gaps
- **Code shipping.** I found no measured data on the share of designers who ship production code in late 2026. Figma's public blog excerpt had no code-shipping figure, and the full PDF was not read.
- **Figma Config adoption.** I found no adoption metrics for the Figma agent or Code layers after Config, and no confirmed GA date for Code layers.
- **Other tools.** No primary 2026 data on v0, Lovable or Cursor use among designers.
- **Forum sentiment.** No direct r/UXDesign or Designer News threads were retrieved.
- **NN/g.** No NN/g 2026 article was retrieved.
- **Generative UI.** No production examples beyond Google surfaced.

---

## 2. Product management: specs for agents, PMs prototyping and synthesising, whether the "builder" role is real, and PM complaints

### Takeaway
PM demand is rising: openings are at a nearly four-year high, and AI and agent skills ("LLM", "Claude", "MCP", "evals") now top PM job descriptions.

PMs use AI mostly for production work such as PRDs, prototypes and communication. They use it far less for strategy.

The "builder" (PM+design+eng) exists as a title at some companies, but it is not a tracked category in large job datasets. One audit found most PM postings unchanged since 2022.

The main complaints have moved from "producing specs" to **review and judgment**: too many cheap prototypes, feedback scattered across threads, and prototypes winning support before anyone checks the problem.

### Cited Findings

**Demand and skills (measured)**
- **PM openings and hires.** [measured] Source: [Lenny's Newsletter – late 2026](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late)
  - Open PM roles are at a nearly four-year high, **up 75% from the March 2023 low**.
  - PM's share of US hiring rose from 16% (2021) to 21% (2026).
  - The US hired about **2.9 PMs per designer** in the past 12 months, versus 1.9 in 2022.
- **Skills in PM job descriptions.** [measured] Source: [Lenny's Newsletter – late 2026](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late)
  - "LLM" is the most-mentioned skill.
  - "Claude" is third.
  - Cursor, OpenAI and MCP are in the top eight.
  - "Evals" is in the top ten.
- **Unverified hires figure.** A secondary summary claims actual US PM hires fell 4% YoY even as postings rose. I did not find this in Lenny's text. [secondary, unverified] Source: [aiweekly.co](https://aiweekly.co/alerts/lennys-newsletter-pm-openings-up-75-as-engineer-hiring-halves)

**What PMs use AI for (survey)**
- **Lenny's AI productivity survey (1,750 respondents).** [survey; publication date not confirmed, likely 2025, so older] Source: [Lenny's Reads podcast summary](https://pod.wave.co/podcast/lennys-reads/ai-tools-are-overdelivering-results-from-our-large-scale-ai-productivity-survey)
  - Top PM value: writing PRDs (21.5%), mockups and prototypes (19.8%), and communication (18.5%).
  - User research was only 4.7% and roadmapping 1.1%.
- **State of Product Management 2026 (about 250 professionals).** [survey; secondary summary of the PDF] Source: [State of Product Management 2026 PDF](https://3434168.fs1.hubspotusercontent-na1.net/hubfs/3434168/SPM26/State%20of%20Product%20Management%202026_Final.pdf)
  - **47.1%** already hand feedback synthesis to AI.
  - Only **14.3%** trust AI with prioritization.

**The "builder" role (anecdote, and evidence against it)**
- **Example job listings.** [anecdote: individual listings]
  - Postman "Product Builder" (posted 23 July 2026), blending PM, engineering and customer empathy. Source: [zapply listing](https://zapply.jobs/jobs/392cde13-fd32-4a25-ba12-2ca4b45a5a15/)
  - Workweek "Product Designer [Builder]" (March 2026), which stresses shipping working product without fully defined specs or PRDs. Source: [designproject.io](https://designproject.io/jobs/jobs/product-designer-builder-at-workweek-c1ihxv)
  - A Sydney "Product Builder (PM/Product Engineer)" listing. Source: [Certus](https://www.certusrecruitment.com/us/jobs/1694355s17-Product-Builder-Product-Manager-Product-Engineer-/)
- **Evidence against a large-scale shift.**
  - Lenny's late-2026 data does not track "builder", "hybrid" or "design engineer" as categories. [measured, by absence] Source: [Lenny's Newsletter](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late)
  - One analysis manually audited 200 PM postings and found **196 "could have been written in 2022"**. It also found PM, engineering and design openings combined grew only 2% in 12 months. [anecdote/secondary] Source: [acend Substack](https://acend.substack.com/p/the-safest-job-in-tech-has-a-hiring)
  - The "PM becomes product builder" narrative is pushed by Products That Count, which runs a CPO community and has a stake in the idea. Source: [Products That Count](https://newsletter.productsthatcount.org/p/the-job-market-just-confirmed-what)

**Complaints and the new bottleneck (opinion)**
- **Forbes (26 Aug 2026).** "AI has made judgment the new product management bottleneck." Prototypes are becoming "the main instrument of cross-functional alignment." Cheap prototypes may "gather constituencies" before anyone checks whether the problem was worth solving. [opinion] Source: [Forbes](https://www.forbes.com/sites/stephenwunker/2026/08/26/ai-has-made-judgment-the-new-product-management-bottleneck/)
- **Undraft (Aug 2026).** Generation time dropped by an order of magnitude, but review time did not. "Five prototypes in flight means five Slack threads." [vendor opinion] Source: [Undraft](https://undraft.page/blog/ai-prototype-review-workflow-for-product-teams/)
- **Aakash Gupta, quoted by Enterpret.** The bottleneck is now "figuring out what to build." [opinion] Source: [Enterpret](https://www.enterpret.com/blog/how-ai-is-changing-product-management-what-pms-need-next)
- **Product School.** The constraint has moved from engineering bandwidth to GTM, security, integration and adoption. [opinion] Source: [Product School](https://productschool.com/blog/ai-for-product-managers/ai-product-prioritization)
- **36Kr.** PMs worry that drawing prototypes, writing detailed PRDs and aligning fields with developers are losing value. Reviews now centre on a clickable product rather than a static wireframe. [opinion] Source: [36Kr](https://eu.36kr.com/en/p/4042627307263108)
- **Enterprise AI more broadly.** The "real bottleneck comes after the demo." [opinion] Source: [AIwire, 7 Oct 2026](https://www.hpcwire.com/aiwire/2026/10/07/the-real-enterprise-bottleneck-in-enterprise-ai-comes-after-the-demo/)

### Inferences
- **The PM is becoming the person who writes specs for agents.** Claude Design is explicitly pitched as "PMs sketch flows, hand off to Claude Code" (Section 1). PM job descriptions list MCP and evals, and synthesis is commonly delegated. All of this fits PMs writing intent and specs consumed by agents.
- **"Specs for agents" is not yet measured.** No survey I found quantifies it directly.
- **Review load is the most consistent complaint.** It appears in Forbes, Undraft and AIwire. No product has clearly solved prototype review and comparison or "decision capture" across many parallel agent outputs.
- **"Builder" is a real but niche title.** Its spirit, PMs prototyping and owning more of design, is showing up in the PM-to-designer ratio (3.8:1) more than in job titles.

### Gaps
- **Builder postings.** No LinkedIn Economic Graph or Indeed Hiring Lab analysis of "builder" or hybrid postings was found.
- **Review load.** No survey quantifies PM review load or prototype counts.
- **Unverified survey.** A General Assembly survey (117 PMs; 39% comprehensive AI training, 45% self-taught, 66% "shadow AI") appeared in search snippets, but I could not tie it to a verifiable URL, so I have excluded it from findings.
- **Older data.** Lenny's 2026 PM-specific AI survey, if one exists, was not found. The 1,750-person survey is likely 2025.
- **Forum threads.** No direct r/ProductManagement threads were retrieved.

---

## 3. Research and analysis: deep research tools, data-analysis agents, user-research synthesis, and complaints about verification, citations and shallowness

### Takeaway
Use of AI in research is close to universal, but trust is low. Measured audits show deep research agents produce *more* hallucinated or broken citation URLs than standard search-augmented chat. Researchers report that validating AI synthesis eats much of the time saved.

UX research as a job category has collapsed in hiring terms: 108 open roles globally. That pushes synthesis onto PMs and designers who use tools such as Dovetail. Synthetic users are widely discussed but rarely used.

### Cited Findings
- **Citation audit of LLMs and deep research agents (April 2026).** [measured] Sources: [arXiv 2604.03173](https://arxiv.org/html/2604.03173v1); [alphaXiv abstract](https://www.alphaxiv.org/abs/2604.03173)
  - **3–13% of citation URLs were hallucinated** (no Wayback record), and **5–18% were non-resolving**.
  - **Deep research agents had the highest rates.** A secondary summary gives 10.7% aggregate hallucination for deep research agents versus 4.8% for search-augmented LLMs [secondary].
  - More citations per query did not reduce errors per citation.
- **Fabricated references in published papers (The Lancet, Topaz et al., 2026).** [measured] Source: [STAT News, 7 May 2026](https://www.statnews.com/2026/05/07/lancet-study-finds-steep-rise-fraudulent-citations-academic-papers/)
  - In 2023, 1 in 2,828 biomedical papers contained a fabricated reference. By 2025 it was 1 in 458.
  - The study covered 4,046 fabricated citations in 2,810 papers.
- **Citation-checking tools are imperfect.** They are useful for screening but unreliable because of extraction errors, metadata inconsistencies and gaps in database coverage. [measured/evaluation] Source: [arXiv 2607.22693](https://arxiv.org/html/2607.22693v2)
- **User Interviews, "State of Synthetic Users 2026".** [survey] Source: [Development Corporate summary](https://developmentcorporate.com/product-management/synthetic-users-in-2026-why-97-of-researchers-use-ai-but-only-8-trust-ai-generated-participants/)
  - 150 research professionals.
  - Near-universal AI use (headline: 97%).
  - Only **8%** use synthetic-user tools regularly, and 21% have tried them once or twice.
  - **63%** say their organization has no stance on synthetic users.
- **Maze, "Future of User Research 2026".** 69% of respondents use AI in at least some research projects. [survey; secondary via Koji] Source: [Koji](https://www.koji.so/blog/dovetail-data-export-migration-2026)
- **Dovetail.** [company claim] Sources: [Dovetail tools page](https://dovetail.com/research/tools-for-researchers/); [T2C Online, July 2026](https://t2conline.com/everyones-building-synthetic-customers-now-dovetail-software-says-most-are-getting-the-method-wrong/)
  - Positions itself as an "AI-native customer intelligence platform" whose synthesis links themes back to source sessions.
  - Its July 2026 content argues synthetic "digital twins" only work when built from real customer data.
- **Dovetail user reviews (Dec 2026).** Reviewers report AI tagging that needs manual correction and AI summaries that are "sometimes unreliable" and need regenerating. Pricing is a recurring complaint. [anecdote: review aggregation] Sources: [G2 Dovetail reviews](https://www.g2.com/products/dovetail-research-pty-ltd-dovetail/reviews); [TrustRadius](https://www.trustradius.com/products/dovetail-user-research/reviews)
- **Lock-in.** A competitor guide covers "What exports and what does not" when leaving Dovetail, a sign that research repositories create lock-in concerns. [vendor/anecdote] Source: [Koji](https://www.koji.so/blog/dovetail-data-export-migration-2026)
- **UX research hiring.** [measured] Source: [Lenny's Newsletter](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late)
  - Only 108 open UXR roles globally.
  - US UXR hires were down 66% from 2022.
  - PMs rarely use AI for user research (4.7% in Lenny's earlier survey, Section 2).

### Inferences
- **The verification burden grows with the tool.** Deep research agents output more citations and more errors per query. "Checking the agent's work" is therefore a growing, unpriced part of analyst and researcher time.
- **Synthesis is moving to non-researchers.** Specialist UXR roles are collapsing while synthesis is delegated to AI (47% of PMs, Section 2). Shallow or unvalidated synthesis is likely to rise, with fewer trained researchers to catch it.
- **Provenance is the trust feature.** Tools that keep provenance, such as Dovetail linking themes to source clips, address the main trust complaint. Reviews say the summaries themselves are still unreliable.

### Gaps
- **Analysts.** No 2026 study specifically measures financial or business analysts' use of deep research tools (ChatGPT, Claude, Gemini, Perplexity) or their error rates at work.
- **Data-analysis agents.** No measured data found on data-analysis agents (for example, BI and notebook agents) in late 2026.
- **Condens survey (unverified).** It was reported in snippets: 332 practitioners; 71% say AI speeds analysis, 71% say validation takes significant time, 21% trust AI output with minimal review. The primary page was not retrieved, so it is not listed as a cited finding.
- **Dovetail.** No Dovetail-published 2026 "state of research" report was found.

---

## 4. Internal operations: IT service desk, HR and recruiting, procurement and business ops. Where agents handle queues and exceptions, where humans approve, and how exceptions are handled

### Takeaway
Agents now sit inside the systems of record:
- ServiceNow EmployeeWorks (which absorbed Moveworks)
- Jira, where agents can be ticket assignees
- Workday HR agents
- AI interviewers in recruiting

Vendor resolution claims (50–98%) far exceed independent benchmarks (median about 22% deflection). Many vendor figures cannot be verified.

Human approval is formally kept at high-stakes points (who advances in hiring, procurement awards). Most organizations have **not** written down when an agent may act alone: only 18% of procurement leaders have.

Recruiting is the clearest exception-flood case. AI-written applications pushed 86% of employers to change their process, most often by **adding more human interviews**.

### Cited Findings

**IT service desk**
- **ServiceNow EmployeeWorks.** Launched 26 Feb 2026, it combines Moveworks conversational AI and enterprise search with ServiceNow's portal and workflows. Standalone Moveworks is less available. [secondary on a company announcement] Source: [servicedeskagents.com](https://servicedeskagents.com/)
- **Vendor resolution and deflection claims.** [company claim / secondary] Sources: [sim.ai benchmarks](https://www.sim.ai/library/realistic-it-ticket-deflection-ai-resolution-rate-benchmarks-2026); [servicedeskagents.com](https://servicedeskagents.com/); [btrnsfrmd](https://btrnsfrmd.com/blog/servicenow-ai-agents-now-assist-itsm-2026/)
  - Moveworks reports **88% autonomous resolution** at a single named deployment (Broadcom's internal IT).
  - Moveworks' general range is 50–75% deflection, with about two months to implement.
  - A ServiceNow-side blog cites "up to 98%" deflection. It says the ceiling is set by CMDB accuracy (the configuration database of IT assets), runbooks and knowledge quality, not by the model.
- **Independent benchmarks.** [secondary benchmark; sim.ai is itself a vendor] Sources: [sim.ai](https://www.sim.ai/library/realistic-it-ticket-deflection-ai-resolution-rate-benchmarks-2026); [servicedeskagents.com – deflection rates](https://servicedeskagents.com/deflection-rates/); [servicedeskagents FAQ](https://servicedeskagents.com/faq/)
  - Median AI self-service deflection is **22%** (P10–P90: 8–45%).
  - There is "no published Gartner number" for deflection.
  - A widely cited Aisera customer page "published no percentage at all" when checked on 7 Sep 2026.
  - Vendor 40–60% figures apply only to L1 (first-line) volume.
- **Pricing pain.** Headline deflection does not match cost: "Your deflection rate is not your invoice." [opinion] Source: [AI Tool Lab](https://www.aitoolbox.hk/articles/best-ai-service-desk-software-2026-servicenow-vs-freshservice-vs-jira-service-management-vs-moveworks/)
- **Agents in Jira.** Open beta 25 Feb 2026, reportedly GA at Team '26. Agents (Rovo and third-party coding agents) appear as **assignees on tickets** and on sprint boards. AI work is metered on Rovo credits, reportedly from 3 Dec 2026. [secondary on company announcements] Sources: [getsliq](https://getsliq.com/blog/jira-ai-agents); [Traversaal comparison](https://blog.traversaal.ai/jira-vs-linear-vs-notion-ai-which-fits-agents-that-file-and-close-tickets/); [buzzclan](https://buzzclan.com/atlassian/atlassian-rovo/)

**HR and recruiting**
- **Greenhouse 2026 Future of Hiring Employer Report (released 19 Nov 2026).** [survey; vendor-run] Source: [Greenhouse newsroom](https://www.greenhouse.com/newsroom/nine-in-ten-employers-believe-theyve-turned-away-real-candidates-as-ai-floods-job-applications)
  - Sample: 1,347 recruiters and hiring managers in the US, UK, Ireland, Germany and Australia. US n=568. Fielded 24 Sep–12 Oct.
  - **90%** of US employers believe they rejected real candidates because applications looked fake or AI-generated.
  - 81% have seen applicants try to game screening: 49% saw false skill claims, and **28% saw hidden text aimed at AI reviewers**.
  - **86% changed their hiring process. Of those, 57% added another human interview.**
  - **52%** already use AI interviews, and **73%** use or plan them within a year.
  - "Deciding which candidates advance" ranked **last** (7%) among tasks employers would give an AI agent.
  - Only 3 in 100 applications reach an interview. Time-to-fill is 62 days, and shortlisted candidates wait 19 days for a first interview.
  - Candidate side (US n=1,200): only **7%** would refuse an AI interview, and 70% of those who had one say it helped them show their skills.
  - UK/Ireland: 89% believe they turned away real candidates. Source: [Greenhouse UK](https://www.greenhouse.com/uk/newsroom/nearly-nine-in-ten-employers-in-the-uk-and-ireland-believe-theyve-turned-away-real-candidates-as-ai-floods-job-applications)
- **Robert Half (10 March 2026; US, 2,000+ hiring managers).** [survey] Source: [Robert Half press release](https://press.roberthalf.com/2026-03-10-Robert-Half-survey-67-of-HR-leaders-report-AI-generated-applications-are-slowing-hiring)
  - **67%** of HR leaders say AI-generated applications are slowing hiring.
  - 20% report delays of more than two weeks.
  - 65% say the surge makes verifying skills harder.
- **Fast Company** reports employers rejecting real candidates on suspicion of AI. [press] Source: [Fast Company](https://www.fastcompany.com/91651591/employers-are-rejecting-real-candidates-because-they-think-their-applications-are-ai-generated)
- **Workday.** [company claim] Sources: [Workday newsroom, 8 Oct 2026](https://newsroom.workday.com/2026-10-08-Workday-Named-as-a-Market-Shaper-in-the-2026-Gartner-R-Emerging-Market-Quadrant-for-AI-Agents-in-Human-Resources-Established-Vendors); [Workday blog](https://blog.workday.com/en-sg/2026-gartner-magic-quadrant-hcm.html)
  - Named "Market Shaper" in Gartner's **first** Emerging Market Quadrant for AI Agents in HR (Oct 2026).
  - Positions its agents as acting "within existing HR policies and approval chains" with a human in the loop.
- **Critique of Workday.** Customers must specify themselves which actions run autonomously and which need approval, and how adoption is measured is unclear. [opinion] Source: [VaaSBlock](https://www.vaasblock.com/tech/workday-ai-hcm-enterprise-automation-revenue-2026/)
- **Gartner HR plans and oversight.** [secondary on Gartner; survey dates conflict between sources] Sources: [eSkill](https://www.eskill.com/resources/blog/ai-agents-hiring); [FutureWarns](https://futurewarns.com/ai-in-human-resources-2026/); [Lexology, Nov 2026](https://www.lexology.com/library/detail.aspx?g=e11e3ec9-c684-4c3d-984f-8c15dde289b9)
  - 82% of HR leaders plan some agentic AI within 12 months.
  - Gartner projects half of HR activities will be AI-automated or agent-performed by 2030.
  - Gartner warns over 40% of agentic projects could be cancelled by end-2027.
  - Gartner's oversight framing is a spectrum: **in the loop** (action waits for approval), **on the loop** (agent acts while a human monitors) and **out of the loop** for defined tasks.

**Procurement**
- **Gartner CPO survey (press release 1 Dec 2026).** [survey; primary page returned 403, figures via syndicated coverage] Sources: [Gartner press release](https://www.gartner.com/en/newsroom/press-releases/2026-12-01-gartner-survey-finds-cost-is-where-ai-delivers-the-least-value-for-chief-procurement-officers); [Wisevoter](https://wisevoter.com/world/2026/12/01/ai-value-procurement-readiness-gartner-survey); [Infralog](https://www.infralog.in/gartner-survey-finds-low-value-of-ai-in-procurement/)
  - 213 procurement executives in NA, Western Europe and APAC, surveyed March–April 2026.
  - Headline: **cost is where AI delivers the least value** for CPOs.
  - Only **18%** have fully set rules for when AI can act without human sign-off, the lowest of seven readiness measures.
  - **23%** have fully redesigned core procurement processes, and 23% have redesigned roles.
  - Readiness explains **65%** of the difference in value captured.
  - Gartner advises documenting **how exceptions are handled and when they escalate** *before* defining agent autonomy.
- **Gartner survey of 297 cybersecurity leaders.** **54%** have no defined approach to limiting AI agent access, or rely only on predefined human access. [survey; secondary via vendor] Source: [Jaggaer](https://www.jaggaer.com/blog/ai-guardrails-for-procurement)
- **Suggested approval points.** A practitioner article recommends a named human decision for awards, commitments, exceptions, sensitive supplier communications and policy changes. [opinion] Source: [TechYorker](https://techyorker.com/agentic-ai-in-procurement-what-to-automate-first-and-where-humans-stay-in-control/)

### Inferences
- **Recruiting shows an AI arms race in which exceptions return to humans.** Candidates' AI inflates volume and adds hidden prompt-injection text. Employers' AI screens and interviews, then employers add *human* interviews to restore trust. The approval step (who advances) stays human by preference: it ranked last for delegation.
- **In IT, agent outcomes depend on knowledge quality.** The gap between vendor and independent deflection numbers, plus ServiceNow's own caveat about CMDB and knowledge, suggests exception handling is limited by bad knowledge bases and data, not model capability.
- **Approval policy is the missing artifact in ops.** Only 18% of procurement organizations have codified autonomy rules, and 54% have no agent-access approach. Vendors (Workday) push this definition onto customers.
- **Ops agents are attached to records, not chat.** Agents are moving into the record systems as assignees on tickets, workers inside HCM approval chains and sourcing workflows.

### Gaps
- **Exception routing.** No measured data on how ops teams route exceptions that agents cannot resolve, for example the share escalated or time-to-resolution for escalated items.
- **Primary metrics.** No primary ServiceNow or Moveworks 2026 customer-wide metrics; only single-deployment claims.
- **Gartner HR and IT agentic surveys.** Not retrieved first-hand (paywalled).
- **Business ops and finance ops.** Not covered in depth.
- **Forum sentiment.** No r/sysadmin or r/humanresources threads retrieved.
- **ZipRecruiter.** A ZipRecruiter 2026 figure (48% say AI increased application volume) appeared only in snippets without a verifiable URL.

---

## 5. Where work "lives" (chat, canvas or file, ticket, doc, record), object-centred versus chat-centred work, and handoffs between people and agents

### Takeaway
Vendor roadmaps in 2026 have moved clearly toward **agents attached to objects**:
- Figma agent chats saved in the design file and visible to collaborators
- Jira and Linear agents as ticket assignees that return pull requests
- Workday agents inside HR approval chains
- Notion Custom Agents in workspace databases

Chat is the entry point, but the durable output and the handoff happen on a file, ticket or record. Practitioners complain about feedback scattering across chat threads when many agent outputs are in flight. I found no usage data comparing chat-centred and object-centred work.

### Cited Findings
- **Figma.** Agent chats are now visible to collaborators in a file. Users guide the agent by attaching files, adding skills and connecting third-party tools. Generative plugins live in the file and are available to anyone with file access. [company claim] Source: [Figma Forum](https://forum.figma.com/product-updates-3/everything-announced-at-config-2026-55221)
- **Jira.** Agents are assignable on tickets and appear on sprint boards next to people. Both Rovo and third-party coding agents can be assigned work. [secondary/company] Source: [getsliq](https://getsliq.com/blog/jira-ai-agents)
- **Linear.** Linear's agent assigns issues to external coding agents that "ship the fix as a pull request." Coding sessions cost model tokens plus $0.25 per 20-minute sandbox block. [secondary] Source: [Traversaal](https://blog.traversaal.ai/jira-vs-linear-vs-notion-ai-which-fits-agents-that-file-and-close-tickets/)
- **Notion.** Notion's Custom Agents run on credits. A "Notion Agent+ for Jira" app lets Jira users ask about the linked Notion pages and decisions behind a ticket. [company/marketplace] Sources: [Atlassian Marketplace](https://marketplace.atlassian.com/apps/2117168745/notion-agent-for-jira); [Traversaal](https://blog.traversaal.ai/jira-vs-linear-vs-notion-ai-which-fits-agents-that-file-and-close-tickets/)
- **Claude Design.** Its handoff runs from prototype to Claude Code for implementation, and outputs export as PDF, PPTX or HTML. The handoff object is a file or bundle, not a ticket. [company claim] Source: [Anthropic](https://www.anthropic.com/news/claude-design-anthropic-labs)
- **Fragmented feedback.** "Five prototypes in flight means five Slack threads." [vendor opinion] Source: [Undraft](https://undraft.page/blog/ai-prototype-review-workflow-for-product-teams/)
- **Prototypes as the alignment artifact.** Prototypes, rather than documents, are the alignment artifact. [opinion] Source: [Forbes](https://www.forbes.com/sites/stephenwunker/2026/08/26/ai-has-made-judgment-the-new-product-management-bottleneck/)
- **HR approval chains.** Workday agents act inside existing approval chains, so the HR record and workflow are the anchor. [company claim] Source: [Workday newsroom](https://newsroom.workday.com/2026-10-08-Workday-Named-as-a-Market-Shaper-in-the-2026-Gartner-R-Emerging-Market-Quadrant-for-AI-Agents-in-Human-Resources-Established-Vendors)
- **A shared logbook across agents.** An open-source "Crew" feature in obsidian-second-brain is "one shared logbook so Claude Code, Codex, Cursor and Grok Bot know what each other did." This is a user-built fix for handoffs between agents. [anecdote/project README] Source: [GitHub – eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)

### Inferences
- **The pattern is "chat to start, object to persist and hand off."** Vendors are turning the agent conversation itself into part of the object: Figma chat history in the file, agent activity on Jira tickets. This makes agent work reviewable by colleagues.
- **Handoffs cross tool boundaries badly.** Notion-to-Jira bridge apps and user-built shared logbooks for agents point to this: context about *why* a decision was made does not travel with the object.
- **Metering attaches cost to work items.** Rovo credits, Notion credits and Linear sandbox blocks attach cost to agent work on objects. This could shape which objects teams let agents touch.

### Gaps
- **No usage data.** No survey or telemetry shows what share of knowledge work happens in chat interfaces versus inside files or records, or how often agent outputs are handed between people.
- **No academic studies.** No HCI or academic studies on object-centred agent collaboration were retrieved for 2026.

---

## 6. Hacks and workarounds: personal agent setups, Obsidian/Notion plus Claude, markdown memory files, MCP stacks, skills libraries, notetakers and voice

### Takeaway
Power users build their own persistent context layer: markdown vaults (Obsidian) with CLAUDE.md and MEMORY.md index files that coding agents read at the start of each session. Popular open-source plugins add capture and search commands, scheduled maintenance agents and cross-agent logbooks.

These setups still depend on the terminal, which limits them for non-technical staff. Vendors are taking the same pattern into their products: Figma "skills" and attached context, generative plugins, and PM job descriptions that name MCP.

### Cited Findings
- **CLAUDE.md as the setup.** Claude Code and Obsidian "work together without any plugin." A CLAUDE.md file at the vault root is read at every session start. [anecdote/guide] Source: [viableedge guide](https://www.viableedge.com/blog/claude-code-obsidian-second-brain)
- **One-fact-per-file memory.** One builder uses a memory folder with **one fact per file plus a MEMORY.md index**. The index is the only file loaded each session, and facts link to each other with wikilinks. [anecdote] Source: [Cyril Simonnet Substack](https://cyrilsimonnet.substack.com/p/i-built-a-second-brain-with-claude)
- **obsidian-second-brain (open source).** [project README] Source: [GitHub – eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)
  - "Persistent memory for Claude Code, Codex and 6 other AI agents, stored as plain markdown in your Obsidian vault."
  - 48 commands: semantic search, "self-rewriting notes", key-less research and **scheduled agents that maintain the vault**.
  - "Crew", a shared logbook across agents.
  - Several forks exist. Source: [GitHub – 2Obe fork](https://github.com/2Obe/obsidian-second-brain)
- **claude-obsidian (open source).** Turns dropped-in sources into linked, cited markdown notes, based on "Karpathy's LLM Wiki pattern." [project README] Source: [GitHub – AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian)
- **Terminal dependence.** Guides tell users to open a terminal in the vault and launch Claude there. The most accessible tip is to ask Claude to write the CLAUDE.md for you. [anecdote] Sources: [codemeetai Substack](https://codemeetai.substack.com/p/how-to-build-a-second-brain-with); [noahvnct Substack](https://noahvnct.substack.com/p/how-to-build-your-ai-second-brain)
- **Vendor versions of the hack.** [company claim] Source: [Figma Forum](https://forum.figma.com/product-updates-3/everything-announced-at-config-2026-55221)
  - Figma's agent accepts attached files, "skills" and third-party tool connections.
  - Generative plugins let designers create one-off personal tools without code.
- **MCP and tools in PM job descriptions.** MCP, Claude, Cursor and evals appear among the top skills in PM job descriptions, which suggests personal agent and connector stacks are becoming expected PM competence. [measured] Source: [Lenny's Newsletter](https://www.lennysnewsletter.com/p/state-of-the-tech-job-market-late)
- **Recruiting-side hacks.** 28% of employers saw hidden text in resumes aimed at AI reviewers, a form of prompt injection used by candidates. [survey] Source: [Greenhouse](https://www.greenhouse.com/newsroom/nine-in-ten-employers-believe-theyve-turned-away-real-candidates-as-ai-floods-job-applications)
- **Designer workarounds.** Returning to paper sketching to escape AI layout normalization, and giving AI explicit style direction to avoid Tailwind/Inter defaults. [anecdote] Sources: [Medium/Design Bootcamp](https://medium.com/design-bootcamp/vibe-coding-is-taking-over-design-but-is-it-actually-good-for-product-0ab6299d7126); [skillsui.app](https://skillsui.app/blog/the-vibe-coders-guide-to-ui-design)

### Inferences
- **The gap these hacks fill.** The "second brain for agents" pattern exists because agents lack persistent, user-owned, cross-tool memory. Builders name re-explaining projects, decisions and people every session as the pain.
- **Who can use them.** Non-technical designers, HR and ops staff are largely excluded from these setups because of the terminal and git workflows. That is a clear product gap: owned, portable, plain-text memory without a command line.

### Gaps
- **Notetakers and voice.** No 2026 survey data was found on meeting-notetaker adoption (Granola, Otter, Zoom/Teams AI notes) or voice-first workflows among these roles. This was not searched in depth because of the tool budget.
- **Notion plus Claude.** No quantitative data on Notion-plus-Claude setups or MCP connector-stack adoption among non-engineers.
- **Skills libraries.** No data on skills-library sharing inside companies.

---

## 7. Gaps that practitioners, analysts and investors name

### Takeaway
The most consistently named gaps across sources are:
1. **Review and verification capacity.** Generation got cheap, judgment did not. This applies to prototypes, research synthesis and citations.
2. **Governance and approval rules for agent autonomy.** Most organizations have not defined when agents may act alone.
3. **Data and knowledge quality as the real ceiling** on ops agents.
4. **Trust and provenance**, in research citations, in AI-generated job applications and in synthetic users.
5. **Persistent context and memory across tools**, which users patch together themselves.
6. **Distinctiveness and craft** against generic AI output.
7. **Unclear cost and metering** for agent work.

### Cited Findings
- **Review is the bottleneck.** [opinion/vendor] Sources: [Forbes](https://www.forbes.com/sites/stephenwunker/2026/08/26/ai-has-made-judgment-the-new-product-management-bottleneck/); [Undraft](https://undraft.page/blog/ai-prototype-review-workflow-for-product-teams/)
  - "AI has made judgment the new product management bottleneck."
  - Generation time fell by an order of magnitude, but review time did not.
- **Verification.** Deep research agents have the highest hallucinated and non-resolving citation rates, and detection tools are unreliable. [measured] Sources: [arXiv 2604.03173](https://arxiv.org/html/2604.03173v1); [arXiv 2607.22693](https://arxiv.org/html/2607.22693v2)
- **Governance gaps.** [survey] Sources: [Gartner via Wisevoter](https://wisevoter.com/world/2026/12/01/ai-value-procurement-readiness-gartner-survey); [Jaggaer citing Gartner](https://www.jaggaer.com/blog/ai-guardrails-for-procurement); [Development Corporate](https://developmentcorporate.com/product-management/synthetic-users-in-2026-why-97-of-researchers-use-ai-but-only-8-trust-ai-generated-participants/)
  - Only 18% of procurement organizations have full rules for when AI acts without sign-off.
  - 54% of organizations have no defined approach to limiting AI agent access.
  - 63% of research organizations have no stance on synthetic users.
- **Knowledge and data quality.** ServiceNow-side analysis says agent resolution is capped by CMDB accuracy, runbooks and knowledge quality, not the model. [opinion] Source: [btrnsfrmd](https://btrnsfrmd.com/blog/servicenow-ai-agents-now-assist-itsm-2026/)
- **Metrics you cannot check.** There is no published Gartner deflection number, and vendor case pages lack percentages. [secondary/analyst] Source: [servicedeskagents.com](https://servicedeskagents.com/deflection-rates/)
- **Hiring signal collapse.** Employers say 85% want applications to "reveal more about candidates". Greenhouse's CEO says "adding more human interviews can't close that gap." [survey/company] Source: [Greenhouse](https://www.greenhouse.com/newsroom/nine-in-ten-employers-believe-theyve-turned-away-real-candidates-as-ai-floods-job-applications)
- **Cost and metering opacity.** "Your deflection rate is not your invoice." Agent work is now metered on Rovo credits, Notion credits and Linear sandbox time. [opinion/secondary] Sources: [AI Tool Lab](https://www.aitoolbox.hk/articles/best-ai-service-desk-software-2026-servicenow-vs-freshservice-vs-jira-service-management-vs-moveworks/); [Traversaal](https://blog.traversaal.ai/jira-vs-linear-vs-notion-ai-which-fits-agents-that-file-and-close-tickets/)
- **Value of AI in procurement.** Cost is where AI delivers the least value for CPOs, and only 23% have redesigned processes or roles. [survey] Source: [Gartner via Infralog](https://www.infralog.in/gartner-survey-finds-low-value-of-ai-in-procurement/)
- **Project failure risk.** Gartner warns over 40% of agentic AI projects could be cancelled by end-2027. [secondary on Gartner] Source: [FutureWarns](https://futurewarns.com/ai-in-human-resources-2026/)
- **Craft and sameness.** Default AI UI is "the most average UI", and vibe-coded prototypes are being treated as ship dates. [opinion] Sources: [skillsui.app](https://skillsui.app/blog/the-vibe-coders-guide-to-ui-design); [Medium/Design Bootcamp](https://medium.com/design-bootcamp/ai-isnt-replacing-designers-but-vibe-coding-is-already-failing-them-265950813edb)
- **Persistent memory.** Users build vault-based memory because agents "re-explain" context every session, and the setup needs the terminal. [anecdote/README] Source: [GitHub – obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain)

### Inferences
- **The value has moved downstream of generation.** Product opportunities are in tools that compare and review many agent outputs, show provenance and confidence, record decisions and their reasons on the object, and make autonomy and approval policies explicit and auditable.
- **Exceptions are where humans re-enter.** This happens in recruiting (extra human interviews), IT (L2+ tickets beyond L1 deflection) and procurement (awards and exceptions). Tooling for the *exception queue* (context packaging, escalation reasons, learning from resolutions) appears underserved relative to tooling for the happy path.

### Gaps
- **Investor theses.** No investor-authored (VC) 2026 theses on these specific gaps were retrieved.
- **Analyst research.** Analyst reports (Gartner and Forrester full text) were paywalled. Findings rely on press releases and syndicated coverage.
- **Coverage bias.** Global coverage is uneven. Most survey data is US-only or US-led (Greenhouse US n=568, Robert Half US). Lenny's postings data is global for tech companies, but its hires data is US-only.
