---
name: medical-image-io-visualization
description: Load NRRD or NIfTI medical images, inspect metadata, visualize orthogonal planes, and compute ROI intensity statistics. Use when working on Session 02 image data reading, mask handling, visualization, or basic image statistics.
---

# Session 02: 医学影像读取与可视化

## 使用方式

- 先调用 `load_nrrd_image` 读取影像和可选掩码，并保留 spacing、origin、shape 等元信息。
- 需要检查影像空间位置时，调用 `visualize_orthogonal_planes` 生成三正交平面可视化。
- 需要描述 ROI 灰度分布时，调用 `compute_intensity_statistics`。
- 所有下游技能应优先复用本文件输出的 `image_np`、`mask_np` 和空间元信息。

## Skill: `load_nrrd_image`

### 描述

该技能用于读取 NRRD/NIfTI 格式的医学影像数据，提取关键元信息并返回图像数组和掩码数组。该技能是后续特征提取和模型构建的基础。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `image_path` | string | 图像文件路径 |
| `mask_path` | string | 掩码文件路径（可选） |

### 输出

返回一个对象（或 JSON 字典），包含以下字段：

| 字段名 | 类型 | 描述 |
|--------|------|------|
| `image_np` | ndarray | 图像数组 (z, y, x) |
| `mask_np` | ndarray | 掩码数组 (z, y, x) |
| `spacing` | tuple | 体素间距 (sx, sy, sz) |
| `origin` | tuple | 原点坐标 |
| `image_size` | tuple | 图像尺寸 |
| `roi_center` | tuple | ROI 中心坐标 (z, y, x) |
| `roi_voxels` | int | ROI 内体素数量 |

### 实现思路

```python
import SimpleITK as sitk
import numpy as np

def load_nrrd_image(image_path, mask_path=None):
    # 读取图像
    img_sitk = sitk.ReadImage(image_path)
    img_np = sitk.GetArrayFromImage(img_sitk)

    result = {
        "image_np": img_np,
        "spacing": img_sitk.GetSpacing(),
        "origin": img_sitk.GetOrigin(),
        "image_size": img_np.shape,
        "mask_np": None,
        "roi_center": None,
        "roi_voxels": 0
    }

    # 读取掩码（如果提供）
    if mask_path:
        msk_sitk = sitk.ReadImage(mask_path)
        msk_np = sitk.GetArrayFromImage(msk_sitk).astype(bool)
        result["mask_np"] = msk_np
        result["roi_voxels"] = int(msk_np.sum())

        # 计算 ROI 中心
        if msk_np.sum() > 0:
            z_idx, y_idx, x_idx = np.where(msk_np)
            result["roi_center"] = (
                int(np.mean(z_idx)),
                int(np.mean(y_idx)),
                int(np.mean(x_idx))
            )

    return result
```

---

## Skill: `visualize_orthogonal_planes`

### 描述

该技能用于生成医学影像三个正交平面（轴位、冠状位、矢状位）的可视化结果，并支持 ROI 掩码叠加。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `image_np` | ndarray | 图像数组 (z, y, x) |
| `mask_np` | ndarray | 掩码数组 (z, y, x) |
| `center` | tuple | ROI 中心坐标 (z, y, x) |
| `window_level` | tuple | 窗宽窗位 (W, L) |
| `output_path` | string | 输出图片路径 |

### 输出

保存可视化图片到指定路径，返回保存状态。

### 实现思路

```python
import matplotlib.pyplot as plt
import numpy as np

def visualize_orthogonal_planes(image_np, mask_np=None, center=None,
                                window_level=None, output_path='orthogonal_planes.png'):
    if center is None:
        center = tuple(s // 2 for s in image_np.shape)

    z_c, y_c, x_c = center

    # 应用窗宽窗位
    if window_level:
        ww, wl = window_level
        vmin = wl - ww // 2
        vmax = wl + ww // 2
    else:
        vmin, vmax = -1000, 400

    fig, axes = plt.subplots(1, 3, figsize=(15, 5))

    # 轴位
    axes[0].imshow(image_np[z_c, :, :], cmap='gray', vmin=vmin, vmax=vmax)
    if mask_np is not None:
        axes[0].imshow(mask_np[z_c, :, :], cmap='Reds', alpha=0.3)
    axes[0].set_title(f'Axial (z={z_c})')
    axes[0].axis('off')

    # 冠状位
    axes[1].imshow(image_np[:, y_c, :], cmap='gray', vmin=vmin, vmax=vmax)
    if mask_np is not None:
        axes[1].imshow(mask_np[:, y_c, :], cmap='Reds', alpha=0.3)
    axes[1].set_title(f'Coronal (y={y_c})')
    axes[1].axis('off')

    # 矢状位
    axes[2].imshow(image_np[:, :, x_c], cmap='gray', vmin=vmin, vmax=vmax)
    if mask_np is not None:
        axes[2].imshow(mask_np[:, :, x_c], cmap='Reds', alpha=0.3)
    axes[2].set_title(f'Sagittal (x={x_c})')
    axes[2].axis('off')

    plt.tight_layout()
    plt.savefig(output_path, dpi=150, bbox_inches='tight')
    plt.close()

    return {"success": True, "output_path": output_path}
```

---

## Skill: `compute_intensity_statistics`

### 描述

该技能用于计算 ROI 区域内的灰度强度统计特征。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `image_np` | ndarray | 图像数组 |
| `mask_np` | ndarray | 掩码数组 |

### 输出

返回统计特征字典。

### 实现思路

```python
import numpy as np

def compute_intensity_statistics(image_np, mask_np):
    roi_intensities = image_np[mask_np.astype(bool)]

    stats = {
        "mean": float(np.mean(roi_intensities)),
        "std": float(np.std(roi_intensities)),
        "median": float(np.median(roi_intensities)),
        "min": float(np.min(roi_intensities)),
        "max": float(np.max(roi_intensities)),
        "percentile_25": float(np.percentile(roi_intensities, 25)),
        "percentile_75": float(np.percentile(roi_intensities, 75)),
        "skewness": float((np.mean((roi_intensities - np.mean(roi_intensities))**3)) /
                          (np.std(roi_intensities)**3)),
        "kurtosis": float((np.mean((roi_intensities - np.mean(roi_intensities))**4)) /
                          (np.std(roi_intensities)**4) - 3),
        "roi_voxels": int(len(roi_intensities))
    }

    return stats
```
