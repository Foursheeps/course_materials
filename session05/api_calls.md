# Session 5 调用接口说明

本节课主要涉及自监督预训练和迁移学习接口。

## 1. SimCLR 自监督预训练接口

### 1.1 数据增强

```python
import torchvision.transforms as T

# 2D 图像增强（扩展到 3D）
transform = T.Compose([
    T.RandomResizedCrop(size=64, scale=(0.8, 1.0)),
    T.RandomHorizontalFlip(p=0.5),
    T.RandomApply([T.ColorJitter(0.4, 0.4, 0.4, 0.1)], p=0.8),
    T.RandomGrayscale(p=0.2),
    T.GaussianBlur(kernel_size=3),
    T.ToTensor()
])
```

### 1.2 SimCLR 模型定义

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SimCLR(nn.Module):
    def __init__(self, base_encoder, feature_dim=128, projection_dim=128):
        super().__init__()
        self.backbone = base_encoder

        # 投影头 MLP
        self.projection_head = nn.Sequential(
            nn.Linear(feature_dim, feature_dim),
            nn.ReLU(),
            nn.Linear(feature_dim, projection_dim)
        )

    def forward(self, x):
        features = self.backbone(x)
        projections = self.projection_head(features)
        return F.normalize(projections, dim=1)  # L2 归一化
```

### 1.3 NT-Xent 损失函数

```python
def nt_xent_loss(z1, z2, temperature=0.5):
    """
    归一化温度缩放交叉熵损失
    z1, z2: (batch_size, projection_dim) 两个视图的投影特征
    """
    batch_size = z1.size(0)
    device = z1.device

    # 拼接所有样本
    z = torch.cat([z1, z2], dim=0)  # (2B, D)

    # 计算余弦相似度矩阵
    sim_matrix = F.cosine_similarity(z.unsqueeze(1), z.unsqueeze(0), dim=2)

    # 除以温度
    sim_matrix = sim_matrix / temperature

    # 移除对角元素（自身相似度）
    mask = torch.eye(2 * batch_size, dtype=torch.bool, device=device)
    sim_matrix = sim_matrix[~mask].view(2 * batch_size, -1)

    # 构造标签
    labels = torch.cat([
        torch.arange(batch_size, 2*batch_size, device=device) - 1,
        torch.arange(batch_size, device=device)
    ])

    # 交叉熵损失
    loss = F.cross_entropy(sim_matrix, labels)

    return loss
```

## 2. MAE 掩码自编码器接口

### 2.1 Patch 嵌入

```python
class PatchEmbed3D(nn.Module):
    """3D 图像 Patch 嵌入"""
    def __init__(self, img_size=(64, 64, 32), patch_size=8, in_chans=1, embed_dim=256):
        super().__init__()
        self.patch_size = patch_size
        self.num_patches = (img_size[0] // patch_size) * (img_size[1] // patch_size) * (img_size[2] // patch_size)

        self.proj = nn.Conv3d(in_chans, embed_dim, kernel_size=patch_size, stride=patch_size)

    def forward(self, x):
        x = self.proj(x)  # (B, C, D/P, H/P, W/P)
        x = x.flatten(2).transpose(1, 2)  # (B, N, C)
        return x
```

### 2.2 随机掩码

```python
def random_masking(x, mask_ratio=0.75):
    """
    随机掩码 patches（用于 MAE）
    x: (batch_size, num_patches, embed_dim)
    """
    B, N, D = x.shape
    len_keep = int(N * (1 - mask_ratio))

    # 随机排序
    noise = torch.rand(B, N, device=x.device)
    ids_shuffle = torch.argsort(noise, dim=1)
    ids_restore = torch.argsort(ids_shuffle, dim=1)

    # 保留的 patches
    ids_keep = ids_shuffle[:, :len_keep]
    x_masked = torch.gather(x, dim=1, index=ids_keep.unsqueeze(-1).repeat(1, 1, D))

    # 生成掩码：0 是保留，1 是掩码
    mask = torch.ones([B, N], device=x.device)
    mask[:, :len_keep] = 0
    mask = torch.gather(mask, dim=1, index=ids_restore)

    return x_masked, mask, ids_restore
```

## 3. 迁移学习接口

### 3.1 加载预训练权重

```python
# 方式 1：完全加载
pretrained_dict = torch.load('pretrained_model.pth')
model_dict = model.state_dict()
pretrained_dict = {k: v for k, v in pretrained_dict.items() if k in model_dict}
model_dict.update(pretrained_dict)
model.load_state_dict(model_dict)

# 方式 2：仅加载 backbone
model.backbone.load_state_dict(torch.load('pretrained_backbone.pth'))
```

### 3.2 冻结部分参数

```python
# 冻结 backbone，仅训练 head
for param in model.backbone.parameters():
    param.requires_grad = False

# 检查可训练参数
total_params = sum(p.numel() for p in model.parameters())
trainable_params = sum(p.numel() for p in model.parameters() if p.requires_grad)
print(f"总参数量: {total_params:,}")
print(f"可训练参数量: {trainable_params:,} ({trainable_params/total_params:.1%})")
```

### 3.3 分层学习率

```python
# 为不同层设置不同学习率
optimizer = optim.Adam([
    {'params': model.backbone.parameters(), 'lr': 1e-5},   # 底层 lr 小
    {'params': model.head.parameters(), 'lr': 1e-3}        # head lr 大
], weight_decay=1e-5)
```

## 4. 特征可视化接口

### 4.1 PCA / t-SNE

```python
from sklearn.decomposition import PCA
from sklearn.manifold import TSNE
from sklearn.preprocessing import StandardScaler

# 标准化
scaler = StandardScaler()
features_scaled = scaler.fit_transform(features)

# PCA 降维
pca = PCA(n_components=2, random_state=42)
features_pca = pca.fit_transform(features_scaled)

# t-SNE 降维
tsne = TSNE(n_components=2, perplexity=30, random_state=42)
features_tsne = tsne.fit_transform(features_scaled)
```

### 4.2 特征相似度矩阵

```python
from sklearn.metrics.pairwise import cosine_similarity

similarity_matrix = cosine_similarity(features)
plt.imshow(similarity_matrix, cmap='viridis')
plt.colorbar()
```

## 5. 模型评估接口

### 5.1 线性评估协议

```python
# 提取预训练特征
def extract_features(model, dataloader, device='cpu'):
    model.eval()
    all_features = []
    all_labels = []

    with torch.no_grad():
        for batch in dataloader:
            images = batch['image'].to(device)
            features = model.backbone(images)
            all_features.append(features.cpu().numpy())
            all_labels.append(batch['label'].numpy())

    return np.vstack(all_features), np.concatenate(all_labels)

# 使用逻辑回归评估
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import roc_auc_score

clf = LogisticRegression(max_iter=1000)
clf.fit(X_train, y_train)
y_pred = clf.predict_proba(X_val)[:, 1]
auc = roc_auc_score(y_val, y_pred)
```

## 6. 智能体辅助代码生成

使用 Claude Code + DeepSeek 生成自监督学习代码：

```bash
claude

# 提示示例：
# "帮我实现一个用于3D医学影像的SimCLR自监督预训练框架，包括数据增强、编码器、损失函数和训练循环"
```
