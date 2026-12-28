# Sarthak Agrawal

**Backend & Applied AI Engineer · India · Open to remote work with US teams**

I own the Go backend for Polaris at [Vault Wealth](https://vaultwealth.com). People finished a financial plan, saw a score and left. I built the recommendation engine that gave them a next step. Its detail pages became Vault’s **#1 source of advisor bookings**. I also shipped the React.js app in English and right-to-left Arabic.

At [FrontPage](https://front.page), I built Node.js services and three systems you can explore here.

- **[Moderation agent](https://sarthakagrawal.dev/work/rag-agents)** — I combined retrieval, policy checks and human escalation. Queries reaching human moderators fell **90–95%**.
- **[Personalized feed](https://sarthakagrawal.dev/work/vector-feeds)** — I updated user preferences from live events and ranked posts using BERT and Milvus. Feed swipes stayed flat. We moved recommendations to post detail pages, where visits rose **2.4×**.
- **[Market data pipeline](https://sarthakagrawal.dev/blog/market-data-replay)** — I used Go and Kafka to preserve every tick for replay while traders saw the latest price. The platform grew from **15K to 200K daily users**.

[Backend résumé](https://sarthakagrawal.dev/resume/backend) · [Applied AI résumé](https://sarthakagrawal.dev/resume) · [Full-stack résumé](https://sarthakagrawal.dev/resume/full-stack) · [LinkedIn](https://www.linkedin.com/in/sarthakagrawal927/)

I also co-founded [Stumble App](https://sarthakagrawal.dev/work/stumble) part-time. I built the Node.js backend with Redis GEO and PostgreSQL and contributed to the Flutter app through private beta. Our Y Combinator Winter 2024 application ranked in the top 10% reviewed.

## Independent projects

| Engineering question | What I built and how to inspect it |
| --- | --- |
| Can an agent specialize too far? | **[PostTrainLLM](https://sarthakagrawal.dev/blog/distilling-a-file-agent)** · After distillation, a 4B model solved 38/40 file tasks, up from 24. On 52 tasks in other domains it fell from 59.6% to 42.3%. [Training and evaluation notes](https://github.com/PostTrainLLM/posttrainllm/blob/main/docs/learn/tool-calling-frontier-parity.md) |
| What happens when a model provider fails? | **[Free AI](https://github.com/sass-maker/free-ai/blob/main/src/state/health-do.ts)** · An OpenAI-compatible gateway checks which models support the request, tracks failures and temporarily skips unhealthy models. [Routing rules](https://github.com/sass-maker/free-ai#what-happens-when-a-free-provider-fails) |
| Can I trace an answer back to its source? | **[Knowledge Base](https://github.com/sass-maker/knowledge-base/blob/main/cloudflare/worker/src/query.ts)** · Project-scoped retrieval returns ranked excerpts and citations. A separate check measures overlap between the answer and the retrieved text. |
| Can an editor recover unsent work? | **[SWE Interview Prep](https://github.com/Significant-Hobbies/swe-interview-prep/blob/main/src/lib/recordSync.ts)** · The client saves pending changes before sending them. [Regression tests](https://github.com/Significant-Hobbies/swe-interview-prep/blob/main/docs/knowledge/exercise-persistence-qualification.md) cover switching exercises and restoring saved code without overwriting a fresh edit. |
| Why did 391 events produce zero drafts? | **[High Signal](https://sarthakagrawal.dev/blog/high-signal-generation-failures)** · I separated Python ingestion from generation diagnostics so an outage and an editorial decision leave different evidence. |

## Two experiments you can try

**[Would you ship a router that scored 95.5%?](https://sarthakagrawal.dev/blog/router-holdout-shift)** I rejected it after accuracy fell to **57.1% on 63 fresh synthetic cases**. [Try the latency trade-off](https://posttrainllm.com/evaluate-local-llm#pace-v8) or [inspect the evaluation](https://github.com/PostTrainLLM/posttrainllm/blob/main/evals/everyday-benchmark/pace-intent-sealed-v1.md).

**[Did the review harness help?](https://sarthakagrawal.dev/blog/measuring-code-review)** On 27 synthetic code samples, CodeVetter caught **29 of 29 labeled bugs** versus 27 for a single model call. It also raised 29 false positives. [Compare the reviews](https://codevetter.com/benchmark/).

[How Pace keeps late replies out of the next turn](https://github.com/HeyPace/pace/blob/main/docs/knowledge/learnings/runtime-traces.md) · [Try RolePatch’s résumé editor](https://rolepatch.com/)

*The articles describe my engineering work and credit team contributions. AI agents wrote the articles under my direction.*

<!-- SAAS-MAKER-PROJECTS:START -->
## Start here

Selected work from my [SaaS Maker directory](https://sassmaker.com/projects).

### Featured

- [CodeVetter](https://codevetter.com/) · [GitHub](https://github.com/Codevetter/codevetter) — Execution-backed verification for AI-written software changes — local-first and inspectable.
- [HeyPace](https://heypace.app/) · [GitHub](https://github.com/HeyPace/pace) — An experimental macOS voice-agent preview; installation and permission-dependent workflows are still being qualified.
- [PostTrainLLM](https://posttrainllm.com/) · [GitHub](https://github.com/PostTrainLLM/posttrainllm) — A Mac-local specialist-model lab for training, evaluation and packaging, with a public browser playground.
- [Live](https://significanthobbies.com/) · [GitHub](https://github.com/Significant-Hobbies/live) — Explore hobbies and possibilities, build a personal bucket list, and save your progress on this device or in your account.
- [SaaS Maker](https://sassmaker.com/) · [GitHub](https://github.com/sass-maker/saas-maker) — The public Fleet product studio, reusable tooling workshop and common home for per-product MCP connections.
- [High Signal](https://highsignal.app/) · [GitHub](https://github.com/High-Signal-App/high-signal) — Evidence-backed daily intelligence across technology, startups, finance, and public markets.
- [RolePatch](https://rolepatch.com/) · [GitHub](https://github.com/Significant-Hobbies/rolepatch) — A guest resume-tailoring experiment with a reviewable diff and browser-local document exports.
- [Karte](https://karte.cc/) · [GitHub](https://github.com/Significant-Hobbies/karte) — A creator-owned public profile that answers visitor questions and preserves context for better inbound.
- [Sarthak Agrawal](https://sarthakagrawal.dev/) · [GitHub](https://github.com/Significant-Hobbies/portfolio) — Selected engineering case studies, technical writing and working project demonstrations.
- [daddyrad](https://daddyrad.com/) · [GitHub](https://github.com/Significant-Hobbies/daddyrad-mac) — A native Mac workspace for storage cleanup, performance diagnosis, coding agents and browser activity.

### Current projects

- [Memory Map](https://chatgpt.significanthobbies.com/) · [GitHub](https://github.com/sarthakagrawal927/chatgpt-memory-insights) — A browser-local experiment for importing a ChatGPT export, exploring semantic themes and search, and optionally saving analysis on your device.
- [Free AI](https://ai-gateway.sassmaker.com/) · [GitHub](https://github.com/sass-maker/free-ai) — An OpenAI-compatible free-tier model gateway with operator-provisioned project access.
- [Knowledge Base](https://knowledgebase.sassmaker.com/) · [GitHub](https://github.com/sass-maker/knowledge-base) — Private agent search over specialized corpora with ranked citations, provenance, and schema-aware retrieval.
- [Anime List](https://anime.significanthobbies.com/) · [GitHub](https://github.com/Significant-Hobbies/anime-list) — Anime and manga discovery with multi-axis filtering and personal watchlists.
- [LoopTV](https://tv.significanthobbies.com/) · [GitHub](https://github.com/Significant-Hobbies/looptv) — An experimental lean-back queue of curated science and other videos.
- [SWE Interview Prep](https://learn.significanthobbies.com/) · [GitHub](https://github.com/Significant-Hobbies/swe-interview-prep) — A learning OS for software-engineering interview practice.
- [Calorie](https://calorie.significanthobbies.com/) · [GitHub](https://github.com/Significant-Hobbies/calorie) — A private, local-first food, water, and weight journal with transparent timing guidance.
- [Starboard](https://starboard.codevetter.com/) · [GitHub](https://github.com/Codevetter/starboard) — Explore public GitHub repositories and related projects through a searchable discovery experiment.
- [App Health](https://health.sassmaker.com/) · [GitHub](https://github.com/sass-maker/app-health) — Web analytics, product events, logs, and endpoint health in one workspace.
- [Web Playables](https://idle.aliveville.com/) · [GitHub](https://github.com/Significant-Hobbies/web-playables) — Small browser-playable game experiments.
- [Paths](https://paths.significanthobbies.com/) · [GitHub](https://github.com/Significant-Hobbies/what-it-takes-to-win) — Explore sourced career turning points with explicit survivorship and forecasting limits.
- [Anchor](https://anchor.significanthobbies.com/) · [GitHub](https://github.com/Significant-Hobbies/anchor) — A local-first day planner and focus timer for Mac, iPhone, and Apple Watch that explains the gap between the schedule you planned and the day you lived.
- [Meme Lab](https://memes.significanthobbies.com/) — A public tool that ranks 3,000 reaction memes for a comment; its Anna review candidate also creates personal photo memes with private saves and PNG downloads.
- [techdata](https://data.highsignal.app/) — A public, read-only workbench to search, filter, compare and export source-linked datasets.
- [LinkedIn Archive](https://linkedin.significanthobbies.com/) · [GitHub](https://github.com/Significant-Hobbies/linkedin-insights) — Explore insights from your LinkedIn data export in your browser. Choose the extracted export folder; personal archive data stays on your device.

[Project data](https://sassmaker.com/portfolio.json) · [Personal portfolio](https://sarthakagrawal.dev/projects)

<!-- SAAS-MAKER-PROJECTS:END -->

## Writing

- [Skills should declare capabilities, not model names](https://sassmaker.com/learnings/skills-should-declare-capabilities-not-model-names) — A provider-neutral method for declaring the intelligence, reasoning floor, and degradation behavior a portable skill needs, tested across 28 Fleet-owned skills.

## Stack

Go · TypeScript/Node.js · Python · Rust · Kafka · Temporal · Postgres · ClickHouse · Redis · vector search · RAG · Cloudflare Workers

## Find me

[sarthakagrawal.dev](https://sarthakagrawal.dev) · [@sarthakcodes](https://x.com/sarthakcodes) · [LinkedIn](https://linkedin.com/in/sarthakagrawal927)
