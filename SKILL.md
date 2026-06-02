---
name: agentflow
description: 风险驱动的多角色 AI 协作框架。当你需要多步骤复杂任务（涉及多个文件、跨模块改动、或安全/数据风险）时使用。自动四维评分→档位判定→调度侦察员/员工/双监理/测试员/归档员，含交叉检验规则。
triggers:
  - trigger: task_dispatch
    script: manual
    args: [(老板 Agent 按 FRAMEWORK.md 调度)]
version: "1.0.0"
---

# AgentFlow — 风险驱动的多角色 AI 协作框架

把复杂 AI 编码任务拆成 7 个角色、5 个档位，按风险级别自动选择审查深度。14 个真实任务验证，T014 中双监理发现 15 个问题（A 独家 9、B 独家 5、交叉 1）。

## 快速开始

1. 老板 Agent 读取 `rules/FRAMEWORK.md` 了解流程规则
2. 收到任务后，先跑四维评分算档位
3. 按档位查角色序列（S/A/B/C/D 五档）
4. 从 `specs/` 加载对应角色，依次调度
5. 监理交叉检验 → 测试员验证 → 终验 → 归档

## 目录结构

```
agentflow/
  SKILL.md              # 本文件
  specs/
    boss.md             # 老板 — 调度中心+终验关口
    scout.md            # 侦察员 — 代码库影响范围分析
    worker.md           # 员工 — 写代码+自检
    reviewer-a.md       # 监理-A — 代码质量+安全
    reviewer-b.md       # 监理-B — 逻辑正确性+需求符合度
    tester.md           # 测试员 — 运行时行为验证
    archivist.md        # 归档员 — 知识沉淀+memory蒸馏
  rules/
    FRAMEWORK.md        # 档位计算+权限矩阵+裁决规则
    TASK_TEMPLATE.md    # 任务日志模板
```

## 档位速查

| 档位 | 分数 | 角色 | 场景 |
|------|------|------|------|
| S 微型 | 8-11 | 老板→员工→监理-A→老板→归档 | 单文件小改 |
| A 标准 | 12-18 | +监理-B 并行 | 多文件改动 |
| B 增强 | 19-25 | +侦察员+交叉检验 | 跨模块 |
| C 完整 | 26-33 | +测试员 | 完整7角色 |
| D 关键 | 34-40 | +修复二次审查 | 支付/并发 |

## 强制升级规则

- 风险域 ≥ 3 分 → 至少 B 档
- 风险域 = 5 分 → 至少 C 档
- 老板可手动升级，不可降级

## 安装

```bash
# 进入你的项目，克隆到 skills 目录
mkdir -p .claude/skills
git clone https://github.com/xxxiaolongren/agentflow .claude/skills/agentflow
```

安装后重启 Claude Code，说"用 AgentFlow 处理任务"即可自动加载。
