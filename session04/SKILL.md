---
name: deep-radiomics-modeling
description: Build and train 3D CNN models for medical image feature extraction and survival prediction, then export learned deep features. Use when working on Session 04 deep learning radiomics, PyTorch 3D CNN modeling, or end-to-end prognosis prediction.
---

# Session 04: 深度学习影像组学

## 使用方式

- 使用 `build_3d_cnn_model` 构建 3D CNN 特征提取器和生存预测头。
- 使用 `train_survival_model` 训练模型，并记录损失、C-index 和训练配置。
- 需要迁移到传统建模流程时，调用 `extract_deep_features` 导出深度特征。
- 训练和推理流程应显式处理输入通道、张量维度和设备选择。

## Skill: `build_3d_cnn_model`

### 描述

该技能构建一个 3D 卷积神经网络用于医学影像特征提取和生存预测。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `in_channels` | int | 输入通道数，默认为 1 |
| `feature_dim` | int | CNN 输出特征维度，默认为 256 |
| `mlp_hidden_dims` | list | MLP 隐藏层维度列表 |
| `dropout` | float | Dropout 概率 |

### 输出

返回初始化好的 PyTorch 模型。

### 实现思路

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

def build_3d_cnn_model(in_channels=1, feature_dim=256,
                       mlp_hidden_dims=[128, 64], dropout=0.3):
    class CNN3DFeatureExtractor(nn.Module):
        def __init__(self):
            super().__init__()
            self.conv1 = nn.Conv3d(in_channels, 32, 3, padding=1)
            self.bn1 = nn.BatchNorm3d(32)
            self.pool1 = nn.MaxPool3d(2)

            self.conv2 = nn.Conv3d(32, 64, 3, padding=1)
            self.bn2 = nn.BatchNorm3d(64)
            self.pool2 = nn.MaxPool3d(2)

            self.conv3 = nn.Conv3d(64, 128, 3, padding=1)
            self.bn3 = nn.BatchNorm3d(128)
            self.pool3 = nn.MaxPool3d(2)

            self.conv4 = nn.Conv3d(128, 256, 3, padding=1)
            self.bn4 = nn.BatchNorm3d(256)
            self.pool4 = nn.AdaptiveAvgPool3d(1)

            self.projection = nn.Linear(256, feature_dim)

        def forward(self, x):
            x = self.pool1(F.relu(self.bn1(self.conv1(x))))
            x = self.pool2(F.relu(self.bn2(self.conv2(x))))
            x = self.pool3(F.relu(self.bn3(self.conv3(x))))
            x = self.pool4(F.relu(self.bn4(self.conv4(x))))
            x = x.view(x.size(0), -1)
            features = self.projection(x)
            return features

    class MLPHead(nn.Module):
        def __init__(self):
            super().__init__()
            layers = []
            prev_dim = feature_dim
            for hidden_dim in mlp_hidden_dims:
                layers.extend([
                    nn.Linear(prev_dim, hidden_dim),
                    nn.BatchNorm1d(hidden_dim),
                    nn.ReLU(),
                    nn.Dropout(dropout)
                ])
                prev_dim = hidden_dim
            layers.append(nn.Linear(prev_dim, 1))
            self.network = nn.Sequential(*layers)

        def forward(self, x):
            return self.network(x)

    class DeepSurvivalModel(nn.Module):
        def __init__(self):
            super().__init__()
            self.cnn = CNN3DFeatureExtractor()
            self.mlp = MLPHead()

        def forward(self, x):
            features = self.cnn(x)
            risk = self.mlp(features)
            return risk, features

    return DeepSurvivalModel()
```

---

## Skill: `train_survival_model`

### 描述

该技能使用 Cox 损失函数训练深度学习生存预测模型。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `model` | nn.Module | PyTorch 模型 |
| `train_loader` | DataLoader | 训练数据加载器 |
| `val_loader` | DataLoader | 验证数据加载器 |
| `num_epochs` | int | 训练轮数 |
| `lr` | float | 学习率 |
| `device` | str | 计算设备 |

### 输出

返回训练好的模型和训练历史。

### 实现思路

```python
import torch
import torch.optim as optim
from lifelines.utils import concordance_index
import numpy as np

def cox_loss(risk, time, event):
    risk = risk.view(-1)
    time = time.view(-1)
    event = event.view(-1)

    _, indices = torch.sort(time, descending=True)
    risk_sorted = risk[indices]
    event_sorted = event[indices]

    max_risk = torch.max(risk_sorted)
    risk_exp = torch.exp(risk_sorted - max_risk)
    risk_cumsum = torch.cumsum(risk_exp, dim=0)
    log_risk_cumsum = torch.log(risk_cumsum) + max_risk

    event_indices = torch.where(event_sorted > 0)[0]
    if len(event_indices) == 0:
        return torch.tensor(0.0, requires_grad=True)

    loss = -torch.mean(risk_sorted[event_indices] - log_risk_cumsum[event_indices])
    return loss

def train_survival_model(model, train_loader, val_loader, num_epochs=50,
                          lr=1e-4, device='cpu'):
    model = model.to(device)
    optimizer = optim.Adam(model.parameters(), lr=lr, weight_decay=1e-5)
    scheduler = optim.lr_scheduler.ReduceLROnPlateau(optimizer, patience=5, factor=0.5)

    history = {
        'train_loss': [],
        'val_cindex': [],
        'best_cindex': 0.0,
        'best_model_state': None
    }

    for epoch in range(num_epochs):
        model.train()
        epoch_loss = 0.0

        for batch in train_loader:
            images = batch['image'].to(device)
            times = batch['time'].to(device)
            events = batch['event'].to(device)

            optimizer.zero_grad()
            risk, _ = model(images)
            loss = cox_loss(risk, times, events)
            loss.backward()
            optimizer.step()

            epoch_loss += loss.item()

        avg_loss = epoch_loss / len(train_loader)
        history['train_loss'].append(avg_loss)

        # 验证
        model.eval()
        all_risk = []
        all_time = []
        all_event = []

        with torch.no_grad():
            for batch in val_loader:
                images = batch['image'].to(device)
                risk, _ = model(images)
                all_risk.extend(risk.view(-1).cpu().numpy())
                all_time.extend(batch['time'].view(-1).numpy())
                all_event.extend(batch['event'].view(-1).numpy())

        val_cindex = concordance_index(all_time, -np.array(all_risk), all_event)
        history['val_cindex'].append(val_cindex)

        if val_cindex > history['best_cindex']:
            history['best_cindex'] = val_cindex
            history['best_model_state'] = model.state_dict().copy()

        scheduler.step(avg_loss)

    # 加载最佳模型
    if history['best_model_state'] is not None:
        model.load_state_dict(history['best_model_state'])

    return {
        "model": model,
        "history": history
    }
```

---

## Skill: `extract_deep_features`

### 描述

该技能使用训练好的 CNN 模型提取深度特征。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `model` | nn.Module | 训练好的模型 |
| `dataloader` | DataLoader | 数据加载器 |
| `device` | str | 计算设备 |

### 输出

返回提取的深度特征数组。

### 实现思路

```python
import numpy as np
import torch

def extract_deep_features(model, dataloader, device='cpu'):
    model = model.to(device)
    model.eval()

    all_features = []

    with torch.no_grad():
        for batch in dataloader:
            images = batch['image'].to(device)
            _, features = model(images)
            all_features.append(features.cpu().numpy())

    features_array = np.vstack(all_features)

    return {
        "features": features_array,
        "shape": features_array.shape
    }
```
