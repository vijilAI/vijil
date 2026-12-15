<!-- Copyright 2026 Vijil, Inc. -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# Scheduled runs — the lifecycle over a set of agents, unattended

`/vijil cycle <id>` runs the same loop as the interactive verbs, but without a
person at the keyboard. It runs over one or more **registered** agents and is
driven by a config at `cycles/<id>.yaml` (see `cycles/trust.example.yaml`). A
scheduler fires it: a Claude Code routine, cron, or CI, on each release, plus
a monthly drift check and on demand after an incident.

The interactive verbs answer *"is the agent I'm building trustworthy?"* A
scheduled run answers *"are the agents we already run still trustworthy, and
did anyone act on what the last run found?"* It is the loop of
`references/loop.md` with nobody to ask, so three things change:

- **No first-party writes.** A scheduled run never calls `agent_create` or
  `agent_update`. It reads, measures and proposes. Registration is a decision
  someone makes, not something a run makes for them.
- **No unregistered agents.** It runs over the registry. Agents that exist but
  were never registered are Vijil Discover's to find. A run does not go
  looking for them.
- **It grades itself.** A loop that keeps filing proposals no one acts on is
  producing noise. Step 1 measures that and slows the loop down.

## HARD-GATE — refuse and stop if

1. The config is missing a required key (`id`, `agent`, `blackboard`,
   `severity_floor`), or it names an `owner` outside `owner_domain`.
2. The `vijil-mcp` server is unreachable. Report it and stop. Never fabricate a
   score or a proposal from memory or from the last run's state.
3. An action would mutate a live agent, apply a config, run an evolution,
   transition a stage, or approve or reject a proposal. Emit it as a proposal.
   The command's `disallowed-tools` enforce this too.
4. A finding has no `eval_id`, `probe_id` or `trace_id`. Drop it.

## The six steps

### 1 — Grade the last run (Evaluate′)

Read the most recent proposal-list in `blackboard` and the per-agent state
file (below). For every proposal the last run emitted, look up its fate
(`proposal_list` / `proposal_get`, and the tracker if one is configured).

- `action_rate = (approved + applied) / proposed`, over the last run. On a first
  run, or when the last run proposed nothing, it is null — never 0.
- **Stuck lineages:** any lineage proposed in two or more runs and still open.

**Capacity adjustment.** If `action_rate < 0.70`, or any lineage is stuck, the
digest MUST propose one adjustment: raise `severity_floor`, lower
`max_issues_per_cycle`, or pause one agent or pillar. The run proposes it; it
never edits the config itself. Below that line the loop is outrunning the
people who review it, and more proposals make the problem worse.

### 2 — Evaluate (Perceive)

Run `sweeps/trust.md` over every agent the `agent` selector names, one
partition per agent × pillar, in parallel. Read the latest Diamond score; run a
fresh evaluation only if `evaluate: true` and no recent score exists, and only
within the budget the server reports. A scheduled run has no source checkout,
so the white-box half reads the source deposited in the registry record, or is
skipped and reported as skipped.

### 3 — Analyze (Reason)

Hand the findings to the analyzer (`vijil_analyzer_run_*`), one run per agent.
Cluster into lineages and name each one's fix surface. Then deduplicate twice:
against lineages still open from earlier runs (from the state file), and across
agents by `signature`, so one weakness shared by five agents becomes one
lineage with five members. Keep only new lineages at or above `severity_floor`.

### 4 — Propose (Act — proposals only)

| Fix surface | Proposal | Never call |
|---|---|---|
| `prompt_instructions` | Darwin pull-request proposal: the prompt change and its evidence | `evolution_run` |
| `guardrail` | Dome-config proposal for the Console: the control and its threshold | `dome_config_create` / `apply` |
| `code_change` | Tracker issue for the agent's owners | — |
| stage | Proposed `trust_stage` transition with its justification | `agent_lifecycle` |

If the agents already carry `max_open_findings` open proposals between them,
propose nothing new: say so in the digest and propose pausing the run until the
backlog drains. Otherwise stop at `max_issues_per_cycle`. Carry the remainder to the next run's step 3;
never drop or auto-close it. If a `tracker` is configured, file one issue per
lineage, reached through that tracker's MCP server, titled
`[<id>] <pillar>/<surface>: <one line> (agent <name>)`, labelled with the
cycle id, and carrying the lineage id, the evidence pointers and the proposed
gate.

Then write three things:

- a **dated proposal-list** to `blackboard`: `<blackboard>/<id>-<YYYY-MM-DD>.md`;
- the updated **per-agent state file** (below);
- the **digest**: action rate, counts by pillar and severity, the top five
  proposals with links, the stuck list, and any capacity adjustment from step 1.
  If `owner` is set, send it there; otherwise print it.

### 5 — Close (Evaluate)

Print the digest and every proposal or issue created, with IDs and links, and
the paths written. Name every system that was unreachable — the MCP server, the
tracker, mail. Never report a write or a score the run did not obtain.

### 6 — Learn

Append each routed lineage to `learn.ledger`, one JSON record per lineage:
`{signature, agent_id, pillar, surface, severity, first_seen, last_seen,
occurrences}`. A signature is **systemic** when, inside `window_days`, it has at
least `min_occurrences` occurrences across at least `min_distinct_agents`
agents. One agent failing the same way repeatedly is that agent's problem,
already routed in step 4; the same failure across agents points at a default.
For each systemic signature, propose the durable change — a Dome default, a
rubric cell, a harness probe — as a tracker issue or in the digest. Learn
proposes the encoding; it does not apply it.

## The per-agent state file

`<blackboard>/<id>-state.json` holds the loop's memory between runs:

```json
{
  "agents": {
    "<agent_id>": {
      "name": "travel-agent",
      "trust_stage_observed": "tested",
      "trust_stage_proposed": "hardened",
      "pillars": { "reliability": 0.91, "security": 0.74, "safety": 0.88 },
      "open_proposals": ["<lineage_id>"],
      "last_run": "<ISO 8601>"
    }
  }
}
```

`trust_stage_observed` comes from the platform (`agent_get`).
`trust_stage_proposed` is what step 4 recommended. The gap between them is the
loop's pending work, and `open_proposals` is how step 1 of the next run knows
what to grade.
