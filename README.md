# 《医学影像智能分析与影像组学导论：基于国产大模型的医学影像智能体构建》课程材料

## 课程简介

本课程面向肿瘤患者预后预测任务，系统讲授医学影像智能分析与影像组学方法，涵盖：
- 医学影像数据读取、可视化、预处理
- 传统影像组学特征提取与机器学习建模
- 深度学习影像组学与端到端建模
- 自监督预训练与大模型迁移学习
- 基于国产大模型（DeepSeek/GLM）的医学影像智能体构建

## 目录结构

```
course_materials/
├── session01/          # 第1节课：课程导论
│   ├── lecture.md      # 课程演讲手稿
│   ├── example.ipynb   # 示例代码：环境配置与验证
│   ├── api_calls.md    # 接口说明：环境配置与国产大模型集成
│   └── skill.md        # 技能定义：环境配置相关技能
│
├── session02/          # 第2节课：认识医学影像数据
│   ├── lecture.md      # 课程演讲手稿
│   ├── example.ipynb   # 示例代码：NRRD数据读取与可视化
│   ├── api_calls.md    # 接口说明：SimpleITK与Matplotlib
│   └── skill.md        # 技能定义：数据读取与可视化技能
│
├── session03/          # 第3节课：传统影像组学分析
│   ├── lecture.md      # 课程演讲手稿
│   ├── example.ipynb   # 示例代码：特征提取与Cox建模
│   ├── api_calls.md    # 接口说明：PyRadiomics与lifelines
│   └── skill.md        # 技能定义：特征提取与建模技能
│
├── session04/          # 第4节课：深度学习影像组学
│   ├── lecture.md      # 课程演讲手稿
│   ├── example.ipynb   # 示例代码：3D CNN与端到端建模
│   ├── api_calls.md    # 接口说明：PyTorch深度学习框架
│   └── skill.md        # 技能定义：深度学习建模技能
│
├── session05/          # 第5节课：医学影像大模型
│   ├── lecture.md      # 课程演讲手稿
│   ├── example.ipynb   # 示例代码：SimCLR自监督预训练与迁移
│   ├── api_calls.md    # 接口说明：自监督学习与迁移学习
│   └── skill.md        # 技能定义：大模型相关技能
│
├── session06/          # 第6节课：医学影像智能体（上）
│   ├── lecture.md      # 课程演讲手稿
│   ├── example.ipynb   # 示例代码：智能体框架与技能注册
│   ├── api_calls.md    # 接口说明：技能调用与智能体执行
│   └── skill.md        # 技能定义：智能体核心技能
│
├── session07/          # 第7节课：医学影像智能体（中）
│   ├── lecture.md      # 课程演讲手稿
│   ├── example.ipynb   # 示例代码：DeepSeek LLM集成与规划
│   ├── api_calls.md    # 接口说明：LLM API与任务规划
│   └── skill.md        # 技能定义：LLM相关技能
│
└── session08/          # 第8节课：医学影像智能体（下）
    ├── lecture.md      # 课程演讲手稿：总结与展望
    ├── example.ipynb   # 示例代码：完整智能体与预后分析演示
    ├── api_calls.md    # 接口说明：完整工作流调用
    └── skill.md        # 技能定义：批量处理与评估技能
```

## 每节课文件说明

每个 sessionXX 目录包含以下4个文件：

### 1. lecture.md - 课程演讲手稿

包含：
- 课程要点和核心概念讲解
- 方法原理和公式推导
- 文献引用（使用特定格式标注）
- 关联阅读任务指引
- 实验内容说明

### 2. example.ipynb - 示例代码 Jupyter Notebook

包含：
- 本节课核心操作的可运行代码
- 详细的注释和说明
- 可视化结果展示
- 实验步骤引导

### 3. api_calls.md - 调用接口说明

包含：
- 涉及的模型、工具、库的调用方式
- 接口参数说明
- 代码示例
- 国产大模型（DeepSeek/GLM）配置方法
- Claude Code 集成说明

### 4. skill.md - 技能定义说明

包含：
- 技能名称和功能描述
- 输入输出参数说明
- 实现思路和代码示例
- 数据格式要求
- 与其他技能的配合方式

## 环境配置

### Python 版本要求
- Python 3.8+

### 核心依赖包

```bash
pip install pydicom SimpleITK pyradiomics torch torchvision \
             lifelines scikit-learn matplotlib seaborn pandas numpy \
             requests jupyter
```

### 国产大模型配置

使用 DeepSeek API 示例：

```bash
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=your_api_key_here
export ANTHROPIC_MODEL=deepseek-v4-pro[1m]
```

## 测试数据

课程提供示例测试数据：
- `data/img.nrrd` - 示例 CT 影像
- `data/msk.nrrd` - 对应 ROI 掩码

## 使用方式

### 方式 1: 逐节学习

按课程顺序学习：
1. 阅读 lecture.md 理解理论知识
2. 运行 example.ipynb 完成实验
3. 参考 api_calls.md 进行接口调用
4. 查看 skill.md 设计和扩展技能

### 方式 2: 直接运行完整智能体

从 session08 开始，直接运行完整的医学影像智能体：

```bash
cd course_materials/session08
jupyter notebook example.ipynb
```

### 方式 3: 使用 Claude Code

使用 Claude Code + DeepSeek 大模型辅助开发：

```bash
# 配置环境变量后启动
claude

# 在 Claude Code 中输入
"使用 session08 的智能体对 data 目录的影像进行预后分析"
```

## 课程产出

通过本课程学习，您将获得：

1. ✅ 完整的医学影像分析知识体系
2. ✅ 可复用的影像组学特征提取工具
3. ✅ 3D CNN 深度学习建模代码框架
4. ✅ 基于国产大模型的医学影像智能体
5. ✅ 端到端的肿瘤预后分析工作流

## 扩展方向

1. **多模态融合** - 整合影像、病理、基因组数据
2. **联邦学习** - 多中心协作，保护数据隐私
3. **实时分析** - 集成到临床工作流
4. **人机协同** - 智能体辅助医生决策

## 参考文献

1. Blankemeier, L. et al. Merlin: a computed tomography vision-language foundation model and dataset. Nature 652, 1318-1328 (2026)
2. Azizi, S. et al. Robust and data-efficient generalization of self-supervised machine learning for diagnostic imaging. Nat. Biomed. Eng. 7, 756-779 (2023)
3. Li, M. et al. Dual-energy CT deep learning radiomics to predict macrotrabecular-massive hepatocellular carcinoma. Radiology 308, e230255 (2023)
4. Xu, X. et al. Radiomic analysis of contrast-enhanced CT predicts microvascular invasion and outcome in hepatocellular carcinoma. J. Hepatol. 70, 1133-1144 (2019)

---

祝学习愉快！🚀
