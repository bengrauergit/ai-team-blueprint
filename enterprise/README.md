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
- **Answer.** Redesign oversight, not just coding, around seven pillars. People decide and agents do the work. Risk, legal and brand publish rules that run on every change, and risk tiers decide how many people are involved. Humans approve intent and machines verify code. Stakeholders get immediate plain-English answers instead of briefings. Every decision is evidence. The aim is 3x the velocity of the whole delivery team, and up to 10x on low-risk work.

## The cost of standing still

<!-- COST-OF-INACTION -->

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
