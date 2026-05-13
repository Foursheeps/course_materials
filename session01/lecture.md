# 第 1 节课演讲手稿：从影像组学时代到医学影像智能体时代

## 1. 医学影像基础与自然图像区别

医学影像包括 CT、MRI、PET、超声和病理切片等，它们通过医学成像设备获取，具有空间结构和灰度值与组织属性之间的对应关系。与自然图像相比，医学影像具有以下特点：

1. **成像机制不同**：医学影像灰度值反映组织密度、信号强度或放射性计数，受设备参数和重建算法影响；自然图像像素值主要反映可见光亮度和颜色。
2. **数据维度不同**：医学影像常是 3D 或 4D 体数据，包含 voxel spacing、slice thickness、origin、direction 等空间元信息；自然图像通常是 2D RGB 图。
3. **标注方式不同**：医学影像标注常涉及 ROI/VOI、病灶勾画、分期和结局数据，和诊疗流程密切相关。
4. **评价标准不同**：医学影像 AI 不只追求分类准确率，还要关注可解释性、可复现性、临床风险和伦理边界。

## 2. 医学影像分析的发展脉络

医学影像智能分析经历了从手工特征工程到智能体工作流的演进：

1. **传统影像组学**：人工或半自动勾画 ROI，提取一阶统计、形状、纹理和小波特征，再使用机器学习或生存模型完成分类、分层和预后分析。Aerts 等人的研究展示了定量影像特征解析肿瘤表型的代表性范式。
2. **监督式深度学习**：使用 CNN、U-Net、3D CNN 等模型自动学习影像表征，实现分割、分类和端到端预测。
3. **自监督预训练**：利用无标注医学影像进行对比学习或掩码重建，获得可迁移的通用表征。Azizi 等人的研究展示了自监督学习在诊断成像中的数据效率和泛化潜力。
4. **多模态基础模型**：将医学影像、放射科报告、诊断编码和临床文本联合建模。Merlin 等 CT 视觉语言基础模型体现了这一方向。
5. **医学影像智能体**：基于大语言模型的智能体可以理解科研目标、拆解任务、调用工具、记录日志，并组织可复现的分析工作流。

## 3. 课程目标与教学安排

本课程以“医学影像数据驱动的肿瘤预后分析”为主线，前五节课建立单例分析能力，第 6-8 节进入 TCIA: NSCLC-Radiomics 公开数据项目实践。

| 节次 | 主题 | 核心内容 |
|------|------|----------|
| 1 | 课程导论 | 发展脉络、环境搭建、阅读任务 |
| 2 | 医学影像数据 | NRRD/NIfTI/DICOM 基础、ROI 可视化 |
| 3 | 传统影像组学 | 特征提取、标准化、Cox 建模 |
| 4 | 深度学习影像组学 | 3D CNN、MLP、深度特征 |
| 5 | 医学影像大模型 | 自监督预训练、迁移学习 |
| 6 | TCIA 数据准备与智能体技能化 | 患者索引、ROI 检查、技能注册 |
| 7 | LLM 规划与半自动批量分析 | JSON 计划、批量执行、日志 |
| 8 | 完整 TCIA 项目交付 | 预后建模、模型比较、报告 |

## 4. 考核要求与文献阅读任务

### 考核办法

- **文献汇报 20%**：阅读指定文献并做课堂汇报。
- **实验报告 80%**：完成八节课实验任务并提交报告。

### 阅读任务

1. Blankemeier, L. et al. Merlin: a computed tomography vision-language foundation model and dataset. *Nature* 652, 1318-1328 (2026). https://doi.org/10.1038/s41586-026-10181-8  
   阅读重点：CT 视觉语言基础模型、多模态预训练、影像-文本联合建模。

2. Azizi, S. et al. Robust and data-efficient generalization of self-supervised machine learning for diagnostic imaging. *Nature Biomedical Engineering* 7, 756-779 (2023). https://doi.org/10.1038/s41551-023-01049-7  
   阅读重点：自监督预训练、数据效率、下游任务迁移。

3. Li, M. et al. Dual-energy CT deep learning radiomics to predict macrotrabecular-massive hepatocellular carcinoma. *Radiology* 308, e230255 (2023). DOI 信息以生成材料前核验结果为准。  
   阅读重点：深度学习影像组学、端到端建模。

4. Xu, X. et al. Radiomic analysis of contrast-enhanced CT predicts microvascular invasion and outcome in hepatocellular carcinoma. *Journal of Hepatology* 70, 1133-1144 (2019). https://doi.org/10.1016/j.jhep.2019.02.023  
   阅读重点：传统影像组学流程、预后模型构建与验证。

5. Aerts, H. J. W. L. et al. Decoding tumour phenotype by noninvasive imaging using a quantitative radiomics approach. *Nature Communications* 5, 4006 (2014). https://doi.org/10.1038/ncomms5006  
   阅读重点：影像组学特征体系、NSCLC-Radiomics 背景。

## 5. 实验内容：环境搭建

### 环境要求

- Python 3.8+
- `pydicom`：DICOM 文件读取
- `SimpleITK`：NIfTI/NRRD 图像处理
- `pyradiomics`：影像组学特征提取
- `torch`：深度学习建模
- `lifelines`：生存分析
- `scikit-learn`：机器学习与评估
- `matplotlib`、`seaborn`：数据可视化

### 安装命令

```bash
pip install pydicom SimpleITK pyradiomics torch torchvision lifelines scikit-learn matplotlib seaborn pandas numpy
```

### 本节实验任务

1. 检查 Python 版本和依赖包。
2. 检查 `data/img.nrrd` 和 `data/msk.nrrd` 是否存在。
3. 配置 DeepSeek/GLM 等大模型 API 环境变量。
4. 理解第 6-8 节 TCIA 项目需要额外下载真实公开数据，不把大型原始数据提交到仓库。

## 6. 结语

本节课建立课程全局视图。下一节课将进入医学影像数据读取、元信息理解和 ROI 可视化，为后续影像组学特征提取和 TCIA 项目实践打基础。
