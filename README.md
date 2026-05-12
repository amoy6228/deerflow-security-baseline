# DeerFlow Security Baseline | DeerFlow 安全配置基线

> Security configuration baseline checklist for **DeerFlow 2.0** — an AI super-agent system built on LangGraph.

Security baseline checklist covering 21 configuration items across authentication, sandbox isolation, tool guardrails, secrets management, and more. Each item includes default value, recommended value, prohibited value, and risk analysis — designed for security operations and compliance audit.

DeerFlow 安全配置基线检查清单，涵盖认证授权、沙箱隔离、工具护栏、密钥管理等 21 项配置项，每项含默认值、推荐值、禁止值及风险说明，适用于安全运营与研发合规审查。

---

## What is DeerFlow? | DeerFlow 是什么？

DeerFlow is an open-source AI super-agent platform ([GitHub](https://github.com/bytedance/deer-flow)) that orchestrates multiple LLM models and tools through a LangGraph-based agent runtime. Its architecture consists of:

- **Gateway API** (FastAPI) — REST API + embedded agent runtime
- **Frontend** (Next.js) — Web interface
- **Nginx** — Unified reverse proxy
- **Sandbox** — Docker/Kubernetes isolation for tool execution

This baseline addresses the unique security challenges of AI agent systems: autonomous tool execution, prompt injection persistence, sandbox escape, and credential exposure.

DeerFlow 是基于 LangGraph 的开源 AI 超级 Agent 平台，采用 Gateway + Frontend + Nginx + Sandbox 全栈架构。本基线针对 AI Agent 系统特有的安全挑战：自主工具执行、提示词注入持久化、沙箱逃逸、凭证泄露等。

---

## Files | 文件说明

| File | Description |
|------|-------------|
| `DeerFlow 安全基线配置文档 V1.0.docx` | Full security baseline document (Word format, 21 items with config examples, risk analysis, and default values) |
| `DeerFlow安全配置基线.xlsx` | Security baseline checklist spreadsheet (Excel, 14 columns: rule ID, category, config path, recommended value, prohibited value, baseline requirement, etc.) |

---

## Configuration Overview | 配置项概览

### Mandatory Items | 强制配置项（13 项）

Items that **must** be configured — failure creates directly exploitable security risks.

| Rule ID | Item | Config Path | Recommended Value |
|---------|------|-------------|-------------------|
| DF-SEC-AUTH-001 | JWT Secret | `.env` → `AUTH_JWT_SECRET` | Fixed strong key (≥32 chars) |
| DF-SEC-SBX-001 | Sandbox Mode | `config.yaml` → `sandbox.use` | AioSandboxProvider |
| DF-SEC-SBX-002 | Host Bash Permission | `config.yaml` → `sandbox.allow_host_bash` | `false` |
| DF-SEC-SBX-005 | Docker Socket Mount | `docker/docker-compose.yaml` | `user:"1000:1000"` + mitigation |
| DF-SEC-TOL-001 | Guardrails Enabled | `config.yaml` → `guardrails.enabled` | `true` + denylist/allowlist |
| DF-SEC-GW-001 | API Docs Exposure | `.env` → `GATEWAY_ENABLE_DOCS` | `false` |
| DF-SEC-KEY-001 | DATABASE_URL Password | `.env` → `DATABASE_URL` | ≥16-char strong password |
| DF-SEC-KEY-002 | .env File Permissions | `.env` file permissions | `chmod 600` |
| DF-SEC-ENV-001 | Non-root Container | `docker/docker-compose.yaml` → `user` | `1000:1000` |
| DF-SEC-CHN-001 | IM Channel Whitelist | `config.yaml` → `channels.*.allowed_users` | Specific user ID list |
| DF-SEC-SKL-002 | Skill Evolution | `config.yaml` → `skill_evolution.enabled` | `false` |
| DF-SEC-AGT-001 | Agents API Exposure | `config.yaml` → `agents_api.enabled` | `false` |
| DF-SEC-UPL-001 | Document Auto-Convert | `config.yaml` → `uploads.auto_convert_documents` | `false` |

### Recommended Items | 建议配置项（8 项）

Items that **should** be configured — enhances defense-in-depth and reduces attack probability.

| Rule ID | Item | Config Path | Recommended Value |
|---------|------|-------------|-------------------|
| DF-SEC-SBX-003 | Sandbox Volume Mounts | `config.yaml` → `sandbox.mounts` | `read_only: true` |
| DF-SEC-SBX-004 | Sandbox Env Injection | `config.yaml` → `sandbox.environment` | Only non-sensitive params |
| DF-SEC-DB-001 | Database Backend | `config.yaml` → `database.backend` | `postgres` |
| DF-SEC-KEY-003 | API Key Reference | `config.yaml` → `models[].api_key` | `$ENV_VAR` reference |
| DF-SEC-CHN-002 | Channel Token Storage | `.env` | Environment variable reference |
| DF-SEC-AUD-001 | Log Level | `config.yaml` → `log_level` | `info` / `warning` |
| DF-SEC-AUD-002 | Sandbox Audit Middleware | Built-in `SandboxAuditMiddleware` | Enabled + immutable storage |
| DF-SEC-SKL-001 | Sub-agent Skill Isolation | `config.yaml` → `subagents.agents.*.skills` | Minimum privilege |

---

## How to Use | 使用方式

1. Download the Excel file and check each item against your current deployment
2. Refer to the Word document for configuration examples and risk details
3. Fill in the "Current Value" and "Audit Result" columns to create a compliance record

---

## Priority Definitions | 优先级定义

| Priority | Description |
|----------|-------------|
| 🔴 Mandatory / 强制 | Must configure — directly exploitable risk if omitted |
| 🟡 Recommended / 建议 | Should configure — enhances defense-in-depth |
| 🚫 Prohibited / 禁止 | Value must never be used in production |

---

## Key Security Highlights | 关键安全要点

### Sandbox Isolation | 沙箱隔离

DeerFlow defaults to `LocalSandboxProvider` (no isolation). Production deployments **must** switch to `AioSandboxProvider` (Docker) or Kubernetes mode to prevent agents from executing commands directly on the host.

### Tool Guardrails | 工具护栏

The built-in `SandboxAuditMiddleware` provides **3-tier active defense** — not passive logging:
1. **Block**: Stops high-risk commands (`rm -rf`, `curl|bash`, fork bombs, etc.)
2. **Warn**: Flags medium-risk commands (`sudo`, `chmod 777`, `pip install`)
3. **Audit**: Structured JSON logging of all bash calls

Guardrails (`guardrails.enabled`) adds tool-level authorization — deny or allow specific tools before execution.

### Credential Management | 凭证管理

All secrets should use `$ENV_VAR` references in `config.yaml`, with actual values stored in `.env` (file permissions `chmod 600`). JWT Secret must be a fixed strong key — the auto-generated ephemeral key invalidates all sessions on restart.

---

## Topics | 相关主题

`deerflow security` · `deerflow configuration baseline` · `AI agent security` · `LLM agent hardening` · `sandbox isolation` · `tool guardrails` · `docker security baseline` · `container security` · `prompt injection defense` · `credentials management` · `security compliance checklist` · `DeerFlow 安全配置` · `AI Agent 安全加固` · `沙箱隔离` · `工具护栏` · `Docker 安全基线` · `提示词注入防御` · `密钥管理`

---

*Based on DeerFlow 2.0 (config_version: 9) source code analysis. Recommend periodic review as the project updates.*