# Sarthak Agrawal

**Backend & Applied AI Engineer · India · Open to remote work with US teams**

I own the Go backend for financial planning at [Vault Wealth](https://vaultwealth.com). Moving financial workflows to Temporal cut unexpected failures by **90%**. At [FrontPage](https://front.page), I built the Go and Kafka market data pipeline as the platform grew from **15K to 200K daily active users in 14 weeks**.

[Backend résumé](https://sarthakagrawal.dev/resume/backend) · [Applied AI résumé](https://sarthakagrawal.dev/resume) · [Backend-heavy full-stack résumé](https://sarthakagrawal.dev/resume/full-stack) · [LinkedIn](https://www.linkedin.com/in/sarthakagrawal927/)

## Engineering decisions

| System | What I built or changed |
| --- | --- |
| [Market data replay](https://github.com/Significant-Hobbies/portfolio/blob/main/src/content/blog/market-data-replay.md) | I kept the tick history needed for replay separate from the live price stream. A price can move from 100 to 101 and back between screen refreshes. |
| [Financial planning](https://github.com/Significant-Hobbies/portfolio/blob/main/src/content/blog/financial-engine-checks.md) | A projection counted the same savings twice. I used plan replay and accounting checks to catch errors that passed unit tests. |
| [File agent](https://github.com/Significant-Hobbies/portfolio/blob/main/src/content/blog/distilling-a-file-agent.md) | I fine-tuned Qwen3-4B on 99 successful tool traces. Completion rose from **60% to 95% on 40 held-out file tasks**, with a cost to generalization. |
| [Python ingestion](https://github.com/Significant-Hobbies/portfolio/blob/main/src/content/blog/high-signal-generation-failures.md) | When **391 events produced zero drafts**, I separated editorial decisions from generation failures so the pipeline could decide when to retry. |

## Two release decisions you can inspect

**[Would you ship a router that scored 95.5%?](https://github.com/Significant-Hobbies/portfolio/blob/main/src/content/blog/router-holdout-shift.md)** I rejected it after accuracy fell to **57.1% on 63 fresh synthetic cases**. [Try the latency trade-off in PostTrainLLM](https://posttrainllm.com/evaluate-local-llm#pace-v8).

**[Did the code review harness help?](https://github.com/Significant-Hobbies/portfolio/blob/main/src/content/blog/measuring-code-review.md)** On the same synthetic examples, CodeVetter caught **29 of 29 labeled bugs** versus 27 for a single model call. It also produced 29 false positives. [Compare the reviews](https://codevetter.com/benchmark/).

*Engineering by Sarthak Agrawal, with team contributions credited in the articles. AI agents wrote the articles under my direction.*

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
