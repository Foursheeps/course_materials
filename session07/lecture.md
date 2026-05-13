# 第 7 节课演讲手稿：LLM 规划与半自动批量分析

## 1. 本节定位

第 6 节完成了 TCIA 项目目录、患者索引表和基础技能。本节课在这个骨架上加入 LLM 规划器，让 DeepSeek、GLM 或演示模式根据自然语言目标生成结构化执行计划，并驱动智能体完成半自动批量分析。

本节的关键词是“半自动”。大模型负责规划、补全参数、生成代码片段和解释错误；真正执行数据读取、ROI 检查、特征提取和结果保存的仍然是可测试的本地技能。

## 2. 为什么需要 LLM Planner

医学影像项目往往不是一条固定流水线。真实 TCIA 实践中可能出现：

- 有些患者只有 CT，没有可用 ROI。
- 有些 RTSTRUCT 需要先转换成 mask。
- 有些患者缺少临床结局标签。
- 某些特征提取失败，需要跳过或降级处理。
- 研究目标可能从“提取特征”变成“比较模型”或“生成报告”。

规则规划器只能处理少量关键词，LLM Planner 更适合把复杂目标拆成结构化计划：

```text
用户目标
  ↓
LLM Planner
  ↓
JSON 执行计划
  ↓
Agent Executor
  ↓
Skill 调用、日志、结果表
```

## 3. 规划输出格式

LLM 不应直接输出大段不可控代码，而应优先输出 JSON 计划：

```json
{
  "plan": [
    {
      "step_id": 1,
      "skill": "load_patient_index",
      "args": {"index_path": "data/tcia_nsclc_radiomics/patient_index.csv"},
      "description": "读取患者索引表"
    },
    {
      "step_id": 2,
      "skill": "run_batch_qc",
      "args": {"limit": 10},
      "description": "对前 10 个患者执行影像和 ROI 质量检查"
    }
  ]
}
```

这样做的好处：

- 可以验证每个 `skill` 是否真实存在。
- 可以在执行前检查参数。
- 可以记录每一步状态。
- 可以失败后重跑某一步，而不需要重跑整个 Notebook。

## 4. 第 7 节推荐技能

| 技能 | 作用 |
|------|------|
| `create_llm_planner` | 创建 LLM 或演示模式规划器 |
| `generate_tcia_batch_plan` | 生成 TCIA 批量分析 JSON 计划 |
| `validate_plan` | 检查计划中的技能名、参数和依赖 |
| `execute_plan` | 按顺序执行计划 |
| `record_execution_log` | 记录患者级和步骤级日志 |
| `summarize_batch_status` | 汇总成功、失败、跳过的患者 |
| `generate_fix_suggestion` | 根据错误日志生成修复建议 |

## 5. 批量分析最小闭环

本节不要求跑完整 422 例。课堂上建议使用小批量：

1. 读取 `patient_index.csv`。
2. 选择前 3-10 个有效患者。
3. 对每个患者执行：
   - 数据存在性检查。
   - 影像与掩码读取。
   - ROI 质量检查。
   - ROI 可视化。
   - 影像组学特征提取。
4. 合并特征表。
5. 输出 `execution_log.csv` 和 `batch_features.csv`。

如果没有 TCIA 数据，则切换到演示模式，用本地 `img.nrrd`、`msk.nrrd` 复制出一个小型模拟索引表。

## 6. 错误处理原则

智能体执行医学影像任务时，不要追求“永远不报错”，而要追求“错误可理解、可定位、可恢复”。

日志至少包含：

| 字段 | 含义 |
|------|------|
| `patient_id` | 患者编号 |
| `step_id` | 执行步骤 |
| `skill` | 技能名称 |
| `status` | success/failed/skipped |
| `message` | 简短说明 |
| `output_path` | 产物路径 |

## 7. LLM 使用边界

LLM 可以：

- 生成执行计划。
- 帮助解释错误。
- 根据现有技能描述生成参数。
- 生成小段辅助代码。

LLM 不应该：

- 编造不存在的数据列。
- 声称已经运行未运行的分析。
- 根据模拟标签写医学结论。
- 绕过本地技能直接生成不可验证的最终结果。

## 8. 实验任务

1. 创建 LLM Planner，支持真实 API 和演示模式。
2. 基于 TCIA 目标生成 JSON 批量计划。
3. 验证计划中的技能是否已注册。
4. 执行小批量患者 QC、可视化和特征提取。
5. 保存 `execution_log.csv` 和 `batch_features.csv`。
6. 根据失败日志生成修复建议。

## 参考资料

1. The Cancer Imaging Archive. [NSCLC-Radiomics collection](https://www.cancerimagingarchive.net/collection/nsclc-radiomics/). Accessed 2026-05-13.
2. DeepSeek API Docs. [Anthropic API compatibility and Claude Code integration](https://api-docs.deepseek.com/guides/anthropic_api). Accessed 2026-05-13.
