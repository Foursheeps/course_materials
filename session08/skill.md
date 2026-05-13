## Skill: `run_complete_prognosis_analysis`

### 描述

该技能运行完整的肿瘤预后分析工作流，从数据读取到报告生成。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `image_path` | str | 医学影像文件路径 (NRRD/NIfTI) |
| `mask_path` | str | ROI 掩码文件路径 |
| `output_dir` | str | 结果输出目录，默认 "results" |

### 输出

返回完整分析结果字典。

### 实现思路

```python
def run_complete_prognosis_analysis(image_path, mask_path, output_dir='results'):
    # 1. 初始化技能注册表
    registry = SkillRegistry()
    registry.register(LoadImageSkill())
    registry.register(VisualizeSkill())
    registry.register(ExtractRadiomicsFeaturesSkill())
    registry.register(TrainSurvivalModelSkill())
    registry.register(EvaluateSurvivalSkill())
    registry.register(GenerateReportSkill())

    # 2. 创建智能体
    agent = CompleteMedicalImageAgent(registry)

    # 3. 运行完整分析
    result = agent.run_prognosis_analysis(
        image_path=image_path,
        mask_path=mask_path,
        output_dir=output_dir
    )

    return result
```

---

## Skill: `batch_analyze_patients`

### 描述

该技能批量处理多个患者的医学影像数据。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `image_paths` | list | 影像文件路径列表 |
| `mask_paths` | list | 掩码文件路径列表 |
| `output_dir` | str | 输出目录 |

### 输出

返回所有患者的特征矩阵。

### 实现思路

```python
def batch_analyze_patients(image_paths, mask_paths, output_dir='batch_results'):
    os.makedirs(output_dir, exist_ok=True)

    # 初始化智能体
    registry = SkillRegistry()
    registry.register(LoadImageSkill())
    registry.register(ExtractRadiomicsFeaturesSkill())

    agent = CompleteMedicalImageAgent(registry)
    load_skill = registry.get_skill('load_image')
    feat_skill = registry.get_skill('extract_radiomics_features')

    all_features = []

    for i, (img_path, msk_path) in enumerate(zip(image_paths, mask_paths)):
        print(f'Processing patient {i+1}/{len(image_paths)}')

        # 读取数据
        data = load_skill.execute(image_path=img_path, mask_path=msk_path)

        # 提取特征
        features = feat_skill.execute(
            image_array=data['image_array'],
            mask_array=data['mask_array']
        )

        # 保存患者ID
        features['features_df']['patient_id'] = i
        all_features.append(features['features_df'])

    # 合并并保存
    combined = pd.concat(all_features, ignore_index=True)
    combined.to_csv(os.path.join(output_dir, 'all_features.csv'), index=False)

    return combined
```

---

## Skill: `run_cross_validation`

### 描述

该技能执行交叉验证评估模型性能。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `features_df` | DataFrame | 特征矩阵（包含 time 和 event 列） |
| `n_splits` | int | 折数，默认 5 |
| `time_col` | str | 生存时间列名 |
| `event_col` | str | 事件列名 |

### 输出

返回交叉验证结果。

### 实现思路

```python
def run_cross_validation(features_df, n_splits=5, time_col='time', event_col='event'):
    from sklearn.model_selection import KFold
    from lifelines import CoxPHFitter
    from lifelines.utils import concordance_index

    kf = KFold(n_splits=n_splits, shuffle=True, random_state=42)
    c_indices = []

    for fold, (train_idx, val_idx) in enumerate(kf.split(features_df)):
        train_df = features_df.iloc[train_idx]
        val_df = features_df.iloc[val_idx]

        # 训练模型
        cph = CoxPHFitter(penalizer=0.1)
        cph.fit(train_df, duration_col=time_col, event_col=event_col)

        # 评估
        risk = cph.predict_partial_hazard(val_df)
        c_index = concordance_index(val_df[time_col], -risk, val_df[event_col])
        c_indices.append(c_index)

    return {
        'c_indices': c_indices,
        'mean_c_index': float(np.mean(c_indices)),
        'std_c_index': float(np.std(c_indices)),
        'min_c_index': float(np.min(c_indices)),
        'max_c_index': float(np.max(c_indices))
    }
```

---

## Skill: `compare_models`

### 描述

该技能比较不同模型在相同数据集上的性能。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `features_df` | DataFrame | 特征矩阵 |
| `model_types` | list | 模型类型列表，如 ['CoxPH', 'RSF'] |
| `time_col` | str | 生存时间列名 |
| `event_col` | str | 事件列名 |

### 输出

返回各模型性能比较结果。

### 实现思路

```python
def compare_models(features_df, model_types=['CoxPH', 'RSF'],
                   time_col='time', event_col='event'):
    from lifelines import CoxPHFitter
    from lifelines.utils import concordance_index

    results = {}

    for model_type in model_types:
        if model_type == 'CoxPH':
            model = CoxPHFitter(penalizer=0.1)
            model.fit(features_df, duration_col=time_col, event_col=event_col)
            risk = model.predict_partial_hazard(features_df)
        elif model_type == 'RSF':
            # Random Survival Forest（需安装 sksurv）
            try:
                from sksurv.ensemble import RandomSurvivalForest
                X = features_df.drop([time_col, event_col], axis=1)
                y = features_df[[event_col, time_col]].to_records(index=False)
                model = RandomSurvivalForest(n_estimators=100, random_state=42)
                model.fit(X, y)
                risk = model.predict(X)
            except ImportError:
                continue

        c_index = concordance_index(features_df[time_col], -risk, features_df[event_col])
        results[model_type] = {'c_index': c_index}

    return results
```

---

## Skill: `export_all_results`

### 描述

该技能将所有分析结果导出为多种格式（CSV, JSON, HTML）。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `result` | dict | 智能体分析结果 |
| `output_dir` | str | 输出目录 |

### 输出

返回导出的文件路径列表。

### 实现思路

```python
def export_all_results(result, output_dir='results'):
    import json

    os.makedirs(output_dir, exist_ok=True)
    exported_files = []

    # 导出特征
    if 'extract_radiomics_features' in result['results']:
        features_df = result['results']['extract_radiomics_features']['features_df']
        feat_path = os.path.join(output_dir, 'features.csv')
        features_df.to_csv(feat_path, index=False)
        exported_files.append(feat_path)

    # 导出性能指标
    if 'train_survival_model' in result['results']:
        perf = {
            'c_index': result['results']['train_survival_model']['c_index'],
            'feature_importance': result['results']['train_survival_model']['feature_importance']
        }
        perf_path = os.path.join(output_dir, 'performance.json')
        with open(perf_path, 'w') as f:
            json.dump(perf, f, indent=2, default=lambda x: float(x) if isinstance(x, np.floating) else x)
        exported_files.append(perf_path)

    # 导出执行日志
    log_path = os.path.join(output_dir, 'execution_log.json')
    with open(log_path, 'w') as f:
        json.dump(result['log'], f, indent=2)
    exported_files.append(log_path)

    return exported_files
```
