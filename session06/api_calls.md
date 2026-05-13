# Session 6 调用接口说明

本节课主要涉及智能体框架搭建和技能注册调用接口。

## 1. 技能基类接口

### 1.1 Skill 抽象基类

```python
from abc import ABC, abstractmethod
from typing import Dict, Any

class Skill(ABC):
    @property
    @abstractmethod
    def name(self) -> str:
        """技能名称"""
        pass

    @property
    @abstractmethod
    def description(self) -> str:
        """技能描述"""
        pass

    @abstractmethod
    def execute(self, **kwargs) -> Dict[str, Any]:
        """执行技能"""
        pass
```

### 1.2 技能实现示例

```python
class ExampleSkill(Skill):
    @property
    def name(self):
        return "example_skill"

    @property
    def description(self):
        return \"\"\"示例技能的功能描述。
        输入: 参数说明
        输出: 返回值说明
        \"\"\"

    def execute(self, param1: str, param2: int = 42):
        # 实现逻辑
        return {
            "success": True,
            "result": f"Processed {param1} with {param2}"
        }
```

## 2. 技能注册表接口

### 2.1 注册和获取技能

```python
class SkillRegistry:
    def __init__(self):
        self._skills: Dict[str, Skill] = {}

    def register(self, skill: Skill):
        """注册技能"""
        self._skills[skill.name] = skill

    def get_skill(self, name: str) -> Skill:
        """获取指定技能"""
        return self._skills[name]

    def list_skills(self) -> list:
        """列出所有技能"""
        return list(self._skills.keys())

# 使用示例
registry = SkillRegistry()
registry.register(ExampleSkill())
skill = registry.get_skill("example_skill")
result = skill.execute(param1="test")
```

### 2.2 技能描述生成

```python
def get_skills_description(self) -> str:
    """生成技能描述，用于 LLM 提示"""
    desc = "可用技能列表:\n"
    for name, skill in self._skills.items():
        desc += f"\n- {skill.name}:\n"
        desc += f"  {skill.description}\n"
    return desc
```

## 3. 任务规划接口

### 3.1 简单规划器（关键词匹配）

```python
class SimplePlanner:
    def __init__(self, skill_registry):
        self.skill_registry = skill_registry

    def plan(self, user_request: str) -> list:
        """根据用户请求生成执行计划"""
        plan = []
        request_lower = user_request.lower()

        # 基于关键词的规则匹配
        if '读取' in request_lower or '加载' in request_lower:
            plan.append({"skill": "load_image", "args": {}})
        if '可视化' in request_lower:
            plan.append({"skill": "visualize", "args": {}})
        if '特征' in request_lower:
            plan.append({"skill": "extract_radiomics_features", "args": {}})

        return plan
```

### 3.2 计划数据结构

```python
# 单步执行计划格式
step = {
    "skill": "skill_name",      # 技能名称
    "args": {"param1": "value"}, # 参数字典
    "depends_on": []             # 依赖的前置步骤
}
```

## 4. 智能体执行引擎接口

### 4.1 智能体类

```python
class MedicalImageAgent:
    def __init__(self, skill_registry, planner):
        self.skill_registry = skill_registry
        self.planner = planner
        self.memory: Dict[str, Any] = {}  # 记忆模块

    def run(self, user_request: str) -> Dict[str, Any]:
        """完整执行流程"""
        # 1. 任务规划
        plan = self.planner.plan(user_request)

        # 2. 逐步执行
        results = {}
        for step in plan:
            skill = self.skill_registry.get_skill(step['skill'])
            args = step['args']

            # 从记忆中填充参数
            for key in ['image_array', 'mask_array']:
                if key not in args and key in self.memory:
                    args[key] = self.memory[key]

            result = skill.execute(**args)
            results[step['skill']] = result

            # 更新记忆
            if result.get('success'):
                for key in ['image_array', 'mask_array', 'features_df']:
                    if key in result:
                        self.memory[key] = result[key]

        return {
            "success": True,
            "plan": plan,
            "results": results,
            "memory": self.memory
        }
```

### 4.2 记忆管理

```python
# 记忆存储的数据类型
memory = {
    "image_array": np.ndarray,      # 图像数组
    "mask_array": np.ndarray,       # 掩码数组
    "features_df": pd.DataFrame,    # 特征 DataFrame
    "model": object,                # 训练好的模型
    "metrics": dict,                # 评估指标
}
```

## 5. Claude Code 集成接口

### 5.1 环境变量配置

```bash
# Claude Code 配置
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=your_api_key
export ANTHROPIC_MODEL=deepseek-v4-pro[1m]

# 启动 Claude Code
claude
```

### 5.2 使用 Claude Code 生成技能代码

在 Claude Code 中输入：

```
帮我实现一个名为 train_survival_model 的技能，
功能是使用影像组学特征训练 Cox 比例风险模型。
输入: features_df (特征 DataFrame), time_col (生存时间列名), event_col (事件列名)
输出: 包含训练好的模型和评估指标的字典
```

## 6. 完整的智能体使用示例

```python
# 1. 初始化技能注册表
registry = SkillRegistry()
registry.register(LoadImageSkill())
registry.register(ExtractRadiomicsFeaturesSkill())
registry.register(VisualizeSkill())

# 2. 初始化规划器
planner = SimplePlanner(registry)

# 3. 创建智能体
agent = MedicalImageAgent(registry, planner)

# 4. 执行用户请求
result = agent.run("帮我读取医学影像数据并提取影像组学特征")

# 5. 查看结果
print(f"提取特征数: {result['results']['extract_radiomics_features']['num_features']}")
```
