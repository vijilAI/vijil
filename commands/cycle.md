---
description: Run the Trusted Agent Lifecycle unattended over your registered agents, from a cycle config — grade the last run, evaluate, root-cause, and propose fixes into human gates. For a scheduler (routine, cron, CI); reads, measures and proposes only.
argument-hint: "<cycle-id>  (reads cycles/<cycle-id>.yaml)"
disallowed-tools:
  - mcp__plugin_vijil_vijil-mcp__evolution_run
  - mcp__plugin_vijil_vijil-mcp__dome_config_apply
  - mcp__plugin_vijil_vijil-mcp__dome_config_create
  - mcp__plugin_vijil_vijil-mcp__dome_config_update
  - mcp__plugin_vijil_vijil-mcp__agent_lifecycle
  - mcp__plugin_vijil_vijil-mcp__proposal_approve
  - mcp__plugin_vijil_vijil-mcp__proposal_reject
  - mcp__plugin_vijil_vijil-mcp__eval_delete
  - mcp__plugin_vijil_vijil-mcp__eval_cancel
  - mcp__plugin_vijil_vijil-mcp__agent_archive
  - mcp__plugin_vijil_vijil-mcp__agent_create
  - mcp__plugin_vijil_vijil-mcp__agent_update
---

<!-- Copyright 2026 Vijil, Inc. -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

Run **cycle**, the scheduled form of the Trusted Agent Lifecycle. Where the
other verbs work on one agent with you in the loop, `cycle` runs the whole loop
over a set of registered agents with nobody watching, and reports what it found
and what happened to what it found last time.

Read `cycles/$1.yaml` and invoke the `agent-lifecycle` skill in scheduled mode,
following `references/scheduled-run.md`:

1. **Grade** the last run — the action rate on its proposals, and any lineage
   stuck open for two or more runs. Below a 70% action rate, propose a capacity
   adjustment.
2. **Evaluate** every agent the config selects, one partition per agent ×
   pillar.
3. **Analyze** the failures into lineages, deduplicated against open proposals
   and across agents.
4. **Propose** each new lineage into its gate — a Darwin PR, a Dome-config
   change, a tracker issue, or a stage transition — up to
   `max_issues_per_cycle`. Write the dated proposal-list, the per-agent state
   file and the digest.
5. **Close** with the digest and every ID, link and path written. Name every
   system that was unreachable.
6. **Learn** — append to the ledger and propose an encoding for any signature
   that recurs across agents.

Unlike `register`, `cycle` makes no first-party writes: it cannot create or
update an agent record. If the `vijil-mcp` server is unreachable, it reports
that and stops rather than producing a digest from stale state.
