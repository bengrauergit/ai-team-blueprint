# AI-Native Enterprise Delivery: Technical Solution (draft)

Part of the [enterprise extension](README.md).

**Situation.** AI agents can now build a working feature in days, and stakeholders want to ask about the work directly instead of waiting for decks.
**Complication.** Approvals have not changed. A careless AI layer would leak restricted material, blur who approved what, and lengthen the queue.
**Question.** What must be built so stakeholders self-serve safely, approvals bind to what was reviewed, and separation of duties holds when agents write code?
**Answer.** Mostly integration: an orchestrator with a token broker, lens agents with quote-matched citations, deterministic Line 2 router and controls, and an evidence ledger. No gate depends on a model call. A 90-day pilot needs about 25 to 32 engineer-weeks after three spikes.

**Status of facts.** Vendor auth, limit, deprecation and pricing details come from web research during the red-team review; confirm them against vendor documentation before a business case. Other product facts are **from memory**. Effort, latency and cost are **estimates**.

## 1. Components

```mermaid
flowchart TB
  subgraph People
    P[Product pods]
    S["Stakeholders: risk, legal, brand, product owners"]
    A[Internal audit]
  end
  subgraph Interfaces
    IDE["IDE, Figma, Jira"]
    BOT["Teams or Slack bot: questions, decision cards"]
    CON["Audit console, read-only"]
  end
  subgraph Engine["AI engine"]
    ORC["Orchestrator: who is asking, routing, logging"]
    TB["Token broker: per-user OAuth tokens"]
    GW["LLM gateway: vendor A and vendor B"]
    BA["Build and test agents (model)"]
    LA["Lens agents (model)"]
    RA["Line 2 reviewer agents (model, vendor B, read-only)"]
    RT["Risk-tier router (fixed rules)"]
    CE["Controls engine (fixed rules)"]
  end
  subgraph Records["Systems of record"]
    MCP["MCP servers: Jira, Confluence, GitHub, Figma"]
    CI["Code and CI"]
    FF["Feature flags"]
  end
  subgraph Shared["Shared services"]
    POL["Policy store: tiers, conditions, decision rights, model versions"]
    IDP["Identity provider"]
    LED["Evidence ledger, WORM"]
    QA["Q&A store, separate"]
  end
  P --> IDE --> BA
  S --> BOT --> ORC
  A --> CON --> LED
  ORC --> TB --> MCP
  ORC --> LA --> GW
  BA --> GW
  RA --> GW
  BA -- pull requests --> CI
  CI --> RT --> CE
  RT -. reads .-> POL
  CE -. reads .-> POL
  ORC -. checks .-> IDP
  CE -- attestations --> LED
  ORC -- decisions --> LED
  ORC -- questions, answers --> QA
  CI --> FF
```

Solid lines carry requests or data; dotted lines are lookups. Only the fixed-rule components and people can block or pass a change.

| Layer | Component | What it does | Type | Build or buy |
|---|---|---|---|---|
| Interfaces | Stakeholder bot | Questions, decision requests, risks | Deterministic shell | Buy: Microsoft 365 Agents SDK with Adaptive Cards, or Slack Bolt. (Bot Framework SDK support ended 31 Dec 2025; TeamsFx is deprecated.) |
| Interfaces | Audit console | Read-only ledger search | Deterministic | Saved queries on a BI tool |
| AI engine | Orchestrator | Authenticates, routes, checks permissions, logs | Deterministic code hosting model calls | LangGraph, Claude Agent SDK or Microsoft Agent Framework (from memory); Temporal for long-running decisions |
| AI engine | Token broker | Holds per-user OAuth refresh tokens; issues short-lived access tokens | Deterministic | Build on Vault or a cloud secrets manager |
| AI engine | LLM gateway | Two vendors, one endpoint; keys, quotas, residency | Deterministic | LiteLLM, Portkey, Kong AI Gateway, Azure API Management (from memory) |
| AI engine | Build and test agents | Write code and tests in the IDE | Model-based, vendor A | Buy: Claude Code, GitHub Copilot, Cursor |
| AI engine | Lens agents | Plain-English answers with quoted sources | Model-based, vendor A | Build |
| AI engine | Line 2 reviewer agents | Blind review of sampled changes | Model-based, vendor B, read-only | Build, small |
| AI engine | Risk-tier router | Sets T0 to T3 | Deterministic, Line 2 owned | Build: Rego (OPA) or Cedar rules over a path and service catalogue |
| AI engine | Controls engine | Line 2 controls and condition matching | Deterministic | OPA/Conftest, Semgrep or CodeQL, scanners; build the matcher |
| Records | MCP servers | Tool access to Jira, Confluence, GitHub, Figma | Deterministic | Atlassian Rovo MCP, GitHub remote MCP, Figma remote MCP (constraints in section 3) |
| Records | Feature flags | Dark merge, staged exposure, kill switch | Deterministic | Reuse existing; else LaunchDarkly, Unleash or Flagsmith behind OpenFeature (from memory) |
| Shared | Policy store | Conditions, decision rights, tier rules, pinned model and prompt versions | Deterministic | Git repo of Rego/Cedar and YAML, CODEOWNERS per function |
| Shared | Identity and access | Human and workload identities, entitlements | Deterministic | Existing IdP (Entra ID, Okta) |
| Shared | Evidence ledger | Decisions and change evidence, tamper-evident | Deterministic | in-toto attestations with SLSA provenance, signed by enterprise KMS or a private Rekor instance (not the public log), stored in WORM storage such as S3 Object Lock or Azure immutable blob. Amazon QLDB is retired (end of support 31 July 2025). |
| Shared | Q&A store | Questions and answers, separate from the ledger | Deterministic | Existing records platform with own retention and access control |

## 2. Key flows

Example: a change to the **auto-renewal terms** shown before a customer confirms a subscription.

### (a) Stakeholder asks a question

```mermaid
sequenceDiagram
  actor M as Marketing lead
  participant B as Teams bot
  participant O as Orchestrator
  participant T as Token broker
  participant S as MCP sources
  participant L as Lens agent
  participant Q as Q&A store
  M->>B: What changes in the auto-renewal terms?
  B->>O: Question plus user identity
  O->>O: Check group allowlist
  O->>T: User's tokens per tool
  T-->>O: Short-lived tokens (skip tools without consent)
  O->>S: Fetch tickets, pages, tests as the user
  S-->>O: Items the user may see
  O->>L: Items plus question
  L-->>O: Answer with verbatim quotes
  O->>O: Match quotes, mark unmatched as not found
  O->>Q: Store question, answer, source versions
  O-->>M: Plain-English answer with sources
```

1. A marketing lead asks in Teams: "What changes in the auto-renewal terms, and who sees it?"
2. The orchestrator identifies the user and checks their group's allowlist (section 3) for the feature's sources.
3. The token broker returns the user's own short-lived token for each SaaS they consented to. Sources without an account or consent are skipped, and the answer says so.
4. Fetches go through MCP under the user's token, so each source enforces its own permissions. In the fallback, a scoped service identity fetches and the orchestrator checks ACLs itself.
5. The lens agent answers in marketing's terms, each claim carrying a verbatim quote from a retrieved item.
6. A deterministic matcher checks each quote against the retrieved text; unmatched claims become "not found in sources". Answers never claim completeness.
7. The Q&A store keeps question, answer and source versions. The ledger keeps only their hashes.

### (b) Standing condition fires

```mermaid
sequenceDiagram
  participant PR as Pull request
  participant C as Controls engine
  participant O as Orchestrator
  participant L as Lens agent
  actor Lw as Lawyer
  participant E as Evidence ledger
  PR->>C: Change touches renewal terms
  C->>O: Condition LGL-014 fired
  O->>O: Scoped content hash plus bound test IDs
  O->>L: Summarise (optional, skipped if model down)
  O->>Lw: Decision card in Teams
  Lw->>O: Approve with condition (step-up auth at T2+)
  O->>E: Signed attestation of the decision
  O->>PR: New condition added as a bound test
  PR->>C: Later change
  C->>O: Recompute scoped hash
  O-->>Lw: Reopen only if scoped content or bound test changed
```

1. A pull request edits the auto-renewal terms. Condition `LGL-014` ("any change to renewal or cancellation terms comes to Legal") matches its scoped paths.
2. The orchestrator computes a **scoped content hash**: the hash of the files in the condition's path scope, plus the IDs and versions of the bound tests. Commit SHAs are recorded, not bound: rebase and squash change them.
3. The lens agent adds a plain-language summary, marked as a guide, not evidence. If the model is down, the request goes out without the summary.
4. The lawyer receives an Adaptive Card: approve, approve with conditions, ask, raise a risk, object, request a meeting. At T2 and above, step-up authentication is required before the action is accepted.
5. The lawyer approves with a condition: "the renewal date and cancellation route appear before the confirm button".
6. The click is authenticated attribution, not a user signature. The orchestrator signs an in-toto attestation of it: scoped hash, approver, authentication strength, condition, time.
7. The added condition becomes a bound test.
8. At merge and on every later change, CI recomputes the scoped hash. The decision reopens only if scoped content changes or a bound test changes or fails.

### (c) Code change to staged exposure

```mermaid
flowchart LR
  A["IDE agent writes change, commit trailer names engineer"] --> B["Router sets tier from catalogue, unknown paths go higher"]
  B --> C{"Controls pass? (fail closed)"}
  C -- no --> X[Blocked]
  C -- yes --> D{"Approver is not the engineer or an agent?"}
  D -- no --> X
  D -- yes --> E{"T2 or T3: decision attestations valid?"}
  E -- no --> X
  E -- yes --> F[Merge with flag off, provenance to ledger]
  F --> G[Staff]
  G -- risk owner approves --> H[1% of customers]
  H -- risk owner approves --> I[Everyone]
```

1. An engineer's IDE agent writes the change under the engineer's credentials. Commits carry an `Agent-Assisted-By:` trailer naming the engineer and agent.
2. The router looks up the changed paths in the catalogue and sets the tier. Unknown paths default to a higher tier. A reviewer agent may raise a tier, never lower it.
3. Controls run and fail closed.
4. A required custom status check reads the trailer or attestation and rejects an approval by the attributed engineer or any agent identity.
5. T2 and T3 also require valid decision attestations from flow (b).
6. Merge with the flag off; SLSA provenance goes to the ledger.
7. Each exposure step (staff, 1%, everyone) is a flag change approved by the business risk owner with step-up authentication; rollback is automatic on error-budget breach.

## 3. Permissions model

**Delegated access is per-user OAuth consent, not token exchange.** The MCP specification forbids token passthrough, and no vendor documents RFC 8693 or on-behalf-of exchange into these servers. Each stakeholder consents once per SaaS; the token broker holds refresh tokens. Vendor constraints reported by the red-team:

- **Atlassian Rovo MCP:** OAuth 2.1 consent per cloud ID, or an admin-enabled API token. Some tools are OAuth-only, some API-token-only.
- **GitHub remote MCP:** OAuth or a personal access token; not available on GitHub Enterprise Server.
- **Figma remote MCP:** OAuth with a client allowlist (unapproved clients get 403), and a cap of 600 calls per day per user on Enterprise. Figma is deferred until the allowlist spike passes.

**Fallback:** a service identity per source, scoped to pilot projects, with orchestrator-side checks mirroring source ACLs.

**Seats.** Delegated access needs every stakeholder to have an account, often a paid seat, in each tool. Fallback: people without accounts get decision requests only, no free-form Q&A.

**Labels.** Classification labels are probably near-zero on Atlassian, GitHub and Figma content, so a label ceiling cannot be relied on. Fallback: an **allowlist of spaces and projects per stakeholder group**, owned by Legal and Line 2. Legal-only spaces are not on marketing's list; marketing sees that a legal decision exists, not its content.

**Agent and human identities.**

- Server-side agents run as workload identities, excluded from CODEOWNERS and approver groups.
- IDE agents are not workload identities; they act with the developer's credentials. Attribution comes from the commit trailer, and safety from server-side controls.
- GitHub's native rules do not stop an engineer approving a pull request their agent opened. The custom check in flow (c) does, and a canary proves it by attempting that approval on a schedule.
- Line 2 reviewers use a separate vendor-B key with read-only tokens.

## 4. Security

**Prompt injection.** Diffs and tickets are untrusted. Agents that read them hold no approval rights, no secrets and no writes beyond a pull request or comment. Untrusted text is marked as data, outputs are schema-validated, and tool calls and egress are allowlisted. No gate depends on a model, so a manipulated reviewer cannot pass a control. Injection canaries run on a schedule and before any model upgrade.

**Secrets.** Vendor keys and user refresh tokens live in the gateway and token broker, backed by Vault or a cloud KMS. CI uses short-lived OIDC tokens. Secret scanning covers diffs.

**Logs.** Gateway prompt and answer logs need data classification, DLP and access control.

**Privilege and erasure.** Decisions and change evidence go to WORM storage. Q&A content, possibly privileged or personal, stays in the separate Q&A store where it can be tagged, restricted and deleted; the ledger holds only hashes.

**Residency.** Pin both vendors in-region; require minimal retention, no training on inputs, and a sub-processor list.

**Change control for the AI itself.** Model and prompt versions are pinned in the policy store. Any upgrade runs an evaluation suite, including injection canaries, and ships as a tiered change. Plan for vendor model deprecations as scheduled work.

**Third-party risk.** Assessments of both LLM vendors, the gateway, the token broker and the MCP data flows start in week 0 and may outlast the build.

## 5. Testing and verification

The repo's build loop ([`workflows/build-loop.js`](../workflows/build-loop.js)) is the pod's delivery engine. A builder writes failing checks first, then the code, and an independent tester walks the criteria, with at most 5 passes before escalating. CI ([`ci/ci.yml`](../ci/ci.yml)) is the enforcement layer.

```mermaid
flowchart LR
  C["Criteria: pod acceptance criteria plus triggered stakeholder conditions"] --> B["Build loop: builder writes failing checks, then code"]
  B --> T["Independent tester: criteria and edge cases"]
  T -- fails, pass under 5 --> B
  T -- 5 passes without success --> D[Decision request to product lead]
  T -- passes --> CI["CI reruns all checks and signs: controls, bound tests locked, fails closed"]
  CI --> L[Evidence ledger: signed CI attestation]
  P[Planted faults on a schedule] -. measure .-> T
  R[Line 2 blind sample, vendor B] -. audits .-> L
```

| Existing piece | Role in this design |
|---|---|
| `criteria` argument | The spec-as-tests list: pod acceptance criteria merged with every triggered stakeholder condition |
| Builder's failing-first checks | Become the **bound tests** that approvals attach to |
| Independent tester and `receipts` | Line 1 verification. Receipts are claims until CI reproduces them |
| 5-pass cap with `escalate` | An escalation becomes a decision request, not a stalled loop |
| `hooks/pre-commit-check.sh` | Fast local gate, a convenience rather than a control |
| `ci/ci.yml` honesty policies | The controls engine: no deleted assertions or narrowed test globs, extended to "a bound test changed" |
| `hooks/subagent-log.sh` | Source data for the planted-fault catch rate and pilot metrics |

Rules that make it hold in an enterprise:

1. **CI is the source of truth.** The loop runs under the developer's credentials, so its receipts are claims. CI reruns the checks and signs the result, and only that attestation enters the ledger.
2. **Independence is layered.** The tester is a fast Line 1 check, often on the same vendor as the builder. Line 2's blind sample on vendor B audits it.
3. **Bound tests are locked.** If an agent edits or deletes a test that an approval depends on, the approval reopens.
4. **The tester is measured.** Planted faults run on a schedule, and the catch rate is reported. A tester pass without a measured catch rate is not evidence.
5. **Not every condition is a test.** The router tags each condition as test-checkable or human-judgement. Brand tone or customer fairness goes to a decision request, so it never stalls the loop.

## 6. Minimum viable build (90-day pilot)

> **Superseded for planning purposes** by the revised build in the README's [velocity section](README.md#velocity-hypothesis-and-pilot) (27 to 33 engineer-weeks; the full lens agent and token broker are deferred, and rollout automation, telemetry and outcome checks move in). The original plan is kept below for reference.

**Weeks 0 to 2, three spikes, each with a fallback:**

```mermaid
gantt
  dateFormat  YYYY-MM-DD
  axisFormat  W%W
  title 90-day pilot (illustrative)
  section Spikes
  Identity, seats, labels       :s1, 2027-01-04, 14d
  section Build
  Lens agent and token broker   :b1, after s1, 56d
  Router and catalogue (shadow) :b2, after s1, 28d
  Decision requests             :b3, after s1, 42d
  Evidence ledger               :b4, after s1, 28d
  Gateway, identities, SoD check:b5, after s1, 35d
  Canaries                      :b6, after b5, 21d
  section In parallel
  Third-party risk assessments  :r1, 2027-01-04, 90d
```

| Spike | Pass condition | Fallback |
|---|---|---|
| Identity | Per-user OAuth through the broker works for each MCP server in the tenant | Scoped service identity plus orchestrator checks |
| Seats | Pilot stakeholders have, or can get, accounts in each tool | Decision requests only for those without |
| Labels | Usable labels exist on pilot content | Space and project allowlist per group |

| Build item | Estimate |
|---|---|
| Lens agent in Teams with token broker and quote-matched citations; Figma deferred until the allowlist spike passes | 8 to 10 weeks |
| Router plus catalogue, in shadow mode for the first 4 weeks | 3 to 4 weeks |
| Decision requests with step-up authentication and scoped-hash attestations | 5 to 6 weeks |
| Ledger: in-toto, KMS or private Rekor, WORM storage, separate Q&A store | 3 to 4 weeks |
| Gateway, workload identities, separation-of-duties check, flag approvals | 4 to 5 weeks |
| Canaries | 2 to 3 weeks |
| **Total** | **25 to 32 engineer-weeks**, excluding third-party risk assessments |

**Fake or do manually:** policy store UI, audit console (saved queries), Line 2 review (weekly manual sample), condition scoring (spreadsheet), Jira sidebar.

## 7. Non-functional requirements (estimates)

| Requirement | Target |
|---|---|
| Stakeholder answer latency | First text within 3 s; p50 under 10 s; p95 under 25 s |
| Decision request delivery | Under 1 minute from trigger, with or without the summary |
| Lens availability | 99.5% in business hours; not on any gate's path |
| Router, controls, decision checks | CI availability; fail closed; no model dependency |
| Ledger | No acknowledged write lost; daily integrity check |
| Cost per query | About USD 0.05 to 2. Multi-turn retrieval resends context each turn: one short turn on Sonnet 5 ($2/$10 per million input/output) is about $0.05; six turns over 60k tokens is about $0.80 on Sonnet 5, $2 on Opus 5 ($5/$25). Haiku 4.5 ($1/$5) suits routing. Caching cuts repeated input cost. |
| Retention | Ledger per records policy, often 7 years for change records under SOX (confirm locally); Q&A store per its own policy; vendor retention zero where available |

## 8. Open questions and risks

- **Identity spike failure** means re-implementing permissions in the orchestrator: the riskiest code in the system.
- **Catalogue accuracy.** The router is only as good as Line 2's tags; shadow mode measures this before it gates.
- **Correlated errors.** Two vendors reduce shared blind spots; they do not remove them.
- **Regulatory fit.** Whether the design satisfies SOX change management, or sector rules such as APRA CPS 230/234, is for internal audit to confirm before the pilot.
- **Third-party risk timelines** may set the real start date.
- **Source quality** limits answer quality.
- **IDE agent cost** is outside the per-query estimate.
