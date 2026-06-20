# llm-core

Shared provider library for `ai-platform`: a single Protocol-based call surface over the
Anthropic API and AWS Bedrock (`converse` API), with retry/backoff, circuit breaking,
rate limiting, and OpenTelemetry tracing built in.

Consumed by `tool-service`, `rag-pipeline`, and `seccopilot` as a local workspace dependency.
