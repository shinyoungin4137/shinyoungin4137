<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1b2d4f,100:3f6fb5&height=200&section=header&text=YoungIn%20Shin&fontSize=46&fontColor=ffffff&fontAlignY=36&desc=Software%20Engineer%20%7C%20Backend%20%2F%20LLM%20Application&descSize=17&descAlignY=58" width="100%"/>

**I build LLM-backed services and trace their outputs until I can explain why they are right.**

<a href="mailto:shinyoungin4137@gmail.com"><img src="https://img.shields.io/badge/Email-shinyoungin4137%40gmail.com-1b2d4f?style=flat-square&logo=Gmail&logoColor=white"/></a>
<a href="https://huggingface.co/younginAI"><img src="https://img.shields.io/badge/Hugging%20Face-younginAI-FFD21E?style=flat-square&logo=HuggingFace&logoColor=black"/></a>
<img src="https://img.shields.io/badge/Soongsil%20Univ.-CS%2C%20Feb%202027-3f6fb5?style=flat-square"/>

</div>

## About

- **Backend for LLM services.** Built the async FastAPI layer that connects a knowledge-graph-constrained UI generation engine to its frontend.
- **Debugging to the root cause.** Fixed garbled LLM output by tracing input, tokenization and inference step by step, instead of swapping models.
- **Evidence over intuition.** Every model change ships with an ablation: base vs. RAG vs. RAG+LoRA, one technique at a time.

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### [LoL Strategic Expert Agent](https://github.com/shinyoungin4137/lol_strategic_agent)
**RAG + RAFT-LoRA** | Solo | 2026.03 – 2026.06

- Two-stage retrieval: BGE-M3 + cross-encoder re-ranking
- RAFT data with distractors: **519 → 1,268** examples, $0 extra API cost
- Root-caused a tokenizer mismatch between training and inference models
- Adapter on Hugging Face, reproducible in Colab

[Demo video](https://www.youtube.com/watch?v=tbED2T05VFA) | [Model](https://huggingface.co/younginAI/mistral-lol-agent)

</td>
<td width="50%" valign="top">

### OgenWorld
**Knowledge-graph-constrained runtime UI generation** | Team of 4 | 2026.03 – 2026.06

- Users describe what is hard to use; the system returns an adapted UI (font size, contrast, layout) at runtime
- Team engine: graph BFS + pruning, then an LLM-as-a-Judge check
- **My part:** async FastAPI backend that passes requests to the LangGraph engine and delivers the JSON UI spec
- Selected for a university project grant

</td>
</tr>
<tr>
<td width="50%" valign="top">

### GitHub Actions Supply-Chain Risk Detector
**Security PoC** | Team | 2025.10 – 2025.11

- Analyzed the 4-step attack chain of tj-actions/changed-files (CVE-2025-30066)
- PoC parses workflow YAML and flags actions referenced by mutable tags
- Confirmed full commit SHA pinning is unaffected when a tag moves

</td>
<td width="50%" valign="top">

### [BERT Fine-tuning for Sentiment Analysis](https://github.com/shinyoungin4137/Bert_base_sentiment_analysis)
**IMDB** | Solo research | 2025.10 – 2025.11

- Step-by-step ablation: LLRD, SWA, label smoothing, FP16, gradient accumulation
- Test accuracy **92.11% → 94.70%**

</td>
</tr>
</table>

## Tech Stack

| Area | Tools |
| --- | --- |
| **Backend** | <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=Python&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=FastAPI&logoColor=white"/> <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white"/> |
| **LLM / Retrieval** | <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=LangChain&logoColor=white"/> <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=LangGraph&logoColor=white"/> <img src="https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=Meta&logoColor=white"/> |
| **ML** | <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=PyTorch&logoColor=white"/> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=HuggingFace&logoColor=black"/> |
| **Tools** | <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=Git&logoColor=white"/> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=GitHubActions&logoColor=white"/> <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=Linux&logoColor=black"/> |

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:3f6fb5,100:1b2d4f&height=100&section=footer" width="100%"/>
