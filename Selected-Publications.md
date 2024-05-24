# Table of Contents
- [Survey Papers](#survey-papers)
- [Tool & Resource Papers](#tool--resource-papers)
- [Research Papers](#research-papers)
  - [Knowledge Graphs](#knowledge-graphs)
    - [Extraction & KG Construction](#extraction--kg-construction)
    - [Representation & KG Embedding](#representation--kg-embedding)
    - [Reasoning & KG Pretrainig](#reasoning--kg-pretraining)
    - [KG-augmented Deep Models](#kg-augmented-deep-models)
    - [Multi-Modal Knowledge Graphs](#multi-modal-knowledge-graphs)
  - [Large Language Models](#large-language-models)
    - [Prompt Learning & Instruction-tuning](#prompt-learning--instruction-tuning)
    - [Model/Knowledge Editing with LLM](#modelknowledge-editing-with-llm)
    - [Hallucination Detection and Mitigation](#hallucination-detection-and-mitigation)
    - [Knowledge Augmentation in LLM](#knowledge-augmentation-in-llm)
    - [Structure Knowledge Pretraining](#structure-knowledge-pretraining)  
    - [Tools and AI Agents](#tools-and-AI-Agents)
  - [AI for Sciences](#ai-for-sciences)
    - [AI for Molecular](#ai-for-molecular)
    - [AI for Protein](#ai-for-protein)
    - [AI for Cell](#ai-for-cell)
    - [AI for Materials](#ai-for-materials)
  - [Other Application Papers](#other-application-papers)

## Survey Papers 
* Jiaoyan Chen, Yuxia Geng, Zhuo Chen, Jeff Z. Pan, Yuan He, Wen Zhang, Ian Horrocks and Huajun Chen*. [Zero-shot and Few-shot Learning with Knowledge Graphs: A Comprehensive Survey](https://ieeexplore.ieee.org/abstract/document/10144560). **Proceedings of the IEEE**. 2023. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Shuofei Qiao, Yixin Ou, Ningyu Zhang, Xiang Chen, Yunzhi Yao, Shumin Deng, Chuanqi Tan, Fei Huang, Huajun Chen*. [Reasoning with Language Model Prompting: A Survey](https://arxiv.org/abs/2212.09597). **Annual Meeting of the Association for Computational Linguistics(ACL)**. 2023. <br>
[`arxiv`](#) | [`Code`](https://github.com/zjunlp/Prompt4ReasoningPapers) | [`Model`](#)
* Mingyang Chen, Wen Zhang, Yuxia Geng, Zezhong Xu, Jeff Z. Pan, Huajun Chen*. [Generalizing to Unseen Elements: A Survey on Knowledge Extrapolation for Knowledge Graphs](https://arxiv.org/abs/2302.01859). **International Joint Conference on Artificial Intelligence(IJCAI)**. 2023. <br>
[`arxiv`](#) | [`Code`](https://github.com/zjunlp/Prompt4ReasoningPapers) | [`Model`](#)
* Hongbin Ye, Ningyu Zhang, Hui Chen and Huajun Chen*. Generative Knowledge Graph Construction: A Review. EMNLP2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Jiaoyan Chen，Yuxia Geng，Zhuo Chen，Ian Horrocks，Jeff Z. Pan and Huajun Chen*. Knowledge-aware Zero-Shot Learning: Survey and Perspective. IJCAI2021 Survey Track. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#) <br>

[🔝](#)

## Tool & Resource Papers
* Zhang, Ningyu, Xin Xu, Li Tao, Haiyang Yu, Hongbin Ye, Xin Xie, Xiang Chen, Zhoubo Li, Lei Li, Xiaozhuan Liang, Yunzhi Yao, Shumin Deng, Zhenru Zhang, Chuanqi Tan, Fei Huang, Guozhou Zheng and Huajun Chen. “DeepKE: A Deep Learning Based Knowledge Extraction Toolkit for Knowledge Base Population.” Conference on Empirical Methods in Natural Language Processing (2022). <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Wen Zhang, Xiangnan Chen, Zhen Yao, Mingyang Chen,  Zonggang Yuan, Feiyu Xiong and   Huajun Chen*. NeuralKG: An Open Source Library for Diverse Representation Learning of Knowledge Graphs. SIGIR2022 <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Wen Zhang, Zhen Yao, Mingyang Chen, Zhiwei Huang, Huajun Chen*.  NeuralKG-ind: A Python Library for Inductive Knowledge Graph Representation Learning. SIGIR2023.<br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

[🔝](#)

## Research Papers
### Knowledge Graphs
#### Extraction & KG Construction
* Hongbin Ye, Honghao Gui, Xin Xu, Huajun Chen, Ningyu Zhang*. [Schema-adaptable Knowledge Graph Construction](https://arxiv.org/abs/2305.08703). EMNLP 2023 Finding. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yunzhi Yao, Shengyu Mao, Xiang Chen, Shumin Deng, Ningyu Zhang, Xi Chen and Huajun Chen*. [Schema-aware Reference as Prompt Improves Data-Efficient Knowledge Graph Construction](https://arxiv.org/abs/2210.10709). **Special Interest Group on Information Retrieval (SIGIR)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xiang Chen, Lei Li, Shuofei Qiao, Ningyu Zhang, Chuanqi Tan, Yong Jiang, Fei Huang, Huajun Chen*. [One Model for All Domains: Collaborative Domain-Prefix Tuning for Cross-Domain NER](https://arxiv.org/pdf/2301.10410.pdf). IJCAI2023. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Ningyu Zhang, Lei Li, Xiang Chen, Xiaozhuan Liang, Shumin Deng, Huajun Chen*. [Multimodal Analogical Reasoning over Knowledge Graphs](https://arxiv.org/abs/2210.00312). ICLR 2023. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xin Xu, Xiang Chen, Ningyu Zhang, Xin Xie, Xi Chen, Huajun Chen*. [Towards Realistic Low-resource Relation Extraction: A Benchmark with Empirical Baseline Study](https://arxiv.org/abs/2210.10678). EMNLP 2022 Findings. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xiaozhuan Liang, Ningyu Zhang, Siyuan Cheng, Zhenru Zhang, Chuanqi Tan, Huajun Chen*. [Contrastive Demonstration Tuning for Pre-trained Language Models](https://arxiv.org/abs/2204.04392). EMNLP 2023 Findings. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Hongbin Ye, Ningyu Zhang, Zhen Bi, Shumin Deng, Fei Huang, Huajun Chen*. Learning to Ask for Data-Efficient Event Argument Extraction. AAAI2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xiang Chen, Lei Li, Ningyu Zhang, Xiaozhuan Liang, Shumin Deng, Chuanqi Tan, Fei Huang, Luo Si, Huajun Chen*. [Decoupling Knowledge from Memorization: Retrieval-augmented Prompt Learning](https://proceedings.neurips.cc/paper_files/paper/2022/hash/97011c648eda678424f9292dadeae72e-Abstract-Conference.html). Neurips 2022 (Spotlight). <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xiang Chen, Ningyu Zhang, Lei Li, Shumin Deng, Chuanqi Tan, Changliang Xu, Fei Huang, Luo Si, Huajun Chen*. [Hybrid Transformer with Multi-level Fusion for Multimodal Knowledge Graph Completion](https://dl.acm.org/doi/abs/10.1145/3477495.3531992). <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xiang Chen, Lei Li, Ningyu Zhang, Chuanqi Tan, Fei Huang, Luo Si, Huajun Chen*. [Relation Extraction as Open-book Examination: Retrieval-enhanced Prompt Tuning](https://dl.acm.org/doi/abs/10.1145/3477495.3531746). <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Ningyu Zhang, Luoqiu Li, Xiang Chen, Shumin Deng, Zhen Bi, Chuanqi Tan, Fei Huang, Huajun Chen*. [Differentiable Prompt Makes Pre-trained Language Models Better Few-shot Learners](https://arxiv.org/abs/2108.13161). <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xiang Chen, Ningyu Zhang, Xin Xie, Shumin Deng, Yunzhi Yao, Chuanqi Tan, Fei Huang, Luo Si and Huajun Chen*.[KnowPrompt: Knowledge-aware Prompt-tuning with Synergistic Optimization for Relation Extraction](https://dl.acm.org/doi/abs/10.1145/3485447.3511998). TheWebConference. WWW2022.<br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Luoqiu Li, Xiang Chen, Ningyu Zhang, and Huajun Chen*. [On Robustness and Bias Analysis of BERT-based Relation Extraction](https://link.springer.com/chapter/10.1007/978-981-16-6471-7_4). CCKS2021.  (Best Paper Award) <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Shumin Deng, Ningyu Zhang, Fei Huang and Huajun Chen*.  [Low-resource extraction with knowledge-aware pairwise prototype learning](https://www.sciencedirect.com/science/article/pii/S0950705121008467). Knowledge-Based Systems. 2021.<br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Ningyu Zhang, Shumin Deng, Wei Zhang,Huajun Chen*. [Robust Triple Extraction with Cascade Bidirectional Capsule Network](https://www.sciencedirect.com/science/article/pii/S095741742101174X). Expert Systems With Applications <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Ningyu Zhang, Hongbin Ye, Shumin Deng,Huajun Chen*. [Contrastive Information Extraction with Generative Transformer](https://ieeexplore.ieee.org/abstract/document/9537684/). IEEE/ACM Transactions on Audio, Speech and Language Processing. 2021<br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Dongfang Lou, Zhilin Liao, Ningyu Zhang and Huajun Chen*. [MLBiNet: A Cross-Sentence Collective Event Detection Network](https://arxiv.org/abs/2105.09458). ACL2021 main conference. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Hengyi Zheng, Rui Wen, Xi Chen, Yifan Yang, Yunyan Zhang, Ziheng Zhang, Ningyu Zhang, Bin Qin, Ming Xu, Yefeng Zheng*. [PRGC: Potential Relation and Global Correspondence Based Joint Relational Triple Extraction](https://arxiv.org/abs/2106.09895). ACL2021 main conference. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#) 
* Ningyu Zhang, Shumin Deng, Xu Cheng, Xi Chen, Yichi Zhang, Wei Zhang, Huajun Chen*. [Drop Redundant, Shrink Irrelevant: Selective Knowledge Injection for Language Pretraining](https://www.ijcai.org/proceedings/2021/0552.pdf).  IJCAI2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xiang Chen, Ningyu Zhang, Huajun Chen*.  [Document-level Relation Extraction as Semantic Segmentation](https://arxiv.org/abs/2106.03618). IJCAI2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Hongbin Ye, Ningyu Zhang, Fei Huang, Huajun Chen*. [Contrastive Triple Extraction with Generative Transformer](https://ojs.aaai.org/index.php/AAAI/article/view/17677). AAAI2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zhiquan Ye, Yuxia Geng, Jiaoyan Chen, Jinmin Chen, Huajun Chen*.  [Zero-shot text classification via reinforced self-training](https://aclanthology.org/2020.acl-main.272/). ACL2021 main conference. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

[🔝](#)
#### Representation & KG Embedding
* Lingbing Guo, Weiqing Wang, Zhuo Chen, Ningyu Zhang, Zequn Sun, Yixuan Lai, Qiang Zhang, Huajun Chen. [Newton-Cotes Graph Neural Networks: On the Time Evolution of Dynamic Systems](https://arxiv.org/abs/2305.14642). 37th Conference on Neural Information Processing Systems. NeurIPS2023. <br> 
[`arxiv`](https://arxiv.org/abs/2305.14642) | [`Code`]() | [`Model`]()
* Zhuo Chen, Jiaoyan Chen, Wen Zhang*, Lingbing Guo, Yin Fang, Yufeng Huang, Yichi Zhang, Yuxia Geng, Jeff Z. Pan, Wenting Song and Huajun Chen. MEAformer: Multi-modal Entity Alignment Transformer for Meta Modality Hybrid. 31th ACM International Conference on Multimedia. ACMMM2023. <br> 
[`arxiv`](https://arxiv.org/abs/2212.14454) | [`Code`](https://github.com/zjukg/MEAformer) | [`Model`](https://github.com/zjukg/MEAformer)
* Zhuo Chen, Lingbing Guo, Yin Fang, Yichi Zhang, Jiaoyan Chen, Jeff Z. Pan, Yangning Li, Huajun Chen and Wen Zhang*. Rethinking Uncertainly Missing and Ambiguous Visual Modality in Multi-Modal Entity Alignment. 22th International Semantic Web Conference. ISWC2023. <br> 
[`arxiv`](https://arxiv.org/abs/2307.16210) | [`Code`](https://github.com/zjukg/UMAEA) | [`Model`](https://github.com/zjukg/UMAEA)
* Long Jin, Zhen Yao, Mingyang Chen, Huajun Chen and Wen Zhang*. A Comprehensive Study on Knowledge Graph Embedding over Relational Patterns Based on Rule Learning. 22th International Semantic Web Conference. ISWC2023. <br> 
[`arxiv`](https://arxiv.org/abs/2308.07889) | [`Code`](https://github.com/zjukg/Comprehensive-Study-over-Relational-Patterns) | [`Model`](https://github.com/zjukg/Comprehensive-Study-over-Relational-Patterns)
* Mingyang Chen,Wen Zhang,Zhen Yao, Yushan Zhu, Yang Gao,Jeff Z. Pan,Huajun Chen*. [Entity-Agnostic Representation Learning for Parameter-Efficient Knowledge Graph Embedding](https://arxiv.org/abs/2302.01849). **Thirty-Seventh AAAI Conference on Artificial Intelligence(AAAI)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zhen Yao，Wen Zhang，Mingyang Chen,Yufeng Huang,Yi Yang,Huajun Chen. [Analogical Inference Enhanced Knowledge Graph Embedding](https://arxiv.org/abs/2301.00982).  **Thirty-Seventh AAAI Conference on Artificial Intelligence(AAAI)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Mingyang Chen, Wen Zhang, Zonggang Yuan, Yantao Jia, Huajun Chen*. Federated Knowledge Graph Completion via Embedding-Contrastive Learning. Knowledge-Based Systems. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Lingbing Guo，Zequn Sun，Mingyang Chen，Wei Hu，Qiang Zhang，Huajun Chen*. Understanding and Improving Knowledge Graph Embedding for Entity Alignment. International Conference on Machine Learning (ICML2022) <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Lingbing Guo, Yuqiang Han, Qiang Zhang,  Huajun Chen*. Deep Reinforcement Learning for Entity Alignment. ACL2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Mingyang Chen, Wen Zhang, Yushan Zhu, Hongting Zhou, Zonggang Yuan, Changliang Xu and Huajun Chen*. Meta-Knowledge Transfer for Inductive Knowledge Graph Embedding.  SIGIR2022 <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Mingyang Chen, Wen Zhang, Zonggang Yuan, Yantao Jia, and Huajun Chen*. FedE: Embedding Knowledge Graphs in Federated Setting.  The 10th International Joint Conference on Knowledge Graphs. IJCKG2021. (Best Paper Award)<br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

[🔝](#)
#### Reasoning & KG Pretrainig
* Zezhong Xu, Wen Zhang, Peng Ye, Hui Chen, Huajun Chen*. [Neural-Symbolic Entangled Framework for Complex Query Answering](https://arxiv.org/abs/2209.08779). **Thirty-Sixth Conference on Neural Information Processing Systems(NeurIPS)**. 2023. <br> 
[`arxiv`](https://arxiv.org/abs/2209.08779) | [`Code`](https://github.com/zjukg/ENeSy) | [`Model`](#)
* Ningyu Zhang, Lei Li, Xiang Chen, Xiaozhuan Liang, Shumin Deng, Huajun Chen*. [Multimodal Analogical Reasoning over Knowledge Graphs](https://arxiv.org/abs/2210.00312). **International Conference on Learning Representations(ICLR)**. 2023. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zhen Yao，Wen Zhang，Mingyang Chen,Yufeng Huang,Yi Yang,Huajun Chen. [Analogical Inference Enhanced Knowledge Graph Embedding](https://arxiv.org/abs/2301.00982).  **Thirty-Seventh AAAI Conference on Artificial Intelligence(AAAI)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yuxia Geng,Jiaoyan Chen,Wen Zhang,Jeff Z. Pan, Mingyang Chen,Song Jiang, Huajun Chen*. [Relational Message Passing for Fully Inductive Knowledge Graph Completion](https://arxiv.org/abs/2210.03994). **International Conference On Data Engineering(ICDE)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zhuo Chen, Wen Zhang, Yufeng Huang, Mingyang Chen, Yuxia Geng, Hongtao Yu, Zhen Bi, Yichi Zhang, Zhen Yao, Wenting Song, Xinliang Wu, Yi Yang, Song Jiang, Zhaoyang Lian, Yingying Li, Huajun Chen. Tele-Knowledge Pre-training for Fault Analysis. 39th International Conference on Data Engineering. ICDE2023.  <br>
[`arxiv`](https://arxiv.org/abs/2210.11298) | [`Code`](https://github.com/hackerchenzhuo/KTeleBERT) | [`Model`](https://github.com/hackerchenzhuo/KTeleBERT)
* Wen Zhang, Yushan Zhu, Mingyang Chen, Yuxia Geng, Yufeng Huang, Yajing Xu, Wenting Song, Huajun Chen*.  KGTransformer: Structure Pre-training and Prompt Tuning for Knowledge Graph Transfer.  **Proceedings of the ACM Web Conference(WWW)**. 2022. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Mingyang Chen,Wen Zhang,Zhen Yao,Fei Huang,Huajun Chen*. Meta-Learning Based Knowledge Extrapolation for Knowledge Graphs in the Federated Setting. The 31st International Joint Conference on Artificial Intelligence (IJCAI2022)  <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zezhong Xu, Peng Ye, Juan Li, Huajun Chen, Wen Zhang*. [Differentiable learning of rules with constants in knowledge graph](https://www.sciencedirect.com/science/article/pii/S0950705123004367?dgcid=author). **Knowledge-based Systems**. 2023. <br> 
[`arxiv`]() | [`Code`](https://github.com/yep96/Educe) | [`Model`](#)

[🔝](#)
#### KG-augmented Deep Models
* Zhuo Chen, Yufeng Huang, Jiaoyan Chen, Yuxia Geng, Wen Zhang, Yin Fang, Jeff Z. Pan, Huajun Chen*. DUET: Cross-modal Semantic Grounding for Contrastive Zero-shot Learning. Thirty-Seventh AAAI Conference on Artificial Intelligence.  AAAI2023 <br>
[`arxiv`](https://arxiv.org/abs/2207.01328) | [`Code`](https://github.com/zjukg/DUET) | [`Model`](https://github.com/zjukg/DUET)
* Yuxia Geng，Jiaoyan Chen，Wen Zhang，Zhuo Chen，Jeff Z. Pan，Feiyu Xiong，Huajun Chen*. Disentangled Ontology Embedding for Zero-shot Learning. KDD2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zhuo Chen, Yufeng Huang, Jiaoyan Chen, Yuxia Geng, Yin Fang, Jeff Pan, Ningyu Zhang, Wen Zhang*. LaKo: Knowledge-driven Visual Question Answering via Late Knowledge-to-Text Injection. 11th International Joint Conference On Knowledge Graphs. IJCKG 2022 (Best Application Paper). <br>
[`arxiv`](https://arxiv.org/abs/2207.12888) | [`Code`](https://github.com/hackerchenzhuo/LaKo) | [`Model`](https://github.com/hackerchenzhuo/LaKo)
* Yushan Zhu,Huaixiao Zhao,Wen Zhang, Huajun Chen*. Knowledge Perceived Multi-modal Pretraining in E-commerce . ACM Multimedia Conference 2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yuxia Geng, Jiaoyan Chen, Zhuo Chen, Jeff Z. Pan, Zhiquan Ye, Zonggang Yuan, Yantao Jia and Huajun Chen*. OntoZSL: Ontology-enhanced Zero-shot Learning. TheWebConference. WWW2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zhuo Chen, Jiaoyan Chen, Yuxia Geng, Jeff Z. Pan, Zonggang Yuan and Huajun Chen*. Zero-shot Visual Question Answering using Knowledge Graph. 20th International Semantic Web Conference. ISWC2021. <br>
[`arxiv`](https://arxiv.org/abs/2107.05348) | [`Code`](https://github.com/China-UK-ZSL/ZS-F-VQA) | [`Model`](https://github.com/China-UK-ZSL/ZS-F-VQA)
[🔝](#)

#### Multi-Modal Knowledge Graphs

[🔝](#)

### Large Language Models
#### Prompt Learning & Instruction-tuning
* Xiang Chen, Lei Li, Ningyu Zhang, Xiaozhuan Liang, Shumin Deng, Chuanqi Tan, Fei Huang, Luo Si, Huajun Chen*. [Decoupling Knowledge from Memorization: Retrieval-augmented Prompt Learning](https://arxiv.org/abs/2205.14704). **Thirty-Sixth Conference on Neural Information Processing Systems(NeurIPS)**. 2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#) 
* Ningyu Zhang, Luoqiu Li, Xiang Chen, Shumin Deng, Zhen Bi, Chuanqi Tan, Fei Huang, Huajun Chen*. Differentiable Prompt Makes Pre-trained Language Models Better Few-shot Learners.. Tenth International Conference on Learning Representations. ICLR2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Hongbin Ye, Ningyu Zhang, Shumin Deng, Xiang Chen, Hui Chen, Feiyu Xiong, Xi Chen and Huajun Chen*. Ontology-enhanced Prompt-tuning for Few-shot Learning.  TheWebConference. WWW2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xiang Chen, Ningyu Zhang, Xin Xie, Shumin Deng, Yunzhi Yao, Chuanqi Tan, Fei Huang, Luo Si and Huajun Chen*. KnowPrompt: Knowledge-aware Prompt-tuning with Synergistic Optimization for Relation Extraction.  TheWebConference. WWW2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zhuo Chen, Yufeng Huang, Jiaoyan Chen, Yuxia Geng, Yin Fang, Jeff Pan, Ningyu Zhang, Wen Zhang*. LaKo: Knowledge-driven Visual Question Answering via Late Knowledge-to-Text Injection. 11th International Joint Conference On Knowledge Graphs. IJCKG 2022 (Best Application Paper). <br>
[`arxiv`](https://arxiv.org/abs/2207.12888) | [`Code`](https://github.com/hackerchenzhuo/LaKo) | [`Model`](https://github.com/hackerchenzhuo/LaKo)
[🔝](#)

#### Model/Knowledge Editing with LLM
* Siyuan Cheng, Bozhong Tian, Qingbin Liu, Xi Chen, Yongheng Wang, Huajun Chen, Ningyu Zhang*. Can We Edit Multimodal Large Language Models? EMNLP2023. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yunzhi Yao, Peng Wang, Bozhong Tian, Siyuan Cheng, Zhoubo Li, Shumin Deng, Huajun Chen, Ningyu Zhang*. [Editing Large Language Models: Problems, Methods, and Opportunities](https://arxiv.org/abs/2305.13172). EMNLP2023. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

[🔝](#)

#### Hallucination Detection and Mitigation

[🔝](#)

#### Knowledge Augmentation in LLM
* Yunzhi Yao, Peng Wang, Shengyu Mao, Chuanqi Tan, Fei Huang, Huajun Chen, Ningyu Zhang*. [Knowledge Rumination for Pre-trained Language Models](https://arxiv.org/abs/2305.08732). EMNLP 2023. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Hongbin Ye, Ningyu Zhang, Shumin Deng, Xiang Chen, Hui Chen, Feiyu Xiong, Xi Chen and Huajun Chen*. Ontology-enhanced Prompt-tuning for Few-shot Learning.  TheWebConference. WWW2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Ningyu Zhang, Zhen Bi, Xiaozhuan Liang, Siyuan Cheng, Haosen Hong, Shumin Deng, Qiang Zhang, Jiazhang Lian, Huajun Chen*.  [OntoProtein: Protein Pretraining With Gene Ontology Embedding](https://arxiv.org/abs/2201.11147). **Tenth International Conference on Learning Representations(ICLR)**. 2022. <br>
[`arxiv`](https://arxiv.org/abs/2201.11147) | [`Code`](https://github.com/zjunlp/OntoProtein) | [`Model`](https://www.huggingface.co/zjunlp/OntoProtein)
* Ningyu Zhang, Shumin Deng, Luoqiu Li, Huajun Chen*. Drop Redundant Shrink Irrelevant: Selective Knowledge Injection for Language Model Pretrain. IJCAI2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yushan Zhu,Huaixiao Zhao,Wen Zhang, Huajun Chen*. Knowledge Perceived Multi-modal Pretraining in E-commerce . ACM Multimedia Conference 2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

[🔝](#)

#### Structure Knowledge Pretraining
* Zhuo Chen, Wen Zhang, Yufeng Huang, Mingyang Chen, Yuxia Geng, Hongtao Yu, Zhen Bi, Yichi Zhang, Zhen Yao, Wenting Song, Xinliang Wu, Yi Yang, Song Jiang, Zhaoyang Lian, Yingying Li, Huajun Chen. Tele-Knowledge Pre-training for Fault Analysis. 39th International Conference on Data Engineering. ICDE2023.  <br>
[`arxiv`](https://arxiv.org/abs/2210.11298) | [`Code`](https://github.com/hackerchenzhuo/KTeleBERT) | [`Model`](https://github.com/hackerchenzhuo/KTeleBERT)
* Wen Zhang, Yushan Zhu, Mingyang Chen, Yuxia Geng, Yufeng Huang, Yajing Xu, Wenting Song, Huajun Chen*.  KGTransformer: Structure Pre-training and Prompt Tuning for Knowledge Graph Transfer.  **Proceedings of the ACM Web Conference(WWW)**. 2022. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Wen Zhang, Ganqiang Ye, Wei Zhang, Huajun Chen*. Billion-scale Pre-trained E-commerce Knowledge Graph Model. ICDE2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

[🔝](#)

#### Tools and AI Agents

[🔝](#)

### AI for Sciences
#### AI for Molecular
* Lingbing Guo, Weiqing Wang, Zhuo Chen, Ningyu Zhang, Zequn Sun, Yixuan Lai, Qiang Zhang, Huajun Chen. [Newton-Cotes Graph Neural Networks: On the Time Evolution of Dynamic Systems](https://arxiv.org/abs/2305.14642). 37th Conference on Neural Information Processing Systems. NeurIPS2023. <br> 
[`arxiv`](https://arxiv.org/abs/2305.14642) | [`Code`]() | [`Model`]()
* Xiang Zhuang, Qiang Zhang, Keyan Ding, Yatao Bian, Xiao Wang, Jingsong Lv, Hongyang Chen, Huajun Chen. [Learning Invariant Molecular Representation in Latent Discrete Space](). 37th Conference on Neural Information Processing Systems. NeurIPS2023. <br> [`arxiv`]() | [`Code`]()
* Yin Fang, Qiang Zhang, Ningyu Zhang, Zhuo Chen, Xiang Zhuang, Xin Shao, Xiaohui Fan, Huajun Chen*.[Knowledge graph-enhanced molecular contrastive learning with functional prompt](https://www.nature.com/articles/s42256-023-00654-0). **Nature Machine Intelligence**. 2023.  <br>
[`Code`](https://github.com/HICAI-ZJU/KANO) | [`Model`](https://www.huggingface.co/zjunlp/zhixi-13b-lora)
* Xiang Zhuang, Qiang Zhang, Bin Wu, Keyan Ding, Yin Fang, Huajun Chen*. Graph Sampling-based Meta-Learning for Molecular Property Prediction. **International Joint Conference on Artificial Intelligenc(IJCAI)**. 2023. <br>
[`Code`](https://github.com/HICAI-ZJU/GS-Meta) | `Resource`
* Yin Fang, Qiang Zhang, Haihong Yang, Xiang Zhuang, Shumin Deng, Wen Zhang, Ming Qin, Zhuo Chen, Xiaohui Fan,  Huajun Chen*. [Molecular Contrastive Learning with Chemical Element Knowledge Graph](https://ojs.aaai.org/index.php/AAAI/article/view/20313). **Association for the Advancement of Artificial Intelligence(AAAI)**. 2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

[🔝](#)

#### AI for Protein
* Zeyuan Wang, Qiang Zhang, Shuang-Wei HU, Haoran Yu, Xurui Jin, Zhichen Gong, Huajun Chen*. [Multi-level Protein Structure Pre-training via Prompt Learning](https://openreview.net/forum?id=XGagtiJ8XC&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DICLR.cc%2F2023%2FConference%2FAuthors%23your-submissions)). **International Conference on Learning Representations(ICLR)**. 2023. <br>
[`arxiv`](https://arxiv.org/abs/2201.11147) | [`Code`](https://github.com/zjunlp/OntoProtein) | [`Model`](https://www.huggingface.co/zjunlp/OntoProtein)
* Ningyu Zhang, Zhen Bi, Xiaozhuan Liang, Siyuan Cheng, Haosen Hong, Shumin Deng, Qiang Zhang, Jiazhang Lian, Huajun Chen*.  [OntoProtein: Protein Pretraining With Gene Ontology Embedding](https://arxiv.org/abs/2201.11147). **Tenth International Conference on Learning Representations(ICLR)**. 2022. <br>
[`arxiv`](https://arxiv.org/abs/2201.11147) | [`Code`](https://github.com/zjunlp/OntoProtein) | [`Model`](https://www.huggingface.co/zjunlp/OntoProtein)

[🔝](#)


#### AI for Cell
* Xin Shao , Chengyu Li , Haihong Yang , Xiaoyan Lu , Jie Liao , Penghui Yang , Huajun Chen*, Xiao Xu，Xiaohui Fan. [Knowledge-graph-based cell-cell communication inference for spatially resolved transcriptomic data with SpaTalk](https://www.nature.com/articles/s41467-022-32111-8). **Nature Communications**. 2022. <br>
[`Code`](https://github.com/ZJUFanLab/SpaTalk) | [`Model`](http)
* Jie Liao , Jingyang Qian , Yin Fang , Zhuo Chen , Xiang Zhuang , Ningyu Zhang , Xin Shao , Yining Hu , Penghui Yang , Junyun Cheng , Yang Hu , Lingqi Yu , Haihong Yang , Jinlu Zhang , Xiaoyan Lu , Li Shao , Dan Wu , Yue Gao , Huajun Chen*, Xiaohui Fan*. [De novo analysis of bulk RNA-seq data at spatially resolved single-cell resolution](https://www.nature.com/articles/s41467-022-34271-z). **Nature Communications**. 2022. <br>
[`Code`](https://github.com/ZJUFanLab/bulk2space) | [`Model`]()
* Xin Shao, Haihong Yang, Xiang Zhuang, Jie Liao, Huajun Chen*, Xiaohui Fan*.  [scDeepSort: a Pre-trained Cell-type Annotation Method for Single-cell Transcriptomics using Deep Learning with a Weighted Graph Neural Network](https://academic.oup.com/nar/article/49/21/e122/6368052?login=false). **Nucleic Acids Research**. 2021. <br>

[🔝](#)

#### AI for Materials

[🔝](#)

### Other Application Papers
* Shumin Deng, Chengming Wang, Zhoubo Li, Ningyu Zhang, Zelin Dai, Hehong Chen, Feiyu Xiong, Huajun Chen*.Construction and Applications of Billion-Scale Pre-trained Multimodal Business Knowledge Graph.ICDE2023.  <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yincen Qu, Ningyu Zhang, Hui Chen, zelin Dai, Chengming Wang, Xiaoyu Wang, Qiang Chen and Huajun Chen. Commonsense Knowledge Salience Evaluation with a Benchmark Dataset in E-commerce. EMNLP2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yushan Zhu,Huaixiao Zhao,Wen Zhang, Huajun Chen*. Knowledge Perceived Multi-modal Pretraining in E-commerce . ACM Multimedia Conference 2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Ningyu Zhang, Shumin Deng, Huajun Chen*. AliCG: Fine-grained and Evolable Conceptual Graph Construction for Semantic Search at Alibaba. KDD2021.  (CCF A). <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Wen Zhang, Ganqiang Ye, Wei Zhang, Huajun Chen*. Billion-scale Pre-trained E-commerce Knowledge Graph Model. ICDE2021. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Chi-Man Wong,Fan Feng, Wen Zhang, Chi-Man Vong, Hui Chen, Yichi Zhang, Peng He, Huan Chen, Kun Zhao, Huajun Chen*. Improving Conversational Recommender System by Pretraining Billion-scale Knowledge Graph. ICDE2021.<br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zhuo Chen, Wen Zhang, Yufeng Huang, Mingyang Chen, Yuxia Geng, Hongtao Yu, Zhen Bi, Yichi Zhang, Zhen Yao, Wenting Song, Xinliang Wu, Yi Yang, Song Jiang, Zhaoyang Lian, Yingying Li, Huajun Chen. Tele-Knowledge Pre-training for Fault Analysis. 39th International Conference on Data Engineering. ICDE2023.  <br>
[`arxiv`](https://arxiv.org/abs/2210.11298) | [`Code`](https://github.com/hackerchenzhuo/KTeleBERT) | [`Model`](https://github.com/hackerchenzhuo/KTeleBERT)