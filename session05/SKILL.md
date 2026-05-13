---
name: medical-image-self-supervision
description: Build SimCLR-style 3D medical image self-supervised models, run pretraining, transfer pretrained encoders, and compare model performance. Use when working on Session 05 medical image foundation models, contrastive learning, self-supervised pretraining, or transfer learning.
---

# Session 05: 医学影像自监督与大模型迁移

## 使用方式

- 使用 `build_simclr_model` 创建 3D CNN 编码器和投影头。
- 使用 `pretrain_simclr` 执行自监督预训练，并保存 backbone 权重。
- 使用 `transfer_pretrained_model` 将预训练编码器迁移到下游任务。
- 使用 `compare_model_performance` 对比从头训练、预训练和迁移学习结果。

## Skill: `build_simclr_model`

### 描述

该技能构建一个 SimCLR 自监督学习模型，包含 3D CNN 编码器和投影头。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `in_channels` | int | 输入通道数，默认为 1 |
| `feature_dim` | int | backbone 输出特征维度，默认为 128 |
| `projection_dim` | int | 投影头输出维度，默认为 64 |

### 输出

返回 SimCLR 模型实例。

### 实现思路

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

def build_simclr_model(in_channels=1, feature_dim=128, projection_dim=64):
    class Encoder3D(nn.Module):
        def __init__(self):
            super().__init__()
            self.conv1 = nn.Conv3d(in_channels, 32, 3, stride=1, padding=1)
            self.bn1 = nn.BatchNorm3d(32)
            self.pool1 = nn.MaxPool3d(2)

            self.conv2 = nn.Conv3d(32, 64, 3, stride=1, padding=1)
            self.bn2 = nn.BatchNorm3d(64)
            self.pool2 = nn.MaxPool3d(2)

            self.conv3 = nn.Conv3d(64, 128, 3, stride=1, padding=1)
            self.bn3 = nn.BatchNorm3d(128)
            self.pool3 = nn.MaxPool3d(2)

            self.conv4 = nn.Conv3d(128, 256, 3, stride=1, padding=1)
            self.bn4 = nn.BatchNorm3d(256)
            self.pool4 = nn.AdaptiveAvgPool3d(1)

            self.fc = nn.Linear(256, feature_dim)

        def forward(self, x):
            x = self.pool1(F.relu(self.bn1(self.conv1(x))))
            x = self.pool2(F.relu(self.bn2(self.conv2(x))))
            x = self.pool3(F.relu(self.bn3(self.conv3(x))))
            x = self.pool4(F.relu(self.bn4(self.conv4(x))))
            x = x.view(x.size(0), -1)
            x = self.fc(x)
            return x

    class SimCLR3D(nn.Module):
        def __init__(self):
            super().__init__()
            self.backbone = Encoder3D()
            self.projection_head = nn.Sequential(
                nn.Linear(feature_dim, feature_dim),
                nn.ReLU(),
                nn.Linear(feature_dim, projection_dim)
            )

        def forward(self, x):
            features = self.backbone(x)
            projections = self.projection_head(features)
            return F.normalize(projections, dim=1)

    return SimCLR3D()
```

---

## Skill: `pretrain_simclr`

### 描述

该技能执行 SimCLR 自监督预训练过程。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `model` | nn.Module | SimCLR 模型 |
| `dataloader` | DataLoader | 无标注数据加载器 |
| `num_epochs` | int | 训练轮数 |
| `lr` | float | 学习率 |
| `temperature` | float | NT-Xent 损失温度参数 |

### 输出

返回预训练好的模型和训练历史。

### 实现思路

```python
import torch
import torch.optim as optim
import torch.nn.functional as F

def nt_xent_loss(z1, z2, temperature=0.5):
    batch_size = z1.size(0)
    device = z1.device

    z = torch.cat([z1, z2], dim=0)
    sim_matrix = F.cosine_similarity(z.unsqueeze(1), z.unsqueeze(0), dim=2)
    sim_matrix = sim_matrix / temperature

    mask = torch.eye(2 * batch_size, dtype=torch.bool, device=device)
    sim_matrix = sim_matrix[~mask].view(2 * batch_size, -1)

    labels = torch.cat([
        torch.arange(batch_size, 2*batch_size, device=device) - 1,
        torch.arange(batch_size, device=device)
    ])

    loss = F.cross_entropy(sim_matrix, labels)
    return loss

def pretrain_simclr(model, dataloader, num_epochs=50, lr=1e-4, temperature=0.5):
    optimizer = optim.Adam(model.parameters(), lr=lr, weight_decay=1e-5)
    scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=num_epochs)

    losses = []

    for epoch in range(num_epochs):
        model.train()
        epoch_loss = 0.0

        for view1, view2 in dataloader:
            optimizer.zero_grad()

            z1 = model(view1)
            z2 = model(view2)

            loss = nt_xent_loss(z1, z2, temperature)
            loss.backward()
            optimizer.step()

            epoch_loss += loss.item()

        avg_loss = epoch_loss / len(dataloader)
        losses.append(avg_loss)
        scheduler.step()

    return {
        "model": model,
        "losses": losses,
        "final_loss": losses[-1]
    }
```

---

## Skill: `transfer_pretrained_model`

### 描述

该技能将预训练模型的权重迁移到下游任务模型，支持不同的微调策略。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `pretrained_encoder` | nn.Module | 预训练编码器 |
| `task_type` | str | 下游任务类型 |
| `freeze_encoder` | bool | 是否冻结编码器 |
| `num_classes` | int | 分类任务类别数 |

### 输出

返回下游任务模型。

### 实现思路

```python
import torch.nn as nn

def transfer_pretrained_model(pretrained_encoder, task_type='classification',
                              freeze_encoder=False, num_classes=None, feature_dim=128):
    # 冻结编码器（如需要）
    if freeze_encoder:
        for param in pretrained_encoder.parameters():
            param.requires_grad = False

    # 根据任务类型构建 head
    if task_type == 'classification':
        head = nn.Sequential(
            nn.Linear(feature_dim, 64),
            nn.BatchNorm1d(64),
            nn.ReLU(),
            nn.Dropout(0.3),
            nn.Linear(64, num_classes)
        )
    elif task_type == 'survival':
        head = nn.Sequential(
            nn.Linear(feature_dim, 64),
            nn.BatchNorm1d(64),
            nn.ReLU(),
            nn.Dropout(0.3),
            nn.Linear(64, 1)
        )
    else:
        raise ValueError(f"Unsupported task type: {task_type}")

    # 组装完整模型
    class DownstreamModel(nn.Module):
        def __init__(self, encoder, head):
            super().__init__()
            self.encoder = encoder
            self.head = head

        def forward(self, x):
            features = self.encoder(x)
            output = self.head(features)
            return output, features

    return DownstreamModel(pretrained_encoder, head)
```

---

## Skill: `compare_model_performance`

### 描述

该技能对比不同初始化策略的模型在下游任务上的性能。

### 输入

| 参数名 | 类型 | 描述 |
|--------|------|------|
| `model_configs` | list | 模型配置列表 |
| `train_loader` | DataLoader | 训练数据 |
| `val_loader` | DataLoader | 验证数据 |
| `metric_func` | callable | 评估指标函数 |

### 输出

返回性能对比结果。
