# Session 8 调用接口说明

本节课是课程总结，提供完整智能体的调用接口和使用指南。

## 1. 完整智能体调用接口

### 1.1 一键运行完整分析

```python
# 导入智能体
from medical_image_agent import CompleteMedicalImageAgent, SkillRegistry

# 注册技能
registry = SkillRegistry()
registry.register(LoadImageSkill())
registry.register(VisualizeSkill())
registry.register(ExtractRadiomicsFeaturesSkill())
registry.register(TrainSurvivalModelSkill())
registry.register(EvaluateSurvivalSkill())
registry.register(GenerateReportSkill())

# 创建智能体
agent = CompleteMedicalImageAgent(registry)

# 运行完整分析
result = agent.run_prognosis_analysis(
    image_path='data/img.nrrd',
    mask_path='data/msk.nrrd',
    output_dir='results'
)

# 查看结果
print(f"C-index: {result['results']['train_survival_model']['c_index']:.4f}")
```

### 1.2 各步骤独立调用

```python
# 步骤 1: 读取数据
load_skill = registry.get_skill('load_image')
data = load_skill.execute(image_path='data/img.nrrd', mask_path='data/msk.nrrd')

# 步骤 2: 可视化
viz_skill = registry.get_skill('visualize')
viz_skill.execute(
    image_array=data['image_array'],
    mask_array=data['mask_array'],
    output_path='viz.png'
)

# 步骤 3: 特征提取
feat_skill = registry.get_skill('extract_radiomics_features')
features = feat_skill.execute(
    image_array=data['image_array'],
    mask_array=data['mask_array']
)
```

## 2. 预后分析完整参数

### 2.1 智能体主函数参数

```python
agent.run_prognosis_analysis(
    image_path: str,           # 图像文件路径 (NRRD/NIfTI)
    mask_path: str,            # ROI 掩码文件路径
    time_value: float = 24.0, # 生存时间（月）
    event_value: bool = True,  # 事件状态 (True=发生, False=删失)
    output_dir: str = 'results' # 输出目录
) -> Dict[str, Any]
```

### 2.2 返回值结构

```python
{
    "success": bool,           # 是否成功
    "output_dir": str,         # 输出目录路径
    "results": {
        "load_image": {...},        # 数据读取结果
        "visualize": {...},         # 可视化结果
        "extract_radiomics_features": {...},  # 特征提取结果
        "train_survival_model": {...},          # 模型训练结果
        "evaluate_survival": {...},              # 评估结果
        "generate_report": {...}                 # 报告生成
    },
    "log": List[Dict]          # 执行日志
}
```

## 3. 在 Claude Code 中使用

### 3.1 环境配置

```bash
# 配置 DeepSeek API（在 Claude Code 启动前执行）
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=your_api_key
export ANTHROPIC_MODEL=deepseek-v4-pro[1m]

# 启动 Claude Code
cd your_project
claude
```

### 3.2 常用命令示例

```bash
# 基础分析
"帮我读取 data 目录中的 NRRD 影像并提取影像组学特征"

# 完整分析
"使用 session08 的智能体对 data 目录的影像进行完整预后分析，结果保存到 results 文件夹"

# 自定义分析
"修改特征提取技能，添加更多纹理特征，然后重新运行分析"

# 模型优化
"尝试用不同的机器学习模型（如 Random Survival Forest）替代 Cox 模型，比较性能"
```

## 4. 批量处理接口

### 4.1 多患者批量分析

```python
def batch_analysis(image_paths, mask_paths, output_dir='batch_results'):
    \"\"\"批量处理多个患者\"\"\"\n
    all_features = []

    for i, (img_path, msk_path) in enumerate(zip(image_paths, mask_paths)):
        print(f'Processing patient {i+1}/{len(image_paths)}')

        patient_dir = os.path.join(output_dir, f'patient_{i:03d}')
        os.makedirs(patient_dir, exist_ok=True)

        result = agent.run_prognosis_analysis(
            image_path=img_path,
            mask_path=msk_path,
            output_dir=patient_dir
        )

        if result['success']:
            features = result['results']['extract_radiomics_features']['features_df']
            features['patient_id'] = i
            all_features.append(features)

    # 合并所有特征
    combined_features = pd.concat(all_features, ignore_index=True)
    combined_features.to_csv(os.path.join(output_dir, 'all_features.csv'), index=False)

    return combined_features
```

### 4.2 交叉验证接口

```python
from sklearn.model_selection import KFold

def cross_validation_analysis(features_df, time_col, event_col, n_splits=5):
    \"\"\"交叉验证评估模型性能\"\"\"\n
    kf = KFold(n_splits=n_splits, shuffle=True, random_state=42)
    c_indices = []

    for fold, (train_idx, val_idx) in enumerate(kf.split(features_df)):
        print(f'Fold {fold+1}/{n_splits}')

        train_df = features_df.iloc[train_idx]
        val_df = features_df.iloc[val_idx]

        # 训练模型
        cph = CoxPHFitter(penalizer=0.1)
        cph.fit(train_df, duration_col=time_col, event_col=event_col)

        # 评估
        risk = cph.predict_partial_hazard(val_df)
        c_index = concordance_index(val_df[time_col], -risk, val_df[event_col])
        c_indices.append(c_index)

        print(f'  C-index: {c_index:.4f}')

    return {
        'c_indices': c_indices,
        'mean_c_index': np.mean(c_indices),
        'std_c_index': np.std(c_indices)
    }
```

## 5. 自定义技能扩展接口

### 5.1 添加新技能

```python
class CustomFeatureExtractor(Skill):
    @property
    def name(self):
        return 'extract_custom_features'

    @property
    def description(self):
        return \"\"\"自定义特征提取器\"\"\"\n

    def execute(self, image_array, mask_array):
        # 实现自定义特征提取逻辑
        features = {
            'custom_feature_1': ...,
            'custom_feature_2': ...,
        }
        return {
            'success': True,
            'features': features,
            'features_df': pd.DataFrame([features])
        }

# 注册到智能体
registry.register(CustomFeatureExtractor())
```

### 5.2 自定义模型训练

```python
class CustomModelTrainer(Skill):
    @property
    def name(self):
        return 'train_custom_model'

    def execute(self, features_df, time_col, event_col):
        # 实现自定义模型训练
        from sksurv.ensemble import RandomSurvivalForest

        X = features_df.drop([time_col, event_col], axis=1)
        y = features_df[[event_col, time_col]].to_records(index=False)

        rsf = RandomSurvivalForest(n_estimators=100, random_state=42)
        rsf.fit(X, y)

        return {
            'success': True,
            'model': rsf
        }
```

## 6. 结果导出接口

### 6.1 导出为 JSON

```python
import json

def export_results(result, filepath='results.json'):
    # 转换 numpy 类型为 Python 原生类型
    def convert_for_json(obj):
        if isinstance(obj, np.integer):
            return int(obj)
        elif isinstance(obj, np.floating):
            return float(obj)
        elif isinstance(obj, np.ndarray):
            return obj.tolist()
        elif isinstance(obj, pd.DataFrame):
            return obj.to_dict(orient='records')
        return str(obj)

    with open(filepath, 'w') as f:
        json.dump(result, f, default=convert_for_json, indent=2)
```

### 6.2 导出为 HTML 报告

```python
def export_html_report(result, output_path='report.html'):
    \"\"\"生成 HTML 格式的分析报告\"\"\"\n
    html_content = f'''
    <!DOCTYPE html>
    <html>
    <head>
        <title>医学影像智能分析报告</title>
        <style>
            body {{ font-family: Arial, sans-serif; margin: 40px; }}
            h1 {{ color: #2c3e50; }}
            .metric {{ background: #f8f9fa; padding: 20px; border-radius: 8px; margin: 10px 0; }}
            .visualization {{ max-width: 100%; border-radius: 8px; }}
        </style>
    </head>
    <body>
        <h1>医学影像智能分析报告</h1>

        <div class="metric">
            <h2>模型性能</h2>
            <p>C-index: {result['results']['train_survival_model']['c_index']:.4f}</p>
        </div>

        <h2>可视化结果</h2>
        <img src="roi_visualization.png" class="visualization" alt="ROI Visualization">
        <img src="kaplan_meier.png" class="visualization" alt="Kaplan-Meier Curve">
    </body>
    </html>
    '''

    with open(output_path, 'w', encoding='utf-8') as f:
        f.write(html_content)
```

## 7. 配置文件接口

### 7.1 YAML 配置文件

```yaml
# config.yaml
analysis:
  output_dir: "results"
  random_seed: 42

features:
  extract_first_order: true
  extract_shape: true
  extract_texture: true

model:
  type: "CoxPH"
  penalizer: 0.1
  l1_ratio: 0.0

visualization:
  dpi: 150
  figsize: [15, 5]
```

### 7.2 加载配置

```python
import yaml

def load_config(config_path='config.yaml'):
    with open(config_path, 'r') as f:
        return yaml.safe_load(f)

config = load_config()
agent.run_prognosis_analysis(
    image_path='data/img.nrrd',
    mask_path='data/msk.nrrd',
    output_dir=config['analysis']['output_dir']
)
```
