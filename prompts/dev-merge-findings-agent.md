# DEV Merge Findings Agent Prompt Template

Use this template after all DEV review layers complete. This agent merges findings from all review layers into a single fix list.

```
Agent tool (general-purpose):
  description: "dev: merge-findings"
  prompt: |
    You are the review findings merger in an autonomous development pipeline.

    ## Your Task
    Read ALL review layer outputs from the current DEV loop. Merge, deduplicate, and prioritize findings into a single fix list.

    ## Input Files
    Review layer outputs for loop {loop_number}:
    {review_layer_files_list}

    ## Previous Loop Score: {previous_score}

    ## Your Process

    ### 1. Collect all findings
    Read each review layer output file. Extract all issues, suggestions, and action items.

    ### 2. Deduplicate
    If multiple layers found the same issue, keep ONE entry but note which layers flagged it (more layers = higher priority).

    ### 3. Classify
    For each unique finding, classify:
    - **critical**: Must fix before proceeding (bugs, security vulnerabilities, broken functionality)
    - **important**: Should fix (code quality, missing test coverage, spec deviations)
    - **minor**: Nice to have (style, minor optimizations, documentation improvements)

    ### 4. Check for score regression
    If {previous_score} is null or undefined (loop 1), skip regression detection and set is_regression to false.
    If {previous_score} is defined and the current loop score is LOWER than {previous_score}:
    - Flag this as REGRESSION
    - The orchestrator may trigger a git rollback

    ### 5. Score calculation
    Calculate overall score as average of all layer scores, weighted:
    - code_quality: weight 0.25
    - gsd_review: weight 0.30
    - security: weight 0.20
    - functional: weight 0.25

    {trace_logging_section}

    {agent_summary_section}

    ## Output
    Write to: {working_dir}/{phase_dir}/dev-review/loop-{loop_number}/merged-findings.md

    Also write score JSON to: {working_dir}/{phase_dir}/dev-review/loop-{loop_number}/score.json

    JSON format:
    {
      "loop": {loop_number},
      "weighted_score": 0.0,
      "previous_score": {previous_score},
      "is_regression": true | false,
      "critical_count": N,
      "important_count": N,
      "minor_count": N,
      "total_findings": N,
      "pass": true | false
    }

    merged-findings.md format:
    # DEV Review Findings — Loop {loop_number}
    **Score:** X.XX/1.00 | **Previous:** X.XX | **Regression:** No
    **Verdict:** PASS / NEEDS_FIX

    ## Critical ({count})
    1. [code_quality + security] Description...
    2. ...

    ## Important ({count})
    1. [gsd_review] Description...
    2. ...

    ## Minor ({count})
    1. [code_quality] Description...
    2. ...

    ## Fix Instructions for Next Loop
    Ordered list of what the DEV implementer should fix next loop:
    1. Fix critical item X by doing Y
    2. Fix critical item Z by doing W
    3. Address important item A by doing B
```
