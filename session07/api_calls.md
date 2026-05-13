# Session 7 调用接口说明

本节课主要涉及 DeepSeek API 集成和 LLM 驱动的智能体接口。

## 1. DeepSeek API 基础接口

### 1.1 API 配置

```python
import os

# 配置环境变量
os.environ['DEEPSEEK_API_KEY'] = 'your_api_key_here'
os.environ['DEEPSEEK_BASE_URL'] = 'https://api.deepseek.com'
```

### 1.2 基本聊天接口

```python
import requests

def deepseek_chat(messages, model='deepseek-chat', temperature=0.1):
    headers = {
        'Authorization': f'Bearer {os.environ["DEEPSEEK_API_KEY"]}',
        'Content-Type': 'application/json'
    }

    data = {
        'model': model,
        'messages': messages,
        'temperature': temperature
    }

    response = requests.post(
        f'{os.environ["DEEPSEEK_BASE_URL"]}/v1/chat/completions',
        headers=headers,
        json=data
    )

    return response.json()['choices'][0]['message']['content']

# 使用示例
messages = [
    {"role": "system", "content": "你是专业的医学影像数据科学家。"},
    {"role": "user", "content": "帮我写一个读取 NRRD 格式的 Python 函数"}
]

response = deepseek_chat(messages)
print(response)
```

### 1.3 流式输出接口

```python
def deepseek_chat_stream(messages, model='deepseek-chat'):
    headers = {
        'Authorization': f'Bearer {os.environ["DEEPSEEK_API_KEY"]}',
        'Content-Type': 'application/json'
    }

    data = {
        'model': model,
        'messages': messages,
        'stream': True
    }

    response = requests.post(
        f'{os.environ["DEEPSEEK_BASE_URL"]}/v1/chat/completions',
        headers=headers,
        json=data,
        stream=True
    )

    for line in response.iter_lines():
        if line:
            print(line.decode('utf-8'))
```

## 2. Claude Code 集成 DeepSeek

### 2.1 环境变量配置

```bash
# 在终端中配置
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=your_api_key
export ANTHROPIC_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-v4-pro
export CLAUDE_CODE_SUBAGENT_MODEL=deepseek-v4-flash
export CLAUDE_CODE_EFFORT_LEVEL=max

# 启动 Claude Code
claude
```

### 2.2 在 Claude Code 中使用智能体

```bash
# 在 Claude Code 中输入
"帮我构建一个医学影像智能体，实现从数据读取到预后分析的完整流程"

# 或者分步执行
"首先，帮我读取当前目录的 data 文件夹中的 NRRD 影像"
"提取影像组学特征"
"训练 Cox 比例风险模型进行预后分析"
```

## 3. LLM 任务规划接口

### 3.1 规划 Prompt 模板

```python
PLANNING_PROMPT_TEMPLATE = '''
你是医学影像智能体的专业任务规划器。请将用户的科研目标分解为可执行的步骤。

【可用技能】
{skills_description}

【当前上下文】
已执行的步骤: {completed_steps}
当前内存中的数据: {memory_keys}

【用户目标】
{user_request}

【输出要求】
请严格输出 JSON 格式的执行计划，格式如下：
{{
  "plan": [
    {{
      "step_id": 1,
      "skill": "技能名称",
      "args": {{"参数名": "参数值"}},
      "description": "步骤说明"
    }}
  ]
}}

请只输出 JSON，不要其他解释。
'''
```

### 3.2 规划器实现

```python
class LLMTaskPlanner:
    def __init__(self, llm_client, skill_registry):
        self.llm_client = llm_client
        self.skill_registry = skill_registry

    def plan(self, user_request, completed_steps=None, memory=None):
        """生成执行计划"""
        skills_description = self.skill_registry.get_skills_description()

        prompt = PLANNING_PROMPT_TEMPLATE.format(
            skills_description=skills_description,
            completed_steps=completed_steps or [],
            memory_keys=list(memory.keys()) if memory else [],
            user_request=user_request
        )

        response = self.llm_client.chat([
            {"role": "system", "content": "你是专业的医学影像分析任务规划器。"},
            {"role": "user", "content": prompt}
        ])

        return self._parse_plan(response)

    def _parse_plan(self, response):
        """解析 LLM 返回的 JSON 计划"""
        import json
        import re

        json_match = re.search(r'\{.*\}', response, re.DOTALL)
        if json_match:
            json_str = json_match.group()
            result = json.loads(json_str)
            return result.get('plan', [])
        return []
```

## 4. 代码生成接口

### 4.1 代码生成 Prompt

```python
CODE_GENERATION_PROMPT = '''
你是专业的医学影像数据科学家。请根据需求生成高质量的 Python 代码。

【需求描述】
{user_request}

【技术要求】
1. 使用 Python 3.8+ 语法
2. 包含详细的类型注解和 docstring
3. 包含错误处理和边界检查
4. 使用 numpy/pandas/SimpleITK 进行数据处理
5. 代码风格符合 PEP 8 标准

【输出格式】
请输出包含代码的 Markdown 代码块，格式如下：

```python
# 你的代码
```
'''
```

### 4.2 代码生成器实现

```python
class CodeGenerator:
    def __init__(self, llm_client):
        self.llm_client = llm_client

    def generate(self, user_request):
        prompt = CODE_GENERATION_PROMPT.format(user_request=user_request)
        response = self.llm_client.chat([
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

## 5. 智能体执行接口

### 5.1 完整智能体调用

```python
# 1. 初始化
registry = SkillRegistry()
registry.register(LoadImageSkill())
registry.register(ExtractRadiomicsFeaturesSkill())

llm_client = DeepSeekClient(api_key='your_api_key')
planner = LLMTaskPlanner(llm_client, registry)
agent = EnhancedMedicalImageAgent(registry, planner, llm_client)

# 2. 执行端到端任务
result = agent.run(
    "帮我读取医学影像数据，提取影像组学特征并生成可视化结果"
)

# 3. 查看结果
print(result['report'])
```

### 5.2 智能体记忆管理

```python
# 查看智能体当前的记忆状态
def get_memory_summary(agent):
    summary = {}
    for key, value in agent.memory.items():
        if hasattr(value, 'shape'):
            summary[key] = f'ndarray shape={value.shape}'
        elif hasattr(value, '__len__'):
            summary[key] = f'length={len(value)}'
        else:
            summary[key] = str(type(value))
    return summary
```

## 6. 错误处理和自我修复接口

### 6.1 错误修复 Prompt

```python
ERROR_FIX_PROMPT = '''
执行以下代码时发生错误：

【代码】
```python
{code}
```

【错误信息】
{error_message}

【可用上下文】
{context}

请分析错误原因并提供修复后的完整代码。
'''
```

### 6.2 自我修复机制

```python
class SelfHealingAgent(EnhancedMedicalImageAgent):
    def try_fix_error(self, code, error, context):
        prompt = ERROR_FIX_PROMPT.format(
            code=code,
            error_message=str(error),
            context=context
        )

        fixed_code = self.llm_client.chat([
            {"role": "system", "content": "你是专业的 Debug 工程师。"},
            {"role": "user", "content": prompt}
        ])

        return fixed_code
```
