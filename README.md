---
license: cc-by-4.0
language:
- en
pretty_name: CiteHunter AI Recommendation Data
size_categories:
- 1K<n<10K
tags:
- ai-search
- generative-engine-optimization
- brand-visibility
- llm
- recommendations
configs:
- config_name: ratings
  data_files: data/ratings.csv
- config_name: categories
  data_files: data/categories.csv
- config_name: questions
  data_files: data/questions.csv
- config_name: cited_domains
  data_files: data/cited_domains.csv
---

# CiteHunter AI Recommendation Data: brands named by AI assistants

How often 6 AI assistants (ChatGPT, Claude, DeepSeek, Gemini, Grok, Perplexity) and 2 AI features of Google Search (Google AI Mode and Google AI Overviews) name each brand when asked buyer-style questions. 70 product categories, 699 questions, 5587 collected answers, 2316 tracked brands (1686 named at least once); US market, answers collected 2026-12-08 to 2026-12-18.

Published by [CiteHunter](https://citehunter.com/). The same figures are shown on the rankings at https://citehunter.com/r/ and on https://citehunter.com/open-data/.

## What was measured

For each category we wrote a fixed list of questions a buyer would ask (for example, "What is the best VPN in the US right now?").
Every question was sent once to each of the eight systems. Google's AI features do not answer every query, so a category can have
slightly fewer answers than questions × systems. For every answer we recorded which tracked brands it named and which one it named first.
A brand's share is the percentage of all collected answers in the category that named it.
Each category has a list of tracked brands; a tracked brand that no answer named stays in the data with a share of 0.

This is a snapshot: AI answers change from day to day and differ by location and wording. The figures describe the answers
collected on the stated dates, not a permanent ranking and not a judgement of product quality.
Full method: https://citehunter.com/methodology/

## Files

| File | Rows | What it holds |
|---|---:|---|
| `data/ratings.csv` | 2632 | One row per brand per category: rank, share of answers, counts per AI system |
| `data/categories.csv` | 70 | One row per category: date, number of questions and answers, AI systems and model names |
| `data/questions.csv` | 699 | The questions asked in each category |
| `data/cited_domains.csv` | 10102 | Websites the AI answers cited, per category |
| `data/by-category/*.csv`, `*.json` | 70 each | The per-category files exactly as served on citehunter.com |

## Columns of `data/ratings.csv`

- `category`, `category_title`, `country`, `date`: which ranking the row belongs to and when its answers were collected.
- `rank`: position in the category by `share_pct`. Brands with the same share have the same rank.
- `brand`: tracked brand. Brands that no answer named are included with `share_pct` 0.
- `share_pct`: percentage of all answers in the category that named the brand.
- `answers_naming_brand`, `answers_total`: the two counts behind `share_pct`.
- `named_first`: number of answers where this brand was the first tracked brand named.
- `<system>_named`, `<system>_answers`: for each AI system, how many of its answers named the brand and how many answers it gave
  in the category. Compare systems only where `<system>_answers` is similar.

The files in `data/by-category/` are the ones served on the website and use the website's layout: column `answers` instead of
`answers_naming_brand`, per-system percentages (`<System>_pct`) instead of counts, and tied ranks written as `=27`. The JSON files
also list the cited page addresses. Their fields are described at https://citehunter.com/open-data/.

## Limits

- One market (US), English questions, one run per question per system.
- Small samples: a category has 72–80 answers in total, so small differences between brands are not meaningful.
- Google AI Overviews and Google AI Mode do not answer every query; the answer counts show how many answers were actually collected.
- Brand names are matched from answer text; rare misspellings may be missed.
- The verbatim answer texts are not part of this dataset.

## License and citation

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may use and republish it with attribution and a link to https://citehunter.com/open-data/.
Copyright © 2026 People PRO Inc. (CiteHunter). Full license text: `LICENSE`.

> CiteHunter. CiteHunter AI Recommendation Data: brands named by AI assistants. Data collected 2026-12-08 to 2026-12-18. https://citehunter.com/open-data/

Corrections: https://citehunter.com/corrections/
