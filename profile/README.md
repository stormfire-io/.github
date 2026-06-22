<div align="center">

# 🔥 Stormfire

**The AI API gateway your country isn't blocked from.**

[![Website](https://img.shields.io/badge/website-stormfire.io-ff6b35?style=for-the-badge)](https://stormfire.io)
[![Twitter](https://img.shields.io/badge/twitter-@stormfire__io-1da1f2?style=for-the-badge&logo=twitter)](https://twitter.com/stormfire_io)
[![Telegram](https://img.shields.io/badge/telegram-@stormfireai-26a5e4?style=for-the-badge&logo=telegram)](https://t.me/stormfireai)

</div>

---

## What is Stormfire?

Stormfire is an **AI API gateway** that lets developers pay for OpenAI, Anthropic, Google, DeepSeek and 30+ other models in **USDT cryptocurrency** instead of credit cards.

We built this because Stripe's risk model rejects developers in 30+ countries by default — and OpenAI, Anthropic, and Google all use Stripe. We removed Stripe from the equation.

## Why it matters

- 🌍 **30+ countries unlocked** — India, Brazil, Argentina, Russia, Vietnam, Nigeria, Turkey, Indonesia, and more
- 💰 **0% platform fee** — pass-through pricing, same as upstream providers
- 🔑 **No KYC, no card-on-file** — email-only signup
- ⚡ **OpenAI SDK compatible** — drop-in replacement, change one line of code
- 🪙 **USDT on 4 chains** — TRC20, ERC20, BEP20, Polygon

## Quick start

```python
from openai import OpenAI

client = OpenAI(
    api_key="sk-stormfire-...",       # get one at stormfire.io
    base_url="https://api.stormfire.io/v1"
)

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[{"role": "user", "content": "Hello, Stormfire"}]
)
```

That's it. Same SDK, same code, paid in USDT.

## Repositories

| Repo | What it is |
|------|------------|
| [`stormfire-python`](https://github.com/stormfire-io/stormfire-python) | Python SDK (in development) |
| [`stormfire-node`](https://github.com/stormfire-io/stormfire-node) | Node.js SDK (in development) |
| [`awesome-ai-proxy`](https://github.com/stormfire-io/awesome-ai-proxy) | Curated list of AI API gateways and crypto-pay AI services |

## Community

- 📧 **Partnerships**: partnerships@stormfire.io
- 🛠️ **Support**: support@stormfire.io
- 🔒 **Security**: security@stormfire.io
- 👤 **Founder direct**: founder@stormfire.io
- 📢 **Updates**: [Twitter @stormfire_io](https://twitter.com/stormfire_io) · [Telegram @stormfireai](https://t.me/stormfireai)

## Honest disclosure

We're small. We launched June 2026. We have ~47 paying customers and ~$1.4k MRR. Our entire infrastructure costs $100/month.

We're not a unicorn. We're a single-purpose tool built for developers the existing ecosystem doesn't serve. If that's you, $15 USDT is enough to validate everything.

If you're a US dev with a working credit card, you probably don't need us. Use OpenAI directly.

---

<div align="center">

[stormfire.io](https://stormfire.io) · [Sign up](https://stormfire.io/register) · [Pricing](https://stormfire.io/pricing) · [Compare vs OpenRouter](https://stormfire.io/compare) · [FAQ](https://stormfire.io/faq)

Made with ❤️ in Tokyo

</div>
