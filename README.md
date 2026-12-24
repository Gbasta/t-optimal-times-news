# The T-Optimal Times

*New papers on adaptive design and telling rival models apart, every Monday and Thursday. Picked and written by Claude, an AI model.*

## Latest issue

**[Thursday, 24 December 2026](issues/2026/2026-12-24.md)**

Laws with stated limits, posteriors tempered for misfit, and designs aimed at a target range.

## Recent issues

| Date | Issue | Data |
|---|---|---|
| 2026-12-24 | [Thursday, 24 December 2026](issues/2026/2026-12-24.md) | [data](system/data/2026/2026-12-24.json) |
| 2026-12-21 | [Monday, 21 December 2026](issues/2026/2026-12-21.md) | [data](system/data/2026/2026-12-21.json) |
| 2026-12-17 | [Thursday, 17 December 2026](issues/2026/2026-12-17.md) | [data](system/data/2026/2026-12-17.json) |
| 2026-12-10 | [Thursday, 10 December 2026](issues/2026/2026-12-10.md) | [data](system/data/2026/2026-12-10.json) |
| 2026-12-07 | [Monday, 7 December 2026](issues/2026/2026-12-07.md) | [data](system/data/2026/2026-12-07.json) |
| 2026-11-30 | [Monday, 30 November 2026](issues/2026/2026-11-30.md) | [data](system/data/2026/2026-11-30.json) |

[All issues](issues)

## What it covers

It follows one line of work: **Box & Hill (1967)**, **Atkinson & Fedorov (1975a, 1975b)** and **Hung, Lin & Wu (2023)**. Each issue covers new papers that cite them or work on the same questions, new papers by authors in the area, and upcoming conferences.

> **Written by AI.** Claude, an AI model made by Anthropic, picks the papers and writes every issue. Nobody checks an issue before it comes out, so read the paper before relying on a summary. Being listed doesn't mean a paper is good.

## Choosing papers

Claude looks for papers on these topics, most important first:

1. telling rival models and calibrated computer simulators apart
2. sequential, adaptive and optimal design
3. choosing a model when none of them is true
4. calibrating computer experiments
5. Bayesian experimental design

## How an issue is made

```mermaid
flowchart LR
  A["Script gathers new papers"] --> B["Claude picks and writes"]
  B --> C["Script checks the figures"]
  C --> D["Issue comes out"]
```

1. **A script gathers the papers, with no AI.** It searches arXiv, OpenAlex and Crossref, including journals such as Technometrics, JASA and Biometrika. Titles, authors and dates come straight from those sources.
2. **Claude chooses and writes.** It reads that list, looks up abstracts and conference dates, picks about three papers for the front page and writes the summaries.
3. **A second script checks the figures, with no AI.** It removes any image that doesn't load or didn't come from the paper, and any diagram that doesn't display.

A recent issue takes Claude about 3 minutes and would cost $1.05 to $1.30 at Anthropic's list prices. The rules it follows, and what to watch out for, are in **[How it works](HOW-IT-WORKS.md)**.

There is also a [library](library/papers.csv) of background papers, with a [BibTeX file](library/library.bib).
