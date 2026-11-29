# AI-Native Enterprise Delivery

How a large regulated enterprise can organise people, AI agents and oversight to deliver change faster and more safely.

Supporting material: [system design](technical-solution.md), [programme plan](programme-plan.md), and an [illustrated version](ai-native-enterprise.html) of this document.

## Summary

**Situation.** Large enterprises deliver change through agile teams, specialist hand-offs, stage gates and approval boards. Risk, legal and brand functions review documents that product managers prepare for them.

**Complication.** AI agents can now produce working software in days, but oversight has not changed. Reviews still happen at the same boards, on the same calendars, and product managers still spend much of their time translating technical work for stakeholders. Adding AI to this process increases the volume of change waiting for review and introduces new risks, including correlated AI errors and prompt injection.

**Question.** How should the enterprise organise people, agents and oversight to raise the velocity of the whole delivery team while reducing risk?

**Answer.** Redesign oversight, not only engineering. Small accountable teams work with agents. Control functions publish rules that run automatically on every change. Each change's risk determines how many people review it. People approve what a change must do, and machines verify that it does it. Stakeholders query the work directly instead of waiting for briefings. Delivery moves from a sequence of hand-offs to two continuous tracks, paced by risk rather than by the calendar. The target is three times the current velocity for the whole delivery team, with larger gains on low-risk work.

## The cost of the current model

The current model costs a large enterprise in three ways: value delivered late, skilled people occupied with non-delivery work, and change failures that approval boards do not prevent. Adding AI tools without changing the process increases all three.

| Cost | Evidence |
|---|---|
| Delay | Organisations in the top quartile for software capability grew revenue four to five times faster than those in the bottom quartile ([McKinsey](https://www.mckinsey.com/capabilities/operations/our-insights/developer-velocity-how-software-excellence-fuels-business-performance)). The relationship is a correlation, not proof of cause. |
| Capacity | Half of developers and managers lose more than ten hours a week to organisational friction, and about 16% of developer time is spent writing code ([Atlassian, 2025](https://www.atlassian.com/blog/developer/developer-experience-report-2025)). |
| Failure | TSB's failed 2018 platform migration cost it about £330m, including £125m in customer compensation, as the bank reported in February 2019 ([ITPro](https://www.itpro.com/business-strategy/it-infrastructure/369753/tsb-bank-fined-48-million-over-botched-it-upgrade)), followed by a £48.65m regulatory fine in 2022 ([FCA](https://www.fca.org.uk/news/press-releases/tsb-fined-ps4865m-operational-resilience-failings)). Knight Capital lost over $460m in 45 minutes from a faulty deployment ([SEC](https://www.sec.gov/news/press-release/2013-222)). Over 90% of large enterprises estimate an hour of downtime costs more than $300,000 ([ITIC, 2024](https://itic-corp.com/?p=3152)). |
| Approval boards | Formal external change approval shows no link to lower change failure rates and is associated with slower delivery ([DORA](https://dora.dev/capabilities/streamlining-change-approval/)). |
| AI without redesign | Teams with high AI adoption merged 98% more pull requests, but review time rose 91% and organisation-level delivery did not improve ([Faros, 2025](https://www.faros.ai/blog/ai-productivity-paradox-report-2025)). Experienced developers using AI were 19% slower while believing they were 20% faster ([METR, 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)). |

For an enterprise with 50 delivery teams of eight people, we estimate the annual cost at $28m to $135m. This comprises $9m to $15m of capacity lost to non-delivery work, $18m to $90m of value delayed by a four-month lead time, and $1m to $30m in expected change-failure costs. It excludes rare, severe failures of the TSB or Knight Capital kind. The largest variables are the value of a feature per month and the gap in lead time, and both should be measured first.

## The target state

| | Current model | AI-native model |
|---|---|---|
| Teams | Squads of eight to ten with specialist hand-offs | Teams of two to three, each person working with agents |
| Oversight | People review documents and attend boards | Rules run on every change; people judge exceptions |
| Approval | Every change follows the same path | The level of review depends on the change's risk |
| Code review | A person reads every change | A person approves the tests in advance; machines verify the code |
| Stakeholder engagement | Briefings, emails and meetings | Direct, on-demand answers from agents, with decisions recorded |
| Audit evidence | Assembled manually before an audit | Generated automatically as work happens |

## How the workflow changes

Today's workflow is a relay in which each specialist completes a document and passes it on. In the AI-native model, two tracks run continuously. Discovery establishes what is worth building by producing a working version and testing it with stakeholders and customers. Delivery builds only what discovery has approved and releases it as quickly as its risk allows.

| Step | Current model | AI-native model |
|---|---|---|
| Brief | A requirements document refined over several sprints | A one-page brief; risk level and affected stakeholders identified on day one |
| Design | Static designs approved before development | A working prototype on the production design system, built in days |
| Stakeholder input | Documents and meetings at each gate | Stakeholders review the working prototype and respond asynchronously |
| Specification | A specification passed from analyst to engineer | Requirements and stakeholder conditions written as automated tests, approved by someone other than the builder |
| Build | Engineers write code in sprints | Agents write code until the tests pass; engineers own intent and quality |
| Test and review | A QA phase, then manual code review | Automated verification of every change; human review in proportion to risk |
| Release | Batched releases after a change board | Continuous release behind feature flags, to staff, then a small share of customers, then all customers |
| After release | Rarely measured | Outcome measured; the feature is kept, changed or withdrawn |

Scrum's fixed two-week cycle is replaced by activities on their own cadence: a daily written status, continuous planning with limits on work in progress, a weekly outcome review, and quarterly decisions on strategy, funding and risk appetite.

An illustrative example: a change that automatically refunds customers for late deliveries moves money and alters customer terms. A team builds a working prototype in days. The four stakeholders whose conditions it triggers review it, and one short meeting resolves a disagreement between brand and marketing. Their conditions become automated tests, agents build to them, and the risk owner approves a single rollout plan. The change reaches all customers in about three weeks, against several months today. This timeline is an estimate.

## Seven pillars

### 1. Accountable teams

Teams of two to three people own a service from design to operation: a product lead, a design engineer and a product engineer, each working with agents. Every agent acts on behalf of a named person, who is accountable for its output. Business analysis, quality assurance and release management are absorbed into the team and its automated checks. Separation of duties is applied to people, not agents: one engineer running two agents counts as one party.

### 2. Oversight as code

Risk, legal, brand, security and privacy publish their requirements as rules that run on every change, rather than reviewing documents. Stakeholders register standing conditions once, for example "any change to fee disclosures requires my approval", and are notified only when a change triggers one. Each condition has an owner and a response time, and is reviewed quarterly against how often it changed an outcome, so that consultation does not grow unchecked.

### 3. Risk-based pace

Each change is assigned a risk tier by fixed rules based on what it affects: data, money, customer-facing content, and whether it can be reversed. An AI reviewer may raise a tier but never lower it.

| Tier | Example | Release approval | Human code review |
|---|---|---|---|
| T0 | Help text, internal tools | Automatic, with evidence recorded | None |
| T1 | Layout change with no new data or payments | A rollout policy approved once, then automatic | A random 10% sample, plus anything flagged |
| T2 | Moves money, changes a disclosure, uses data in a new way | The business risk owner, once per change | The higher-risk parts of the change |
| T3 | New regulated product, critical operation, data migration | The accountable executive, at each stage | Full review |

Most delay in high-risk work is waiting rather than review. Replacing sequential committees with a single forum, engaging regulators early and in parallel with development, and starting customer notice periods when terms are agreed can shorten that work substantially without reducing scrutiny.

### 4. Verification of intent

Manual code review does not scale when agents produce many times more code. Instead, before work begins, someone other than the builder approves the tests that define what the change must do. That approval is always explicit. The tests are then locked, and every change is checked against them by mutation testing, a reviewer agent from a second AI vendor and the automated controls. Planted faults measure how reliably the system catches problems. The main risk, that agents learn to satisfy tests without meeting their intent, is managed through independent test authorship and minimum test-strength thresholds. If a regulator requires line-by-line review, a fallback mode restores full human review.

### 5. Stakeholder self-service

Stakeholders can ask an agent about any change at any time and receive an immediate answer in plain language, with every statement linked to its source. The agent draws on the same tickets, designs, code and test results the team uses, and shows each person only what they are entitled to see. When a standing condition is triggered, the stakeholder receives a decision request and can approve, approve with conditions, raise a risk, object or request a meeting, at a time that suits them. Product managers no longer prepare briefing material and can concentrate on product decisions.

### 6. Evidence by design

Every change, check and decision is recorded as it happens: who or what made the change, which controls ran and with what result, and who approved which version. An approval applies only to the version reviewed, and reopens automatically if a later change breaks one of its conditions. Internal audit can test the system once and rely on it, rather than sampling individual changes, and a faulty control can be re-run over past changes to identify everything it wrongly passed.

### 7. Measurement and adaptability

Velocity is measured as approved features in production and supported, per person across the whole delivery team, including platform, control, product, design and support staff. Results are reported by risk tier. Operating settings such as team size, risk tiers, review depth and sample rates are held as configuration and reviewed quarterly. All AI model calls pass through a single gateway, so vendors can be changed, and model upgrades are introduced one team at a time.

## Operating model

**Organisation.**
- Delivery teams build and run services.
- A platform team provides shared tooling as a product: the evidence ledger, risk routing, agent tooling, design system and feature flags.
- First-line risk advises the business risk owner, who makes risk decisions.
- The control functions publish rules and conditions: second-line risk, which reports independently to the chief risk officer, legal and compliance, brand, and security and privacy.
- Business functions, including product owners, marketing and finance, keep their own reporting lines. Each team's product lead delivers against a product owner's P&L.
- Internal audit assures the system rather than individual changes.

**Technology.** People continue to use their existing tools: development tools and Jira for delivery teams, and Teams, email and Jira for stakeholders. Behind them sits a single AI layer comprising an orchestrator, model-based agents from two vendors, and rule-based components for risk routing and controls, supported by shared policy, identity and evidence services. AI explains and drafts; people decide; rules enforce. No control depends on a model being available. The [system design](technical-solution.md) gives the detail.

## Expected impact

| Tier | Expected reduction in lead time (estimate) |
|---|---|
| T0 | 5 to 20 times |
| T1 | 2 to 4 times |
| T2 | 1.3 to 2 times |
| T3 | 1.3 to 2 times, with 2 to 3 times less effort and stronger assurance |
| Whole delivery team | About 3 times, depending on the mix of work |

The overall gain depends on the share of low-risk work. A portfolio weighted towards low-risk change could reach about 3.7 times; one dominated by regulated change, about 2.6 times. Gains of ten times are realistic only for low-risk work and for the rate of experimentation.

The model is also designed to be safer than the current one. Automated checks cover every change rather than a sample, human judgement is applied in proportion to risk, and evidence is complete and tamper-evident. It is intended to operate within existing change-management obligations, such as SOX, and sector rules such as APRA CPS 230 and CPS 234 in financial services, subject to confirmation by internal audit.

## Conditions for success

| Condition | Consequence if not met |
|---|---|
| Internal audit accepts approval of tests in place of code review, and pre-approved rollout policies | Low-risk work returns to manual code approval, and the overall gain falls to about 1.5 to 2 times |
| The portfolio contains enough low-risk work | A threefold gain is not achievable without misclassifying risk |
| Automated verification catches at least what manual review catches today | Defects emerge at volume and rework offsets the gain |
| Product owners, support and frontline teams can absorb the pace of change | Delivery accelerates while the wider organisation becomes the constraint |
| Delivery can be separated from core systems and funded on a continuing basis | Gains are limited to new, standalone services |

Each condition can be tested at low cost before significant investment. The [programme plan](programme-plan.md) sets out how.

## Sources

- [McKinsey: Developer Velocity](https://www.mckinsey.com/capabilities/operations/our-insights/developer-velocity-how-software-excellence-fuels-business-performance)
- [Atlassian: State of Developer Experience 2025](https://www.atlassian.com/blog/developer/developer-experience-report-2025)
- [FCA: TSB fine](https://www.fca.org.uk/news/press-releases/tsb-fined-ps4865m-operational-resilience-failings)
- [ITPro: TSB costs and fine](https://www.itpro.com/business-strategy/it-infrastructure/369753/tsb-bank-fined-48-million-over-botched-it-upgrade)
- [SEC: Knight Capital](https://www.sec.gov/news/press-release/2013-222)
- [ITIC: 2024 hourly cost of downtime](https://itic-corp.com/?p=3152)
- [DORA: streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/)
- [Faros: AI productivity paradox, 2025](https://www.faros.ai/blog/ai-productivity-paradox-report-2025)
- [METR: AI and experienced developer productivity, 2025](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- [Google: DORA 2025 report](https://blog.google/technology/developers/dora-report-2025/)
- [Kim et al.: correlated errors in large language models](https://arxiv.org/abs/2506.07962v1)

Figures described as estimates are illustrative and should be replaced with the organisation's own baseline.
