# Session 2 调用接口说明

本节课主要涉及医学影像读取和可视化接口。

## 1. SimpleITK 图像读取接口

### 1.1 读取 NRRD/NIfTI 图像

```python
import SimpleITK as sitk

# 读取图像文件
image = sitk.ReadImage('path/to/image.nrrd')
mask = sitk.ReadImage('path/to/mask.nrrd')
```

### 1.2 常用属性访问

| 属性/方法 | 说明 | 返回值类型 |
|-----------|------|------------|
| `image.GetSize()` | 获取图像尺寸 | tuple (x, y, z) |
| `image.GetSpacing()` | 获取体素间距 | tuple (sx, sy, sz) |
| `image.GetOrigin()` | 获取原点坐标 | tuple (ox, oy, oz) |
| `image.GetDirection()` | 获取方向矩阵 | tuple (9 elements) |
| `image.GetPixelIDTypeAsString()` | 获取数据类型 | string |
| `sitk.GetArrayFromImage(image)` | 转换为 numpy 数组 | ndarray (z, y, x) |

### 1.3 重采样接口

```python
# 创建重采样滤波器
resampler = sitk.ResampleImageFilter()
resampler.SetOutputSpacing(new_spacing)
resampler.SetSize(new_size)
resampler.SetOutputDirection(image.GetDirection())
resampler.SetOutputOrigin(image.GetOrigin())
resampler.SetTransform(sitk.Transform())
resampler.SetDefaultPixelValue(image.GetPixelIDValue())
resampler.SetInterpolator(sitk.sitkBSpline)  # 或 sitk.sitkNearestNeighbor

# 执行重采样
resampled_image = resampler.Execute(image)
```

### 1.4 插值方法选项

| 插值方法 | 说明 | 适用场景 |
|----------|------|----------|
| `sitk.sitkNearestNeighbor` | 最近邻 | 掩码图像 |
| `sitk.sitkLinear` | 线性插值 | 一般图像 |
| `sitk.sitkBSpline` | B样条插值 | 高质量图像 |

## 2. Matplotlib 可视化接口

### 2.1 图像显示

```python
import matplotlib.pyplot as plt

# 显示单张切片
plt.imshow(image_array, cmap='gray', vmin=-1000, vmax=400)
plt.axis('off')
plt.title('Axial Slice')
plt.show()
```

### 2.2 掩码叠加

```python
# 半透明叠加掩码
plt.imshow(image_array, cmap='gray')
plt.imshow(mask_array, cmap='Reds', alpha=0.3)  # alpha: 透明度
```

### 2.3 直方图

```python
plt.hist(intensities, bins=50, alpha=0.7, color='steelblue', edgecolor='black')
plt.xlabel('Intensity (HU)')
plt.ylabel('Count')
plt.grid(alpha=0.3)
```

## 3. NumPy 数组操作接口

### 3.1 基本统计

```python
import numpy as np

# ROI 内统计
roi_intensities = image_array[mask_array.astype(bool)]
mean = np.mean(roi_intensities)
std = np.std(roi_intensities)
median = np.median(roi_intensities)
```

### 3.2 坐标计算

```python
# 找到掩码中心
z_indices, y_indices, x_indices = np.where(mask_array)
z_center = int(np.mean(z_indices))
y_center = int(np.mean(y_indices))
x_center = int(np.mean(x_indices))
```

## 4. 智能体辅助代码生成接口

使用 Claude Code + DeepSeek 生成读取脚本：

```bash
# 在终端输入
claude

# 然后输入提示词
# "帮我写一个Python脚本，读取NRRD格式的CT图像和掩码，计算ROI区域的统计特征，并绘制三个正交平面的可视化结果"
```

智能体会自动生成包含以下功能的完整代码：
- 数据读取
- ROI 中心计算
- 三平面可视化
- 灰度分布统计
- 结果保存

## 5. 数据保存接口

### 5.1 保存图像

```python
# 保存为 NRRD 格式
sitk.WriteImage(image, 'output.nrrd')

# 保存为 NIfTI 格式
sitk.WriteImage(image, 'output.nii.gz')
```

### 5.2 保存统计数据

```python
import pandas as pd

stats_df = pd.DataFrame([stats_dict])
stats_df.to_csv('image_stats.csv', index=False)
```

### 5.3 保存可视化

```python
plt.savefig('visualization.png', dpi=150, bbox_inches='tight')
```
