# Session 7 调用接口说明：LLM 规划与半自动批量分析

本节课在第 6 节的 TCIA 技能基础上，加入 LLM Planner 和计划执行器。LLM 负责生成结构化计划，本地技能负责执行。

## 1. LLM 客户端接口

下面接口支持真实 API 和演示模式。真实 DeepSeek/GLM/Claude Code 集成方式应以官方文档当前说明为准。

```python
import os
import json

class LLMClient:
    def __init__(self, api_key=None, base_url=None, model=None):
        self.api_key = api_key or os.getenv("DEEPSEEK_API_KEY")
        self.base_url = base_url or os.getenv("DEEPSEEK_BASE_URL", "https://api.deepseek.com")
        self.model = model or os.getenv("DEEPSEEK_MODEL", "deepseek-chat")
        self.is_demo = not self.api_key

    def chat(self, messages, temperature=0.1):
        if self.is_demo:
            return json.dumps({
                "plan": [
                    {
                        "step_id": 1,
                        "skill": "load_patient_index",
                        "args": {"index_path": "demo_patient_index.csv"},
                        "description": "读取患者索引表"
                    },
                    {
                        "step_id": 2,
                        "skill": "run_batch_feature_extraction",
                        "args": {"limit": 3},
                        "description": "对小批量患者执行 QC、可视化和特征提取"
                    }
                ]
            }, ensure_ascii=False)
        raise NotImplementedError("真实 API 调用请按官方文档补充。")
```

## 2. 规划 Prompt 模板

```python
TCIA_BATCH_PLANNING_PROMPT = """
你是医学影像智能体的任务规划器。

目标：{user_request}

当前数据上下文：
{data_context}

可用技能：
{skills_description}

请输出 JSON，不要输出 Markdown。格式：
{{
  "plan": [
    {{
      "step_id": 1,
      "skill": "技能名称",
      "args": {{}},
      "description": "步骤说明"
    }}
  ]
}}

要求：
1. 只使用可用技能列表中的技能。
2. 如果没有检测到 TCIA 数据，切换到 demo 模式。
3. 批量分析默认先限制患者数，避免课堂运行时间过长。
4. 不要编造临床标签列。
"""
```

## 3. 计划校验接口

```python
def validate_plan(plan, registry):
    errors = []
    available = set(registry.list_skills())
    for step in plan:
        skill = step.get("skill")
        if skill not in available:
            errors.append(f"unknown skill: {skill}")
        if "step_id" not in step:
            errors.append(f"missing step_id in {step}")
        if "args" not in step:
            step["args"] = {}
    return {"success": len(errors) == 0, "errors": errors, "plan": plan}
```

## 4. 计划执行接口

```python
def execute_plan(plan, registry, context=None):
    context = context or {}
    results = {}
    log = []

    for step in plan:
        skill_name = step["skill"]
        args = dict(step.get("args", {}))
        args.update({k: v for k, v in context.items() if k not in args})

        try:
            skill = registry.get_skill(skill_name)
            result = skill.execute(**args)
            status = "success" if result.get("success") else "failed"
        except Exception as exc:
            result = {"success": False, "error": str(exc)}
            status = "failed"

        results[step["step_id"]] = result
        log.append({
            "step_id": step["step_id"],
            "skill": skill_name,
            "status": status,
            "message": result.get("error", result.get("message", "")),
        })

    return {"success": True, "results": results, "log": log}
```

## 5. 批量状态汇总

```python
import pandas as pd

def summarize_execution_log(log, output_path="execution_log.csv"):
    df = pd.DataFrame(log)
    df.to_csv(output_path, index=False)
    summary = df["status"].value_counts().to_dict() if "status" in df else {}
    return {"success": True, "summary": summary, "log_path": output_path}
```

## 6. Claude Code / DeepSeek 使用示例

```bash
# 示例，具体环境变量以官方文档为准
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=your_api_key
claude
```

课堂提示词示例：

```text
请基于 data/tcia_nsclc_radiomics/patient_index.csv，
生成一个小批量 TCIA 影像组学分析计划：
先检查数据，再读取影像和 ROI，生成可视化，提取特征并汇总特征表。
如果没有 TCIA 数据，请使用 demo 模式。
```

## 7. 参考资料

- DeepSeek Anthropic API guide: https://api-docs.deepseek.com/guides/anthropic_api
- TCIA NSCLC-Radiomics: https://www.cancerimagingarchive.net/collection/nsclc-radiomics/
