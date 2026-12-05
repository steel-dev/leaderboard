# Odysseys additions

Research checked December 5, 2026. The site tracks 44 original-suite results and
31 Odysseys2 model/harness/effort setups. These are full-system results, including
commercial systems and open models, rather than a ranking of isolated backbones.

## Sources and inclusion decisions

| Source                                                                                                          | Included evidence                                                                                                                     | Caveats                                                                                                                                                                                                                                   |
| --------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Official leaderboard](https://odysseysbench.com/leaderboard), [data](https://odysseysbench.com/js/data.js)     | All 15 current entries, including MolmoWeb2-27B, Skyvern, BrowserCode, WebWright, MACU, and original CUA baselines                    | JS data is more current than some search caches. MolmoWeb2-27B has accepted trajectory review and rejudging. Other submissions have different evidence levels.                                                                            |
| [Polar](https://polarbrowser.com/benchmarks), [artifacts](https://github.com/recursive-hq/polar-evals)          | 196/200 perfect; task-average rubric score 99.6%                                                                                      | Self-reported, uncapped, parallel agents; 17 tasks use sampled rubric items and one uses a continuation. The source was updated Nov 24 but describes July runs.                                                                           |
| [Aside artifacts](https://github.com/at-inc/aside-benchmarks#odysseys)                                          | GPT-5.5: 151/200 perfect, task-average rubric score 86.5%                                                                             | 200-step budget, fast mode, high effort; only 1,182 graded rubric items versus the canonical 1,225.                                                                                                                                       |
| [Dassi artifacts](https://github.com/omnify-labs/dassi-evals#odysseys--200-tasks)                               | Gemini 3.8 Flash: 170/200 perfect using the official scorer                                                                           | Uncapped with a 30-minute limit. The 100-step regrade is 75%; the earlier custom-judge 91.5% claim is superseded and excluded.                                                                                                            |
| [CUAWright](https://microsoft.github.io/CUAWright/index.html)                                                   | GPT-5.4: 77.5% Odysseys success                                                                                                       | The page's embedded results identify the backbone. Distinct from the old WebWright 60.1% run. Budget and rubric mean are not supplied on that page.                                                                                       |
| [MolmoWeb2 paper](https://allenai.org/papers/molmoweb2), Table 6 and §5.1                                       | 11 additional final models/baselines: GLM-5.3-Flash, Qwen3.5 4B/9B/27B, Fara1.5 4B/9B/27B, OpenWebRL-8B, MolmoWeb-8B, MolmoWeb2 4B/9B | Browser Use, 100 steps; time-sensitive task dates updated. Keep Qwen3.5 distinct from original Qwen-VL entries. Do not duplicate accepted MolmoWeb2-27B or add training-stage ablations from Table 7.                                     |
| [UI-Venus-2 report](https://arxiv.org/html/2609.00028), Table 3                                                 | UI-Venus-2 9B/27B plus author-evaluated Qwen3.6-27B and Seed-2.0-Pro                                                                  | Original per-item Gemini judge. Repeated baseline values are not new entries.                                                                                                                                                             |
| [Spine-Branch paper](https://arxiv.org/html/2608.22077), Table 1 and §3                                         | Nine main configurations: Single-Agent, MACU, Spine-Branch across Qwen3.6-27B, GPT-5.4 Mini, Qwen3.7-Plus                             | Three-run means; modified joint-rubric judge, up to 200 screenshots. Single agent: 100 steps. Multi-agent: Opus 4.8 manager, six workers maximum, 60 steps per worker. Separate from original MACU submission. Exclude 45-task ablations. |
| [Odysseys2 release](https://odysseysbench.com/v2/), [repository](https://github.com/ljang0/odysseys2-benchmark) | All 15 main model entries, 16 additional unique harness/effort settings, and original-suite Astra 129/200 result                      | The BrowserCode/high Luna point occurs in both summaries: include it once. Do not include old-judge rescoring on new tasks in the original-suite ranking.                                                                                 |

The adjacent `source-summary.json` captures the official numeric leaderboard and
Odysseys2 aggregate field/sweep data used here. It preserves the source names and
precision, including values later rounded for row notes. Other evidence lives at
the row-specific links above. Source-reported dates are supplied only where known;
the page update date records our research date, not an invented evaluation date.

## Metrics and presentation

Both pages rank by fully completed tasks. Rubric averages stay in row notes,
including whether the source micro-averages rubric items or averages task scores.
Odysseys2 ties use the mean final rubric score; Fable 5's four completed tasks use
the full 100-task suite as denominator, while its reported mean uses 98 graded
attempts after two content-filter blocks. No best-of-N score enters the ranking.

The first homepage card row pairs Odysseys2 with the original Odysseys. Explicit
metric labels and short suite/setup notes keep the percentages interpretable.
The existing interactive chart remains backed by researched model classifications;
these additions use source-linked tables without guessing model sizes or weights.
The shared page registry supplies routes, Markdown, LLM text, sitemap, OG images,
and the README; discovery mapping includes both data keys.

These are directional rankings across published setups. In particular, a strict
rank difference between a sampled-rubric uncapped run and a 100-step run should
not imply a controlled comparison. Odysseys2's stricter judge has not established
accuracy against a reliable human reference; its public evaluation recipe also
notes missing runner/evidence-building details and aggregate-only results.

## Excluded evidence

- Browser Use Benchmark v2/v2.1 and Dassi's BU Bench subset results: different suite.
- Dassi Qwen3.8-27B's 67.5% Odysseys claim: only 40/200 tasks with reruns after
  lost attempts; retain as research context rather than a full-suite ranked row.
- Repeated Luna trials, best/worst-of-eight, old-judge rescoring, training-stage
  ablations, and Spine-Branch's 45-task experiments: not additional full-suite
  systems under the tracked configuration.
- Dashboard-only or secondary claims without an identifiable full-suite setup,
  metric, and primary evidence. No scores inferred from charts or missing cells.
