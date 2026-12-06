# Frontier Team Practices: How AI-Native Teams Work With Agents Day to Day (2025 to Dec 2026)

Research date: 2026-12-06. Scope note: about 16 tool calls. Primary sources were fetched for Anthropic's internal study, Pragmatic Engineer on Ramp Inspect, and the arXiv "2x mandate" paper. Most other items are from search snippets and secondary write-ups and are marked as such. Evidence types are labelled: [MEASURED] = telemetry/panel/RCT data; [SURVEY] = self-report; [CLAIM] = company or founder anecdote.

## 1. How frontier teams describe their workflow with coding and knowledge agents

### Takeaway
At the leading companies the shift is from "AI autocomplete" to delegating whole tasks to agents that run unattended and open pull requests (PRs: proposed code changes for review). Anthropic, Ramp and Stripe report large shares of code or PRs coming from agents. The best measured evidence shows smaller per-person gains than the headline claims: Anthropic's +50% is self-reported, and an independent panel study found about +12% throughput per developer.

### Cited Findings
**Anthropic (internal study, published Dec 2, 2025; survey from Aug 2025)**
- [SURVEY] 132 engineers and researchers were surveyed, with 53 interviews and analysis of about 200,000 internal Claude Code transcripts. Claude use rose from 28% to 59% of daily work in 12 months, and self-reported productivity rose from +20% to +50%. 14% reported gains above 100%. — [Anthropic, "How AI is transforming work at Anthropic"](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
- [SURVEY] 27% of Claude-assisted work "would not have been done otherwise", for example papercut fixes and nice-to-have tools. More than half said they can "fully delegate" only 0-20% of their work. Engineers delegate tasks that are easy to verify or tedious: "The more excited I am to do the task, the more likely I am to not use Claude." — [Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
- [MEASURED, internal telemetry] Between Feb and Aug 2025, consecutive tool calls per transcript rose from 9.8 to 21.2 (+116%) and human turns fell from 6.2 to 4.1 (-33%). This means agents ran longer with less steering. Feature implementation rose from 14.3% to 36.9% of usage, and design/planning from 1.0% to 9.9%. — [Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
- [SURVEY quotes] Engineers describe themselves as "manager[s] of AI agents". One said their work shifted "70%+ to being a code reviewer/reviser rather than a net-new code writer". Another anticipates "taking accountability for the work of 1, 5, or 100 Claudes." — [Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
- [CLAIM] A later Anthropic post on employment reportedly says code commits per engineer are at 5x the velocity of six months earlier. This comes from a search snippet and was not verified on the page. — [Anthropic, "Employment at Anthropic"](https://www.anthropic.com/news/employment-at-anthropic)
- [CLAIM] Anthropic's July 2025 case study "How Anthropic teams use Claude Code" describes teams using Claude.md files for onboarding, Legal building a "phone tree" prototype, and a designer feeding Figma files into autonomous write-test-iterate loops. It concludes that the best results come from treating Claude as a "thought partner" rather than a code generator. — [Anthropic/Claude blog](https://claude.com/blog/how-anthropic-teams-use-claude-code); [PDF](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf)
- [CLAIM, secondhand] Boris Cherny, creator of Claude Code, reportedly runs about 5 local Claude Code sessions in numbered terminal tabs, each with its own git checkout, plus 5-10 more on claude.ai/code. He starts some from his phone, starts about 80% of sessions in plan mode, and uses system notifications to see which session needs input. A summary of a YC podcast says he uninstalled his IDE and that Anthropic is "70-90% AI-written depending on team". There is no primary transcript, and the reported concurrency varies from 3 to 15. — [paddo.dev](https://paddo.dev/blog/how-boris-uses-claude-code/); [Push to Prod](https://getpushtoprod.substack.com/p/how-the-creator-of-claude-code-actually); [vibecoder blog](https://blog.vibecoder.me/multi-claude-parallel-agents-anthropic-workflow)

**Ramp (Inspect, an in-house background agent)**
- [CLAIM, company-reported metric] Inspect opened internally in Nov 2025. It authored about 60% of merged PRs in Jan 2026 and 75% by May 2026, and about 90% of PRs in the Inspect repo itself, where more than 80% of Inspect's own code was written in Inspect sessions. Engineers are free to use any tool. — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)
- Earlier figures: about 30% of merged PRs (InfoQ, Jan 2026) and over half (Modal case study, Feb 2026). Check the date before citing a figure. — [InfoQ](https://infoq.com/news/2026/01/ramp-coding-agent-platform/)
- Inspect runs in Modal cloud sandboxes, with a fully provisioned environment in under 5 seconds and "unlimited session concurrency". It is used for small and medium tasks, often one-shot. Larger work starts in Inspect and continues locally. It is also used for debugging against a read-only production replica. — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)

**Stripe (Minions)**
- [CLAIM] "Minions" are Stripe's "homegrown unattended agentic coding flow", built on a fork of Block's open-source agent goose. They produce over 1,000 merged PRs per week (1,300+ in another report), all reviewed by humans. Runs often start in Slack. — [Stripe Dev blog Part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents); [Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2); [InfoQ, Mar 2026](https://www.infoq.com/news/2026/03/stripe-autonomous-coding-agents); [Analytics India Mag](https://analyticsindiamag.com/ai-news/stripes-autonomous-coding-agents-generate-over-1300-prs-a-week)
- A commentary piece argues that Ramp's PR share and Stripe's weekly PR counts measure output, not productivity. — [SoftwareSeni](https://www.softwareseni.com/how-ramp-dropbox-and-stripe-measure-the-impact-of-ai-coding-agents/)

**Shopify**
- [CLAIM/policy] Tobi Lütke's memo (sent to staff in March 2025, posted publicly in April 2025): "Reflexive AI usage is now a baseline expectation at Shopify." Teams must show why AI can't do the job before asking for more headcount, and AI use was added to performance and peer reviews. Lütke cited "100x" output on some tasks, which is anecdotal. — [Shopify careers page (memo text)](https://www.shopify.com/careers/candidate-guide/ai-usage); [TechCrunch](https://techcrunch.com/2025/04/07/shopify-ceo-tells-teams-to-consider-using-ai-before-growing-headcount)
- Forrester's critique: AI use should be "judicious rather than reflexive", and not all employees have the skills to use it appropriately. — [Forrester](https://www.forrester.com/blogs/what-you-can-learn-from-shopifys-ceos-memo-on-workforce-ai/)

**Tiny teams (Every)**
- [CLAIM] Every runs five products (Cora, Monologue, Sparkle, Spiral, Every.to) "with primarily single-person engineering teams". "Compound engineering" (Kieran Klaassen) is a plan → work → review → compound loop. About 80% of the effort goes into planning and review. In the "compound" step, lessons go back into prompts, skills and docs so that each task makes the next one easier. Klaassen's claim that one engineer can outperform AI-assisted teams is unmeasured. — [Every, Compound Engineering guide](https://every.to/guides/compound-engineering); [Every, "How Every codes with agents"](https://every.to/chain-of-thought/compound-engineering-how-every-codes-with-agents); [Will Larson's analysis](https://lethain.com/everyinc-compound-engineering/)

**Independent measured evidence (counterweight)**
- [MEASURED, panel study] He, Agarwal, Denisov-Blanch, Azaletskiy, Koyejo, Vasilescu (CMU/Stanford), "AI Writes Faster Than Humans Can Review: A Longitudinal Study of an Enterprise 2x Mandate" (arXiv 2607.01904; v1 Jul 2, 2026, v4 Dec 1, 2026). The data covers 802 developers and 196,212 PRs from Jan 2024 to Apr 2026 at an AI-forward company that set a goal in June 2025 to double merged PRs per engineer. The company hit the target in month 10, "not in the way the mandate implied". Per-developer PR throughput rose only about 12% when each developer started using AI, and extra working days explain at most one-fifth of that increase. — [arXiv](https://arxiv.org/abs/2607.01904)
- [MEASURED, RCT] METR's early-2025 randomized trial found experienced open-source developers were 19% slower with AI tools while believing they were 20% faster. — [METR paper, arXiv 2507.09089](https://arxiv.org/pdf/2507.09089)
- [MEASURED, inconclusive] METR's Feb 2026 follow-up (57 developers, from Aug 2025) gave point estimates of about +18% speedup for returning developers and +4% for new ones, with confidence intervals that cross zero. METR called the data unreliable because many developers refused to work without AI, which likely biases the result toward understating the speedup. — [devs-group summary](https://devs-group.ch/en/blog/ai-productivity-studies-2026/); [Andrew Wegner](https://andrewwegner.com/metr-ai-productivity-study-update.html)

### Inferences
- The leading companies (Ramp, Stripe, Anthropic) converge on the same architecture: cloud sandboxes, unattended runs, Slack or web triggers, output as a PR, and a human reviewing the result. The share of agent-authored PRs is now the headline metric companies report, yet researchers show it can rise while real per-person productivity rises only modestly.
- Self-reported gains (+50%, "100x") are consistently much larger than measured ones (+12% per-dev throughput; METR results inconclusive or negative). Some of the volume increase comes from work that wouldn't otherwise have been done (27% at Anthropic), which is real value but not "doing the same job faster".

### Gaps
- No primary, dated material was found for OpenAI, Cursor, Linear, Vercel or Coinbase internal workflows in this pass. Coinbase's often-quoted "% of code written by AI" figures and Cursor's internal dogfooding numbers were not verified.
- The Boris Cherny figures and the "70-90% AI-written" claim lack a primary transcript.
- The Anthropic "5x commits per engineer" figure was not verified on the page.

## 2. Hacks: parallel agents, worktrees, background agents, Slack triggers, context files, spec-first, agents reviewing agents

### Takeaway
Power users run many agents at once. Each agent gets its own copy of the code (git worktrees or separate checkouts) or its own cloud sandbox. Users rely on notifications to see which agent needs attention, start agents from Slack or a phone, plan before building, and keep shared instruction files (CLAUDE.md / AGENTS.md). Each hack points to something products don't yet do well: environment isolation, an "inbox" for agent sessions, remote compute, and shared team memory.

### Cited Findings
- **Worktrees per agent:** A git worktree is a second working folder that shares the same repository history. Each agent gets its own folder and index. Running git commands at the same time across worktrees can corrupt shared metadata, so git operations should be serialized. — [Augment Code guide](https://www.augmentcode.com/guides/git-worktrees-parallel-ai-agent-execution)
- **Resource ceilings:** Two agents each running `npm run dev` plus Playwright tests collide on ports, test databases and RAM. At 4-5 agents RAM becomes the limit (node_modules ×5, build caches), and at 6-10 agents CPU during builds and tests becomes the limit. — [Augment Code multi-agent workspace guide](https://www.augmentcode.com/guides/how-to-run-a-multi-agent-coding-workspace); [DEV: two agents on one Mac](https://dev.to/jeff_feldman_7ab3898/running-two-ai-coding-agents-on-one-mac-in-2026-my-8-tool-setup-so-they-dont-step-on-each-other-ni7)
- **Productized orchestrators:** Conductor gives each agent task its own workspace, branch, terminal and diff, and works with Claude Code, Codex, Cursor and OpenCode. Other examples are diri and Poolside Desktop. A whole "awesome-agent-orchestrators" list now exists. — [Augment](https://www.augmentcode.com/guides/how-to-run-a-multi-agent-coding-workspace); [awesome-agent-orchestrators](https://github.com/andyrewlee/awesome-agent-orchestrators); [subagentic.ai on Poolside](https://subagentic.ai/howtos/poolside-desktop-parallel-multi-agent-coding-worktrees/)
- **Notification-driven multitasking and local/cloud handoff (Cherny, secondhand):** He uses numbered tabs and OS notifications, runs web sessions alongside local ones, moves sessions between web and local with `--teleport`, and kicks off sessions from his phone. — [paddo.dev](https://paddo.dev/blog/how-boris-uses-claude-code/)
- **Plan-first / spec-first:** About 80% of Cherny's sessions start in plan mode (secondhand). In Every's compound engineering, about 80% of effort is plan + review. Anthropic telemetry shows design/planning rose from 1% to 9.9% of Claude Code use. — [paddo.dev](https://paddo.dev/blog/how-boris-uses-claude-code/); [Every](https://every.to/guides/compound-engineering); [Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
- **Slack-triggered agents:** At Ramp, "@inspect fix this" in a Slack thread reads the thread and opens a PR. Stripe Minions typically start in Slack. — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect); [rywalker.com on Minions](https://rywalker.com/research/stripe-minions) (the author runs a competing orchestration company, as he discloses)
- **Cloud VMs instead of laptops:** Ramp moved from a local-dev Chrome extension (v1, not adopted because it needed a local setup) to remote Modal sandboxes with unlimited concurrency. — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)
- **Context files:** Over 60,000 public GitHub repos include an agent context file (AGENTS.md project count, cited in an academic paper; an earlier figure was 20,000+). Among repos with context files, CLAUDE.md appeared in 45.9% and AGENTS.md in 40.6%. OpenAI's own repo reportedly has nearly 90 nested AGENTS.md files. — [arXiv 2602.14690](https://arxiv.org/html/2602.14690v2); [Socket](https://socket.dev/blog/agents-md-gains-traction-as-an-open-format-for-ai-coding-agents); [Harness](https://www.harness.io/blog/the-agent-native-repo-why-agents-md-is-the-new-standard)
- Anthropic's Data Infrastructure team onboards new data scientists by having Claude Code read Claude.md files and find the relevant code. — [Claude blog](https://claude.com/blog/how-anthropic-teams-use-claude-code)
- **Dissent on context files:** Some argue most agent guidance belongs in lint rules, CONTRIBUTING.md or human docs. An academic evaluation, "Are Repository-Level Context Files Helpful for Coding Agents?", exists, but its findings were not retrieved. — [arXiv 2602.11988](https://arxiv.org/html/2602.11988v3)
- **Agents reviewing agents:** Ramp built ReviewBuddy, a per-team customizable review agent, on top of Inspect. In the CMU/Stanford panel, automated AI review coverage rose from about 19% to 84% of PRs. — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect); [arXiv 2607.01904 via Semgrep summary](https://semgrep.dev/blog/2026/end-is-nigh-for-code-review/)

### Inferences
- Missing products these hacks reveal: (1) isolated, fast, disposable dev environments per agent (worktrees and Mac setups break on ports, databases and RAM); (2) a unified "agent inbox" showing which sessions are blocked, done or need review (tabs and notifications fill this gap today); (3) launching agents from wherever work is discussed (Slack, phone); (4) a durable team memory that compounds (CLAUDE.md, AGENTS.md, Every's "compound" step).
- Several large companies (Ramp, Stripe) built their own agent platforms instead of buying, which suggests off-the-shelf tools did not fit their internal environment, CI (automated test pipeline) and review needs as of 2025-26.

### Gaps
- No verified primary evidence was found for "multiple laptops / Mac minis" setups. The hardware claims are anecdotal and weren't surfaced in sources.
- Steve Yegge, Geoffrey Huntley ("Ralph" loops), Peter Steinberger, Simon Willison and Karpathy posts were not fetched in this pass.

## 3. The review bottleneck

### Takeaway
The strongest 2026 evidence (the CMU/Stanford panel and the LeadDev survey) shows PR volume growing much faster than reviewer capacity. Human review is getting thinner (more silent approvals, less written feedback) and AI review bots are filling the gap. AI-authored PRs wait longer and take longer to merge.

### Cited Findings
- [MEASURED] CMU/Stanford panel: PR volume grew 3.1× while the reviewer pool grew 1.5×, so load per reviewer doubled. The share of PRs with at least one human review fell from 89% to 68%, while automated AI review rose from about 19% to 84% and overtook human review coverage within months. PRs with any written human feedback fell from 39% to 21%. Silent approvals per reviewer roughly doubled, while commented reviews stayed flat (about 3/month for the median reviewer). AI-authored PRs took about 20% longer from first human review to merge, controlling for size and author. The study is correlational. — [arXiv 2607.01904](https://arxiv.org/abs/2607.01904); details via [Semgrep](https://semgrep.dev/blog/2026/end-is-nigh-for-code-review/) and [matthewswong.com](https://www.matthewswong.com/en/blog/ai-code-review-bottleneck-cmu-stanford-silent-approvals/)
- [SURVEY] LeadDev AI Code Review Report 2026 (377 engineers and leaders, Nov 2026): review capacity is the biggest drag on delivery for 45% of respondents, and only 26% fully understand the AI code they review. — [LeadDev PDF](https://leaddev.com/wp-content/uploads/2026/11/FINALL-AI-Code-Review-Report-2026.pdf)
- [MEASURED, vendor] LinearB analysis of 8.1M PRs: AI-agent PRs wait 17.6 hours for review vs 3.4 hours for unassisted PRs. — reported in [daily.dev](https://daily.dev/posts/ai-code-review-bottleneck-2026-why-prs-are-stuck-in-review-o7qcycgq0) / [DEV](https://dev.to/code-board/the-review-bottleneck-why-more-ai-code-means-slower-teams-in-2026-1e5n) (secondary)
- [MEASURED, vendor, widely recycled] "21% more tasks, 98% more PRs merged, review time +91%" and "PR size +154% on high-adoption teams" are attributed to Faros AI. These figures recur across blogs and likely trace to one source. — [DEV](https://dev.to/code-board/the-review-bottleneck-why-more-ai-code-means-slower-teams-in-2026-1e5n); [alexcloudstar](https://alexcloudstar.com/blog/ai-code-review-bottleneck-2026/)
- Unverified: a "441% longer review" figure attributed to Google DORA could not be traced to the report itself. — [coommit.com](https://coommit.com/blog/ai-code-review-bottleneck-2026)
- [SURVEY, academic] "3100 Opinions on Code Review in an AI World" (arXiv 2607.07980) is a large practitioner opinion study on review norms. Its findings were not retrieved. — [arXiv](https://arxiv.org/pdf/2607.07980)
- Changing norms: Semgrep argues for an "end of reviewing every change", with review routed by risk. Proposed fixes across sources include capping PR size, AI first-pass review, and risk-based routing. Rootly asks when AI should be allowed to approve PRs. — [Semgrep](https://semgrep.dev/blog/2026/end-is-nigh-for-code-review/); [Rootly](https://rootly.com/blog/when-should-ai-be-allowed-to-approve-a-pull-request)
- At Stripe, all Minion PRs are still human-reviewed, about 1,000-1,300 per week. — [InfoQ](https://www.infoq.com/news/2026/03/stripe-autonomous-coding-agents)
- Anthropic engineers report shifting "70%+" to reviewing and revising. One flagged "the oversight and supervision problem" as a bigger worry than skill loss. — [Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)

### Inferences
- In practice, reviews have become thinner (silent approvals) rather than cutting volume. This is the mechanism by which "AI slop" and poorly understood code can build up: only 26% of reviewers fully understand the AI code they review.
- The review norm is moving from "every line reviewed by a human" toward "AI reviews everything, humans review by risk". Few teams have formalized this. Stripe is a counterexample that keeps 100% human review.

### Gaps
- No hard measured data on defect or incident rates from AI-authored code at the named companies.
- Comparative effectiveness of CodeRabbit, Graphite, Greptile and Claude/Codex review was not found in neutral sources.

## 4. The "single-player" problem: sharing context and handing off agent work

### Takeaway
Most agent work still happens in one person's private session. The clearest team-level answers are Ramp's rule that all Inspect sessions are public, shared repo instruction files (CLAUDE.md / AGENTS.md, nested per directory), and turning the PR itself into the handoff point. Anthropic's own data shows a side effect: people talk to colleagues less.

### Cited Findings
- Ramp: "All Inspect sessions are public and open to collaboration, with no opt-outs." More than 150 engineers have contributed to the Inspect project. Details of session sharing are paywalled. — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)
- Anthropic: one engineer sends 80-90% of their questions to Claude. "I work way more with Claude than with any of my colleagues." A senior engineer: "more junior people don't come to me with questions as often." Respondents cited reduced collaboration and mentorship as concerns. — [Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
- Shared context as convention: nested AGENTS.md files follow a "closest file wins" pattern (root file for universal rules, package-level files for local rules). Researchers recommend AGENTS.md as a cross-tool baseline when teams use several agents. — [Harness](https://www.harness.io/blog/the-agent-native-repo-why-agents-md-is-the-new-standard); [arXiv 2602.14690](https://arxiv.org/html/2602.14690v2)
- Every's "compound" step turns individual lessons into shared, reusable prompts, skills and docs. — [Every](https://every.to/guides/compound-engineering)
- Local-to-cloud handoff (`--teleport`) and Ramp's "start in Inspect, continue locally" pattern show sessions moving between surfaces, though mostly for the same person. — [paddo.dev](https://paddo.dev/blog/how-boris-uses-claude-code/); [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)

### Inferences
- Today's team-level conventions are (a) the repo instruction file as shared memory, (b) the PR or Slack thread as the shared surface where agent work becomes visible, and (c) a few in-house platforms that make sessions public by default. No standard yet exists for handing a live agent session, with its reasoning and state, to a teammate. This looks like a clear product gap.
- Moving questions from colleagues to agents risks knowledge silos and weaker mentorship pipelines. This is a cost of the single-player model that productivity metrics miss.

### Gaps
- No primary sources found on Linear, Vercel, Cursor or OpenAI conventions for sharing or handing off agent sessions.
- No measured data on how often agent sessions are shared or reused across a team.

## 5. Non-engineering knowledge work (designers, PMs, legal, ops, finance, sales)

### Takeaway
There are credible examples of designers prototyping and shipping in code and of legal and other teams building their own internal tools. Most evidence is anecdotal, from conference recaps and company case studies, and early non-engineer tools failed when they needed a local dev setup.

### Cited Findings
- Anthropic Legal built a prototype "phone tree" tool to route staff to the right lawyer. A product designer feeds Figma files into Claude Code and runs autonomous write-test-iterate loops. In one case Claude built Vim keybindings with minimal human review. — [Claude blog](https://claude.com/blog/how-anthropic-teams-use-claude-code)
- Anthropic engineers report becoming "more full-stack": "I can very capably work on front-end, or transactional databases, or API code." — [Anthropic](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic)
- Ramp Inspect v1 was a Chrome extension for designers to make small website edits by description. It was not widely adopted because it required a local dev setup, and v2 moved to cloud sandboxes. — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/why-ramp-built-inspect)
- [CLAIM, conference recap] The WhatsApp Web design system team is reportedly one designer and one engineer, shipping production code with Claude and VS Code without a Figma-to-engineer handoff. Designers at Miro, Atlassian, Figma and GitHub reportedly ship production code with Cursor and Claude Code. — [Into Design Systems](https://intodesignsystems.substack.com/p/design-teams-shipping-with-ai)
- Hiring signal: a Félix staff product designer job posting requires fluency with Cursor, Claude Code, Claude Design and Codex. — [General Catalyst job board](https://jobs.generalcatalyst.com/companies/felix-2-5bbe8bb6-3263-4a82-af9b-85191483f0b9/jobs/95339837-staff-product-designer-conversational-ai-platform)
- Every is extending compound engineering to product work (Trevin Chow, product leader). — [Every](https://every.to/guides/compound-engineering)
- Shopify's memo applies the AI expectation to all employees, not just engineers, including performance reviews. — [Shopify](https://www.shopify.com/careers/candidate-guide/ai-usage)

### Inferences
- What lets non-engineers contribute is removing setup work: cloud sandboxes, Slack triggers and design-system-aware tools. Ramp's v1 failure is a useful cautionary data point.
- Non-engineer contributions still flow into the same engineer review queue, which adds to the review bottleneck described in section 3.

### Gaps
- No primary, measured data was found on sales, finance, ops or legal agent use at the named companies beyond Anthropic's Legal prototype.
- No verified primary evidence on PMs shipping code at Linear, Shopify or Vercel. A secondary claim that Anthropic designers and PMs check in production code ([Seed & Society](https://seedandsociety.com/blog/non-coders-shipping-code-ai)) is unverified.
- Hacker News practitioner skepticism threads were not retrieved. The skeptical voices in this file come from METR, Forrester, the CMU/Stanford authors, SoftwareSeni and Anthropic's own interviewees.
