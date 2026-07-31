<a name="readme-top"></a>

<h1 align="left">Awesome AI Search</h1>

> **[Survey on AI Search with Large Language Models](https://github.com/swordlidev/Awesome-AI-Search/blob/main/AI%20Search%20survey%20paper.pdf)**
> *<sup>1</sup>Tencent YouTu Lab, <sup>2</sup>RUC, <sup>3</sup>NJU*

<p align="center">
    <img src="./timeline no logo.jpg" width="90%" style="align:center;"/>
</p>

<p align="center">
    <b>Curated collection of papers and resources on AI Search: Methods, Benchmarks, Software, and Products.</b>
</p>

<details>
  <summary>🗂️ Table of Contents</summary>
  <ol>
    <li><a href="#text-based-ai-search">Text-based AI Search</a></li>
      <ul>
        <li><a href="#predefined-rag-workflow">Predefined RAG Workflow</a></li>
        <li><a href="#end-to-end-deep-search">End-to-end Deep Search</a></li>
      </ul>
    <li><a href="#web-browsing-agents">Web Browsing Agents</a></li>
      <ul>
        <li><a href="#prompting-focused-web-agents">Prompting-focused Web Agents</a></li>
        <li><a href="#specialized-training-web-agents">Specialized-training Web Agents</a></li>
      </ul>
    <li><a href="#multimodal-ai-search">Multimodal AI Search</a>
      <ul>
        <li><a href="#multimodal-search">Multimodal Search</a></li>
        <li><a href="#cross-modal-retrieval">Cross-modal Retrieval</a></li>
        <li><a href="#multimodal-web-agents">Multimodal Web Agents</a></li>
      </ul>
    </li>
    <li><a href="#benchmarks">Benchmarks</a></li>
      <ul>
        <li><a href="#text-based-qa-bench">Text-based QA Bench</a></li>
        <li><a href="#web-agent-bench">Web Agent Bench</a></li>
        <li><a href="#multimodal-search-bench">Multimodal Search Bench</a></li>
      </ul>
    <li><a href="#software-and-products">Software and Products</a></li>
  </ol>
</details>

We will actively maintain this repository and incorporate new research as it emerges. If you have any questions, please contact me.

---

## Text-based AI Search

### Predefined RAG Workflow

#### Sequential RAG
1. <mark>RAG</mark> **"Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks"**. *Lewis P, Perez E, Piktus A, et al.*. NeurIPS 2020. [[Paper](https://arxiv.org/abs/2005.11401)]
2. <mark>REALM</mark> **"REALM: Retrieval-Augmented Language Model Pre-Training"**. *Guu K, Lee K, Tung Z, et al.*. ICML 2020. [[Paper](https://arxiv.org/abs/2002.08909)]
3. <mark>RETRO</mark> **"Improving Language Models by Retrieving from Trillions of Tokens"**. *Borgeaud S, Mensch A, Hoffmann J, et al.*. ICML 2022. [[Paper](https://arxiv.org/abs/2112.04426)]
4. <mark>Query Rewriting</mark> **"Query Rewriting for Retrieval-Augmented Large Language Models"**. *Ma X, Gong Y, He P, et al.*. EMNLP 2023. [[Paper](https://arxiv.org/abs/2305.14283)]
5. <mark>In-context RAG</mark> **"In-Context Retrieval-Augmented Generation for Large Language Models"**. *Ram O, Levine Y, Dalmedigos I, et al.*. TACL 2023. [[Paper](https://arxiv.org/abs/2402.01537)]
6. <mark>LLMLingua</mark> **"LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models"**. *Jiang H, Wu Q, Lin C Y, et al.*. EMNLP 2023. [[Paper](https://arxiv.org/abs/2310.05736)]
7. <mark>RECOMP</mark> **"RECOMP: Improving Retrieval-Augmented LMs with Context Compression and Selective Augmentation"**. *Xu F, Shi W, Choi E.*. ICLR 2024. [[Paper](https://arxiv.org/abs/2310.04408)]
8. <mark>Hierarchical Document Refinement</mark> **"Enhancing Retrieval-Augmented Generation with Hierarchical Document Refinement"**. *Anonymous.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2505.10413)]
9. <mark>Long-context LLMs Meet RAG</mark> **"Long-context LLMs Meet RAG"**. *Jin B, Yoon J, Han J, et al.*. ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/5df5b1f121c915d8bdd00db6aac20827-Abstract-Conference.html)]
10. <mark>Inference Scaling for Long-context RAG</mark> **"Inference Scaling for Long-context RAG"**. *Yue Z, Zhuang H, Bai A, et al.*. ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/b57471758783450408f5c9b70257d15b-Abstract-Conference.html)]
11. <mark>ChatQA 2</mark> **"ChatQA 2: Bridging the Gap between Open-source and Proprietary LLMs in Long-context and RAG"**. *Xu P, Ping W, Wu X, et al.*. ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/a7b562dac391e9c7af691e8ef886ad10-Abstract-Conference.html)]
12. <mark>RetrievalAttention</mark> **"RetrievalAttention: Accelerating Long-context LLM Inference via Vector Database Retrieval"**. *Liu D, Chen M, Lu B, et al.*. NeurIPS 2025. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/4e36d4049fb0fea195a8267c8dcd0824-Abstract-Conference.html)]

#### Branching RAG
1. <mark>Tree of Clarifications</mark> **"Tree of Clarifications: Answering Ambiguous Questions with Retrieval-Augmented Large Language Models"**. *Kim G, Kim S, Lee B, et al.*. EMNLP 2023. [[Paper](https://arxiv.org/abs/2310.14696)]
2. <mark>GenRead</mark> **"Generate rather than Retrieve: Large Language Models are Strong Context Generators"**. *Yu W, Iter D, Wang S, et al.*. ICLR 2023. [[Paper](https://arxiv.org/abs/2209.10063)]
3. <mark>REPLUG</mark> **"REPLUG: Retrieval-Augmented Black-Box Language Models"**. *Shi W, Min S, Yasunaga M, et al.*. NAACL 2024. [[Paper](https://arxiv.org/abs/2301.12652)]
4. <mark>BlendFilter</mark> **"BlendFilter: Advancing Retrieval-Augmented Large Language Models via Query Generation and Knowledge Filtering"**. *Wang H, Li J, Wu H, et al.*. EMNLP 2024. [[Paper](https://arxiv.org/abs/2402.11129)]

#### Conditional RAG
1. <mark>Self-Knowledge Guided</mark> **"Self-Knowledge Guided Retrieval Augmentation for Large Language Models"**. *Wang Y, Li P, Sun M, et al.*. EMNLP 2023. [[Paper](https://arxiv.org/abs/2310.05002)]
2. <mark>Self-DC</mark> **"Self-DC: When to Retrieve and When to Generate? Self Divide-and-Conquer for Compositional Unknown Questions"**. *Li J, Wang H, Wu H, et al.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2402.13514)]
3. <mark>Adaptive RAG</mark> **"Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity"**. *Jeong S, Baek J, Cho S, et al.*. NAACL 2024. [[Paper](https://arxiv.org/abs/2403.14403)]
4. <mark>Slim Proxy Models</mark> **"Small Models, Big Insights: Leveraging Slim Proxy Models to Decide When and What to Retrieve for LLMs"**. *Tan J, Dou Z, Wen J R.*. ACL 2024. [[Paper](https://arxiv.org/abs/2402.12052)]

#### Loop RAG
1. <mark>ReAct</mark> **"ReAct: Synergizing Reasoning and Acting in Language Models"**. *Yao S, Zhao J, Yu D, et al.*. ICLR 2023. [[Paper](https://arxiv.org/abs/2210.03629)]
2. <mark>Iterative RAG</mark> **"Demonstrate-Search-Predict: Composing Retrieval and Language Models for Knowledge-Intensive NLP"**. *Khattab O, Santhanam K, Li X L, et al.*. NeurIPS 2023. [[Paper](https://arxiv.org/abs/2212.14024)]
3. <mark>IRCoT</mark> **"Interleaving Retrieval with Chain-of-Thought Reasoning for Knowledge-Intensive Multi-Step Questions"**. *Trivedi H, Balasubramanian N, Khot T, et al.*. ACL 2023. [[Paper](https://arxiv.org/abs/2212.10509)]
4. <mark>Active RAG</mark> **"Active Retrieval Augmented Generation"**. *Jiang Z, Xu F, Gao L, et al.*. EMNLP 2023. [[Paper](https://arxiv.org/abs/2305.06983)]
5. <mark>FLARE</mark> **"Active Retrieval Augmented Generation"**. *Jiang Z, Xu F, Gao L, et al.*. EMNLP 2023. [[Paper](https://arxiv.org/abs/2305.06983)]
6. <mark>Self-RAG</mark> **"Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection"**. *Asai A, Wu Z, Wang Y, et al.*. ICLR 2024. [[Paper](https://arxiv.org/abs/2310.11511)]
7. <mark>Robust RAG</mark> **"Benchmarking Large Language Models in Retrieval-Augmented Generation"**. *Chen J, Lin H, Han X, et al.*. AAAI 2024. [[Paper](https://arxiv.org/abs/2309.01431)]
8. <mark>RARE</mark> **"RARE: Retrieval-Augmented Reasoning Enhancement"**. *Tran H, Yao Z, Wang J, et al.*. ACL 2025. [[Paper](https://aclanthology.org/anthology-files/pdf/acl/2025.acl-long.896.pdf)]
9. <mark>Astute RAG</mark> **"Astute RAG: Robust Retrieval-Augmented Generation with Imperfect Retrieval and Knowledge Conflicts"**. *Wang F, Wan X, Sun R, et al.*. ACL 2025. [[Paper](https://aclanthology.org/2025.acl-long.1476/)]
10. <mark>MemoRAG</mark> **"MemoRAG: Enhancing Retrieval with Global Memory for Long-context Processing"**. *Qian H, Liu Z, Zhang P, et al.*. WWW 2025. [[Paper](https://dl.acm.org/doi/abs/10.1145/3696410.3714805)]
11. <mark>Bee-RAG</mark> **"Bee-RAG: Balanced Entropy Engineering for Retrieval-Augmented Generation"**. *Wang Y, Ren R, Wang Y, et al.*. AAAI 2026. [[Paper](https://ojs.aaai.org/index.php/AAAI/article/view/40664)]
12. <mark>LevelRAG</mark> **"LevelRAG: Multi-hop Logical Planning Enhanced RAG"**. *Zhang Z, Feng Y, Zhang M.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2502.18139)]

#### Graph-enhanced RAG
1. <mark>HippoRAG</mark> **"HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models"**. *Gutiérrez B J, Shu Y, Gu Y.*. NeurIPS 2024. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/6ddc001d07ca4f319af96a3024f6dbd1-Abstract-Conference.html)]
2. <mark>GNN-RAG</mark> **"GNN-RAG: Graph Neural Network Retrieval-Augmented Generation for LLM Reasoning"**. *Mavromatis C, Karypis G.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2405.20139)]
3. <mark>GFM-RAG</mark> **"GFM-RAG: Graph Foundation Model as Structured Knowledge Index for RAG"**. *Luo L, Zhao Z, Haffari R, et al.*. NeurIPS 2025. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/33ca0b1102b54c191a9a45a05adafaf4-Abstract-Conference.html)]

### End-to-end Deep Search

#### Training-free Methods
1. <mark>Chameleon</mark> **"Chameleon: Plug-and-Play Compositional Reasoning with Large Language Models"**. *Lu P, Peng B, Cheng H, et al.*. NeurIPS 2023. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/871ed095b734818cfba48db6aeb25a62-Abstract-Conference.html)]
2. <mark>Search-o1</mark> **"Search-o1: Agentic Search-Enhanced Large Reasoning Models"**. *Li X, Zhang Y, Wang Z, et al.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2501.05366)]
3. <mark>WebThinker</mark> **"WebThinker: Empowering Large Reasoning Models to Search the Web"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2504.21776)]
4. <mark>WebDancer</mark> **"WebDancer: Task-Driven Web Agent with Self-Adaptive Online Learning"**. *Wu Z, Ma J, Zhang Y, et al.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.22648)]
5. <mark>ManuSearch</mark> **"ManuSearch: A Multi-Agent Collaborative Search Framework for Complex Knowledge Tasks"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.18105)]
6. <mark>HiRA</mark> **"HiRA: Hierarchical Retrieval Augmentation for Complex Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.02652)]
7. <mark>SearchAgent-X</mark> **"SearchAgent-X: Efficient and Scalable Web Search Agent for Complex Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.12065)] [[Github](https://github.com/tiannuo-yang/SearchAgent-X)]
8. <mark>Search and Refine During Think</mark> **"Search and Refine During Think: Identifying Knowledge Gaps and Refining via Retrieval"**. *Shi Y, Li S, Wu C, et al.*. NeurIPS 2025. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/e4a7f5019f06d997e7e8936fcc948c85-Abstract-Conference.html)]

#### Training-based Methods
1. <mark>MaskSearch</mark> **"MaskSearch: Learning to Search via Masked Token Prediction"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20285)]
2. <mark>CoRAG</mark> **"CoRAG: Collaborative Retrieval-Augmented Generation for Multi-Hop Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2504.01883)]
3. <mark>ReaRAG</mark> **"ReaRAG: Reasoning-Enhanced Retrieval-Augmented Generation"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2503.21729)]
4. <mark>ExSearch</mark> **"ExSearch: Exploratory Search with Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20128)]
5. <mark>SimpleDeepSearcher</mark> **"SimpleDeepSearcher: A Minimalist Approach to Deep Search"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.16834)] [[Github](https://github.com/RUCAIBox/SimpleDeepSearcher)]
6. <mark>WebCoT</mark> **"WebCoT: Web-Augmented Chain-of-Thought Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20013)]
7. <mark>DeepRAG</mark> **"DeepRAG: Deep Retrieval-Augmented Generation with Iterative Self-Improvement"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2502.01142)]
8. <mark>Search-R1</mark> **"Search-R1: Training LLMs to Reason and Search with Reinforcement Learning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2503.09516)]
9. <mark>R1-Searcher</mark> **"R1-Searcher: Incentivizing the Search Capability of LLMs via Reinforcement Learning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2503.05592)]
10. <mark>ReSearch</mark> **"ReSearch: Learning to Reason with Search via Iterative Self-Play"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2503.19470)]
11. <mark>WebSailor</mark> **"WebSailor: Navigating the Web with Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.02592)]
12. <mark>DeepResearcher</mark> **"DeepResearcher: Scaling Deep Search with Long-Context LLMs"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2504.03160)]
13. <mark>Ô-searcher</mark> **"Ô-Searcher: Optimizing Search-Augmented Reasoning with Outcome Supervision"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00006)]
14. <mark>StepSearch</mark> **"StepSearch: Step-by-Step Search for Complex Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.15107)]
15. <mark>ZeroSearch</mark> **"ZeroSearch: Zero-Shot Search-Augmented Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.04588)]
16. <mark>SEM</mark> **"SEM: Search-Enhanced Memory for Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.07903)]
17. <mark>β-GRPO</mark> **"β-GRPO: Balancing Exploration and Exploitation in Search-Augmented RL"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.17281)]
18. <mark>s3</mark> **"S3: Simple, Scalable Search-Augmented Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.14146)]

---

## Web Browsing Agents

### Prompting-focused Web Agents
1. <mark>WebAgent-R1</mark> **"WebAgent-R1: Empowering Web Agents with Reinforcement Learning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.16421)]
2. <mark>LiteWebAgent</mark> **"LiteWebAgent: A Lightweight Web Agent with Structured Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2503.02950)]
3. <mark>AgentOccam</mark> **"AgentOccam: A Simple Yet Powerful Baseline for Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2410.13825)]
4. <mark>Pangu DeepDiver</mark> **"Pangu DeepDiver: Deep Web Exploration with Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.24332)]
5. <mark>AutoWebGLM</mark> **"AutoWebGLM: A Large Language Model-based Web Navigating Agent"**. *Lai H, Liu X, Wong I, et al.*. KDD 2024. [[Paper](https://arxiv.org/abs/2404.03648)]
6. <mark>WebVoyager</mark> **"WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models"**. *He H, Yao W, Ma K, et al.*. ACL 2024. [[Paper](https://arxiv.org/abs/2401.13919)]
7. <mark>WebVLN</mark> **"WebVLN: Vision-and-Language Navigation on the Web"**. *Chen Q, Pitawela D, Zhao C, et al.*. AAAI 2024. [[Paper](https://ojs.aaai.org/index.php/AAAI/article/view/27878)]
8. <mark>Dual-View Visual Contextualization</mark> **"Dual-View Visual Contextualization for Web Navigation"**. *Kil J, Song C H, Zheng B, et al.*. CVPR 2024. [[Paper](http://openaccess.thecvf.com/content/CVPR2024/html/Kil_Dual-View_Visual_Contextualization_for_Web_Navigation_CVPR_2024_paper.html)]

### Specialized-training Web Agents
1. <mark>Falcon-UI</mark> **"Falcon-UI: Understanding Graphical User Interfaces through Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2412.09362)]
2. <mark>CAAP</mark> **"CAAP: Context-Aware Action Prediction for Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2406.06947)]
3. <mark>ShowUI</mark> **"ShowUI: Instruction-Following Agents for Screen Understanding"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2411.17465)]
4. <mark>PhishAgent</mark> **"PhishAgent: Detecting Phishing Websites with LLM-based Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2408.10738)]
5. <mark>SeeClick</mark> **"SeeClick: Harnessing GUI Grounding for Advanced Visual GUI Agents"**. *Cheng K, Sun Q, Chu Y, et al.*. ACL 2024. [[Paper](https://aclanthology.org/2024.acl-long.505.pdf)]
6. <mark>Aria-UI</mark> **"Aria-UI: Visual Grounding for GUI Instructions"**. *Yang Y, Wang Y, Li D, et al.*. ACL 2025. [[Paper](https://aclanthology.org/anthology-files/pdf/findings/2025.findings-acl.1152.pdf)]
7. <mark>PrivWeb</mark> **"PrivWeb: Unobtrusive and Content-Aware Privacy Protection for Web Agents"**. *Zhang S, Jiang Y, Ma R, et al.*. ACM 2026. [[Paper](https://dl.acm.org/doi/abs/10.1145/3772318.3790919)]
8. <mark>AgentDAM</mark> **"AgentDAM: Evaluating Privacy Leakage Risks of Autonomous Web Agents"**. *Zharmagambetov A, Guo C, Evtimov I.*. NeurIPS 2025. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/c9826b9ea5e1b49b256329934a578d83-Abstract-Datasets_and_Benchmarks_Track.html)]
9. <mark>ToolPlanner</mark> **"ToolPlanner: Tool-Augmented LLM Path Planning with Multi-Granularity Instructions"**. *Wu Q, Liu W, Luan J, et al.*. EMNLP 2024. [[Paper](https://aclanthology.org/2024.emnlp-main.1018/)]
10. <mark>SMURFS</mark> **"SMURFS: Context-Efficient DFSDT-based Multi-Agent Tool Planning"**. *Chen J, Liang J, Wang B.*. NAACL 2025. [[Paper](https://aclanthology.org/2025.naacl-long.169/)]
11. <mark>ToolTree</mark> **"ToolTree: Efficient Tool Planning with Dual-Feedback MCTS and Bidirectional Pruning"**. *Yang S, Han S C, Ding Y, et al.*. arXiv 2026. [[Paper](https://arxiv.org/abs/2603.12740)]

---

## Multimodal AI Search

### Multimodal Search
1. <mark>MMSearch</mark> **"MMSearch: Benchmarking the Potential of Large Models as Multi-modal Search Engines"**. *Dong J, Wang P, Liu Z, et al.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2409.12959)]
2. <mark>MMSearch-R1</mark> **"MMSearch-R1: Reinforcing Multimodal Search with Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.20670)]
3. <mark>Video-RAG</mark> **"Video-RAG: Visually-Aligned Retrieval-Augmented Generation for Long Video Understanding"**. *Luo Y, Zheng X, Li G, et al.*. NeurIPS 2025. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/f593c9c251d4d7cf14d4ab9861dfb7eb-Abstract-Conference.html)]
4. <mark>VideoRAG</mark> **"VideoRAG: Retrieval-Augmented Generation for Ultra-Long Videos"**. *Ren X, Xu L, Xia L, et al.*. KDD 2026. [[Paper](https://dl.acm.org/doi/abs/10.1145/3770854.3783944)]
5. <mark>TV-RAG</mark> **"TV-RAG: Temporal-Aware and Semantic Entropy Weighted Long Video Retrieval"**. *Cao Z, He Y, Liu A, et al.*. ACM 2025. [[Paper](https://dl.acm.org/doi/abs/10.1145/3746027.3755873)]
6. <mark>DrVideo</mark> **"DrVideo: Document Retrieval Based Long Video Understanding"**. *Ma Z, Gou C, Shi H, et al.*. CVPR 2025. [[Paper](http://openaccess.thecvf.com/content/CVPR2025/html/Ma_DrVideo_Document_Retrieval_Based_Long_Video_Understanding_CVPR_2025_paper.html)]
7. <mark>MM-Embed</mark> **"MM-Embed: Universal Multimodal Retrieval with Multimodal LLMs"**. *Lin S C, Lee C, Shoeybi M, et al.*. ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/6d5d6afa9957cfc9142ba60e78a467e9-Abstract-Conference.html)]
8. <mark>Omni-Embed-Nemotron</mark> **"Omni-Embed-Nemotron: Unified Multimodal Retrieval Model"**. *Xu M, Zhou W, Babakhin Y, et al.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2510.03458)]
9. <mark>UniIR</mark> **"UniIR: Training and Evaluating Universal Multimodal Information Retrievers"**. *Wei C, Chen Y, Chen H, et al.*. ECCV 2024. [[Paper](https://link.springer.com/chapter/10.1007/978-3-031-73021-4_23)]
10. <mark>DSE</mark> **"DSE: Document Screenshot Embedding for Unified Visual and Text Retrieval"**. *Ma X, Lin S C, Li M, et al.*. EMNLP 2024. [[Paper](https://aclanthology.org/2024.emnlp-main.373/)]
11. <mark>M3DocRAG</mark> **"M3DocRAG: Multi-modal Retrieval for Multi-page Document Understanding"**. *Cho J, Mahata D, Irsoy O, et al.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2411.04952)]
12. <mark>URaG</mark> **"URaG: Unifying Retrieval and Generation in Multimodal LLMs"**. *Shi Y, Wang J, Shan Z, et al.*. AAAI 2026. [[Paper](https://ojs.aaai.org/index.php/AAAI/article/view/39729)]

### Cross-modal Retrieval
1. <mark>Generative Cross-modal Retrieval</mark> **"Generative Cross-modal Retrieval: Memorizing Images in Multimodal Language Models"**. *Li Y, Wang W, Qu L, et al.*. ACL 2024. [[Paper](https://aclanthology.org/2024.acl-long.639.pdf)]
2. <mark>Cross-modal Retrieval Survey</mark> **"Cross-modal Retrieval: Methods and Future Directions"**. *Wang T, Li F, Zhu L, et al.*. IEEE 2025. [[Paper](https://ieeexplore.ieee.org/abstract/document/10843094/)]
3. <mark>MuVR</mark> **"MuVR: Multi-modal Untrimmed Video Retrieval Benchmark"**. *Feng Y, Hu J, Lu Q, et al.*. NeurIPS 2025. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/2a80c10b1fd6a6488a96cc1f4fbacc84-Abstract-Datasets_and_Benchmarks_Track.html)]
4. <mark>ViMoRAG</mark> **"ViMoRAG: Video-based Retrieval-Augmented 3D Motion Generation"**. *Xu H, Xu G, Zheng Z, et al.*. NeurIPS 2025. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/312237ba5de457df7bc8f88d4de21c4c-Abstract-Conference.html)]
5. <mark>MMDocIR</mark> **"MMDocIR: Multi-modal Long Document Retrieval Benchmark"**. *Dong K, Chang Y, Goh X D, et al.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2501.08828)]

### Multimodal Web Agents
1. <mark>Explorer</mark> **"Explorer: Scaling Web Exploration with Multimodal Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2502.11357)]
2. <mark>AdaptAgent</mark> **"AdaptAgent: Adaptive Multimodal Web Agents with Dynamic Planning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2411.13451)]
3. <mark>OpenWebVoyager</mark> **"OpenWebVoyager: Building Multimodal Web Agents via Iterative Real-World Exploration"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2410.19609)]
4. <mark>InfoTech Assistant</mark> **"InfoTech Assistant: A Multimodal Agent for Technical Web Navigation"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.30005)]
5. <mark>GPT-4V Grounded Agent</mark> **"A Grounded Agent for Web Navigation with GPT-4V"**. *Anonymous.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2401.01614)]

---

## Benchmarks

### Text-based QA Bench
1. <mark>Natural Questions (NQ)</mark> **"Natural Questions: A Benchmark for Question Answering Research"**. *Kwiatkowski T, Palomaki J, Redfield O, et al.*. TACL 2019. [[Paper](https://aclanthology.org/Q19-1026/)]
2. <mark>TriviaQA</mark> **"TriviaQA: A Large Scale Distantly Supervised Challenge Dataset for Reading Comprehension"**. *Joshi M, Choi E, Weld D, et al.*. ACL 2017. [[Paper](https://arxiv.org/abs/1705.03551)]
3. <mark>HotpotQA</mark> **"HotpotQA: A Dataset for Diverse, Explainable Multi-hop Question Answering"**. *Yang Z, Qi P, Zhang S, et al.*. EMNLP 2018. [[Paper](https://arxiv.org/abs/1809.09600)]
4. <mark>FEVER</mark> **"FEVER: a Large-scale Dataset for Fact Extraction and VERification"**. *Thorne J, Vlachos A, Christodoulopoulos C, et al.*. NAACL 2018. [[Paper](https://arxiv.org/abs/1803.05355)]
5. <mark>2WikiMultiHopQA</mark> **"Constructing A Multi-hop QA Dataset for Comprehensive Evaluation of Reasoning Steps"**. *Ho X, Nguyen A K D, Sugawara S, et al.*. COLING 2020. [[Paper](https://arxiv.org/abs/2011.01060)]
6. <mark>KILT</mark> **"KILT: a Benchmark for Knowledge Intensive Language Tasks"**. *Petroni F, Piktus A, Fan A, et al.*. NAACL 2021. [[Paper](https://arxiv.org/abs/2009.02252)]
7. <mark>TREC Health</mark> **"TREC Health Misinformation Track"**. *Clarke C L A, Maistro M, Smucker M D, et al.*. TREC 2021. [[Paper](https://trec-health-misinfo.github.io/)]
8. <mark>MuSiQue</mark> **"MuSiQue: Multihop Questions via Single-hop Question Composition"**. *Trivedi H, Balasubramanian N, Khot T, et al.*. TACL 2022. [[Paper](https://arxiv.org/abs/2108.00573)]
9. <mark>PopQA</mark> **"PopQA: A Large-scale Open-domain Question Answering Dataset"**. *Mallen A, Asai A, Zhong V, et al.*. ACL 2023. [[Paper](https://arxiv.org/abs/2305.13957)]
10. <mark>TART</mark> **"TART: Task-Aware Retrieval with Instructions"**. *Asai A, Schick T, Lewis P, et al.*. ACL 2023. [[Paper](https://aclanthology.org/2023.findings-acl.225/)]
11. <mark>GAIA</mark> **"GAIA: a Benchmark for General AI Assistants"**. *Mialon G, Fourrier C, Swift C, et al.*. ICLR 2024. [[Paper](https://arxiv.org/abs/2311.12983)]
12. <mark>MultiHop-RAG</mark> **"MultiHop-RAG: Benchmarking Retrieval-Augmented Generation for Multi-Hop Queries"**. *Tang Y, Yang Y.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2401.15391)]
13. <mark>RAGBench</mark> **"RAGBench: Explainable Benchmark for Retrieval-Augmented Generation Systems"**. *Friel R, Belyi M, Sanyal A.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2407.11005)]
14. <mark>LitSearch</mark> **"LitSearch: A Benchmark for Real-World Academic Literature Search"**. *Ajith A, Xia M, Chevalier A, et al.*. EMNLP 2024. [[Paper](https://aclanthology.org/2024.emnlp-main.840/)]
15. <mark>MAIR</mark> **"MAIR: Massive Instruction-based Retrieval Benchmark"**. *Sun W, Shi Z, Long W J, et al.*. EMNLP 2024. [[Paper](https://aclanthology.org/2024.emnlp-main.778/)]
16. <mark>BrowseComp</mark> **"BrowseComp: A Benchmark for Browsing-based Complex Question Answering"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2504.12516)]
17. <mark>BrowseComp-ZH</mark> **"BrowseComp-ZH: A Chinese Benchmark for Browsing-based Complex QA"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2504.19314)]
18. <mark>Mind2Web 2</mark> **"Mind2Web 2: Towards Generalist Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.21506)]
19. <mark>BRIGHT</mark> **"BRIGHT: A Realistic and Challenging Benchmark for Reasoning-Intensive Retrieval"**. *Su H, Yen H, Xia M, et al.*. ICLR 2025. [[Paper](https://proceedings.iclr.cc/paper_files/paper/2025/hash/7a0f8055c838df8e62329a76c7c6403d-Abstract-Conference.html)]
20. <mark>LiveRAG Challenge</mark> **"LiveRAG Challenge: Dynamic RAG Evaluation at SIGIR 2025"**. *Carmel D, Filice S, Horowitz G, et al.*. SIGIR 2025. [[Paper](https://dl.acm.org/doi/abs/10.1145/3726302.3733591)]
21. <mark>Ragnarök</mark> **"Ragnarök: A Reusable Framework and Baselines for TREC 2024 RAG Track"**. *Pradeep R, Thakur N, Sharifymoghaddam S.*. ECIR 2025. [[Paper](https://link.springer.com/chapter/10.1007/978-3-031-88708-6_9)]

### Web Agent Bench
1. <mark>Mind2Web</mark> **"Mind2Web: Towards a Generalist Agent for the Web"**. *Deng X, Gu Y, Zheng B, et al.*. NeurIPS 2023. [[Paper](https://arxiv.org/abs/2306.06070)]
2. <mark>WebArena</mark> **"WebArena: A Realistic Web Environment for Building Autonomous Agents"**. *Zhou S, Xu F, Zhu H, et al.*. ICLR 2024. [[Paper](https://arxiv.org/abs/2307.13854)]
3. <mark>AgentHarm</mark> **"AgentHarm: A Comprehensive Benchmark for Measuring LLM Agent Harmfulness"**. *Andriushchenko M, Souly A, Dziemian M.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2410.09024)]
4. <mark>Agent-SafetyBench</mark> **"Agent-SafetyBench: Comprehensive Safety Evaluation for LLM Agents"**. *Zhang Z, Cui S, Lu Y, et al.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2412.14470)]
5. <mark>R-Judge</mark> **"R-Judge: Benchmarking Safety Risk Awareness of LLM Agents"**. *Yuan T, He Z, Dong L, et al.*. EMNLP 2024. [[Paper](https://aclanthology.org/2024.findings-emnlp.79/)]
6. <mark>RedCode</mark> **"RedCode: A Platform for Risk Evaluation of Code Agent Execution and Generation"**. *Guo C, Liu X, Xie C, et al.*. NeurIPS 2024. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2024/hash/bfd082c452dffb450d5a5202b0419205-Abstract-Datasets_and_Benchmarks_Track.html)]
7. <mark>WebChoreArena</mark> **"WebChoreArena: Evaluating Web Agents on Daily Chores"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50001)]
8. <mark>WebCanvas</mark> **"WebCanvas: Benchmarking Web Agents for Online Task Completion"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2406.12373)]
9. <mark>TurkingBench</mark> **"TurkingBench: A Benchmark for Web Agents on Crowdsourcing Platforms"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2403.11905)]
10. <mark>BearCubs</mark> **"BearCubs: A Benchmark for Evaluating Web Agents on Complex Tasks"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2503.07919)]
11. <mark>REAL</mark> **"REAL: A Representative Benchmark for Web Agent Evaluation"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50005)]
12. <mark>DeepShop</mark> **"DeepShop: A Benchmark for Shopping Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50006)]
13. <mark>SafeArena</mark> **"SafeArena: Evaluating the Safety of Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2503.04957)]
14. <mark>CVE-Bench</mark> **"CVE-Bench: A Benchmark for Cybersecurity Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50008)]
15. <mark>WASP</mark> **"WASP: Web Agent Safety and Privacy Benchmark"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50009)]
16. <mark>Open CaptchaWorld</mark> **"Open CaptchaWorld: A Benchmark for CAPTCHA Solving Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50010)]
17. <mark>OS-Harm</mark> **"OS-Harm: A Safety Evaluation Benchmark for Computer-Using Agents"**. *Kuntz T, Duzan A, Zhao H, et al.*. NeurIPS 2025. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/4009bff0cd87ba2203c8e3a2f082aaec-Abstract-Datasets_and_Benchmarks_Track.html)]
18. <mark>AgentAuditor</mark> **"AgentAuditor: Human-Level Safety and Security Evaluation for Agents"**. *Luo H, Dai S, Ni C, et al.*. NeurIPS 2025. [[Paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3dc85735f6e2fcf093e67b134fa00d21-Abstract-Conference.html)]
19. <mark>Tool Retrieval Benchmark</mark> **"Tool Retrieval Benchmark: Evaluating LLM Tool Retrieval Capabilities"**. *Shi Z, Wang Y, Yan L, et al.*. ACL 2025. [[Paper](https://aclanthology.org/2025.findings-acl.1258/)]

### Multimodal Search Bench
1. <mark>MMSearch</mark> **"MMSearch: Benchmarking the Potential of Large Models as Multi-modal Search Engines"**. *Dong J, Wang P, Liu Z, et al.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2409.12959)]
2. <mark>VisualWebArena</mark> **"VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks"**. *Koh J Y, Lo R, Jang L, et al.*. NeurIPS 2024. [[Paper](https://arxiv.org/abs/2401.13649)]
3. <mark>LIVEVQA</mark> **"LIVEVQA: Live Visual Question Answering"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2504.05288)]
4. <mark>MRAMG-Bench</mark> **"MRAMG-Bench: A Multimodal Retrieval-Augmented Multimodal Generation Benchmark"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2502.04176)]

---

## Software and Products

### Global General-Purpose
1. <mark>ChatGPT Deep Research</mark> **OpenAI**. 2025. [[Website](https://openai.com/index/introducing-deep-research/)]
2. <mark>Perplexity Deep Research</mark> **Perplexity AI**. 2025. [[Website](https://www.perplexity.ai/hub/blog/introducing-deep-research)]
3. <mark>You.com</mark> **You.com**. 2024. [[Website](https://you.com/)]
4. <mark>Gemini Deep Research</mark> **Google DeepMind**. 2025. [[Website](https://blog.google/products/gemini/google-gemini-deep-research/)]

### Chinese Market
1. <mark>Doubao</mark> **ByteDance**. 2025. [[Website](https://www.doubao.com/)]
2. <mark>Yuanbao</mark> **Tencent**. 2025. [[Website](https://yuanbao.tencent.com/)]
3. <mark>Nano AI</mark> **Nano**. 2025. [[Website](https://nanoai.ai/)]
4. <mark>Kimi</mark> **Moonshot AI**. 2025. [[Website](https://kimi.moonshot.cn/)]
5. <mark>DeepSeek Search</mark> **DeepSeek**. 2025. [[Website](https://chat.deepseek.com/)]
6. <mark>Quark DeepSearch</mark> **Alibaba**. 2025. [[Website](https://quark.cn/)]

### Domain-Specific
1. <mark>MediSearch</mark> **MediSearch**. 2025. [[Website](https://medisearch.io/)]
2. <mark>Devv.ai</mark> **Devv.ai**. 2025. [[Website](https://devv.ai/)]
3. <mark>Consensus</mark> **Consensus**. 2025. [[Website](https://consensus.app/)]

### Integrated Assistants
1. <mark>WallesAI</mark> **WallesAI**. 2025. [[Website](https://walles.ai/)]
2. <mark>Bing Chat</mark> **Microsoft**. 2024. [[Website](https://www.bing.com/chat)]

---

*Last Updated: 2026-07-31*
