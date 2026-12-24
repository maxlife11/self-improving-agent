# From T3 Code sessions to a paid, improving service

**Research and deployment proposal · December 24, 2026** · [Marblism, ChatGPT and Grok integrations](MARBLISM_INTEGRATION.md) · [Original revenue research](AI_BOT_REVENUE_AUTOMATION.md)

**Start with one paying customer, one recurring deliverable and one independently verifiable result.** Use T3 Code to queue work, run the chosen agents and show a human what needs a decision. Give Hermes the job of applying reviewed procedures and proposing improvements. Give a coding provider a temporary worktree. Keep checkout, customer eligibility, delivery receipts and spending controls in services the agents cannot change.

**What can run on its own?** Once the owner approves a fixed offer and operating rules, a hosted checkout can sell and renew it. A dispatcher can verify eligibility, run recurring checks, compile evidence, draft changes, calculate actual margin and flag patterns. The existing charter reserves publication, outreach and financial decisions for review. New customers, difficult cases and improving the rules still require judgment. This design targets unattended routine work with explicit exceptions.

The proposed first offer is **managed website maintenance for small agencies with Git-backed sites**. Detect broken internal links, prepare a reviewed fix and verify the deployed result. A second option is [client-owned inbound lead handling with Marblism](MARBLISM_INTEGRATION.md#where-the-revenue-could-come-from). Choose that first if missed inquiries are already documented and repository access is unavailable.

Jump to [deployment](#a-small-deployment-that-can-grow) · [paid workflow](#a-paid-workflow-from-demand-to-renewal) · [unit economics](#economics-for-the-first-paying-account) · [learning loop](#how-the-agent-can-improve-over-time) · [first 30 days](#first-30-days-if-approved)

## Current implementation status

The [reviewed baseline](https://github.com/maxlife11/self-improving-agent/tree/e1c22eae99281fbb8109e83c06349d4ad8c852f2) contains architecture, a [learning procedure](SKILL.md), templates, reminder hooks and a [Chief of Staff charter](configs/chief_of_staff.yaml). It describes [Mission Control and the Board](MISSION_CONTROL_BOARD.md). A business runtime connecting these components, processing payments and deploying improved skills is still work to build. This report adds design and decision criteria only. No paid work, service, integration, tests or experiment was run.

[The T3 Code guide](https://t3.codes/docs) describes a control plane for existing agent harnesses. The server lives with the project and installed providers. Desktop, web and phone clients operate that host. [T3's terms](https://t3.codes/terms-of-service) describe internal business use and currently no general T3 subscription fee, subject to feature exceptions. Provider plans, inference, host, storage, data sources and review labor remain separate costs. Sell the service outcome and keep T3 internal.

## Choose the simplest operating mode

| Option | Good use | Limitation and decision |
|---|---|---|
| [Hermes scheduled job](https://hermesagent.com/docs/user-guide/features/cron) alone | A script identifies anomalies and sends an internal digest. A script-only task can avoid model cost. | Best baseline if one worker and one review queue suffice. |
| [T3 scheduled task](https://t3.codes/docs/project-settings) | A timer or webhook starts one prompt in a new, continuing or fresh session. | Use for a low-risk internal brief. A thread does not establish payment or delivery. |
| [T3 Workflows](https://t3.codes/docs/workflows) + Hermes + one coding provider | Coordinate typed results, deterministic checks, waits for approval, reviewable diffs and resumption after a restart. | **Recommended for a supervised pilot.** Labs feature. Pin a version, control changes and keep an independent backlog. |
| External job service with T3 as the workbench | An application owns orders, queues, leases, retries, entitlements and customer-visible status. T3 handles exceptions, development and review. | Move scheduling here if missed deadlines, tenant isolation, availability or audit needs exceed the lab host. Migrate one trigger at a time. |
| Managed business tools | [Marblism](MARBLISM_INTEGRATION.md) for native business channels or [Grok Bot routines](https://docs.grok.com/grok-bot/routine-triggers) for cross-app operations. | Worth adding for a measured gap. Disable overlapping schedules, follow-ups and write paths. |

### One operating model for the existing architecture

```mermaid
flowchart TD
  A["Paid order or due renewal"] --> B["Verify eligibility and reserve budget"]
  B --> C["Private job ledger"]
  C --> D["T3 workflow"]
  D --> E["Hermes triage"]
  E --> F["Coding agent in a worktree"]
  E --> G["No change or ambiguous case"]
  F --> H["Independent checks and review"]
  G --> H
  H -->|Approved| I["Restricted delivery service"]
  H -->|Hold| J["Operator queue"]
  I --> K["Receipt and verified outcome"]
  K --> C
  K --> L["Offline skill evaluation"]
  L -->|Reviewed release| E
```

- **Mission Control.** Start with the T3 project, workflow runs, questions and diffs. Add a small private order ledger for facts that must survive replacement of any agent. Keep one scheduler per job and one actor authorized to make each external change.
- **OpenMinis.** Its [on-device workspace and portable skills](https://github.com/OpenMinis/OpenMinis/blob/91901db77349579890c2449d607a19e93caf5274/README.md) suit offline intake and local notes. Initially move a redacted brief manually. Use the [T3 mobile client](https://t3.codes/) for live review. A native OpenMinis-to-T3 bridge was not established in this review.
- **Hermes.** Operates within a narrow profile, recalls approved procedures and proposes findings with evidence. A fresh session per tenant and job bounds stale context. It never decides whether a customer has paid.
- **Grok Build or Codex.** Choose one provider per change. Work in an isolated branch. [T3 delegation](https://t3.codes/docs/subagents) can call a different provider under the parent's permission ceiling. Bring in a second reviewer only where it measurably reduces defects.
- **ChatGPT and Grok Bot.** Optional operators. Use ChatGPT for comparing redacted proposals, or Grok Bot for one monitored exception queue. The [integration memo](MARBLISM_INTEGRATION.md#how-the-products-fit-together) separates connecting to T3 from connecting to Marblism.
- **Board.** Assign the six roles to evidence checks. Challenge asks whether the customer will pay. Audit matches orders to receipts. Optimize measures time and cost. Scale checks capacity and renewals. Security can veto excess permissions. Quality can veto unsupported fixes. These checks do not require six paid model calls.

## A small deployment that can grow

1. **Keep an authorized host online.** Use a dedicated, patched account with backups and a separate test environment. T3's [background service](https://t3.codes/docs/background-service) can start the host server. Confirm it survives logout and reboot on the chosen OS. The phone controls the host. It cannot keep a sleeping host running.
2. **Reduce access before the first thread.** [T3 new threads default to Full access](https://t3.codes/docs/permission-modes). Select Supervised, cap modes and pin executables in [managed policy](https://t3.codes/docs/managed-policy). Use `runtimeMode: "approval-required"` for new workflow threads. [ACP](https://t3.codes/docs/providers-acp) can approve requests automatically in Auto and Full access. Put agent processes in a restricted OS account or container without deployment credentials. Treat pages, emails, repository text and tool replies as untrusted data. None can authorize access, select a new recipient or override spending limits. A Git worktree separates edits but shares the host's authority unless separately constrained.
3. **Connect a clean Hermes agent.** For a future lab, the [profile guide](https://hermesagent.com/docs/user-guide/profiles) documents `--no-credentials` to avoid inheriting keys and shared logins. Configure only a capped inference account. In T3's local Agent Client Protocol (ACP) provider form select the Hermes executable with literal argument rows `--profile`, `revenue-lab`, `acp`. Run the corresponding `hermes --profile revenue-lab acp --check` as a dependency check before a harmless interactive task. Confirm the actual model and cost against the provider. A [closed picker issue](https://github.com/pingdotgg/t3code/issues/17260) illustrates why to verify the effective configuration.
4. **Control both tool paths.** The [Hermes ACP gateway](https://hermesagent.com/docs/user-guide/features/acp) owns execution. Limit `platform_toolsets.acp`, disable unused plugins and check gateway-configured Model Context Protocol (MCP) servers. Separately inspect [T3-supplied servers](https://t3.codes/docs/tools) on new sessions. The project working directory and a friendly label in a model picker provide no tenant boundary. Validate denied actions, effective tools, credentials and session recovery after a restart.
5. **Route inference once.** Start with the [native OpenRouter provider in Hermes](https://hermesagent.com/docs/integrations/providers). [Ori](https://openrouter.ai/docs/guides/ori/harness) documents `ori hermes` as another route. Validate ACP standard I/O, gateway credentials, model selection and receipts separately before wrapping an ACP launch with Ori. [OpenRouter guardrails](https://openrouter.ai/docs/guides/features/guardrails) can limit keys, models and spending. Include BYOK explicitly if applicable. Independent provider plans and Marblism hours need separate controls.
6. **Only then add orchestration.** Enable Workflows in Settings → Labs on the test server. T3 watches `~/.t3/workflows/` for TypeScript definitions. Keep reviewed versions in source control and deploy them through a separate operator identity. Agent-edited files must never be hot-loaded as trusted workflow code. Protect the host, job database, workflow definitions, prices and approval rules from agent writes.

Reviewed implementation anchors • [T3 v0.1.17 release](https://github.com/pingdotgg/t3code/releases/tag/v0.1.17) · [workflow authoring semantics](https://github.com/pingdotgg/t3code/blob/7d83e0cad934e53da313b1e4e410695d9706669d/skills/t3-workflows/SKILL.md) · [provider defaults](https://github.com/pingdotgg/t3code/blob/7d83e0cad934e53da313b1e4e410695d9706669d/apps/server/src/workflows/WorkflowAgentThreads.ts#L245) · [workflow runtime](https://github.com/pingdotgg/t3code/blob/7d83e0cad934e53da313b1e4e410695d9706669d/apps/server/src/workflows/WorkflowRuntime.ts) · [Hermes gateway entry](https://github.com/NousResearch/hermes-agent/blob/064c0c9df2d1df27a813b5978bcd11fd757dcb2d/acp_adapter/entry.py#L206)

Compatibility across these moving projects is a hypothesis until a specific installation passes the checks below.

## A paid workflow from demand to renewal

**Buyer and offer.** Ask an agency maintaining several static or documentation sites to nominate one authorized repository. Test $149/month for four checks of up to 250 in-scope public pages each, up to two reviewed repair packs per billing period, a report even when nothing broke, and post-deploy verification when changes ship. Exclude redesign, private pages, security testing, rankings guarantees and production credentials. Cap revisions in the agreement. The operator owns delivery and the client approves deployment.

**Why a buyer might decline.** [BulkAudits](https://www.bulkaudits.com/) advertises $29/month for three sites, 20 full audits and five repair PRs. [Another tool](https://youroptimiser.com/github-seo) also offers GitHub-oriented SEO work. Detection and a pull request alone are weak differentiation. The $120 premium over the first tool needs to save a buyer three hours monthly at $40/hour or recover comparable value, even before adjusting for the competitor's larger allowance. Offer the buyer human triage, follow-through with maintainers, verification after deployment and a client-ready evidence trail. If buyers want only a scan, use a commodity tool or drop the offer.

**Acquire demand without autonomous spam.** Start with five permissioned conversations with agencies, one sample using a site the operator controls, and one clear scope and price. Record eligible prospects, demos, paid starts, acquisition effort and why people decline. An approved landing page and a preconfigured [subscription payment link](https://docs.stripe.com/payment-links) can accept inbound demand continuously. Require customer authorization for the site and repository independently of payment. With no paid pilot after five relevant demos, revisit the buyer, problem or price before adding tools. This is a discovery checkpoint, not a statistical claim.

### State and authority

| Stage | Who acts | Required evidence and failure path |
|---|---|---|
| 1. Accept order | Checkout provider and a small verified receiver | Validate signature on the original request body, identify the expected account, price and currency, store each event once, then acknowledge. Retrieve the authoritative invoice and subscription. A success page is insufficient. |
| 2. Create entitlement | Deterministic order service | Check paid amount, period, active subscription, verified tenant, site scope and remaining allowance. Handle zero-value invoices, disputes and cancellation separately. Never create another job from a duplicate event. |
| 3. Schedule work | One scheduler and a reconciler | Enumerate due jobs from the ledger, reserve cost and atomically claim one lease per tenant, site, billing period and check number. Recover missed work on startup. An expired lease requires reconciliation before retry. |
| 4. Collect evidence | Restricted checker | Read only approved URLs and a fixed repository revision. Stay on authorized hosts, limit pages and retries, avoid forms and private destinations. Confirm the break with a second observation. Rate limits, intermittent errors or unknown routes go to review. |
| 5. Propose a fix | Hermes, then one coding agent if needed | Return the source path, old target, candidate, evidence references, reason and uncertainty. For unclear replacements, abstain. For an unchanged site, prepare a verified no-change report. |
| 6. Check independently | Deterministic verifier plus a reviewer | Require approved path scope, unchanged base revision, passing build, working target, no unrelated edits and reviewed meaning. A working URL can still be the wrong destination. No untrusted project code runs alongside secrets. |
| 7. Deliver | Authorized human or narrowly scoped adapter after approval | Bind approval to the tenant, recipient, artifact digest, action and expiry. Recheck permission and payment state. Record the external PR or report identifier. The customer controls merge and deployment. |
| 8. Verify and learn | Independent checker, then Hermes | Recheck the deployed URL. Track unmerged, deployed, verified and reopened separately. Record reviewer corrections, cash collected, refunds, variable costs and renewal against the original job. |

Payment references • [subscription webhooks](https://docs.stripe.com/billing/subscriptions/webhooks) · [signature verification, retries, ordering and duplicates](https://docs.stripe.com/webhooks) · [request idempotency](https://docs.stripe.com/api/idempotent_requests) · [protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

### Make replays safe

T3 stores completed steps. After a pause the workflow body can run again, and a crash during a step can repeat its external effect. A [workflow start key](https://github.com/pingdotgg/t3code/blob/7d83e0cad934e53da313b1e4e410695d9706669d/skills/t3-workflows/SKILL.md#triggers) deduplicates a run across workflow versions. It cannot, by itself, prevent a second email or invoice.

- Keep a private **event table** keyed by source and event ID, with unique business records for provider, invoice and period. Events can arrive late or twice under different IDs. Re-read authoritative state before changing eligibility. Treat an advance payment, a renewal and a refund as distinct cash movements. Never count one monthly invoice four times because it triggered four checks.
- Use a stable **job key** such as `tenant7/site4/2026-12/check2` and an explicit definition version. Store the authorized scope, current lease, budget, run/thread IDs, model, skill revision, evidence pointers, exceptions and receipts. Keep customer identifiers opaque outside the ledger.
- Write each approved **intent** and its state change in the same database transaction. An outbox worker owns external calls. Use a stable per-action idempotency key where supported. After a timeout with an unknown result, look up the provider's record. If the result remains unclear, hold for a person. A changed artifact invalidates approval. Check the existing action before creating a replacement.
- Reconcile paid-but-unserved orders, incomplete handoffs and refunded jobs against independent records. A cancellation at period end can preserve paid access through its expiry. Stop new actions on lost authorization. Refunds, credits and pricing changes stay with the operator.

**Concrete replay example**

A December payment notification arrives twice. The receiver records one invoice, four checks and one monthly fee. Check two opens a PR, then the connection drops before the receipt is recorded. On restart, find the existing PR by repository, branch and job marker, match the approved commit and save its ID. An ambiguous match remains in the review queue. This is the acceptance criterion for a future exercise.

### Translate the stages to T3 Workflows

| Primitive | Proposed use | Important edge case |
|---|---|---|
| `every` or `daily` | Wake a deterministic dispatcher to query the backlog. | Interval ticks can coalesce after downtime. A daily tick more than ten minutes late is skipped. Issue/PR-open triggers start from new events. Reconcile independently. |
| `step` and `within` | Wrap reads and effects in uniquely named steps. Limit per-site concurrency to one and enforce a database lease across workers. | Keep external I/O and clocks out of the replayed body. Do not hold a scarce worker slot during a long human wait. |
| `agent` with `returns` | Require structured evidence and a disposition of repair, hold or no change. Use a worktree from a validated remote base. | Check whether the actual provider can call `t3_submit_output`. Set idle grace and an overall timeout. Hold invalid results or use a validated adapter. Free text cannot approve a write. |
| `ask` | Present evidence, destination and exact diff to the operator. | Missing, expired, withdrawn or negative answers stop delivery. A prior approval lapses after a change. |
| `step` plus delivery adapter | Dispatch only an approved intent and record a receipt. | A killed agent can retry. A timeout can require manual intervention. Agents have no independent send, merge or billing tool. |

Source details • [authoring guide](https://github.com/pingdotgg/t3code/blob/7d83e0cad934e53da313b1e4e410695d9706669d/skills/t3-workflows/SKILL.md) · [submission handling](https://github.com/pingdotgg/t3code/blob/7d83e0cad934e53da313b1e4e410695d9706669d/apps/server/src/workflows/workflowAgent.ts#L418) · [workflow store](https://github.com/pingdotgg/t3code/blob/7d83e0cad934e53da313b1e4e410695d9706669d/apps/server/src/workflows/WorkflowStore.ts) · [CLI](https://t3.codes/docs/cli)

A future dispatcher could call `t3 workflow start site-care --input '{"job":"tenant7/site4/2026-12/check2"}' --key tenant7/site4/2026-12/check2` after defining that workflow. It is an example interface. The repository does not install `site-care`. Use `t3 workflow questions` for waiting decisions and `t3 workflow list --status paused` for failures. Inspect `show` before `resume`. Keep old workflow definitions available while runs remain. The emergency stop must also block the external dispatcher and revoke any live sender. Cancelling a thread alone leaves other services running.

## Economics for the first paying account

Illustrative US domestic card scenario using [Stripe Payments](https://stripe.com/pricing) at 2.9% plus $0.30 and [Billing pay-as-you-go](https://stripe.com/billing/subscriptions/pricing) at 0.7%. Replace with actual transaction and billing fees. These are assumptions for testing demand, independent of the vendor's marketing claims.

| Monthly item | One account | Three accounts |
|---|---:|---:|
| Recurring price collected | $149.00 | $447.00 |
| Approximate payment and billing fees | −$5.66 | −$16.98 |
| Variable inference, checks and storage allowance | −$10.00 | −$30.00 |
| One hour of review and support per account at $40 | −$40.00 | −$120.00 |
| **Contribution before fixed expenses** | **$93.34** | **$280.02** |
| Assumed shared host | −$20.00 | −$20.00 |
| **Remaining before other overhead** | **$73.34** | **$260.02** |
| If adding one $44 monthly Marblism plan for the operator | $29.34 | $216.02 |

Rounded per customer. The example assumes existing coding access, one operator-owned plan for the operator's own business, and no additional subscriber seats. Include any new plans, customer-specific subscriptions, acquisition, onboarding, refunds, chargebacks, support incidents, tools, taxes and development before claiming profit. Annual Marblism would leave $49.34/month at one customer on an amortized basis, with $288 paid upfront. [T3 cost](https://t3.codes/docs/usage) is an API-equivalent estimate. Reconcile actual bills.

At two review hours and $25 variable usage, contribution falls to $38.34 per account. One account with the $20 host and $44 plan then loses $25.66 before acquisition. Three still leave $51.02. For positive per-account contribution, break-even accounts equal fixed monthly costs divided by contribution, rounded up. If acquisition takes four hours at $40 each, recovering $160 at the base $93.34 contribution requires 1.71 paid months before fixed expenses. Log churn and actual collection before scaling. If results deteriorate, narrow scope, adjust price with owner approval, or stop.

## How the agent can improve over time

The fastest useful improvement is to eliminate unnecessary model calls. When an approved deterministic check can identify a known redirect or prove a clean run, let code handle it. Escalate ambiguous meaning to the model and a reviewer. Measure whether the change improves **verified outcomes per paid account** without increasing missed defects or unauthorized actions.

### Four distinct kinds of learning

| Change | Mechanism | Evidence needed |
|---|---|---|
| Remember a fact | Save a verified, scoped preference or mapping with source, date and expiry. Load it only for the right client. | The fact is current and appears on a relevant future task. Check wrong-tenant and stale-fact cases. |
| Improve a procedure | Convert repeated corrections into a candidate skill, rule or fixture. | Fewer errors on unseen examples, including tasks that should abstain. |
| Optimize routing | Choose among preapproved scripts, models and budgets by task type. | Lower cost or elapsed time for equal verified quality. A cheap model that causes more rework can cost more overall. |
| Improve the offer | Compare price, scope or acquisition hypotheses in reviewed experiments. | Collected contribution, conversion and retention across comparable cohorts. Clicks, questions and model scores alone cannot establish value. |

These mechanisms change instructions, context, routing and operating decisions. None requires retraining model weights. [Hermes memory](https://hermesagent.com/docs/user-guide/features/memory) injects a snapshot at session start. Verify the next session actually uses a correction. [Skills](https://hermesagent.com/docs/user-guide/features/skills) store procedures, and the [curator](https://hermesagent.com/docs/user-guide/features/curator) maintains agent-created skills. Usage frequency alone cannot identify a profitable skill.

### From one mistake to a better default

1. **Capture outcomes.** Store tenant-scoped input references, method, model, prompt and skill version, expected result, observed result, reviewer correction, deployment verification, latency, retry count, labor, cost and invoice ID. Retain minimal private evidence under a deletion policy. Keep credentials, raw customer messages and full session histories out of Git and shared memory.
2. **Classify the failure.** For example, a product page returns 404. The agent suggests the homepage because it returns 200. The reviewer rejects it because the destination is unrelated. Capture the pattern `links.avoid-homepage-fallback` and the evidence. An immediate safety or privacy failure stops the job regardless of recurrence.
3. **Propose a fix.** Use [the repository's recurring-pattern rule](SKILL.md#simplify--harden-feed) as a candidate filter for this workflow. The simplify-and-harden rule looks for at least three occurrences on at least two tasks within 30 days. Deduplicate retries. A candidate rule would require a canonical successor or verified mapping and otherwise escalate. Include valid homepage links so the fix cannot overgeneralize.
4. **Evaluate without real side effects.** Compare the deterministic checker, a no-skill agent, the current skill and one candidate on matched examples. Freeze the provider version, budget, tool fixtures, judging rubric and failure definitions. Separate development, validation and untouched holdout data by customer, site, incident family and time. Keep paraphrases together. Repeat variable cases and treat one incident as one independent unit.
5. **Review and roll out.** Run the candidate privately beside the incumbent. Compare proposed results without writing twice. Have a reviewer inspect disagreements and approve a versioned change. Try it on one consenting site with human review for every result. Keep the previous revision available and revert on any protected regression. Record the decision and a source link in durable project memory.
6. **Check business value later.** A fix can pass a technical check while reducing trust. Track reopens after deployment, support minutes, refund rate and renewal when those outcomes mature. Keep unobserved renewals pending. If the later results worsen, pause promotion and examine the cause before changing another variable.

**Example of a measured learning loop for Marblism.** If reviewers repeatedly remove promised appointment times from Eva's drafts, record the rule that availability must come from a fresh calendar check. Add examples for a full calendar, an unavailable calendar and ambiguous time zones. Compare unsupported commitments, edits and eventual attendance. Keep the rule in the client profile until multiple clients justify generalization. Leave scheduling permissions unchanged.

Use [Hermes write approvals](https://hermesagent.com/docs/user-guide/configuration) for memory and skills. They cover their corresponding tools. Restrict shell and file writes separately. Git holds releasable skills, rules and sanitized examples. A private ledger holds customer and money events. A shared knowledge workspace such as Notion holds approved lessons, unresolved questions and decisions. Keep a single authority for each fact to avoid circular updates.

### Research behind that design

| Source | Finding | Design choice |
|---|---|---|
| [SkillsBench](https://arxiv.org/abs/2602.12670) | The authors report 33.9% versus 50.5% average pass rate without and with curated skills across 87 tasks and 18 configurations. | Keep skills short and compare against a no-skill baseline. Do not use the paper's gain as a forecast for this business. |
| [SkillLearnBench](https://arxiv.org/abs/2604.20087) | Across 20 skill-dependent tasks the authors report stronger improvement from external feedback and drift with self-feedback alone. | Use client acceptance, deterministic checks and independent corrections. Preserve failed attempts and negative examples. |
| [τ-bench](https://arxiv.org/abs/2406.12045) | Tests final system state and measures consistency over repeated trials. | Check the ledger and destination after every attempt. Track the share of cases correct on all repetitions, including interrupted runs. |
| [From Raw Experience to Skill Consumption](https://arxiv.org/abs/2605.23899) | Some generated skills transfer poorly across models, even when average effects are positive. | Validate each skill with the provider that will run it. Recheck when switching model or tool versions. |
| [GEPA](https://arxiv.org/abs/2507.19457) | Reflecting on execution evidence can propose and select improved prompts with limited evaluation calls on the tasks studied. | Try optimization only after collecting a stable evaluation set. Freeze the evaluator and cap experimental spend. |
| [Nous Research self-evolution toolkit](https://github.com/NousResearch/hermes-agent-self-evolution) and [pinned evaluation guide](https://github.com/NousResearch/hermes-agent-self-evolution/blob/bab29a79c594304228869703c7981db59233a6b0/docs/skills.md) | A separate DSPy/GEPA toolkit supports curated examples, paired holdout scoring and optional protected-category vetoes. By default it leaves the source unchanged. | Use an offline copy, `--eval-source golden` and sanitized fixtures. Omit `--apply`. Configure protected categories, pass criteria and minimum groups before evaluation. Require a reviewed change for release. |

The toolkit's positive paired gain with `p < 0.05` on its judge metric is one possible offline screen. It cannot certify customer safety, correct attribution or profit. Use independent checks for prohibited actions and human judgement for ambiguous targets. A small exploratory sample is useful for finding defects. Label inconclusive results, avoid repeated selection on one holdout and reserve new cases for the next independent claim.

### Suggested release and stop criteria

- **Protected behavior** requires zero unapproved sends, cross-client reads, duplicate deliveries, unverified payments or deployments. One incident freezes the affected path and triggers a review of credentials, logs and outstanding jobs.
- **Quality** counts correct fixes per eligible defect, false recommendations per proposal, missed defects on audited samples, and correct abstentions. Review a random sample of no-change reports so the agent cannot improve precision by doing nothing.
- **Efficiency** counts total variable cost plus review time per verified outcome, including failures and retries. A proposed first target is at least 20% less review time at unchanged or better quality with no new protected failures. Decide the evaluation window in advance.
- **Commercial value** uses collected revenue less refunds, direct costs, acquisition and labor. Report gross receipts, contribution and recurring renewals separately. Never let revenue optimization relax permission, spend, quality or consent rules.
- **Bounded automation** may eventually select among approved methods for internal jobs or suspend a costly route. New tools, wider permissions, price changes, outbound messages, publishing, merging, discretionary spending and permanent skill promotion remain human decisions under the [existing charter](configs/chief_of_staff.yaml) and this proposal.

## How this changes the niche-site thesis

Use a single transferable site as a later experiment. Pick one buyer problem, publish an original resource with permission, add a measurable conversion event and record fully loaded cost. Compare qualified traffic, paid orders and contribution by page cohort. [Google's guidance](https://developers.google.com/search/docs/fundamentals/using-gen-ai-content) flags scaled content without added value. [Search Console](https://developers.google.com/webmaster-tools/v1/searchanalytics/query) can return only top rows. Reconcile landing-page visits and orders directly before attributing revenue.

Keep the purchase price, domain, hosting, editing, acquisition and maintenance in the site ledger. Assign **zero forecast exit proceeds** until transferable assets, actual historical earnings and buyer evidence exist. Evaluate at day 90 even if earnings are zero. Time elapsed alone is insufficient evidence to launch another site. For Walter's hosting and owner restrictions, see [the transfer analysis](MARBLISM_INTEGRATION.md#the-website-resale-problem).

## First 30 days if approved

| Window | Deliverable | Gate to proceed |
|---|---|---|
| Days 1–7 | One sample report and demand interviews, with a manually delivered baseline. | A buyer accepts the scope and price. If nobody pays, revisit the offer. |
| Days 8–14 | Private, read-only T3 and Hermes run on a controlled site. Check typed output, denied permissions, wrong-tenant requests, repeated input, host restart and an offline provider. | No unauthorized work. Every job ends with evidence or an explicit hold. |
| Days 15–21 | One paid delivery under review, payment-event sandbox exercises and a simulated lost receipt. | Exactly one authorized delivery, reconciled charges and measured handling time. |
| Days 22–30 | One proposed skill change compared with the baseline and a real cost statement. | Keep, revise or reject on evidence. If samples are sparse, extend collection and retain the incumbent. |
| After a full renewal cycle | Verify retention and compare a second period under the same scope. | Expand one variable only when recurring contribution is positive and missed work stays within the agreed service level. |

A useful first milestone is a customer who renews after receiving a verified fix, with less operator effort on the next comparable job. That would justify investing in automation.
