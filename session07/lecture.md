# 第 7 节课演讲手稿：医学影像智能体——基于 Claude Code 与 DeepSeek 的自动化科研工作流（中）

## 1. 大语言模型在智能体中的核心作用

### 1.1 LLM 作为智能体的"大脑"

LLM 在医学影像智能体中承担多个关键角色：

```
用户科研需求
    ↓
[大语言模型] ←→ 技能描述
    ↓
任务分解 → 步骤规划 → 参数填充 → 代码生成
    ↓
执行和结果分析
```

| 角色 | 功能 | 医学影像示例 |
|------|------|-------------|
| **任务解析器** | 理解自然语言科研需求 | "非小细胞肺癌预后分析" → 拆解为具体步骤 |
| **规划器** | 生成执行计划 | 数据读取 → 预处理 → 特征提取 → 建模 → 评估 |
| **代码生成器** | 生成可执行代码 | 生成 PyRadiomics 特征提取脚本 |
| **错误修复** | 调试和修复问题 | 修复维度不匹配错误、数据格式问题 |
| **结果解释** | 分析和报告输出 | 解释 C-index 指标的临床意义 |

### 1.2 DeepSeek API 集成

DeepSeek 提供兼容 OpenAI 格式的 API，可直接接入智能体：

* **DeepSeek-V4**：通用大模型，支持长上下文
* **DeepSeek-Coder**：代码生成专用模型
* **DeepSeek-Medical**：医疗领域微调模型（如可用）

## 2. LLM 驱动的任务规划

### 2.1 基于 LLM 的规划器

相比于简单的关键词匹配，LLM 规划器具有以下优势：

1. **语义理解**：理解复杂的科研目标描述
2. **上下文感知**：根据数据情况调整计划
3. **动态调整**：根据中间结果实时修改后续步骤
4. **常识推理**：应用医学影像分析领域知识

### 2.2 规划 Prompt 设计

```
你是医学影像智能体的任务规划器。请将用户的科研目标分解为可执行的步骤。

可用技能：
{skills_description}

用户目标：{user_request}

请输出 JSON 格式的执行计划：
{{
  "plan": [
    {{
      "step_id": 1,
      "skill": "技能名称",
      "args": {{"参数名": "参数值"}},
      "description": "步骤说明"
    }},
    ...
  ]
}}
```

### 2.3 计划执行和迭代优化

```
初始计划 → 执行步骤 1 → 检查结果 → 调整计划 → 执行步骤 2 → ...
                ↓                                       ↑
              失败？ ──── 提出修复方案 ──────────────────┘
```

## 3. LLM 辅助代码生成

### 3.1 代码生成工作流

```
1. 理解用户需求
   ↓
2. 检索相关技能和工具文档
   ↓
3. 生成初始代码
   ↓
4. 代码静态检查
   ↓
5. 执行测试
   ↓
6. 修复错误（如有）
   ↓
7. 生成最终代码
```

### 3.2 医学影像代码生成示例

**用户输入**：
```
帮我写一个函数，输入图像数组和掩码，提取 100 维影像组学特征
```

**LLM 输出**：
```python
import numpy as np
import pandas as pd
from radiomics import featureextractor
import SimpleITK as sitk

def extract_radiomics_features(image_array, mask_array, settings=None):
    # 转换为 SimpleITK 格式
    image_sitk = sitk.GetImageFromArray(image_array)
    mask_sitk = sitk.GetImageFromArray(mask_array.astype(np.uint8))

    # 配置特征提取器
    if settings is None:
        settings = {'binWidth': 25, 'resampledPixelSpacing': None}

    extractor = featureextractor.RadiomicsFeatureExtractor(**settings)
    extractor.enableAllFeatures()

    # 提取特征
    feature_vector = extractor.execute(image_sitk, mask_sitk)

    # 转换为 DataFrame
    features = {}
    for key, value in feature_vector.items():
        if 'original' in key and not key.startswith('original_'):
            try:
                features[key] = float(value)
            except:
                pass

    return pd.DataFrame([features])
```

## 4. 实验内容：集成 DeepSeek LLM

本节课实验目标：

1. 配置 DeepSeek API 连接
2. 实现 LLM 驱动的任务规划器
3. 测试端到端的智能体执行
4. 比较 LLM 规划和简单规则规划的差异

### 预期产出

* LLM 规划器实现
* 端到端自动化分析工作流
* 智能体执行日志和性能报告

## 5. 错误处理和自我修复

### 5.1 常见错误类型

| 错误类型 | 示例场景 | 修复策略 |
|----------|----------|----------|
| **数据错误** | 文件不存在、维度不匹配 | 检查文件路径、数据重采样 |
| **参数错误** | 无效参数值、类型不匹配 | 参数校验、自动修正 |
| **依赖错误** | 缺少包、版本不兼容 | 自动安装缺失依赖 |
| **执行错误** | 内存不足、运行超时 | 分批处理、降低分辨率 |

### 5.2 自我修复循环

```
检测到错误 → 分析错误信息 → 调用 LLM 生成修复方案 → 应用修复 → 重试执行
     ↑                                                         ↓
     └────────────────── 成功？ ────────────────────────────────┘
```

## 6. 结语

本节课介绍了 LLM 在智能体中的核心作用，包括任务规划、代码生成和错误修复。下一节课将完成智能体的完整构建，并进行非小细胞肺癌预后分析的端到端演示。

**预习提示**：请在第八节课前准备好测试数据，准备运行完整的智能体分析流程。
