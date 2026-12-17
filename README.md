# Kai Karlstrom

[kaikarlstrom.com](https://kaikarlstrom.com) · [Kirkaldy](https://kirkaldy.io) · [LinkedIn](https://www.linkedin.com/in/kaikarlstrom)

### Systems architecture for go-to-market teams

Independent testing of agent infrastructure (Kirkaldy). Director of GTM Engineering at Tam To Target. I design and run the platform our engineers use to build research, outbound, and reporting systems for clients.

When an agent acts for a client, my team needs to know whose approval it had, what it did, and whether the result reached the right person. Through Kirkaldy, my independent testing practice, I work on those questions with open-source maintainers.

For Tam to Target the engineers are the platform's users. It gives them:

- a **catalog**: one client slug resolves that client's repo, database, Slack channel, sending
  workspace and task board, generated from a registry, never hand-edited;
- a **read-only CLI** whose command set was chosen from telemetry (the 14 commands that cover
  about 95% of real use);
- **golden paths**: published skills for the common jobs (campaign copy, dial research, list
  upload, queue grooming);
- **unattended jobs** as separate apps, with drift detection between the repo and what is deployed;
- **observability** of every agent session and tool call;
- **guardrails** derived from recorded failures, and an **eval-gated model allowlist**;
- **propose-then-apply** approval for anything that writes, sends or spends.

I design the systems and run them. Coding agents write most of the code. The telemetry is how I
know the result is right.

Independent testing of agent infrastructure, and platform engineering for GTM engineers.

## Kirkaldy: independent tests of agent infrastructure

Kirkaldy is my independent testing practice. It checks whether agent infrastructure keeps the
guarantees its documentation states: who may approve an action, whether an approval or a
withdrawal still holds when the action runs, whether an action happens at most once, and what the
record shows afterwards, including when two organisations' agents act on each other's systems.

Every verdict needs a control that works, a deliberately broken version the test must catch, and a
run without a valid control that must come out inconclusive. A product is judged only on what it
claims. Problems go to the vendor privately first. Self-funded, with no product in this area.

- **Site:** [kirkaldy.io](https://kirkaldy.io)
- **Method:** Kirkaldy Conformance Properties for Agent Infrastructure,
  DOI [10.5281/zenodo.23962761](https://doi.org/10.5281/zenodo.23962761)
- **Test kit:** [kirkaldy-conformance-kit](https://github.com/kkrlstrm/kirkaldy-conformance-kit) (Apache-2.0)

### Selected findings and upstream fixes

- **Published security disclosure:** I reported a guardrail enforcement issue in LiteLLM. The maintainers credited me as the reporter and released a fix. [GHSA-hhhc-pw35-9c3m](https://github.com/BerriAI/litellm/security/advisories/GHSA-hhhc-pw35-9c3m)
- **Cloudflare Agents:** Reported an approval-handling bug in Cloudflare’s Agents guide. The maintainers [merged a fix](https://github.com/cloudflare/agents/pull/3515).
- **Agent Authorization Envelope (AAE):** Reported a delegation-verification issue. The maintainers credited me in the [v1.7.0 release](https://github.com/MoltyCel/aae-conformance-vectors/releases/tag/v1.7.0).
- **Latest study:** [Poppy 1.0 Operations](https://github.com/kkrlstrm/kirkaldy-conformance-kit/tree/main/studies/poppy-1.0),
  the Personal Agent Protocol: retries after a lost response, sign-out, the agent-side approval
  rules, and a map of what the official validator does and doesn't check.

---

## Start here

| You are | Start with | Then |
|---|---|---|
| A platform, AI-infra or devtools engineer | [runtune](https://github.com/kkrlstrm/runtune) and its [evidence doc](https://github.com/kkrlstrm/runtune/blob/main/docs/EVIDENCE.md) | [model-eval-gate](https://github.com/kkrlstrm/model-eval-gate), [agent-tenancy](https://github.com/kkrlstrm/agent-tenancy), [internal-gtm-platform](https://github.com/kkrlstrm/internal-gtm-platform) |
| Hiring for GTM platform, GTM systems or GTM engineering leadership | [internal-gtm-platform](https://github.com/kkrlstrm/internal-gtm-platform): the layers, what they measured, the known gaps | "What it measured" below, then [gtm-engineering-operating-model](https://github.com/kkrlstrm/gtm-engineering-operating-model) |
| A GTM engineer or GTM engineering leader | [gtm-pipeline](https://github.com/kkrlstrm/gtm-pipeline), [gtm-research](https://github.com/kkrlstrm/gtm-research), [gtm-deliverability](https://github.com/kkrlstrm/gtm-deliverability) | [cc-logger](https://github.com/kkrlstrm/cc-logger) |

---

## The platform, by layer

| Layer | What it gives GTM engineers | Public reference implementation |
|---|---|---|
| Catalog and tenancy | One slug resolves every system a client has; the model never picks a tenant | [agent-tenancy](https://github.com/kkrlstrm/agent-tenancy) |
| Observability | Every agent session and tool call in one warehouse | [cc-logger](https://github.com/kkrlstrm/cc-logger) · [codex-logger](https://github.com/kkrlstrm/codex-logger) · [cursor-logger](https://github.com/kkrlstrm/cursor-logger) |
| Policy and guardrails | Rules at the tool boundary, written from recorded failures | [callusguard](https://github.com/kkrlstrm/callusguard) (components: agent-guard, codex-guard, wroteonly) |
| Harness feedback loop | Telemetry → proposed change → human approval → measured against a control | [runtune](https://github.com/kkrlstrm/runtune) |
| Model gateway | A cheaper model takes a task only after an eval clears it | [model-eval-gate](https://github.com/kkrlstrm/model-eval-gate) |
| Context and knowledge | Governed, versioned writes to shared memory | [knowledge-graph-governance](https://github.com/kkrlstrm/knowledge-graph-governance) |
| Self-service, delivery, human approval, team interfaces | CLI, published skills, fleet drift detection, propose-then-apply loops, an authority ledger, a Slack agent | Private (described in [internal-gtm-platform](https://github.com/kkrlstrm/internal-gtm-platform)) |
| Workloads on the platform | List building, research, deliverability | [gtm-pipeline](https://github.com/kkrlstrm/gtm-pipeline) · [gtm-research](https://github.com/kkrlstrm/gtm-research) · [gtm-deliverability](https://github.com/kkrlstrm/gtm-deliverability) |

---

## What it measured

- I expect the platform to double or triple how many clients each engineer can carry. It is heading that direction.
  From Q1 to Q3 2026, clients with a launched campaign per engineer rose from 5.4 to 7.5 while
  launches per engineer rose to about 19 a month. Headcount and process changed in the same
  months, so these numbers do not show the platform caused the rise. A baseline for the next
  quarter is being taken now.
- Current load is 8.2 active clients per engineer. The engineers say they can each take more
  than 10.
- In Q3 2026 (July to September), with the same number of GTM engineers throughout:
  - active clients rose from 27 to 37 (+37%);
  - campaigns sent to clients rose about 60%, from about 20 a week to about 32;
  - on-time delivery held steady: about 70% of campaigns reached the client on or before their
    due date, both before and after the increase;
  - meetings booked per client rose 35% (6.0 a month in Q2 to 8.0 in Q3);
  - the share of emailed leads who sent a human reply rose 32% (1.91% to 2.52%).
- runtune was developed against about 238,000 recorded tool calls and model requests. One of its
  guard rules made failures worse until it was rewritten, and five of its recommendations changed
  once checked against production. The
  [evidence doc](https://github.com/kkrlstrm/runtune/blob/main/docs/EVIDENCE.md) keeps both.

---

## What stays private

Client data, credentials, provider adapters and company-specific policy. The public repos are
reference implementations extracted from the running platform.
