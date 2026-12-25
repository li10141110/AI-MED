# AI 医疗研究论文综述（2017–2026）

**中文** | [English](./papers_survey.en.md)

> 共 122 篇，面向有 CV/NLP 背景、对医学图像与生理学有基础了解的学习者。🆕 表示 2026 年 12 月更新时新增。

> 每篇都附链接。预印本未经同行评议，引用数字前请核对原文。

---

## 目录

1. [医学影像 AI](#一医学影像-ai)
2. [临床 NLP 与医疗语言模型](#二临床-nlp-与医疗语言模型)
3. [多模态医疗大模型](#三多模态医疗大模型)
4. [药物发现与设计](#四药物发现与设计)
5. [基因组学与精准医疗](#五基因组学与精准医疗)
6. [临床决策支持与 EHR 分析](#六临床决策支持与-ehr-分析)
7. [手术机器人与介入 AI](#七手术机器人与介入-ai)
8. [数字病理与组织学 AI](#八数字病理与组织学-ai)
9. [可穿戴设备与生理信号 AI](#九可穿戴设备与生理信号-ai)
10. [医疗智能体与模型评测](#十医疗智能体与模型评测)
11. [联邦学习与隐私保护医疗 AI](#十一联邦学习与隐私保护医疗-ai)
12. [可解释性与公平性](#十二可解释性与公平性)
13. [重要综述（推荐阅读）](#十三重要综述推荐阅读)
14. [关键趋势](#关键趋势)
15. [按背景选择阅读重点](#按背景选择阅读重点)

---

## 一、医学影像 AI

### 1. nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation
- **作者**：Isensee et al. (DKFZ)
- **发表**：[Nature Methods, 2021](https://doi.org/10.1038/s41592-020-01008-z)
- **贡献**：根据数据集特征自动配置预处理、网络结构与后处理，无需人工调参即可在多种分割任务上取得顶尖成绩。
- **特点**：任何医学分割项目都应先跑的基线。

### 2. nnU-Net Revisited: A Call for Rigorous Validation in 3D Medical Image Segmentation 🆕
- **作者**：Isensee et al. (DKFZ)
- **发表**：[MICCAI 2024](https://arxiv.org/abs/2404.09556)
- **贡献**：在公平设置下重新比较 CNN、Transformer 与 Mamba 分割模型，发现许多“超越 nnU-Net”的结论在严格验证下不成立。
- **特点**：读新分割论文前的必读材料，教你如何判断实验是否可信。

### 3. Swin UNETR: Swin Transformers for Semantic Segmentation of Brain Tumors in MRI Images
- **作者**：Hatamizadeh et al. (NVIDIA)
- **发表**：[BrainLes / MICCAI Workshop, 2022](https://arxiv.org/abs/2201.01266)
- **贡献**：用 Swin Transformer 作编码器、CNN 作解码器进行 3D 脑肿瘤分割，在 BraTS 2021 上表现突出。
- **特点**：已集成在 MONAI 中，适合作为 Transformer 分割的入门代码。

### 4. Segment anything in medical images (MedSAM)
- **作者**：Ma et al. (University of Toronto / UHN)
- **发表**：[Nature Communications, 2024](https://doi.org/10.1038/s41467-024-44824-z)
- **贡献**：用约 157 万个图像-掩码对微调 SAM，实现覆盖多种模态的交互式（框提示）医学分割。
- **特点**：需要用户给出提示框，更适合辅助标注而非全自动分割。

### 5. MedSAM2: Segment Anything in 3D Medical Images and Videos 🆕
- **作者**：Ma et al. (University of Toronto / UHN)
- **发表**：[arXiv, 2025](https://arxiv.org/abs/2504.03600)
- **贡献**：在 SAM 2 基础上扩展到 3D 影像与视频，可沿切片或帧传播分割结果。
- **特点**：显著减少 3D 数据的逐层标注工作量。

### 6. VISTA3D: A Unified Segmentation Foundation Model For 3D Medical Imaging 🆕
- **作者**：He et al. (NVIDIA)
- **发表**：[CVPR 2025](https://arxiv.org/abs/2406.05285)
- **贡献**：在同一个 3D 模型中统一自动分割与交互式修正，并支持对新类别的零样本分割。
- **特点**：属于 MONAI 生态，便于直接微调。

### 7. TotalSegmentator: Robust Segmentation of 104 Anatomic Structures in CT Images 🆕
- **作者**：Wasserthal et al. (University Hospital Basel)
- **发表**：[Radiology: Artificial Intelligence, 2023](https://doi.org/10.1148/ryai.230024)
- **贡献**：开源工具，一次运行即可分割 CT 中 104 个解剖结构。
- **特点**：可作为下游任务的现成预处理步骤，也有 3D Slicer 插件。

### 8. Merlin: a computed tomography vision–language foundation model and dataset 🆕
- **作者**：Blankemeier, Kumar, ... Chaudhari (Stanford)
- **发表**：[Nature, 2026](https://doi.org/10.1038/s41586-026-10181-8)
- **贡献**：利用腹部 CT、放射报告与诊断编码训练 3D 视觉语言模型。在 692 个诊断编码上的预测准确率约为 81%。
- **特点**：对训练中未出现的胸部 CT 也有良好泛化，是 3D 影像基础模型的代表作。

### 9. A Vision-Language Foundation Model to Enhance Efficiency of Chest X-ray Interpretation (CheXagent)
- **作者**：Chen et al. (Stanford)
- **发表**：[arXiv, 2024](https://arxiv.org/abs/2401.12208)
- **贡献**：面向胸片理解的视觉语言基础模型，同时发布训练数据与评测基准，并评估其对报告撰写效率的影响。
- **特点**：CV 与 NLP 背景都用得上的切入点。

### 10. Generating Radiology Reports via Memory-driven Transformer (R2Gen)
- **作者**：Chen et al. (CUHK-Shenzhen and others)
- **发表**：[EMNLP 2020](https://arxiv.org/abs/2010.16056)
- **贡献**：在 Transformer 解码器中加入关系记忆模块，从胸片生成长篇放射报告。
- **特点**：放射报告生成的经典基线，代码开源。

### 11. Construction of a Machine Learning Dataset through Collaboration: The RSNA 2019 Brain CT Hemorrhage Challenge
- **作者**：Flanders et al. (RSNA / ASNR)
- **发表**：[Radiology: Artificial Intelligence, 2020](https://doi.org/10.1148/ryai.2020190211)
- **贡献**：介绍 RSNA 颅内出血检测竞赛所用大规模头部 CT 数据集的构建与标注过程。
- **特点**：数据可在 Kaggle 获取，适合练习急诊影像分类。

### 12. Large-scale pancreatic cancer detection via non-contrast CT and deep learning (PANDA)
- **作者**：Cao et al. (Alibaba DAMO Academy, Shanghai Institution of Pancreatic Disease and others)
- **发表**：[Nature Medicine, 2023](https://doi.org/10.1038/s41591-023-02640-w)
- **贡献**：仅用平扫 CT 检测胰腺病变。在 20,530 名患者的真实世界验证中，敏感性 92.9%，特异性 99.9%。
- **特点**：平扫 CT 十分常见，因此有望用于机会性筛查。

### 13. International evaluation of an AI system for breast cancer screening
- **作者**：McKinney et al. (Google Health / DeepMind)
- **发表**：[Nature, 2020](https://doi.org/10.1038/s41586-019-1799-6)
- **贡献**：在回顾性数据上，假阳性降低 5.7%（美国）和 1.2%（英国），假阴性降低 9.4%（美国）和 2.7%（英国）。
- **特点**：回顾性证据，应与下面的 MASAI 随机试验对照阅读。

### 14. MASAI trial: AI-supported mammography screening, interval cancer results 🆕
- **作者**：Lund University and others
- **发表**：[The Lancet, 2026](https://doi.org/10.1016/S0140-6736(25)02464-X)
- **贡献**：瑞典随机对照试验。AI 辅助组的间期癌发生率低 12%（每千人 1.55 对 1.76），且假阳性未增加。
- **特点**：影像 AI 目前最有力的临床证据之一。

### 15. A foundation model for generalizable disease detection from retinal images (RETFound) 🆕
- **作者**：Zhou et al. (UCL / Moorfields Eye Hospital)
- **发表**：[Nature, 2023](https://doi.org/10.1038/s41586-023-06555-x)
- **贡献**：在 160 万张视网膜图像上自监督预训练，用于眼病诊断以及心衰、心梗等全身疾病预测。
- **特点**：权重开源，标注较少时尤其有用。

### 16. Health system learning enables generalist neuroimaging models 🆕
- **作者**：Kondepudi et al. (University of Michigan)
- **发表**：[Nature Medicine, 2026](https://doi.org/10.1038/s41591-026-04497-1)
- **贡献**：用 524 万个临床 MRI 与 CT 体数据训练 NeuroVFM，在放射诊断与报告生成等任务上取得领先，并减少报告中的幻觉与关键错误。
- **特点**：说明医院内部数据在互联网公开数据之外的独特价值。

---

## 二、临床 NLP 与医疗语言模型

### 17. BioBERT: a pre-trained biomedical language representation model for biomedical text mining
- **作者**：Lee et al. (Korea University / Clova AI)
- **发表**：[Bioinformatics, 2020](https://doi.org/10.1093/bioinformatics/btz682)
- **贡献**：在 PubMed 摘要与 PMC 全文上继续预训练 BERT，提升命名实体识别、关系抽取与问答。
- **特点**：小模型仍适合信息抽取和低成本部署。

### 18. Domain-Specific Language Model Pretraining for Biomedical Natural Language Processing (PubMedBERT)
- **作者**：Gu et al. (Microsoft Research)
- **发表**：[ACM Transactions on Computing for Healthcare, 2021](https://arxiv.org/abs/2007.15779)
- **贡献**：证明从头用生物医学文本预训练优于在通用模型上继续训练，并提出 BLURB 基准。
- **特点**：生物医学文本编码器的常用选择。

### 19. Publicly Available Clinical BERT Embeddings (ClinicalBERT)
- **作者**：Alsentzer et al. (MIT / Harvard)
- **发表**：[Clinical NLP Workshop, 2019](https://arxiv.org/abs/1904.03323)
- **贡献**：在 MIMIC-III 临床笔记上训练并公开 BERT 模型。
- **特点**：处理真实病历文本的起点。

### 20. MIMIC-IV, a freely accessible electronic health record dataset
- **作者**：Johnson et al. (MIT)
- **发表**：[Scientific Data, 2023](https://doi.org/10.1038/s41597-022-01899-x)
- **贡献**：公开的去标识化住院与 ICU 电子病历数据库，是临床 NLP 与 EHR 研究的核心数据源。
- **特点**：需完成培训并签署数据使用协议，请提前申请。

### 21. Large language models encode clinical knowledge (Med-PaLM)
- **作者**：Singhal, Azizi, Tu et al. (Google)
- **发表**：[Nature, 2023](https://doi.org/10.1038/s41586-023-06291-2)
- **贡献**：提出 MultiMedQA 基准。Flan-PaLM 在 MedQA 上达到 67.6%，指令提示调优后的 Med-PaLM 改善了回答质量。
- **特点**：67.6% 达到通过线水平，论文同时指出其仍不及临床医生。

### 22. Toward expert-level medical question answering with large language models (Med-PaLM 2)
- **作者**：Singhal et al. (Google)
- **发表**：[Nature Medicine, 2025](https://doi.org/10.1038/s41591-024-03423-7)
- **贡献**：MedQA 准确率提升至 86.5%，并通过医生人工评估与对抗性问题检验回答质量。
- **特点**：这是纯文本模型，不处理图像。

### 23. Capabilities of GPT-4 on Medical Challenge Problems
- **作者**：Nori et al. (Microsoft / OpenAI)
- **发表**：[arXiv, 2023](https://arxiv.org/abs/2303.13375)
- **贡献**：在未做医疗专门训练的情况下，GPT-4 超出 USMLE 通过线 20 分以上。
- **特点**：开启了通用模型与医疗专用模型的比较。

### 24. Can Generalist Foundation Models Outcompete Special-Purpose Tuning? Case Study in Medicine (Medprompt) 🆕
- **作者**：Nori et al. (Microsoft)
- **发表**：[arXiv, 2023](https://arxiv.org/abs/2311.16452)
- **贡献**：仅靠提示策略（动态少样本、自生成思维链、选项打乱集成）就让 GPT-4 在 MedQA 上超过 90%。
- **特点**：动手微调之前，先把提示工程做好。

### 25. Adapted large language models can outperform medical experts in clinical text summarization
- **作者**：Van Veen et al. (Stanford)
- **发表**：[Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-02855-5)
- **贡献**：在放射报告、患者提问、病程记录和医患对话四类摘要任务上，适配后的 LLM 多数情况下与医生相当或更优。
- **特点**：病历摘要是落地最快的方向之一。

### 26. ChatDoctor: A Medical Chat Model Fine-Tuned on LLaMA Using Medical Domain Knowledge
- **作者**：Li et al. (UT Southwestern and others)
- **发表**：[Cureus, 2023](https://arxiv.org/abs/2303.14070)
- **贡献**：用约 10 万条真实医患对话微调 LLaMA，并加入在线与离线知识检索。
- **特点**：早期开源工作，适合学习流程，不宜作为当前性能参考。

### 27. MedAlpaca: An Open-Source Collection of Medical Conversational AI Models and Training Data
- **作者**：Han et al. (TUM / Charité and others)
- **发表**：[arXiv, 2023](https://arxiv.org/abs/2304.08247)
- **贡献**：整理并公开医疗指令数据集，以及在其上微调的 LLaMA 系列模型。
- **特点**：数据集的参考价值大于模型本身。

### 28. HuatuoGPT, towards Taming Language Model to Be a Doctor
- **作者**：Zhang et al. (CUHK-Shenzhen)
- **发表**：[EMNLP Findings, 2023](https://arxiv.org/abs/2305.15075)
- **贡献**：混合 ChatGPT 蒸馏数据与真实医生回复，训练中文医疗对话模型。
- **特点**：中文医疗大模型的代表工作。

### 29. BianQue: Balancing the Questioning and Suggestion Ability of Health LLMs
- **作者**：Chen et al. (South China University of Technology)
- **发表**：[arXiv, 2023](https://arxiv.org/abs/2310.15896)
- **贡献**：通过多轮对话数据训练模型主动追问，而不只是给出建议。
- **特点**：主动问诊能力是医疗对话的关键。

### 30. HuatuoGPT-o1, Towards Medical Complex Reasoning with LLMs 🆕
- **作者**：Chen et al. (CUHK-Shenzhen)
- **发表**：[ACL Findings, 2025](https://arxiv.org/abs/2412.18925)
- **贡献**：构造可验证的医学问题，先微调学习推理过程，再用强化学习进一步提升。
- **特点**：数据、代码与权重开源，可复现医疗推理训练。

### 31. Towards conversational diagnostic artificial intelligence (AMIE) 🆕
- **作者**：Tu et al. (Google)
- **发表**：[Nature, 2025](https://doi.org/10.1038/s41586-025-08866-7)
- **贡献**：在 159 个模拟病例的随机双盲文字问诊中，AMIE 的诊断准确率高于初级保健医生，专科医生评分在 32 项中有 30 项更优。
- **特点**：使用模拟患者与文字聊天，不等同于真实门诊。

### 32. A prospective clinical feasibility study of a conversational diagnostic AI in an ambulatory primary care clinic 🆕
- **作者**：Brodeur et al. (Google, Beth Israel Deaconess and others)
- **发表**：[arXiv, 2026](https://arxiv.org/abs/2603.08448)
- **贡献**：100 名真实患者就诊前与 AMIE 对话，无需安全干预。90% 病例的鉴别诊断包含最终诊断，但医生的处置方案更实用、更具成本效益。
- **特点**：从模拟走向真实诊室的重要一步。

---

## 三、多模态医疗大模型

### 33. Making the Most of Text Semantics to Improve Biomedical Vision–Language Processing (BioViL)
- **作者**：Boecking et al. (Microsoft Research)
- **发表**：[ECCV 2022](https://arxiv.org/abs/2204.09817)
- **贡献**：改进放射学文本编码器并联合训练图像编码器，同时发布 MS-CXR 短语定位数据集。
- **特点**：说明文本端建模质量对图文对齐很重要。

### 34. BiomedCLIP: a multimodal biomedical foundation model pretrained from fifteen million scientific image-text pairs
- **作者**：Zhang et al. (Microsoft Research)
- **发表**：[NEJM AI, 2025 (arXiv 2023)](https://arxiv.org/abs/2303.00915)
- **贡献**：用 PMC-15M 的 1500 万图文对做对比学习，覆盖多种生物医学图像类型。
- **特点**：开源权重，适合作为通用特征提取器。

### 35. LLaVA-Med: Training a Large Language-and-Vision Assistant for Biomedicine in One Day
- **作者**：Li et al. (Microsoft)
- **发表**：[NeurIPS 2023 Datasets and Benchmarks](https://arxiv.org/abs/2306.00890)
- **贡献**：用 PMC-15M 的子集和 GPT-4 生成的指令数据，低成本地把 LLaVA 适配到生物医学领域。
- **特点**：自己训练医学多模态助手的最佳入门范例。

### 36. Med-Flamingo: a Multimodal Medical Few-shot Learner
- **作者**：Moor et al. (Stanford)
- **发表**：[ML4H 2023](https://arxiv.org/abs/2307.15189)
- **贡献**：基于 OpenFlamingo 继续预训练，支持少样本医学视觉问答，并由医生评估生成结果。
- **特点**：适合了解上下文学习在医学中的用法。

### 37. Towards Generalist Foundation Model for Radiology by Leveraging Web-scale 2D&3D Medical Data (RadFM)
- **作者**：Wu et al. (Shanghai Jiao Tong University / Shanghai AI Laboratory)
- **发表**：[Nature Communications, 2025 (arXiv 2023)](https://arxiv.org/abs/2308.02463)
- **贡献**：构建大规模 2D 与 3D 放射数据集 MedMD，训练可同时处理两类影像的生成式模型。
- **特点**：较早支持 3D 输入的放射学多模态模型。

### 38. Qilin-Med-VL: Towards Chinese Large Vision-Language Model for General Healthcare
- **作者**：Liu et al.
- **发表**：[arXiv, 2023](https://arxiv.org/abs/2310.17956)
- **贡献**：中文医疗视觉语言模型，并发布 ChiMed-VL 图文数据集。
- **特点**：中文医学多模态的早期工作。

### 39. A generalist vision–language foundation model for diverse biomedical tasks (BiomedGPT)
- **作者**：Zhang et al. (Lehigh University and others)
- **发表**：[Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-03185-2)
- **贡献**：轻量级开源模型，用统一框架处理图像分类、报告生成、视觉问答与文本摘要。
- **特点**：参数量小，适合算力有限的团队。

### 40. Hidden flaws behind expert-level accuracy of multimodal GPT-4 vision in medicine
- **作者**：Jin et al. (NIH)
- **发表**：[npj Digital Medicine, 2024](https://doi.org/10.1038/s41746-024-01185-7)
- **贡献**：GPT-4V 的选择题准确率可与医生相当，但即使答对，也常给出有缺陷的图像解读理由。
- **特点**：提醒我们：答案正确不代表推理正确。

### 41. Capabilities of Gemini Models in Medicine (Med-Gemini) 🆕
- **作者**：Saab et al. (Google)
- **发表**：[arXiv, 2024](https://arxiv.org/abs/2404.18416)
- **贡献**：在 Gemini 上加入医学微调与基于不确定性的联网检索，MedQA 达到 91.1%，并展示长上下文与多模态能力。
- **特点**：模型未开放，可与下面的 MedGemma 对照。

### 42. An open vision-language model for diverse medical applications (MedGemma) 🆕
- **作者**：Sellergren et al. (Google)
- **发表**：[Nature Medicine, 2026](https://doi.org/10.1038/s41591-026-04626-w)
- **贡献**：基于 Gemma 3 的开放权重医疗模型。相比基础模型，分布外医学图像问答提升 2.6–10%，胸片征象分类提升 15.5–18.1%。MedGemma 2 已于 2026 年 12 月 3 日发布（[公告](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)）。
- **特点**：目前最适合本地部署和微调的起点之一。

---

## 四、药物发现与设计

### 43. Highly accurate protein structure prediction with AlphaFold (AlphaFold 2)
- **作者**：Jumper et al. (DeepMind)
- **发表**：[Nature, 2021](https://doi.org/10.1038/s41586-021-03819-2)
- **贡献**：在 CASP14 上以接近实验的精度预测蛋白质结构。
- **特点**：相关工作获 2024 年诺贝尔化学奖。

### 44. Accurate structure prediction of biomolecular interactions with AlphaFold 3
- **作者**：Abramson et al. (Google DeepMind / Isomorphic Labs)
- **发表**：[Nature, 2024](https://doi.org/10.1038/s41586-024-07487-w)
- **贡献**：用扩散模型预测蛋白质与核酸、小分子、离子等形成的复合物结构。
- **特点**：代码可用于非商业用途，商用前请核对许可条款。

### 45. Boltz-2: Towards Accurate and Efficient Binding Affinity Prediction 🆕
- **作者**：Passaro et al. (MIT / Recursion)
- **发表**：[bioRxiv, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12262699/)
- **贡献**：同时预测复合物结构与结合亲和力，精度接近自由能微扰方法，速度快 1000 倍以上。
- **特点**：开源且许可宽松，可用于商业项目。

### 46. De novo design of protein structure and function with RFdiffusion 🆕
- **作者**：Watson et al. (University of Washington)
- **发表**：[Nature, 2023](https://doi.org/10.1038/s41586-023-06415-8)
- **贡献**：用扩散模型从头设计蛋白质骨架、对称组装体与结合蛋白，并经实验验证。
- **特点**：蛋白质设计的标准工具。

### 47. DiffDock: Diffusion Steps, Twists, and Turns for Molecular Docking
- **作者**：Corso et al. (MIT)
- **发表**：[ICLR 2023](https://arxiv.org/abs/2210.01776)
- **贡献**：把分子对接视为生成问题，在平移、旋转与扭转空间上做扩散。
- **特点**：后续研究指出其对新靶点泛化有限，应配合物理合理性检查。

### 48. E(n) Equivariant Graph Neural Networks (EGNN)
- **作者**：Satorras et al. (University of Amsterdam)
- **发表**：[ICML 2021](https://arxiv.org/abs/2102.09844)
- **贡献**：结构简单的等变图网络，无需高阶表示即可建模 3D 对称性。
- **特点**：理解分子 3D 建模的最佳入门论文。

### 49. GemNet: Universal Directional Graph Neural Networks for Molecules
- **作者**：Gasteiger et al. (TUM)
- **发表**：[NeurIPS 2021](https://arxiv.org/abs/2106.08903)
- **贡献**：在消息传递中引入方向与二面角信息，提升分子能量与力的预测。
- **特点**：更侧重分子模拟场景。

### 50. Reinvent 4: Modern AI–driven generative molecule design
- **作者**：Loeffler et al. (AstraZeneca)
- **发表**：[Journal of Cheminformatics, 2024](https://doi.org/10.1186/s13321-024-00812-5)
- **贡献**：工业级开源分子生成框架，支持从头设计、骨架跃迁、R 基替换与强化学习优化。
- **特点**：可直接用于实际项目。

### 51. A generative AI-discovered TNIK inhibitor for idiopathic pulmonary fibrosis: a randomized phase 2a trial (rentosertib) 🆕
- **作者**：Xu et al. (Insilico Medicine and others)
- **发表**：[Nature Medicine, 2025](https://doi.org/10.1038/s41591-025-03743-2)
- **贡献**：71 名患者的随机试验。60 mg 每日一次组的用力肺活量平均增加 98.4 mL，安慰剂组减少 20.3 mL。2026 年 9 月已有报道称该药进入 III 期（[报道](https://www.news-medical.net/news/20260910/Generative-AI-driven-drug-Rentosertib-enters-Phase-III-trial-for-idiopathic-pulmonary-fibrosis.aspx)）。
- **特点**：样本量小，疗效需由 III 期确认。原代号 INS018_055。

### 52. Evolutionary-scale prediction of atomic-level protein structure with a language model (ESM-2 / ESMFold)
- **作者**：Lin et al. (Meta AI)
- **发表**：[Science, 2023](https://doi.org/10.1126/science.ade2574)
- **贡献**：最大 150 亿参数的蛋白质语言模型，可直接由单条序列快速预测结构。
- **特点**：ESM-2 嵌入是蛋白质下游任务的常用特征。

### 53. Simulating 500 million years of evolution with a language model (ESM3)
- **作者**：Hayes et al. (EvolutionaryScale)
- **发表**：[Science, 2025](https://doi.org/10.1126/science.ads0018)
- **贡献**：联合建模序列、结构与功能，并生成了与已知蛋白差异很大的新荧光蛋白。
- **特点**：NLP 背景的读者很容易理解其训练方式。

### 54. MoleculeNet: a benchmark for molecular machine learning
- **作者**：Wu et al. (Stanford)
- **发表**：[Chemical Science, 2018](https://arxiv.org/abs/1703.00564)
- **贡献**：汇集多个分子性质预测数据集并统一评测方式。
- **特点**：使用广泛，但部分数据集的质量与划分方式已受到质疑。

### 55. Uni-Mol: A Universal 3D Molecular Representation Learning Framework
- **作者**：Zhou et al. (DP Technology and others)
- **发表**：[ICLR 2023](https://github.com/deepmodeling/Uni-Mol)
- **贡献**：在大规模分子 3D 构象与蛋白口袋数据上预训练，用于性质预测与对接等任务。
- **特点**：由深势科技主导的开源工作。

### 56. Antigen-Specific Antibody Design and Optimization with Diffusion-Based Generative Models for Protein Structures (DiffAb)
- **作者**：Luo et al. (Helixon and others)
- **发表**：[NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/3fa7d76a0dc1179f1e98d1bc62403756-Abstract.html)
- **贡献**：针对给定抗原，联合生成抗体 CDR 的序列与结构。
- **特点**：抗体生成的常用开源基线。

---

## 五、基因组学与精准医疗

### 57. Accurate proteome-wide missense variant effect prediction with AlphaMissense
- **作者**：Cheng et al. (Google DeepMind)
- **发表**：[Science, 2023](https://doi.org/10.1126/science.adg7492)
- **贡献**：为 7100 万种错义变异给出致病性预测，并对其中 89% 作出分类。
- **特点**：预测结果公开，可辅助变异解读，但不能单独作为诊断依据。

### 58. Advancing regulatory variant effect prediction with AlphaGenome 🆕
- **作者**：Avsec et al. (Google DeepMind)
- **发表**：[Nature, 2026](https://doi.org/10.1038/s41586-025-10014-0)
- **贡献**：从长 DNA 序列预测多种调控信号，在 26 项变异效应评测中有 25 项达到或超过最强对比模型。
- **特点**：重点解决非编码区变异这一难题。

### 59. Genome modelling and design across all domains of life with Evo 2 🆕
- **作者**：Arc Institute, Stanford, NVIDIA and others
- **发表**：[Nature, 2026](https://pubmed.ncbi.nlm.nih.gov/41781614/)
- **贡献**：在覆盖所有生命域的基因组数据上训练的 DNA 语言模型，可做变异效应预测与序列生成。
- **特点**：模型与代码开源。

### 60. Transfer learning enables predictions in network biology (Geneformer)
- **作者**：Theodoris et al. (Broad Institute / Dana-Farber)
- **发表**：[Nature, 2023](https://doi.org/10.1038/s41586-023-06139-9)
- **贡献**：在约 3000 万个单细胞转录组上预训练，用少量数据即可微调到下游任务。
- **特点**：展示了计算机内扰动寻找治疗靶点的思路。

### 61. scGPT: toward building a foundation model for single-cell multi-omics using generative AI 🆕
- **作者**：Cui et al. (University of Toronto)
- **发表**：[Nature Methods, 2024](https://doi.org/10.1038/s41592-024-02201-0)
- **贡献**：在 3300 多万个细胞上做生成式预训练，用于细胞注释、批次整合与扰动预测。
- **特点**：使用时务必与简单线性基线比较。

### 62. scBERT as a large-scale pretrained deep language model for cell type annotation of single-cell RNA-seq data
- **作者**：Yang et al. (Tencent AI Lab and others)
- **发表**：[Nature Machine Intelligence, 2022](https://doi.org/10.1038/s42256-022-00534-z)
- **贡献**：把 BERT 式预训练用于单细胞表达数据的细胞类型注释。
- **特点**：NLP 方法迁移到组学的早期范例。

### 63. Enhancing CRISPR-Cas9 gRNA efficiency prediction by data integration and deep learning (CRISPRon)
- **作者**：Xiang et al. (Aarhus University / BGI and others)
- **发表**：[Nature Communications, 2021](https://doi.org/10.1038/s41467-021-23576-0)
- **贡献**：整合多来源数据预测 gRNA 的在靶编辑效率。
- **特点**：注意它预测的是在靶效率，而不是脱靶效应。

---

## 六、临床决策支持与 EHR 分析

### 64. The Artificial Intelligence Clinician learns optimal treatment strategies for sepsis in intensive care
- **作者**：Komorowski et al. (Imperial College London)
- **发表**：[Nature Medicine, 2018](https://doi.org/10.1038/s41591-018-0213-5)
- **贡献**：用强化学习从 ICU 历史数据中学习脓毒症的补液与升压药策略。
- **特点**：属于离线回顾性评估，并非已验证的治疗推荐。

### 65. Prospective, multi-site study of patient outcomes after implementation of the TREWS machine learning-based early warning system for sepsis 🆕
- **作者**：Adams et al. (Johns Hopkins)
- **发表**：[Nature Medicine, 2022](https://doi.org/10.1038/s41591-022-01894-0)
- **贡献**：在 5 家医院监测 59 万名患者。警报在 3 小时内得到确认的患者，住院死亡率相对降低 18.7%。
- **特点**：前瞻性但非随机，应与下一篇对照阅读。

### 66. External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients 🆕
- **作者**：Wong et al. (University of Michigan)
- **发表**：[JAMA Internal Medicine, 2021](https://doi.org/10.1001/jamainternmed.2021.2626)
- **贡献**：独立验证 Epic 脓毒症模型，AUC 仅 0.63，且漏掉三分之二的脓毒症患者。
- **特点**：外部验证为何必不可少的经典案例。

### 67. Early prediction of circulatory failure in the intensive care unit using machine learning
- **作者**：Hyland et al. (ETH Zurich / Bern University Hospital)
- **发表**：[Nature Medicine, 2020](https://doi.org/10.1038/s41591-020-0789-4)
- **贡献**：基于高分辨率 ICU 时序数据提前预测循环衰竭，并公开 HiRID 数据集。
- **特点**：学习临床时序建模的好材料。

### 68. Multitask learning and benchmarking with clinical time series data
- **作者**：Harutyunyan et al. (USC)
- **发表**：[Scientific Data, 2019](https://doi.org/10.1038/s41597-019-0103-9)
- **贡献**：基于 MIMIC-III 建立死亡率、失代偿、住院时长与表型分类四项基准任务。
- **特点**：代码开源，便于公平比较。

### 69. Learning the natural history of human disease with generative transformers (Delphi-2M) 🆕
- **作者**：Shmatko et al. (EMBL-EBI / DKFZ)
- **发表**：[Nature, 2025](https://doi.org/10.1038/s41586-025-09529-3)
- **贡献**：用 GPT 式模型学习疾病发生顺序，预测 1000 多种疾病的风险，并在 190 万丹麦人数据上验证。
- **特点**：把语言模型思路迁移到病程数据的典范。

### 70. Generative Medical Event Models Improve with Scale 🆕
- **作者**：Microsoft Research, Epic and others
- **发表**：[arXiv, 2025](https://arxiv.org/abs/2508.12104)
- **贡献**：在 Epic Cosmos 的大规模去标识化就诊事件上训练生成式模型，并研究性能随规模变化的规律。
- **特点**：数据不公开，但规模规律值得关注。

### 71. Deep learning improves prediction of drug–drug and drug–food interactions (DeepDDI)
- **作者**：Ryu et al. (KAIST)
- **发表**：[PNAS, 2018](https://doi.org/10.1073/pnas.1803294115)
- **贡献**：由药物结构预测 86 类药物相互作用，并以自然语言句子输出。
- **特点**：药物相互作用预测的经典基线。

### 72. Large Language Model Influence on Diagnostic Reasoning: A Randomized Clinical Trial 🆕
- **作者**：Goh et al. (Stanford and others)
- **发表**：[JAMA Network Open, 2024](https://doi.org/10.1001/jamanetworkopen.2024.40969)
- **贡献**：50 名医生参与。提供 GPT-4 并未显著提高诊断推理得分，而模型单独作答的得分更高。
- **特点**：说明人机协作方式本身需要设计。

### 73. Automation Bias in Large Language Model–Assisted Diagnostic Reasoning among Physicians Trained in AI Literacy: A Randomized Clinical Trial 🆕
- **作者**：Qazi et al. (LUMS and others)
- **发表**：[NEJM AI, 2026](https://doi.org/10.1056/AIoa2501001)
- **贡献**：44 名受过 AI 素养培训的医生参与。预印本数据显示，LLM 给出错误建议时，诊断推理得分为 73.3%，对照组为 84.9%（[预印本](https://www.medrxiv.org/content/10.1101/2025.08.23.25334280)）。
- **特点**：部署时应考虑医生过度依赖模型的风险。

### 74. Generative AI-enabled clinical decision support system in primary care: a pragmatic, cluster-randomized trial 🆕
- **作者**：Agweyu et al.
- **发表**：[Nature Medicine, 2026](https://doi.org/10.1038/s41591-026-04503-6)
- **贡献**：肯尼亚 16 家诊所、9,691 名患者。14 天内治疗失败率为 2.2%，对照组为 2.0%（调整后 OR 0.77，95% CI 0.55–1.08），差异不显著。
- **特点**：提醒我们区分“决策质量改善”与“患者结局改善”。

---

## 七、手术机器人与介入 AI

### 75. Autonomous robotic laparoscopic surgery for intestinal anastomosis (STAR)
- **作者**：Saeidi et al. (Johns Hopkins)
- **发表**：[Science Robotics, 2022](https://doi.org/10.1126/scirobotics.abj2908)
- **贡献**：在活体猪模型上自主完成腹腔镜肠吻合，缝合一致性优于专家手工与机器人辅助手术。
- **特点**：自主软组织手术的里程碑。

### 76. SRT-H: A hierarchical framework for autonomous surgery via language-conditioned imitation learning 🆕
- **作者**：Kim et al. (Johns Hopkins / Stanford)
- **发表**：[Science Robotics, 2025](https://doi.org/10.1126/scirobotics.adt5254)
- **贡献**：高层策略用语言发出指令，低层策略执行动作。在 8 例离体胆囊上自主完成夹闭与切断步骤，成功率 100%。
- **特点**：视觉语言动作模型进入手术领域的代表作。

### 77. Fully autonomous long-horizon robotic in vivo surgery enabled by structural priors and embodied foundation model (SharpSurg) 🆕
- **作者**：Wei et al.
- **发表**：[arXiv, 2026](https://arxiv.org/abs/2612.09684)
- **贡献**：在 3 头活体猪上完成包含 25 个子任务的胆囊切除术。41 次异常中有 36 次自主恢复，5 次交由外科医生处理。
- **特点**：预印本，样本很小，尚未经同行评议。

### 78. Rendezvous: Attention mechanisms for the recognition of surgical action triplets in endoscopic videos (CholecT50)
- **作者**：Nwoye et al. (University of Strasbourg / IHU)
- **发表**：[Medical Image Analysis, 2022](https://doi.org/10.1016/j.media.2022.102433)
- **贡献**：识别手术视频中的“器械-动作-目标”三元组，并提出 CholecT50 数据集。
- **特点**：手术视频理解的核心基准。

### 79. Learning Multi-modal Representations by Watching Hundreds of Surgical Video Lectures (SurgVLP)
- **作者**：Yuan et al. (University of Strasbourg / IHU)
- **发表**：[Medical Image Analysis, 2025 (arXiv 2023)](https://arxiv.org/abs/2307.15220)
- **贡献**：利用手术教学视频及其语音转写做视频-文本预训练，减少对人工标注的依赖。
- **特点**：适合有视频理解经验的研究者。

---

## 八、数字病理与组织学 AI

### 80. Diagnostic Assessment of Deep Learning Algorithms for Detection of Lymph Node Metastases in Women With Breast Cancer (CAMELYON16)
- **作者**：Ehteshami Bejnordi et al. (Radboud University)
- **发表**：[JAMA, 2017](https://doi.org/10.1001/jama.2017.14585)
- **贡献**：最佳算法在淋巴结转移检测上优于有时间限制的病理医生，与无时间限制的专家相当。
- **特点**：数据公开，是全切片分析的入门数据集。

### 81. Data-efficient and weakly supervised computational pathology on whole-slide images (CLAM)
- **作者**：Lu et al. (Harvard / Brigham and Women's)
- **发表**：[Nature Biomedical Engineering, 2021](https://doi.org/10.1038/s41551-020-00682-w)
- **贡献**：仅用切片级标签，通过注意力多示例学习完成癌症分型。
- **特点**：代码是多数全切片项目的起点。

### 82. Dual-stream Multiple Instance Learning Network for Whole Slide Image Classification with Self-supervised Contrastive Learning (DSMIL)
- **作者**：Li et al. (University of Wisconsin-Madison)
- **发表**：[CVPR 2021](https://arxiv.org/abs/2011.08939)
- **贡献**：结合自监督特征与双流聚合，利用多尺度信息。
- **特点**：多示例学习的常用基线。

### 83. TransMIL: Transformer based Correlated Multiple Instance Learning for Whole Slide Image Classification
- **作者**：Shao et al. (Tsinghua University)
- **发表**：[NeurIPS 2021](https://arxiv.org/abs/2106.00908)
- **贡献**：用 Transformer 建模切片中图块之间的相关性。
- **特点**：清华团队的代表工作，代码开源。

### 84. Transformer-based unsupervised contrastive learning for histopathological image classification (CTransPath)
- **作者**：Wang et al. (Sichuan University / Tencent AI Lab)
- **发表**：[Medical Image Analysis, 2022](https://doi.org/10.1016/j.media.2022.102559)
- **贡献**：较早在大规模病理图像上做自监督预训练的公开编码器。
- **特点**：病理基础模型的前身。

### 85. Scaling Self-Supervised Learning for Histopathology with Masked Image Modeling (Phikon)
- **作者**：Filiot et al. (Owkin)
- **发表**：[medRxiv, 2023](https://www.medrxiv.org/content/10.1101/2023.07.21.23292757)
- **贡献**：用 iBOT 掩码建模在 TCGA 数据上训练 ViT 编码器。
- **特点**：权重公开。

### 86. Towards a general-purpose foundation model for computational pathology (UNI)
- **作者**：Chen et al. (Harvard / Mass General Brigham)
- **发表**：[Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-02857-3)
- **贡献**：在来自 10 万多张全切片的 1 亿多图块上预训练，在 34 项任务上评测。
- **特点**：它是病理专用模型，不适用于 CT 或 MRI。

### 87. A visual-language foundation model for computational pathology (CONCH) 🆕
- **作者**：Lu et al. (Harvard / Mass General Brigham)
- **发表**：[Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-02856-4)
- **贡献**：用 117 万病理图文对训练，支持零样本分类、检索与描述。
- **特点**：与 UNI 互补，适合需要文本的任务。

### 88. A foundation model for clinical-grade computational pathology and rare cancers detection (Virchow) 🆕
- **作者**：Vorontsov et al. (Paige / Memorial Sloan Kettering)
- **发表**：[Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-03141-0)
- **贡献**：在约 150 万张切片上训练，泛癌检测的切片级 AUC 达 0.95。
- **特点**：对罕见癌症也有效。

### 89. A whole-slide foundation model for digital pathology from real-world data (Prov-GigaPath) 🆕
- **作者**：Xu et al. (Microsoft / Providence / University of Washington)
- **发表**：[Nature, 2024](https://doi.org/10.1038/s41586-024-07441-w)
- **贡献**：用 17 万张真实临床切片的 13 亿图块训练，并建模整张切片的上下文。
- **特点**：权重开放，可用于切片级研究。

### 90. Rethinking foundation models in pathology 🆕
- **作者**：Tizhoosh
- **发表**：[Nature Biomedical Engineering, 2026](https://doi.org/10.1038/s41551-026-01696-6)
- **贡献**：一篇对病理基础模型发展路径进行反思的观点文章。
- **特点**：与上述模型论文搭配阅读，避免只看基准分数。

---

## 九、可穿戴设备与生理信号 AI

### 91. Large-Scale Assessment of a Smartwatch to Identify Atrial Fibrillation (Apple Heart Study)
- **作者**：Perez et al. (Stanford)
- **发表**：[NEJM, 2019](https://doi.org/10.1056/NEJMoa1901183)
- **贡献**：419,297 名参与者中 0.52% 收到不规则脉搏提醒，提醒时与心电贴片同步确认房颤的阳性预测值为 0.84。
- **特点**：大规模可穿戴研究的标杆，但没有对照组。

### 92. Screening for cardiac contractile dysfunction using an artificial intelligence–enabled electrocardiogram
- **作者**：Attia et al. (Mayo Clinic)
- **发表**：[Nature Medicine, 2019](https://doi.org/10.1038/s41591-018-0240-2)
- **贡献**：从标准 12 导联心电图识别低射血分数，AUC 为 0.93。
- **特点**：证明心电图中含有人眼难以察觉的信息。

### 93. Artificial intelligence–enabled electrocardiograms for identification of patients with low ejection fraction: a pragmatic, randomized clinical trial (EAGLE) 🆕
- **作者**：Yao et al. (Mayo Clinic)
- **发表**：[Nature Medicine, 2021](https://doi.org/10.1038/s41591-021-01335-4)
- **贡献**：在约 2.26 万名成人中，向医生提供 AI-ECG 结果提高了 90 天内低射血分数的检出率。
- **特点**：从模型到随机试验的完整范例，与上一篇连读。

### 94. U-Sleep: resilient high-frequency sleep staging
- **作者**：Perslev et al. (University of Copenhagen)
- **发表**：[npj Digital Medicine, 2021](https://doi.org/10.1038/s41746-021-00440-5)
- **贡献**：在来自 16 项研究的 15,660 名参与者上训练，可跨设备、跨人群做睡眠分期。
- **特点**：开箱即用的睡眠分期工具。

### 95. A multimodal sleep foundation model for disease prediction (SleepFM) 🆕
- **作者**：Thapa et al. (Stanford)
- **发表**：[Nature Medicine, 2026](https://doi.org/10.1038/s41591-025-04133-4)
- **贡献**：在约 6.5 万人的 58.5 万小时多导睡眠图上训练。一晚睡眠即可对 130 种疾病达到 0.75 以上的 C 指数，其中痴呆为 0.85。
- **特点**：生理信号基础模型的代表作，适合有信号处理背景的人。

### 96. Pre-symptomatic detection of COVID-19 from smartwatch data
- **作者**：Mishra et al. (Stanford)
- **发表**：[Nature Biomedical Engineering, 2020](https://doi.org/10.1038/s41551-020-00640-6)
- **贡献**：32 名感染者中有 26 名出现心率、步数或睡眠异常，部分在症状出现前即可检测。
- **特点**：样本小，但开启了可穿戴感染监测方向。

---

## 十、医疗智能体与模型评测

### 97. Sequential Diagnosis with Language Models (MAI-DxO) 🆕
- **作者**：Nori et al. (Microsoft AI)
- **发表**：[arXiv, 2025](https://arxiv.org/abs/2506.22405)
- **贡献**：把 NEJM 疑难病例改造成需逐步问诊、开检查的任务。编排多个角色后，准确率最高 85.5%，参与测试的医生为 20%。
- **特点**：医生不得查阅资料，且病例偏难，解读时需谨慎。

### 98. An agentic system for rare disease diagnosis with traceable reasoning (DeepRare) 🆕
- **作者**：Zhao et al. (Shanghai Jiao Tong University and others)
- **发表**：[Nature, 2026](https://doi.org/10.1038/s41586-025-10097-9)
- **贡献**：多智能体结合工具与文献检索。在 168 例多模态病例上，首位命中率为 69.1%，Exomiser 为 55.9%。专家对推理链的认可度为 95.4%。
- **特点**：中国团队在医疗智能体方向的代表作，代码开源。

### 99. A reasoning large language model for rare-disease diagnosis: a randomized AI physician-assistance trial 🆕
- **作者**：Chen et al. (corresponding author Tien Yin Wong)
- **发表**：[Nature Medicine, 2026](https://doi.org/10.1038/s41591-026-04765-0)
- **贡献**：以随机试验检验推理型大模型能否帮助医生诊断罕见病。
- **特点**：2026 年 12 月 9 日在线发表，具体结果请查阅原文。

### 100. MedAgentBench: A Realistic Virtual EHR Environment to Benchmark Medical LLM Agents 🆕
- **作者**：Jiang et al. (Stanford)
- **发表**：[NEJM AI, 2025 (arXiv)](https://arxiv.org/abs/2501.14654)
- **贡献**：在符合 FHIR 标准的虚拟病历环境中，评测智能体完成医生设计的临床任务的能力。
- **特点**：想做病历智能体，可从这里开始。

### 101. HealthAgentBench: A Unified Benchmark Suite of Realistic Agentic Healthcare Environments 🆕
- **作者**：Liu et al. (Microsoft Research)
- **发表**：[arXiv, 2026](https://arxiv.org/abs/2606.31179)
- **贡献**：涵盖 7 类共 54 项智能体任务。最好的智能体成功率仅约 42%，影像任务是主要瓶颈。
- **特点**：清楚显示了当前智能体的短板。

### 102. HealthBench: Evaluating Large Language Models Towards Improved Human Health 🆕
- **作者**：Arora et al. (OpenAI)
- **发表**：[arXiv, 2025](https://arxiv.org/abs/2505.08775)
- **贡献**：由 262 名医生参与，用 5,000 段对话和逐条评分标准评估开放式健康回答。
- **特点**：比选择题更接近真实使用。

### 103. HealthBench Professional: Evaluating Large Language Models on Real Clinician Chats 🆕
- **作者**：Soskin Hicks et al. (OpenAI)
- **发表**：[arXiv, 2026](https://arxiv.org/abs/2604.27470)
- **贡献**：面向临床医生真实对话的 525 项任务。最佳系统得 59.0 分，医生撰写的回答得 43.7 分。
- **特点**：由模型厂商自行发布，应与独立评测一起看。

### 104. Holistic evaluation of large language models for medical tasks with MedHELM 🆕
- **作者**：Bedi et al. (Stanford)
- **发表**：[arXiv, 2025](https://arxiv.org/abs/2505.23802)
- **贡献**：由临床医生参与制定任务分类，覆盖决策支持、病历生成、患者沟通、科研与行政等场景。
- **特点**：排行榜见 [medhelm.org](https://medhelm.org/)。

---

## 十一、联邦学习与隐私保护医疗 AI

### 105. NVIDIA FLARE: Federated Learning from Simulation to Real-World
- **作者**：Roth et al. (NVIDIA)
- **发表**：[arXiv, 2022](https://arxiv.org/abs/2210.13291)
- **贡献**：开源联邦学习 SDK，支持从单机模拟平滑过渡到多机构部署。
- **特点**：与 MONAI 集成良好。

### 106. Flower: A Friendly Federated Learning Research Framework
- **作者**：Beutel et al. (University of Cambridge and others)
- **发表**：[arXiv, 2020](https://arxiv.org/abs/2007.14390)
- **贡献**：与框架无关的联邦学习库，便于做大规模客户端实验。
- **特点**：做算法研究时上手更快。

### 107. Federated learning for predicting clinical outcomes in patients with COVID-19 (EXAM)
- **作者**：Dayan et al. (Mass General Brigham / NVIDIA and others)
- **发表**：[Nature Medicine, 2021](https://doi.org/10.1038/s41591-021-01506-3)
- **贡献**：20 家机构联合训练氧需求预测模型。与各机构单独训练相比，平均 AUC 提升 16%。
- **特点**：真实多中心联邦学习的有力证明。

### 108. Federated learning enables big data for rare cancer boundary detection (FeTS)
- **作者**：Pati et al. (University of Pennsylvania and others)
- **发表**：[Nature Communications, 2022](https://doi.org/10.1038/s41467-022-33407-5)
- **贡献**：71 个站点、6,314 名胶质母细胞瘤患者参与，是当时规模最大的医学联邦学习研究。
- **特点**：罕见病数据分散，特别适合联邦学习。

---

## 十二、可解释性与公平性

### 109. Grad-CAM: Visual Explanations from Deep Networks via Gradient-based Localization
- **作者**：Selvaraju et al. (Georgia Tech)
- **发表**：[ICCV 2017](https://arxiv.org/abs/1610.02391)
- **贡献**：利用梯度生成热力图，显示模型关注的图像区域。
- **特点**：热力图可能误导，不能当作模型正确的证据。

### 110. Concept Bottleneck Models
- **作者**：Koh et al. (Stanford)
- **发表**：[ICML 2020](https://arxiv.org/abs/2007.04612)
- **贡献**：先预测人类可理解的概念，再据此得出结论，使用者可以修正中间概念。
- **特点**：论文含膝关节 X 光案例，契合临床思维。

### 111. Dissecting racial bias in an algorithm used to manage the health of populations
- **作者**：Obermeyer et al. (UC Berkeley)
- **发表**：[Science, 2019](https://doi.org/10.1126/science.aax2342)
- **贡献**：以医疗费用代替健康需求，会系统性低估黑人患者的需求。修正后，其获得额外帮助的比例将由 17.7% 升至 46.5%。
- **特点**：教训：标签选错，偏见就会产生。

### 112. AI recognition of patient race in medical imaging: a modelling study 🆕
- **作者**：Gichoya et al. (Emory University and others)
- **发表**：[The Lancet Digital Health, 2022](https://doi.org/10.1016/S2589-7500(22)00063-2)
- **贡献**：模型能从多种医学影像中识别患者自报种族，而人类专家做不到。
- **特点**：说明影像模型可能隐性地利用敏感属性。

### 113. Underdiagnosis bias of artificial intelligence algorithms applied to chest radiographs in under-served patient populations 🆕
- **作者**：Seyyed-Kalantari et al. (University of Toronto / MIT)
- **发表**：[Nature Medicine, 2021](https://doi.org/10.1038/s41591-021-01595-0)
- **贡献**：胸片模型对女性、年轻人、黑人、西语裔和低收入保险人群更容易漏诊。
- **特点**：上线前应按人群分层报告性能。

### 114. Uncertainty-aware deep learning in healthcare: A scoping review
- **作者**：Loftus et al.
- **发表**：[PLOS Digital Health, 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9802673/)
- **贡献**：梳理医疗深度学习中的不确定性估计方法及其应用现状。
- **特点**：让模型在没有把握时说“不确定”，是临床部署的关键。

---

## 十三、重要综述（推荐阅读）

### 115. High-performance medicine: the convergence of human and artificial intelligence
- **作者**：Topol (Scripps Research)
- **发表**：[Nature Medicine, 2019](https://doi.org/10.1038/s41591-018-0300-7)
- **贡献**：临床 AI 的经典综述。
- **特点**：建立全局观的第一篇。

### 116. AI in health and medicine 🆕
- **作者**：Rajpurkar, Chen, Banerjee, Topol
- **发表**：[Nature Medicine, 2022](https://doi.org/10.1038/s41591-021-01614-0)
- **贡献**：总结医疗 AI 的进展、机会与挑战。
- **特点**：可视为上一篇的更新。

### 117. Foundation models for generalist medical artificial intelligence
- **作者**：Moor et al. (Stanford and others)
- **发表**：[Nature, 2023](https://doi.org/10.1038/s41586-023-05881-4)
- **贡献**：提出“通用医疗 AI”（GMAI）的概念与路线。
- **特点**：理解医疗基础模型的必读文章。

### 118. Large language models in medicine
- **作者**：Thirunavukarasu et al.
- **发表**：[Nature Medicine, 2023](https://doi.org/10.1038/s41591-023-02448-8)
- **贡献**：介绍大语言模型的原理、临床应用与局限。
- **特点**：适合非技术合作者阅读。

### 119. A Review of Deep Learning in Medical Imaging: Imaging Traits, Technology Trends, Case Studies With Progress Highlights, and Future Promises
- **作者**：Zhou et al.
- **发表**：[Proceedings of the IEEE, 2021](https://doi.org/10.1109/JPROC.2021.3054390)
- **贡献**：从影像特点出发梳理医学影像深度学习。
- **特点**：CV 背景读者的首选。

### 120. Applications of machine learning in drug discovery and development
- **作者**：Vamathevan et al.
- **发表**：[Nature Reviews Drug Discovery, 2019](https://doi.org/10.1038/s41573-019-0024-5)
- **贡献**：覆盖从靶点到临床的机器学习应用。
- **特点**：发表较早，可配合第四节的新工作阅读。

### 121. Deep learning: new computational modelling techniques for genomics
- **作者**：Eraslan et al.
- **发表**：[Nature Reviews Genetics, 2019](https://doi.org/10.1038/s41576-019-0122-6)
- **贡献**：面向基因组学的深度学习入门综述。
- **特点**：适合没有生物背景的读者。

### 122. Ethical Machine Learning in Healthcare
- **作者**：Chen et al.
- **发表**：[Annual Review of Biomedical Data Science, 2021](https://doi.org/10.1146/annurev-biodatasci-092820-114757)
- **贡献**：按照模型开发流程逐步讨论伦理问题。
- **特点**：可当作项目自查清单使用。

---

## 关键趋势

1. **随机试验增多**：MASAI 显示 AI 可降低乳腺筛查的间期癌，而肯尼亚的初级保健试验未见患者结局显著改善。证据要逐项看。
2. **从问答到智能体**：评测重心从选择题转向多步骤临床任务，目前最好的智能体在 HealthAgentBench 上成功率约 42%。
3. **开放模型可用性提高**：MedGemma、RETFound、Prov-GigaPath 等开放权重模型让小团队也能做本地微调。
4. **医院级数据成为优势**：Merlin、NeuroVFM 与 SleepFM 都依靠大规模临床数据，而非网络数据。
5. **AI 药物进入后期临床**：Rentosertib 完成 IIa 期并进入 III 期，但尚未证明最终疗效。
6. **监管在调整**：美国 FDA 于 2026 年 1 月更新了临床决策支持软件指南（[解读](https://www.orrick.com/en/insights/2026/01/fda-eases-oversight-for-ai-enabled-clinical-decision-support-software-and-wearables)），并持续维护 [AI 医疗器械清单](https://www.fda.gov/medical-devices/digital-health-center-excellence/artificial-intelligence-enabled-medical-devices)。

---

## 按背景选择阅读重点

- **CV 背景**：先读第 1、2、8 篇，再看数字病理。
- **NLP 背景**：先读第 20、25、30 篇，再看智能体与评测。
- **CV + NLP**：从第 35、42 篇开始动手微调多模态模型。
- **生理信号**：第 92、93、95 篇展示了从模型到临床试验再到基础模型的路径。
- **准备落地**：务必先读第 66、73、74 篇。

---

*最后更新：2026 年 12 月*
