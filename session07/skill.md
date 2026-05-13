## Skill: `create_llm_planner`

### 描述

该技能创建一个 LLM 驱动的智能任务规划器。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `llm_client` | DeepSeekClient | LLM 客户端实例 |
| `skill_registry` | SkillRegistry | 技能注册表 |

### 输出

返回任务规划器实例。

### 实现思路

```python
def create_llm_planner(llm_client, skill_registry):
    planner = LLMTaskPlanner(llm_client, skill_registry)
    return planner
```

---

## Skill: `generate_code_with_llm`

### 描述

该技能使用 LLM 根据用户需求生成 Python 代码。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `llm_client` | DeepSeekClient | LLM 客户端 |
| `user_request` | str | 代码需求描述 |
| `context` | str | 上下文信息 |

### 输出

返回生成的代码字符串。

### 实现思路

```python
def generate_code_with_llm(llm_client, user_request, context=''):
    prompt = f'''
    请根据以下需求生成 Python 代码：

    需求: {user_request}

    上下文: {context}

    要求:
    1. 包含类型注解和 docstring
    2. 包含错误处理
    3. 符合 PEP 8 风格
    4. 只输出代码块，不要其他解释
    '''

    response = llm_client.chat([
        {"role": "system", "content": "你是专业的 Python 开发工程师。"},
        {"role": "user", "content": prompt}
    ])

    # 提取代码块
    import re
    code_match = re.search(r'```python\n(.*?)```', response, re.DOTALL)
    if code_match:
        return code_match.group(1).strip()
    return response
```

---

## Skill: `execute_plan`

### 描述

该技能执行智能体规划的任务序列。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `agent` | EnhancedMedicalImageAgent | 智能体实例 |
| `plan` | list | 执行计划列表 |

### 输出

返回执行结果字典。

### 实现思路

```python
def execute_plan(agent, plan):
    results = {}

    for step in plan:
        skill_name = step['skill']
        args = step['args'].copy()

        # 从记忆中填充参数
        for key in ['image_array', 'mask_array']:
            if key not in args and key in agent.memory:
                args[key] = agent.memory[key]

        # 执行技能
        skill = agent.skill_registry.get_skill(skill_name)
        result = skill.execute(**args)
        results[skill_name] = result

        # 更新记忆
        if result.get('success'):
            for key in ['image_array', 'mask_array', 'features_df']:
                if key in result:
                    agent.memory[key] = result[key]

    return results
```

---

## Skill: `generate_execution_report`

### 描述

该技能生成智能体执行的分析报告。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `agent` | EnhancedMedicalImageAgent | 智能体实例 |
| `user_request` | str | 用户原始请求 |
| `results` | dict | 执行结果 |

### 输出

返回报告字符串。

### 实现思路

```python
def generate_execution_report(agent, user_request, results):
    report = f"# 医学影像智能分析报告\\n\\n"
    report += f"## 分析目标\\n\\n{user_request}\\n\\n"
    report += f"## 执行摘要\\n\\n"

    if 'load_image' in results:
        shape = results['load_image']['shape']
        report += f"- 图像尺寸: {shape}\\n"

    if 'extract_radiomics_features' in results:
        feat_count = len(results['extract_radiomics_features']['features_dict'])
        report += f"- 提取特征: {feat_count} 个\\n"

    if 'visualize' in results:
        output_path = results['visualize']['output_path']
        report += f"- 可视化文件: {output_path}\\n"

    report += f"\\n## 执行日志\\n\\n"
    for entry in agent.execution_log:
        report += f"- [{entry['step']}] {entry['message']}\\n"

    return report
```
