---
name: free-llm-apis
description: >-
  Configures permanent free-tier LLM APIs (Groq, OpenRouter, Google Gemini,
  Cerebras, NVIDIA NIM, Cohere, Aion Labs) using OpenAI-compatible endpoints
  with fallback routing. Use when building prototypes or apps needing free LLM keys.
---

# Free LLM APIs

Inspired by `mnfst/awesome-free-llm-apis`, this skill helps wire up permanent
free-tier text LLM providers quickly using standard OpenAI-compatible SDKs.

## Drop-In OpenAI SDK Pattern

Most free-tier providers accept the standard `openai` Python/JS client by swapping `base_url` and `api_key`:

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url=os.environ["LLM_BASE_URL"],
    api_key=os.environ["LLM_API_KEY"],
)

resp = client.chat.completions.create(
    model=os.environ["LLM_MODEL"],
    messages=[{"role": "user", "content": "Hello!"}],
)
print(resp.choices[0].message.content)
```

## Quick Provider Picks

- **Fastest inference**: Groq (`https://api.groq.com/openai/v1`) or Cerebras (`https://api.cerebras.ai/v1`)
- **Widest model variety**: OpenRouter (`https://openrouter.ai/api/v1`) using `:free` model IDs
- **Strong multimodal / long context**: Google Gemini AI Studio (`https://generativelanguage.googleapis.com/v1beta/openai/`)
- **Open-weight prototyping**: NVIDIA NIM (`https://integrate.api.nvidia.com/v1`)

See [providers.md](references/providers.md) for base URLs, sample models, and rate limits.

## Hackathon & Production Checklist

1. **Always configure a fallback provider**: Free tiers enforce RPM/TPD limits; wrap calls to fall back to a secondary provider on `429` rate-limit errors.
2. **Check data-logging policies**: Some free tiers (e.g., Google AI Studio free tier) may use prompts for product improvement—never send PII or secrets.
3. **Verify commercial vs. non-commercial terms**: Providers like Cohere's trial tier restrict commercial use.
4. **Never hardcode keys**: Store keys in `.env` and add `.env` to `.gitignore`.
