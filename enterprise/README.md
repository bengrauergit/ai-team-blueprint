# AI-Native Enterprise Delivery

A design for how a large regulated enterprise organises people, AI agents and oversight so it ships change faster and more safely than it does today. It extends the solo [AI Team Blueprint](../README.md) to the enterprise. Working draft.

Companion documents:
- [`ai-native-enterprise.html`](ai-native-enterprise.html): the same design with an org chart, a timeline and a system diagram.
- [`technical-solution.md`](technical-solution.md): components, flows, permissions and security.
- [`programme-plan.md`](programme-plan.md): the measurable hypothesis, the pilot and the build plan.

## In one page

- **Situation.** Large enterprises ship change through a familiar model: agile squads, specialist roles, stage gates and approval boards. Risk, legal and brand review documents that product managers prepare for them.
- **Complication.** AI agents can now build a working version of a feature in days, but oversight has not changed. The same reviewers sit on the same weekly boards, and product managers still spend much of their week turning tickets and specs into decks and emails. Adding AI to today's gates makes the queue longer, and it adds new risks: correlated AI errors, prompt injection and rubber-stamping.
- **Question.** How should an enterprise organise people, agents and oversight to lift the whole delivery team's velocity and outcomes, and be safer than it is today?
- **Answer.** Redesign oversight, not just coding, around seven pillars. People decide and agents do the work. Risk, legal and brand publish rules that run on every change, and risk tiers decide how many people are involved. Humans approve intent and machines verify code. Stakeholders get immediate plain-English answers instead of briefings. Every decision is evidence. The workflow changes from a relay of hand-offs and stage gates to two continuous tracks, discovery and delivery, paced by risk instead of the calendar. The aim is 3x the velocity of the whole delivery team, and up to 10x on low-risk work.

## The cost of standing still

**In short:** keeping today's delivery model costs a large regulated enterprise tens of millions a year. The cost comes from three places:
- value that arrives late
- skilled people doing non-building work
- change failures that heavyweight approval does not prevent

Adding AI tools to the same process makes all three worse. The pilot that tests a redesign costs less than one month of that delay. Figures marked *estimate* or *from memory* are not sourced measurements.

### 1. Cost of delay

- A feature that takes 4 months to reach customers instead of 1 delivers its value 3 months late, every time.
- That value is lost outright when the window is competitive, a pricing season, or a regulatory deadline. Otherwise it is pushed back, and across a portfolio that never stops shipping, the lag never closes.
- McKinsey's Developer Velocity research found that companies in the top quartile for software capability grew revenue **four to five times faster** over 2014 to 2018 than those in the bottom quartile. They also had 60% higher total shareholder returns and 20% higher operating margins ([McKinsey](https://www.mckinsey.com/capabilities/operations/our-insights/developer-velocity-how-software-excellence-fuels-business-performance)).
- This is a correlation, not proof of cause. Still, it is the best public evidence that delivery capability shows up in revenue.

### 2. People cost in today's process

- In Atlassian's 2025 survey of 3,500 developers and managers, **half lose more than 10 hours a week** to organisational inefficiency, and 90% lose at least 6. Developers spend only about **16% of their time coding** ([Atlassian](https://www.atlassian.com/blog/developer/developer-experience-report-2025)).
- The same survey found that hours saved by AI are largely cancelled out by friction elsewhere ([ITPro](https://www.itpro.com/software/development/atlassian-says-ai-has-created-an-unexpected-paradox-for-software-developers-theyre-saving-over-10-hours-a-week-but-theyre-still-overworked-and-losing-an-equal-amount-of-time-due-to-organizational-inefficiencies)).
- No reliable public figure was found for product manager hours spent preparing stakeholder material, change-board time or manual audit-evidence preparation. The pilot baseline measures these directly rather than borrowing a number.

### 3. Risk cost

Badly controlled change is expensive, and the cost lands on the business, not on IT.

| Incident | What happened | Cost |
|---|---|---|
| **TSB, 2018** | Platform migration locked about 5.2m customers out of their accounts | About £330m in reported costs. Regulators then fined it £48.65m for failing to control the migration ([FCA](https://www.fca.org.uk/news/press-releases/tsb-fined-ps4865m-operational-resilience-failings); [Yorkshire Post](https://www.yorkshirepost.co.uk/business/tsb-fined-ps487m-over-2018-computer-system-meltdown-3959909)) |
| **Knight Capital, 2012** | Dormant code reached production | Over **$460m** lost in 45 minutes, plus a $12m SEC penalty ([SEC](https://www.sec.gov/news/press-release/2013-222)) |
| **CrowdStrike, July 2024** | A single faulty update caused a global outage | About **$5.4bn** in modelled direct losses for US Fortune 500 companies, of which only an estimated $0.5bn to $1.1bn was insured ([Axios](https://www.axios.com/2024/07/24/fortune-500-crowdstrike-outage-impact); [Fortune](https://fortune.com/2024/08/03/crowdstrike-outage-fortune-500-companies-5-4-billion-damages-uninsured-losses/)) |

- **Downtime.** More than 90% of mid-size and large enterprises put one hour of downtime above **$300,000**, and 41% put it at $1m to over $5m, before fines and litigation ([ITIC 2024](https://itic-corp.com/?p=3152)).
- **Change approval.** Heavyweight approval does not buy this safety back. DORA found no evidence that formal external review lowers change failure rates. External approval was negatively correlated with lead time, deployment frequency and time to restore ([DORA](https://dora.dev/capabilities/streamlining-change-approval/)).
- Organisations relying on external approval were **2.6 times more likely to be low performers** (State of DevOps 2019; from memory, confirmed only in secondary sources).

### 4. AI makes it worse if the process stays the same

- **More output, longer queues.** Telemetry from about 10,000 developers shows that teams with high AI adoption merged **98% more pull requests**. Review time rose **91%** and pull requests grew 154% larger, with no organisation-level gain ([Faros 2025](https://www.faros.ai/blog/ai-productivity-paradox-report-2025)).
- **More incidents.** The 2026 follow-up, covering about 22,000 developers, reports median review time up 5x and incidents per pull request up 3x ([Faros 2026](https://www.faros.ai/research/ai-acceleration-whiplash)).
- **An amplifier, not a fix.** DORA 2025 calls AI an amplifier of the system it lands in ([DORA AI Capabilities Model](https://dora.dev/research/2025/ai-capabilities-model)).
- **Speed people feel, not speed they get.** In METR's randomised trial, experienced developers were **19% slower** with AI while believing they were 20% faster ([METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)).

Buying AI licences without redesigning the process pays for more code, longer queues and more incidents.

### 5. Talent cost

Four in ten developers plan to leave their employer within a year ([HackerRank 2025](https://www.hackerrank.com/reports/developer-skills-report-2025)). That figure is not specific to bureaucracy, and no sourced figure was found that isolates slow process as the reason people leave. AI-native competitors shipping faster is a real risk, but no reliable figure was found for it.

### Illustrative example (estimate)

**Assumptions** (all estimates):
- 50 delivery teams of 8 people: 400 people at USD 150k loaded cost each, USD 60m a year in total.
- 300 meaningful features a year (6 per team).
- Lead time today is 4 months; a redesigned model gets this to 1 month.
- Each live feature is worth USD 20k to 100k a month.
- 2,000 production changes a year, a 10 to 15% change failure rate, and 2 to 5% of failures causing about 1 to 2 hours of customer-impacting outage at USD 0.3m to 1m an hour.

| Cost | Calculation | Annual range |
|---|---|---|
| People cost locked in non-building work | 15 to 25% of USD 60m (in line with Atlassian's hours lost) | USD 9m to 15m |
| Cost of delay | 300 features x 3 months x USD 20k to 100k | USD 18m to 90m |
| Expected change-failure cost | 4 to 15 incidents x 1 to 2 hours x USD 0.3m to 1m | USD 1m to 30m |
| **Total** | | **USD 28m to 135m a year** |

Tail events such as TSB or Knight are excluded from this total.

**Which inputs matter most:**
- Feature value per month and the lead-time gap dominate the result. Measure both first.
- Loaded cost and friction share come next.
- Incident cost is the least predictable, and the tail is where the real exposure sits.

Not all of this can be recovered by a redesign. For comparison, the pilot build of 28 to 34 engineer-weeks costs roughly USD 0.1m in engineering time on these assumptions (estimate), plus the time of the people involved.

### Three things to remember

1. **A month of waiting costs more than the pilot that would remove the wait.**
2. **Approval boards slow us down without making us safer.**
3. **AI on top of today's process buys more code, longer queues and more incidents. Redesign is what turns AI into speed.**

## What good looks like

The target state, compared with today:

| | Today | AI-native |
|---|---|---|
| Who builds | Squads of 8 to 10 with specialist hand-offs | Pods of 2 to 3 people, each working with agents |
| How oversight works | People review documents and attend boards | Rules run on every change; people judge exceptions |
| How many people approve | Every change takes the same path | Risk tier decides: none for a typo, a full committee for a new regulated product |
| How code is checked | A human reads every diff | A human approves the tests up front; machines verify the code |
| How stakeholders stay informed | Decks, emails and meetings prepared by the product manager | They ask an agent, any time, and get a sourced answer |
| How evidence is produced | Assembled by hand before an audit | Produced automatically as work happens |
| Pace | Set by the slowest board | Set by risk |

**A change, end to end (illustrative).** A customer-facing change that moves money, such as automatic refunds for late deliveries:
- A pod builds a working prototype in days.
- The four stakeholders whose standing conditions it triggers review the real thing through their agents. One 20-minute meeting settles a brand and marketing disagreement.
- Their conditions become automated tests, and agents build until the tests pass.
- The risk owner approves one rollout plan.
- The change reaches staff, then 1% of customers, then everyone, as guardrails hold.

Idea to every customer takes about three weeks instead of months (estimate).

## How the workflow changes

Today's workflow is a relay. Each specialist finishes a document and passes it on, and a calendar decides when the next person looks at it. In the AI-native workflow, **two tracks run continuously**:
- **Discovery** decides what is worth building by building a cheap, real version and showing it to people.
- **Delivery** builds only what discovery approved, and releases it as fast as its risk tier allows.

| Step | Today | AI-native |
|---|---|---|
| Idea to brief | A requirements document, refined over several sprints | A one-page brief; the risk tier and triggered stakeholders are known on day 0 |
| Design | Static designs, signed off before any code | A coded prototype on the real design system, built in days |
| Stakeholder input | Documents and meetings at each gate | Stakeholders review the working prototype through their agents and decide asynchronously |
| Specification | A spec handed from analyst to engineer | Acceptance criteria and stakeholder conditions written as tests, approved by a person other than the builder |
| Build | Engineers write the code in sprints | Agents write code until the tests pass; engineers own intent and quality |
| Testing and review | A QA phase, then line-by-line code review | Machines verify every change; human review scales with risk tier |
| Release | Batched releases after a change board | Continuous merge behind a feature flag, then staff, 1% and everyone, approved by tier |
| After release | Rarely measured | Each feature's outcome metric is read and a keep, kill or iterate decision is logged |

**The rhythm changes too.** Scrum ties planning, review and retrospectives to one two-week clock, sized for a time when building took weeks. Here each activity runs on its own cadence:
- A daily written digest replaces the stand-up.
- Planning becomes a continuous flow with limits on work in progress.
- A weekly outcome review replaces the sprint review and retrospective.
- Strategy, funding and risk appetite are set quarterly.

## The seven pillars

### 1. Accountable pods: people decide, agents do the work

Small pods of two to three people own a service end to end and run what they build: a product lead, a design engineer and a product engineer. Each works with their own agents. Every agent acts for a named person, who is accountable for its output.

- **What changes:** business analysis, QA and release management move into the pod and the automated checks. The product lead stops translating work for stakeholders and spends that time on product decisions.
- **What stays:** named accountability. An agent never approves anything. Separation of duties holds per person: one engineer running two agents is one party.

### 2. Oversight as code

Risk, legal, brand, security and privacy stop reviewing documents and start publishing rules that run on every change. Stakeholders register **standing conditions** once, for example "any change to fee disclosures comes to me", and they hear only about work that triggers one.

- **What changes:** the control functions become a platform others build on. Lawyers and risk staff write pre-approved condition templates instead of reading the same kinds of changes over and over.
- **Why it is safer:** automated checks cover every change, not a sample. People in risk and control spend their time on judgement.
- **What keeps it honest:** every condition has an owner and a deadline. Conditions are scored each quarter on how often they changed an outcome, and the ones that rarely matter are retired. Otherwise the change board reappears inside Teams.

### 3. Risk sets the pace

A router assigns every change a risk tier from fixed rules about what it touches: data, money, customer-facing content, and whether it can be reversed. An AI reviewer can raise a tier but never lower it.

| Tier | Example | Approval to release | Human code review |
|---|---|---|---|
| T0 | Help-text fix, internal tool | Automatic, with evidence | None |
| T1 | Layout change, no new data or money flow | Rollout policy approved once, then automatic | Random 10% sample plus anything flagged |
| T2 | Moves money, changes a disclosure, new data use | One approval per change, by the business risk owner | The risky parts of the change |
| T3 | New regulated product, critical operation, data migration | The accountable executive, at each step | Full review |

- **What changes:** most work stops waiting for people who add nothing to it. Teams are decoupled, so nobody waits on another team's calendar.
- **For the slowest work:** T3 changes wait far more than they are examined. Replace a serial chain of committees with one joint forum. Engage regulators early and in parallel with the build. Start customer notice periods when terms are agreed rather than when the build ends. The rule is to remove the waiting, not the thinking.

### 4. Verify intent, not lines

Human code review cannot scale when agents write ten times the code. Instead, human independence moves to intent:
- Before anything is built, a person other than the builder approves the tests that define what the change must do. That approval is always explicit, never granted by silence.
- Machines verify the code against those tests:
  - the tests are locked, so the builder cannot edit them
  - mutation testing proves the tests catch faults
  - a reviewer agent from a second AI vendor checks every change
  - the controls engine runs the risk rules
- Planted faults measure how well the whole stack catches problems.

**Main risk:** agents can learn to pass tests without meeting their intent. Independent test authorship and minimum test-strength thresholds are the defence. Internal audit has to agree that this approach meets change-control requirements. If a regulator ever mandates line-by-line review, a fallback mode switches every tier back to full human review.

### 5. Stakeholders self-serve

Anyone with a stake in a change can ask an agent about it at any time: "What does this do, who does it affect, and what could go wrong?" They get an immediate, plain-English answer, with every claim linked to its source.
- The agent reads the same tickets, designs, code and test results the pod uses.
- Each person sees only what they are entitled to see.

When a standing condition fires, the stakeholder gets a **decision request**. They can approve, approve with conditions, ask a question, raise a risk, object, or ask for a meeting. They do this asynchronously, at their own pace, and every response is logged.

- **What changes:** briefing packs, translation documents and most review meetings disappear. Conflicting positions reach the product lead as one decision with options, which is where their time should go.
- **Limit:** answers are only as good as the records behind them, so keeping tickets and designs clean becomes part of the job.

### 6. Evidence by construction

Every change, check and decision is recorded as it happens:
- who or what wrote the change
- which controls ran, and what they found
- who approved it, and which exact version they saw

An approval covers only what the approver saw. If a later change breaks a condition, the decision reopens automatically.

- **What changes:** audit preparation stops being a project. Internal audit tests the system once and relies on it, rather than sampling change tickets by hand.
- **Why it is safer:** if a control turns out to be wrong, it can be replayed over history to find every change it wrongly passed.

### 7. Measured, durable and adaptable

- **Measured:** velocity means approved features live and supported for customers, per person across the whole delivery team. Live and supported means released, with frontline staff enabled and support ready. The count includes platform, control plane, product owners, design and support, so work cannot hide outside the pod. Results are reported per risk tier, never as one flattering number.
- **Durable:** the parts that rot fastest get owners and automation. Those are the catalogue the router reads, feature flags, and the AI evaluation suites. Model upgrades roll out one pod at a time.
- **Adaptable:** pod shape, tiers, review depth and sample rates are settings in a policy store, reviewed quarterly, not fixed design. Every model call goes through one gateway, so a vendor can be swapped. Decision logic never lives inside a prompt.

## How the pillars fit together

**The organisation**
- **Pods** deliver.
- A **platform team** runs the shared plumbing as a product: the evidence ledger, the risk-tier router, agent tooling, the design system and feature flags.
- **Line 1 risk** sits in the business. It runs the risk process and advises the business risk owner, who makes the decision.
- The **control plane** publishes rules and standing conditions. Its members are Line 2 risk (independent, reporting to the chief risk officer), legal and compliance, brand, and security and privacy.
- **Business functions** (product owners, marketing and finance) keep their own reporting lines. Each pod's product lead has a dotted line to the product owner whose P&L it delivers.
- **Internal audit** audits the system, not individual changes.

**The system**
- People work in the tools they already use: IDE and Jira for pods; Teams, email and Jira for stakeholders.
- Behind those tools sits one AI engine: an orchestrator, model-based agents from two vendors, and fixed-rule components for tiering and controls.
- Shared services hold the policy, identity and access, and the evidence ledger.
- The rule throughout: **AI explains, people decide, rules enforce.** No gate depends on a model call.

The full design is in [`technical-solution.md`](technical-solution.md).

## What the business gets

| Tier | Expected gain in lead time (estimate) |
|---|---|
| T0 | 5 to 20x |
| T1 | 2 to 4x |
| T2 | 1.3 to 2x |
| T3 | 1.3 to 2x, with 2 to 3x less effort and more assurance |
| **Whole delivery team** | **3x**, depending on the mix of work |

- **The mix of work decides the headline.** With every tier on target, a portfolio light on regulated work (15/35/40/10 across T0 to T3) reaches about 3.7x. A regulated, T2-heavy portfolio (5/25/50/20) reaches about 2.6x. 10x is real, but only for low-risk work and for the rate of experiments.
- **Safer as well as faster.** Every change is checked, not a sample, and evidence is complete and tamper-evident. The work stays within existing change-management obligations, such as SOX, or sector rules such as APRA CPS 230 and CPS 234 in financial services. That needs internal audit to confirm it.
- **People spend their time differently.** Product managers stop translating. Risk and legal staff write rules instead of reading documents. Engineers write intent and check outcomes.

## What has to be true

The design rests on five assumptions. The [programme plan](programme-plan.md) tests each one cheaply before anything is built.

| Assumption | If it is wrong |
|---|---|
| Internal audit accepts test-first review and approving a rollout policy once | Low-risk work reverts to human code approval, and the team gain falls to about 1.5 to 2x |
| There is enough low-risk work in the portfolio | 3x is arithmetically out of reach, or reached only by mis-tiering |
| Machine verification catches what human review catches today | Failures surface at volume and rework erases the gain |
| The wider team can absorb the pace: product owners, support, frontline staff | Pods speed up while the organisation clogs |
| Delivery can be decoupled from core systems and funded persistently | Gains stay on an island of greenfield work |

Most of the risk sits in the first assumption, and it can be tested on paper, with internal audit, before any engineering is spent.

## Sources

- [DORA: streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/)
- [Google: DORA 2025 report](https://blog.google/technology/developers/dora-report-2025/)
- [APRA: letter to industry on AI, April 2026](https://www.apra.gov.au/apra-letter-to-industry-on-artificial-intelligence-ai) (a financial-services regulator example)
- [Kim et al.: correlated errors in large language models](https://arxiv.org/abs/2506.07962v1)
- [CSA: prompt injection in AI code-review actions](https://labs.cloudsecurityalliance.org/research/csa-research-note-comment-control-github-prompt-injection-20/)

Figures marked as estimates are illustrative, not measured results.
