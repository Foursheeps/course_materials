# Session 3 调用接口说明

本节课主要涉及影像组学特征提取、特征筛选和生存分析建模接口。

## 1. PyRadiomics 特征提取接口

### 1.1 基本用法

```python
from radiomics import featureextractor

# 创建特征提取器
settings = {
    'binWidth': 25,                  # 灰度直方图 bin 宽度
    'resampledPixelSpacing': None,   # 重采样间距 (None 表示不重采样)
    'interpolator': 'sitkBSpline',   # 插值方法
    'enableCExtensions': True        # 启用 C 扩展加速
}

extractor = featureextractor.RadiomicsFeatureExtractor(**settings)
```

### 1.2 启用特征类

```python
# 启用所有特征类
extractor.enableAllFeatures()

# 或启用特定特征类
extractor.enableFeatureClass('firstorder')   # 一阶统计
extractor.enableFeatureClass('shape')         # 形状特征
extractor.enableFeatureClass('glcm')          # 灰度共生矩阵
extractor.enableFeatureClass('glrlm')         # 灰度游程矩阵
extractor.enableFeatureClass('glszm')         # 灰度大小区域矩阵
extractor.enableFeatureClass('gldm')          # 灰度依赖矩阵
extractor.enableFeatureClass('ngtdm')         # 邻域灰度差矩阵
```

### 1.3 执行特征提取

```python
import SimpleITK as sitk

# 读取图像和掩码
image = sitk.ReadImage('path/to/image.nrrd')
mask = sitk.ReadImage('path/to/mask.nrrd')

# 提取特征
feature_vector = extractor.execute(image, mask)
```

### 1.4 特征提取器配置参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `binWidth` | int | 25 | 灰度离散化 bin 宽度 |
| `resampledPixelSpacing` | list | None | 重采样体素间距 (x, y, z) |
| `interpolator` | string | 'sitkBSpline' | 插值方法 |
| `normalize` | bool | False | 是否归一化图像 |
| `normalizeScale` | float | 1 | 归一化尺度 |
| `removeOutliers` | float | None | 异常值截断阈值 (标准差倍数) |

## 2. Scikit-learn 预处理接口

### 2.1 特征标准化

```python
from sklearn.preprocessing import StandardScaler

# 创建标准化器
scaler = StandardScaler()

# 拟合并转换
X_scaled = scaler.fit_transform(X)

# 保存标准化器（用于测试集）
import joblib
joblib.dump(scaler, 'scaler.pkl')
```

### 2.2 特征选择

```python
from sklearn.feature_selection import SelectKBest, f_classif

# 选择 K 个最佳特征
selector = SelectKBest(score_func=f_classif, k=20)
X_selected = selector.fit_transform(X, y)

# 获取选中特征的索引
selected_indices = selector.get_support(indices=True)
```

## 3. Lifelines 生存分析接口

### 3.1 Cox 比例风险模型

```python
from lifelines import CoxPHFitter

# 创建 Cox 模型
cph = CoxPHFitter(
    penalizer=0.1,      # L2 正则化系数
    l1_ratio=0.0        # L1/L2 混合比例 (0=L2, 1=L1)
)

# 拟合模型
cph.fit(
    df,                        # 包含特征和生存信息的 DataFrame
    duration_col='time',       # 生存时间列名
    event_col='event'          # 事件状态列名 (1=事件, 0=删失)
)

# 查看模型摘要
print(cph.summary)
```

### 3.2 LASSO-Cox 配置

```python
# LASSO (L1 正则化)
cph_lasso = CoxPHFitter(penalizer=0.5, l1_ratio=1.0)
```

### 3.3 模型预测

```python
# 预测风险评分 (偏风险)
risk_scores = cph.predict_partial_hazard(X_test)

# 预测生存函数
survival_functions = cph.predict_survival_function(X_test)

# 预测中位生存时间
median_survival = cph.predict_median(X_test)
```

### 3.4 C-index 计算

```python
from lifelines.utils import concordance_index

c_index = concordance_index(
    event_times,       # 实际生存时间
    predicted_scores,  # 预测风险评分 (注意负号)
    event_observed     # 事件状态
)
```

### 3.5 Kaplan-Meier 曲线

```python
from lifelines import KaplanMeierFitter

kmf = KaplanMeierFitter()
kmf.fit(survival_times, event_observed, label='Group')
kmf.plot_survival_function(linewidth=2)
```

## 4. 智能体辅助代码生成

使用 Claude Code + DeepSeek 生成特征提取和建模脚本：

```bash
# 启动 Claude Code
claude

# 提示示例：
# "帮我写一个完整的影像组学分析脚本，使用PyRadiomics提取特征，进行LASSO-Cox建模，并计算C-index和绘制Kaplan-Meier曲线"
```

## 5. 结果保存接口

### 5.1 保存特征矩阵

```python
import pandas as pd

# 保存为 CSV
features_df.to_csv('radiomics_features.csv', index=False)
```

### 5.2 保存模型

```python
import joblib

# 保存 Cox 模型
joblib.dump(cph, 'cox_model.pkl')

# 加载模型
cph_loaded = joblib.load('cox_model.pkl')
```

### 5.3 保存可视化结果

```python
import matplotlib.pyplot as plt

# 保存图片
plt.savefig('results.png', dpi=150, bbox_inches='tight')
```
