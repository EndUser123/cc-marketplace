# cc-skills-ai-api

AI provider skills for Claude Code — multi-provider LLM access, API gateways, usage monitoring, and quota management.

## Skills (14)

| Skill | Purpose |
|-------|---------|
| ai-api | LLM API - Multi-Provider LLM Access |
| ai-apiv2 | Multi-Provider LLM API (OpenAI SDK) |
| ai-chutes | Chutes.ai - Unified AI API Gateway |
| ai-gemini | /ai-gemini — Gemini Research & Engineering Assistant |
| ai-groq | Groq API - Ultra-Fast LLM Inference |
| ai-mistral | Mistral AI API (OpenAI SDK) |
| ai-models | EXECUTE |
| ai-nvidia | NVIDIA NIM - Unified AI API Gateway |
| ai-openrouter | OpenRouter - Unified AI API Gateway |
| google-ai-usage-monitor | Google AI Usage Monitor Skill |
| intelligence-stream-analyze | /csf-analyze — Video Content Analysis |
| intelligence-stream-ingest | /csf-ingest — YouTube Playlist Ingest |
| perplexity-web-mcp | Perplexity Web MCP |
| quota | API Quota Status Checker |

## Artifacts Convention

All runtime artifacts write to:



 from  env var (falls back to ).

Skills MUST NOT write state to their own directory or to the package root.

## Installation

Skills surfaced via junctions in :



Command frontends live in .
