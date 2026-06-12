---
name: auto-pipeline
description: "Autonomous agent pipeline — runs full PO→BA→DEV→QA with review loops, auto-decomposition, and configurable convergence. Eliminates human dead time."
argument-hint: "[prompt] [--config path] [--resume] [--phase name] [--input path] [--no-scope-gate]"
allowed-tools:
  - Read
  - Write
  - Edit
  - Bash
  - Glob
  - Grep
  - AskUserQuestion
  - Agent
  - Skill
---

<objective>
Execute a fully autonomous development pipeline: PO → Scope Gate → BA+QA Parallel → Convergence Gate → DEV (multi-layer review) → QA Execute.

Each phase runs in isolated subagents with review loops. The orchestrator manages state, context handoffs, convergence detection, escalation, and rollback.

**Creates:** `.auto-pipeline/` working directory with all phase artifacts.
**After:** Complete implementation + QA report, or paused with clear escalation context.
</objective>

<execution_context>
@./config/default-config.yaml
@./prompts/writer-agent.md
@./prompts/reviewer-agent.md
@./prompts/scope-gate-agent.md
@./prompts/convergence-agent.md
@./prompts/dev-impl-agent.md
@./prompts/dev-merge-findings-agent.md
@./prompts/escalation-agent.md
@./prompts/agent-token-helper.md
</execution_context>

# Auto-Pipeline — Autonomous Development Pipeline

## Overview

This skill orchestrates an autonomous development pipeline using subagent delegation. Each phase (PO, BA, DEV, QA) runs in isolated subagents with review loops that continue until quality thresholds are met.

## Process Flow

```dot
digraph pipeline {
    "Parse args & load config" [shape=box];
    "Init working directory" [shape=box];
    "PO Phase" [shape=box];
    "Scope Gate" [shape=box];
    "Phase Loop" [shape=box];
    "BA+QA Parallel" [shape=box];
    "Convergence Gate" [shape=box];
    "DEV Phase" [shape=box];
    "QA Execute" [shape=box];
    "Phase Gate" [shape=diamond];
    "Next Phase" [shape=box];
    "Final Report" [shape=box];

    "Parse args & load config" -> "Init working directory" -> "PO Phase" -> "Scope Gate";
    "Scope Gate" -> "Phase Loop";
    "Phase Loop" -> "BA+QA Parallel" -> "Convergence Gate" -> "DEV Phase" -> "QA Execute";
    "QA Execute" -> "Phase Gate";
    "Phase Gate" -> "Next Phase" [label="more phases"];
    "Phase Gate" -> "Final Report" [label="all done"];
    "Next Phase" -> "BA+QA Parallel";
}
```

---

## Phase 0: Initialization

### Argument Validation
Before any processing, validate arguments and show clear error messages:

| Invalid Case | Error Message |
|---|---|
| No prompt AND no `--resume` | "Please provide a task description: `/auto-pipeline \"your task\"` or use `--resume` to continue a previous run." |
| `--resume` AND no state file exists | "No previous pipeline found at `{working_dir}/pipeline-state.json`. Start a new pipeline with `/auto-pipeline \"your task\"`." |
| `--phase` AND no `--input` | "`--phase` requires `--input`. Usage: `/auto-pipeline --phase dev --input path/to/spec.md`" |
| `--phase` with invalid name | "Unknown phase '{name}'. Valid phases: `po`, `ba_qa_parallel`, `dev`, `qa_execute`" |
| `--config` with missing file | "Config file not found: `{path}`. Check the file path or omit `--config` to use defaults." |

### Parse Arguments
- `prompt` (positional): The task description. Required unless `--resume`.
- `--config path`: Path to custom config YAML. Defaults to built-in default-config.yaml.
- `--resume`: Resume from previous pipeline state. Read `.auto-pipeline/pipeline-state.json`.
- `--phase name`: Run only one phase (e.g., `--phase dev`). Requires `--input`.
- `--input path`: Input file for single-phase mode.
- `--no-scope-gate`: Skip scope decomposition. Force single phase.
- `--context path`: Path to context YAML file (URL, credentials, environment info for QA). Optional.

### Load Configuration
1. Read config from `--config` path or use default from `./config/default-config.yaml`
2. Merge user config over defaults (user config wins on conflicts)
3. If `--context` path provided: read context YAML and copy to `{working_dir}/qa-context.yaml`
4. Parse `pipeline-state.json` if `--resume` mode

### Initialize Working Directory
```bash
mkdir -p {working_dir}
```

Write initial `pipeline-state.json`:
```json
{
  "version": "1.0",
  "pipeline_id": "pl_{date}_{slug}",
  "status": "running",
  "started_at": "{now}",
  "time_budget_minutes": {from_config},
  "time_elapsed_minutes": 0,
  "scope_gate": { "status": "pending" },
  "current_phase": null,
  "completed_phases": [],
  "phase_history": [],
  "scope_tracking": { "total_items": 0, "completed": 0, "in_progress": 0, "pending": 0, "deferred": [], "skipped": [] },
  "agent_tracking": {
    "total_dispatched": 0,
    "by_phase": {
      "po": {"writer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0}, "reviewer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0}},
      "scope_gate": {"decomposer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0}},
      "ba_qa": {
        "ba_writer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0},
        "qa_writer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0},
        "ba_reviewer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0},
        "qa_reviewer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0}
      },
      "convergence": {"reviewer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0}},
      "dev": {
        "implementer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0},
        "code_quality": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0},
        "gsd_review": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0},
        "security": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0},
        "functional": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0},
        "merge_findings": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0},
        "escalation": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0}
      },
      "qa_execute": {"writer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0}, "reviewer": {"dispatched": 0, "tokens_in": 0, "tokens_out": 0}}
    }
  },
  "token_totals": {
    "input_tokens": 0,
    "output_tokens": 0,
    "total_tokens": 0,
    "method": "jsonl"
  }
}
```

Copy resolved config to `{working_dir}/pipeline-config.yaml`.

Create `{working_dir}/log.md` with header:
```markdown
# Auto-Pipeline Log
**Started:** {timestamp}
**Prompt:** {user_prompt}
**Config:** {config_source}
```

### Initialize Observability Files

If config `global.observability.agent_trace.enabled` is `true`:
- Check if `{working_dir}/agent-trace.md` already exists
  - If not: create file with header:
    ```markdown
    # Agent Trace Log
    **Pipeline ID:** {pipeline_id}
    **Started:** {timestamp}
    ```
  - If yes (resume): do nothing, agents will append to existing file

If config `global.observability.agent_summary.enabled` is `true`:
- Create agent summaries directory for first phase:
  ```bash
  mkdir -p {working_dir}/phase-1/agent-summaries
  ```

### Trace File Rotation
Before each Agent() dispatch, if `global.observability.agent_trace.enabled` is `true`:
1. Check size of `{working_dir}/agent-trace.md`:
   ```bash
   size_kb=$(du -k {working_dir}/agent-trace.md 2>/dev/null | cut -f1)
   max_kb={from_config_max_file_size_kb}
   ```
2. If `size_kb >= max_kb`:
   - Rename current trace file:
     ```bash
     rotation_count=$(ls {working_dir}/agent-trace-*.md 2>/dev/null | wc -l)
     mv {working_dir}/agent-trace.md {working_dir}/agent-trace-$((rotation_count + 1)).md
     ```
   - Create new trace file with header (same as initialization)
   - Log: "Trace file rotated: agent-trace.md → agent-trace-{n}.md ({size_kb}KB exceeded {max_kb}KB limit)"

### Git Availability Check
```bash
git rev-parse --is-inside-work-tree 2>/dev/null
```
If the command fails (not a git repo):
1. Log warning: "Git not available — checkpoints and rollback disabled"
2. Set `git_available: false` in pipeline-state.json
3. Continue pipeline — git-dependent features (checkpoints, rollback) will be skipped

If git is available:
1. Set `git_available: true` in pipeline-state.json
2. Proceed normally

### Skill Verification
Before starting execution, verify all configured skills are available:

1. Collect all skill names from the resolved config
2. For each skill, attempt a lightweight availability check
3. Categorize results:
   - **Available**: Skill exists, proceed normally
   - **Missing Optional** (gsd-*, qa, verify): Skip the review layer or phase that uses it. Log warning. Adjust config.
   - **Missing Required** (brainstorming, writing-plans): Log error with installation instructions. Offer to continue with reduced functionality or abort.
4. Write adjusted config (with unavailable skills removed) to pipeline-config.yaml
5. Log the verification results

---

## Phase 1: PO (Product Owner)

### Goal
Clarify requirements until nothing is ambiguous. Output a clear PO document.

### Process
1. Update `pipeline-state.json` → `current_phase.step = "po"`
2. Spawn writer subagent using writer-agent.md template with:
   - `phase_name` = "PO"
   - `skills_list` = config phases.po.skills.writer
   - `output_file` = "po-output.md"
   - `input_files` = user prompt (written to `{working_dir}/user-prompt.md`)
   - `scope_items` = "all requirements in the user prompt"
   - `handoff_summary` = "N/A (first phase)"
   - Agent description: `"po: writer"` (used for token tracking)
   - After Agent() returns: execute Post-Agent Tracking Step (see "Agent & Token Tracking" section) with `current_phase="po"`, `current_role="writer"`
3. After writer completes:
   - **Output Verification**: Before spawning reviewer, verify:
     - Output file exists at expected path
     - Output file has >= 100 characters
     - Output file is valid UTF-8 text
     If verification fails:
     - Log: "Writer output verification failed: {reason}"
     - Re-dispatch writer with instruction: "Your previous output was empty or incomplete. Write a full, detailed {phase_name} document."
     - Increment a verification_retry counter (max 2 retries)
     - If still fails after retries, proceed to reviewer (reviewer will catch and report)
4. Spawn reviewer subagent using reviewer-agent.md template with:
   - `phase_name` = "PO"
   - `output_file_path` = "{working_dir}/phase-{n}/po-output.md"
   - `review_criteria` = config phases.po.review_criteria
   - `score_threshold` = config phases.po.convergence.score_threshold or 0.8
   - `convergence_strategy` = config phases.po.convergence.strategy
   - Agent description: `"po: reviewer"` (used for token tracking)
   - After Agent() returns: execute Post-Agent Tracking Step with `current_phase="po"`, `current_role="reviewer"`
5. Check reviewer verdict:
   - **pass**: Record in phase_history, proceed to Scope Gate
   - **needs_fix**: Increment loop counter, re-dispatch writer with `previous_review_feedback` from reviewer output
6. Convergence check after each loop:
   - If `early_stop_after` consecutive passes reached → done
   - If loop >= `escalate_after` → trigger escalation ladder
7. After PO passes, update state and log

---

## Phase 1.5: Scope Gate

### Goal
Determine if the PO output describes work that needs to be split into multiple phases.

### Process
1. If `--no-scope-gate` flag or config `scope_gate.enabled: false`:
   - Create single-phase plan, skip to Phase Loop
2. Otherwise, spawn scope gate agent using scope-gate-agent.md template with:
   - `po_output_path` = "{working_dir}/phase-{n}/po-output.md"
   - `max_features_per_phase` = config scope_gate.max_features_per_phase
   - `max_complexity_per_phase` = config scope_gate.max_complexity_per_phase
   - Agent description: `"scope-gate: decomposer"`
   - After Agent() returns: execute Post-Agent Tracking Step with `current_phase="scope_gate"`, `current_role="decomposer"`
3. Agent writes `{working_dir}/pipeline-plan.yaml`
4. Read pipeline-plan.yaml and update `pipeline-state.json.scope_gate`
5. Log the decomposition decision
6. **Plan Confirmation** (skip if `--no-confirm` flag):
   Print decomposition summary:
   ```
   [auto-pipeline] 📊 Scope Decomposition Complete
   [auto-pipeline] Phases: {N} | Features: {M} | Est. time: {T} minutes
   [auto-pipeline] ─────────────────────────────────
   [auto-pipeline] Phase 1: {name} ({features_count} features, {complexity})
   [auto-pipeline] Phase 2: {name} ({features_count} features, {complexity})
   [auto-pipeline] ...
   ```
   Ask user via AskUserQuestion: "Proceed with this plan?"
   Options: Yes (start execution), Adjust config (pause for config changes), Cancel (abort)
   If user cancels: update state to "cancelled", write summary, stop pipeline.

---

## Phase Loop

For each phase in `pipeline-plan.yaml`, execute the full mini-pipeline:

### Before Each Phase
1. Read pipeline-plan.yaml to get phase scope
2. Create `{working_dir}/phase-{n}/` directory
3. Initialize observability directory (if enabled):
   ```bash
   mkdir -p {working_dir}/phase-{n}/agent-summaries
   ```
4. Update `pipeline-state.json.current_phase` with phase info
5. Load scope items for this phase
6. Read `lessons-learned.md` if exists

### After Each Phase
0. **Scope Tracking Update**: After scope gate completes (first time only):
   - Parse pipeline-plan.yaml
   - For each phase, for each feature: create scope_tracking entry
   - Initialize: `scope_tracking.total_items = total features`, `pending = total features`

   After each phase completes:
   - For each feature in this phase: set status to "completed"
   - Update counts: completed++, in_progress/pending as appropriate
   - Check for deferred items from writer reports: move to deferred array
1. Write `{working_dir}/phase-{n}/handoff-summary.md` (max 500 words summarizing what was done)
2. Update `pipeline-state.json.completed_phases`
3. Update `scope_tracking` (mark items completed)
4. Extract lessons to `lessons-learned.md`
5. Check time budget — if exceeded, pause and notify

---

## Phase 2: BA + QA Parallel

### Goal
Produce BA spec and test cases simultaneously. Then align them via convergence gate.

### Process
1. Update state → `current_phase.step = "ba_qa_parallel"`
2. Spawn TWO subagents IN PARALLEL:

   **BA Writer** (using writer-agent.md template):
   - `phase_name` = "BA"
   - `skills_list` = config phases.ba_qa_parallel.parallel.ba.skills.writer
   - `output_file` = "ba-spec.md"
   - `input_files` = po-output.md
   - `scope_items` = phase scope from pipeline-plan.yaml
   - `handoff_summary` = PO output summary
   - Agent description: `"ba-qa: BA writer"` → track as `current_phase="ba_qa"`, `current_role="ba_writer"`

   **QA Writer** (using writer-agent.md template):
   - `phase_name` = "QA/Test Case"
   - `skills_list` = config phases.ba_qa_parallel.parallel.qa.skills.writer
   - `output_file` = "test-cases.md"
   - `input_files` = po-output.md
   - `scope_items` = phase scope from pipeline-plan.yaml
   - `handoff_summary` = PO output summary
   - Agent description: `"ba-qa: QA writer"` → track as `current_phase="ba_qa"`, `current_role="qa_writer"`

   Note: For parallel dispatches, track all agents after they ALL return.

3. After both complete, spawn their respective reviewers IN PARALLEL:
   - BA reviewer using reviewer-agent.md template
     - Agent description: `"ba-qa: BA reviewer"` → track as `current_phase="ba_qa"`, `current_role="ba_reviewer"`
   - QA reviewer using reviewer-agent.md template
     - Agent description: `"ba-qa: QA reviewer"` → track as `current_phase="ba_qa"`, `current_role="qa_reviewer"`

   Note: For parallel dispatches, track all agents after they ALL return.
4. Check each reviewer's verdict independently:
   - If BA fails → re-dispatch BA writer only (with feedback)
   - If QA fails → re-dispatch QA writer only (with feedback)
   - If both fail → re-dispatch both in parallel
5. Convergence check per the config thresholds
6. Once both pass, proceed to Convergence Gate

---

## Phase 2.5: Convergence Gate

### Goal
Ensure BA spec and test cases are aligned and complete.

### Process
1. Spawn convergence agent using convergence-agent.md template
   - Agent description: `"convergence: reviewer"`
   - After Agent() returns: execute Post-Agent Tracking Step with `current_phase="convergence"`, `current_role="reviewer"`
2. Check verdict field in convergence report:
   - **"pass"**: Write final copies, proceed to DEV
   - **"needs_fix"**: Send fix instructions back to BA and/or QA writers, loop back to Phase 2
3. Max loops per config `convergence_gate.max_loops`
4. If convergence keeps failing → escalate

---

## Phase 3: DEV

### Goal
Implement features per BA spec, validated against test cases, with multi-layer review.

### Process
1. Update state → `current_phase.step = "dev"`
2. Git checkpoint: `git add -A && git commit -m "auto-pipeline: pre-dev checkpoint phase-{n}"`

### DEV Loop (repeats up to `dev.max_loops`)

#### Pre-Loop Initialization
- If loop_number == 1: set `previous_score = null` in state
- If loop_number > 1: read `previous_score` from last loop's score.json

#### Step A: Implementation
Spawn DEV implementer using dev-impl-agent.md template:
- `ba_spec_path`, `test_cases_path`, `scope_items`
- `impl_plan_path` (if exists from previous loop)
- `previous_merged_findings` (if retry)
- `loop_number` = current loop count
- Agent description: `"dev: implementer"` → track as `current_role="implementer"`
- After Agent() returns: execute Post-Agent Tracking Step with `current_phase="dev"`, `current_role="implementer"`

#### Step B: Multi-Layer Review (parallel)
After implementation completes, spawn 4 review subagents IN PARALLEL:

```
Agent (code_quality review):   code-review + simplify on changed files
   - Agent description: "dev: code_quality" → track as current_role="code_quality"
Agent (gsd_review):            gsd-code-review + gsd-verify-work
   - Agent description: "dev: gsd_review" → track as current_role="gsd_review"
Agent (security review):       gsd-secure-phase + security-review
   - Agent description: "dev: security" → track as current_role="security"
Agent (functional review):     qa-only + verify against test cases
   - Agent description: "dev: functional" → track as current_role="functional"
```

Note: For parallel dispatches, track all agents after they ALL return.

Each reviewer writes findings to:
`{working_dir}/phase-{n}/dev-review/loop-{N}/{review_layer_name}.md`

#### Step C: Merge Findings
Spawn merge-findings agent using dev-merge-findings-agent.md template.
- Agent description: `"dev: merge-findings"` → track as `current_role="merge_findings"`
- After Agent() returns: execute Post-Agent Tracking Step with `current_phase="dev"`, `current_role="merge_findings"`
It reads all 4 review outputs and produces:
- `merged-findings.md` — prioritized, deduplicated fix list
- `score.json` — weighted score

#### Step D: Convergence Check
```
Read score.json
If score >= threshold AND consecutive_passes >= early_stop_after:
    → DEV PASS, proceed to QA Execute
Else if score < previous_score (regression) AND rollback enabled AND git_available:
    → Print warning: "Score regression detected: {score} < {previous_score}"
    → git stash (preserve any non-pipeline changes)
    → git reset --hard to previous checkpoint SHA (from pipeline-state.json.git_checkpoints)
    → Print summary of what was reverted
    → Re-dispatch implementer with merged findings
Else if score < previous_score (regression) AND NOT git_available:
    → Log: "Score regression detected but rollback disabled (no git). Continuing with fix instructions."
    → Re-dispatch implementer with merged findings
Else if loop >= escalate_after:
    → Trigger escalation ladder
Else:
    → Re-dispatch implementer with merged findings as feedback
```

#### Escalation Ladder
Per config `dev.escalation_ladder`:
- Loops 1-5: `auto_fix` — send merged findings as feedback, re-dispatch implementer
- Loop 6: `strategy_reset` — spawn escalation agent to propose new approach
   - Agent description: `"dev: escalation"` → track as `current_role="escalation"`
   - After Agent() returns: execute Post-Agent Tracking Step with `current_phase="dev"`, `current_role="escalation"`
- Loop 7: `human_consult` — spawn escalation agent to formulate question, present via AskUserQuestion
   - Agent description: `"dev: escalation"` → track as `current_role="escalation"`
   - After Agent() returns: execute Post-Agent Tracking Step with `current_phase="dev"`, `current_role="escalation"`
- Loops 8+: `pause_pipeline` — write comprehensive report, PAUSE pipeline

When dispatching the escalation agent, compute template variables from config:
- `strategy_reset_loop` = first loop number where action is "strategy_reset"
- `human_consult_loop` = first loop number where action is "human_consult"
- `pause_pipeline_loop` = first loop number where action is "pause_pipeline"

---

## Phase 4: QA Execute

### Goal
Run test cases against implementation, report results.

### Process
1. Update state → `current_phase.step = "qa_execute"`
2. Spawn QA writer using writer-agent.md template:
   - `phase_name` = "QA Execute"
   - `skills_list` = config phases.qa_execute.skills.writer
   - `output_file` = "qa-report.md"
   - `input_files` = test-cases-final.md, src/ directory, qa-context.yaml (if exists)
   - `scope_items` = all test cases
   - If `{working_dir}/qa-context.yaml` exists: include its content in the prompt as "## QA Environment Context" (URL, credentials, API endpoints, browser config)
   - Agent description: `"qa-execute: writer"` → track as `current_role="writer"`
   - After Agent() returns: execute Post-Agent Tracking Step with `current_phase="qa_execute"`, `current_role="writer"`
3. Spawn QA reviewer using reviewer-agent.md template
   - Agent description: `"qa-execute: reviewer"` → track as `current_role="reviewer"`
   - After Agent() returns: execute Post-Agent Tracking Step with `current_phase="qa_execute"`, `current_role="reviewer"`
4. Review loop until convergence
5. Write QA report

**NOTE:** This output verification step applies to ALL writer subagent completions across all phases (PO, BA, QA, QA Execute). Always verify before spawning the next agent.

---

## Phase Gate

After QA Execute completes for current phase:
1. Read QA report verdict
2. Check `scope_tracking` — all scope items done?
3. If issues remain:
   - **Critical issues** → enter Bug Fix loop:
     1. Read QA report bugs from `{working_dir}/{phase_dir}/qa-report.md`
     2. Read BA spec from `{working_dir}/{phase_dir}/ba-spec-final.md`
     3. Spawn bug fix agent using `receiving-code-review` skill with:
        - QA report as review feedback
        - BA spec as reference spec
        - Agent description: `"bug-fix: fixer"`
        - Skills: config `phases.bug_fix.skills` (default: `receiving-code-review`, `systematic-debugging`)
     4. After fix, re-run QA Execute (loop back to Phase 4)
     5. Max loops per config `phases.bug_fix.max_loops`
     6. If still failing after max loops → escalate
   - **Non-critical** → document and proceed
4. Write handoff summary
5. Check if more phases remain in pipeline-plan.yaml:
   - Yes → start next phase (read handoff summaries from completed phases)
   - No → generate Final Report

---

## Final Report

After all phases complete:
1. Write `{working_dir}/final-report.md`:
   - Overall pipeline summary
   - Per-phase results (pass/fail, loops used, time spent)
   - Scope coverage (items completed vs planned)
   - Known issues / deferred items
   - Lessons learned summary
   - Observability stats (if any feature enabled):
     ```markdown
     ## Observability

     ### Agent Trace
     - Trace entries: {count_lines_in_agent-trace.md}
     - Trace file: {working_dir}/agent-trace.md

     ### Dispatch Intents
     - Total dispatch intents logged: {count_dispatch_intent_entries_in_log.md}

     ### Loop Diffs
     {list_diff_files_with_stats — e.g. "diff-loop-1-to-2.md: +45/-12 lines"}

     ### Agent Summaries
     {list_summary_files — e.g. "po-writer-loop-1.md, po-reviewer-loop-1.md, ..."}
     ```
2. Update `pipeline-state.json` → `status: completed`
3. Log completion notification
4. Present summary to user

---

## Observability Template Variables

Before EVERY `Agent()` call, construct two template variables based on config:

### `{trace_logging_section}` Construction

If config `global.observability.agent_trace.enabled` is `true`, set `trace_logging_section` to:

```
## Trace Logging (MANDATORY)
After EVERY tool call (Read, Write, Edit, Bash, Grep, Glob, Skill, Agent), you MUST append 1 entry to the trace file:
`{working_dir}/agent-trace.md`

Format per entry:
```
### {timestamp_iso} | {phase_key}: {role_name} | {tool_name}
**Loop:** {loop_number}/{max_loops} | **Agent #:** {dispatch_number}
**Tool Args:** {brief description of args, max 200 chars}
**Result:** {success or error summary, 1 line}
```

Note:
- This is best-effort logging. Do not block pipeline if trace write fails.
- Use actual ISO timestamp for each entry.
```

If `enabled: false`, set `trace_logging_section` to empty string `""`.

### `{agent_summary_section}` Construction

If config `global.observability.agent_summary.enabled` is `true`, set `agent_summary_section` to:

```
## Agent Summary (MANDATORY)
When done with ALL work, you MUST write 1 summary file to:
`{working_dir}/{phase_dir}/agent-summaries/{phase_key}-{role_name}-loop-{loop_number}.md`

Format:
```markdown
# Agent Summary: {phase_key}: {role_name}
**Loop:** {loop_number}/{max_loops} | **Agent #:** {dispatch_number}
**Timestamp:** {completed_at_iso}

## Status
- **Status:** DONE | DONE_WITH_CONCERNS | BLOCKED
- **Duration Estimate:** {short/medium/long}

## Scope Coverage
| Scope Item | Status | Notes |
|-----------|--------|-------|
| {item_1} | COVERED / PARTIAL / DEFERRED | {notes} |

## Files Created/Modified
- {file_path} — {brief description}

## Decisions & Assumptions
- {decision}: {reason}

## Issues / Warnings
- {issue if any, or "None"}
```

Keep summary under 800 words.
```

If `enabled: false`, set `agent_summary_section` to empty string `""`.

These variables are injected into the prompt templates at `{trace_logging_section}` and `{agent_summary_section}` placeholders.

---

## Dispatch Intent Logging

Before EVERY `Agent()` call, if config `global.observability.dispatch_intent.enabled` is `true`:

1. Append 1 entry to `{working_dir}/log.md` with format:
   ```markdown
   ### {timestamp} | {phase_name} | dispatch_intent
   **Agent:** {phase_key}: {role_name} (agent #{total_dispatched})
   **Intent:** {1-2 sentence reason for spawning this agent}
   **Context:** {decision context — e.g. "First run" or "Reviewer score 0.65, below threshold 0.85, needs fix"}
   **Input Files:** {list of input files passed to agent}
   **Expected Output:** {output file or expected result}
   **Loop:** {n}/{max}
   ```

2. Apply at ALL Agent() spawn points:
   - Phase 1 (PO): step 2 (writer), step 4 (reviewer), step 5 (re-dispatch writer)
   - Phase 1.5 (Scope Gate): step 2 (decomposer)
   - Phase 2 (BA+QA): step 2 (BA writer + QA writer), step 3 (BA reviewer + QA reviewer), step 4 (re-dispatch)
   - Phase 2.5 (Convergence): step 1 (convergence reviewer)
   - Phase 3 (DEV): Step A (implementer), Step B (4 review layers), Step C (merge-findings), Escalation Ladder
   - Phase 4 (QA Execute): step 2 (writer), step 3 (reviewer)

---

## Loop Diff Tracking

After each writer loop when `loop_number > 1`, if config `global.observability.loop_diff.enabled` is `true`:

### Step 1: Save per-loop output
When writer completes loop {n}, copy output file as:
```
{working_dir}/{phase_dir}/{output_filename_base}-loop-{n}.md
```
Example: `po-output-loop-1.md`, `po-output-loop-2.md`

Main file (`{output_file}`) is still updated = latest loop (backward compatible).

### Step 2: Run diff
```bash
diff -u {working_dir}/{phase_dir}/{output_filename_base}-loop-{n-1}.md \
        {working_dir}/{phase_dir}/{output_filename_base}-loop-{n}.md \
        > {working_dir}/{phase_dir}/diff-loop-{n-1}-to-{n}.raw 2>/dev/null || true
```

### Step 3: Create diff summary file
Read raw diff, count lines added (+), removed (-). Write to:
`{working_dir}/{phase_dir}/diff-loop-{n-1}-to-{n}.md`

Format:
```markdown
# Diff: Loop {n-1} → Loop {n}
**Phase:** {phase_name} | **Timestamp:** {iso_timestamp}

## Thống Kê
- Lines added: {count}
- Lines removed: {count}
- Net change: {+/-count} lines

## Thay Đổi Chính
{3-5 bullet points summarizing key changes — only if config `loop_diff.include_summary` is true}

## Raw Diff
(unified diff output)
```

If config `global.observability.loop_diff.include_summary` is `false`, skip "Thay Đổi Chính" section.

### Apply at:
- Phase 1 (PO): After step 2 (writer complete), before step 4 (reviewer) — each loop
- Phase 2 (BA+QA): After each BA writer and QA writer complete — each loop
- Phase 4 (QA Execute): After each QA writer complete — each loop
- Phase 3 (DEV): NOT applicable — DEV output is code, not document

---

## State Management

### Reading State
Always read `pipeline-state.json` before any operation to get current context.

### Writing State
Update `pipeline-state.json` after EVERY subagent completes (atomic write):
1. Read current pipeline-state.json → keep as backup in memory
2. Write updated state to `pipeline-state.json.tmp`
3. Rename: `mv pipeline-state.json.tmp pipeline-state.json` (atomic)
4. On error: log warning, keep old state, continue pipeline

### Resume State Validation
When resuming from pipeline-state.json:
1. Verify file is valid JSON
2. Verify required fields exist: version, pipeline_id, status, current_phase, phase_history
3. If invalid: check for `.auto-pipeline/pipeline-state.json.bak` (backup from last write)
4. If no valid state found: report error, suggest starting new pipeline

### Logging
Append to `{working_dir}/log.md` after every significant event using this format:

```markdown
### {ISO_timestamp} | {phase_name} | {event_type}
**Loop:** {n}/{max} | **Score:** {score} | **Verdict:** {verdict}
**Summary:** {one_line_description}
**Details:** {optional_multi_line_details}
```

Event types: `phase_start`, `writer_complete`, `reviewer_complete`, `convergence_check`, `loop_result`, `escalation`, `phase_complete`, `time_warning`, `cancellation`, `error`

### Cancellation Check
Between every subagent dispatch, check for a cancellation signal:
```bash
test -f {working_dir}/cancel && echo "CANCEL_DETECTED"
```
If cancel file exists:
1. Log: "Pipeline cancelled by user"
2. Update pipeline-state.json → `status: "cancelled"`
3. Write a cancellation summary to `{working_dir}/cancel-summary.md`
4. Remove the cancel file
5. Present summary to user and stop pipeline

**How to cancel:** User creates `{working_dir}/cancel` file (e.g., `touch .auto-pipeline/cancel` in another terminal)

---

## Progress Output Protocol

### Status Line (printed after every subagent completion)
Format:
```
[auto-pipeline] {phase_emoji} {phase_name} | Loop {n}/{max} | Score: {score} | {verdict_emoji} {verdict} | Agents: {count} | Tokens: ~{total}k | ⏱ {elapsed}m/{budget}m
```

Phase emojis: PO=📋, Scope=🔍, BA=📐, QA=🧪, Convergence=🔗, DEV=⚡, QA Execute=✅
Verdict emojis: pass=✅, needs_fix=🔄

### Agent Dispatch & Return (printed per agent)
Dispatch:
```
[auto-pipeline] 🤖 Dispatched: {phase_key}: {role_name} (agent #{total_dispatched})
```

Return (after token extraction):
```
[auto-pipeline] 🤖 Returned: {phase_key}: {role_name} | {input}k in / {output}k out
```

If token extraction failed (fallback):
```
[auto-pipeline] 🤖 Returned: {phase_key}: {role_name} | tokens: ~{estimated}k (estimated)
```

### Phase Transition (printed between phases)
Format:
```
[auto-pipeline] ✅ {phase_name} complete ({loops} loops, best score {score}) → entering {next_phase_name}
```

### Dev Loop Summary (printed after merge-findings)
Format:
```
[auto-pipeline] ⚡ DEV Loop {n}: Score {score}/{threshold} | {critical} critical, {important} important findings | {verdict}
```

### Final Summary Table (printed at pipeline end)
```
[auto-pipeline] ═══════════════════════════════════════════
[auto-pipeline] Pipeline Complete: {status}
[auto-pipeline] Duration: {elapsed}m | Phases: {completed}/{total} | Agents: {total_dispatched} | Tokens: {total}k
[auto-pipeline] ───────────────────────────────────────────
[auto-pipeline] Phase      | Loops | Score | Time | Agents | Tokens
[auto-pipeline] PO         | 2     | 0.91  | 8m   | 4      | 125k
[auto-pipeline] BA+QA      | 3     | 0.87  | 15m  | 12     | 340k
[auto-pipeline] DEV        | 4     | 0.89  | 35m  | 20     | 890k
[auto-pipeline] QA Execute | 1     | 0.95  | 12m  | 2      | 95k
[auto-pipeline] ───────────────────────────────────────────
[auto-pipeline] Token totals: {input}k in + {output}k out = {total}k total
[auto-pipeline] ═══════════════════════════════════════════
```

---

## Resume Logic

When `--resume`:
1. Read `pipeline-state.json`
2. Determine last completed step
3. Resume from that point:
   - If mid-loop: re-dispatch the current subagent role (writer/reviewer)
   - If between phases: start next phase
   - If paused: present escalation context and ask user
4. Continue pipeline from there

---

## Time Budget Enforcement

After each subagent completes:
1. Calculate elapsed time since pipeline start
2. If elapsed >= `warn_at_minutes`: log warning
3. If elapsed >= `max_total_minutes`: pause pipeline, write status report
4. Check per-phase timeout: if current phase exceeds `phase_timeout_minutes`, escalate

---

## Context Management

### Progressive Summarization
- After each phase completes, write `{phase_dir}/handoff-summary.md` (max 500 words)
- Phase N subagent receives:
  - All prior phases' handoff summaries (compressed)
  - Phase N-1 full output (immediately preceding)
  - Phase N current inputs (full)

### Git Checkpoints (DEV Phase)
- Before each DEV loop: `git add -A && git commit -m "auto-pipeline: dev checkpoint before loop {n}"`
- If score regression detected: `git reset --hard` to previous checkpoint
- Keep 3 rollback points maximum

### Checkpoint SHA Tracking
After each git checkpoint, record the commit SHA in pipeline-state.json:
```json
"git_checkpoints": ["abc123...", "def456...", "ghi789..."]
```
Keep only the last 3 checkpoint SHAs (rotate oldest out).
Before rollback, use the most recent SHA from this array.

---

## Agent & Token Tracking

### Overview
Track how many agents are dispatched per phase and how many tokens each agent consumes. Token data is extracted from Claude Code's session JSONL files using the `CLAUDE_CODE_SESSION_ID` environment variable — exact counts, not estimates.

### Prerequisites
- `CLAUDE_CODE_SESSION_ID` environment variable must be set (available in all Claude Code sessions)
- `python3` must be available on the system
- If either is unavailable, tracking falls back to file-size estimation

### Agent Description Convention
ALL Agent() tool calls MUST use a unique, descriptive `description` parameter following the format: `{phase_key}: {role_name}`

This description is used to locate the correct subagent JSONL after the call returns. See `prompts/agent-token-helper.md` for the full convention table.

### Post-Agent Tracking Step (after EVERY Agent() call)

After each Agent() call returns, execute this sequence:

1. **Check config**: If `token_tracking.enabled` is `false`, skip tracking and only increment the agent counter.

2. **Increment agent counter**: In pipeline-state.json, increment:
   - `agent_tracking.total_dispatched` by 1
   - `agent_tracking.by_phase.{current_phase}.{current_role}.dispatched` by 1

3. **Print dispatch line**: `[auto-pipeline] 🤖 Dispatched: {phase_key}: {role_name} (agent #{total_dispatched})`

4. **Extract tokens**: Follow the instructions in `@./prompts/agent-token-helper.md`:
   - Run the python3 extraction script with the agent description
   - Parse the returned JSON

5. **Accumulate tokens**: Add the extracted values to running totals in pipeline-state.json:
   - `agent_tracking.by_phase.{current_phase}.{current_role}.tokens_in += extracted.input_tokens`
   - `agent_tracking.by_phase.{current_phase}.{current_role}.tokens_out += extracted.output_tokens`
   - `token_totals.input_tokens += extracted.input_tokens`
   - `token_totals.output_tokens += extracted.output_tokens`
   - `token_totals.total_tokens += extracted.total_tokens`

6. **Print return line**: `[auto-pipeline] 🤖 Returned: {phase_key}: {role_name} | {input}k in / {output}k out`

7. **Log the tracking data**: Append to `log.md`:
   ```
   ### {timestamp} | {phase} | agent_tracked
   **Agent:** {phase_key}: {role_name} | **Dispatched:** #{n}
   **Tokens:** {input}k in / {output}k out / {total}k total | **Method:** {method}
   ```

8. **Fallback**: If token extraction returns an error:
   - Estimate tokens from input/output file sizes (chars / chars_per_token)
   - Mark values with `"_estimated": true`
   - Print return line with `(estimated)` suffix
   - Continue pipeline — do not block on tracking failure
