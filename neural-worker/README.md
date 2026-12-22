# NeuroLife SIOX Hosted Neural Worker

Sovereign neural execution worker for NeuroLife NODE_CLOUD.

## Runtime

Ollama-based local neural inference.

Default text model: `qwen2.5:3b`

Default embedding model: `nomic-embed-text`

## Network security

The Compose configuration binds host port 11434 to loopback only:

`127.0.0.1:11434`

Do not change this to `0.0.0.0:11434` or publish the Ollama API directly to the internet. Ollama's API in this configuration does not provide the application-level authentication required for a public service. Remote NeuroLife services must reach it only through a separately authenticated, allowlisted private gateway with TLS, request limits, and service identity validation.

## Local endpoints

Base URL:

`http://127.0.0.1:11434`

Ollama health/model discovery: `GET /api/tags`

Text generation: `POST /api/chat`

Embeddings: `POST /api/embed`

OpenAI-compatible routes are available through supported Ollama compatibility endpoints.

## NeuroLife configuration

Adapter: `OLLAMA`

Base URL: `http://127.0.0.1:11434`

Text model: `qwen2.5:3b`

Embedding model: `nomic-embed-text`

This worker is not considered ACTIVE_PROVEN until NODE_CLOUD Hosted Neural Compute certification succeeds.

External provider use by this worker: NONE
