# Hi, I'm YoungIn Shin

**Software Engineer (Backend / LLM Application)**  
Computer Science at Soongsil University, graduating Feb 2027

I build LLM-backed services and trace their outputs until I can explain why they are right.

- Fixed garbled LLM output by tracing input, tokenization and inference step by step, instead of swapping models
- Built the async FastAPI backend that connects a knowledge-graph-constrained UI generation engine to its frontend
- Contact: shinyoungin4137@gmail.com

---

## Featured Projects

### [LoL Strategic Expert Agent](https://github.com/shinyoungin4137/lol_strategic_agent) (RAG + RAFT-LoRA)
Solo project, 2026.03 – 2026.06 | `Python` `Mistral-7B-v0.3` `LoRA` `FAISS` `BGE-M3` `Gradio`

- Two-stage retrieval: BGE-M3 candidates re-ranked by a cross-encoder (bge-reranker-v2-m3)
- RAFT-style training data (oracle + distractor documents) grew examples from 519 to 1,268 at zero extra API cost
- Traced broken outputs to a tokenizer mismatch between the training and inference base models, then unified on Mistral-7B-v0.3
- Compared base, RAG and RAG+RAFT-LoRA; the LoRA adapter is on Hugging Face and the pipeline reproduces in Colab
- [Demo video](https://www.youtube.com/watch?v=tbED2T05VFA) | [Model](https://huggingface.co/younginAI/mistral-lol-agent)

### OgenWorld: runtime UI generation constrained by a knowledge graph
Team of 4, 2026.03 – 2026.06 | My role: backend and engine integration | `FastAPI` `Uvicorn` `LangGraph` `LangChain`

- Users describe what is hard to use in plain language, and the system returns an adapted UI (font size, contrast, layout) at runtime
- The team encoded design rules and component constraints as a knowledge graph; a UI is returned only after graph BFS with pruning and an LLM-as-a-Judge check
- I built the async FastAPI backend that passes user requests to the LangGraph engine and delivers the generated JSON UI spec to the frontend
- Selected for a university project grant

### GitHub Actions supply-chain risk detector (PoC)
Team project, 2025.10 – 2025.11 | `GitHub Actions` `YAML`

- Analyzed the four-step attack chain of the tj-actions/changed-files incident (CVE-2025-30066)
- Built a PoC that parses workflow YAML and flags third-party actions referenced by mutable tags
- Confirmed that references pinned to a full commit SHA are unaffected when a tag is moved

### [BERT Fine-tuning for Sentiment Analysis](https://github.com/shinyoungin4137/Bert_base_sentiment_analysis) (IMDB)
Solo research, 2025.10 – 2025.11 | `PyTorch` `Hugging Face Transformers`

- Step-by-step ablation of LLRD, SWA, label smoothing, FP16 mixed precision and gradient accumulation
- Raised test accuracy from 92.11% to 94.70%

---

## Tech Stack

<div align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=Python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=FastAPI&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=LangChain&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=LangGraph&logoColor=white"/>
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=PyTorch&logoColor=white"/>
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=HuggingFace&logoColor=black"/>
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=Git&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=GitHubActions&logoColor=white"/>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=Linux&logoColor=black"/>
</div>
