# Agent Token Extraction Helper

Use this helper after every Agent() call to extract exact token usage from the subagent's JSONL transcript file.

---

## Agent Description Convention

ALL Agent() calls MUST use a unique `description` parameter following this format:
```
{phase_key}: {role_name}
```

This description is used to match the subagent's `.meta.json` file for token extraction.

### Convention Table

| Phase Key | Role Names | Examples |
|-----------|------------|---------|
| `po` | `writer`, `reviewer` | `"po: writer"`, `"po: reviewer"` |
| `scope-gate` | `decomposer` | `"scope-gate: decomposer"` |
| `ba-qa` | `BA writer`, `QA writer`, `BA reviewer`, `QA reviewer` | `"ba-qa: BA writer"` |
| `convergence` | `reviewer` | `"convergence: reviewer"` |
| `dev` | `implementer`, `code_quality`, `gsd_review`, `security`, `functional`, `merge-findings`, `escalation` | `"dev: implementer"` |
| `qa-execute` | `writer`, `reviewer` | `"qa-execute: writer"` |

**IMPORTANT:** Descriptions must be unique within a pipeline run. If the same role is dispatched multiple times (loops), the `.meta.json` files will have different hashes, so description matching still works.

---

## Token Extraction Script

After each Agent() call returns, run this Bash command to extract token usage:

```bash
python3 -c "
import json, os, glob, sys

# Derive subagents directory from environment
home = os.path.expanduser('~')
cwd = os.getcwd()
project_dir = '-' + cwd.replace('/', '-').lstrip('-')
session_id = os.environ.get('CLAUDE_CODE_SESSION_ID', '')
subagents_dir = os.path.join(home, '.claude', 'projects', project_dir, session_id, 'subagents')

# The target description must match the Agent() description parameter exactly
target_description = sys.argv[1] if len(sys.argv) > 1 else ''

if not session_id:
    print(json.dumps({'error': 'CLAUDE_CODE_SESSION_ID not set', 'method': 'file_size_fallback'}))
    exit(0)

if not target_description:
    print(json.dumps({'error': 'No description provided'}))
    exit(0)

# Find matching meta.json (use the LAST match for parallel agents)
agent_jsonl = None
matches = []
for meta_file in glob.glob(os.path.join(subagents_dir, '*.meta.json')):
    try:
        with open(meta_file) as f:
            meta = json.loads(f.read())
        if meta.get('description') == target_description:
            candidate = meta_file.replace('.meta.json', '.jsonl')
            if os.path.exists(candidate):
                matches.append((os.path.getmtime(candidate), candidate))
    except:
        pass

if not matches:
    print(json.dumps({'error': 'subagent JSONL not found', 'description': target_description}))
    exit(0)

# Use the most recently modified match (handles parallel agents with same description)
matches.sort(key=lambda x: x[0], reverse=True)
agent_jsonl = matches[0][1]

# Sum usage across ALL assistant turns in the subagent
total_input = 0
total_output = 0
total_cache_create = 0
total_cache_read = 0
with open(agent_jsonl) as f:
    for line in f:
        try:
            obj = json.loads(line)
            # Usage can be at message level or at top level
            usage = obj.get('usage') or obj.get('message', {}).get('usage', {})
            if usage and isinstance(usage, dict) and 'input_tokens' in usage:
                total_input += usage.get('input_tokens', 0)
                total_cache_create += usage.get('cache_creation_input_tokens', 0)
                total_cache_read += usage.get('cache_read_input_tokens', 0)
                total_output += usage.get('output_tokens', 0)
        except:
            pass

effective_input = total_input + total_cache_create + total_cache_read
print(json.dumps({
    'input_tokens': effective_input,
    'output_tokens': total_output,
    'total_tokens': effective_input + total_output,
    'raw_input_tokens': total_input,
    'cache_creation_tokens': total_cache_create,
    'cache_read_tokens': total_cache_read,
    'method': 'jsonl'
}))
"
```

Pass the agent description as the first argument:
```bash
python3 -c "..." "po: writer"
```

---

## Interpreting the Output

The script returns JSON:
```json
{
  "input_tokens": 72000,
  "output_tokens": 3000,
  "total_tokens": 75000,
  "raw_input_tokens": 20000,
  "cache_creation_tokens": 0,
  "cache_read_tokens": 52000,
  "method": "jsonl"
}
```

- `input_tokens`: **effective** input = raw input + cache creation + cache read (all cost money)
- `output_tokens`: total output tokens generated
- `total_tokens`: sum of effective input + output
- `method`: `"jsonl"` means exact extraction, `"file_size_fallback"` means estimated

---

## Fallback: File-Size Estimation

If the script returns an error (`CLAUDE_CODE_SESSION_ID not set`, `subagent JSONL not found`), estimate tokens from file sizes:

```bash
# Estimate input tokens: sum character count of all input files, divide by chars_per_token
wc -c {input_file_1} {input_file_2} ... | tail -1 | awk "{print int(\$1 / {chars_per_token})}"

# Estimate output tokens: sum character count of output files, divide by chars_per_token
wc -c {output_file} | awk "{print int(\$1 / {chars_per_token})}"
```

Mark fallback values with `"_estimated": true` in pipeline-state.json.

---

## Token Formatting Helper

Format large token counts for display:
- `< 1000`: show as-is (e.g., `850`)
- `1000-999999`: show as `Xk` (e.g., `45k`, `1.2k`)
- `>= 1,000,000`: show as `Xm` (e.g., `1.5m`)

```bash
python3 -c "
n = {token_count}
if n < 1000: print(str(n))
elif n < 1000000: print(f'{n/1000:.1f}k'.replace('.0k','k'))
else: print(f'{n/1000000:.1f}m'.replace('.0m','m'))
"
```
