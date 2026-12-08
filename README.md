<p align="center">
  <img src="assets/banner.svg" alt="Sonpaorong M. — AI Engineer and Software Developer. AI systems, from the agent loop to the GPU." width="100%">
</p>

<p align="center">
  <a href="https://sonpaorong-m.vercel.app/"><img src="assets/badge-portfolio.svg" alt="Portfolio" height="40"></a>&nbsp;
  <a href="https://sonpaorong-m.vercel.app/blog"><img src="assets/badge-blog.svg" alt="Blog" height="40"></a>&nbsp;
  <a href="https://www.linkedin.com/in/sonpaorong-m/"><img src="assets/badge-linkedin.svg" alt="LinkedIn" height="40"></a>
</p>

I build AI systems that hold up in production, and I care about the whole path: what context an agent sees, how that context is retrieved, and how fast the model behind it can serve it. My work spans GraphRAG over knowledge graphs, LLM pipelines with guardrails and validated structured output, and self-hosted inference on vLLM. Currently a Software Developer (AI/LLM systems), building AI-native tools on locally hosted models.

## What I work on

| Retrieval and knowledge graphs | LLM pipelines and agents | Self-hosted inference |
| :--- | :--- | :--- |
| GraphRAG, hybrid BM25 and vector search, Text-to-Cypher, Neo4j | Prompt-injection guardrails, schema-validated output, streaming, context budgets | vLLM and Ollama, quantized models, TTFT and TPOT benchmarking, KV-cache tuning |

## Selected work

| Project | What it does |
| :--- | :--- |
| [**GraphRAG threat-intelligence agent**](https://sonpaorong-m.vercel.app/projects/graphrag-threat-intelligence-agent) | Multi-hop Q&A over a Neo4j cyber-threat knowledge graph, fusing BM25, vector search and graph traversal |
| [**UCKG data orchestration pipeline**](https://sonpaorong-m.vercel.app/projects/uckg-data-orchestration-pipeline) | ETL from raw API, CSV, XML and JSON into graph nodes and embeddings, queried with Text-to-Cypher and GraphRAG |
| **Self-hosted prompt-refinement app** | Production .NET app on vLLM with an injection-guarded LLM pipeline. Model picked by benchmark: 20/20 guardrail, ~515 tok/s, 460 ms TTFT on an 8 GB GPU |
| **Invoice-processing system** | LLM extraction pipeline: 80% less processing time across 20,871 invoices at 95% accuracy |
| [**Meet Me**](https://sonpaorong-m.vercel.app/projects/meet-me) | Team-led scheduling app with real-time chat (FastAPI, MongoDB, Flutter) |
| [**Agent-challenge bots**](https://sonpaorong-m.vercel.app/projects/hunt-the-wampus-agent-challenge) | C++ game bots, ported to TypeScript and playable in the browser |

Full write-ups, diagrams and demos are on my [portfolio](https://sonpaorong-m.vercel.app/projects).

## From the agent loop to the GPU

What I've built at each layer, and what I'm learning next:

| Layer | Hands-on | Learning next |
| :--- | :--- | :--- |
| **Agents** | Multi-stage LLM pipeline: schema-constrained pre-pass, classification, guardrail-last system prompt, streaming with fallbacks | Agent harness design, tool use, multi-agent orchestration |
| **Memory and context** | Context trimming to a token budget, separate sampling settings and timeouts per call type | Short- and long-term memory, write and read policies, compaction |
| **Retrieval** | GraphRAG on Neo4j fusing BM25, vector search and graph traversal, with retrieval evaluation | Reranking and evaluation that measures what the model actually received |
| **Inference serving** | Ollama to vLLM migration; quantized models (NVFP4, AWQ, W8A8) benchmarked for TTFT, TPOT and throughput; concurrency sweeps and KV-cache tuning | Continuous batching and PagedAttention internals, prefill and decode scheduling |
| **GPU compute** | Single-GPU sizing: VRAM split between weights and KV cache on an 8 GB card | Tensor and pipeline parallelism, splitting layers across GPUs, cluster serving |

## Writing and diagrams

I write about how an agent harness controls the context a model sees, and why that decides reliability: context as a compounding cost, short- and long-term memory, and retrieval that pulls the right context instead of more noise. Animated diagrams and posts are on [LinkedIn](https://www.linkedin.com/in/sonpaorong-m/) and the [blog](https://sonpaorong-m.vercel.app/blog).

## Tech stack

| | |
| :--- | :--- |
| **Languages** | <img src="https://img.shields.io/badge/Python-2e2e2e?style=flat-square&logo=python&logoColor=C4E326" alt="Python"/> <img src="https://img.shields.io/badge/TypeScript-2e2e2e?style=flat-square&logo=typescript&logoColor=C4E326" alt="TypeScript"/> <img src="https://img.shields.io/badge/C%2B%2B-2e2e2e?style=flat-square&logo=cplusplus&logoColor=C4E326" alt="C++"/> <img src="https://img.shields.io/badge/C%23-2e2e2e?style=flat-square&logo=c-sharp&logoColor=C4E326" alt="C#"/> |
| **AI and retrieval** | <img src="https://img.shields.io/badge/Claude-2e2e2e?style=flat-square&logo=claude&logoColor=C4E326" alt="Claude"/> <img src="https://img.shields.io/badge/Ollama-2e2e2e?style=flat-square&logo=ollama&logoColor=C4E326" alt="Ollama"/> <img src="https://img.shields.io/badge/vLLM-2e2e2e?style=flat-square" alt="vLLM"/> <img src="https://img.shields.io/badge/Hugging%20Face-2e2e2e?style=flat-square&logo=huggingface&logoColor=C4E326" alt="Hugging Face"/> <img src="https://img.shields.io/badge/LangChain-2e2e2e?style=flat-square&logo=langchain&logoColor=C4E326" alt="LangChain"/> <img src="https://img.shields.io/badge/Neo4j-2e2e2e?style=flat-square&logo=neo4j&logoColor=C4E326" alt="Neo4j"/> |
| **Backend and data** | <img src="https://img.shields.io/badge/FastAPI-2e2e2e?style=flat-square&logo=fastapi&logoColor=C4E326" alt="FastAPI"/> <img src="https://img.shields.io/badge/.NET-2e2e2e?style=flat-square&logo=dotnet&logoColor=C4E326" alt=".NET"/> <img src="https://img.shields.io/badge/PostgreSQL-2e2e2e?style=flat-square&logo=postgresql&logoColor=C4E326" alt="PostgreSQL"/> <img src="https://img.shields.io/badge/MongoDB-2e2e2e?style=flat-square&logo=mongodb&logoColor=C4E326" alt="MongoDB"/> |
| **Frontend and apps** | <img src="https://img.shields.io/badge/Next.js-2e2e2e?style=flat-square&logo=nextdotjs&logoColor=C4E326" alt="Next.js"/> <img src="https://img.shields.io/badge/Flutter-2e2e2e?style=flat-square&logo=flutter&logoColor=C4E326" alt="Flutter"/> |
| **Cloud and deploy** | <img src="https://img.shields.io/badge/Docker-2e2e2e?style=flat-square&logo=docker&logoColor=C4E326" alt="Docker"/> <img src="https://img.shields.io/badge/AWS-2e2e2e?style=flat-square&logo=amazonwebservices&logoColor=C4E326" alt="AWS"/> <img src="https://img.shields.io/badge/Vercel-2e2e2e?style=flat-square&logo=vercel&logoColor=C4E326" alt="Vercel"/> |

## Education

- B.S. Computer Science, Angelo State University
- B.A. English for Professional Communication, Institute of Foreign Languages, Royal University of Phnom Penh
