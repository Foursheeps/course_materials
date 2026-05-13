## Skill: `register_skill`

### 描述

该技能用于在智能体的技能注册表中注册一个新的技能，使其可被智能体调用。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `registry` | SkillRegistry | 技能注册表实例 |
| `skill_class` | type | 技能类（需继承 Skill 基类） |

### 输出

返回注册是否成功。

### 实现思路

```python
def register_skill(registry, skill_class):
    skill_instance = skill_class()
    registry.register(skill_instance)
    return {"success": True, "skill_name": skill_instance.name}
```

---

## Skill: `create_agent`

### 描述

该技能用于创建医学影像智能体实例，整合技能注册表和任务规划器。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `skills` | list | 技能类列表 |
| `planner_type` | str | 规划器类型 |

### 输出

返回智能体实例。

### 实现思路

```python
def create_agent(skills, planner_type='simple'):
    # 1. 创建技能注册表
    registry = SkillRegistry()

    # 2. 注册所有技能
    for skill_class in skills:
        registry.register(skill_class())

    # 3. 创建规划器
    if planner_type == 'simple':
        planner = SimpleTaskPlanner(registry)
    else:
        raise ValueError(f"Unsupported planner type: {planner_type}")

    # 4. 创建智能体
    agent = MedicalImageAgent(registry, planner)

    return {
        "agent": agent,
        "registry": registry,
        "planner": planner,
        "num_skills": len(registry.list_skills())
    }
```

---

## Skill: `execute_agent_task`

### 描述

该技能执行智能体任务并返回完整的执行结果。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `agent` | MedicalImageAgent | 智能体实例 |
| `user_request` | str | 用户自然语言请求 |

### 输出

返回执行结果字典。

### 实现思路

```python
def execute_agent_task(agent, user_request):
    result = agent.run(user_request)
    return result
```

---

## Skill: `get_agent_memory`

### 描述

该技能用于检查智能体的记忆状态，查看已存储的中间结果。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `agent` | MedicalImageAgent | 智能体实例 |

### 输出

返回记忆内容摘要。

### 实现思路

```python
def get_agent_memory(agent):
    memory_summary = {}
    for key, value in agent.memory.items():
        if hasattr(value, 'shape'):
            memory_summary[key] = f"ndarray shape: {value.shape}"
        elif hasattr(value, '__len__'):
            memory_summary[key] = f"length: {len(value)}"
        else:
            memory_summary[key] = str(type(value))
    return memory_summary
```

---

## Skill: `list_available_skills`

### 描述

该技能列出智能体当前注册的所有可用技能及其详细说明。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `registry` | SkillRegistry | 技能注册表 |

### 输出

返回技能列表和描述。

### 实现思路

```python
def list_available_skills(registry):
    skills_info = []
    for name in registry.list_skills():
        skill = registry.get_skill(name)
        skills_info.append({
            "name": skill.name,
            "description": skill.description,
            "signature": skill.get_signature()
        })
    return skills_info
```
