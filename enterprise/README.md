# Enterprise: AI-Native Enterprise Delivery

The solo blueprint, extended to a large regulated enterprise. This is a working draft.

Open [`ai-native-enterprise.html`](ai-native-enterprise.html) in a browser to see the version with the org chart, the timeline and the system diagram. The technical design is in [`technical-solution.md`](technical-solution.md).

## SCQA

- **Situation.** Large enterprises ship change through a familiar model: agile squads, specialist roles, stage gates and approval boards. Risk, legal and brand review documents that product managers prepare for them.
- **Complication.** AI agents can now build a working version of a feature in days, but oversight has not changed. The same reviewers sit on the same weekly boards, and product managers still spend much of their week turning tickets and specs into decks and emails. Adding AI to today's gates makes the queue longer, and it adds new risks: correlated AI errors, prompt injection and rubber-stamping.
- **Question.** How should an enterprise organise people, agents and oversight to lift team velocity and outcomes, and be safer than it is today?
- **Answer.** Redesign oversight, not just coding. Small accountable pods work with agents. Risk, legal and brand publish rules that run on every change, and risk tiers decide how many people are involved. Agents apply those risk checks and controls to every change, every time, so coverage goes from sampled to complete and the people in risk and control spend their time on judgement. Stakeholders get immediate plain-English answers from agents instead of briefings. Every decision is logged. Prove the model with a 90-day pilot measured against the organisation's own baseline.

## Four operating principles

1. **People decide; agents do the work.** Every agent acts for a named person who is accountable for its output.
2. **Automate every check that can be automated, and run it on every change.** People spend their attention on judgement, exceptions and sampling.
3. **Decouple teams; do not synchronise them.** The goal is fewer dependencies between teams, not a shared timetable.
4. **Stakeholders self-serve.** Risk, legal, brand, finance and product owners can ask an agent about a feature at any moment and get an immediate, sourced answer in plain English, drawn from the live tickets, designs, code and test results. Nobody waits for the product manager, a briefing pack or a meeting slot, and each stakeholder works at their own pace. They can raise a question or a risk the moment they spot it, and it is logged and routed to the right owner. Product managers stop translating and spend that time on product decisions.

## Who is in it

- **Product pods** of two to three people (product lead, design engineer, product engineer), each person with their own agents, own a service end to end and run what they build. Someone other than the builder approves the tests before build starts, and code is verified by machines against those tests; human code review scales with risk tier (see the velocity section).
- **Platform team:** evidence ledger, risk-tier router, agent tooling, feature flags, design system.
- **Core platforms:** a specialist team for legacy core systems, not split into pods.
- **Line 1 risk** sits in the business line. It runs the risk process, advises the business risk owner and pre-assesses changes against risk appetite. The decision itself belongs to the business.
- **Control plane:** Line 2 risk (independent, reports to the CRO), legal and compliance, brand, and security and privacy. These functions publish controls and standing conditions instead of reviewing documents.
- **Business functions:** product owners (P&L), marketing and finance. They are a separate structure with their own reporting lines. Each pod's product lead has a dotted line to the product owner: the product lead delivers against that owner's P&L without reporting to them.
- **Internal audit** audits the controls and the evidence ledger, not individual changes.
- **Decision layer:** stakeholder agents in Teams, email and Jira. Every decision is logged.

Business analysis, QA and release management move into the pods and the automated checks.

| Role | Accountable for | Agents do |
|---|---|---|
| Product lead | Priorities, trade-offs, resolving stakeholder conflicts. No longer translates the work for stakeholders. | Draft briefs, triage escalations |
| Product engineer | Whether it works and is safe to ship; can explain any sampled piece of agent-written code | Write and test code |
| Design engineer | The customer experience, built in code | Generate variants, check brand and accessibility |
| Line 1 risk | Running the risk process, first-line monitoring, advising the risk owner | Pre-assess changes against risk appetite |
| Line 2 risk | Turning risk appetite into controls; sampling and challenge | Blind review of samples, on a different AI vendor |
| Product owners, marketing | P&L and commercial outcomes; standing conditions on pricing, offers and campaigns | P&L and campaign views of the work |
| Legal, brand | Standing conditions, and the decision when one is triggered | Plain-language summaries, issue flags |

## How a change ships

A router applies fixed rules to set each change's risk tier. The rules look at what the change touches: data, money, customer-facing content, and whether it can be rolled back. An AI reviewer can raise a tier but never lower it.

| Tier | Example | Who approves |
|---|---|---|
| T0 | Help-text fix, internal tool | Automatic, with evidence logged |
| T1 | Layout change with no new data or money flow | Test approval by a second person, automated checks and a 10% human code sample. Deemed approved after 48 hours, but only if no standing condition is triggered. |
| T2 | Moves money, changes a disclosure, uses data in a new way | Business risk owner, advised by Line 1 risk, plus any triggered stakeholders |
| T3 | New regulated product, critical operation, data migration | Accountable executive, advised by Line 1 risk, after Line 2 review |

Work runs on two tracks.

- **Discovery** decides whether to build. It covers a brief, a coded prototype, review by the stakeholders a change triggers, and customer sessions.
- **Delivery** builds the change properly and releases it safely. Stakeholder conditions become automated tests, agents build until the tests pass, and automated controls run on every change. The code merges with its feature flag off, then goes to a staff pilot, then 1% of customers, then everyone. How exposure is approved depends on the tier: a rollout policy approved once for T0 and T1, one approval per change for T2, and each step for T3 (see the velocity section).

**Worked example (illustrative T2 change): automatic refunds for late deliveries.** It is T2 because it moves money and changes customer terms.

| Day | Step |
|---|---|
| 0 to 6 | Discovery: brief, prototype, four stakeholders review, six customers try it. One 20-minute meeting, to settle a brand and marketing disagreement. |
| 6 to 12 | Delivery: conditions become tests, agents build. |
| 12 | Tests pass and CI signs, then merge with the flag off. The risk owner approves the rollout plan, with its stop conditions. |
| 13 to 15 | Staff pilot on real accounts. |
| 15 | Guardrails held, so the rollout promotes automatically to 1% of customers. |
| 16 to 20 | Rollout to everyone. |

This is about three weeks from idea to customers. That figure and today's baseline are both estimates, so measure your own lead time before quoting either.

## How stakeholders take part

**Self-serve, not translated.** A stakeholder can ask "what does this feature do, who does it affect, and what could go wrong?" at any point and get a full plain-English answer straight away. Product leads no longer write decks, briefing documents or summary emails to explain the work.

- The agent reads the same tickets, designs, code and test results the pod uses, and answers in the stakeholder's terms: P&L, risk, legal or brand.
- Every answer links to its source.
- Access is read-only and limited to what each stakeholder is entitled to see.

The product lead's time goes to decisions and escalations, not translation.

Stakeholders register **standing conditions** once, for example "any change to fee disclosures comes to me". After that they see only the work that triggers one of their conditions.

- Each condition has an owner and a response deadline.
- Every quarter, each condition is scored on how often it changed an outcome. Conditions with low scores are retired. Without this, the change board simply reappears inside Teams.

When a condition fires, the stakeholder receives a **decision request**. It contains:

- the decision being asked for
- which condition triggered it
- the exact version under review
- the risk tier, and whether silence counts as approval
- the options: approve, approve with conditions, ask, raise a risk, object, or request a meeting

Three rules apply to every decision request:

- An approval covers only the version the stakeholder saw. The AI summary is a guide, not evidence.
- Conditions become tests. If a later change breaks one, the decision reopens.
- The agent never decides. Conflicting positions go to the product lead as a single decision with options.

## How the system fits the organisation

Four layers, plus shared services. The full design is in [`technical-solution.md`](technical-solution.md).

| Layer | What is in it |
|---|---|
| People | Pods, Line 1 risk, control plane, business functions, internal audit |
| Interfaces | IDE, Figma and Jira for pods; Teams, email and a Jira sidebar for stakeholders; a read-only audit console |
| AI engine | An orchestrator that checks who is asking and routes the request. Model-based agents from two vendors: build and test, stakeholder lens, Line 2 reviewer. Fixed-rule components: risk-tier router, controls engine. |
| Systems of record | Code and CI, Jira and Confluence, Figma and the design system, test results, feature flags |
| Shared services | Policy store (risk appetite, standing conditions, decision rights), identity and access, evidence ledger |

- **AI explains, people decide, rules enforce.** No agent can approve a change or lower its risk tier, and no gate depends on a model call.
- **Answers respect existing access.** The agent reads through each person's own permissions and quotes a source for every claim. If it cannot find a source, it says so.
- **Approvals are bound to what was seen.** Each decision is signed evidence tied to the part of the change it covers, and it reopens automatically if that part changes.
- **Independent second line.** Line 2 reviews samples with a different AI vendor and its own controls.
- **Mostly integration.** The new build is the permission layer, the decision workflow and the evidence store: about 25 to 32 engineer-weeks for a pilot (estimate), plus vendor risk assessments.
- **Hardest part first.** Connecting each person's access across tools is harder than the AI, so a two-week spike tests it first, with a fallback ready.

## Where it goes wrong

| Risk | Countermeasure |
|---|---|
| Consultation creep | Score conditions quarterly and retire low scorers |
| Rubber-stamping | Plant known faults and publish who catches them |
| Correlated AI errors | Use a different vendor for Line 2, review blind, and sample by hand. This reduces the risk; it does not remove it. |
| Prompt injection | Reviewer agents hold no approval rights and no secrets, deterministic controls back them up, and injection canaries are tested |
| Coupling and funding | Pilot on a journey already separate from core systems, and agree product funding first |
| Poor source material | Self-serve answers are only as clear as the tickets and designs beneath them, so product leads must keep those records clean |

The model is designed to operate within existing change-management controls, for example SOX, and sector rules such as APRA CPS 230 and CPS 234 in financial services. Confirm this with internal audit before the pilot starts.

## Velocity hypothesis and pilot

### What "velocity" means here

Velocity is how fast a pod gets **approved, signed-off features** to customers.

| Measure | Definition | Role |
|---|---|---|
| **Approved features shipped per pod per month** | A customer-visible capability with its own acceptance criteria and a declared outcome metric, approved at its tier and released to 100% of its audience | Headline |
| Approved changes shipped | Merged changes that reached 100% exposure, all tiers | Engineering health |
| Tier mix and router overrides | Share of features at T0 to T3; how often a tier was raised or challenged | Makes slicing visible |
| Lead time, idea to 100% | p50 and p85, by tier | Flow |
| WIP | Features in progress per pod, by stage | Flow |

**Anti-slicing rule.** The blended number is calculated at the **baseline tier mix**, so splitting one T2 feature into five T0 features does not raise it. The baseline applies the same feature definition, by hand, to the last 20 features shipped in the pilot journey.

**Little's law.** Lead time equals WIP divided by throughput. To get 3x throughput and a 60% cut in lead time together, WIP must end up at about 1.2x baseline (3 x 0.4). Agents make it cheap to start work, so WIP limits are required.

### Tiered targets (estimates)

| Tier | Lead-time gain | Throughput target, day 90 |
|---|---|---|
| T0 | 5 to 20x | 10x |
| T1 | 2 to 4x | 3 to 5x |
| T2 | 1.3 to 2x | 1.5 to 2x |
| T3 | 1 to 1.3x | No regression |
| **Blended, at baseline mix** | | **3x** |

If 50 to 60% of the work is T2, T3 or brownfield, the blended figure is more likely 1.5 to 2.5x. Publish the pilot journey's tier mix before day 1.

### Hypothesis

> In one decoupled, non-critical journey, two pods will ship at least **3x approved features per pod per month** within 90 days of go-live. This is measured at the baseline tier mix and compared with the journey's last two quarters. Over the same period, p50 lead time falls by at least 60%, WIP stays within 1.2x of baseline, and all guardrails hold.

**Guardrails**

- **Customer harm at T2 and above:** count incidents. Allow zero severity-1 and no more severity-2 than the baseline count.
- **Rework:** changes reverted or reopened within 14 days, no more than 1.5x the baseline count.
- **Change failure rate:** report it, but judge it over 6 months. Around 100 changes is too few to separate a 2-point move from noise.
- **Approver load:**
  - p85 decision wait of 1 business day or less.
  - No approver over budget two weeks running.
  - Planted-fault catch rate at 3x load no more than 10 points below the rate at 1x.
- **Outcome-read share:** at least 70% of shipped features get a powered read, or a logged "not readable: extend or kill" decision, within 30 days. Report the win rate but do not target it; it is often around 10%.

**Kill or reshape**

- **At day 45:**
  - throughput is below 1.5x
  - outcome-read share is below 50%
  - WIP is above 1.5x baseline
- **At day 90:** blended throughput is below 2x.
- **At any time:**
  - a severity-1 harm at T2 or above
  - approver p85 wait over 2 business days for two weeks
  - catch rate falling under load
  - pod members cannot explain randomly sampled agent-written code

These sit alongside the existing day-60 criteria.

### Approval routing by tier

| Tier | Approval | Promotion to 100% |
|---|---|---|
| T0, T1 | Rollout policy approved once per journey by the business risk owner | Automatic, gated on minimum sample size per stage. A breach or a missing metric pauses the rollout (fail closed). |
| T2 | One approval per change, on a rollout plan with stop conditions | Automatic unless a guardrail or another signal trips, such as complaints, disclosure checks or money reconciliation |
| T3 | Approval at each step, as today | Manual |

At T2 a human approval stays on each change because fast reliability guardrails miss slow harms: mis-disclosure, pricing errors, unsuitable sales. Internal audit must accept a pre-approved policy as change control.

### Review the spec and tests, not the code

Once pull requests triple, human code review becomes the scarcest capacity in the pod. The answer is to move human independence from the code to the intent.

**Before build starts:**
- A human other than the builder approves the acceptance tests and the stakeholder-condition tests.
- That approval is the independent oracle. It keeps separation of duties on what the change must do.

**Machines then verify the code:**
- The tests are locked, and the builder cannot edit them.
- Mutation testing shows the tests actually catch faults.
- Property-based and contract tests are used where they fit.
- An independent reviewer agent runs on a second vendor.
- The controls engine runs on every change.

| Tier | Human code review |
|---|---|
| T0 | None |
| T1 | None routinely. A human samples about 10% of changes and everything the reviewer agent flags. |
| T2 | Risky scoped paths and the diff summary only |
| T3 | Full review |

**Main risk: agents gaming the tests (reward hacking).** An agent can pass tests without meeting the intent. Two mitigations:
- **Independent test authorship.** The builder session never writes the tests its approval depends on.
- **A mutation-score threshold on changed code.** The figure is set from the baseline; 80% is an estimate. Below it, the change blocks.

Planted faults measure the whole verification stack, not just the tester, and the catch rate is published per tier. Internal audit must confirm that test approval plus machine verification satisfies change-control segregation of duties. The README's "a second engineer approves code" and "can explain any line" both change to match.

### Other mechanisms to add

- **WIP limits:** 2 features in discovery and 3 in delivery per pod, enforced by a Jira automation rule on transitions.
- **Decision-load budgets:** a weekly report of requests, waits and breaches, aggregated by role where works-council rules require it. Going over budget forces a response: retire a condition, delegate it, or add capacity.
- **48-hour decision deadline:**
  - At T1, a breach counts as approval.
  - At T2 and above, a breach escalates and never counts as approval.
- **Flag expiry from day 1:** CI rejects flags without an owner and an expiry date. Kill switches are exempt.

### Pilot sequence

**Weeks 0 to 2: test the riskiest assumptions before building**

1. **Value-stream study** (1.5 to 2 engineer-weeks). Record seven stage timestamps for the last 20 features, coding gaps by hand. This sets the baseline and the tier mix.
2. **Wizard-of-Oz approver test** (about 1.5 FTE, no engineering).
   - For two weeks, approvers receive 3x their usual volume as hand-written packets, about 10% of them with planted faults.
   - Include test-approval packets, because that is the new human gate.
   - Measure waits and catch rate at 1x against 3x.
3. **Bets and traffic check.** Count the credible, ranked bets.
   - A clean read of a 1-point lift on 10% conversion needs about 29,000 users.
   - If the journey cannot supply that, agree leading indicators now.
4. **Spikes:**
   - A guarded-release spike: confirm the flag platform can gate on our metric source, and measure metric latency.
   - A mutation-testing spike on the pilot codebase: measure run time and CI cost.

**Weeks 2 to 13: build (estimates)**

| Item | Engineer-weeks |
|---|---|
| Study and spikes | 2 to 3 |
| Router and catalogue, 4 weeks in shadow mode | 3 to 4 |
| Decision requests, including test approval, step-up auth and 48-hour escalation | 5 to 6 |
| Ledger: in-toto, KMS signing, WORM | 3 |
| Gateway, workload identities, separation-of-duties and locked-test checks | 2 to 3 |
| Rollout policy automation (8 or more if the analysis must be built) | 4 to 5 |
| Telemetry pipeline and decision-load report | 3 to 4 |
| Outcome declaration check and scheduled read-out | 2 to 3 |
| WIP limits and flag expiry check | 2 |
| Canaries: separation of duties, guardrail rollback, reviewer injection | 1 to 2 |
| **Total** | **27 to 33**, plus mutation testing in CI (to be sized by its spike) |

The full lens agent and token broker are deferred. A thin lens (3 to 4 engineer-weeks) is built only if the study shows that preparing stakeholder material is on the critical path.

**Preconditions, signed before day 1**

- Persistent pod funding, plus a portfolio review that ranks bets and can say no.
- Internal audit has accepted the rollout policy, test-first review and the ledger as change control.
- Environments, test data and CI capacity are ready for 3x output.
- Change freezes, customer notice periods and frontline training lead times are on the pilot calendar.
- The baseline and its tier mix are frozen and published.

### Scale-out gates

| Gate | Condition to pass | Add at this gate |
|---|---|---|
| 2 to 6 pods | Hypothesis met, guardrails held | Catalogue freshness SLO; feature sunset automation; incentives tied to approved throughput and guardrails |
| 6 to 20 pods | Approver load within budget at the new volume | Cap on conditions per function; Line 2 sampling ratios; a brownfield journey |
| 20 to 50 pods | At least 2x blended on brownfield work | Dependency register and contract tests between pods; a portfolio review across pods |

### Where we still disagree

- **Pilot selection.** A decoupled, T0/T1-heavy journey flatters 3x. The result counts only alongside its tier mix, and scale-out needs a brownfield pass.
- **Amdahl.** I accept that queues shrink everywhere, not just in coding. But the study must show them shrinking; until then, 1.33x is the honest ceiling for faster coding inside today's process.
- **Outcome reads.** A guardrail, not the headline, agreed. But a feature that never gets a read is output, not velocity, so the 70% floor stays a kill criterion.

## How to start

The detailed pilot sequence is in the velocity section above. In short:

1. **Baseline (2 weeks).** Take the last 20 features shipped. For each one, count the approvals, how long each waited, and whether any approval changed the outcome. If fewer than one in five did, the organisation's own data makes the case. Also ask product managers to log a fortnight of hours spent preparing stakeholder material, since that is the time self-serve should recover.
2. **Pilot (90 days).** Choose one journey that is not a critical operation. Staff it with two pods, one Line 2 control engineer, one lawyer writing rules, and the brand system owner. Track:
   - idea-to-customer time
   - decisions per feature
   - wait per decision
   - product lead hours spent preparing stakeholder material
   - stakeholder hit rate (how often a triggered stakeholder changes the outcome)
   - planted-fault catch rate
   - change failure rate
3. **Stop or reshape the pilot at day 60** if any of these is true:
   - fewer than 30% of triggered stakeholders change anything
   - features still need five or more decisions
   - pod members cannot explain agent-written code chosen at random

## Sources

- [DORA: streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/)
- [Google: DORA 2025 report](https://blog.google/technology/developers/dora-report-2025/)
- [APRA: letter to industry on AI, April 2026](https://www.apra.gov.au/apra-letter-to-industry-on-artificial-intelligence-ai) (a financial-services regulator example)
- [Kim et al.: correlated errors in large language models](https://arxiv.org/abs/2506.07962v1)
- [CSA: prompt injection in AI code-review actions](https://labs.cloudsecurityalliance.org/research/csa-research-note-comment-control-github-prompt-injection-20/)

Timelines and the worked example are illustrative estimates, not measured results.
