# LlamaIndex Embeddings Integration: Voxell

[Voxell Forge](https://voxell.ai/forge/) is an OpenAI-compatible text-embedding and cited-retrieval platform with two production embedding tiers: `turbo` (`1024d`, `$0` forever) and `pro` (`2560d` Matryoshka `256..2560`, `$0.25/1M` tokens).

Voxell's Ingot-8B-R3 ranks #1 for English on the public MTEB leaderboard (English v2), with a 75.98 mean task score across 41 tasks. See the [model card](https://huggingface.co/JCorners/Ingot-8B-R3) and [public retrieval receipts](https://voxell.ai/retrieval/).

## Installation

```bash
pip install llama-index-embeddings-voxell
```

## Setup

Create a free API key at [dash.voxell.ai](https://dash.voxell.ai) (`turbo` is free forever with no card), then set it in your environment:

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
| `turbo` | 1024 | `$0` forever (free tier, rate-limited, MRL `256..1024`) |
| `pro` | 2560 | `$0.25/1M` tokens (Matryoshka `256..2560`) |

## Shorter vectors with Matryoshka

Pass `dimensions` to receive a shorter, re-normalized vector for a smaller index with minimal quality loss:

```python
emb = VoxellEmbedding(model="pro", dimensions=512)
short_vector = emb.get_query_embedding("a compact embedding")
```

## Async

```python
vector = await emb.aget_text_embedding("async text")
```

## Documentation, Benchmarks & Zero-Install MCP

- **Voxell Forge Overview:** [https://voxell.ai/forge/](https://voxell.ai/forge/)
- **Pricing & Forge Local Sovereign VPC (`< 14 GB` single GPU):** [https://voxell.ai/pricing/](https://voxell.ai/pricing/)
- **LLM Technical Authority Map (`/llms.txt`):** [https://voxell.ai/llms.txt](https://voxell.ai/llms.txt)
- **Zero-Install Remote HTTP MCP (`forge_xray_audit` & `forge_bakeoff_compare`):** [https://api.voxell.ai/mcp/try](https://api.voxell.ai/mcp/try) (stdio package: [`@voxell/forge-mcp`](https://github.com/VoxellInc/forge-mcp))
- **Migrate from OpenAI `text-embedding-3-large`:** [https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/](https://voxell.ai/compare/migrate-from-openai-text-embedding-3-large/)
- **Vertex AI Search vs Forge Sovereign VPC:** [https://voxell.ai/compare/vertex-ai-search-vs-forge-vpc/](https://voxell.ai/compare/vertex-ai-search-vs-forge-vpc/)

## License

MIT (c) Voxell, Inc.
