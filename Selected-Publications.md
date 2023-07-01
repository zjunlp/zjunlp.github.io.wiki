# Table of Contents
- [Survey Papers](#Survey-Papers)
- [Tool Paers](#Tool-Papers)
- [Research Papers](#Research-Papers)
  - Knowledge Graphs
    - [KG Construction](#KG-Construction)
    - [Reasoning](#KG-Construction)
  - Large Language Models
    - [Prompt Tuing]

- [Applications Papers](#Applications-Papers)
  - [Protein Pretraining]
  - [Molecular Deep Models]
  - [AI for Single Cell]
  - [e-Commerce]
  - [Others]

## Survey Papers
* Jiaoyan Chen, Yuxia Geng, Zhuo Chen, Jeff Z. Pan, Yuan He, Wen Zhang, Ian Horrocks and Huajun Chen*. [Zero-shot and Few-shot Learning with Knowledge Graphs: A Comprehensive Survey](https://ieeexplore.ieee.org/abstract/document/10144560). **Proceedings of the IEEE**. 2023. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Shuofei Qiao, Yixin Ou, Ningyu Zhang, Xiang Chen, Yunzhi Yao, Shumin Deng, Chuanqi Tan, Fei Huang, Huajun Chen*. [Reasoning with Language Model Prompting: A Survey](https://arxiv.org/abs/2212.09597). **Annual Meeting of the Association for Computational Linguistics(ACL)**. 2023. <br>
[`arxiv`](#) | [`Code`](https://github.com/zjunlp/Prompt4ReasoningPapers) | [`Model`](#)
* Mingyang Chen, Wen Zhang, Yuxia Geng, Zezhong Xu, Jeff Z. Pan, Huajun Chen*. [Generalizing to Unseen Elements: A Survey on Knowledge Extrapolation for Knowledge Graphs](https://arxiv.org/abs/2302.01859). **International Joint Conference on Artificial Intelligence(IJCAI)**. 2023. <br>
[`arxiv`](#) | [`Code`](https://github.com/zjunlp/Prompt4ReasoningPapers) | [`Model`](#)
* Hongbin Ye, Ningyu Zhang, Hui Chen and Huajun Chen*. Generative Knowledge Graph Construction: A Review. EMNLP2022.
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
## Tool Papers
*Wen Zhang, Xiangnan Chen, Zhen Yao, Mingyang Chen,  Zonggang Yuan, Feiyu Xiong and   Huajun Chen*. NeuralKG: An Open Source Library for Diverse Representation Learning of Knowledge Graphs. SIGIR2022 <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Wen Zhang, Zhen Yao, Mingyang Chen, Zhiwei Huang, Huajun Chen*.  NeuralKG-ind: A Python Library for Inductive Knowledge Graph Representation Learning. SIGIR2023.<br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

## Research Papers
### Knowledge Graphs
#### Extraction & KG Construction
* Yunzhi Yao, Shengyu Mao, Xiang Chen, Shumin Deng, Ningyu Zhang, Xi Chen and Huajun Chen*. [Schema-aware Reference as Prompt Improves Data-Efficient Knowledge Graph Construction](https://arxiv.org/abs/2210.10709). **Special Interest Group on Information Retrieval (SIGIR)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
Xiang Chen, Lei Li, Shuofei Qiao, Ningyu Zhang, Chuanqi Tan, Yong Jiang, Fei Huang, Huajun Chen*. One Model for All Domains: Collaborative Domain-Prefix Tuning for Cross-Domain NER. IJCAI2023.
[`arxiv`](#) | [`Code`](#) | [`Model`](#)


#### Representations & KG Embedding
* Mingyang Chen,Wen Zhang,Zhen Yao, Yushan Zhu, Yang Gao,Jeff Z. Pan,Huajun Chen*. [Entity-Agnostic Representation Learning for Parameter-Efficient Knowledge Graph Embedding](https://arxiv.org/abs/2302.01849). **Thirty-Seventh AAAI Conference on Artificial Intelligence(AAAI)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Zhen Yao，Wen Zhang，Mingyang Chen,Yufeng Huang,Yi Yang,Huajun Chen. [Analogical Inference Enhanced Knowledge Graph Embedding](https://arxiv.org/abs/2301.00982).  **Thirty-Seventh AAAI Conference on Artificial Intelligence(AAAI)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

* Mingyang Chen, Wen Zhang, Zonggang Yuan, Yantao Jia, Huajun Chen*. Federated Knowledge Graph Completion via Embedding-Contrastive Learning. Knowledge-Based Systems. 
* Lingbing Guo，Zequn Sun，Mingyang Chen，Wei Hu，Qiang Zhang，Huajun Chen*. Understanding and Improving Knowledge Graph Embedding for Entity Alignment. International Conference on Machine Learning (ICML2022) <br>
* Mingyang Chen, Wen Zhang, Yushan Zhu, Hongting Zhou, Zonggang Yuan, Changliang Xu and Huajun Chen*. Meta-Knowledge Transfer for Inductive Knowledge Graph Embedding.  SIGIR2022 <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

#### Reasoning & KG Pretrainig
* Zezhong Xu, Wen Zhang, Peng Ye, Hui Chen, Huajun Chen*. [Neural-Symbolic Entangled Framework for Complex Query Answering](https://arxiv.org/abs/2209.08779). **Thirty-Sixth Conference on Neural Information Processing Systems(NeurIPS)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Ningyu Zhang, Lei Li, Xiang Chen, Xiaozhuan Liang, Shumin Deng, Huajun Chen*. [Multimodal Analogical Reasoning over Knowledge Graphs](https://arxiv.org/abs/2210.00312). **International Conference on Learning Representations(ICLR)**. 2023. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yuxia Geng,Jiaoyan Chen,Wen Zhang,Jeff Z. Pan, Mingyang Chen,Song Jiang, Huajun Chen*. [Relational Message Passing for Fully Inductive Knowledge Graph Completion](https://arxiv.org/abs/2210.03994). **International Conference On Data Engineering(ICDE)**. 2023. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Wen Zhang, Yushan Zhu, Mingyang Chen, Yuxia Geng, Yufeng Huang, Yajing Xu, Wenting Song, Huajun Chen*.  KGTransformer: Structure Pre-training and Prompt Tuning for Knowledge Graph Transfer.  **Proceedings of the ACM Web Conference(WWW)**. 2022. <br> 
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Mingyang Chen,Wen Zhang,Zhen Yao,Fei Huang,Huajun Chen*. Meta-Learning Based Knowledge Extrapolation for Knowledge Graphs in the Federated Setting. The 31st International Joint Conference on Artificial Intelligence (IJCAI2022)  <br>
#### KG-augmented Deep Models
* Zhuo Chen,Yufeng Huang,Jiaoyan Chen,Yuxia Geng,Wen Zhang, Yin Fang,Jeff Z. Pan, Huajun Chen*. DUET: Cross-modal Semantic Grounding for Contrastive Zero-shot Learning. Thirty-Seventh AAAI Conference on Artificial Intelligence.  AAAI2023 <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yuxia Geng，Jiaoyan Chen，Wen Zhang，Zhuo Chen，Jeff Z. Pan，Feiyu Xiong，Huajun Chen*. Disentangled Ontology Embedding for Zero-shot Learning. KDD2022. <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Xiang Chen, Ningyu Zhang, Lei Li, Shumin Deng, Chuanqi Tan, Changliang Xu, Fei Huang, Luo Si and Huajun Chen*. Hybrid Transformer with Multi-level Fusion for Multimodal Knowledge Graph Completion. The 45th International ACM Conference on Research and Development in Information Retrieval. SIGIR2022 <br>
[`arxiv`](#) | [`Code`](#) | [`Model`](#)

### Large Language Models
### Prompt Learning
* Xiang Chen, Lei Li, Ningyu Zhang, Xiaozhuan Liang, Shumin Deng, Chuanqi Tan, Fei Huang, Luo Si, Huajun Chen*. [Decoupling Knowledge from Memorization: Retrieval-augmented Prompt Learning](https://arxiv.org/abs/2205.14704). **Thirty-Sixth Conference on Neural Information Processing Systems(NeurIPS)**. 2022. <br> 
[`Code`](https://github.com/zjunlp/PromptKG/tree/main/research/RetroPrompt) | `Resource` 

## Application Papers
### Protein Pretraining
* Zeyuan Wang, Qiang Zhang, Shuang-Wei HU, Haoran Yu, Xurui Jin, Zhichen Gong, Huajun Chen*. [Multi-level Protein Structure Pre-training via Prompt Learning](https://openreview.net/forum?id=XGagtiJ8XC&referrer=%5BAuthor%20Console%5D(%2Fgroup%3Fid%3DICLR.cc%2F2023%2FConference%2FAuthors%23your-submissions)). **International Conference on Learning Representations(ICLR)**. 2023. <br>
[`arxiv`](https://arxiv.org/abs/2201.11147) | [`Code`](https://github.com/zjunlp/OntoProtein) | [`Model`](https://www.huggingface.co/zjunlp/OntoProtein)
* Ningyu Zhang, Zhen Bi, Xiaozhuan Liang, Siyuan Cheng, Haosen Hong, Shumin Deng, Qiang Zhang, Jiazhang Lian, Huajun Chen*.  [OntoProtein: Protein Pretraining With Gene Ontology Embedding](https://arxiv.org/abs/2201.11147). **Tenth International Conference on Learning Representations(ICLR)**. 2022. <br>
[`arxiv`](https://arxiv.org/abs/2201.11147) | [`Code`](https://github.com/zjunlp/OntoProtein) | [`Model`](https://www.huggingface.co/zjunlp/OntoProtein)

### Molecular Deep Models
* Yin Fang, Qiang Zhang, Ningyu Zhang, Zhuo Chen, Xiang Zhuang, Xin Shao, Xiaohui Fan, Huajun Chen*.[Knowledge graph-enhanced molecular contrastive learning with functional prompt](https://www.nature.com/articles/s42256-023-00654-0). **Nature Machine Intelligence**. 2023.  <br>
[`Code`](https://github.com/HICAI-ZJU/KANO) | [`Model`](https://www.huggingface.co/zjunlp/zhixi-13b-lora)
* Xiang Zhuang, Qiang Zhang, Bin Wu, Keyan Ding, Yin Fang, Huajun Chen*. Graph Sampling-based Meta-Learning for Molecular Property Prediction. **International Joint Conference on Artificial Intelligenc(IJCAI)**. 2023. <br>
[`Code`](https://github.com/HICAI-ZJU/GS-Meta) | `Resource`
* Yin Fang, Qiang Zhang, Haihong Yang, Xiang Zhuang, Shumin Deng, Wen Zhang, Ming Qin, Zhuo Chen, Xiaohui Fan,  Huajun Chen*. [Molecular Contrastive Learning with Chemical Element Knowledge Graph](https://ojs.aaai.org/index.php/AAAI/article/view/20313). **Association for the Advancement of Artificial Intelligence(AAAI)**. 2022. <br>
### AI for Single Cell
* Xin Shao , Chengyu Li , Haihong Yang , Xiaoyan Lu , Jie Liao , Penghui Yang , Huajun Chen*, Xiao Xu，Xiaohui Fan. [Knowledge-graph-based cell-cell communication inference for spatially resolved transcriptomic data with SpaTalk](https://www.nature.com/articles/s41467-022-32111-8). **Nature Communications**. 2022. <br>
[`Code`](https://github.com/ZJUFanLab/SpaTalk) | [`Model`](http)
* Jie Liao , Jingyang Qian , Yin Fang , Zhuo Chen , Xiang Zhuang , Ningyu Zhang , Xin Shao , Yining Hu , Penghui Yang , Junyun Cheng , Yang Hu , Lingqi Yu , Haihong Yang , Jinlu Zhang , Xiaoyan Lu , Li Shao , Dan Wu , Yue Gao , Huajun Chen*, Xiaohui Fan*. [De novo analysis of bulk RNA-seq data at spatially resolved single-cell resolution](https://www.nature.com/articles/s41467-022-34271-z). **Nature Communications**. 2022. <br>
[`Code`](https://github.com/ZJUFanLab/bulk2space) | [`Model`]()
* Xin Shao, Haihong Yang, Xiang Zhuang, Jie Liao, Huajun Chen*, Xiaohui Fan*.  [scDeepSort: a Pre-trained Cell-type Annotation Method for Single-cell Transcriptomics using Deep Learning with a Weighted Graph Neural Network](https://academic.oup.com/nar/article/49/21/e122/6368052?login=false). **Nucleic Acids Research**. 2021. <br>
### Business Knowledge Graphs
* Shumin Deng, Chengming Wang, Zhoubo Li, Ningyu Zhang, Zelin Dai, Hehong Chen, Feiyu Xiong, Huajun Chen*.Construction and Applications of Billion-Scale Pre-trained Multimodal Business Knowledge Graph.ICDE2023.  (CCF A).
[`arxiv`](#) | [`Code`](#) | [`Model`](#)
* Yincen Qu, Ningyu Zhang, Hui Chen, zelin Dai, Chengming Wang, Xiaoyu Wang, Qiang Chen and Huajun Chen. Commonsense Knowledge Salience Evaluation with a Benchmark Dataset in E-commerce. EMNLP2022.
### Others
* Zhuo Chen, Wen Zhang, Yufeng Huang, Mingyang Chen, Yuxia Geng, Hongtao Yu, Zhen Bi, Yichi Zhang, Zhen Yao, Wenting Song, Xinliang Wu, Yi Yang, Song Jiang, Zhaoyang Lian, Yingying Li, Huajun Chen. Tele-Knowledge Pre-training for Fault Analysis. ICDE2023.  (CCF A).
[`arxiv`](#) | [`Code`](#) | [`Model`](#)