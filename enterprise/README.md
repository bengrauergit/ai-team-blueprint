# Enterprise: AI-Native Enterprise Delivery

The solo blueprint, extended to a large regulated enterprise. This is a working draft.

Open [`ai-native-enterprise.html`](ai-native-enterprise.html) in a browser to see the version with the org chart, the timeline and the system diagram. The technical design is in [`technical-solution.md`](technical-solution.md).

## SCQA

- **Situation.** Large enterprises ship change through a familiar model: agile squads, specialist roles, stage gates and approval boards. Risk, legal and brand review documents that product managers prepare for them.
- **Complication.** AI agents can now build a working version of a feature in days, but oversight has not changed. The same reviewers sit on the same weekly boards, and product managers still spend much of their week turning tickets and specs into decks and emails. Adding AI to today's gates makes the queue longer, and it adds new risks: correlated AI errors, prompt injection and rubber-stamping.
- **Question.** How should an enterprise organise people, agents and oversight to lift the whole delivery team's velocity and outcomes, and be safer than it is today?
- **Answer.** Redesign oversight, not just coding. Small accountable pods work with agents. Risk, legal and brand publish rules that run on every change, and risk tiers decide how many people are involved. Automated checks cover every change; human judgement is sampled by risk, so the people in risk and control spend their time on judgement. Stakeholders get immediate plain-English answers from agents instead of briefings. Every decision is logged. Target 3x for the whole delivery team, claiming 10x only within the T0/T1 slice and for experiments run, and prove it in a programme of about 26 weeks against the organisation's own baseline.

## Four operating principles

1. **People decide; agents do the work.** Every agent acts for a named person who is accountable for its output.
2. **Automate every check that can be automated, and run it on every change.** People spend their attention on judgement, exceptions and sampling.
3. **Decouple teams; do not synchronise them.** The goal is fewer dependencies between teams, not a shared timetable.
4. **Stakeholders self-serve.** Risk, legal, brand, finance and product owners can ask an agent about a feature at any moment and get an immediate, sourced answer in plain English, drawn from the live tickets, designs, code and test results. Nobody waits for the product manager, a briefing pack or a meeting slot, and each stakeholder works at their own pace. They can raise a question or a risk the moment they spot it, and it is logged and routed to the right owner. Product managers stop translating and spend that time on product decisions.

## Who is in it

- **Product pods** of two to three people (product lead, design engineer, product engineer), each person with their own agents, own a service end to end and run what they build. A person other than the builder approves the tests before build starts, and machines verify the code against those tests; human code review scales with risk tier (see the velocity section). Independence is per person: one engineer running two agents is one party.
- **Platform team:** evidence ledger, risk-tier router, agent tooling, feature flags, design system. It runs as a product, with self-serve onboarding for pods.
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
| Product engineer | Whether it works and is safe to ship; can explain any sampled piece of agent-written code | Write code against approved tests |
| Design engineer | The customer experience, built in code | Generate variants, check brand and accessibility |
| Line 1 risk | Running the risk process, first-line monitoring, advising the risk owner | Pre-assess changes against risk appetite |
| Line 2 risk | Turning risk appetite into controls; sampling and challenge | Blind review of a fixed statistical sample, on a different AI vendor |
| Product owners, marketing | P&L and commercial outcomes; standing conditions on pricing, offers and campaigns; a monthly pipeline of ranked bets | P&L and campaign views of the work |
| Legal, brand | Standing conditions, pre-approved condition templates, and the decision when one is triggered | Plain-language summaries, issue flags |

## How a change ships

A router applies fixed rules to set each change's risk tier. The rules look at what the change touches: data, money, customer-facing content, and whether it can be rolled back. They read paths tagged in a catalogue that lives in the repo, plus semantic triggers: configuration values that affect price or fees, disclosure placement, and shared libraries. Schema and data-write changes are T2 at minimum, and CI rejects new untagged paths. An AI reviewer can raise a tier but never lower it.

| Tier | Example | Who approves |
|---|---|---|
| T0 | Help-text fix, internal tool | Automatic, with evidence logged |
| T1 | Layout change with no new data or money flow | Explicit test approval by a second person, automated checks, and a random 10% human code sample plus anything the reviewer agent flags. Deemed approved after 48 hours only if no standing condition is triggered; a triggered condition re-tiers the change to T2. |
| T2 | Moves money, changes a disclosure, uses data in a new way | Business risk owner, advised by Line 1 risk, plus any triggered stakeholders |
| T3 | New regulated product, critical operation, data migration | Accountable executive, advised by Line 1 risk, after Line 2 review |

Work runs on two tracks.

- **Discovery** decides whether to build. It covers a brief, a coded prototype, review by the stakeholders a change triggers, and customer sessions.
- **Delivery** builds the change properly and releases it safely. Stakeholder conditions become automated tests, agents build until the tests pass, and automated controls run on every change. The code merges with its feature flag off, then goes to a staff pilot, then 1% of customers, then everyone. How exposure is approved depends on the tier: a rollout policy approved once for T0 and T1, one approval per change for T2, and each step for T3 (see the velocity section).

**Worked example (illustrative T2 change): automatic refunds for late deliveries.** It is T2 because it moves money and changes customer terms.

| Day | Step |
|---|---|
| 0 to 6 | Discovery: brief, prototype, four stakeholders review, six customers try it. One 20-minute meeting, to settle a brand and marketing disagreement. The terms are locked here, so any customer notice clock starts now. |
| 6 to 12 | Delivery: conditions become tests, agents build. |
| 12 | Tests pass and CI signs, then merge with the flag off. The risk owner approves the rollout plan, with its stop conditions. |
| 13 to 15 | Staff pilot on real accounts. |
| 15 | Guardrails held, so the rollout promotes automatically to 1% of customers. |
| 16 to 20 | Rollout to everyone, new customers first if the notice period has not yet run. |

This is about three weeks from idea to customers, and it holds only because the notice clock starts in discovery or the change reaches new customers first. That figure and today's baseline are both estimates, so measure your own lead time before quoting either.

## How stakeholders take part

**Self-serve, not translated.** A stakeholder can ask "what does this feature do, who does it affect, and what could go wrong?" at any point and get a full plain-English answer straight away. Product leads no longer write decks, briefing documents or summary emails to explain the work.

- The agent reads the same tickets, designs, code and test results the pod uses, and answers in the stakeholder's terms: P&L, risk, legal or brand.
- Every answer links to its source.
- Access is read-only and limited to what each stakeholder is entitled to see.

The product lead's time goes to decisions and escalations, not translation.

Stakeholders register **standing conditions** once, for example "any change to fee disclosures comes to me". After that they see only the work that triggers one of their conditions. Legal and other functions publish **pre-approved condition templates**, each with a named approver per test type, so common conditions become tests without a fresh review.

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
| AI engine | An orchestrator that checks who is asking and routes the request. Model-based agents from two vendors: builder, test author, stakeholder lens, and a second-vendor reviewer. Fixed-rule components: risk-tier router, controls engine. |
| Systems of record | Code and CI, Jira and Confluence, Figma and the design system, test results, feature flags |
| Shared services | Policy store (risk appetite, standing conditions, decision rights, and settings such as pod shape, tiers, review depth and sample rates), identity and access, evidence ledger |

- **AI explains, people decide, rules enforce.** No agent can approve a change or lower its risk tier, and no gate depends on a model call. The reviewer agent can only add scrutiny; if it times out, the change goes to the human sample.
- **Answers respect existing access.** The agent reads through each person's own permissions and quotes a source for every claim. If it cannot find a source, it says so.
- **Approvals are bound to what was seen.** Each decision is signed evidence tied to the part of the change it covers, and it reopens automatically if that part changes.
- **Two independent checks.** A second-vendor reviewer agent checks every change automatically. Line 2's blind review is separate and runs on a fixed statistical sample.
- **Mostly integration.** The new build is the decision workflow, the router, the evidence store and the rollout automation: about 28 to 34 engineer-weeks for the pilot, including the durability controls (estimate), plus vendor risk assessments.
- **Hardest part deferred.** Connecting each person's access across tools is harder than the AI, so the full stakeholder lens waits until the pilot shows translation is on the critical path. A thin lens is the fallback.
- **Durability built in.** Controls can be replayed over the ledger history; new dependencies must be on an allowlist, because models invent package names; model upgrades roll out one pod at a time; and a regulatory fallback mode restores full human code review if a regulator mandates it.

## Where it goes wrong

| Risk | Countermeasure |
|---|---|
| Consultation creep | Score conditions quarterly and retire low scorers |
| Rubber-stamping | Plant known faults and publish who catches them |
| Correlated AI errors | A second-vendor reviewer on every change, a blind Line 2 sample, and human sampling. This reduces the risk; it does not remove it. |
| Prompt injection | Reviewer agents hold no approval rights and no secrets, deterministic controls back them up, and injection canaries are tested |
| Gaming the metric | Pre-register outcome metrics with a minimum detectable effect, set a size floor so trivial T0 items do not count as features, and track router overrides |
| Coupling and funding | Pilot on a journey already separate from core systems, and agree product funding first |
| Poor source material | Self-serve answers are only as clear as the tickets and designs beneath them, so product leads must keep those records clean |

The model is designed to operate within existing change-management controls, for example SOX, and sector rules such as APRA CPS 230 and CPS 234 in financial services. Confirm this with internal audit before the pilot starts.

## Velocity hypothesis and pilot

### What "velocity" means here

Velocity is how fast the **whole delivery team** gets approved features live and supported for customers.

| Measure | Definition | Role |
|---|---|---|
| **Approved features live and supported, per whole-team FTE per month** | A customer-visible capability above a size floor, with its own acceptance criteria and a pre-registered outcome metric, approved at its tier, released to 100% of its audience, frontline enabled and support ready. The FTE denominator includes the allocated share of platform, control plane, product owners, design and support. | Headline |
| Lead time, idea to live and supported | p50 and p85, by tier. Internal and external time split for T3. | Flow |
| Hours per feature, by function | No function's hours may rise | Guardrail |
| Tier mix and router overrides | Actual share at T0 to T3; how often a tier was raised or challenged | Makes slicing visible |
| Absolute weeks saved | Baseline lead time minus new lead time, summed over features | Plain-language result |
| Approved changes shipped | Merged changes that reached 100% exposure, all tiers | Engineering health |
| WIP | Features in progress per pod, by stage | Flow |

Report every measure per tier, alongside the actual tier mix.

**Anti-slicing rule.** The blended number is calculated at the **baseline tier mix**, so splitting one T2 feature into five T0 features does not raise it. The baseline tiers the full two-quarter population of features in the pilot journey by hand, using the same feature definition.

**Little's law.** Lead time equals WIP divided by throughput. At 3x throughput, a WIP cap at 1.2x baseline gives lead time at 0.4x baseline; at 1.5x WIP lead time only halves. Agents make it cheap to start work, so WIP limits are required and are set from the baseline.

### Tiered targets (estimates)

| Tier | Lead-time gain | Throughput target |
|---|---|---|
| T0 | 5 to 20x | 10x |
| T1 | 2 to 4x | 3 to 5x |
| T2 | 1.3 to 2x | 1.5 to 2x |
| T3 | 1.3 to 2x | 2 to 3x less effort per change, with more assurance: more rehearsals and reconciliation coverage |
| **Whole team, at baseline mix** | At least 50% shorter | **3x** |

10x is claimed only within the T0/T1 slice and for experiments run, never for the whole team.

**Tier-mix arithmetic.** Weighting tier gains (T0 10x, T1 4x, T2 1.75x, T3 1.3x) by the baseline share of features:

| Mix (T0/T1/T2/T3) | Blended |
|---|---|
| 15/35/40/10 | About 3.7x or more |
| 5/25/50/20 | About 2.6x |

This weighted average assumes each tier's capacity scales on its own. If the tiers compete for the same people, the effort-weighted figures are lower, about 2.5x and 2x, so report both. Check the real mix in week 1.

### Hypothesis

> In one decoupled, non-critical journey, the whole delivery team will ship at least **3x approved features live and supported per whole-team FTE per month** over a 90-day measured run. This is measured at the baseline tier mix and compared with the journey's last two quarters. Over the same period, p50 lead time to live and supported falls by at least 50%, no function's hours per feature rise, WIP stays within its cap, and all guardrails hold.

**Guardrails**

- **Customer harm at T2 and above:** count incidents. Allow zero severity-1 and no more severity-2 than the baseline count.
- **Rework:** changes reverted or reopened within 14 days, no more than 1.5x the baseline count.
- **Change failure rate:** report it, but judge it over 6 months. Around 100 changes is too few to separate a 2-point move from noise.
- **Approver load:**
  - p85 decision wait of 1 business day or less.
  - No approver over budget two weeks running.
  - Planted-fault catch rate at 3x load no more than 10 points below the rate at 1x.
- **Outcome-read share:** at least 70% of shipped features get a powered read against their pre-registered metric, or a logged "not readable: extend or kill" decision, within 30 days. Report the win rate but do not target it; it is often around 10%.

**Kill or reshape (the only set of kill criteria)**

- **At day 45 of the run:**
  - throughput is below 1.5x
  - outcome-read share is below 50%
  - WIP is above 1.5x baseline
- **At day 60:**
  - fewer than 30% of triggered stakeholders change anything
  - features still need five or more decisions
- **At day 90:** whole-team throughput is below 2x.
- **At any time:**
  - a severity-1 harm at T2 or above
  - approver p85 wait over 2 business days for two weeks
  - catch rate falling under load
  - any function's hours per feature rising for a month
  - pod members cannot explain randomly sampled agent-written code

### Approval routing by tier

| Tier | Approval | Promotion to 100% |
|---|---|---|
| T0, T1 | Rollout policy approved once per journey by the business risk owner | Automatic, gated on minimum sample size per stage. A breach or a missing metric pauses the rollout (fail closed). |
| T2 | One approval per change, on a rollout plan with stop conditions | Automatic unless a guardrail or another signal trips, such as complaints, disclosure checks or money reconciliation |
| T3 | Approval at each step | Manual |

At T2 a human approval stays on each change because fast reliability guardrails miss slow harms: mis-disclosure, pricing errors, unsuitable sales. Internal audit must accept a pre-approved policy as change control.

### Review the spec and tests, not the code

Once pull requests triple, human code review becomes the scarcest capacity in the pod. The answer is to move human independence from the code to the intent.

**Before build starts:**
- A separate test-author agent drafts the acceptance tests and stakeholder-condition tests, working for a human other than the builder.
- That human approves them explicitly. Test approval is never deemed by silence.
- That approval is the independent oracle. It keeps separation of duties on what the change must do.

**Machines then verify the code:**
- The tests are locked, and the builder cannot edit them.
- Mutation testing shows the tests actually catch faults.
- Property-based and contract tests are used where they fit.
- A second-vendor reviewer agent runs on every change as an automated check. It can only add scrutiny.
- The controls engine runs on every change.

| Tier | Human code review |
|---|---|
| T0 | None |
| T1 | None routinely. A random 10% sample, chosen independently of the reviewer agent, plus everything it flags or times out on. |
| T2 | The actual diff of the risky scoped paths. A summary is only a guide. |
| T3 | Full review |

**Main risk: agents gaming the tests (reward hacking).** An agent can pass tests without meeting the intent. Two mitigations:
- **Independent test authorship.** Neither the builder nor the person the builder works for writes the tests its approval depends on.
- **A mutation-score threshold on changed code.** The figure is set from the baseline; 80% is an estimate. Below it, the change blocks.

Planted faults measure the whole verification stack, not just the tester, and the catch rate is published per tier. Internal audit must confirm that test approval plus machine verification satisfies change-control segregation of duties. If a regulator mandates human code review, the regulatory fallback mode switches every tier to full review.

### Speeding up T3 approvals

T3 work is slow mainly because it waits, not because it is examined. Remove the waiting, not the thinking.

- **Committees.** One joint forum instead of a serial chain of 4 to 7. Conditional approval at concept stage. Board-approved risk envelopes per product class. Asynchronous decisions with a consent agenda and written resolutions. A higher meeting cadence for T3.
- **Regulator.** Early "no surprises" engagement, run in parallel with the build. Legal triage of notification versus approval. Comfort agreed once per product class. Complete submission packs assembled by agents. Sandboxes where they exist. Later, read-only supervisor access to the ledger.
- **Notice periods.** Lock terms in discovery and start the clock then. New customers first. Ship favourable changes immediately. Opt-in for existing customers. Digital notice and e-consent. Pre-approved notice templates.

Pilot the joint forum, parallel regulator engagement and early notice first. Speculation: a 9-month T3 change could take 4 to 5. The legal points vary by jurisdiction, so confirm each with counsel.

### Other mechanisms to add

- **WIP limits:** a cap per pod and stage set from the baseline, for example 1.2x baseline WIP, enforced by a Jira automation rule on transitions.
- **Decision-load budgets:** a weekly report of requests, waits and breaches, aggregated by role where works-council rules require it. Going over budget forces a response: retire a condition, delegate it, or add capacity.
- **48-hour decision deadline:**
  - At T1, a breach counts as approval only when no standing condition is triggered.
  - At T2 and above, a breach escalates and never counts as approval.
  - Test approval is always explicit.
- **Flag expiry from day 1:** CI rejects flags without an owner and an expiry date. Kill switches are exempt.
- **Whole-team enablement:**
  - Support enablement and frontline training are tiered the same way approvals are.
  - Agents draft support material from the approved tests.
  - Line 2 samples a fixed statistical sample size, not a proportional share.
  - Product owners run a monthly bet pipeline.
  - Incentives and risk-owner scorecards, tied to approved throughput and guardrails, start on day 1.

### Pilot sequence

The programme runs about 26 weeks: about 2 to 6 weeks of tests before each part of the build, about 11 weeks of build, then a 90-day measured run.

**Week 0: paper walkthrough.** Internal audit walks 5 past changes through the new routing on paper. No build.

**Weeks 0 to 2: test the riskiest assumptions**

1. **Value-stream study** (1.5 to 2 engineer-weeks). Tier the full two-quarter population by hand. Record stage timestamps from idea to live and supported, including frontline enabled and support ready; log each function's hours per feature; split internal from external lead time. This sets the baseline and the tier mix.
2. **Shadow routing.** Route 50 past changes through the router rules. Zero under-tiering into T2 or above is allowed.
3. **Wizard-of-Oz approver test** (about 1.5 FTE, no engineering).
   - For two weeks, approvers receive 3x their usual volume as hand-written packets, including test-approval packets, because that is the new human gate.
   - Plant enough faults to detect a 10-point drop in catch rate, or widen that guardrail.
   - Measure waits and catch rate at 1x against 3x.
4. **Map the T3 approval chain**, with each step's wait.
5. **Bets and traffic check.** Count the credible, ranked bets.
   - A clean read of a 1-point lift on 10% conversion needs about 29,000 users.
   - If the journey cannot supply that, agree leading indicators now.
6. **Spikes:** a guarded-release spike (can the flag platform gate on our metric source, and how late are the metrics?) and a mutation-testing spike (run time and CI cost).

**Weeks 2 to 6: replay.** Replay the last 20 escaped defects through the test-first stack. The test-first review items wait for this result; tier-independent items such as the ledger and gateway start in week 2.

**Weeks 2 to 13: build (estimates)**

| Item | Engineer-weeks |
|---|---|
| Study, spikes and shadow routing | 2 to 3 |
| Router: catalogue tags in the repo, semantic triggers, dependency allowlist, 4 weeks in shadow mode | 3 to 3.5 |
| Decision requests, including test approval, step-up auth and 48-hour escalation | 5 to 6 |
| Ledger: in-toto, KMS signing, WORM, replayable controls | 4 to 4.5 |
| Gateway and identities: separation-of-duties and locked-test checks, per-pod budgets, reviewer fallback, staged model upgrades | 2.5 to 3.5 |
| Rollout policy automation (8 or more if the analysis must be built) | 4 to 5 |
| Telemetry: weekly raw export and decision-load report | 2 |
| Outcome declaration check; read-outs scheduled by hand | 1 |
| WIP limits and flag expiry check | 1 |
| Incremental mutation testing and flaky-test quarantine | 1.5 to 2 |
| Daily planted-fault replay per model version, merge queue and break-glass path | 2 to 2.5 |
| **Total** | **28 to 34**, including about 8 to 10 of durability controls |

The full lens agent and token broker are deferred. A thin lens (3 to 4 engineer-weeks) is built only if the study shows that preparing stakeholder material is on the critical path.

**Weeks 13 to 26: the 90-day measured run.** Run a second cohort on shared control-plane staff in parallel, so approver load is measured where people serve more than one journey.

**Preconditions, signed before the run**

- Persistent pod funding, plus a portfolio review that ranks bets and can say no.
- Internal audit has accepted the rollout policy, test-first review and the ledger as change control.
- Environments, test data and CI capacity are ready for 3x output.
- Change freezes, customer notice periods and frontline training lead times are on the pilot calendar.
- The baseline and its tier mix are frozen and published.

### Scale-out gates

| Gate | Condition to pass | Add at this gate |
|---|---|---|
| 2 to 6 pods | Hypothesis met, guardrails held | Catalogue freshness SLO; feature sunset automation; flag-cleanup agent; ephemeral environments per pull request |
| 6 to 20 pods | Approver load within budget at the new volume | Cap on conditions per function; a brownfield journey |
| 20 to 50 pods | At least 2x for the whole team on brownfield work | Dependency register and contract tests between pods; a portfolio review across pods |

Settings such as pod shape, tiers, review depth and sample rates are parameters in the policy store, reviewed quarterly, not fixed design.

### Where we still disagree

- **Pilot selection.** A decoupled, T0/T1-heavy journey flatters 3x. The result counts only alongside its tier mix, and scale-out needs a brownfield pass.
- **Amdahl.** I accept that queues shrink everywhere, not just in coding. But the study must show them shrinking; until then, 1.33x is the honest ceiling for faster coding inside today's process.
- **Outcome reads.** A guardrail, not the headline, agreed. But a feature that never gets a read is output, not velocity, so the 70% floor stays a kill criterion.

## How to start

The full sequence and the kill criteria are in the [velocity section](#velocity-hypothesis-and-pilot). In short:

1. **Baseline (2 weeks).** Tier the full two-quarter population of features. For each one, count the approvals, how long each waited, whether any approval changed the outcome, and each function's hours. If fewer than one in five approvals changed anything, the organisation's own data makes the case.
2. **Test before building (2 to 6 weeks).** Audit walkthrough, shadow routing, the approver test at 3x load, and the escaped-defect replay.
3. **Build (about 11 weeks)**, then a **90-day measured run** in one journey that is not a critical operation. Staff it with two pods, one Line 2 control engineer, one lawyer writing rules, and the brand system owner. Stop or reshape it against the single set of kill criteria above.

## Sources

- [DORA: streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/)
- [Google: DORA 2025 report](https://blog.google/technology/developers/dora-report-2025/)
- [APRA: letter to industry on AI, April 2026](https://www.apra.gov.au/apra-letter-to-industry-on-artificial-intelligence-ai) (a financial-services regulator example)
- [Kim et al.: correlated errors in large language models](https://arxiv.org/abs/2506.07962v1)
- [CSA: prompt injection in AI code-review actions](https://labs.cloudsecurityalliance.org/research/csa-research-note-comment-control-github-prompt-injection-20/)

Timelines and the worked example are illustrative estimates, not measured results.
