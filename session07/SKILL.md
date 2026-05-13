---
name: tcia-llm-batch-planning
description: Generate, validate, and execute LLM-planned batch workflows for TCIA NSCLC-Radiomics analysis. Use when working on Session 07 LLM planners, JSON plans, batch execution, execution logs, and error-recovery suggestions for medical image agents.
---

# Session 07: LLM 规划与半自动批量分析

## 使用方式

- 使用 `create_llm_planner` 创建真实 API 或演示模式规划器。
- 使用 `generate_tcia_batch_plan` 将自然语言目标转化为 JSON 执行计划。
- 使用 `validate_plan` 检查计划中的技能是否已注册。
- 使用 `execute_plan` 调用第 6 节注册的 TCIA 技能。
- 使用 `summarize_batch_status` 和 `generate_fix_suggestion` 汇总日志并生成修复建议。

## Skill: `create_llm_planner`

### 描述

创建 LLM 任务规划器，支持真实 DeepSeek/GLM API 和无 API Key 的演示模式。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `llm_client` | object | LLM 客户端 |
| `skill_registry` | SkillRegistry | 技能注册表 |
| `demo_mode` | bool | 是否使用演示模式 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `planner` | object | 规划器实例 |
| `demo_mode` | bool | 是否为演示模式 |

### 实现思路

```python
def create_llm_planner(llm_client, skill_registry, demo_mode=False):
    planner = LLMTaskPlanner(llm_client=llm_client, skill_registry=skill_registry, demo_mode=demo_mode)
    return {"planner": planner, "demo_mode": demo_mode}
```

### 与前后技能的关系

该技能读取第 6 节注册的技能描述，并为后续计划生成提供上下文。

---

## Skill: `generate_tcia_batch_plan`

### 描述

根据用户目标、患者索引表和可用技能，生成 TCIA 小批量分析 JSON 计划。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `planner` | LLMTaskPlanner | 规划器 |
| `user_request` | str | 用户目标 |
| `data_context` | str | 数据上下文 |
| `limit` | int | 小批量患者数量 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否生成成功 |
| `plan` | list | 执行步骤列表 |
| `raw_response` | str | LLM 原始响应 |

### 实现思路

```python
def generate_tcia_batch_plan(planner, user_request, data_context="", limit=3):
    request = f"{user_request}\n默认先处理 {limit} 个患者。"
    plan = planner.plan(request, context=data_context)
    return {"success": True, "plan": plan, "raw_response": getattr(planner, "last_response", "")}
```

### 与前后技能的关系

该技能把第 6 节的技能列表转化为第 8 节可复用的项目执行计划。

---

## Skill: `validate_plan`

### 描述

校验 JSON 计划中的技能名、步骤编号和参数结构。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `plan` | list | 计划步骤 |
| `registry` | SkillRegistry | 技能注册表 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 计划是否有效 |
| `errors` | list | 错误列表 |
| `plan` | list | 规范化后的计划 |

### 实现思路

```python
def validate_plan(plan, registry):
    errors = []
    available = set(registry.list_skills())
    for step in plan:
        if step.get("skill") not in available:
            errors.append(f"unknown skill: {step.get('skill')}")
        step.setdefault("args", {})
    return {"success": len(errors) == 0, "errors": errors, "plan": plan}
```

### 与前后技能的关系

该技能防止 LLM 生成不存在的技能名，是半自动执行前的安全闸门。

---

## Skill: `execute_plan`

### 描述

按顺序执行 JSON 计划，并为每一步记录状态、结果和错误信息。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `plan` | list | 计划步骤 |
| `registry` | SkillRegistry | 技能注册表 |
| `context` | dict | 共享上下文 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否完成执行 |
| `results` | dict | 步骤结果 |
| `log` | list | 执行日志 |

### 实现思路

```python
def execute_plan(plan, registry, context=None):
    context = context or {}
    results, log = {}, []
    for step in plan:
        skill = registry.get_skill(step["skill"])
        args = {**context, **step.get("args", {})}
        result = skill.execute(**args)
        results[step["step_id"]] = result
        log.append({
            "step_id": step["step_id"],
            "skill": step["skill"],
            "status": "success" if result.get("success") else "failed",
            "message": result.get("error", ""),
        })
    return {"success": True, "results": results, "log": log}
```

### 与前后技能的关系

该技能把 LLM 规划结果转化为真实批量分析产物。

---

## Skill: `summarize_batch_status`

### 描述

汇总批量执行日志，统计成功、失败和跳过步骤。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `log` | list | 执行日志 |
| `output_path` | str | 日志 CSV 输出路径 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否成功 |
| `summary` | dict | 状态计数 |
| `log_path` | str | 日志文件路径 |

### 实现思路

```python
def summarize_batch_status(log, output_path="execution_log.csv"):
    df = pd.DataFrame(log)
    df.to_csv(output_path, index=False)
    summary = df["status"].value_counts().to_dict()
    return {"success": True, "summary": summary, "log_path": output_path}
```

### 与前后技能的关系

该技能输出第 8 节项目报告中的执行质量摘要。
