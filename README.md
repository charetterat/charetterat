# Open-Source Tools & Infrastructure Cost Notes

Independent, source-linked indexes and cost models for AI agents, generative UI, cloud delivery, and self-hosted developer tools. Verified **2026-12-22**: **19 projects** across **3 public repository groups**. Choose by the decision you are making; each repository states its scope, sources, and unknowns.

This is not suitable as a vendor ranking. The notes focus on explicit use cases, published costs, implementation trade-offs, and verifiable boundaries; fields that cannot be confirmed remain unknown.

## Decision guide

| Decision | Repository group | What it helps answer |
|---|---|---|
| How should an agent render an interface or coordinate with other agents? | AI Agents & Generative UI | Protocols, frameworks, motion skills, production architecture, and implementation references |
| Which CDN, storage, SaaS, or AI workflow costs less at a stated scale? | Cloud, CDN & SaaS Cost Models (2026) | Unit prices, workload assumptions, break-even points, and decision rules |
| Which stack can I run locally or self-host? | Self-Hosted & Local Dev Tools | Local model pooling, TTS, newsletters, modding, hardware, and deployment trade-offs |

## AI Agents & Generative UI

Use this group when you need implementation patterns, ecosystem maps, or decision guides for agent-rendered interfaces, motion skills, autonomous workers, and local agent runtimes.

- [awesome-generative-ui](https://github.com/charetterat/awesome-generative-ui) — Protocols, frameworks, component libraries, renderers, adapters, and apps for generative UI.
- [awesome-agent-motion-skills](https://github.com/charetterat/awesome-agent-motion-skills) — Motion design, video generation, and transition skills for AI coding agents.
- [awesome-jev-essentials](https://github.com/charetterat/awesome-jev-essentials) — A focused, maintained index of Jev projects with comparisons and stack notes.
- [awesome-ai-drama-production](https://github.com/charetterat/awesome-ai-drama-production) — An architecture map and decision guide for series-scoped AI drama production.
- [awesome-ai-employee-stack](https://github.com/charetterat/awesome-ai-employee-stack) — Architecture notes for AI employees, autonomous digital workers, and multi-bot teams.
- [awesome-muse-gadgets](https://github.com/charetterat/awesome-muse-gadgets) — Boards, skills, ports, and projects around the Muse Gadget SDK ecosystem.
- [awesome-laya](https://github.com/charetterat/awesome-laya) — Runtimes, language ports, servers, MCP connectors, and apps for Laya.
- [clean-room-reimplementations](https://github.com/charetterat/clean-room-reimplementations) — A curated index of clean-room software reimplementations.
- [webgpu-components](https://github.com/charetterat/webgpu-components) — WebGPU engines, low-level toolkits, framework components, and developer tools.

## Cloud, CDN & SaaS Cost Models (2026)

Use this group when price, usage scale, or make-versus-buy effort determines the decision. These repositories separate published unit prices from workload assumptions and implementation costs.

- [bunny-cdn-vs-cloudflare-r2-and-s3-egress-cost](https://github.com/charetterat/bunny-cdn-vs-cloudflare-r2-and-s3-egress-cost) — Monthly delivery and egress cost comparisons across CDN and object-storage providers.
- [uptimerobot-vs-uptime-kuma-self-hosted-cost](https://github.com/charetterat/uptimerobot-vs-uptime-kuma-self-hosted-cost) — Monthly cost model comparing UptimeRobot tiers with self-hosted Uptime Kuma for 20, 100, and 500 monitors.
- [CometAPI vs OpenRouter & Direct APIs: Multi-Model LLM Pricing (2026)](https://github.com/charetterat/cometapi-vs-openrouter-api-pricing-2026) — Unified $/1M token comparison across Sonnet 5.6, Opus 5.6, and GPT-6.3 Astra.
- [systeme-io-vs-self-hosted-funnel-cost](https://github.com/charetterat/systeme-io-vs-self-hosted-funnel-cost) — Hosted funnel pricing compared with Mautic, Listmonk, Ghost, and WordPress stacks.
- [ai-agent-automation-pricing-guide](https://github.com/charetterat/ai-agent-automation-pricing-guide) — Hosted multi-model workspaces and AI voice studios compared with separate subscriptions and self-hosted stacks.
- [ai-search-visibility-seo-stack](https://github.com/charetterat/ai-search-visibility-seo-stack) — Managed answer-engine visibility tools compared with open-source crawler workflows.

## Self-Hosted & Local Dev Tools

Use this group when you want to run models, publishing infrastructure, or specialist tooling on your own hardware. Each repository calls out deployment constraints and the assumptions behind its recommendations.

- [self-hosted-newsletter](https://github.com/charetterat/self-hosted-newsletter) — List managers, sending infrastructure, RSS-to-email automation, authoring tools, and signup forms.
- [self-hosted-tts-servers](https://github.com/charetterat/self-hosted-tts-servers) — An index of self-hosted text-to-speech server options.
- [awesome-pooled-local-llm](https://github.com/charetterat/awesome-pooled-local-llm) — Ways to run one local LLM across Macs, PCs, LAN clusters, and browser peer-to-peer setups.
- [qwen38-flashnext-guide](https://github.com/charetterat/qwen38-flashnext-guide) — A source-linked hardware decision guide and pitfall checklist for Qwen3.8-Flash-Next.
- [game-modding-ai](https://github.com/charetterat/game-modding-ai) — AI tooling for modding, including LLM frameworks, asset generation, NPCs, decompilation, and localization.
- [firerouter-opus-guide](https://github.com/charetterat/firerouter-opus-guide) — Setup notes and cost considerations for FireRouter with Opus in Claude Code and Cursor.

## Scope and maintenance

- The directory includes public repositories from this account only; private repositories and other accounts are outside its scope.
- Repository descriptions reflect the public inventory captured on 2026-12-22.
- Pricing, limits, and benchmarks belong to the linked repository that cites them. Values not stated by those sources are marked unknown rather than inferred.

**Last reviewed:** 2026-12-22
