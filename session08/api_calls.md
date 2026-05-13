# Session 8 调用接口说明：完整 TCIA 项目交付

本节课提供端到端项目接口：从患者索引表出发，完成 QC、特征矩阵构建、标签合并、模型训练、模型比较和报告导出。

## 1. 一键运行接口

```python
def run_tcia_project(
    index_path,
    clinical_path=None,
    output_dir="results/tcia_project",
    limit=None,
    demo_mode=False,
):
    """
    运行完整 TCIA 课程项目。

    参数:
    - index_path: patient_index.csv 路径
    - clinical_path: 临床表路径，可选
    - output_dir: 输出目录
    - limit: 调试时限制患者数量
    - demo_mode: 没有 TCIA 数据时使用本地演示数据
    """
    ...
```

## 2. 特征矩阵与临床标签合并

```python
import pandas as pd

def merge_features_with_clinical(features_path, clinical_path, patient_col="patient_id"):
    features = pd.read_csv(features_path)
    clinical = pd.read_csv(clinical_path)
    merged = features.merge(clinical, on=patient_col, how="inner")
    return {
        "success": True,
        "merged_df": merged,
        "num_patients": len(merged),
        "num_features": features.shape[1] - 1,
    }
```

如果没有真实临床表，必须显式进入演示模式：

```python
def create_demo_labels(patient_ids):
    return pd.DataFrame({
        "patient_id": patient_ids,
        "time": [12 + i * 3 for i in range(len(patient_ids))],
        "event": [i % 2 for i in range(len(patient_ids))],
    })
```

## 3. 特征筛选接口

```python
def filter_features(df, time_col="time", event_col="event", patient_col="patient_id"):
    feature_cols = [c for c in df.columns if c not in {patient_col, time_col, event_col}]
    X = df[feature_cols].select_dtypes(include="number")

    # 删除缺失比例过高和低方差特征
    X = X.loc[:, X.isna().mean() < 0.2]
    X = X.fillna(X.median(numeric_only=True))
    X = X.loc[:, X.var() > 1e-8]

    filtered = pd.concat([df[[patient_col, time_col, event_col]], X], axis=1)
    return {"success": True, "features_df": filtered, "selected_features": list(X.columns)}
```

## 4. Cox 模型与交叉验证

```python
from sklearn.model_selection import KFold

def run_cox_cross_validation(features_df, time_col="time", event_col="event", n_splits=5):
    from lifelines import CoxPHFitter
    from lifelines.utils import concordance_index

    kf = KFold(n_splits=n_splits, shuffle=True, random_state=42)
    c_indices = []

    for train_idx, test_idx in kf.split(features_df):
        train_df = features_df.iloc[train_idx].copy()
        test_df = features_df.iloc[test_idx].copy()

        cph = CoxPHFitter(penalizer=0.1)
        cph.fit(train_df, duration_col=time_col, event_col=event_col)

        risk = cph.predict_partial_hazard(test_df)
        c_index = concordance_index(test_df[time_col], -risk, test_df[event_col])
        c_indices.append(float(c_index))

    return {
        "success": True,
        "c_indices": c_indices,
        "mean_c_index": float(sum(c_indices) / len(c_indices)),
    }
```

## 5. 报告导出接口

```python
def export_project_report(project_result, output_path="analysis_report.md"):
    lines = [
        "# TCIA NSCLC-Radiomics 课程项目报告",
        "",
        "## 数据摘要",
        f"- 样本数: {project_result.get('num_patients', 'NA')}",
        f"- 演示模式: {project_result.get('demo_mode', False)}",
        "",
        "## 模型结果",
        f"- 平均 C-index: {project_result.get('mean_c_index', 'NA')}",
        "",
        "## 局限性",
        "- 若使用演示模式，结果仅用于流程验证。",
        "- 真实研究需要严格训练/验证划分和外部验证。",
    ]
    with open(output_path, "w", encoding="utf-8") as f:
        f.write("\n".join(lines))
    return {"success": True, "report_path": output_path}
```

## 6. 最终产物清单

```tree
results/tcia_project/
├── qc_summary.csv
├── batch_features.csv
├── merged_features_clinical.csv
├── model_results.csv
├── execution_log.csv
├── figures/
└── analysis_report.md
```

## 7. 参考资料

- TCIA NSCLC-Radiomics: https://www.cancerimagingarchive.net/collection/nsclc-radiomics/
- Aerts et al. 2014: https://doi.org/10.1038/ncomms5006
