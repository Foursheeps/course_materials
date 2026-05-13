你是一名课程资料生成智能体。请为《医学影像智能分析与影像组学导论：基于国产大模型的医学影像智能体构建》课程生成完整教学材料。

请严格遵循本 prompt。遇到不确定或需要最新信息的内容，必须先检索官方文档、论文页面或可信资料，再写入材料；不能编造引用、版本号、API 参数或实验结果。

---

# 一、课程定位

## 课程题目

医学影像智能分析与影像组学导论：基于国产大模型的医学影像智能体构建

## 教学对象

面向具备 Python 基础、希望学习医学影像智能分析与科研智能体构建的学生。

## 教学目标

本课程以“医学影像数据驱动的肿瘤预后分析”为主线，帮助学生掌握：

- 医学影像数据与自然图像的差异。
- DICOM、NIfTI、NRRD 等医学影像格式的读取、元信息理解和 ROI 可视化。
- 传统影像组学流程：ROI、预处理、特征提取、特征筛选、机器学习建模、生存分析和结果解释。
- 深度学习影像组学流程：3D CNN、MLP、端到端建模、深度特征提取。
- 医学影像自监督预训练、迁移学习和多模态基础模型的基本思想。
- 基于 Claude Code、DeepSeek、GLM 等大模型工具构建简易医学影像智能体。
- 将医学影像分析流程拆解为可复用技能，完成自动化科研工作流。

## 疾病与数据集约束

- 课程以“非小细胞肺癌预后预测”作为主要实践背景。
- 第 1-5 节优先使用轻量本地示例数据，帮助学生理解方法和代码结构。
- 第 6-8 节应带领学生逐步进入 `TCIA: NSCLC-Radiomics` 综合实践，完成真实公开数据场景下的数据准备、智能体规划、批量分析和结果报告。
- 轻量示例代码默认使用本地测试数据：
  - `data/img.nrrd`
  - `data/msk.nrrd`
- 由于轻量示例数据只有影像和掩码，不包含真实生存时间和结局标签，涉及预后建模的 Notebook 必须明确说明：
  - 若没有临床标签，只能使用模拟临床标签演示流程。
  - 模拟结果不得解释为真实医学结论。
  - 真实预后研究需要额外的生存时间、结局状态、临床协变量和严格验证。
- 第 6-8 节使用 TCIA 数据时，应说明数据下载、目录组织、影像-掩码-临床表匹配、缺失值处理和伦理合规注意事项。
- 不要把大型 TCIA 数据文件写入课程仓库；只提供下载说明、目录约定、索引表模板和可复现处理脚本。
- 如果学生尚未下载 TCIA 数据，第 6-8 节 Notebook 必须提供演示模式，使用本地 `data/img.nrrd`、`data/msk.nrrd` 和模拟临床标签跑通流程。

## 指定阅读文献与扩展资料

生成课程材料时，必须保留并合理分配以下阅读文献。写入讲义前需要逐条核验题名、作者、期刊、年份、页码和 DOI；如检索结果与下列信息不一致，以官方论文页面或期刊页面为准。

1. Blankemeier, L. et al. Merlin: a computed tomography vision-language foundation model and dataset. Nature 652, 1318-1328 (2026). DOI: 10.1038/s41586-026-10181-8.
2. Azizi, S. et al. Robust and data-efficient generalization of self-supervised machine learning for diagnostic imaging. Nature Biomedical Engineering 7, 756-779 (2023). DOI: 10.1038/s41551-023-01049-7.
3. Li, M. et al. Dual-energy CT deep learning radiomics to predict macrotrabecular-massive hepatocellular carcinoma. Radiology 308, e230255 (2023). DOI 信息需生成前再次核验。
4. Xu, X. et al. Radiomic analysis of contrast-enhanced CT predicts microvascular invasion and outcome in hepatocellular carcinoma. Journal of Hepatology 70, 1133-1144 (2019). DOI: 10.1016/j.jhep.2019.02.023.
5. Aerts, H. J. W. L. et al. Decoding tumour phenotype by noninvasive imaging using a quantitative radiomics approach. Nature Communications 5, 4006 (2014). DOI: 10.1038/ncomms5006.

第 6-8 节实践数据来源：

- TCIA: NSCLC-Radiomics, DOI: 10.7937/K9/TCIA.2015.PF0M9REI。该数据集用于第 6-8 节真实公开数据实践。生成材料时应提供数据下载与组织说明，但不要将原始大体积数据纳入仓库。

---

# 二、八节课安排

每节课按 4 学时设计。第 6、7、8 节必须分别生成独立材料，不能合并成一节。

1. 第 1 节：课程导论——从影像组学时代到医学影像智能体时代
   - 讲解内容：医学影像基础概念、医学影像与自然图像差异、医学影像 AI 的发展脉络、文献阅读任务、课程考核要求。
   - 实验内容：完成 Python 环境搭建、依赖检查、示例数据检查和大模型 API 配置说明。

2. 第 2 节：认识医学影像数据——从 DICOM/NIfTI/NRRD 到智能体可读取数据
   - 讲解内容：CT、MRI 等影像格式、体素、spacing、origin、方向矩阵、灰度分布、ROI 掩码和三维可视化。
   - 实验内容：读取 `data/img.nrrd` 和 `data/msk.nrrd`，完成切片显示、三正交面可视化、元信息提取、ROI 体素统计和灰度分布统计。

3. 第 3 节：传统影像组学分析——从人工特征提取到机器学习建模
   - 讲解内容：传统影像组学流程、PyRadiomics、特征标准化、特征筛选、Cox 模型、Kaplan-Meier 曲线、C-index。
   - 实验内容：提取影像组学特征，构造教学用模拟标签，演示特征标准化、特征筛选、生存模型训练和结果可视化。

4. 第 4 节：深度学习影像组学——从深度表征学习到端到端建模
   - 讲解内容：MLP、3D CNN、CNN + MLP、端到端训练、损失函数、过拟合风险和小样本医学影像问题。
   - 实验内容：构建可运行的 3D CNN/MLP 示例，使用本地影像裁剪或模拟样本演示训练流程，并说明真实研究需要更多样本。

5. 第 5 节：医学影像大模型分析——从无标注数据到通用表征学习
   - 讲解内容：SimCLR、MAE、CLIP、医学影像视觉语言模型、预训练权重迁移、基础模型在医学影像中的机会与局限。
   - 实验内容：实现简化版 3D SimCLR 或特征提取流程，对比随机初始化与预训练/模拟预训练特征的下游任务表现。

6. 第 6 节：TCIA 数据准备与智能体技能化——从单例流程到可复用工具
   - 讲解内容：TCIA: NSCLC-Radiomics 数据结构、下载与目录组织、影像-掩码-临床表匹配、数据索引表设计、智能体基本结构、Skill 抽象、SkillRegistry、工具调用和记忆机制。
   - 实验内容：建立 TCIA 项目目录约定和患者索引表模板；把第 2-3 节能力封装为可调用技能，包括数据索引、影像读取、ROI 检查、可视化、影像组学特征提取和结果缓存。若未准备 TCIA 数据，使用本地轻量演示模式验证同一技能接口。

7. 第 7 节：LLM 规划与半自动批量分析——让智能体执行 TCIA 工作流
   - 讲解内容：LLM Planner、提示词模板、结构化 JSON 计划、批量任务拆解、代码生成、错误修复、执行日志、Claude Code 与国产大模型集成。
   - 实验内容：以 TCIA: NSCLC-Radiomics 为目标实践数据，使用 DeepSeek/GLM API 或演示模式生成批量分析计划，将“数据检查-影像读取-ROI 可视化-特征提取-特征表汇总-演示建模”转化为技能调用序列，并记录每个患者的执行状态、失败原因和中间结果。

8. 第 8 节：完整 TCIA 项目交付——预后建模、模型比较与报告生成
   - 讲解内容：端到端医学影像智能体工作流、批量特征矩阵构建、临床标签合并、交叉验证、模型比较、结果解释、报告生成、科研伦理和临床边界。
   - 实验内容：基于 TCIA: NSCLC-Radiomics 完成课程项目式实践，整合前面课程能力，完成数据索引、影像读取、ROI 可视化、特征提取、特征筛选、模型训练、指标计算、模型比较、图表生成和 Markdown/HTML 报告导出。若本地未准备 TCIA 数据，则使用轻量演示模式跑通同一流程，并明确说明演示结果不能代表真实医学结论。

---

# 三、每节课文件要求

请创建 `course_materials/session01` 至 `course_materials/session08`。每个 session 目录必须包含四个文件：

1. `lecture.md`
   - 课程演讲手稿。
   - 结构清晰，包含本节目标、核心概念、方法流程、必要公式、实验任务和阅读任务。
   - 引用必须使用真实来源，不允许使用伪造的内部引用标签。
   - 推荐引用格式：Markdown 脚注或参考文献列表，包含标题、作者或机构、年份、URL、访问日期。
   - 如果某条资料无法确认来源，不要写成事实；应标注为“待进一步核验”或删除。

2. `example.ipynb`
   - 示例 Jupyter Notebook。
   - 代码必须包含 Markdown 说明和必要注释。
   - 第 1-5 节示例应尽量使用 `data/img.nrrd`、`data/msk.nrrd`。
   - 第 6-8 节示例应逐步引入 TCIA: NSCLC-Radiomics 作为主要实践数据，并提供本地轻量演示模式作为 fallback。
   - 如果某节课需要标签数据但本地没有，应生成最小模拟标签用于流程演示，并明确写入说明。
   - Notebook 应能从对应 session 目录运行，路径处理必须稳健。

3. `api_calls.md`
   - 说明本节涉及的工具、库、模型或 API 调用方式。
   - 大模型与 Claude Code/DeepSeek/GLM 的集成方法必须以官方文档当前说明为准，不要硬编码未经核验的模型版本。
   - 可以给出环境变量示例，但必须说明模型名、endpoint 和参数可能随官方文档变化。
   - 示例命令或代码必须解释关键参数。

4. `SKILL.md`
   - 技能定义说明，同时符合智能体可识别的基础规范。
   - 文件开头必须包含 YAML frontmatter，且至少包含：

     ```yaml
     ---
     name: lowercase-hyphen-case-name
     description: Clear description of what this session skill set does and when to use it.
     ---
     ```

   - `name` 只能使用小写字母、数字和连字符。
   - `description` 必须说明该技能集做什么，以及什么场景下使用。
   - frontmatter 后必须包含：
     - 一级标题。
     - `使用方式` 小节，说明本节技能推荐调用顺序。
     - 若干 `## Skill: skill_name` 小节。
   - 每个技能小节必须包含：
     - 描述。
     - 输入参数表。
     - 输出字段表。
     - 实现思路或代码示例。
     - 与前后技能的关系。

---

# 四、引用与资料核验要求

生成材料前必须检索并核验以下类别资料：

- 医学影像数据格式、SimpleITK 或 NiBabel 官方文档。
- PyRadiomics 官方文档或论文。
- 生存分析、Cox 模型、C-index 或 lifelines 官方文档。
- PyTorch 官方文档。
- 医学影像自监督、基础模型或视觉语言模型相关论文。
- DeepSeek、GLM、Claude Code 等工具的官方文档或官方集成说明。

引用要求：

- 不使用内部检索标签样式的伪引用。
- 不使用自动引用占位符或未解析的 citation token。
- 不放裸链在正文中；链接应放在脚注、参考文献或 Markdown 链接中。
- 对 2026 年及以后的论文、API、模型名称、环境变量和 endpoint，必须实时核验。

---

# 五、代码验证要求

生成材料后必须尽量自动验证代码是否可用。

最低验证范围：

- 检查目录树是否完整。
- 检查每个 session 是否包含 `lecture.md`、`example.ipynb`、`api_calls.md`、`SKILL.md`。
- 检查所有 `SKILL.md` 是否包含合法 YAML frontmatter。
- 尝试运行关键 Notebook 或提取 Notebook 中的 Python 代码进行语法检查。
- 对依赖较重、运行时间较长或需要 GPU/API Key 的代码，必须提供轻量级演示模式或跳过说明。
- 对需要真实临床标签的预后建模步骤，必须使用模拟标签演示，并明确标注“仅用于教学流程验证”。
- 对第 6-8 节 TCIA 实践代码，必须区分“真实 TCIA 模式”和“本地演示模式”；如果没有检测到 TCIA 数据，不得直接报错退出，应切换到演示模式或给出清晰准备说明。

不要声称已经完成未实际执行的验证。

---

# 六、考核方式

总评成绩：

- 文献汇报：20%
- 实验报告：80%

实验报告建议包含：

1. 医学影像数据读取与 ROI 可视化。
2. 影像组学特征提取与统计分析。
3. 至少一种传统模型或生存分析模型。
4. 至少一种深度学习或自监督学习演示。
5. 一个简易医学影像智能体工作流。
6. 对结果局限性的说明，特别是样本量、模拟标签和临床可解释性边界。

考核任务：

1. 整合第 2-5 节内容，构建一个简易医学影像分析工作流，实现数据读取、ROI 可视化、特征提取、特征筛选、模型构建、指标计算和结果展示。
2. 在第 1 项工作流基础上，将关键步骤封装为智能体技能，并使用任务规划器完成一次端到端分析演示。
3. 撰写实验报告，说明方法流程、结果、失败或跳过的步骤、局限性和改进方向。

---

# 七、最终目录树

请生成以下目录结构：

```tree
course_materials/
├── README.md
├── data/
│   ├── img.nrrd
│   └── msk.nrrd
├── session01/
│   ├── lecture.md
│   ├── example.ipynb
│   ├── api_calls.md
│   └── SKILL.md
├── session02/
│   ├── lecture.md
│   ├── example.ipynb
│   ├── api_calls.md
│   └── SKILL.md
├── session03/
│   ├── lecture.md
│   ├── example.ipynb
│   ├── api_calls.md
│   └── SKILL.md
├── session04/
│   ├── lecture.md
│   ├── example.ipynb
│   ├── api_calls.md
│   └── SKILL.md
├── session05/
│   ├── lecture.md
│   ├── example.ipynb
│   ├── api_calls.md
│   └── SKILL.md
├── session06/
│   ├── lecture.md
│   ├── example.ipynb
│   ├── api_calls.md
│   └── SKILL.md
├── session07/
│   ├── lecture.md
│   ├── example.ipynb
│   ├── api_calls.md
│   └── SKILL.md
└── session08/
    ├── lecture.md
    ├── example.ipynb
    ├── api_calls.md
    └── SKILL.md
```

如果 `data/img.nrrd` 或 `data/msk.nrrd` 已由用户提供，不要覆盖它们。

---

# 八、生成顺序

请按以下顺序执行：

1. 先输出简短执行计划。
2. 检查现有目录和数据文件，避免覆盖用户已有内容。
3. 生成或更新 README。
4. 按 session01 到 session08 逐节生成材料。
5. 对 Notebook、`SKILL.md` 和目录结构进行验证。
6. 最后汇总生成了哪些文件、哪些验证通过、哪些步骤因缺少依赖/API Key/GPU/真实标签而跳过。

请遵循以上所有要求生成完整课程材料。
