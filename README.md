# Robbie Walmsley

**AI engineer working on the "orchestration layer"** — the software between a language model and a real product that makes it reliable: agents and tool use, retrieval (RAG), structured output, and evaluation.

CS @ UMass Amherst · returning software-engineering intern at [Farsight AI](https://www.farsight-ai.com/).

**[robbiew.dev](https://robbiew.dev)** · **[LinkedIn](https://www.linkedin.com/in/robbiewalmsley/)** · robbie.github@gmail.com

<p align="center">
  <img alt="Terminal demo: a Python REPL printing Robbie's focus ('making language models reliable enough to ship'), his open-source projects (justllm, MAIF Backtester, AutoRecycle, mc-pvp-bot), the libraries he contributes to (TransformerLens, Auto-GPT-Plugins, DocsGPT, pypdf, circuit-tracer), and his site robbiew.dev" src="assets/terminal.gif" width="720">
</p>

## Currently

- **Open to AI-engineering internship opportunities.**
- **Optimizing [obscura](https://github.com/h4ckf0r0day/obscura)**, my favorite headless browser for AI agents — performance work on its Rust + V8 core, with in-page WebSockets and accessibility-tree support [in review](https://github.com/h4ckf0r0day/obscura/pulls?q=is%3Apr+author%3Arobbiebusinessacc+is%3Aopen).

## Open-source projects

- **[justllm](https://github.com/robbiebusinessacc/justllm)** · [PyPI](https://pypi.org/project/justllm/) — a typed, CI-tested Python library (published to PyPI, with runnable examples and benchmarks) that wraps language-model calls across providers with automatic fallback, prompt caching, context compression, and LLM-as-judge evaluation.
- **[MAIF Backtester](https://github.com/robbiebusinessacc/maif-backtester)** · [live](https://maif.robbiew.dev/) — the shared strategy backtester for the UMass Minutemen Alternative Investment Fund: two backtest engines, Monte-Carlo and GAN-generated overfitting stress-tests, Optuna tuning, and standardized HTML scorecards.
- **[AutoRecycle](https://github.com/robbiebusinessacc/AutoRecycle)** — a DINO-pretrained Vision Transformer ensembled with a Swin Transformer that sorts waste at 95.5% (multi-class) / 98.7% (recyclable-or-not) accuracy on the RealWaste dataset.
- **[mc-pvp-bot](https://github.com/robbiebusinessacc/rl-mc-pvp-bot)** — a recurrent GRU policy trained by self-play PPO in a hand-written vectorized Minecraft 1.8 physics simulator at 2.44M env-steps/s, transferred sim-to-real through a CNN that regresses game state from raw frames.

## Merged open-source contributions

- **[HuggingFace PEFT](https://github.com/huggingface/peft) — parameter-efficient fine-tuning** · implemented [KaSA](https://github.com/huggingface/peft/pull/3446) (ICLR 2025) as a fine-tuning method through the library's LoRA-variant framework, which I extended to support it; found and fixed 3 latent bugs through adversarial self-review, and scored the lowest forgetting (0.013) of any LoRA experiment in the maintainer's benchmark.
- **[obscura](https://github.com/h4ckf0r0day/obscura) — headless browser for AI agents** · [15 merged PRs](https://github.com/h4ckf0r0day/obscura/pulls?q=is%3Apr+author%3Arobbiebusinessacc+is%3Amerged) cutting per-navigation and CDP overhead in the Rust + V8 core, including keeping V8's read-only heap alive between navigations, computing `innerText` in one native call, and skipping selector scans for tags a document never held.
- **[Microsoft agent-framework](https://github.com/microsoft/agent-framework) — agent orchestration** · [fixed](https://github.com/microsoft/agent-framework/pull/7218) MCP `header_provider` authentication headers never reaching the streamable-HTTP transport, with a regression test that drives the real MCP transport.
- **[TransformerLens](https://github.com/TransformerLensOrg/TransformerLens), [SAELens](https://github.com/decoderesearch/SAELens), [circuit-tracer](https://github.com/decoderesearch/circuit-tracer), [sparsify](https://github.com/EleutherAI/sparsify) & [delphi](https://github.com/EleutherAI/delphi) — mechanistic-interpretability libraries** · 8 merged PRs, including fixes for a `bfloat16` conversion crash and a `sample_logits` out-of-vocabulary crash (with the function's first test coverage).
- **[Auto-GPT-Plugins](https://github.com/Significant-Gravitas/Auto-GPT-Plugins)** · **[DocsGPT](https://github.com/arc53/DocsGPT)** · **[AG2](https://github.com/ag2ai/ag2-classic)** · **[pypdf](https://github.com/py-pdf/pypdf)** — merged contributions to an LLM-agent framework, a retrieval-augmented Q&A app, a multi-agent framework, and a widely used PDF library.

## Stack

- **Languages** — Python · TypeScript · C++ · Swift
- **AI / orchestration** — PyTorch · LangChain · retrieval (RAG) · Instructor · llama.cpp
- **Infrastructure** — AWS · Postgres · FastAPI

---

**[robbiew.dev](https://robbiew.dev)** · **[LinkedIn](https://www.linkedin.com/in/robbiewalmsley/)** · robbie.github@gmail.com
