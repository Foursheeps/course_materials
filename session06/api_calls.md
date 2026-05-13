# Session 6 调用接口说明：TCIA 数据准备与智能体技能化

本节课的接口目标是把 TCIA: NSCLC-Radiomics 项目整理成可被智能体调用的稳定技能。课堂上可以使用真实 TCIA 数据，也可以使用本地 `data/img.nrrd`、`data/msk.nrrd` 演示模式。

## 1. TCIA 工作区接口

### 1.1 工作区目录约定

```python
from pathlib import Path

def prepare_tcia_workspace(root="data/tcia_nsclc_radiomics"):
    root = Path(root)
    subdirs = [
        "clinical",
        "manifest",
        "dicom",
        "derived/masks",
        "derived/nrrd",
        "derived/features",
        "outputs/qc",
        "outputs/figures",
        "outputs/logs",
    ]
    for subdir in subdirs:
        (root / subdir).mkdir(parents=True, exist_ok=True)
    return {"success": True, "workspace": str(root), "subdirs": subdirs}
```

### 1.2 患者索引表模板

```python
import pandas as pd

INDEX_COLUMNS = [
    "patient_id",
    "ct_dir",
    "rtstruct_path",
    "seg_path",
    "image_path",
    "mask_path",
    "clinical_row_id",
    "time",
    "event",
    "split",
]

def create_patient_index_template(path):
    df = pd.DataFrame(columns=INDEX_COLUMNS)
    df.to_csv(path, index=False)
    return {"success": True, "index_path": path, "columns": INDEX_COLUMNS}
```

## 2. 数据下载与组织说明

TCIA 官方页面提供 NSCLC-Radiomics 集合信息、数据引用和下载入口。生成课程材料或课堂执行前，应以官方页面当前说明为准。

推荐课堂流程：

1. 教师提前下载一个小子集，避免课堂现场下载 35GB 以上数据。
2. 学生按目录约定放置 DICOM、RTSTRUCT/SEG 和临床表。
3. 不把原始 DICOM 提交到 Git 仓库。
4. 用 `patient_index.csv` 管理路径和标签。

## 3. 智能体技能基类

```python
from abc import ABC, abstractmethod
from typing import Dict, Any

class Skill(ABC):
    @property
    @abstractmethod
    def name(self) -> str:
        pass

    @property
    @abstractmethod
    def description(self) -> str:
        pass

    @abstractmethod
    def execute(self, **kwargs) -> Dict[str, Any]:
        pass
```

## 4. 核心技能接口

### 4.1 读取患者索引

```python
def load_patient_index(index_path):
    df = pd.read_csv(index_path)
    required = {"patient_id", "image_path", "mask_path"}
    missing = required - set(df.columns)
    if missing:
        return {"success": False, "error": f"missing columns: {sorted(missing)}"}
    return {"success": True, "patient_index": df, "num_patients": len(df)}
```

### 4.2 单患者影像读取

```python
import os
import SimpleITK as sitk

def load_patient_image(row):
    image_path = row.get("image_path")
    mask_path = row.get("mask_path")
    if not image_path or not os.path.exists(image_path):
        return {"success": False, "error": f"image not found: {image_path}"}
    if not mask_path or not os.path.exists(mask_path):
        return {"success": False, "error": f"mask not found: {mask_path}"}

    image = sitk.GetArrayFromImage(sitk.ReadImage(image_path))
    mask = sitk.GetArrayFromImage(sitk.ReadImage(mask_path)).astype(bool)
    return {
        "success": True,
        "patient_id": row.get("patient_id"),
        "image_array": image,
        "mask_array": mask,
        "image_shape": image.shape,
        "mask_shape": mask.shape,
    }
```

### 4.3 ROI 质量检查

```python
def check_roi_quality(image_array, mask_array):
    warnings = []
    if image_array.shape != mask_array.shape:
        warnings.append("image and mask shape mismatch")
    roi_voxels = int(mask_array.sum())
    if roi_voxels == 0:
        warnings.append("empty ROI")
    return {
        "success": len(warnings) == 0,
        "roi_voxels": roi_voxels,
        "warnings": warnings,
    }
```

## 5. 演示模式接口

```python
def create_demo_patient_index(output_path="demo_patient_index.csv"):
    df = pd.DataFrame([
        {
            "patient_id": "DEMO-001",
            "image_path": "../data/img.nrrd",
            "mask_path": "../data/msk.nrrd",
            "time": 24.0,
            "event": 1,
            "split": "demo",
        }
    ])
    df.to_csv(output_path, index=False)
    return {"success": True, "index_path": output_path}
```

演示模式只能用于验证接口，不可解释为真实预后结论。

## 6. 参考资料

- TCIA NSCLC-Radiomics: https://www.cancerimagingarchive.net/collection/nsclc-radiomics/
- Data citation DOI: https://doi.org/10.7937/K9/TCIA.2015.PF0M9REI
