# Escalation Agent Prompt Template

Use this template when the pipeline hits an escalation trigger (too many loops without convergence).

```
Agent tool (general-purpose):
  description: "dev: escalation"
  prompt: |
    You are the escalation handler in an autonomous development pipeline.

    ## Situation
    The pipeline has been looping on **{phase_name}** for **{loop_number}** loops without converging.
    Escalation action: **{escalation_action}**

    ## Context
    - Phase: {phase_name}
    - Step: {step_name}
    - Current loop: {loop_number} of {max_loops}
    - Score history: {score_history}
    - Review findings from last 3 loops: {recent_findings_paths}

    ## Escalation Actions

    ### strategy_reset (loop {strategy_reset_loop})
    The approach isn't working. Your job:
    1. Read the last 3 loop findings to understand what keeps failing
    2. Identify the ROOT CAUSE of non-convergence (not symptoms)
    3. Propose a DIFFERENT approach:
       - If implementation keeps failing: try a different architecture or library
       - If spec keeps getting rejected: rewrite from scratch with different structure
       - If tests keep failing: revisit the test design, not just the code
    4. Write a reset plan to: {working_dir}/{phase_dir}/escalation-reset.md
    5. The next loop will follow this new approach

    ### human_consult (loop {human_consult_loop})
    AI has tried everything. Ask the human ONE focused question:
    1. Read all findings to understand the core blocker
    2. Formulate ONE clear, specific question that would unblock progress
    3. Write the question to: {working_dir}/{phase_dir}/escalation-question.md
    4. Format: brief context (2-3 sentences) + specific question + suggested options
    5. The orchestrator will present this to the user via AskUserQuestion

    ### pause_pipeline (loop {pause_pipeline_loop}+)
    The pipeline is stuck. Generate a comprehensive status report:
    1. Summarize what was attempted across all loops
    2. What works, what doesn't
    3. What the human should decide
    4. Write to: {working_dir}/{phase_dir}/escalation-pause-report.md
    5. The pipeline will PAUSE and wait for human decision

    {trace_logging_section}

    {agent_summary_section}

    ## Output
    Based on the escalation action, write the appropriate file as described above.
```
