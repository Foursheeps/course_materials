# 第 8 节课演讲手稿：完整 TCIA 项目交付

## 1. 本节定位

第 8 节是课程项目收束。学生需要把第 6 节的技能化框架和第 7 节的 LLM 批量规划结合起来，完成一个可复现的 TCIA: NSCLC-Radiomics 预后分析项目。

本节的目标不是追求临床级模型，而是完成一个科研工作流样板：

```text
数据索引 → QC → 特征提取 → 临床标签合并 → 特征筛选
→ 模型训练 → 交叉验证 → 模型比较 → 图表 → 报告
```

如果本地没有 TCIA 数据，则必须使用演示模式跑通相同接口，并明确说明演示结果不能代表真实医学结论。

## 2. 项目输入与输出

### 2.1 输入

| 输入 | 说明 |
|------|------|
| `patient_index.csv` | 第 6 节建立的患者索引表 |
| CT 影像 | TCIA 原始 DICOM 或转换后的 NRRD/NIfTI |
| ROI 掩码 | RTSTRUCT/SEG 转换后的 GTV mask |
| 临床表 | 生存时间、事件状态和可选临床协变量 |
| 执行计划 | 第 7 节 LLM Planner 生成或人工修订的 JSON |

### 2.2 输出

| 输出 | 说明 |
|------|------|
| `qc_summary.csv` | 数据完整性和 ROI 检查结果 |
| `batch_features.csv` | 批量影像组学特征矩阵 |
| `model_results.csv` | 模型性能比较 |
| `figures/` | ROI 图、特征图、KM 曲线等 |
| `execution_log.csv` | 执行日志 |
| `analysis_report.md` 或 `analysis_report.html` | 最终报告 |

## 3. 预后建模流程

### 3.1 特征矩阵构建

特征矩阵应以患者为行、特征为列，并保留 `patient_id`。合并临床表后，至少需要：

- `time`：生存或随访时间。
- `event`：事件状态，1 表示事件发生，0 表示删失。
- 影像组学特征列。

### 3.2 特征筛选

课程项目可采用轻量筛选策略：

1. 删除缺失比例过高的特征。
2. 删除方差过低的特征。
3. 对高度相关特征做去冗余。
4. 在训练集内做标准化和筛选，避免数据泄漏。

### 3.3 模型训练与评估

建议至少实现一个基线模型：

- Cox 比例风险模型。

可选比较模型：

- LASSO-Cox。
- Random Survival Forest。
- 简单 MLP 风险模型。

评价指标建议：

- C-index。
- Kaplan-Meier 风险分组曲线。
- 交叉验证均值和标准差。

## 4. 报告生成

最终报告应包含：

1. 数据来源和样本筛选流程。
2. 数据完整性与 ROI 质量检查。
3. 特征提取设置。
4. 模型训练与验证方法。
5. 性能指标和图表。
6. 失败病例或跳过病例统计。
7. 局限性：
   - 样本量。
   - 标签质量。
   - ROI 转换误差。
   - 数据泄漏风险。
   - 模拟模式不能产生医学结论。

## 5. 智能体交付标准

一个合格的课程项目应做到：

- 可以从 `patient_index.csv` 启动分析。
- 可以限制患者数量进行快速调试。
- 每个步骤有日志。
- 缺少 TCIA 数据时有演示模式。
- 输出表格和图表路径稳定。
- 报告里区分真实数据结果和演示模式结果。

## 6. 课程总结

通过 8 节课，学生完成了从“单张医学影像读取”到“公开数据集驱动的智能体工作流”的完整过渡：

| 阶段 | 课程 | 核心产出 |
|------|------|----------|
| 基础 | 第 1-2 节 | 环境、影像读取、ROI 可视化 |
| 传统方法 | 第 3 节 | 影像组学特征与生存分析 |
| 深度学习 | 第 4-5 节 | 3D CNN、自监督、迁移学习 |
| 智能体项目 | 第 6-8 节 | TCIA 数据工作流、LLM 规划、项目报告 |

## 参考资料

1. The Cancer Imaging Archive. [NSCLC-Radiomics collection](https://www.cancerimagingarchive.net/collection/nsclc-radiomics/). Accessed 2026-05-13.
2. Aerts, H. J. W. L. et al. Decoding tumour phenotype by noninvasive imaging using a quantitative radiomics approach. *Nature Communications* 5, 4006 (2014). https://doi.org/10.1038/ncomms5006.
