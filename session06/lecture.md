# 第 6 节课演讲手稿：TCIA 数据准备与智能体技能化

## 1. 本节定位

前五节课已经完成了单例医学影像分析能力：读取影像、检查 ROI、提取影像组学特征、构建传统或深度学习模型。本节课开始进入课程项目阶段：以 TCIA: NSCLC-Radiomics 为实践背景，把单个病例上的分析步骤整理成可复用、可批量调用、可被智能体调度的技能。

本节课的重点不是马上训练模型，而是把真实公开数据项目的“地基”搭好：

- 明确 TCIA 数据结构和下载方式。
- 建立本地目录约定。
- 设计患者索引表。
- 将影像读取、ROI 检查、可视化和特征提取封装为技能。
- 用轻量演示数据验证同一套接口，避免没有下载 TCIA 数据时无法上课。

## 2. TCIA: NSCLC-Radiomics 数据概览

TCIA: NSCLC-Radiomics 是 The Cancer Imaging Archive 收录的非小细胞肺癌影像数据集。TCIA 页面说明该集合包含 422 名 NSCLC 患者的治疗前 CT、肿瘤勾画和临床结局数据；数据类型包括 CT、SEG、RTSTRUCT、分类、诊断、人口学和随访信息，集合大小约 35.78GB。该数据集对应 Aerts 等人在 Nature Communications 发表的 radiomics 研究中的 Lung1 数据。

在课程中，TCIA 数据承担三个角色：

1. **真实公开数据场景**：让学生看到医学影像科研不是一个 `img.nrrd` 文件，而是一组患者、序列、结构集和临床表。
2. **智能体技能化对象**：把数据整理、路径匹配、ROI 检查、特征提取做成可调度技能。
3. **第 8 节项目输入**：为最终的预后建模、模型比较和报告生成提供数据基础。

## 3. 本地目录约定

不要把大型 TCIA 原始数据提交到课程仓库。建议把数据放在仓库外或 `data/tcia_nsclc_radiomics/` 下，并在 `.gitignore` 中排除原始 DICOM 文件。

推荐目录结构：

```tree
course_materials/
├── data/
│   ├── img.nrrd
│   ├── msk.nrrd
│   └── tcia_nsclc_radiomics/
│       ├── README_DATA.md
│       ├── clinical/
│       │   └── clinical_data.csv
│       ├── manifest/
│       │   └── tcia_manifest.tcia
│       ├── dicom/
│       │   └── LUNG1-001/
│       ├── derived/
│       │   ├── masks/
│       │   ├── nrrd/
│       │   └── features/
│       └── patient_index.csv
```

其中 `patient_index.csv` 是课程项目的关键桥梁，建议包含：

| 字段 | 含义 |
|------|------|
| `patient_id` | 患者编号，例如 LUNG1-001 |
| `ct_dir` | 该患者 CT DICOM 序列目录 |
| `rtstruct_path` | RTSTRUCT 文件路径，如存在 |
| `seg_path` | DICOM SEG 文件路径，如存在 |
| `image_path` | 转换后的 NRRD/NIfTI 图像路径 |
| `mask_path` | 转换后的 ROI 掩码路径 |
| `time` | 生存或随访时间 |
| `event` | 结局事件，1 为发生，0 为删失 |
| `split` | train/validation/test 或 fold 编号 |

## 4. 从单例脚本到智能体技能

前面课程中的代码通常是“一次性脚本”：给定一张图像和一个掩码，马上读取、显示、提特征。智能体需要的是更稳定的技能接口：

```text
输入参数清楚 → 输出字段稳定 → 错误可记录 → 结果可缓存 → 可被批量调度
```

本节建议封装以下技能：

| 技能 | 作用 | 关键输出 |
|------|------|----------|
| `prepare_tcia_workspace` | 创建 TCIA 项目目录和索引表模板 | workspace 路径、目录清单 |
| `build_patient_index` | 扫描 TCIA 目录并生成患者索引表 | `patient_index.csv` |
| `load_patient_image` | 根据患者索引读取影像和掩码 | image、mask、metadata |
| `check_roi_quality` | 检查 ROI 是否为空、尺寸是否匹配 | QC 状态、警告 |
| `visualize_patient_roi` | 输出三正交面 ROI 可视化 | PNG 路径 |
| `extract_patient_features` | 提取单患者影像组学特征 | 一行特征 DataFrame |

## 5. 智能体核心结构

本节的智能体不需要复杂 LLM 规划。先建立稳定的执行骨架：

```text
Skill
  ↓
SkillRegistry
  ↓
SimpleAgent
  ↓
Memory / Log / Cache
```

关键设计：

- `Skill.execute(**kwargs)` 返回字典，必须包含 `success`。
- 失败时不要直接中断整个批量任务，应返回 `success=False` 和 `error`。
- `Agent.memory` 保存最近一次读取的影像、掩码、特征和输出路径。
- `execution_log` 记录患者编号、技能名、状态、错误信息和输出文件。

## 6. 演示模式

如果学生尚未下载 TCIA 数据，本节仍然可以使用：

- `data/img.nrrd`
- `data/msk.nrrd`
- 模拟的 `patient_index.csv`

演示模式的目标是验证技能接口和智能体框架，不解释真实预后结果。

## 7. 实验任务

1. 创建 TCIA 项目工作目录。
2. 生成 `patient_index.csv` 模板。
3. 实现 `Skill`、`SkillRegistry` 和基础 `Agent`。
4. 实现 `prepare_tcia_workspace`、`load_patient_image`、`check_roi_quality`、`visualize_patient_roi`。
5. 使用本地演示数据或已下载的 TCIA 子集跑通单患者流程。

## 8. 本节产出

- 一个可复用的 TCIA 项目目录约定。
- 一个患者索引表模板。
- 一组可注册的智能体技能。
- 一个支持日志和记忆的基础医学影像智能体。

## 参考资料

1. The Cancer Imaging Archive. [NSCLC-Radiomics collection](https://www.cancerimagingarchive.net/collection/nsclc-radiomics/). Accessed 2026-05-13.
2. Aerts, H. J. W. L. et al. Decoding tumour phenotype by noninvasive imaging using a quantitative radiomics approach. *Nature Communications* 5, 4006 (2014). https://doi.org/10.1038/ncomms5006.
