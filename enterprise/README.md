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

- **Product pods** of two to three people (product lead, design engineer, product engineer), each person with their own agents, own a service end to end and run what they build. A second engineer approves code, never its author.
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
| Product engineer | Whether it works and is safe to ship; can explain any line of code | Write and test code |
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
| T1 | Layout change with no new data or money flow | Peer engineer and automated checks. Deemed approved after 48 hours, but only if no standing condition is triggered. |
| T2 | Moves money, changes a disclosure, uses data in a new way | Business risk owner, advised by Line 1 risk, plus any triggered stakeholders |
| T3 | New regulated product, critical operation, data migration | Accountable executive, advised by Line 1 risk, after Line 2 review |

Work runs on two tracks.

- **Discovery** decides whether to build. It covers a brief, a coded prototype, review by the stakeholders a change triggers, and customer sessions.
- **Delivery** builds the change properly and releases it safely. Stakeholder conditions become automated tests, agents build until the tests pass, and automated controls run on every change. The code merges with its feature flag off, then goes to a staff pilot, then 1% of customers, then everyone. The business risk owner approves each step that exposes the change to more people.

**Worked example (illustrative T2 change): automatic refunds for late deliveries.** It is T2 because it moves money and changes customer terms.

| Day | Step |
|---|---|
| 0 to 6 | Discovery: brief, prototype, four stakeholders review, six customers try it. One 20-minute meeting, to settle a brand and marketing disagreement. |
| 6 to 12 | Delivery: conditions become tests, agents build. |
| 12 | Peer approval, then merge with the flag off. The risk owner approves a staff pilot. |
| 13 to 15 | Staff pilot on real accounts. |
| 15 | The risk owner approves release to 1% of customers. |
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

## How to start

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
