# International (mainly US) AI-native finance, accounting and back-office platforms for SMBs, as of December 2026

Scope note: research done on 2026-12-24 with web search (15 tool calls). Several sources are third-party review or affiliate blogs, flagged where used. builders.ramp.com could not be fetched (blocked by the session's network allowlist), so Ramp UX details come from search snippets that quote that page. Each fact is marked with its date where it matters. "(old)" means before 2025.

## 1. Player profiles (positioning, target, AI features, multi-entity, pricing, funding, traction)

### Takeaway
The market has split three ways. (a) Spend and banking platforms (Ramp, Brex/Capital One, Mercury) add AI agents on top of payment data and have huge capital. (b) AI-native ledgers and ERPs (Digits, Rillet, Campfire, Light, DualEntry, Puzzle, Numeric for close) are replacing QuickBooks/NetSuite, with several $1B+ valuations in 2026. (c) "AI plus human" bookkeeping services (Pilot, Zeni, Kick, Every, YC firms such as Balance, Bear, Rational) sell an outcome rather than software. No player found covers Oxerion's whole scope (mail triage, legal, corporate secretariat, HR, tax, finance across several companies, from Gmail and Drive). All of them are finance-first, and none is French or EU-compliance-first.

### Cited Findings

**Ramp (spend management, moving to a full finance-operations platform with agents)**
- Dec 16, 2026: raised $3B at a $78B valuation, led by Coatue (Thrive, Founders Fund and TPG co-led). About $8B of equity raised in total. — [PR Newswire](https://www.prnewswire.com/news-releases/ramp-raises-3-billion-at-78-billion-valuation-to-help-businesses-save-more-money-and-get-more-done-302968806.html); [Bloomberg](https://www.bloomberg.com/news/articles/2026-12-16/ramp-hits-78-billion-valuation-in-coatue-led-funding-round)
- Earlier 2026 rounds: $750M at $44B in June 2026 (ICONIQ, GIC, Ontario Teachers'), then $1.85B at $60B in October 2026. — [CNBC](https://www.cnbc.com/2026/06/04/ramp-valuation-funding-ai-spend.html); [TechCrunch](https://techcrunch.com/2026/10/15/ramp-reaches-60b-valuation-as-it-pushes-deeper-into-ai/)
- Expects to end 2026 above $2.5B annualized revenue, more than doubling year over year. — [Quartz](https://qz.com/ramp-raises-3-billion-78-billion-valuation-coatue-121626)
- July 10, 2025: first AI agents, "agents for controllers", built on Ramp Intelligence and OpenAI reasoning models. They enforce expense policy, block unauthorized spending and keep an audit trail per decision. They approve low-risk expenses "with audit trail, rationale, and policy citations" and escalate true outliers to humans. — [PR Newswire](https://www.prnewswire.com/news-releases/ramp-introduces-ai-agents-to-automate-finance-operations-302502154.html); [PYMNTS](https://www.pymnts.com/artificial-intelligence-2/2025/ramp-debuts-ai-agents-designed-for-company-controllers/)
- Ramp claims 99% accuracy. This is measured as the share of agent approval recommendations that human reviewers also approved. — [Accounting Today](https://www.accountingtoday.com/news/ramp-releases-ai-agents-for-expense-approvals-analytics)
- The Policy Agent is generally available to all Ramp Plus customers. It shows which policy rules it relies on and flags rules that look outdated or unclear. — [Ramp blog](https://ramp.com/blog/ramp-policy-agent-ga-launch)
- Ramp's builders blog (as quoted in search snippets) reports more than 65% of approvals fully handled by the policy agent. Deterministic guardrails sit under the LLM (dollar limits, vendor blocklists, category restrictions), and users can grant or restrict autonomy. — [Ramp Builders](https://builders.ramp.com/post/how-to-build-agents-users-can-trust); [ZenML LLMOps summary](https://www.zenml.io/llmops-database/building-trustworthy-ai-agents-for-automated-expense-management)
- Caveat: a third-party LLMOps summary notes that error and override rates are not disclosed. — [ZenML](https://www.zenml.io/llmops-database/building-trustworthy-ai-agents-for-automated-expense-management)
- Ramp also sells a product to manage companies' AI spending. — [CNBC](https://www.cnbc.com/2026/06/04/ramp-valuation-funding-ai-spend.html)

**Brex (corporate cards and spend; acquired)**
- Capital One announced the acquisition of Brex on Jan 22, 2026 for $5.15B and closed it on Apr 7, 2026. Consideration was about $4.5B ($2.6B cash plus $1.9B in shares), plus $1.1B of Brex debt repaid. Pedro Franceschi continues to lead Brex. — [Capital One newsroom](https://www.capitalone.com/about/newsroom/capital-one-completes-acquisition-of-brex/); [Capital One IR](https://investor.capitalone.com/news-releases/news-release-details/capital-one-acquire-brex)
- Capital One's CEO cited Brex's "AI-native technology" as a key asset. — [Capital One IR](https://investor.capitalone.com/news-releases/news-release-details/capital-one-acquire-brex)
- Note: $5.15B is far below Brex's 2022 private valuation (widely reported at $12.3B; not re-verified in this session, so treat as a gap). That contrast with Ramp's $78B is a momentum signal.

**Mercury (banking for startups, now with built-in accounting)**
- May 2026: $200M Series D at $5.2B, led by TCV. About $700M raised in total, more than 300,000 customers, profitable for four years, $650M annualized revenue at the Series C point. Conditional OCC approval for Mercury Bank, N.A. — [CNBC](https://www.cnbc.com/2026/05/20/fintech-mercury-valuation-fundraise-bank-charter.html); [Inc.](https://www.inc.com/moses-jeanfrancois/mercury-just-received-a-five-billion-valuation-its-founder-does-not-plan-to-do-another-raise/91347935)
- Sep 16, 2026: launched Mercury Books, "intelligent accounting" built into banking. It automatically categorizes and reconciles bank, card, invoicing and bill-pay transactions in real time, supports accrual and cash basis, and connects to Stripe, Gusto, PayPal and external banks. Free through end of 2026, then $35/month. Every AI-suggested action needs manual confirmation before it reaches the ledger. — [Business Wire](https://www.businesswire.com/news/home/20260916850195/en/Mercury-Launches-Intelligent-Accounting-with-Mercury-Books); [FF News](https://ffnews.com/news/mercury-launches-intelligent-accounting-with-mercury-books-995d09ef)
- Sacra estimates about $1B annualized revenue in Sep 2026. This is an estimate, not a company figure. — [Sacra](https://sacra.com/c/mercury/)

**Digits (AI-native "Autonomous General Ledger")**
- March 2025: launched the "Autonomous General Ledger", built on dozens of in-house models and agents trained on more than $825B of SMB transactions. Started at $100/month. Xero co-founder Craig Walker joined. — [Accounting Today](https://www.accountingtoday.com/news/digits-announces-autonomous-general-ledger); [Yahoo Finance/PR](https://finance.yahoo.com/news/ai-startup-digits-takes-quickbooks-131100755.html)
- Close to $100M raised (Benchmark, SoftBank, GV). — [Yahoo Finance/PR](https://finance.yahoo.com/news/ai-startup-digits-takes-quickbooks-131100755.html)
- Later pricing reported as Essentials $65, Core $100 and Pro $250 ("coming soon"). Firm pricing is custom. Third-party sources, which conflict. — [Toolchase](https://toolchase.com/tool/digits-ai/); [auditfriendly](https://auditfriendly.co/software/digits)
- Dec 2026: "ledger-harnessed" accounting agents inside its agentic GL, released to all Digits Certified Firm partners. Distribution goes through accounting firms. — [LetsDataScience](https://letsdatascience.com/news/digits-launches-ledger-harnessed-accounting-agents-inside-it-936a84b5)

**Rillet (AI-native ERP/GL for venture-backed mid-market)**
- $100M Series C at a $1B valuation, led by ICONIQ. Its third raise in a year, more than $200M in total. Earlier: a $70M round led by a16z and ICONIQ, and a reported $500M valuation in Nov 2025. Dates conflict (Fortune exclusive vs. Aug 2026 commentary). — [Fortune via Yahoo](https://finance.yahoo.com/technology/ai/articles/exclusive-accounting-ai-startup-rillet-213003078.html); [TFN](https://techfundingnews.com/rillet-becomes-unicorn-100m-series-c-iconiq/); [CPA Trendlines](https://cpatrendlines.com/2026/08/24/rillets-raise-100-million-bets-on-fewer-accountants/)
- Pitch: "give CFOs back their weekends" (faster close). — [Fortune via Yahoo](https://finance.yahoo.com/technology/ai/articles/exclusive-accounting-ai-startup-rillet-213003078.html)

**Campfire (AI-native ERP, multi-entity focus)**
- Oct 2025: $65M Series B at a reported $375M valuation (Accel, Ribbit). Offers reported at a $1B valuation, not confirmed. — [Silicon Bay Partners blog](https://ourblog.siliconbaypartners.com/ai-accounting-startups-are-fetching-1-billion-valuations/)
- Consolidates "unlimited entities" across 180+ currencies in one real-time view. Its own guide targets companies with $15M to $100M revenue and 2 or more legal entities. — [Campfire guide](https://campfire.ai/resources/multi-entity-consolidation-guide); [ERP Research](https://www.erpresearch.com/en-us/campfire-erp)
- Ember is a natural-language assistant over the ledger. Ember Agents run accruals and matching in the background, and their actions are logged, sourced to ledger data and reviewable before posting (third-party review). No public pricing. — [ailedger.uk](https://ailedger.uk/tools/campfire); [makerstack](https://makerstack.co/reviews/campfire-review/)

**Basis (AI agents for accounting firms, not end clients)**
- Feb 2026: $100M at a $1.15B valuation, led by Accel with GV and Lloyd Blankfein. $138M raised to date. — [Yahoo Finance](https://finance.yahoo.com/news/ai-accounting-startup-basis-raises-184711527.html); [TFN](https://techfundingnews.com/basis-ai-accounting-100m-1-15b-unicorn/)
- Agents deliver finished work (audit workpapers, complete tax returns) for an accountant to review. Named firms include Wiss, UHY and Pinion. No public pricing. A "30% time savings" claim is unverified. — [ailedger.uk](https://ailedger.uk/tools/basis); [agent-finder](https://agent-finder.co/reviews/basis)

**Numeric (close management and reconciliation for accounting teams)**
- Nov 2025: $51M Series B led by IVP, about $89M raised in total. Earlier $28M round in Oct 2024. Plans to expand into a shared data platform for finance teams through 2026 and 2027. — [SiliconANGLE](https://siliconangle.com/2025/11/20/numeric-raises-51-million-expand-ai-accounting-platform/); [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2025/11/20/ai-accounting-platform-numeric-raises-51m-series-b/173638/)

**Light (AI-native GL)**: $30M Series A in Sep 2025 (secondary funding-analysis source only). — [newmarketpitch](https://newmarketpitch.com/blogs/news/ai-accounting-funding-analysis)

**DualEntry (AI-native ERP)**: $90M Series A in Oct 2025. — [newmarketpitch](https://newmarketpitch.com/blogs/news/ai-accounting-funding-analysis)

**Puzzle (AI accounting for startups)**: funding unclear, sources say about $50M to $66.5M, including a $30M round (S32, XYZ). Puzzle documents mapping each Mercury account to its entity through the API. — [newmarketpitch](https://newmarketpitch.com/blogs/news/ai-accounting-top-startups); [Puzzle blog](https://puzzle.io/blog/mercury-bank-accounting-integration-guide)

**Truewind (AI bookkeeping for CPA firms)**: Jan 2025 $13M Series A (Rho Capital, Thomson Reuters Ventures), about $17M in total. Revenue up 4x year over year, customers include EisnerAmper and Frank Rimerman. — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2025/01/08/truewind-accounting-ai-platform-raises-13-million-in-series-a-funding/154157/)

**Kick (AI-first bookkeeping)**: $9M seed in Oct 2024 (OpenAI Startup Fund, General Catalyst). A Nov 2025 round with Felicis and GV is unconfirmed. Reported at $300 to $500/month for monthly bookkeeping. — [newmarketpitch](https://newmarketpitch.com/blogs/news/ai-accounting-funding-trends); [Kanopy Labs blog](https://kanopylabs.com/blog/ai-native-service-companies-yc-bets-2026)

**Pilot (bookkeeping, tax and CFO service, YC alum)**: AI-only "Essentials" plan at $99/month (up to $100k monthly expenses). Human-led Core from about $299/month billed annually; some sources say quote-only or $499. — [startupcfo.ai](https://www.startupcfo.ai/insights/pilot-alternatives-for-startups-2026); [aiagentsforfirms](https://aiagentsforfirms.com/tools/pilot/)

**Zeni (AI bookkeeping plus finance team for startups)**: AI Accountant Agent launched Nov 2025, Zeni Treasury added Jan 2026, and an AI CFO Agent. Pricing about $549/month Starter and $799/month Growth, plus about $140/month for the QuickBooks Online Plus it requires. Funding about $47.5M to $50.9M (Series B $34M in 2021, old). — [ainativemap](https://ainativemap.com/company/zeni/); [CB Insights](https://www.cbinsights.com/company/zeni); [growthy](https://growthy.com/blog/ai-accounting-software)

**Docyt**: priced per location, from about $299/month on the Impact plan. — [growthy](https://growthy.com/blog/ai-accounting-software)

**Booke.ai**: about $129 per business per month. Firm and white-label plans are quote-only, with alternative per-client rates of $20 to $50. — [rework](https://resources.rework.com/tools/ai-agents/best-ai-agents-for-bookkeeping-2026)

**Vic.ai (enterprise AP automation)**: last round found is a $52M Series C (Dec 2022, old) led by GGV and ICONIQ, $115M in total. No 2025-2026 round found. — [FinTech Futures](https://www.fintechfutures.com/accounting-payroll/accounting-automation-platform-vic-ai-bags-52m-series-c-funding)

**Every (all-in-one back office for SMBs: banking, payroll, benefits, HR compliance, accounting, tax)**: Mar 2026 launch of an "AI CFO", "AI Bookkeeper" and "AI CHRO", with agents "trained and managed by human experts". This is the closest conceptual analogue to Oxerion's multi-agent model, but it is finance and HR only. — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2026/03/19/every-unveils-back-office-agents-for-small-businesses/179927/); [Yahoo Finance/PR](https://finance.yahoo.com/news/every-launches-ai-native-back-140000175.html)

**YC "AI accounting firm" wave (2024-2026)**
- Blaze (S24): "AI CFO" that pays bills, collects invoices and forecasts cash, for trades businesses and Airbnb property managers. — [Launch YC](https://www.ycombinator.com/launches/SFs-blaze-ai-cfo-for-businesses)
- Balance (W26): AI accounting firm with continuous close by agents plus an assistant called "Bea", reviewed by human accountants. — [startuphub.ai](https://www.startuphub.ai/ai-news/claudes-corner/2026/claudes-corner-balance-yc-w2026)
- Others: Bear (S26, agents with CPA sign-off), Rational (S26, accounting firm run "entirely by AI employees" from intake to IRS filing), Afternoon (F24), Cranston (F25). — [YC directory](https://www.ycombinator.com/companies/industry/finance-and-accounting); [Kanopy Labs blog](https://kanopylabs.com/blog/ai-native-service-companies-yc-bets-2026)

### Inferences
- Capital is concentrating in spend platforms (Ramp) and AI-native ledgers (Rillet, Basis, Campfire near $1B). A French entrant cannot win on raw finance-automation depth against these. Its differentiation has to be breadth (mail, legal, corporate secretariat, HR, tax) and the owner-of-several-companies use case.
- The YC trend is "AI-native services" (selling the finished outcome with human sign-off), not software. That suggests Oxerion could add an optional "validated by an expert-comptable" layer later.

### Gaps
- Fyle (Sage acquisition in 2025?), Keeper and Light: no reliable 2025-2026 data found within the time budget.
- Ramp and Brex list pricing was not verified in this session. From prior knowledge, Ramp has a free tier and a per-user Plus tier, which needs checking on ramp.com/pricing.
- Puzzle pricing, Kick's later round and Rillet's exact round dates are unconfirmed.

## 2. How autonomous are they really, and how is AI work shown to the human?

### Takeaway
Real autonomy is narrow and bounded by rules. Ramp, the best-documented case, auto-handles about 65% of expense approvals (company-reported), each with a rationale, policy citations and an audit trail, and escalates the rest. Most others are "AI proposes, human confirms" (Mercury Books requires confirmation on every action). Accounting-firm tools hand finished work to a professional for sign-off. Trust UX is converging on four elements: cited reasoning, deterministic guardrails under the LLM, adjustable autonomy levels, and logged, reviewable actions before posting.

### Cited Findings
- Ramp: approvals come with "audit trail, rationale, and policy citations", outliers are escalated, and the agent shows which rules it relied on and flags outdated or unclear policy. — [PR Newswire](https://www.prnewswire.com/news-releases/ramp-introduces-ai-agents-to-automate-finance-operations-302502154.html); [Ramp blog](https://ramp.com/blog/ramp-policy-agent-ga-launch)
- Ramp: more than 65% of approvals handled autonomously, deterministic limits under the model, and autonomy can be granted or restricted by the user. — [Ramp Builders](https://builders.ramp.com/post/how-to-build-agents-users-can-trust)
- Ramp's "99% accuracy" is agreement with human reviewers, not audited error. Override rates are undisclosed. — [Accounting Today](https://www.accountingtoday.com/news/ramp-releases-ai-agents-for-expense-approvals-analytics); [ZenML](https://www.zenml.io/llmops-database/building-trustworthy-ai-agents-for-automated-expense-management)
- Mercury Books: every AI-suggested action requires manual confirmation. — [FF News](https://ffnews.com/news/mercury-launches-intelligent-accounting-with-mercury-books-995d09ef)
- Campfire Ember Agents: actions are logged, sourced to ledger data and reviewable before posting. — [ailedger.uk](https://ailedger.uk/tools/campfire)
- Basis: finished work goes to the accountant for review. Its audit trail is cited as the key differentiator for firms facing external audit. — [ailedger.uk](https://ailedger.uk/tools/basis)
- Bear and Balance: agents do the work, and a certified accountant signs off or reviews. — [Kanopy Labs blog](https://kanopylabs.com/blog/ai-native-service-companies-yc-bets-2026); [startuphub.ai](https://www.startuphub.ai/ai-news/claudes-corner/2026/claudes-corner-balance-yc-w2026)

### Inferences
- For Oxerion: each agent action card should show (1) what it did, (2) why, with the source document and rule cited, (3) a confidence or risk tier, and (4) one-tap approve or reject. Add per-agent autonomy sliders (for example "auto-file invoices under X EUR", "always ask for legal") and a public "share handled automatically" metric like Ramp's 65%, to prove value.
- Put deterministic rules (thresholds, blocklists, legal deadlines) under the LLM. This is both a trust and a reliability pattern.

### Gaps
- No vendor publishes override or error rates. No independent benchmark of agent accuracy was found.

## 3. Who supports multi-entity / holding structures?

### Takeaway
Multi-entity is a mid-market ERP feature (Campfire most explicitly: unlimited entities, 180+ currencies, consolidation; Rillet and NetSuite-replacement players likely). SMB tools price per entity or location (Docyt per location, Booke per business), which penalizes a business owner with several companies. No SMB-focused AI tool found treats "one owner, several companies, one cockpit" as its core use case. That is Oxerion's opening.

### Cited Findings
- Campfire: unlimited entities, 180+ currencies, real-time consolidation. Targets 2 or more legal entities and $15M to $100M revenue. — [Campfire](https://campfire.ai/resources/multi-entity-consolidation-guide); [ERP Research](https://www.erpresearch.com/en-us/campfire-erp)
- Docyt: each business location needs its own subscription. — [growthy](https://growthy.com/blog/ai-accounting-software)
- Booke: priced per business per month. — [rework](https://resources.rework.com/tools/ai-agents/best-ai-agents-for-bookkeeping-2026)
- Puzzle maps each Mercury bank account to an entity through the API (integration-level multi-entity). — [Puzzle blog](https://puzzle.io/blog/mercury-bank-accounting-integration-guide)
- Mercury's own multi-entity support was not documented in the sources found. — [CNBC](https://www.cnbc.com/2026/05/20/fintech-mercury-valuation-fundraise-bank-charter.html)

### Inferences
- Pricing per owner or group, with entities included up to a cap, would directly undercut the per-entity models.

### Gaps
- Ramp, Brex, Rillet and Digits multi-entity capabilities were not verified within the budget.

## 4. Pricing models

### Takeaway
Four models coexist. (1) Free or low-cost software subsidized by interchange or banking revenue (Ramp, Mercury Books at $35/month after a free period). (2) Flat SaaS tiers (Digits $65-$250, Booke about $129). (3) Service subscriptions with human review (Pilot $99 AI-only up to $299-$499+, Zeni $549-$799, Kick $300-$500). (4) Custom enterprise quotes (Campfire, Rillet, Basis, Numeric). Per-entity or per-location pricing is common at the SMB end. Outcome-based pricing is emerging only implicitly, through the "AI accounting firm" model.

### Cited Findings
- Mercury Books: free until end of 2026, then $35/month. — [Business Wire](https://www.businesswire.com/news/home/20260916850195/en/Mercury-Launches-Intelligent-Accounting-with-Mercury-Books)
- Digits: started at $100/month (Mar 2025), later $65/$100/$250 tiers (third-party). — [Accounting Today](https://www.accountingtoday.com/news/digits-announces-autonomous-general-ledger); [Toolchase](https://toolchase.com/tool/digits-ai/)
- Pilot: $99 AI-only, about $299+ human-led. — [startupcfo.ai](https://www.startupcfo.ai/insights/pilot-alternatives-for-startups-2026)
- Zeni: about $549 and $799/month plus a required QBO subscription. — [growthy](https://growthy.com/blog/ai-accounting-software)
- Campfire and Basis: custom quotes only. — [aistatements](https://aistatements.com/blog/campfire-pricing); [aiwithkay](https://aiwithkay.com/tools/basis)
- The tiered "AI-only cheaper, human-reviewed dearer" structure (Pilot) shows the market prices human review as a premium. — [aiagentsforfirms](https://aiagentsforfirms.com/tools/pilot/)

### Inferences
- A suggested model for Oxerion: per-group subscription (entities included up to a cap), with an "AI autonomous" tier and a "plus partner expert-comptable validation" tier. Zeni charging on top of QuickBooks shows the hidden-stack cost that customers dislike. Oxerion should be all-in-one.

### Gaps
- Ramp, Brex, Rillet and Light list prices were not verified.

## 5. Funding momentum and failures (Bench)

### Takeaway
2026 is a boom year. Ramp went from $44B to $78B in six months. Basis and Rillet became unicorns, Mercury reached $5.2B and is profitable, and Capital One bought Brex at a markdown. Bench's December 2024 collapse is the cautionary tale: a services-heavy model with weak margins, dependence on VC, cash-basis-only product limits, and customer data locked in.

### Cited Findings
- Bench shut down abruptly on Dec 27, 2024, without notice to staff. Estimates of affected customers range from 12,000 to more than 35,000. — [Wikipedia](https://en.wikipedia.org/wiki/Bench_Accounting); [Accounting Prose](https://blog.accountingprose.com/bench-accounting-shuts-down); [ScaleSuite](https://www.scalesuite.com.au/resources/bench-accounting-collapsed-with-12-000-clients-5-lessons-for-australian-businesses)
- Employer.com acquired Bench out of insolvency days later. Bench filed for bankruptcy in Canada on Jan 7, 2025 with debts reported above $65M, then resumed operations as an Employer.com subsidiary. — [Wikipedia](https://en.wikipedia.org/wiki/Bench_Accounting)
- The cited causes are contested, and mostly come from competitors' blogs: margins never supported growth spend, the VC runway ended in 2023-2024, competition from QuickBooks plus fractional bookkeepers, a CEO change in 2021, cash-basis-only books, and a proprietary platform with no easy export. — [ideaproof](https://ideaproof.io/failure/bench-accounting); [The Numbers Agency](https://www.thenumbersagency.com/blog/the-fall-of-bench-accounting-what-small-businesses-can-learn-from-the-shutdown); [NewsBlaze](https://newsblaze.com/business/what-benchs-collapse-taught-the-bookkeeping-industry_216402/)
- A counter-view: the real lesson is "who owns the general ledger", not outsourcing itself. — [NewsBlaze](https://newsblaze.com/business/what-benchs-collapse-taught-the-bookkeeping-industry_216402/)
- Funding momentum: Ramp at $78B; Basis at $1.15B; Rillet at $1B; Numeric $51M; DualEntry $90M; Light $30M; Campfire $65M. — sources above
- Brex sold for $5.15B to Capital One in 2026. — [Capital One](https://www.capitalone.com/about/newsroom/capital-one-completes-acquisition-of-brex/)

### Inferences
- Lessons for Oxerion: (1) client data must stay in the client's own Google Drive and Gmail, with exports always available. Oxerion's architecture already favors this, and it is a strong anti-Bench selling point. (2) Avoid unit economics that depend on human labor. (3) Support accrual-ready, structured data. (4) Communicate durability and reversibility.

### Gaps
- No primary Employer.com statement was found. Exact causes of the Bench failure remain unofficial.

## 6. Lessons for a European (French) entrant

### Takeaway
US players are finance-first, US-GAAP/IRS-first, and mostly sell to venture-backed startups or accounting firms. A French entrant should not fight on ledger depth. It should win on (a) breadth: mail triage plus legal, corporate secretariat, tax, HR and finance in one cockpit, (b) the multi-company owner (holding) use case that SMB tools price badly, (c) French compliance (FEC, e-invoicing, liasse fiscale, AG approvals), and (d) data-ownership trust (anti-Bench). It should copy Ramp's trust UX and Mercury's "AI inside the place the data already lives" approach.

### Cited Findings
- Distribution through accounting firms is a dominant path (Digits Certified Firms, Basis, Truewind, Cranston). — [LetsDataScience](https://letsdatascience.com/news/digits-launches-ledger-harnessed-accounting-agents-inside-it-936a84b5); [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2025/01/08/truewind-accounting-ai-platform-raises-13-million-in-series-a-funding/154157/)
- Embedding AI accounting inside banking (Mercury Books) drives adoption at 300k-customer scale. — [Business Wire](https://www.businesswire.com/news/home/20260916850195/en/Mercury-Launches-Intelligent-Accounting-with-Mercury-Books)
- Multi-domain "AI CFO + AI Bookkeeper + AI CHRO" positioning exists in the US (Every, Mar 2026), proof the multi-agent back-office narrative resonates. — [CPA Practice Advisor](https://www.cpapracticeadvisor.com/2026/03/19/every-unveils-back-office-agents-for-small-businesses/179927/)

### Inferences
- UX to borrow:
  - from Ramp: decision cards with a rationale and the rule cited, configurable autonomy, and an "x% handled automatically" metric;
  - from Campfire: one consolidated view across all entities, and a natural-language "ask the ledger" assistant;
  - from Mercury: zero-setup, real-time categorization at the data source;
  - from Digits: a "ledger that writes itself" narrative.
- Threats: Ramp or Mercury expanding into Europe, and Every-style multi-agent back offices. In France, the competitive set to cover separately is Pennylane, Qonto, Indy and Tiime (out of scope here).

### Gaps
- No evidence was found of these US players launching French accounting products in 2026. This needs a separate EU-focused search.
