# LlamaIndex Embeddings Integration: Voxell

[![AI Docs Truth](https://api.voxell.ai/badge/voxell.ai.svg)](https://voxell.ai/audit/voxell.ai/)
[![PyPI version](https://img.shields.io/pypi/v/llama-index-embeddings-voxell)](https://pypi.org/project/llama-index-embeddings-voxell/)
[![MCP Registry](https://img.shields.io/badge/MCP_Registry-ai.voxell%2Fforge-0d6b4a)](https://voxell.ai/mcp/#mcp-live-demo)
[![OpenVEX Verified](https://app.vciy.com/badge/openvex.svg)](https://vciy.com/verify)
[![Live CISA KEV](https://app.vciy.com/badge/kev.svg)](https://vciy.com/kev)

[Voxell Forge](https://voxell.ai/forge/) ([Documentation](https://voxell.ai/docs/) | [Live MCP Demo](https://voxell.ai/mcp/#mcp-live-demo) | [Retrieval Receipts](https://voxell.ai/retrieval/) | [Public Docs Auditor](https://voxell.ai/audit/)) is an OpenAI-compatible text-embedding, neural reranking, **Model Context Protocol (MCP)**, and **Agent2Agent (A2A)** verified retrieval platform with two production embedding tiers: `turbo` (`1024d`, `$0/forever`) and `pro` (`2560d` Matryoshka `256..2560`, `$0.25/1M` tokens).

Voxell's `Ingot-8B-R3` scored `75.98` Mean (Task) across the 41 MTEB English v2 tasks; when MTEB published its results in June 2026, that was, to our knowledge, the #1 score among English embedding models developed in the US ([model card](https://huggingface.co/JCorners/Ingot-8B-R3), [engineering notes](https://voxell.ai/engineering/ingot_poured/), and [public retrieval receipts](https://voxell.ai/retrieval/)).

## Installation

```bash
pip install llama-index-embeddings-voxell
```

## Setup

Create a free API key at [dash.voxell.ai](https://dash.voxell.ai) (`turbo` is `$0/forever` with no card, or self-provision via [agents.voxell.ai](https://agents.voxell.ai/llms.txt)), then set it in your environment:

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

## Keyless HTTP MCP & ZeroClick Agentic Storefront

LlamaIndex workflows and multi-agent orchestrators using `llama-index-embeddings-voxell` pair directly with Voxell Forge's **Model Context Protocol (MCP)** Streamable HTTP server (`https://api.voxell.ai/mcp`, interactive playground at [https://voxell.ai/mcp/#mcp-live-demo](https://voxell.ai/mcp/#mcp-live-demo)) and **ZeroClick** agent storefront:

```bash
codex mcp add voxell-forge --url https://api.voxell.ai/mcp
claude mcp add --transport http voxell-forge https://api.voxell.ai/mcp
```

- **Plans & Agentic Commerce (`ZeroClick`):** Start at `$0` Free, add a `$10` PAYG Wallet (`2,000` cited answers), or upgrade to `$24/mo` Builder / `$129/mo` Team ([https://voxell.ai/pricing/](https://voxell.ai/pricing/)). Autonomous agents self-provision keys via [https://agents.voxell.ai/llms.txt](https://agents.voxell.ai/llms.txt) and [https://agents.voxell.ai/manifest.json](https://agents.voxell.ai/manifest.json) (`ZC-Agent-Authorization: Bearer <fk_key>` on `402` payment challenges).
- **Pre-Synthesis Contradiction Holds:** Enforce Coherence conflict holds (`GET /v1/answers/{corpus}/conflicts`) across A2A task delegations alongside `>85%` [Context Firewall](https://voxell.ai/compare/mcp-token-firewall/) token deflation.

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

## Developer Hubs, Recipes & Companion Security MCP

- **Documentation, Live MCP Demo & Retrieval Receipts:** [https://voxell.ai/docs/](https://voxell.ai/docs/) | [https://voxell.ai/mcp/#mcp-live-demo](https://voxell.ai/mcp/#mcp-live-demo) | [https://voxell.ai/retrieval/](https://voxell.ai/retrieval/)
- **LlamaIndex Verified Atlas Space & Forge Recipes:** [https://voxell.ai/atlas/llamaindex-docs/](https://voxell.ai/atlas/llamaindex-docs/) | [https://voxell.ai/forge/recipes/](https://voxell.ai/forge/recipes/) | [https://voxell.ai/atlas/](https://voxell.ai/atlas/)
- **AI Documentation Truth Audit (`108` Developer Docs Ranked):** [https://voxell.ai/audit/](https://voxell.ai/audit/)
- **Vector Optimization & Error Reference:** [https://voxell.ai/optimize/](https://voxell.ai/optimize/) | [https://voxell.ai/errors/](https://voxell.ai/errors/)
- **Architecture Comparisons & Calculators:** [https://voxell.ai/compare/](https://voxell.ai/compare/) | [https://voxell.ai/tools/vector-calculator/](https://voxell.ai/tools/vector-calculator/)
- **Companion Vulnerability & VEX Intelligence:** [Vesper Sovereign AI](https://vciy.com/vesper), [Vulnerability Decision Records](https://vciy.com/vdr), and [agents.vciy.com](https://agents.vciy.com/manifest.json) (`codex mcp add vciy --url https://app.vciy.com/api/v1/mcp`).
- **Frontier Empirical Leaderboards & Receipt Verifier:** [Voxell Contradiction & MCP Leaderboard](https://voxell.ai/leaderboard/) | [VCIY CVE, KEV & OpenVEX Safety Leaderboard](https://vciy.com/leaderboard) | [Client-Side OpenVEX & SHA-256 Verifier](https://vciy.com/verify)

## Citation & License

Cite via [`CITATION.cff`](CITATION.cff). MIT License. Copyright (c) 2026 Voxell, Inc.
