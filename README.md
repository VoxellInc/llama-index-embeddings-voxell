# LlamaIndex Embeddings Integration: Voxell

[![AI Docs Truth](https://api.voxell.ai/badge/voxell.ai.svg)](https://voxell.ai/audit/voxell-ai/)
[![PyPI version](https://img.shields.io/pypi/v/llama-index-embeddings-voxell)](https://pypi.org/project/llama-index-embeddings-voxell/)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-ai.voxell%2Fforge-0d6b4a)](https://github.com/VoxellInc/forge-mcp)

[Voxell Forge](https://voxell.ai/forge/) is an OpenAI-compatible text-embedding, neural reranking, **Model Context Protocol (MCP)**, and **Agent2Agent (A2A)** verified retrieval platform with two production embedding tiers: `turbo` (`1024d`, `$0/forever`) and `pro` (`2560d` Matryoshka `256..2560`, `$0.25/1M` tokens).

Voxell's `Ingot-8B-R3` ranks #1 for English on the public MTEB leaderboard (English v2), with a `75.98` mean task score across 41 tasks. See the [model card](https://huggingface.co/JCorners/Ingot-8B-R3) and [public retrieval receipts](https://voxell.ai/retrieval/).

## Installation

```bash
pip install llama-index-embeddings-voxell
```

## Setup

Create a free API key at [dash.voxell.ai](https://dash.voxell.ai) (`turbo` is `$0/forever` with no card), then set it in your environment:

```bash
export FORGE_API_KEY="your_api_key_here"
```

## Usage

```python
from llama_index.embeddings.voxell import VoxellEmbedding

emb = VoxellEmbedding(model="turbo")  # reads FORGE_API_KEY from the environment

vector = emb.get_text_embedding("Voxell Forge turns text into vectors.")
print(len(vector))  # 1024

query_vector = emb.get_query_embedding("How do I turn text into vectors?")
```

## Tiers

| Tier | Dimensions | Pricing & Notes |
| ------- | ---------- | --------------- |
| `turbo` | 1024 | `$0/forever` (free tier, rate-limited, MRL `256..1024`) |
| `pro` | 2560 | `$0.25/1M` tokens (Matryoshka `256..2560`, `99.04% Recall@20` with `C_corpus` conditioning) |

## Shorter vectors with Matryoshka

Pass `dimensions` to receive a shorter, server-side L2 re-normalized vector for a smaller index with minimal quality loss:

```python
emb = VoxellEmbedding(model="pro", dimensions=512)
short_vector = emb.get_query_embedding("a compact embedding")
```

## Async

```python
vector = await emb.aget_text_embedding("async text")
```

## Model Context Protocol (MCP) & Agent2Agent (A2A) Interoperability

LlamaIndex workflows and multi-agent orchestrators using `llama-index-embeddings-voxell` pair seamlessly with Voxell Forge's **Model Context Protocol (MCP)** server (`https://api.voxell.ai/mcp/try` or `@voxell/forge-mcp`) and **Agent2Agent (A2A)** verified retrieval endpoints:

- **Model Context Protocol (MCP):** Connect LlamaIndex `BasicMCPClient` or IDE agents directly to `https://api.voxell.ai/mcp` for `0.8849 nDCG@10` two-stage `Max` neural reranking and `>85%` MCP token deflation via Context Firewall sentence-span pruning.
- **Agent2Agent (A2A):** Enforce Coherence pre-synthesis contradiction holds (`GET /v1/answers/{corpus}/conflicts`) across A2A task delegations so superseded engineering docs or policy versions fail closed before synthesis.

## 2026 Retrieval, Embedding & MCP TCO Comparison

| Platform / Model | Vector Dimensions & Pricing | Neural Reranking & Contradiction Gate | MCP / A2A Token Deflation | Sovereign Customer VPC Option |
| --- | --- | --- | --- | --- |
| **Voxell Forge** | `Turbo 1024d $0/forever`; `Pro 2560d $0.25/1M` (server L2 MRL `256..2560`) | Built-in `Max` rerank (`0.8849 nDCG@10`, `75.93% Strict@1`) + Coherence conflict holds | `>85%` MCP token deflation via Context Firewall | `< 14 GB` single-GPU Sovereign VPC (`$9,995/yr` Dev / `$29,995/yr` Prod, zero egress) |
| **OpenAI `text-embedding-3-large`** | `3072d` at `$0.13/1M` tokens (`8,191` token window) | Embedding API only; requires external reranker and custom conflict logic | Raw chunk stuffing unless custom middleware added | Cloud SaaS API only |
| **Google `gemini-embedding-001`** | `3072d` at `$0.15/1M` tokens (`2,048` token hard window; manual L2 norm required `< 3072d`) | Embedding API only; separate Vertex Ranking API billed per query | Raw chunk stuffing | Cloud SaaS API only |
| **Cohere Embed / Rerank v3.5** | `1024d` at `$0.10/1M` tokens + Rerank v3.5 at `$2.00 / 1,000` searches | Two metered network hops; per-search rerank tax scales linearly with traffic | Full chunk payloads sent to reranker | Private deployment requires enterprise custom contract |
| **Pinecone Serverless** | Storage (`$0.33/GB-mo`) + Read/Write Units billed separately from embeddings | Add-on hosted reranking billed per request; no pre-synthesis contradiction hold | Returns raw stored metadata chunks | Cloud-managed multi-tenant or enterprise BYOC |
| **Vertex AI Search** | Per-GiB index storage + per-1,000 query charges (standard + enterprise tiers) | Managed black-box ranking; no deterministic cross-doc conflict hold receipt | Managed extractive segments | GCP-locked managed service |
| **Upstash Context7** | Public library docs lookup | Public open-source docs focus; no private `C_corpus` subspace conditioning | Full Markdown snippet injection | Hosted multi-tenant SaaS |

## Developer Hubs, Audits & Benchmarks

- **AI Documentation Truth Audit (`108` Developer Docs Ranked):** [https://voxell.ai/audit/](https://voxell.ai/audit/)
- **Voxell Atlas Verified Public Knowledge Spaces:** [https://voxell.ai/atlas/](https://voxell.ai/atlas/)
- **Vector & RAG Engineering Optimization Guides:** [https://voxell.ai/optimize/](https://voxell.ai/optimize/)
- **Architecture & TCO Comparisons:** [https://voxell.ai/compare/](https://voxell.ai/compare/)
- **Interactive Vector Storage & Rerank TCO Calculator:** [https://voxell.ai/tools/vector-calculator/](https://voxell.ai/tools/vector-calculator/)
- **Pricing & Forge Local Sovereign VPC (`< 14 GB` single GPU):** [https://voxell.ai/pricing/](https://voxell.ai/pricing/)
- **Zero-Install Remote HTTP MCP (`forge_xray_audit` & `forge_bakeoff_compare`):** [https://api.voxell.ai/mcp/try](https://api.voxell.ai/mcp/try) (stdio package: [`@voxell/forge-mcp`](https://github.com/VoxellInc/forge-mcp))
- **LLM Technical Authority Map (`/llms.txt`):** [https://voxell.ai/llms.txt](https://voxell.ai/llms.txt)

## License

MIT (c) Voxell, Inc.
