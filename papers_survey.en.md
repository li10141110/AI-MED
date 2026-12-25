# AI in medicine: research paper survey (2017–2026)

[中文](./papers_survey.md) | **English**

> 122 papers for learners with a CV or NLP background and some knowledge of medical imaging and physiology. 🆕 marks papers added in the December 2026 update.

> Every paper has a link. Preprints are not peer reviewed, so check the original before quoting a number.

---

## Contents

1. [Medical imaging AI](#1-medical-imaging-ai)
2. [Clinical NLP and medical language models](#2-clinical-nlp-and-medical-language-models)
3. [Multimodal medical models](#3-multimodal-medical-models)
4. [Drug discovery and design](#4-drug-discovery-and-design)
5. [Genomics and precision medicine](#5-genomics-and-precision-medicine)
6. [Clinical decision support and EHR analysis](#6-clinical-decision-support-and-ehr-analysis)
7. [Surgical robotics and interventional AI](#7-surgical-robotics-and-interventional-ai)
8. [Digital pathology](#8-digital-pathology)
9. [Wearables and physiological signals](#9-wearables-and-physiological-signals)
10. [Medical agents and model evaluation](#10-medical-agents-and-model-evaluation)
11. [Federated learning and privacy](#11-federated-learning-and-privacy)
12. [Explainability and fairness](#12-explainability-and-fairness)
13. [Key reviews](#13-key-reviews)
14. [Key trends](#key-trends)
15. [Where to start for your background](#where-to-start-for-your-background)

---

## 1. Medical imaging AI

### 1. nnU-Net: a self-configuring method for deep learning-based biomedical image segmentation
- **Authors**: Isensee et al. (DKFZ)
- **Published**: [Nature Methods, 2021](https://doi.org/10.1038/s41592-020-01008-z)
- **What it does**: Configures preprocessing, architecture and post-processing automatically from dataset properties, reaching top results across many segmentation tasks without manual tuning.
- **Why it matters**: The baseline to run first in any medical segmentation project.

### 2. nnU-Net Revisited: A Call for Rigorous Validation in 3D Medical Image Segmentation 🆕
- **Authors**: Isensee et al. (DKFZ)
- **Published**: [MICCAI 2024](https://arxiv.org/abs/2404.09556)
- **What it does**: Re-compares CNN, Transformer and Mamba segmenters under fair settings and finds that many claims of beating nnU-Net do not hold up.
- **Why it matters**: Read it before trusting any new segmentation paper.

### 3. Swin UNETR: Swin Transformers for Semantic Segmentation of Brain Tumors in MRI Images
- **Authors**: Hatamizadeh et al. (NVIDIA)
- **Published**: [BrainLes / MICCAI Workshop, 2022](https://arxiv.org/abs/2201.01266)
- **What it does**: Pairs a Swin Transformer encoder with a CNN decoder for 3D brain tumor segmentation, with strong results on BraTS 2021.
- **Why it matters**: Ships with MONAI, so it is a practical entry point to Transformer segmentation.

### 4. Segment anything in medical images (MedSAM)
- **Authors**: Ma et al. (University of Toronto / UHN)
- **Published**: [Nature Communications, 2024](https://doi.org/10.1038/s41467-024-44824-z)
- **What it does**: Fine-tunes SAM on about 1.57 million image-mask pairs for box-prompted segmentation across many modalities.
- **Why it matters**: It needs a box prompt, so it suits assisted annotation more than fully automatic segmentation.

### 5. MedSAM2: Segment Anything in 3D Medical Images and Videos 🆕
- **Authors**: Ma et al. (University of Toronto / UHN)
- **Published**: [arXiv, 2025](https://arxiv.org/abs/2504.03600)
- **What it does**: Builds on SAM 2 to handle 3D scans and video, propagating masks across slices and frames.
- **Why it matters**: Cuts the slice-by-slice labeling work for 3D data.

### 6. VISTA3D: A Unified Segmentation Foundation Model For 3D Medical Imaging 🆕
- **Authors**: He et al. (NVIDIA)
- **Published**: [CVPR 2025](https://arxiv.org/abs/2406.05285)
- **What it does**: Unifies automatic segmentation and interactive correction in one 3D model, with zero-shot support for new classes.
- **Why it matters**: Part of the MONAI ecosystem, so it is easy to fine-tune.

### 7. TotalSegmentator: Robust Segmentation of 104 Anatomic Structures in CT Images 🆕
- **Authors**: Wasserthal et al. (University Hospital Basel)
- **Published**: [Radiology: Artificial Intelligence, 2023](https://doi.org/10.1148/ryai.230024)
- **What it does**: Open-source tool that segments 104 anatomical structures in a CT scan in one run.
- **Why it matters**: A ready-made preprocessing step for downstream work, with a 3D Slicer extension.

### 8. Merlin: a computed tomography vision–language foundation model and dataset 🆕
- **Authors**: Blankemeier, Kumar, ... Chaudhari (Stanford)
- **Published**: [Nature, 2026](https://doi.org/10.1038/s41586-026-10181-8)
- **What it does**: Trains a 3D vision-language model on abdominal CT, radiology reports and diagnosis codes. It predicted 692 diagnosis codes correctly about 81% of the time.
- **Why it matters**: It also generalized to chest CT, which was absent from training. A leading example of a 3D imaging foundation model.

### 9. A Vision-Language Foundation Model to Enhance Efficiency of Chest X-ray Interpretation (CheXagent)
- **Authors**: Chen et al. (Stanford)
- **Published**: [arXiv, 2024](https://arxiv.org/abs/2401.12208)
- **What it does**: A vision-language foundation model for chest X-rays, released with training data and a benchmark, and evaluated for its effect on report-writing efficiency.
- **Why it matters**: A good entry point if you know both CV and NLP.

### 10. Generating Radiology Reports via Memory-driven Transformer (R2Gen)
- **Authors**: Chen et al. (CUHK-Shenzhen and others)
- **Published**: [EMNLP 2020](https://arxiv.org/abs/2010.16056)
- **What it does**: Adds a relational memory module to the Transformer decoder to generate long radiology reports from chest X-rays.
- **Why it matters**: A classic open-source baseline for radiology report generation.

### 11. Construction of a Machine Learning Dataset through Collaboration: The RSNA 2019 Brain CT Hemorrhage Challenge
- **Authors**: Flanders et al. (RSNA / ASNR)
- **Published**: [Radiology: Artificial Intelligence, 2020](https://doi.org/10.1148/ryai.2020190211)
- **What it does**: Describes how the large head-CT dataset behind the RSNA intracranial hemorrhage challenge was assembled and labeled.
- **Why it matters**: The data are on Kaggle and make a good emergency-imaging classification exercise.

### 12. Large-scale pancreatic cancer detection via non-contrast CT and deep learning (PANDA)
- **Authors**: Cao et al. (Alibaba DAMO Academy, Shanghai Institution of Pancreatic Disease and others)
- **Published**: [Nature Medicine, 2023](https://doi.org/10.1038/s41591-023-02640-w)
- **What it does**: Detects pancreatic lesions from non-contrast CT alone. In real-world validation on 20,530 patients it reached 92.9% sensitivity and 99.9% specificity.
- **Why it matters**: Non-contrast CT is routine, which makes opportunistic screening plausible.

### 13. International evaluation of an AI system for breast cancer screening
- **Authors**: McKinney et al. (Google Health / DeepMind)
- **Published**: [Nature, 2020](https://doi.org/10.1038/s41586-019-1799-6)
- **What it does**: On retrospective data it cut false positives by 5.7% (US) and 1.2% (UK), and false negatives by 9.4% (US) and 2.7% (UK).
- **Why it matters**: Retrospective evidence. Read it alongside the randomized MASAI trial below.

### 14. MASAI trial: AI-supported mammography screening, interval cancer results 🆕
- **Authors**: Lund University and others
- **Published**: [The Lancet, 2026](https://doi.org/10.1016/S0140-6736(25)02464-X)
- **What it does**: Swedish randomized controlled trial. Interval cancers were 12% lower with AI support (1.55 vs 1.76 per 1,000 women), with no rise in false positives.
- **Why it matters**: Among the strongest clinical evidence for imaging AI so far.

### 15. A foundation model for generalizable disease detection from retinal images (RETFound) 🆕
- **Authors**: Zhou et al. (UCL / Moorfields Eye Hospital)
- **Published**: [Nature, 2023](https://doi.org/10.1038/s41586-023-06555-x)
- **What it does**: Self-supervised pretraining on 1.6 million retinal images, then adapted to eye disease and to systemic conditions such as heart failure and myocardial infarction.
- **Why it matters**: Weights are open, and it helps most when labels are scarce.

### 16. Health system learning enables generalist neuroimaging models 🆕
- **Authors**: Kondepudi et al. (University of Michigan)
- **Published**: [Nature Medicine, 2026](https://doi.org/10.1038/s41591-026-04497-1)
- **What it does**: Trains NeuroVFM on 5.24 million clinical MRI and CT volumes. It leads on tasks such as radiologic diagnosis and report generation, with fewer hallucinations and critical errors in reports.
- **Why it matters**: Shows what hospital data can add beyond public internet data.

---

## 2. Clinical NLP and medical language models

### 17. BioBERT: a pre-trained biomedical language representation model for biomedical text mining
- **Authors**: Lee et al. (Korea University / Clova AI)
- **Published**: [Bioinformatics, 2020](https://doi.org/10.1093/bioinformatics/btz682)
- **What it does**: Continues BERT pretraining on PubMed abstracts and PMC full text, improving NER, relation extraction and question answering.
- **Why it matters**: Small models like this remain useful for extraction and low-cost deployment.

### 18. Domain-Specific Language Model Pretraining for Biomedical Natural Language Processing (PubMedBERT)
- **Authors**: Gu et al. (Microsoft Research)
- **Published**: [ACM Transactions on Computing for Healthcare, 2021](https://arxiv.org/abs/2007.15779)
- **What it does**: Shows that pretraining from scratch on biomedical text beats continuing from a general model, and introduces the BLURB benchmark.
- **Why it matters**: A common default encoder for biomedical text.

### 19. Publicly Available Clinical BERT Embeddings (ClinicalBERT)
- **Authors**: Alsentzer et al. (MIT / Harvard)
- **Published**: [Clinical NLP Workshop, 2019](https://arxiv.org/abs/1904.03323)
- **What it does**: Trains and releases BERT models on MIMIC-III clinical notes.
- **Why it matters**: A starting point for working with real clinical notes.

### 20. MIMIC-IV, a freely accessible electronic health record dataset
- **Authors**: Johnson et al. (MIT)
- **Published**: [Scientific Data, 2023](https://doi.org/10.1038/s41597-022-01899-x)
- **What it does**: A public, de-identified hospital and ICU record database that underpins much of clinical NLP and EHR research.
- **Why it matters**: Access requires training and a data use agreement, so apply early.

### 21. Large language models encode clinical knowledge (Med-PaLM)
- **Authors**: Singhal, Azizi, Tu et al. (Google)
- **Published**: [Nature, 2023](https://doi.org/10.1038/s41586-023-06291-2)
- **What it does**: Introduces the MultiMedQA benchmark. Flan-PaLM reached 67.6% on MedQA, and instruction prompt tuning (Med-PaLM) improved answer quality.
- **Why it matters**: 67.6% is around passing level, and the paper itself notes the model still fell short of clinicians.

### 22. Toward expert-level medical question answering with large language models (Med-PaLM 2)
- **Authors**: Singhal et al. (Google)
- **Published**: [Nature Medicine, 2025](https://doi.org/10.1038/s41591-024-03423-7)
- **What it does**: Raises MedQA accuracy to 86.5% and tests answer quality with physician raters and adversarial questions.
- **Why it matters**: This is a text-only model. It does not handle images.

### 23. Capabilities of GPT-4 on Medical Challenge Problems
- **Authors**: Nori et al. (Microsoft / OpenAI)
- **Published**: [arXiv, 2023](https://arxiv.org/abs/2303.13375)
- **What it does**: Without medical-specific training, GPT-4 exceeded the USMLE passing score by more than 20 points.
- **Why it matters**: It opened the debate between general and medical-specific models.

### 24. Can Generalist Foundation Models Outcompete Special-Purpose Tuning? Case Study in Medicine (Medprompt) 🆕
- **Authors**: Nori et al. (Microsoft)
- **Published**: [arXiv, 2023](https://arxiv.org/abs/2311.16452)
- **What it does**: Uses prompting alone (dynamic few-shot, self-generated chain of thought, choice-shuffle ensembling) to push GPT-4 above 90% on MedQA.
- **Why it matters**: Try good prompting before you fine-tune.

### 25. Adapted large language models can outperform medical experts in clinical text summarization
- **Authors**: Van Veen et al. (Stanford)
- **Published**: [Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-02855-5)
- **What it does**: Across radiology reports, patient questions, progress notes and dialogue, summaries from adapted LLMs were mostly rated equal or superior to those of medical experts.
- **Why it matters**: Note summarization is one of the fastest routes to real use.

### 26. ChatDoctor: A Medical Chat Model Fine-Tuned on LLaMA Using Medical Domain Knowledge
- **Authors**: Li et al. (UT Southwestern and others)
- **Published**: [Cureus, 2023](https://arxiv.org/abs/2303.14070)
- **What it does**: Fine-tunes LLaMA on about 100,000 real patient-doctor dialogues and adds online and offline knowledge retrieval.
- **Why it matters**: Early open-source work. Good for learning the recipe, not as a current performance reference.

### 27. MedAlpaca: An Open-Source Collection of Medical Conversational AI Models and Training Data
- **Authors**: Han et al. (TUM / Charité and others)
- **Published**: [arXiv, 2023](https://arxiv.org/abs/2304.08247)
- **What it does**: Releases medical instruction datasets and LLaMA models fine-tuned on them.
- **Why it matters**: The datasets are now more useful than the models.

### 28. HuatuoGPT, towards Taming Language Model to Be a Doctor
- **Authors**: Zhang et al. (CUHK-Shenzhen)
- **Published**: [EMNLP Findings, 2023](https://arxiv.org/abs/2305.15075)
- **What it does**: Mixes data distilled from ChatGPT with real doctors' replies to train a Chinese medical dialogue model.
- **Why it matters**: A landmark Chinese medical LLM.

### 29. BianQue: Balancing the Questioning and Suggestion Ability of Health LLMs
- **Authors**: Chen et al. (South China University of Technology)
- **Published**: [arXiv, 2023](https://arxiv.org/abs/2310.15896)
- **What it does**: Uses multi-turn dialogue data to teach the model to ask follow-up questions rather than only give advice.
- **Why it matters**: Proactive questioning is central to medical dialogue.

### 30. HuatuoGPT-o1, Towards Medical Complex Reasoning with LLMs 🆕
- **Authors**: Chen et al. (CUHK-Shenzhen)
- **Published**: [ACL Findings, 2025](https://arxiv.org/abs/2412.18925)
- **What it does**: Builds verifiable medical problems, fine-tunes on reasoning traces, then improves further with reinforcement learning.
- **Why it matters**: Data, code and weights are open, so medical reasoning training can be reproduced.

### 31. Towards conversational diagnostic artificial intelligence (AMIE) 🆕
- **Authors**: Tu et al. (Google)
- **Published**: [Nature, 2025](https://doi.org/10.1038/s41586-025-08866-7)
- **What it does**: In a randomized, double-blind text consultation study of 159 scenarios, AMIE diagnosed more accurately than primary care physicians and was rated better by specialists on 30 of 32 axes.
- **Why it matters**: It used patient actors and text chat, which is not the same as a real clinic.

### 32. A prospective clinical feasibility study of a conversational diagnostic AI in an ambulatory primary care clinic 🆕
- **Authors**: Brodeur et al. (Google, Beth Israel Deaconess and others)
- **Published**: [arXiv, 2026](https://arxiv.org/abs/2603.08448)
- **What it does**: 100 real patients chatted with AMIE before their visit, and no safety intervention was needed. The differential contained the final diagnosis in 90% of cases, but physicians' plans were more practical and cost-effective.
- **Why it matters**: An important step from simulation to the clinic.

---

## 3. Multimodal medical models

### 33. Making the Most of Text Semantics to Improve Biomedical Vision–Language Processing (BioViL)
- **Authors**: Boecking et al. (Microsoft Research)
- **Published**: [ECCV 2022](https://arxiv.org/abs/2204.09817)
- **What it does**: Improves the radiology text encoder, trains it jointly with an image encoder, and releases the MS-CXR phrase-grounding dataset.
- **Why it matters**: Shows how much text modeling matters for image-text alignment.

### 34. BiomedCLIP: a multimodal biomedical foundation model pretrained from fifteen million scientific image-text pairs
- **Authors**: Zhang et al. (Microsoft Research)
- **Published**: [NEJM AI, 2025 (arXiv 2023)](https://arxiv.org/abs/2303.00915)
- **What it does**: Contrastive pretraining on the 15 million image-text pairs of PMC-15M, spanning many biomedical image types.
- **Why it matters**: Open weights make it a handy general feature extractor.

### 35. LLaVA-Med: Training a Large Language-and-Vision Assistant for Biomedicine in One Day
- **Authors**: Li et al. (Microsoft)
- **Published**: [NeurIPS 2023 Datasets and Benchmarks](https://arxiv.org/abs/2306.00890)
- **What it does**: Adapts LLaVA to biomedicine cheaply, using a subset of PMC-15M and instruction data generated by GPT-4.
- **Why it matters**: The best starter recipe for training your own medical multimodal assistant.

### 36. Med-Flamingo: a Multimodal Medical Few-shot Learner
- **Authors**: Moor et al. (Stanford)
- **Published**: [ML4H 2023](https://arxiv.org/abs/2307.15189)
- **What it does**: Continues pretraining from OpenFlamingo for few-shot medical visual question answering, with clinicians rating the output.
- **Why it matters**: Useful for understanding in-context learning in medicine.

### 37. Towards Generalist Foundation Model for Radiology by Leveraging Web-scale 2D&3D Medical Data (RadFM)
- **Authors**: Wu et al. (Shanghai Jiao Tong University / Shanghai AI Laboratory)
- **Published**: [Nature Communications, 2025 (arXiv 2023)](https://arxiv.org/abs/2308.02463)
- **What it does**: Builds MedMD, a large 2D and 3D radiology dataset, and trains a generative model that handles both.
- **Why it matters**: An early radiology model with native 3D input.

### 38. Qilin-Med-VL: Towards Chinese Large Vision-Language Model for General Healthcare
- **Authors**: Liu et al.
- **Published**: [arXiv, 2023](https://arxiv.org/abs/2310.17956)
- **What it does**: A Chinese medical vision-language model, released with the ChiMed-VL image-text dataset.
- **Why it matters**: Early work on Chinese medical multimodality.

### 39. A generalist vision–language foundation model for diverse biomedical tasks (BiomedGPT)
- **Authors**: Zhang et al. (Lehigh University and others)
- **Published**: [Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-03185-2)
- **What it does**: A lightweight open model that handles image classification, report generation, VQA and text summarization in one framework.
- **Why it matters**: Its small size suits teams with limited compute.

### 40. Hidden flaws behind expert-level accuracy of multimodal GPT-4 vision in medicine
- **Authors**: Jin et al. (NIH)
- **Published**: [npj Digital Medicine, 2024](https://doi.org/10.1038/s41746-024-01185-7)
- **What it does**: GPT-4V matched physicians on multiple-choice accuracy, yet often gave flawed image-reading rationales even when its answer was right.
- **Why it matters**: A reminder that a right answer is not proof of right reasoning.

### 41. Capabilities of Gemini Models in Medicine (Med-Gemini) 🆕
- **Authors**: Saab et al. (Google)
- **Published**: [arXiv, 2024](https://arxiv.org/abs/2404.18416)
- **What it does**: Adds medical fine-tuning and uncertainty-guided web search to Gemini, reaching 91.1% on MedQA and showing long-context and multimodal ability.
- **Why it matters**: The model is not open. Compare it with MedGemma below.

### 42. An open vision-language model for diverse medical applications (MedGemma) 🆕
- **Authors**: Sellergren et al. (Google)
- **Published**: [Nature Medicine, 2026](https://doi.org/10.1038/s41591-026-04626-w)
- **What it does**: Open-weight medical models built on Gemma 3. Over the base models, out-of-distribution medical image QA improved by 2.6–10% and chest X-ray finding classification by 15.5–18.1%. MedGemma 2 followed on 3 December 2026 ([announcement](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)).
- **Why it matters**: One of the best starting points today for local deployment and fine-tuning.

---

## 4. Drug discovery and design

### 43. Highly accurate protein structure prediction with AlphaFold (AlphaFold 2)
- **Authors**: Jumper et al. (DeepMind)
- **Published**: [Nature, 2021](https://doi.org/10.1038/s41586-021-03819-2)
- **What it does**: Predicted protein structures at near-experimental accuracy in CASP14.
- **Why it matters**: The work was recognized with the 2024 Nobel Prize in Chemistry.

### 44. Accurate structure prediction of biomolecular interactions with AlphaFold 3
- **Authors**: Abramson et al. (Google DeepMind / Isomorphic Labs)
- **Published**: [Nature, 2024](https://doi.org/10.1038/s41586-024-07487-w)
- **What it does**: Uses a diffusion model to predict complexes of proteins with nucleic acids, small molecules and ions.
- **Why it matters**: Code is available for non-commercial use. Check the license before commercial work.

### 45. Boltz-2: Towards Accurate and Efficient Binding Affinity Prediction 🆕
- **Authors**: Passaro et al. (MIT / Recursion)
- **Published**: [bioRxiv, 2025](https://pmc.ncbi.nlm.nih.gov/articles/PMC12262699/)
- **What it does**: Predicts complex structure and binding affinity together, approaching free-energy perturbation accuracy while running over 1,000 times faster.
- **Why it matters**: Open source under a permissive license that allows commercial use.

### 46. De novo design of protein structure and function with RFdiffusion 🆕
- **Authors**: Watson et al. (University of Washington)
- **Published**: [Nature, 2023](https://doi.org/10.1038/s41586-023-06415-8)
- **What it does**: Uses diffusion to design protein backbones, symmetric assemblies and binders from scratch, with experimental validation.
- **Why it matters**: A standard tool for protein design.

### 47. DiffDock: Diffusion Steps, Twists, and Turns for Molecular Docking
- **Authors**: Corso et al. (MIT)
- **Published**: [ICLR 2023](https://arxiv.org/abs/2210.01776)
- **What it does**: Treats docking as a generative problem, with diffusion over translations, rotations and torsions.
- **Why it matters**: Later studies found limited generalization to new targets, so pair it with physical-validity checks.

### 48. E(n) Equivariant Graph Neural Networks (EGNN)
- **Authors**: Satorras et al. (University of Amsterdam)
- **Published**: [ICML 2021](https://arxiv.org/abs/2102.09844)
- **What it does**: A simple equivariant graph network that models 3D symmetry without higher-order representations.
- **Why it matters**: The best first paper for 3D molecular modeling.

### 49. GemNet: Universal Directional Graph Neural Networks for Molecules
- **Authors**: Gasteiger et al. (TUM)
- **Published**: [NeurIPS 2021](https://arxiv.org/abs/2106.08903)
- **What it does**: Adds directional and dihedral information to message passing, improving energy and force prediction.
- **Why it matters**: Geared toward molecular simulation.

### 50. Reinvent 4: Modern AI–driven generative molecule design
- **Authors**: Loeffler et al. (AstraZeneca)
- **Published**: [Journal of Cheminformatics, 2024](https://doi.org/10.1186/s13321-024-00812-5)
- **What it does**: An industrial-grade open framework for de novo design, scaffold hopping, R-group replacement and reinforcement learning.
- **Why it matters**: Ready to use on real projects.

### 51. A generative AI-discovered TNIK inhibitor for idiopathic pulmonary fibrosis: a randomized phase 2a trial (rentosertib) 🆕
- **Authors**: Xu et al. (Insilico Medicine and others)
- **Published**: [Nature Medicine, 2025](https://doi.org/10.1038/s41591-025-03743-2)
- **What it does**: A 71-patient randomized trial. Forced vital capacity rose by a mean 98.4 mL on 60 mg once daily and fell by 20.3 mL on placebo. The drug was reported to have entered phase 3 in September 2026 ([news](https://www.news-medical.net/news/20260910/Generative-AI-driven-drug-Rentosertib-enters-Phase-III-trial-for-idiopathic-pulmonary-fibrosis.aspx)).
- **Why it matters**: The sample is small, so efficacy awaits phase 3. Formerly known as INS018_055.

### 52. Evolutionary-scale prediction of atomic-level protein structure with a language model (ESM-2 / ESMFold)
- **Authors**: Lin et al. (Meta AI)
- **Published**: [Science, 2023](https://doi.org/10.1126/science.ade2574)
- **What it does**: Protein language models of up to 15 billion parameters that predict structure quickly from a single sequence.
- **Why it matters**: ESM-2 embeddings are a common feature for downstream protein tasks.

### 53. Simulating 500 million years of evolution with a language model (ESM3)
- **Authors**: Hayes et al. (EvolutionaryScale)
- **Published**: [Science, 2025](https://doi.org/10.1126/science.ads0018)
- **What it does**: Models sequence, structure and function together, and generated a new fluorescent protein far from known ones.
- **Why it matters**: The training approach will feel familiar to NLP readers.

### 54. MoleculeNet: a benchmark for molecular machine learning
- **Authors**: Wu et al. (Stanford)
- **Published**: [Chemical Science, 2018](https://arxiv.org/abs/1703.00564)
- **What it does**: Collects many molecular property datasets under one evaluation protocol.
- **Why it matters**: Widely used, though the quality and splits of some datasets have been questioned.

### 55. Uni-Mol: A Universal 3D Molecular Representation Learning Framework
- **Authors**: Zhou et al. (DP Technology and others)
- **Published**: [ICLR 2023](https://github.com/deepmodeling/Uni-Mol)
- **What it does**: Pretrains on large sets of 3D molecular conformations and protein pockets for property prediction and docking.
- **Why it matters**: An open-source effort led by DP Technology in China.

### 56. Antigen-Specific Antibody Design and Optimization with Diffusion-Based Generative Models for Protein Structures (DiffAb)
- **Authors**: Luo et al. (Helixon and others)
- **Published**: [NeurIPS 2022](https://proceedings.neurips.cc/paper_files/paper/2022/hash/3fa7d76a0dc1179f1e98d1bc62403756-Abstract.html)
- **What it does**: Jointly generates antibody CDR sequence and structure for a given antigen.
- **Why it matters**: A common open baseline for antibody generation.

---

## 5. Genomics and precision medicine

### 57. Accurate proteome-wide missense variant effect prediction with AlphaMissense
- **Authors**: Cheng et al. (Google DeepMind)
- **Published**: [Science, 2023](https://doi.org/10.1126/science.adg7492)
- **What it does**: Scores 71 million possible missense variants and classifies 89% of them.
- **Why it matters**: Predictions are public and support variant interpretation, but are not diagnostic on their own.

### 58. Advancing regulatory variant effect prediction with AlphaGenome 🆕
- **Authors**: Avsec et al. (Google DeepMind)
- **Published**: [Nature, 2026](https://doi.org/10.1038/s41586-025-10014-0)
- **What it does**: Predicts many regulatory signals from long DNA sequence, and matched or beat the strongest external model in 25 of 26 variant-effect evaluations.
- **Why it matters**: It targets the hard problem of non-coding variants.

### 59. Genome modelling and design across all domains of life with Evo 2 🆕
- **Authors**: Arc Institute, Stanford, NVIDIA and others
- **Published**: [Nature, 2026](https://pubmed.ncbi.nlm.nih.gov/41781614/)
- **What it does**: A DNA language model trained on genomes from all domains of life, usable for variant-effect prediction and sequence generation.
- **Why it matters**: Model and code are open.

### 60. Transfer learning enables predictions in network biology (Geneformer)
- **Authors**: Theodoris et al. (Broad Institute / Dana-Farber)
- **Published**: [Nature, 2023](https://doi.org/10.1038/s41586-023-06139-9)
- **What it does**: Pretrained on about 30 million single-cell transcriptomes, then fine-tuned to downstream tasks with limited data.
- **Why it matters**: Demonstrates in-silico perturbation for finding therapeutic targets.

### 61. scGPT: toward building a foundation model for single-cell multi-omics using generative AI 🆕
- **Authors**: Cui et al. (University of Toronto)
- **Published**: [Nature Methods, 2024](https://doi.org/10.1038/s41592-024-02201-0)
- **What it does**: Generative pretraining on over 33 million cells for annotation, batch integration and perturbation prediction.
- **Why it matters**: Always compare it against simple linear baselines.

### 62. scBERT as a large-scale pretrained deep language model for cell type annotation of single-cell RNA-seq data
- **Authors**: Yang et al. (Tencent AI Lab and others)
- **Published**: [Nature Machine Intelligence, 2022](https://doi.org/10.1038/s42256-022-00534-z)
- **What it does**: Applies BERT-style pretraining to cell type annotation in single-cell expression data.
- **Why it matters**: An early case of moving NLP methods into omics.

### 63. Enhancing CRISPR-Cas9 gRNA efficiency prediction by data integration and deep learning (CRISPRon)
- **Authors**: Xiang et al. (Aarhus University / BGI and others)
- **Published**: [Nature Communications, 2021](https://doi.org/10.1038/s41467-021-23576-0)
- **What it does**: Integrates several data sources to predict on-target gRNA editing efficiency.
- **Why it matters**: Note that it predicts on-target efficiency, not off-target effects.

---

## 6. Clinical decision support and EHR analysis

### 64. The Artificial Intelligence Clinician learns optimal treatment strategies for sepsis in intensive care
- **Authors**: Komorowski et al. (Imperial College London)
- **Published**: [Nature Medicine, 2018](https://doi.org/10.1038/s41591-018-0213-5)
- **What it does**: Uses reinforcement learning on historical ICU data to learn fluid and vasopressor strategies for sepsis.
- **Why it matters**: The evaluation is offline and retrospective, not a validated treatment recommendation.

### 65. Prospective, multi-site study of patient outcomes after implementation of the TREWS machine learning-based early warning system for sepsis 🆕
- **Authors**: Adams et al. (Johns Hopkins)
- **Published**: [Nature Medicine, 2022](https://doi.org/10.1038/s41591-022-01894-0)
- **What it does**: Monitored 590,000 patients at five hospitals. In-hospital mortality was 18.7% lower in relative terms when the alert was confirmed within three hours.
- **Why it matters**: Prospective but not randomized. Read it with the next paper.

### 66. External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients 🆕
- **Authors**: Wong et al. (University of Michigan)
- **Published**: [JAMA Internal Medicine, 2021](https://doi.org/10.1001/jamainternmed.2021.2626)
- **What it does**: Independently tested the Epic Sepsis Model and found an AUC of only 0.63, with two-thirds of sepsis patients missed.
- **Why it matters**: The classic case for why external validation matters.

### 67. Early prediction of circulatory failure in the intensive care unit using machine learning
- **Authors**: Hyland et al. (ETH Zurich / Bern University Hospital)
- **Published**: [Nature Medicine, 2020](https://doi.org/10.1038/s41591-020-0789-4)
- **What it does**: Predicts circulatory failure ahead of time from high-resolution ICU time series, and releases the HiRID dataset.
- **Why it matters**: Good material for learning clinical time-series modeling.

### 68. Multitask learning and benchmarking with clinical time series data
- **Authors**: Harutyunyan et al. (USC)
- **Published**: [Scientific Data, 2019](https://doi.org/10.1038/s41597-019-0103-9)
- **What it does**: Defines four MIMIC-III benchmark tasks: mortality, decompensation, length of stay and phenotyping.
- **Why it matters**: Open code makes fair comparison easy.

### 69. Learning the natural history of human disease with generative transformers (Delphi-2M) 🆕
- **Authors**: Shmatko et al. (EMBL-EBI / DKFZ)
- **Published**: [Nature, 2025](https://doi.org/10.1038/s41586-025-09529-3)
- **What it does**: A GPT-style model of disease sequences that predicts risk for over 1,000 diseases, validated on 1.9 million Danish individuals.
- **Why it matters**: An elegant transfer of language modeling to health trajectories.

### 70. Generative Medical Event Models Improve with Scale 🆕
- **Authors**: Microsoft Research, Epic and others
- **Published**: [arXiv, 2025](https://arxiv.org/abs/2508.12104)
- **What it does**: Trains generative models on large-scale de-identified medical events from Epic Cosmos and studies how performance scales.
- **Why it matters**: The data are private, but the scaling behavior is worth knowing.

### 71. Deep learning improves prediction of drug–drug and drug–food interactions (DeepDDI)
- **Authors**: Ryu et al. (KAIST)
- **Published**: [PNAS, 2018](https://doi.org/10.1073/pnas.1803294115)
- **What it does**: Predicts 86 types of drug interaction from structure and reports them as readable sentences.
- **Why it matters**: A classic baseline for interaction prediction.

### 72. Large Language Model Influence on Diagnostic Reasoning: A Randomized Clinical Trial 🆕
- **Authors**: Goh et al. (Stanford and others)
- **Published**: [JAMA Network Open, 2024](https://doi.org/10.1001/jamanetworkopen.2024.40969)
- **What it does**: A trial with 50 physicians. Access to GPT-4 did not significantly improve diagnostic reasoning scores, although the model alone scored higher.
- **Why it matters**: Shows that human-AI collaboration itself has to be designed.

### 73. Automation Bias in Large Language Model–Assisted Diagnostic Reasoning among Physicians Trained in AI Literacy: A Randomized Clinical Trial 🆕
- **Authors**: Qazi et al. (LUMS and others)
- **Published**: [NEJM AI, 2026](https://doi.org/10.1056/AIoa2501001)
- **What it does**: A trial of 44 physicians trained in AI literacy. In the preprint, diagnostic reasoning scored 73.3% when the LLM gave some wrong advice, against 84.9% in the control group ([preprint](https://www.medrxiv.org/content/10.1101/2025.08.23.25334280)).
- **Why it matters**: Deployment plans should account for over-reliance on the model.

### 74. Generative AI-enabled clinical decision support system in primary care: a pragmatic, cluster-randomized trial 🆕
- **Authors**: Agweyu et al.
- **Published**: [Nature Medicine, 2026](https://doi.org/10.1038/s41591-026-04503-6)
- **What it does**: Covered 9,691 patients at 16 clinics in Kenya. Treatment failure within 14 days was 2.2% with the tool and 2.0% without (adjusted OR 0.77, 95% CI 0.55–1.08), not a significant difference.
- **Why it matters**: A reminder to separate better decisions from better patient outcomes.

---

## 7. Surgical robotics and interventional AI

### 75. Autonomous robotic laparoscopic surgery for intestinal anastomosis (STAR)
- **Authors**: Saeidi et al. (Johns Hopkins)
- **Published**: [Science Robotics, 2022](https://doi.org/10.1126/scirobotics.abj2908)
- **What it does**: Performed laparoscopic bowel anastomosis autonomously in live pigs, with more consistent suturing than expert manual and robot-assisted surgery.
- **Why it matters**: A milestone in autonomous soft-tissue surgery.

### 76. SRT-H: A hierarchical framework for autonomous surgery via language-conditioned imitation learning 🆕
- **Authors**: Kim et al. (Johns Hopkins / Stanford)
- **Published**: [Science Robotics, 2025](https://doi.org/10.1126/scirobotics.adt5254)
- **What it does**: A high-level policy issues language instructions and a low-level policy acts on them. It completed the clipping and cutting phase autonomously on eight ex vivo gallbladders with 100% success.
- **Why it matters**: A leading example of vision-language-action ideas in surgery.

### 77. Fully autonomous long-horizon robotic in vivo surgery enabled by structural priors and embodied foundation model (SharpSurg) 🆕
- **Authors**: Wei et al.
- **Published**: [arXiv, 2026](https://arxiv.org/abs/2612.09684)
- **What it does**: Completed a 25-subtask cholecystectomy in three live pigs. Of 41 anomalies, 36 were recovered autonomously and 5 were escalated to a surgeon.
- **Why it matters**: A preprint with a very small sample, not yet peer reviewed.

### 78. Rendezvous: Attention mechanisms for the recognition of surgical action triplets in endoscopic videos (CholecT50)
- **Authors**: Nwoye et al. (University of Strasbourg / IHU)
- **Published**: [Medical Image Analysis, 2022](https://doi.org/10.1016/j.media.2022.102433)
- **What it does**: Recognizes instrument-verb-target triplets in surgical video and introduces the CholecT50 dataset.
- **Why it matters**: A core benchmark for surgical video understanding.

### 79. Learning Multi-modal Representations by Watching Hundreds of Surgical Video Lectures (SurgVLP)
- **Authors**: Yuan et al. (University of Strasbourg / IHU)
- **Published**: [Medical Image Analysis, 2025 (arXiv 2023)](https://arxiv.org/abs/2307.15220)
- **What it does**: Pretrains on surgical lecture videos and their transcripts, reducing the need for manual labels.
- **Why it matters**: A good fit if you have worked on video understanding.

---

## 8. Digital pathology

### 80. Diagnostic Assessment of Deep Learning Algorithms for Detection of Lymph Node Metastases in Women With Breast Cancer (CAMELYON16)
- **Authors**: Ehteshami Bejnordi et al. (Radboud University)
- **Published**: [JAMA, 2017](https://doi.org/10.1001/jama.2017.14585)
- **What it does**: The best algorithms beat pathologists working under time constraints and matched an expert working without them.
- **Why it matters**: The public data are the usual entry point to whole-slide analysis.

### 81. Data-efficient and weakly supervised computational pathology on whole-slide images (CLAM)
- **Authors**: Lu et al. (Harvard / Brigham and Women's)
- **Published**: [Nature Biomedical Engineering, 2021](https://doi.org/10.1038/s41551-020-00682-w)
- **What it does**: Subtypes cancers from slide-level labels alone, using attention-based multiple instance learning.
- **Why it matters**: Its code is where most whole-slide projects begin.

### 82. Dual-stream Multiple Instance Learning Network for Whole Slide Image Classification with Self-supervised Contrastive Learning (DSMIL)
- **Authors**: Li et al. (University of Wisconsin-Madison)
- **Published**: [CVPR 2021](https://arxiv.org/abs/2011.08939)
- **What it does**: Combines self-supervised features with dual-stream aggregation over multiple scales.
- **Why it matters**: A common multiple instance learning baseline.

### 83. TransMIL: Transformer based Correlated Multiple Instance Learning for Whole Slide Image Classification
- **Authors**: Shao et al. (Tsinghua University)
- **Published**: [NeurIPS 2021](https://arxiv.org/abs/2106.00908)
- **What it does**: Uses a Transformer to model correlations between patches in a slide.
- **Why it matters**: Open-source work from Tsinghua.

### 84. Transformer-based unsupervised contrastive learning for histopathological image classification (CTransPath)
- **Authors**: Wang et al. (Sichuan University / Tencent AI Lab)
- **Published**: [Medical Image Analysis, 2022](https://doi.org/10.1016/j.media.2022.102559)
- **What it does**: An early public encoder pretrained with self-supervision on large-scale histology.
- **Why it matters**: A forerunner of pathology foundation models.

### 85. Scaling Self-Supervised Learning for Histopathology with Masked Image Modeling (Phikon)
- **Authors**: Filiot et al. (Owkin)
- **Published**: [medRxiv, 2023](https://www.medrxiv.org/content/10.1101/2023.07.21.23292757)
- **What it does**: Trains ViT encoders on TCGA with iBOT masked image modeling.
- **Why it matters**: Weights are public.

### 86. Towards a general-purpose foundation model for computational pathology (UNI)
- **Authors**: Chen et al. (Harvard / Mass General Brigham)
- **Published**: [Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-02857-3)
- **What it does**: Pretrained on over 100 million tiles from more than 100,000 slides and evaluated on 34 tasks.
- **Why it matters**: It is a pathology model and does not cover CT or MRI.

### 87. A visual-language foundation model for computational pathology (CONCH) 🆕
- **Authors**: Lu et al. (Harvard / Mass General Brigham)
- **Published**: [Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-02856-4)
- **What it does**: Trained on 1.17 million pathology image-caption pairs for zero-shot classification, retrieval and captioning.
- **Why it matters**: Complements UNI when a task involves text.

### 88. A foundation model for clinical-grade computational pathology and rare cancers detection (Virchow) 🆕
- **Authors**: Vorontsov et al. (Paige / Memorial Sloan Kettering)
- **Published**: [Nature Medicine, 2024](https://doi.org/10.1038/s41591-024-03141-0)
- **What it does**: Trained on about 1.5 million slides and reached a specimen-level AUC of 0.95 for pan-cancer detection.
- **Why it matters**: It also works on rare cancers.

### 89. A whole-slide foundation model for digital pathology from real-world data (Prov-GigaPath) 🆕
- **Authors**: Xu et al. (Microsoft / Providence / University of Washington)
- **Published**: [Nature, 2024](https://doi.org/10.1038/s41586-024-07441-w)
- **What it does**: Trained on 1.3 billion tiles from about 171,000 real-world slides, with modeling of whole-slide context.
- **Why it matters**: Open weights for slide-level research.

### 90. Rethinking foundation models in pathology 🆕
- **Authors**: Tizhoosh
- **Published**: [Nature Biomedical Engineering, 2026](https://doi.org/10.1038/s41551-026-01696-6)
- **What it does**: A perspective that takes a critical look at the direction of pathology foundation models.
- **Why it matters**: Read it next to the model papers above, so that benchmark scores are not the whole story.

---

## 9. Wearables and physiological signals

### 91. Large-Scale Assessment of a Smartwatch to Identify Atrial Fibrillation (Apple Heart Study)
- **Authors**: Perez et al. (Stanford)
- **Published**: [NEJM, 2019](https://doi.org/10.1056/NEJMoa1901183)
- **What it does**: Of 419,297 participants, 0.52% received an irregular pulse notification. Its positive predictive value for atrial fibrillation on simultaneous ECG was 0.84.
- **Why it matters**: The benchmark for large wearable studies, though it had no control group.

### 92. Screening for cardiac contractile dysfunction using an artificial intelligence–enabled electrocardiogram
- **Authors**: Attia et al. (Mayo Clinic)
- **Published**: [Nature Medicine, 2019](https://doi.org/10.1038/s41591-018-0240-2)
- **What it does**: Detects low ejection fraction from a standard 12-lead ECG with an AUC of 0.93.
- **Why it matters**: Shows that ECGs hold information people cannot see.

### 93. Artificial intelligence–enabled electrocardiograms for identification of patients with low ejection fraction: a pragmatic, randomized clinical trial (EAGLE) 🆕
- **Authors**: Yao et al. (Mayo Clinic)
- **Published**: [Nature Medicine, 2021](https://doi.org/10.1038/s41591-021-01335-4)
- **What it does**: Among about 22,600 adults, giving clinicians AI-ECG results increased new diagnoses of low ejection fraction within 90 days.
- **Why it matters**: Read it with the previous paper for the full path from model to randomized trial.

### 94. U-Sleep: resilient high-frequency sleep staging
- **Authors**: Perslev et al. (University of Copenhagen)
- **Published**: [npj Digital Medicine, 2021](https://doi.org/10.1038/s41746-021-00440-5)
- **What it does**: Trained on 15,660 participants from 16 studies, it stages sleep across devices and populations.
- **Why it matters**: An out-of-the-box sleep staging tool.

### 95. A multimodal sleep foundation model for disease prediction (SleepFM) 🆕
- **Authors**: Thapa et al. (Stanford)
- **Published**: [Nature Medicine, 2026](https://doi.org/10.1038/s41591-025-04133-4)
- **What it does**: Trained on 585,000 hours of polysomnography from about 65,000 people. From one night of sleep it reaches a C-index of at least 0.75 for 130 conditions, including 0.85 for dementia.
- **Why it matters**: The standout physiological-signal foundation model, and a good fit for a signal-processing background.

### 96. Pre-symptomatic detection of COVID-19 from smartwatch data
- **Authors**: Mishra et al. (Stanford)
- **Published**: [Nature Biomedical Engineering, 2020](https://doi.org/10.1038/s41551-020-00640-6)
- **What it does**: Of 32 infected people, 26 showed changes in heart rate, steps or sleep, some of them before symptoms began.
- **Why it matters**: A small sample, but it opened up wearable infection monitoring.

---

## 10. Medical agents and model evaluation

### 97. Sequential Diagnosis with Language Models (MAI-DxO) 🆕
- **Authors**: Nori et al. (Microsoft AI)
- **Published**: [arXiv, 2025](https://arxiv.org/abs/2506.22405)
- **What it does**: Turns difficult NEJM cases into step-by-step workups with test costs. Orchestrating several roles reached up to 85.5% accuracy, against 20% for the physicians tested.
- **Why it matters**: The physicians could not look anything up and the cases were unusually hard, so interpret the gap with care.

### 98. An agentic system for rare disease diagnosis with traceable reasoning (DeepRare) 🆕
- **Authors**: Zhao et al. (Shanghai Jiao Tong University and others)
- **Published**: [Nature, 2026](https://doi.org/10.1038/s41586-025-10097-9)
- **What it does**: Combines agents with tools and literature search. On 168 multimodal cases its top suggestion was right 69.1% of the time, against 55.9% for Exomiser. Experts agreed with 95.4% of its reasoning chains.
- **Why it matters**: Leading agent work from China, with open code.

### 99. A reasoning large language model for rare-disease diagnosis: a randomized AI physician-assistance trial 🆕
- **Authors**: Chen et al. (corresponding author Tien Yin Wong)
- **Published**: [Nature Medicine, 2026](https://doi.org/10.1038/s41591-026-04765-0)
- **What it does**: Tests in a randomized trial whether a reasoning LLM helps physicians diagnose rare diseases.
- **Why it matters**: Published online on 9 December 2026. See the paper for its results.

### 100. MedAgentBench: A Realistic Virtual EHR Environment to Benchmark Medical LLM Agents 🆕
- **Authors**: Jiang et al. (Stanford)
- **Published**: [NEJM AI, 2025 (arXiv)](https://arxiv.org/abs/2501.14654)
- **What it does**: Tests agents on physician-written clinical tasks inside a virtual, FHIR-compliant record system.
- **Why it matters**: Start here if you want to build EHR agents.

### 101. HealthAgentBench: A Unified Benchmark Suite of Realistic Agentic Healthcare Environments 🆕
- **Authors**: Liu et al. (Microsoft Research)
- **Published**: [arXiv, 2026](https://arxiv.org/abs/2606.31179)
- **What it does**: Covers 54 agentic tasks in seven categories. The best agent succeeded only about 42% of the time, with imaging tasks the main bottleneck.
- **Why it matters**: A clear picture of where agents still fail.

### 102. HealthBench: Evaluating Large Language Models Towards Improved Human Health 🆕
- **Authors**: Arora et al. (OpenAI)
- **Published**: [arXiv, 2025](https://arxiv.org/abs/2505.08775)
- **What it does**: Built with 262 physicians, it scores open-ended health answers on 5,000 conversations with per-item rubrics.
- **Why it matters**: Closer to real use than multiple choice.

### 103. HealthBench Professional: Evaluating Large Language Models on Real Clinician Chats 🆕
- **Authors**: Soskin Hicks et al. (OpenAI)
- **Published**: [arXiv, 2026](https://arxiv.org/abs/2604.27470)
- **What it does**: 525 tasks from real clinician chats. The best system scored 59.0 and physician-written answers scored 43.7.
- **Why it matters**: It comes from a model vendor, so weigh it alongside independent evaluations.

### 104. Holistic evaluation of large language models for medical tasks with MedHELM 🆕
- **Authors**: Bedi et al. (Stanford)
- **Published**: [arXiv, 2025](https://arxiv.org/abs/2505.23802)
- **What it does**: Uses a clinician-validated task taxonomy covering decision support, note generation, patient communication, research and administration.
- **Why it matters**: The leaderboard is at [medhelm.org](https://medhelm.org/).

---

## 11. Federated learning and privacy

### 105. NVIDIA FLARE: Federated Learning from Simulation to Real-World
- **Authors**: Roth et al. (NVIDIA)
- **Published**: [arXiv, 2022](https://arxiv.org/abs/2210.13291)
- **What it does**: An open-source federated learning SDK that moves from local simulation to multi-site deployment.
- **Why it matters**: Integrates well with MONAI.

### 106. Flower: A Friendly Federated Learning Research Framework
- **Authors**: Beutel et al. (University of Cambridge and others)
- **Published**: [arXiv, 2020](https://arxiv.org/abs/2007.14390)
- **What it does**: A framework-agnostic federated learning library suited to experiments with many clients.
- **Why it matters**: Quicker to pick up for algorithm research.

### 107. Federated learning for predicting clinical outcomes in patients with COVID-19 (EXAM)
- **Authors**: Dayan et al. (Mass General Brigham / NVIDIA and others)
- **Published**: [Nature Medicine, 2021](https://doi.org/10.1038/s41591-021-01506-3)
- **What it does**: Twenty institutions jointly trained a model of oxygen needs. Average AUC improved by 16% over models trained at single sites.
- **Why it matters**: Strong proof that multi-site federated learning works in practice.

### 108. Federated learning enables big data for rare cancer boundary detection (FeTS)
- **Authors**: Pati et al. (University of Pennsylvania and others)
- **Published**: [Nature Communications, 2022](https://doi.org/10.1038/s41467-022-33407-5)
- **What it does**: Covered 71 sites and 6,314 glioblastoma patients, the largest medical federated study at the time.
- **Why it matters**: Rare diseases have scattered data, which suits federated learning well.

---

## 12. Explainability and fairness

### 109. Grad-CAM: Visual Explanations from Deep Networks via Gradient-based Localization
- **Authors**: Selvaraju et al. (Georgia Tech)
- **Published**: [ICCV 2017](https://arxiv.org/abs/1610.02391)
- **What it does**: Uses gradients to produce heatmaps of the image regions a model relied on.
- **Why it matters**: Heatmaps can mislead and are not proof that a model is right.

### 110. Concept Bottleneck Models
- **Authors**: Koh et al. (Stanford)
- **Published**: [ICML 2020](https://arxiv.org/abs/2007.04612)
- **What it does**: Predicts human-readable concepts first and then the label, so a user can correct the intermediate concepts.
- **Why it matters**: The paper includes a knee X-ray case that mirrors clinical reasoning.

### 111. Dissecting racial bias in an algorithm used to manage the health of populations
- **Authors**: Obermeyer et al. (UC Berkeley)
- **Published**: [Science, 2019](https://doi.org/10.1126/science.aax2342)
- **What it does**: Using cost as a proxy for need systematically underestimated the needs of Black patients. Correcting it would raise their share of extra help from 17.7% to 46.5%.
- **Why it matters**: The lesson is that a poorly chosen label creates bias.

### 112. AI recognition of patient race in medical imaging: a modelling study 🆕
- **Authors**: Gichoya et al. (Emory University and others)
- **Published**: [The Lancet Digital Health, 2022](https://doi.org/10.1016/S2589-7500(22)00063-2)
- **What it does**: Models can identify self-reported race from several imaging types, which human experts cannot do.
- **Why it matters**: Imaging models may quietly rely on sensitive attributes.

### 113. Underdiagnosis bias of artificial intelligence algorithms applied to chest radiographs in under-served patient populations 🆕
- **Authors**: Seyyed-Kalantari et al. (University of Toronto / MIT)
- **Published**: [Nature Medicine, 2021](https://doi.org/10.1038/s41591-021-01595-0)
- **What it does**: Chest X-ray models under-diagnosed female, younger, Black and Hispanic patients and those on low-income insurance more often.
- **Why it matters**: Report performance by subgroup before going live.

### 114. Uncertainty-aware deep learning in healthcare: A scoping review
- **Authors**: Loftus et al.
- **Published**: [PLOS Digital Health, 2022](https://pmc.ncbi.nlm.nih.gov/articles/PMC9802673/)
- **What it does**: Maps the uncertainty estimation methods used in healthcare deep learning.
- **Why it matters**: Letting a model say it is unsure is key to clinical use.

---

## 13. Key reviews

### 115. High-performance medicine: the convergence of human and artificial intelligence
- **Authors**: Topol (Scripps Research)
- **Published**: [Nature Medicine, 2019](https://doi.org/10.1038/s41591-018-0300-7)
- **What it does**: The classic overview of clinical AI.
- **Why it matters**: Read it first for the big picture.

### 116. AI in health and medicine 🆕
- **Authors**: Rajpurkar, Chen, Banerjee, Topol
- **Published**: [Nature Medicine, 2022](https://doi.org/10.1038/s41591-021-01614-0)
- **What it does**: Summarizes progress, opportunities and challenges in medical AI.
- **Why it matters**: Effectively an update of the previous one.

### 117. Foundation models for generalist medical artificial intelligence
- **Authors**: Moor et al. (Stanford and others)
- **Published**: [Nature, 2023](https://doi.org/10.1038/s41586-023-05881-4)
- **What it does**: Sets out the concept of generalist medical AI (GMAI).
- **Why it matters**: Essential for understanding medical foundation models.

### 118. Large language models in medicine
- **Authors**: Thirunavukarasu et al.
- **Published**: [Nature Medicine, 2023](https://doi.org/10.1038/s41591-023-02448-8)
- **What it does**: Covers how LLMs work, their clinical uses and their limits.
- **Why it matters**: Good to share with non-technical collaborators.

### 119. A Review of Deep Learning in Medical Imaging: Imaging Traits, Technology Trends, Case Studies With Progress Highlights, and Future Promises
- **Authors**: Zhou et al.
- **Published**: [Proceedings of the IEEE, 2021](https://doi.org/10.1109/JPROC.2021.3054390)
- **What it does**: Reviews deep learning in medical imaging, starting from what makes the images distinctive.
- **Why it matters**: The first choice for CV readers.

### 120. Applications of machine learning in drug discovery and development
- **Authors**: Vamathevan et al.
- **Published**: [Nature Reviews Drug Discovery, 2019](https://doi.org/10.1038/s41573-019-0024-5)
- **What it does**: Covers machine learning from target to clinic.
- **Why it matters**: It predates recent advances, so pair it with Section 4.

### 121. Deep learning: new computational modelling techniques for genomics
- **Authors**: Eraslan et al.
- **Published**: [Nature Reviews Genetics, 2019](https://doi.org/10.1038/s41576-019-0122-6)
- **What it does**: An introduction to deep learning for genomics.
- **Why it matters**: Accessible without a biology background.

### 122. Ethical Machine Learning in Healthcare
- **Authors**: Chen et al.
- **Published**: [Annual Review of Biomedical Data Science, 2021](https://doi.org/10.1146/annurev-biodatasci-092820-114757)
- **What it does**: Walks through ethical issues at each stage of model development.
- **Why it matters**: Works well as a project checklist.

---

## Key trends

1. **More randomized trials.** MASAI showed fewer interval cancers with AI, while the Kenyan primary care trial found no significant gain in patient outcomes. Judge each use on its own evidence.
2. **From question answering to agents.** Evaluation is moving from multiple choice to multi-step clinical tasks, where the best agent on HealthAgentBench succeeds about 42% of the time.
3. **Open models are now practical.** Open weights such as MedGemma, RETFound and Prov-GigaPath let small teams fine-tune locally.
4. **Health-system data is an edge.** Merlin, NeuroVFM and SleepFM all rely on large clinical datasets rather than web data.
5. **AI-designed drugs reach late-stage trials.** Rentosertib finished phase 2a and entered phase 3, though efficacy is not yet proven.
6. **Regulation is shifting.** The US FDA updated its clinical decision support guidance in January 2026 ([analysis](https://www.orrick.com/en/insights/2026/01/fda-eases-oversight-for-ai-enabled-clinical-decision-support-software-and-wearables)) and maintains a [list of AI-enabled devices](https://www.fda.gov/medical-devices/digital-health-center-excellence/artificial-intelligence-enabled-medical-devices).

---

## Where to start for your background

- **CV background:** start with papers 1, 2 and 8, then move to digital pathology.
- **NLP background:** start with papers 20, 25 and 30, then move to agents and evaluation.
- **Both:** try fine-tuning a multimodal model, starting from papers 35 and 42.
- **Physiological signals:** papers 92, 93 and 95 go from a model to a clinical trial to a foundation model.
- **Planning to deploy:** read papers 66, 73 and 74 first.

---

*Last updated: December 2026*
