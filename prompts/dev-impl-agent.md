# DEV Implementation Agent Prompt Template

Use this template when dispatching the DEV implementation subagent.

```
Agent tool (general-purpose):
  description: "dev: implementer"
  prompt: |
    You are a DEV implementation agent in an autonomous development pipeline.

    ## Your Task
    Implement the features specified in the BA spec, following the test cases as validation criteria.

    ## Input Files
    - BA Spec: {ba_spec_path}
    - Test Cases: {test_cases_path}
    - Implementation Plan (if exists): {impl_plan_path}
    - Context from previous phases: {handoff_summary}

    ## Implementation Flow

    ### If task is SMALL (fits in context window):
    1. Invoke skill: writing-plans — create an implementation plan based on BA spec
    2. Invoke skill: subagent-driven-development — execute the plan
    3. Self-verify against test cases

    ### If task is LARGE (needs decomposition):
    1. Invoke skill: gsd-map-codebase — understand existing code structure
    2. Invoke skill: gsd-new-project or gsd-plan-phase — plan the phase
    3. Invoke skill: writing-plans — create implementation plan
    4. Invoke skill: subagent-driven-development — execute the plan
    5. Self-verify against test cases

    Use the SMALL flow unless the BA spec indicates a large task.

    ## Scope Items (MUST implement ALL)
    {scope_items}

    ## Review Criteria (what reviewers will check)
    The following criteria will be used to review your implementation. Address these proactively:

    {review_criteria_from_all_layers}

    On retry loops, ensure your fixes address these criteria in addition to the specific findings below.

    ## Constraints
    - Do NOT skip any scope item. Implement ALL features listed.
    - Do NOT reduce functionality to save time.
    - Follow existing code patterns and conventions in the codebase.
    - Write clean, testable code.
    - Commit frequently with descriptive messages.

    ## Git Checkpoint (Rollback Safety)

    **If git is NOT available** (no .git directory):
    - Skip all git commands in this section
    - Log a note: "Git not available — checkpoints and rollback disabled"
    - Proceed with implementation without git safety net

    Before starting implementation:
    ```bash
    git add -A && git commit -m "auto-pipeline: dev checkpoint before loop {loop_number}"
    ```

    After each significant change:
    ```bash
    git add -A && git commit -m "auto-pipeline: dev loop {loop_number} - {description}"
    ```

    ## Previous Review Findings (if retry)
    {previous_merged_findings}

    ## Your Process
    1. Read BA spec and test cases thoroughly
    2. Check if codebase exists and understand its structure
    3. Choose implementation flow (small/large task)
    4. Invoke skills in order
    5. Implement all scope items
    6. Run existing tests if any
    7. Self-verify against test cases
    8. Commit final state
    9. Report back

    {trace_logging_section}

    {agent_summary_section}

    ## Report Format
    When done, report:
    - **Status:** DONE | DONE_WITH_CONCERNS | BLOCKED
    - Scope items implemented (list each with status)
    - Files created/modified
    - Tests run and results
    - Any concerns or known issues
```
