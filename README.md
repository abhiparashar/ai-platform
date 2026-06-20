# ai-platform

A production-grade AI/LLM engineering portfolio, built as a monorepo. Five projects, built in
strict order, each one production-grade before moving to the next:

1. `packages/llm-core` — shared Anthropic + Bedrock provider library
2. `services/tool-service` — structured-output FastAPI API
3. `services/rag-pipeline` — RAG retrieval + evaluation
4. `benchmarks/vector-index-from-scratch` — hand-built ANN index vs. pgvector
5. `services/seccopilot` — capstone: a LangGraph security-alert agent, deployed to AWS

Managed as a [uv workspace](https://docs.astral.sh/uv/concepts/projects/workspaces/) — one
lockfile, one pinned Python version (3.11), shared `ruff`/`mypy` config at the root.
