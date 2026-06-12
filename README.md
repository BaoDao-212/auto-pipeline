# Auto-Pipeline

Pipeline phát triển phần mềm tự động chạy qua nhiều giai đoạn, mỗi giai đoạn được thực thi bởi các subagent riêng biệt với vòng lặp review cho đến khi đạt chất lượng yêu cầu.

> Superpowers skill cho Claude Code CLI

## Cài đặt

```bash
git clone git@github.com:BaoDao-212/auto-pipeline.git ~/.claude/skills/auto-pipeline
```

## Sử dụng

```bash
# Chạy pipeline cơ bản
/auto-pipeline "Build tính năng đăng nhập bằng Google OAuth"

# Chạy với context QA (URL, credentials)
/auto-pipeline "Build tính năng ABC" --context ./qa-context.yaml

# Resume pipeline bị gián đoạn
/auto-pipeline --resume

# Chỉ chạy 1 phase cụ thể
/auto-pipeline --phase dev --input path/to/spec.md

# Bỏ qua scope gate (ép 1 phase)
/auto-pipeline "Task nhỏ" --no-scope-gate

# Dùng config custom
/auto-pipeline "Task" --config ./my-config.yaml
```

## Quy trình Pipeline

```
PO → Scope Gate → BA+QA (song song) → Convergence → DEV → QA Execute → [Bug Fix] → Final Report
```

### Các giai đoạn

| Giai đoạn | Mô tả | Skills sử dụng |
|-----------|--------|---------------|
| **1. PO** | Hỏi đáp, làm rõ requirements, chốt hướng đi | `office-hours`, `brainstorming` |
| **2. Scope Gate** | Phân tích xem cần chia thành mấy phase (max 5 features/phase) | — |
| **3. BA** | Viết BA spec chuẩn từ PO output | `brainstorming` |
| **3. SIT** | Viết Manual Test Cases (+ API test) từ PO output *(chạy song song với BA)* | `brainstorming` |
| **4. Convergence** | Đảm bảo BA spec và test cases khớp nhau | — |
| **5. DEV** | Implement code, multi-layer review (4 layers //) | Xem bên dưới |
| **6. QA Execute** | Chạy test cases trên app thật (có URL/credentials) | `qa`, `qa-only` |
| **7. Bug Fix** | Sửa bugs từ QA report | `receiving-code-review`, `systematic-debugging` |

### DEV: Task nhỏ vs Task lớn

**Task nhỏ** (áng áng nằm trong context window):
```
/writing-plan → /subagent-driven-development
```

**Task lớn** (cần phân tách):
```
/gsd-map-codebase → /gsd-new-project → /gsd-plan-phase → /writing-plan → /subagent-driven-development
```
Lặp lại `gsd-plan-phase → writing-plan → subagent` cho đến khi hết phase.

### DEV Review Layers (chạy song song)

| Layer | Skills | Checks |
|-------|--------|--------|
| Code Quality | `code-review`, `simplify` | Bugs, dead code, reuse |
| GSD Review | `gsd-code-review`, `gsd-verify-work` | Phase goal, spec compliance |
| Security | `gsd-secure-phase`, `security-review` | Vulnerabilities, auth |
| Functional | `qa-only`, `verify` | Test case pass, no crashes |

## QA Context File

Tạo file `qa-context.yaml` để truyền thông tin môi trường QA:

```yaml
qa_environment:
  url: "https://staging.example.com"
  credentials:
    username: "admin"
    password: "***"
  api_base: "https://api.staging.example.com"
  browser: "chrome"
  notes: "Sử dụng account admin để test full flow"
```

```bash
/auto-pipeline "Build ABC" --context ./qa-context.yaml
```

## Observability

Pipeline tạo các file observability trong `.auto-pipeline/`:

| File | Mô tả | Điều khiển bởi |
|------|--------|---------------|
| `agent-trace.md` | Log mọi tool call của mỗi subagent | `observability.agent_trace.enabled` |
| `log.md` | Dispatch intent — TẠI SAO spawn mỗi agent | `observability.dispatch_intent.enabled` |
| `diff-loop-*.md` | So sánh output giữa các review loop | `observability.loop_diff.enabled` |
| `agent-summaries/` | Mỗi agent tự tóm tắt khi hoàn thành | `observability.agent_summary.enabled` |

Tất cả **bật mặc định**, có thể tắt từng cái trong config.

## Escalation

Khi phase không converge sau nhiều loops:

| Loop | Action | Điều gì xảy ra |
|------|--------|---------------|
| 1-5 | Auto-fix | Reviewer feedback → retry |
| 6 | Strategy reset | Agent đề xuất cách tiếp cận khác |
| 7 | Human consult | Hỏi 1 câu focused cho user |
| 8+ | Pause pipeline | Full status report, chờ human quyết định |

## Cấu trúc thư mục

```
auto-pipeline/
├── README.md
├── SKILL.md                          # Main skill — orchestrator logic
├── config/
│   └── default-config.yaml           # Default configuration
└── prompts/
    ├── writer-agent.md               # Writer template (PO, BA, QA, QA Execute)
    ├── reviewer-agent.md             # Reviewer template
    ├── scope-gate-agent.md           # Scope decomposition template
    ├── convergence-agent.md          # BA-QA convergence template
    ├── dev-impl-agent.md             # DEV implementation template
    ├── dev-merge-findings-agent.md   # DEV review merger template
    ├── escalation-agent.md           # Escalation handler template
    ├── agent-token-helper.md         # Token extraction helper
    └── final-report-template.md      # Final report template
```

## Output artifacts

```
.auto-pipeline/
├── pipeline-state.json               # Pipeline state (atomic writes)
├── pipeline-config.yaml              # Resolved config
├── pipeline-plan.yaml                # Scope decomposition plan
├── log.md                            # Full log + dispatch intents
├── agent-trace.md                    # Agent tool call trace
├── qa-context.yaml                   # QA environment (nếu có)
├── lessons-learned.md                # Cross-phase knowledge
├── cancel                            # touch file này để hủy
├── phase-{n}/
│   ├── po-output.md
│   ├── ba-spec-final.md
│   ├── test-cases-final.md
│   ├── qa-report.md
│   ├── handoff-summary.md
│   ├── diff-loop-*.md
│   ├── agent-summaries/
│   └── dev-review/
│       └── loop-{N}/
└── final-report.md
```

## Hủy pipeline đang chạy

```bash
touch .auto-pipeline/cancel
```

## Troubleshooting

| Vấn đề | Giải pháp |
|---------|----------|
| Output tiếng Việt | Set `global.language: en` trong config |
| BA/QA keep looping | Lower `convergence.score_threshold` xuống 0.75 |
| Skill not found | Missing optional skills auto-skip. Required skills cần cài plugin |
| Resume after crash | `/auto-pipeline --resume` |
| Pipeline paused loop 8+ | Đọc `escalation-pause-report.md` trong phase directory |

## License

MIT
