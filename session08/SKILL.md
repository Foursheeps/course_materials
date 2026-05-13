---
name: tcia-project-delivery
description: Run the complete TCIA NSCLC-Radiomics course project, including feature matrix construction, clinical label merging, feature filtering, survival modeling, model comparison, and report export. Use when working on Session 08 end-to-end TCIA project delivery and final course reports.
---

# Session 08: 完整 TCIA 项目交付

## 使用方式

- 使用 `run_tcia_project` 串联第 6-7 节技能，完成端到端项目。
- 使用 `merge_features_with_clinical` 合并影像组学特征和临床标签。
- 使用 `filter_features` 做基础特征清洗和筛选。
- 使用 `run_cox_cross_validation` 训练并验证基线 Cox 模型。
- 使用 `compare_models` 比较不同建模方案。
- 使用 `export_project_report` 导出 Markdown 或 HTML 报告。

## Skill: `run_tcia_project`

### 描述

运行完整 TCIA: NSCLC-Radiomics 课程项目工作流。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `index_path` | str | 患者索引表路径 |
| `clinical_path` | str | 临床表路径，可选 |
| `output_dir` | str | 输出目录 |
| `limit` | int | 调试时限制患者数量 |
| `demo_mode` | bool | 是否使用本地演示模式 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否成功 |
| `num_patients` | int | 纳入样本数 |
| `outputs` | dict | 关键产物路径 |
| `demo_mode` | bool | 是否为演示模式 |

### 实现思路

```python
def run_tcia_project(index_path, clinical_path=None, output_dir="results/tcia_project", limit=None, demo_mode=False):
    # 1. 读取患者索引
    # 2. 执行 QC 和特征提取
    # 3. 合并临床标签或创建演示标签
    # 4. 筛选特征并训练模型
    # 5. 导出报告
    return {"success": True, "outputs": {}, "demo_mode": demo_mode}
```

### 与前后技能的关系

该技能是第 6 节数据技能和第 7 节计划执行能力的总入口。

---

## Skill: `merge_features_with_clinical`

### 描述

按 `patient_id` 合并批量特征表和临床标签表。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `features_path` | str | 特征 CSV 路径 |
| `clinical_path` | str | 临床 CSV 路径 |
| `patient_col` | str | 患者 ID 列名 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否成功 |
| `merged_df` | DataFrame | 合并后的数据 |
| `num_patients` | int | 合并后样本数 |

### 实现思路

```python
def merge_features_with_clinical(features_path, clinical_path, patient_col="patient_id"):
    features = pd.read_csv(features_path)
    clinical = pd.read_csv(clinical_path)
    merged = features.merge(clinical, on=patient_col, how="inner")
    return {"success": True, "merged_df": merged, "num_patients": len(merged)}
```

### 与前后技能的关系

该技能把第 7 节输出的 `batch_features.csv` 转化为可建模数据表。

---

## Skill: `filter_features`

### 描述

执行基础特征清洗，包括缺失值过滤、低方差过滤和数值列选择。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `df` | DataFrame | 合并后的特征和标签表 |
| `time_col` | str | 生存时间列 |
| `event_col` | str | 事件状态列 |
| `patient_col` | str | 患者 ID 列 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否成功 |
| `features_df` | DataFrame | 筛选后的建模表 |
| `selected_features` | list | 保留特征名 |

### 实现思路

```python
def filter_features(df, time_col="time", event_col="event", patient_col="patient_id"):
    feature_cols = [c for c in df.columns if c not in {patient_col, time_col, event_col}]
    X = df[feature_cols].select_dtypes(include="number")
    X = X.loc[:, X.isna().mean() < 0.2]
    X = X.fillna(X.median(numeric_only=True))
    X = X.loc[:, X.var() > 1e-8]
    filtered = pd.concat([df[[patient_col, time_col, event_col]], X], axis=1)
    return {"success": True, "features_df": filtered, "selected_features": list(X.columns)}
```

### 与前后技能的关系

该技能位于临床标签合并之后、模型训练之前，必须只在训练数据内拟合筛选策略以避免数据泄漏。

---

## Skill: `run_cox_cross_validation`

### 描述

使用 Cox 比例风险模型进行交叉验证，并返回 C-index。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `features_df` | DataFrame | 建模数据表 |
| `time_col` | str | 生存时间列 |
| `event_col` | str | 事件状态列 |
| `n_splits` | int | 折数 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否成功 |
| `c_indices` | list | 每折 C-index |
| `mean_c_index` | float | 平均 C-index |

### 实现思路

```python
def run_cox_cross_validation(features_df, time_col="time", event_col="event", n_splits=5):
    from sklearn.model_selection import KFold
    from lifelines import CoxPHFitter
    from lifelines.utils import concordance_index
    kf = KFold(n_splits=n_splits, shuffle=True, random_state=42)
    c_indices = []
    for train_idx, test_idx in kf.split(features_df):
        train_df = features_df.iloc[train_idx]
        test_df = features_df.iloc[test_idx]
        cph = CoxPHFitter(penalizer=0.1)
        cph.fit(train_df, duration_col=time_col, event_col=event_col)
        risk = cph.predict_partial_hazard(test_df)
        c_indices.append(float(concordance_index(test_df[time_col], -risk, test_df[event_col])))
    return {"success": True, "c_indices": c_indices, "mean_c_index": float(np.mean(c_indices))}
```

### 与前后技能的关系

该技能提供第 8 节项目的基线模型结果。

---

## Skill: `export_project_report`

### 描述

导出 TCIA 课程项目报告，包含数据摘要、模型结果、日志摘要和局限性。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `project_result` | dict | 项目运行结果 |
| `output_path` | str | 报告输出路径 |

### 输出

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `success` | bool | 是否成功 |
| `report_path` | str | 报告路径 |

### 实现思路

```python
def export_project_report(project_result, output_path="analysis_report.md"):
    lines = [
        "# TCIA NSCLC-Radiomics 课程项目报告",
        "",
        f"- 样本数: {project_result.get('num_patients', 'NA')}",
        f"- 演示模式: {project_result.get('demo_mode', False)}",
        f"- 平均 C-index: {project_result.get('mean_c_index', 'NA')}",
        "",
        "## 局限性",
        "- 演示模式结果仅用于流程验证，不能代表医学结论。",
    ]
    Path(output_path).write_text("\n".join(lines), encoding="utf-8")
    return {"success": True, "report_path": output_path}
```

### 与前后技能的关系

该技能生成最终课程项目交付物。
