# Architecture
Documents -> chunking -> embeddings/BM25 -> hybrid retrieval -> reranker -> multi-agent answer -> JEV judge -> guardrails -> human validation -> Langfuse traces -> eval report.
MCP exposes controlled tools. Text-to-SQL is read-only, allowlist tables, limit rows, audit log.
Metrics: faithfulness, relevance, Recall@K, hallucination risk, cost, latency, refusal quality.
