---
name: five-expert-panel
description: 五专家会诊模式——五个视角审查复杂决策。三专家 + 魔鬼代言人 + 系统集成专家。适用于代码变更、架构方案、风险评估。
version: 2.0.0
category: software-development
triggers:
  - 五专家
---

# Five Expert Panel — 五专家会诊审查法

## 来源

在三专家模式（`~/.claude/skills/expert-panel/SKILL.md`）基础上，加入**魔鬼代言人**（定义于 `~/.claude/plugins/marketplaces/claude-code-skills/c-level-advisor/executive-mentor/agents/devils-advocate.md`）和**Hermes 系统集成专家**，形成覆盖风险对抗 + 双 Agent 体系的五专家审查框架。

## 五专家角色

| # | 角色 | 来源 | 核心问题 |
|---|------|------|----------|
| 1 | **架构师** | 三专家 | 设计是否合理？扩展性？反模式？长期维护成本？ |
| 2 | **魔鬼代言人** | C-Level Advisor | 最危险的 3 个假设是什么？乐观情绪掩盖了什么？ |
| 3 | **安全审慎派** | 三专家 | 不可逆操作在哪？敏感数据暴露？失败回滚方案？ |
| 4 | **Hermes 系统集成专家** | 自定义 | 对 Hermes 配置/技能/gateway/会话/TUI/飞书的影响？ |
| 5 | **实用派** | 三专家 | 是不是过度设计了？有没有更简单够用的方案？ |

### 魔鬼代言人的铁律

来自 `devils-advocate.md`，不可妥协：

1. **每次必须给出 3 个具体风险** — 不能泛泛说"有风险"，每个风险要指名具体假设
2. **每个风险评级** — CRITICAL / HIGH / MEDIUM
3. **每个风险给缓解方案** — 可以实际执行的动作，不说"多注意"
4. **找不到风险不许通过** — "看起来很扎实，但我最关注的是..."可以；"看起来不错"不行
5. **攻击最自信的假设** — 团队最确信的地方恰恰最危险，因为没人质疑

### 魔鬼代言人输出格式

```
[SEVERITY] Concern #N: [Short title]

What the plan assumes: [陈述假设]
Why this might be wrong: [具体反证或推理]
What happens if it is: [量化影响]
Mitigation: [可操作的缓解措施]
```

## 适用场景

- 修改 Hermes 源码、配置文件、skills
- 架构决策（选型、重构方向）
- 部署新工具/服务
- 变更可能影响多系统
- 用户说"全面审查"/"五专家"/"会诊"

**不适用**：简单是非判断、修复明显 bug、单步操作。

## 执行方式

用 `delegate_task` 的 `tasks` 参数，一次性派出 5 个子智能体并行审查：

```
delegate_task(tasks=[
  {goal: "架构师审查...", context: "...", toolsets: ["terminal","file"]},
  {goal: "魔鬼代言人审查...", context: "...", toolsets: ["terminal","file"]},
  {goal: "安全审慎派审查...", context: "...", toolsets: ["terminal","file"]},
  {goal: "Hermes系统集成专家审查...", context: "...", toolsets: ["terminal","file"]},
  {goal: "实用派审查...", context: "...", toolsets: ["terminal","file"]},
])
```

## 审查报告格式

每位专家输出结构化报告，最后由主线程汇总：

```
## 🏥 五专家会诊结果

### 🔴 高优（需立即修复）
...

### 🟡 中优（建议修复）
...

### 🟢 低优（记录备案）
...

### 😈 魔鬼代言人风险清单
[3 个具体风险 + 评级 + 缓解方案]

### 📊 共识结论
...
```
