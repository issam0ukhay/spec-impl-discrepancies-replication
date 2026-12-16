# When the Specification and the Code Disagree: Replication Package

This repository contains the data and code of our study of **specification–implementation discrepancies** in code review. A discrepancy is a review comment saying that what a specification says differs from what the code, tests, or configuration do.

We study pull requests (PRs) from projects that use **spec-driven development**, where developers write a specification and an AI coding agent implements it. The PRs come from the SpecMine dataset.

## Research questions

| RQ | Question |
|---|---|
| RQ1 | How often do reviewers explicitly raise discrepancies between a specification and its implementation? |
| RQ2 | What kinds of discrepancies do reviewers raise, and what evidence do participants use to establish the intended behavior? |
| RQ3 | Which parts of the implementation do participants identify as contributing to the discrepancy, and how do those parts affect the behavior described in the requirement? |
| RQ4 | How are the discrepancies resolved? |

## What we did

1. **Data.** We took the 5,979 SpecMine PRs and collected their review discussions from GitHub. 3,647 PRs have a review discussion, split into 36,351 *discussion units*: review threads, review summaries, and conversation comments.
2. **RQ1.** An LLM (Gemini, `gemini-4-hydrogen`) labelled every discussion unit: does it raise a discrepancy or not? We checked these labels against a manual annotation of a representative sample of 348 PRs (95% confidence level, 5% margin of error, stratified by repository).
3. **RQ2–RQ4.** In a second sample of PRs, we grouped the comments about the same discrepancy into *episodes* and followed each episode until the PR was merged. For each episode, we coded the kind of discrepancy (RQ2), the code that causes it (RQ3), and what happened to it (RQ4).

## Files

| File | What it contains |
|---|---|
| `paper_results.ipynb` | Notebook that produces every figure and table of the paper and prints the numbers used in the text |
| `episodes_labels.csv` | One row per discrepancy episode, with links and our labels (see below) |
| `annotation/rq1_annotation_guideline.md` | The guideline that defines a discrepancy comment (RQ1) |
| `annotation/rq1_llm_prompt.md` | The prompt given to the LLM to label each discussion unit (RQ1) |
| `data/all_gemini_v0.6.1_gemini-4-hydrogen_raw.jsonl` | The LLM's answer for each discussion unit: label, evidence, and who raised the discrepancy (RQ1) |
| `data/sample_all_prs.csv` | The representative sample of 348 PRs (RQ1) |
| `data/pr_annotations.csv` | Our manual label of each sampled PR: does it contain a discrepancy? (RQ1) |
| `data/pr_comment_annotations.csv` | Our manual label and the LLM label of each discussion unit of the sampled PRs, with a link to the comment (RQ1) |
| `data/accounts_all.csv` | The type of each GitHub account: human, AI review bot, or other bot |
| `data/specmine/pull_requests.parquet` | The SpecMine table of PRs and the spec-driven development tool they use |
| `data/specmine/repo_languages.csv` | The main programming language of each repository, from SpecMine |
| `figures/` | The figures produced by the notebook (PDF) |
| `ai_use_statement.pdf` | How we used generative AI in this study |

## The episode file (`episodes_labels.csv`)

Each row is one discrepancy episode.

- **Identification and links:** `episode_key`, `pr`, `episode_id`, `pr_link` (the PR on GitHub), `comment_links` (the review comments of the episode), and `unit_ids`.
- **Labelling status:** `labelled` is `yes` when the episode has been coded, and `labelled_at` gives the date. The label columns of the other episodes are empty.
- **Labels:** one column per question we answered for each episode.
  - *Decision*: Include, Exclude, or Discuss.
  - *RQ2*: the category and subcategory of the discrepancy, and what participants used to know the intended behavior (specification, code, tests…).
  - *RQ3*: the part of the implementation (source, tests, build, configuration), the code element and its subcategory, who explained the cause, how the code produces the discrepancy, and where.
  - *RQ4*: what change was asked for, how the author responded, who made the change, the outcome, which artifacts were revised, the commit, the order of events, and whether the merged code matches the requirement.
  - The artifact at issue and our rationale.

Episodes labelled *Include* or *Discuss* count as discrepancies; *Exclude* is dropped.

## How to run the notebook

You need Python 3.12 with `pandas`, `pyarrow`, `duckdb`, `matplotlib`, `scikit-learn`, and `jupyter`. From this folder, run:

```bash
jupyter nbconvert --to notebook --execute --inplace paper_results.ipynb
```

## Data source

- **SpecMine v1.0** (July 2026 snapshot), MSR 2027 Mining Challenge, from the Hugging Face mirror `ShyAgarwal/specmine` at revision `ca682c69725fd476cd8a44bf39f1a4ba6969e67c`.
- **Review discussions:** SpecMine does not include review comments, so we collected them from the GitHub API. GitHub content can change over time, so a new collection may differ slightly.
