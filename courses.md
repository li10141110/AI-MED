# AI 医疗方向 - 在线课程与学习资料汇总

> 针对有 CV/NLP 背景、医学图像与生理学有基础了解的学习者精选

---

## 一、Coursera 平台

### 1. AI for Medicine Specialization (DeepLearning.AI)
- **网址**: https://www.coursera.org/specializations/ai-for-medicine
- **课程结构**: 3 门子课程，覆盖诊断、预后、治疗全链路
  - Course 1: AI for Medical Diagnosis（医学影像诊断）
  - Course 2: AI for Medical Prognosis（临床预后预测）
  - Course 3: AI for Treatment（治疗方案优化）
- **讲师**: Andrew Ng, Pranav Rajpurkar 等
- **评价**: ★★★★★ 最系统的 AI 医疗入门课程，从影像学诊断到临床决策全流程覆盖。代码练习使用真实医疗数据（X-ray、病理切片），非常适合有 CV 基础的人快速上手。缺点是对临床医学知识讲解较浅。

### 2. Clinical Specialization for Data Science (Johns Hopkins)
- **网址**: https://www.coursera.org/specializations/clinical-data-science
- **内容**: 临床数据科学方法论，包括临床流程理解、EHR 数据分析、临床决策支持
- **评价**: ★★★★ 偏临床信息学方向，适合想了解医疗数据特殊性（如 EHR、ICD 编码）的人。与 AI 技术直接关联较弱，但对理解医疗场景至关重要。

### 3. Healthcare Specialization (UPenn)
- **网址**: https://www.coursera.org/specializations/healthcare
- **内容**: 医疗系统概论、医疗数据分析、医疗政策与质量改善
- **评价**: ★★★★ 宾大医学院出品，偏管理和系统视角。如果你想知道 AI 在真实医疗系统中如何落地，这门课提供了很好的行业全景。

### 4. Introduction to Medical AI (Stanford Online via Coursera)
- **网址**: https://online.stanford.edu/courses/ai-medicine
- **内容**: 斯坦福 AI 医疗入门，涵盖影像分析、基因组学、临床 NLP
- **评价**: ★★★★★ 斯坦福 AI 实验室背景，内容紧跟前沿。特别适合 NLP 背景的人——临床 NLP 部分讲得很深入，包括 FHIR、医学术语标准化等。

---

## 二、edX 平台

### 5. AI in Healthcare (Georgia Tech)
- **网址**: https://www.edx.org/learn/artificial-intelligence/georgia-institute-of-technology-ai-in-healthcare
- **内容**: AI 在医疗中的应用全景：影像、基因组、临床决策、手术机器人
- **评价**: ★★★★ Georgia Tech 的 AI 强项课程，覆盖面广。适合想快速建立 AI 医疗全景认知的人，技术深度中等。

### 6. Data Science for Genomics (HarvardX)
- **网址**: https://www.edx.org/learn/data-science/harvard-university-data-science-for-genomics
- **内容**: 基因组学数据分析，包括变异检测、GWAS、单细胞分析
- **评价**: ★★★★ 如果你关注基因组+AI 交叉方向，这是很好的起点。需要一定统计学基础。

---

## 三、Udacity / Fast.ai / 其他

### 7. Fast.ai - Practical Deep Learning for Coders
- **网址**: https://course.fast.ai/
- **相关章节**: 医学影像分析部分、迁移学习实战
- **评价**: ★★★★★ 虽然不是专门的医疗课程，但其 top-down 的教学方法特别适合有 CV 背景的人快速应用到医学影像。社区有大量医学影像实战项目（Kaggle 比赛、开源项目）。

### 8. Fast.ai - Part 2: Deep Learning from the Foundations
- **网址**: https://github.com/fastai/course22
- **评价**: ★★★★ 深入理解模型底层，有助于你理解为什么某些架构在医疗任务上表现更好（如 U-Net 变体、Vision Transformer）。

---

## 四、斯坦福 / MIT 公开课

### 9. Stanford CS231n / CS224n 医疗应用实例
- **网址**: 
  - CS231n: https://cs231n.stanford.edu/ （CV 基础，含医学影像案例）
  - CS224n: https://web.stanford.edu/class/cs224n/ （NLP 基础，含临床 NLP 案例）
- **评价**: ★★★★★ 这两门课是 CV 和 NLP 的圣经级课程。虽然不专门讲医疗，但课程项目和案例中有大量医疗应用（如放射学报告生成、临床问答系统）。你的 CV/NLP 背景会让你学得很顺畅。

### 10. MIT 6.S897 - Deep Learning for Healthcare
- **网址**: https://mlforhealth.github.io/pub/6.S897/
- **内容**: 医疗深度学习专题，覆盖电子病历、医学影像、药物发现、临床决策
- **讲师**: David Sontag (MIT)
- **评价**: ★★★★★ 医疗 AI 领域最权威的研究生课程之一。David Sontag 是医疗 AI 顶刊常客，课程内容非常贴近实际临床需求。强烈推荐给有 ML 基础想进入医疗的人。

### 11. Stanford CS 371 - Biomedical Foundation Models
- **网址**: https://curtislanglotz.github.io/cs371/
- **内容**: 生物医学基础模型（Foundation Models），涵盖医学影像、临床文本、基因组学的大模型
- **讲师**: Curtis Langlotz (Stanford Radiology & CS)
- **评价**: ★★★★★ 2024 年新开课程，紧跟大模型在医疗领域的最新进展。涵盖 Med-PaLM、BioViL、基因组基础模型等前沿内容。对想了解多模态医疗大模型的人非常有价值。

---

## 五、专项技能课程

### 12. Medical Image Analysis (Coursera - various)
- **推荐课程**:
  - "Fundamentals of Medical Imaging" (University of Luxembourg): https://www.coursera.org/learn/fundamentals-medical-imaging
  - "AI for Radiology" (various providers)
- **评价**: ★★★★ 如果你要深入医学影像 AI，需要了解成像原理（CT、MRI、X-ray 的物理基础）。对 CV 背景的人来说，理解成像原理有助于设计更好的算法。

### 13. Clinical NLP Resources
- **推荐资源**:
  - MIMIC-III/IV 数据库教程: https://mimic.mit.edu/
  - n2c2 (National NLP Clinical Challenges): https://n2c2.dbmi.hms.harvard.edu/
  - ClinicalBERT / BioBERT 论文及代码
- **评价**: ★★★★★ 对 NLP 背景的人来说，Clinical NLP 是最直接的应用方向。MIMIC 数据集是入门必备，n2c2 竞赛提供了很好的练习项目。

---

## 六、实践平台与数据集

### 14. Kaggle 医疗竞赛与数据集
- **网址**: https://www.kaggle.com/
- **推荐竞赛**:
  - RSNA 系列（肺炎检测、脑出血检测等）
  - SIIM（医学影像分割）
  - MIMIC 相关竞赛
- **评价**: 最好的实战平台，有真实医疗数据和社区讨论。

### 15. Grand Challenge (grand-challenge.org)
- **网址**: https://grand-challenge.org/
- **内容**: 医学影像 AI 竞赛平台，包含大量持续更新的挑战赛
- **评价**: ★★★★★ 比 Kaggle 更专业的医学影像 AI 平台，连接学术界和工业界。

### 16. PhysioNet
- **网址**: https://physionet.org/
- **内容**: 生理信号数据集（ECG、EEG、睡眠数据等）
- **评价**: ★★★★ 如果你对生理学信号处理感兴趣，这是最大的公开数据源。

---

## 七、推荐书籍

### 17. Deep Learning for Medical Image Analysis
- **作者**: S. Kevin Zhou 等
- **出版社**: Elsevier / Academic Press
- **评价**: ★★★★★ 医学影像 AI 领域的经典教材，从基础到前沿全面覆盖。

### 18. AI in Healthcare (Elsevier)
- **作者**: Jing Xu 等
- **评价**: ★★★★ 偏综述性质，适合快速了解各子领域。

---

## 八、学习路径建议（针对你的背景）

### Phase 1: 基础补充（2-4 周）
1. **临床知识补充**: 完成 Coursera "Healthcare Specialization" (UPenn)
2. **医学影像基础**: 完成 "Fundamentals of Medical Imaging" (Coursera)
3. **生理信号入门**: 浏览 PhysioNet 教程

### Phase 2: 核心技术（4-8 周）
1. **AI for Medicine Specialization** (DeepLearning.AI) - 核心课程
2. **MIT 6.S897** - 深入理论
3. **Stanford CS 371** - 基础模型前沿

### Phase 3: 实战提升（持续）
1. 在 Grand Challenge 或 Kaggle 上参加医学影像竞赛
2. 使用 MIMIC-IV 做 Clinical NLP 项目
3. 跟踪 MICCAI、RSNA、NeurIPS Healthcare 等顶会论文

---

> 最后更新: 2026-08
