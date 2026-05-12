# DeerFlow 安全配置基线

> 编制单位：网络安全部
> 适用版本：DeerFlow 2.0 (main 分支)
> 编制日期：2026-05-12

DeerFlow 安全配置基线检查清单，涵盖认证授权、沙箱隔离、工具护栏、密钥管理等 21 项配置项，每项含默认值、推荐值、禁止值及风险说明，适用于安全运营与研发合规审查。

## 文件说明

| 文件 | 说明 |
|------|------|
| `DeerFlow 安全基线配置文档 V1.0.docx` | 安全配置基线完整文档（Word 格式） |
| `DeerFlow安全配置基线.xlsx` | 安全配置基线检查清单（Excel 格式），14 列对应规则 ID、配置类别、推荐值、禁止值、基线要求等 |

## 配置项概览

### 强制配置项（9 项）

| 规则ID | 配置项名称 | 配置路径 | 推荐值 |
|--------|-----------|---------|-------|
| DF-SEC-AUTH-001 | JWT Secret | `.env` → `AUTH_JWT_SECRET` | 固定强密钥 (≥32字符) |
| DF-SEC-SBX-001 | 沙箱模式选择 | `config.yaml` → `sandbox.use` | AioSandboxProvider |
| DF-SEC-SBX-002 | Host Bash 权限 | `config.yaml` → `sandbox.allow_host_bash` | false |
| DF-SEC-SBX-005 | Docker Socket 挂载 | `docker/docker-compose.yaml` | user:"1000:1000" + 缓解措施 |
| DF-SEC-TOL-001 | Guardrails 启用 | `config.yaml` → `guardrails.enabled` | true + 黑名单/白名单 |
| DF-SEC-GW-001 | API 文档暴露 | `.env` → `GATEWAY_ENABLE_DOCS` | false |
| DF-SEC-KEY-001 | DATABASE_URL 密码强度 | `.env` → `DATABASE_URL` | ≥16字符强密码 |
| DF-SEC-KEY-002 | 环境变量文件权限 | `.env` 文件权限 | chmod 600 |
| DF-SEC-ENV-001 | 容器非 root 用户运行 | `docker/docker-compose.yaml` → `user` | 1000:1000 |
| DF-SEC-CHN-001 | IM 渠道用户白名单 | `config.yaml` → `channels.*.allowed_users` | 具体用户 ID 列表 |
| DF-SEC-SKL-002 | Skill Evolution | `config.yaml` → `skill_evolution.enabled` | false |
| DF-SEC-AGT-001 | Agents API 暴露 | `config.yaml` → `agents_api.enabled` | false |
| DF-SEC-UPL-001 | 文档自动转换 | `config.yaml` → `uploads.auto_convert_documents` | false |

### 建议配置项（8 项）

| 规则ID | 配置项名称 | 配置路径 | 推荐值 |
|--------|-----------|---------|-------|
| DF-SEC-SBX-003 | 沙箱容器挂载 | `config.yaml` → `sandbox.mounts` | read_only: true |
| DF-SEC-SBX-004 | 沙箱环境变量注入 | `config.yaml` → `sandbox.environment` | 仅非敏感参数 |
| DF-SEC-DB-001 | 数据库后端选择 | `config.yaml` → `database.backend` | postgres |
| DF-SEC-KEY-003 | API Key 引用方式 | `config.yaml` → `models[].api_key` | $ENV_VAR 引用 |
| DF-SEC-CHN-002 | 渠道 Token 存储 | `.env` | 环境变量引用 |
| DF-SEC-AUD-001 | 日志级别 | `config.yaml` → `log_level` | info / warning |
| DF-SEC-AUD-002 | 沙箱审计日志 | 内置 SandboxAuditMiddleware | 启用 + 不可修改存储 |
| DF-SEC-SKL-001 | 子代理技能隔离 | `config.yaml` → `subagents.agents.*.skills` | 最小权限列举 |

## 使用方式

1. 下载 Excel 文件，按 14 列逐项检查当前部署配置
2. 参照 Word 文档中每项的配置示例进行整改
3. 填写"当前配置值"和"检查结果"列，形成合规审查记录

## 优先级定义

| 优先级 | 说明 |
|--------|------|
| 🔴 强制 | 必须配置，否则存在可直接利用的严重安全风险 |
| 🟡 建议 | 建议配置，增强防御深度，降低被攻击概率 |
| 🚫 禁止 | 严禁使用的配置值 |

---

*基于 DeerFlow 2.0 (config_version: 9) 源码分析编制，建议定期随项目更新同步修订。*