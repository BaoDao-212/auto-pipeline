# Final Report Template

Use this template when generating the pipeline's final report.

---

# Auto-Pipeline Final Report

**Pipeline ID:** {pipeline_id}
**Status:** {status} (completed / cancelled / paused)
**Started:** {started_at}
**Completed:** {completed_at}
**Total Duration:** {total_duration_minutes} minutes
**Time Budget:** {time_budget_minutes} minutes ({utilization_percent}% used)

---

## Executive Summary

{one_paragraph_overview_of_what_was_accomplished}

---

## Pipeline Configuration

| Setting | Value |
|---------|-------|
| Working Dir | {working_dir} |
| Language | {language} |
| Git Available | {git_available} |
| Scope Gate | {scope_gate_enabled} |
| Total Phases Planned | {total_phases} |

---

## Phase Results

| Phase | Status | Loops Used | Best Score | Time Spent | Notes |
|-------|--------|------------|------------|------------|-------|
| PO | {status} | {loops}/{max} | {score} | {time}m | {notes} |
| Scope Gate | {status} | 1 | — | {time}m | {phases_planned} phases planned |
| BA+QA (Phase {n}) | {status} | {loops}/{max} | {score} | {time}m | {notes} |
| Convergence (Phase {n}) | {status} | {loops}/{max} | — | {time}m | {notes} |
| DEV (Phase {n}) | {status} | {loops}/{max} | {score} | {time}m | {findings_count} findings resolved |
| QA Execute (Phase {n}) | {status} | {loops}/{max} | {score} | {time}m | {pass_rate}% pass rate |

---

## Scope Coverage

**Total Scope Items:** {total_items}
**Completed:** {completed} ({completed_percent}%)
**In Progress:** {in_progress}
**Pending:** {pending}
**Deferred:** {deferred_count}

### Deferred Items
{list_of_deferred_items_with_reasons_or_"None"}

### Skipped Items
{list_of_skipped_items_with_reasons_or_"None"}

---

## Quality Metrics

### Review Scores Over Time (DEV Phase)
```
Loop 1: ████████░░ 0.80 | 5 findings (2 critical)
Loop 2: █████████░ 0.85 | 3 findings (1 critical)
Loop 3: █████████░ 0.88 | 1 findings (0 critical)
Loop 4: ██████████ 0.92 | 0 findings → PASS
```

### QA Results
| Test Category | Total | Passed | Failed | Skipped |
|---------------|-------|--------|--------|---------|
| Happy Path | {n} | {n} | {n} | {n} |
| Edge Cases | {n} | {n} | {n} | {n} |
| API Tests | {n} | {n} | {n} | {n} |
| **Total** | **{n}** | **{n}** | **{n}** | **{n}** |
| **Pass Rate** | | **{pass_rate}%** | | |

---

## Agent & Token Usage

### Summary

| Metric | Value |
|--------|-------|
| Total Agents Dispatched | {total_dispatched} |
| Total Input Tokens | {input_tokens_formatted} |
| Total Output Tokens | {output_tokens_formatted} |
| Total Tokens | {total_tokens_formatted} |
| Tracking Method | {token_tracking_method} |

### Per-Phase Breakdown

| Phase | Agents | Input Tokens | Output Tokens | Total Tokens |
|-------|--------|-------------|--------------|-------------|
| PO | {po_agents} | {po_in} | {po_out} | {po_total} |
| Scope Gate | {sg_agents} | {sg_in} | {sg_out} | {sg_total} |
| BA+QA | {baqa_agents} | {baqa_in} | {baqa_out} | {baqa_total} |
| Convergence | {conv_agents} | {conv_in} | {conv_out} | {conv_total} |
| DEV | {dev_agents} | {dev_in} | {dev_out} | {dev_total} |
| QA Execute | {qa_agents} | {qa_in} | {qa_out} | {qa_total} |
| **Total** | **{total}** | **{total_in}** | **{total_out}** | **{total_all}** |

### Per-Agent Detail

{for each phase, for each role:}
- `po: writer` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `po: reviewer` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `ba-qa: BA writer` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `ba-qa: QA writer` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `ba-qa: BA reviewer` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `ba-qa: QA reviewer` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `dev: implementer` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `dev: code_quality` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `dev: gsd_review` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `dev: security` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `dev: functional` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `dev: merge-findings` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `qa-execute: writer` — dispatched {n}x, {tokens_in} in / {tokens_out} out
- `qa-execute: reviewer` — dispatched {n}x, {tokens_in} in / {tokens_out} out

_Note: Token counts extracted from session JSONL files ({token_tracking_method}). Values marked `~` are estimated (fallback when JSONL unavailable)._

---

## Known Issues

{list_of_known_issues_with_severity_or_"None"}

---

## Lessons Learned

{lessons_from_lessons_learned_md_or_"None"}

---

## Observability

{if any observability feature was enabled, include this section. If all disabled, show "Observability features were disabled for this pipeline run."}

### Agent Trace
- Trace entries: {count_lines_in_agent-trace_md}
- Trace file: `{working_dir}/agent-trace.md`
- Rotated files: {count_of_agent-trace-n_md_files_or_"None"}

### Dispatch Intents
- Total dispatch intents logged: {count_dispatch_intent_entries_in_log_md}

### Loop Diffs
{list_diff_files_with_stats_or_"No loop diffs (single loop per phase)"}
- `diff-loop-{n}-to-{n+1}.md`: +{added}/-{removed} lines

### Agent Summaries
{list_summary_files_or_"Agent summaries not generated"}
- `po-writer-loop-1.md`, `po-reviewer-loop-1.md`, ...

---

## Artifacts Generated

```
{working_dir}/
├── pipeline-state.json       ← Final pipeline state
├── pipeline-config.yaml      ← Resolved configuration
├── pipeline-plan.yaml        ← Scope decomposition plan
├── log.md                    ← Full execution log (incl. dispatch_intent entries)
├── agent-trace.md            ← Agent trace log (all tool calls)
├── lessons-learned.md        ← Cross-phase learnings
├── user-prompt.md            ← Original user prompt
├── phase-{n}/
│   ├── po-output.md          ← PO requirements document (latest loop)
│   ├── po-output-loop-{n}.md ← Per-loop output snapshots
│   ├── diff-loop-{n}-to-{n+1}.md ← Loop diff summaries
│   ├── ba-spec-final.md      ← Finalized BA specification
│   ├── test-cases-final.md   ← Finalized test cases
│   ├── qa-report.md          ← QA execution report
│   ├── handoff-summary.md    ← Phase summary
│   ├── agent-summaries/      ← Per-agent summary files
│   │   ├── {phase_key}-{role_name}-loop-{n}.md
│   │   └── ...
│   └── dev-review/
│       ├── loop-{N}/
│       │   ├── code_quality.md
│       │   ├── gsd_review.md
│       │   ├── security.md
│       │   ├── functional.md
│       │   ├── merged-findings.md
│       │   └── score.json
│       └── ...
└── final-report.md           ← This file
```

---

## Escalation History

{escalation_events_or_"No escalations occurred during this pipeline run."}

---

*Report generated by auto-pipeline v1.1*
