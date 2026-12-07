# DeepSeek V4 Abliterated and Uncensored: model guide and API

[![Get an API key](https://img.shields.io/badge/Get_an_API_key-refracthub.com-8a6bff?style=for-the-badge)](https://refracthub.com/account?utm_source=github&utm_medium=repo&utm_campaign=deepseek-v4-abliterated)
[![Telegram](https://img.shields.io/badge/Telegram-Channel-2fc4f0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/RefractHub)

Abliterated and uncensored versions of DeepSeek V4 Pro and DeepSeek V4.1 Flash, with 1M-token context, through one OpenAI-compatible API key that also covers abliterated GLM, Kimi and Qwen.

## Which one to pick

| Model | ID | Context | Input | Output | Good for |
| --- | --- | ---: | ---: | ---: | --- |
| DeepSeek V4 Pro Abliterated | `deepseek-v4-pro-abliterated` | 1M | $0.62 | $2.46 | Strongest reasoning and coding. |
| DeepSeek V4 Pro Uncensored | `deepseek-v4-pro-uncensored` | 1M | $0.31 | $0.62 | Pro quality, fewer refusals, low price. |
| DeepSeek V4.1 Flash 1017 Abliterated | `deepseek-v4.1-flash-1017-abliterated` | 1M | $0.36 | $1.50 | Fast, popular for coding agents. |
| DeepSeek V4.1 Flash 1017 Uncensored | `deepseek-v4.1-flash-1017-uncensored` | 1M | $0.23 | $0.92 | Cheap and fast. |
| DeepSeek V4.1 Flash Abliterated | `deepseek-v4.1-flash-abliterated` | 1M | $0.46 | $1.92 | Fast general use. |
| DeepSeek V4.1 Flash Uncensored | `deepseek-v4.1-flash-uncensored` | 1M | $0.23 | $0.92 | Cheap and fast. |
| Abliterated Large Flash | `abliterated-model-large-flash` | 1M | $2.00 | $4.00 | DeepSeek V4.1 Flash 1017 based; reasoning, coding and image understanding. |

Prices in USD per million tokens, as of 6 December 2026. Live prices: [refracthub.com/models](https://refracthub.com/models).

"Abliterated" means the direction in the model that makes it refuse was removed from its weights; "uncensored" means it was fine-tuned to refuse less. Neither makes it more accurate.

## API setup

```python
from openai import OpenAI

client = OpenAI(base_url="https://refracthub.com/v1", api_key="rf_...")

reply = client.chat.completions.create(
    model="deepseek-v4-pro-abliterated",
    messages=[{"role": "user", "content": "Write a gritty crime chapter from the detective's point of view."}],
)
print(reply.choices[0].message.content)
```

```bash
curl https://refracthub.com/v1/chat/completions \
  -H "Authorization: Bearer rf_..." \
  -H "Content-Type: application/json" \
  -d '{"model": "deepseek-v4.1-flash-1017-abliterated", "messages": [{"role": "user", "content": "Hello"}]}'
```

### In Claude Code

```bash
export ANTHROPIC_BASE_URL="https://refracthub.com"
export ANTHROPIC_AUTH_TOKEN="rf_..."
export ANTHROPIC_MODEL="deepseek-v4-pro-abliterated"
export ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-v4.1-flash-uncensored"
claude
```

Cursor, OpenCode and other tools: see the [main guide](https://github.com/RefractHub/uncensored-ai-api#coding-agents).

## More uncensored models on the same key

[GLM 5.3 Abliterated](https://github.com/RefractHub/glm-5.3-abliterated) · [Kimi K3.1 Abliterated](https://github.com/RefractHub/kimi-k3.1-abliterated) · [Qwen4 Abliterated](https://github.com/RefractHub/qwen4-abliterated) · [all 19 models](https://github.com/RefractHub/uncensored-ai-api#models)

## Links

[Get an API key](https://refracthub.com/account) · [All models](https://refracthub.com/models) · [Docs](https://refracthub.com/docs) · [Telegram](https://t.me/RefractHub)

<sub>Refract is an independent API gateway, not affiliated with DeepSeek. Model names and trademarks belong to their owners. Fewer refusals doesn't change the law: use these models responsibly and follow the terms that apply to you.</sub>
