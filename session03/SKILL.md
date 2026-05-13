---
name: radiomics-feature-modeling
description: Extract radiomics features, standardize feature matrices, train Cox survival models, and plot Kaplan-Meier curves for medical imaging prognosis analysis. Use when working on Session 03 traditional radiomics feature extraction, survival modeling, or risk stratification.
---

# Session 03: 传统影像组学建模

## 使用方式

- 先调用 `extract_radiomics_features` 从影像和掩码提取特征。
- 建模前调用 `standardize_features` 处理特征矩阵，避免量纲影响模型。
- 使用 `build_cox_model` 完成 Cox 比例风险建模并计算 C-index。
- 需要展示高低风险组差异时，调用 `plot_kaplan_meier`。

## Skill: `extract_radiomics_features`

### 描述

该技能使用 PyRadiomics 从医学影像中提取完整的影像组学特征，包括一阶统计、形状特征和纹理特征。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `image_path` | string | 图像文件路径 |
| `mask_path` | string | 掩码文件路径 |
| `settings` | dict | 特征提取器配置 |

### 输出

返回特征提取结果字典，包含以下字段：

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `features` | dict | 所有提取的特征值 |
| `feature_names` | list | 特征名称列表 |
| `feature_df` | DataFrame | 特征 DataFrame |

### 实现思路

```python
from radiomics import featureextractor
import pandas as pd

def extract_radiomics_features(image_path, mask_path, settings=None):
    # 默认配置
    default_settings = {
        'binWidth': 25,
        'resampledPixelSpacing': None,
        'interpolator': 'sitkBSpline',
        'enableCExtensions': True
    }

    if settings is None:
        settings = default_settings
    else:
        default_settings.update(settings)
        settings = default_settings

    # 创建特征提取器
    extractor = featureextractor.RadiomicsFeatureExtractor(**settings)
    extractor.enableAllFeatures()

    # 提取特征
    feature_vector = extractor.execute(image_path, mask_path)

    # 处理结果
    features = {}
    feature_names = []
    for name, value in feature_vector.items():
        if name.startswith('original'):
            try:
                features[name] = float(value)
                feature_names.append(name)
            except:
                pass

    # 创建 DataFrame
    feature_df = pd.DataFrame([features])

    return {
        "features": features,
        "feature_names": feature_names,
        "feature_df": feature_df
    }
```

---

## Skill: `standardize_features`

### 描述

该技能对特征矩阵进行标准化处理，使每个特征具有零均值和单位方差。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `X_train` | DataFrame/ndarray | 训练集特征矩阵 |
| `X_test` | DataFrame/ndarray | 测试集特征矩阵（可选） |

### 输出

返回标准化后的特征矩阵和标准化器。

### 实现思路

```python
from sklearn.preprocessing import StandardScaler
import pandas as pd
import numpy as np

def standardize_features(X_train, X_test=None):
    scaler = StandardScaler()

    if isinstance(X_train, pd.DataFrame):
        feature_names = X_train.columns.tolist()
        X_train_scaled = scaler.fit_transform(X_train)
        X_train_scaled = pd.DataFrame(X_train_scaled, columns=feature_names, index=X_train.index)
    else:
        X_train_scaled = scaler.fit_transform(X_train)
        feature_names = None

    result = {
        "X_train_scaled": X_train_scaled,
        "scaler": scaler,
        "feature_names": feature_names
    }

    if X_test is not None:
        if isinstance(X_test, pd.DataFrame):
            X_test_scaled = scaler.transform(X_test)
            X_test_scaled = pd.DataFrame(X_test_scaled, columns=feature_names, index=X_test.index)
        else:
            X_test_scaled = scaler.transform(X_test)
        result["X_test_scaled"] = X_test_scaled

    return result
```

---

## Skill: `build_cox_model`

### 描述

该技能使用 Cox 比例风险模型进行生存分析建模，支持 LASSO 正则化。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `data` | DataFrame | 包含特征和生存信息的数据 |
| `feature_columns` | list | 特征列名列表 |
| `time_col` | string | 生存时间列名 |
| `event_col` | string | 事件状态列名 |
| `penalizer` | float | 正则化系数 |
| `l1_ratio` | float | L1/L2 混合比例 |

### 输出

返回训练好的模型和评估指标。

### 实现思路

```python
from lifelines import CoxPHFitter
from lifelines.utils import concordance_index
import pandas as pd

def build_cox_model(data, feature_columns, time_col='time', event_col='event',
                    penalizer=0.1, l1_ratio=0.0):
    # 准备数据
    model_data = data[feature_columns + [time_col, event_col]].copy()

    # 创建并拟合模型
    cph = CoxPHFitter(penalizer=penalizer, l1_ratio=l1_ratio)
    cph.fit(model_data, duration_col=time_col, event_col=event_col)

    # 计算 C-index
    predicted_risk = cph.predict_partial_hazard(model_data[feature_columns])
    c_index = concordance_index(
        model_data[time_col],
        -predicted_risk,
        model_data[event_col]
    )

    # 获取非零系数特征
    summary = cph.summary
    non_zero_features = summary[abs(summary['coef']) > 1e-4].index.tolist()

    return {
        "model": cph,
        "summary": summary,
        "c_index": c_index,
        "predicted_risk": predicted_risk,
        "non_zero_features": non_zero_features
    }
```

---

## Skill: `plot_kaplan_meier`

### 描述

该技能根据风险分组绘制 Kaplan-Meier 生存曲线。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `data` | DataFrame | 包含生存信息的数据 |
| `time_col` | string | 生存时间列名 |
| `event_col` | string | 事件状态列名 |
| `group_col` | string | 分组列名 |
| `output_path` | string | 输出图片路径 |

### 输出

保存生存曲线图。

### 实现思路

```python
from lifelines import KaplanMeierFitter
import matplotlib.pyplot as plt

def plot_kaplan_meier(data, time_col='time', event_col='event',
                      group_col='risk_group', output_path='kaplan_meier.png'):
    plt.figure(figsize=(10, 6))
    kmf = KaplanMeierFitter()

    for name, group in data.groupby(group_col):
        kmf.fit(group[time_col], group[event_col], label=f'{name} Risk')
        kmf.plot_survival_function(linewidth=2)

    plt.title('Kaplan-Meier Survival Curves by Risk Group', fontsize=14)
    plt.xlabel('Time', fontsize=12)
    plt.ylabel('Survival Probability', fontsize=12)
    plt.grid(alpha=0.3)
    plt.legend(fontsize=12)
    plt.tight_layout()
    plt.savefig(output_path, dpi=150, bbox_inches='tight')
    plt.close()

    return {"success": True, "output_path": output_path}
```
