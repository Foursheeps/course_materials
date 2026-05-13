---
name: tcia-agent-skillization
description: Prepare TCIA NSCLC-Radiomics workspaces, build patient indexes, register reusable medical image skills, and validate single-patient TCIA or demo workflows. Use when working on Session 06 TCIA data preparation, skill registry design, ROI quality checks, and agent skillization.
---

# Session 06: TCIA 数据准备与智能体技能化

## 使用方式

- 使用 `prepare_tcia_workspace` 创建 TCIA 项目目录。
- 使用 `create_patient_index_template` 或 `build_patient_index` 建立患者索引表。
- 使用 `register_skill` 将读取、ROI 检查、可视化和特征提取技能注册到智能体。
- 使用 `run_single_patient_workflow` 验证真实 TCIA 单患者或本地演示数据流程。
- 如果没有 TCIA 数据，使用 `create_demo_patient_index` 生成演示索引表。

## Skill: `prepare_tcia_workspace`

### 描述

创建 TCIA: NSCLC-Radiomics 项目工作区，包含 clinical、manifest、dicom、derived、outputs 等目录。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `root` | str | TCIA 工作区根目录，默认 `data/tcia_nsclc_radiomics` |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否创建成功 |
| `workspace` | str | 工作区路径 |
| `subdirs` | list | 创建的子目录 |

### 实现思路

```python
from pathlib import Path

def prepare_tcia_workspace(root="data/tcia_nsclc_radiomics"):
    root = Path(root)
    subdirs = [
        "clinical", "manifest", "dicom",
        "derived/masks", "derived/nrrd", "derived/features",
        "outputs/qc", "outputs/figures", "outputs/logs",
    ]
    for subdir in subdirs:
        (root / subdir).mkdir(parents=True, exist_ok=True)
    return {"success": True, "workspace": str(root), "subdirs": subdirs}
```

### 与前后技能的关系

该技能为后续患者索引、批量分析和报告导出提供统一目录基础。

---

## Skill: `create_patient_index_template`

### 描述

生成患者索引表模板，用于记录 CT、ROI、临床标签和数据划分信息。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `index_path` | str | 输出 CSV 路径 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否成功 |
| `index_path` | str | 索引表路径 |
| `columns` | list | 索引表字段 |

### 实现思路

```python
import pandas as pd

INDEX_COLUMNS = [
    "patient_id", "ct_dir", "rtstruct_path", "seg_path",
    "image_path", "mask_path", "clinical_row_id",
    "time", "event", "split",
]

def create_patient_index_template(index_path):
    pd.DataFrame(columns=INDEX_COLUMNS).to_csv(index_path, index=False)
    return {"success": True, "index_path": index_path, "columns": INDEX_COLUMNS}
```

### 与前后技能的关系

该技能输出的索引表是第 7 节批量计划和第 8 节项目交付的核心输入。

---

## Skill: `create_demo_patient_index`

### 描述

在没有 TCIA 数据时，使用本地 `data/img.nrrd` 和 `data/msk.nrrd` 生成演示索引表。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `output_path` | str | 演示索引表输出路径 |
| `image_path` | str | 本地演示影像路径 |
| `mask_path` | str | 本地演示掩码路径 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否成功 |
| `index_path` | str | 演示索引表路径 |

### 实现思路

```python
def create_demo_patient_index(output_path, image_path="../data/img.nrrd", mask_path="../data/msk.nrrd"):
    df = pd.DataFrame([{
        "patient_id": "DEMO-001",
        "image_path": image_path,
        "mask_path": mask_path,
        "time": 24.0,
        "event": 1,
        "split": "demo",
    }])
    df.to_csv(output_path, index=False)
    return {"success": True, "index_path": output_path}
```

### 与前后技能的关系

该技能保证第 6-8 节在没有 TCIA 数据时仍能验证智能体接口。

---

## Skill: `check_roi_quality`

### 描述

检查影像和 ROI 掩码是否尺寸一致、ROI 是否为空，并返回质量控制信息。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `image_array` | ndarray | 图像数组 |
| `mask_array` | ndarray | 掩码数组 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否通过 QC |
| `roi_voxels` | int | ROI 体素数量 |
| `warnings` | list | 警告信息 |

### 实现思路

```python
def check_roi_quality(image_array, mask_array):
    warnings = []
    if image_array.shape != mask_array.shape:
        warnings.append("image and mask shape mismatch")
    roi_voxels = int(mask_array.sum())
    if roi_voxels == 0:
        warnings.append("empty ROI")
    return {"success": len(warnings) == 0, "roi_voxels": roi_voxels, "warnings": warnings}
```

### 与前后技能的关系

该技能位于影像读取之后、特征提取之前，是避免批量任务静默失败的关键步骤。

---

## Skill: `register_skill`

### 描述

将技能对象注册到智能体技能注册表。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `registry` | SkillRegistry | 技能注册表 |
| `skill` | Skill | 技能实例 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否注册成功 |
| `skill_name` | str | 技能名称 |

### 实现思路

```python
def register_skill(registry, skill):
    registry.register(skill)
    return {"success": True, "skill_name": skill.name}
```

### 与前后技能的关系

该技能把本节创建的 TCIA 数据技能纳入第 7 节 LLM Planner 的可用工具列表。
