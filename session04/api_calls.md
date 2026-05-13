# Session 4 调用接口说明

本节课主要涉及 PyTorch 深度学习模型构建、训练和评估接口。

## 1. PyTorch 基础接口

### 1.1 Tensor 操作

```python
import torch

# 创建张量
x = torch.tensor([1, 2, 3], dtype=torch.float32)
x = torch.randn(8, 1, 64, 64, 32)  # (B, C, D, H, W)

# 张量维度变换
x = x.view(x.size(0), -1)  # 展平
x = x.permute(0, 2, 3, 4, 1)  # 维度重排

# GPU 计算
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
x = x.to(device)
```

### 1.2 数据集和数据加载

```python
from torch.utils.data import Dataset, DataLoader

class CustomDataset(Dataset):
    def __init__(self, data, targets):
        self.data = data
        self.targets = targets

    def __len__(self):
        return len(self.data)

    def __getitem__(self, idx):
        return self.data[idx], self.targets[idx]

# 创建数据加载器
dataloader = DataLoader(dataset, batch_size=32, shuffle=True, num_workers=4)
```

## 2. 3D CNN 层接口

### 2.1 卷积层

```python
import torch.nn as nn

# 3D 卷积
conv3d = nn.Conv3d(
    in_channels=1,      # 输入通道数（灰度图=1）
    out_channels=32,    # 输出通道数
    kernel_size=3,      # 卷积核大小
    stride=1,           # 步长
    padding=1           # 填充
)

# 批归一化
bn = nn.BatchNorm3d(32)

# 池化
max_pool = nn.MaxPool3d(kernel_size=2, stride=2)  # 尺寸减半
avg_pool = nn.AdaptiveAvgPool3d(1)  # 自适应平均池化到 1×1×1
```

### 2.2 全连接层

```python
# 全连接层
linear = nn.Linear(
    in_features=256,   # 输入特征维度
    out_features=128   # 输出特征维度
)

# Dropout
dropout = nn.Dropout(p=0.3)

# 激活函数
relu = nn.ReLU()
```

## 3. 优化器和学习率调度

### 3.1 优化器

```python
import torch.optim as optim

# Adam 优化器
optimizer = optim.Adam(
    model.parameters(),
    lr=1e-4,              # 学习率
    weight_decay=1e-5     # L2 正则化
)

# SGD 优化器
optimizer = optim.SGD(
    model.parameters(),
    lr=1e-3,
    momentum=0.9,
    weight_decay=1e-4
)
```

### 3.2 学习率调度器

```python
# ReduceLROnPlateau（根据验证指标调整）
scheduler = optim.lr_scheduler.ReduceLROnPlateau(
    optimizer,
    mode='min',       # 'min'（指标越小越好）或 'max'（越大越好）
    patience=5,       # 多少个 epoch 没有改善后降低学习率
    factor=0.5        # 学习率降低因子（乘以 0.5）
)

# Cosine Annealing（余弦退火）
scheduler = optim.lr_scheduler.CosineAnnealingLR(
    optimizer,
    T_max=50,          # 最大迭代次数
    eta_min=1e-6       # 最小学习率
)
```

## 4. 训练循环

### 4.1 标准训练流程

```python
# 训练模式
model.train()

for batch in dataloader:
    images = batch['image'].to(device)
    times = batch['time'].to(device)
    events = batch['event'].to(device)

    # 梯度清零
    optimizer.zero_grad()

    # 前向传播
    risk, features = model(images)

    # 计算损失
    loss = cox_loss(risk, times, events)

    # 反向传播
    loss.backward()

    # 更新参数
    optimizer.step()
```

### 4.2 验证流程

```python
# 评估模式
model.eval()

with torch.no_grad():  # 不计算梯度
    for batch in val_loader:
        risk, features = model(batch['image'])
        # 计算指标...
```

## 5. 模型保存和加载

```python
# 保存模型权重
torch.save(model.state_dict(), 'model_weights.pth')

# 加载模型权重
model.load_state_dict(torch.load('model_weights.pth'))

# 保存完整模型（包括结构）
torch.save(model, 'complete_model.pth')

# 加载完整模型
model = torch.load('complete_model.pth')
```

## 6. 特征降维和可视化

### 6.1 PCA

```python
from sklearn.decomposition import PCA
from sklearn.preprocessing import StandardScaler

# 标准化
scaler = StandardScaler()
features_scaled = scaler.fit_transform(features)

# PCA 降维
pca = PCA(n_components=2)
features_2d = pca.fit_transform(features_scaled)

# 解释方差比
print(pca.explained_variance_ratio_)
```

### 6.2 t-SNE

```python
from sklearn.manifold import TSNE

tsne = TSNE(n_components=2, perplexity=30, random_state=42)
features_tsne = tsne.fit_transform(features_scaled)
```

## 7. 智能体辅助代码生成

使用 Claude Code + DeepSeek 生成深度学习代码：

```bash
claude

# 提示示例：
# "帮我用PyTorch写一个3D CNN用于医学影像生存预测，包括数据加载、模型定义、Cox损失函数、训练循环和评估脚本"
```

## 8. 完整端到端训练脚本模板

```python
# 1. 配置
device = torch.device('cuda' if torch.cuda.is_available() else 'cpu')
num_epochs = 100
patience = 20
best_cindex = 0.0
early_stop_count = 0

# 2. 数据准备
train_loader = DataLoader(train_dataset, batch_size=16, shuffle=True)
val_loader = DataLoader(val_dataset, batch_size=16, shuffle=False)

# 3. 模型初始化
model = DeepSurvivalModel().to(device)
optimizer = optim.Adam(model.parameters(), lr=1e-4)
scheduler = optim.lr_scheduler.ReduceLROnPlateau(optimizer, patience=5)

# 4. 训练循环
for epoch in range(num_epochs):
    # 训练...
    # 验证...

    # 早停
    if val_cindex > best_cindex:
        best_cindex = val_cindex
        early_stop_count = 0
        torch.save(model.state_dict(), 'best_model.pth')
    else:
        early_stop_count += 1
        if early_stop_count >= patience:
            print(f"Early stopping at epoch {epoch}")
            break
```
