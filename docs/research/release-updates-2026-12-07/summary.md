# Release updates reviewed 2026-12-07

## Added results

- BrowseComp: Kimi K3.1 Pro (max), 92.1%. [Moonshot model card](https://huggingface.co/moonshotai/Kimi-K3.1-Pro), including evaluation note 9: compaction at 200K tokens, 500 steps, forced answer, temperature/top-p 1.0.
- OSWorld 2.1 offline: Fable 5.2 89.3%, Opus 5.5 87.2%, Fable 5.1 83.5% partial credit. Strict completion is 54.6%, 53.2%, and 47.6%, respectively. [Anthropic system card, section 8.13.3, printed pages 234–236](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf#page=235). All 82 official offline tasks; five attempts per task. The [pinned offline list](https://github.com/xlang-ai/OSWorld-V2/blob/osworld-v2.1/evaluation_examples/test_v2_offline_no_internet.json) contains 82 IDs.
- WANDR offline: Fable 5.2 82.1%, Opus 5.5 72.3%, Fable 5.1 68.7% relaxed soft F1. [Anthropic launch table](https://www.anthropic.com/claude-fable-and-mythos-5-2) and [system card, section 8.11.3](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf#page=220). Frozen search index, 500 tasks, Opus 4.6 judge, 980K-token budget. Kept separate from Perplexity's live-web evaluation.
- Terminal-Bench-Science 0.1: Mythos 5.2 75.3%, Fable 5.2 74.6%, Opus 5.5 58.7%, Fable 5.1 52.6%. [System card, section 8.6](https://assets.claude.com/27d60918d218125e7504bc7354c4b4626ec56b11.pdf#page=212). Ten trials per task; preserve Fable's fallback policy. [Benchmark-author results](https://www.terminal-bench-science.ai/) for Astra, Opus and Fable are separate rows. That board's date column records model release dates, so those dates are not used as publication dates in our rows.
- Agents' Last Exam v1.1: [official leaderboard](https://agents-last-exam.org/leaderboard), results updated November 18. Partial scores: Astra 78.3%, Sol 72.5%, Opus 5.5 71.6%; respective perfect-score pass rates 47.5%, 41.8%, 43.4%. Fable 5.2's 72.8% partial / 46.9% perfect-score result excludes nine downgraded tasks: its 113-task subset has a separate page. We do not compare it directly with full-set ranks.

Public task descriptions for Terminal-Bench-Science and Agents' Last Exam are quoted exactly from their official registries/galleries. Those sources expose full instructions as well. WANDR examples retain each task-specific request and its requirements, with shared rules and output schemas in the linked source. OSWorld examples retain the parent page's cited public examples.

## FrontierCode 2.0: results verified, page deferred

The [official board](https://cognition.com/frontiercode), inspected December 7, lists Fable 5.2 xhigh at 50.2%, Opus 5.5 max at 47.3%, Astra max at 44.2%, and Sol max at 43.8%. These are weighted rubric scores with blockers, not binary pass rates. Keep harnesses explicit: Claude Code for Claude, Codex for OpenAI. The benchmark contains 132 tasks.

These differ from Anthropic's launch-table runs (Fable 49.1%, Opus 45.5%). Do not silently replace or combine the runs. The [2.0 methodology post](https://cognition.com/blog/frontier-code-2.0) exposes only two task examples, Mock Service Worker and PostHog. CONTRIBUTING.md requires three exact public examples for a new page. Find a third public 2.0 task before publishing the page; do not invent one or import a Terminal-Bench example from the post's comparison section.

## Other results withheld

No exact GPT-6.2 BrowseComp or OSWorld result was found in the [launch](https://openai.com/index/introducing-gpt-6-2-astra-sol/) or its [system card](https://deploymentsafety.openai.com/gpt-6-2-astra-sol/gpt-6-2-astra-sol.pdf). No row is inferred from a relative improvement or a demonstration.

Anthropic's DRACO section reports a changed judge and harness; its score-vs-cost chart does not expose exact labels in the extracted text. Do not estimate scores from chart geometry. The same applies to any unlabeled GPT-6.2 chart.

## Kimi chart classification

The model card publishes 2.8T total parameters and 104B active parameters. The [public checkpoint inventory](https://huggingface.co/moonshotai/Kimi-K3.1-Pro/tree/main), retrieved December 7, contains 96 safetensors shards and is not gated. Classify the released checkpoint as open weights and Large by total parameters; exclude the evaluation judge from the runtime stack. No token-price estimate is needed.
