# Permanent Free-Tier LLM Providers

| Provider | OpenAI-Compatible Base URL | Notes / Rate Limits | Example Models |
| :--- | :--- | :--- | :--- |
| **Groq** | `https://api.groq.com/openai/v1` | Ultra-fast LPU inference; RPM/TPD caps vary by model | Llama 3.x / open-weight models |
| **OpenRouter** | `https://openrouter.ai/api/v1` | Aggregator; append `:free` to model IDs | `meta-llama/llama-3.3-70b-instruct:free` |
| **Google Gemini** | `https://generativelanguage.googleapis.com/v1beta/openai/` | Also supports native `google-genai` SDK; free tier may log prompts | Gemini Flash models |
| **Cerebras** | `https://api.cerebras.ai/v1` | High-speed wafer-scale inference; check dashboard for current free limits | Llama open-weight models |
| **NVIDIA NIM** | `https://integrate.api.nvidia.com/v1` | Prototyping via NVIDIA Developer Program | Llama, Mistral, Nemotron |
| **Cohere** | `https://api.cohere.ai/compatibility/v1` | 20 RPM, 1,000 calls/month trial; **non-commercial only** | `command-a-plus-05-2026`, `command-r-plus-08-2024` |
| **Aion Labs** | `https://api.aionlabs.ai/v1` | 15 RPM, 20K tokens/day | `aion-labs/aion-3.0`, `aion-labs/aion-2.0` |

> Always confirm current rate limits and model IDs in the provider's dashboard before a live demo.
