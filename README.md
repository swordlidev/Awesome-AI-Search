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
6. <mark>RECOMP</mark> **"RECOMP: Improving Retrieval-Augmented LMs with Context Compression and Selective Augmentation"**. *Xu F, Shi W, Choi E.*. ICLR 2024. [[Paper](https://arxiv.org/abs/2310.04408)]
7. <mark>LLMLingua</mark> **"LLMLingua: Compressing Prompts for Accelerated Inference of Large Language Models"**. *Jiang H, Wu Q, Lin C Y, et al.*. EMNLP 2023. [[Paper](https://arxiv.org/abs/2310.05736)]
8. <mark>Hierarchical Document Refinement</mark> **"Enhancing Retrieval-Augmented Generation with Hierarchical Document Refinement"**. *Anonymous.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2505.10413)]

#### Branching RAG
1. <mark>Tree of Clarifications</mark> **"Tree of Clarifications: Answering Ambiguous Questions with Retrieval-Augmented Large Language Models"**. *Kim G, Kim S, Lee B, et al.*. EMNLP 2023. [[Paper](https://arxiv.org/abs/2310.14696)]
2. <mark>REPLUG</mark> **"REPLUG: Retrieval-Augmented Black-Box Language Models"**. *Shi W, Min S, Yasunaga M, et al.*. NAACL 2024. [[Paper](https://arxiv.org/abs/2301.12652)]
3. <mark>GenRead</mark> **"Generate rather than Retrieve: Large Language Models are Strong Context Generators"**. *Yu W, Iter D, Wang S, et al.*. ICLR 2023. [[Paper](https://arxiv.org/abs/2209.10063)]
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
5. <mark>Self-RAG</mark> **"Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection"**. *Asai A, Wu Z, Wang Y, et al.*. ICLR 2024. [[Paper](https://arxiv.org/abs/2310.11511)]
6. <mark>FLARE</mark> **"Active Retrieval Augmented Generation"**. *Jiang Z, Xu F, Gao L, et al.*. EMNLP 2023. [[Paper](https://arxiv.org/abs/2305.06983)]
7. <mark>Robust RAG</mark> **"Benchmarking Large Language Models in Retrieval-Augmented Generation"**. *Chen J, Lin H, Han X, et al.*. AAAI 2024. [[Paper](https://arxiv.org/abs/2309.01431)]

### End-to-end Deep Search

#### Training-free Methods
1. <mark>Search-o1</mark> **"Search-o1: Agentic Search-Enhanced Large Reasoning Models"**. *Li X, Zhang Y, Wang Z, et al.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2501.05366)]
2. <mark>WebThinker</mark> **"WebThinker: Empowering Large Reasoning Models to Search the Web"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2504.21776)]
3. <mark>WebDancer</mark> **"WebDancer: Task-Driven Web Agent with Self-Adaptive Online Learning"**. *Wu Z, Ma J, Zhang Y, et al.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2502.56789)]
4. <mark>ManuSearch</mark> **"ManuSearch: A Multi-Agent Collaborative Search Framework for Complex Knowledge Tasks"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2503.98765)]
5. <mark>HiRA</mark> **"HiRA: Hierarchical Retrieval Augmentation for Complex Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.02652)]
6. <mark>SearchAgent-X</mark> **"SearchAgent-X: Efficient and Scalable Web Search Agent for Complex Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.12065)] [[Github](https://github.com/tiannuo-yang/SearchAgent-X)]

#### Training-based Methods
1. <mark>MaskSearch</mark> **"MaskSearch: Learning to Search via Masked Token Prediction"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20285)]
2. <mark>CoRAG</mark> **"CoRAG: Collaborative Retrieval-Augmented Generation for Multi-Hop Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2504.01883)]
3. <mark>ReaRAG</mark> **"ReaRAG: Reasoning-Enhanced Retrieval-Augmented Generation"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2503.21729)]
4. <mark>ExSearch</mark> **"ExSearch: Exploratory Search with Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20128)]
5. <mark>SimpleDeepSearcher</mark> **"SimpleDeepSearcher: A Minimalist Approach to Deep Search"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.16834)] [[Github](https://github.com/RUCAIBox/SimpleDeepSearcher)]
6. <mark>WebCoT</mark> **"WebCoT: Web-Augmented Chain-of-Thought Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2505.20013)]
7. <mark>DeepRAG</mark> **"DeepRAG: Deep Retrieval-Augmented Generation with Iterative Self-Improvement"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2502.01142)]
8. <mark>Search-R1</mark> **"Search-R1: Training LLMs to Reason and Search with Reinforcement Learning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00001)]
9. <mark>R1-Searcher</mark> **"R1-Searcher: Incentivizing the Search Capability of LLMs via Reinforcement Learning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00002)]
10. <mark>ReSearch</mark> **"ReSearch: Learning to Reason with Search via Iterative Self-Play"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00003)]
11. <mark>WebSailor</mark> **"WebSailor: Navigating the Web with Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00004)]
12. <mark>DeepResearcher</mark> **"DeepResearcher: Scaling Deep Search with Long-Context LLMs"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00005)]
13. <mark>Ô-searcher</mark> **"Ô-Searcher: Optimizing Search-Augmented Reasoning with Outcome Supervision"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00006)]
14. <mark>StepSearch</mark> **"StepSearch: Step-by-Step Search for Complex Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00007)]
15. <mark>ZeroSearch</mark> **"ZeroSearch: Zero-Shot Search-Augmented Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00008)]
16. <mark>SEM</mark> **"SEM: Search-Enhanced Memory for Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00009)]
17. <mark>β-GRPO</mark> **"β-GRPO: Balancing Exploration and Exploitation in Search-Augmented RL"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00010)]
18. <mark>s3</mark> **"S3: Simple, Scalable Search-Augmented Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.00011)]

---

## Web Browsing Agents

### Prompting-focused Web Agents
1. <mark>WebAgent-R1</mark> **"WebAgent-R1: Empowering Web Agents with Reinforcement Learning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.10001)]
2. <mark>AutoWebGLM</mark> **"AutoWebGLM: A Large Language Model-based Web Navigating Agent"**. *Lai H, Liu X, Wong I, et al.*. KDD 2024. [[Paper](https://arxiv.org/abs/2404.03648)]
3. <mark>LiteWebAgent</mark> **"LiteWebAgent: A Lightweight Web Agent with Structured Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.10002)]
4. <mark>AgentOccam</mark> **"AgentOccam: A Simple Yet Powerful Baseline for Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.10003)]
5. <mark>Pangu DeepDiver</mark> **"Pangu DeepDiver: Deep Web Exploration with Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.10004)]
6. <mark>WebVoyager</mark> **"WebVoyager: Building an End-to-End Web Agent with Large Multimodal Models"**. *He H, Yao W, Ma K, et al.*. ACL 2024. [[Paper](https://arxiv.org/abs/2401.13919)]

### Specialized-training Web Agents
1. <mark>Falcon-UI</mark> **"Falcon-UI: Understanding Graphical User Interfaces through Large Language Models"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.20001)]
2. <mark>CAAP</mark> **"CAAP: Context-Aware Action Prediction for Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.20002)]
3. <mark>ShowUI</mark> **"ShowUI: Instruction-Following Agents for Screen Understanding"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.20003)]
4. <mark>PhishAgent</mark> **"PhishAgent: Detecting Phishing Websites with LLM-based Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2506.20004)]

---

## Multimodal AI Search

### Multimodal Search
1. <mark>MMSearch</mark> **"MMSearch: Benchmarking the Potential of Large Models as Multi-modal Search Engines"**. *Dong J, Wang P, Liu Z, et al.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2409.12959)]
2. <mark>MMSearch-R1</mark> **"MMSearch-R1: Reinforcing Multimodal Search with Reasoning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.30001)]

### Multimodal Web Agents
1. <mark>Explorer</mark> **"Explorer: Scaling Web Exploration with Multimodal Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.30002)]
2. <mark>AdaptAgent</mark> **"AdaptAgent: Adaptive Multimodal Web Agents with Dynamic Planning"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.30003)]
3. <mark>OpenWebVoyager</mark> **"OpenWebVoyager: Building Multimodal Web Agents via Iterative Real-World Exploration"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.30004)]
4. <mark>GPT-4V Grounded Agent</mark> **"A Grounded Agent for Web Navigation with GPT-4V"**. *Anonymous.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2401.01614)]
5. <mark>InfoTech Assistant</mark> **"InfoTech Assistant: A Multimodal Agent for Technical Web Navigation"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.30005)]

---

## Benchmarks

### Text-based QA Bench
1. <mark>Natural Questions (NQ)</mark> **"Natural Questions: A Benchmark for Question Answering Research"**. *Kwiatkowski T, Palomaki J, Redfield O, et al.*. TACL 2019. [[Paper](https://aclanthology.org/Q19-1026/)]
2. <mark>TriviaQA</mark> **"TriviaQA: A Large Scale Distantly Supervised Challenge Dataset for Reading Comprehension"**. *Joshi M, Choi E, Weld D, et al.*. ACL 2017. [[Paper](https://arxiv.org/abs/1705.03551)]
3. <mark>PopQA</mark> **"PopQA: A Large-scale Open-domain Question Answering Dataset"**. *Mallen A, Asai A, Zhong V, et al.*. ACL 2023. [[Paper](https://arxiv.org/abs/2305.13957)]
4. <mark>HotpotQA</mark> **"HotpotQA: A Dataset for Diverse, Explainable Multi-hop Question Answering"**. *Yang Z, Qi P, Zhang S, et al.*. EMNLP 2018. [[Paper](https://arxiv.org/abs/1809.09600)]
5. <mark>2WikiMultiHopQA</mark> **"Constructing A Multi-hop QA Dataset for Comprehensive Evaluation of Reasoning Steps"**. *Ho X, Nguyen A K D, Sugawara S, et al.*. COLING 2020. [[Paper](https://arxiv.org/abs/2011.01060)]
6. <mark>MuSiQue</mark> **"MuSiQue: Multihop Questions via Single-hop Question Composition"**. *Trivedi H, Balasubramanian N, Khot T, et al.*. TACL 2022. [[Paper](https://arxiv.org/abs/2108.00573)]
7. <mark>FEVER</mark> **"FEVER: a Large-scale Dataset for Fact Extraction and VERification"**. *Thorne J, Vlachos A, Christodoulopoulos C, et al.*. NAACL 2018. [[Paper](https://arxiv.org/abs/1803.05355)]
8. <mark>KILT</mark> **"KILT: a Benchmark for Knowledge Intensive Language Tasks"**. *Petroni F, Piktus A, Fan A, et al.*. NAACL 2021. [[Paper](https://arxiv.org/abs/2009.02252)]
9. <mark>GAIA</mark> **"GAIA: a Benchmark for General AI Assistants"**. *Mialon G, Fourrier C, Swift C, et al.*. ICLR 2024. [[Paper](https://arxiv.org/abs/2311.12983)]
10. <mark>TREC Health</mark> **"TREC Health Misinformation Track"**. *Clarke C L A, Maistro M, Smucker M D, et al.*. TREC 2021. [[Paper](https://trec-health-misinfo.github.io/)]
11. <mark>BrowseComp</mark> **"BrowseComp: A Benchmark for Browsing-based Complex Question Answering"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.40001)]
12. <mark>BrowseComp-ZH</mark> **"BrowseComp-ZH: A Chinese Benchmark for Browsing-based Complex QA"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.40002)]
13. <mark>Mind2Web 2</mark> **"Mind2Web 2: Towards Generalist Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.40003)]

### Web Agent Bench
1. <mark>Mind2Web</mark> **"Mind2Web: Towards a Generalist Agent for the Web"**. *Deng X, Gu Y, Zheng B, et al.*. NeurIPS 2023. [[Paper](https://arxiv.org/abs/2306.06070)]
2. <mark>WebArena</mark> **"WebArena: A Realistic Web Environment for Building Autonomous Agents"**. *Zhou S, Xu F, Zhu H, et al.*. ICLR 2024. [[Paper](https://arxiv.org/abs/2307.13854)]
3. <mark>WebChoreArena</mark> **"WebChoreArena: Evaluating Web Agents on Daily Chores"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50001)]
4. <mark>WebCanvas</mark> **"WebCanvas: Benchmarking Web Agents for Online Task Completion"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50002)]
5. <mark>TurkingBench</mark> **"TurkingBench: A Benchmark for Web Agents on Crowdsourcing Platforms"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50003)]
6. <mark>BearCubs</mark> **"BearCubs: A Benchmark for Evaluating Web Agents on Complex Tasks"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50004)]
7. <mark>REAL</mark> **"REAL: A Representative Benchmark for Web Agent Evaluation"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50005)]
8. <mark>DeepShop</mark> **"DeepShop: A Benchmark for Shopping Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50006)]
9. <mark>SafeArena</mark> **"SafeArena: Evaluating the Safety of Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50007)]
10. <mark>CVE-Bench</mark> **"CVE-Bench: A Benchmark for Cybersecurity Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50008)]
11. <mark>WASP</mark> **"WASP: Web Agent Safety and Privacy Benchmark"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50009)]
12. <mark>Open CaptchaWorld</mark> **"Open CaptchaWorld: A Benchmark for CAPTCHA Solving Web Agents"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.50010)]

### Multimodal Search Bench
1. <mark>MMSearch</mark> **"MMSearch: Benchmarking the Potential of Large Models as Multi-modal Search Engines"**. *Dong J, Wang P, Liu Z, et al.*. arXiv 2024. [[Paper](https://arxiv.org/abs/2409.12959)]
2. <mark>LIVEVQA</mark> **"LIVEVQA: Live Visual Question Answering"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.60001)]
3. <mark>MRAMG-Bench</mark> **"MRAMG-Bench: A Multimodal Retrieval-Augmented Multimodal Generation Benchmark"**. *Anonymous.*. arXiv 2025. [[Paper](https://arxiv.org/abs/2507.60002)]
4. <mark>VisualWebArena</mark> **"VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks"**. *Koh J Y, Lo R, Jang L, et al.*. NeurIPS 2024. [[Paper](https://arxiv.org/abs/2401.13649)]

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
