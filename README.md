# When the Specification and the Code Disagree

This package contains the data and code for our study of GitHub code reviews.

A specification describes what software should do. We looked for comments where reviewers said the code, tests, or settings did something different.

## What we asked

1. How often do reviewers point out a mismatch?
2. What kinds of mismatches do they find? How do they know what the software should do?
3. Which part of the code, tests, or settings caused the problem?
4. How did the team respond? Did they fix it?

## What we studied

We started with 5,979 pull requests (PRs) from SpecMine. A pull request is a proposed change to a project.

We found discussions on 3,647 PRs. We counted each review thread, review summary with text, or comment on the PR as one discussion unit. A thread includes the first comment and its replies.

Gemini labelled all 36,351 discussion units. We checked its answers against human labels for a sample of 348 PRs.

## Where to find the data

| File or folder | What it contains |
|---|---|
| [episodes_labels.csv](episodes_labels.csv) | 80 labelled episodes from 49 PRs |
| [data/sample_all_prs.csv](data/sample_all_prs.csv) | The 348 PRs we sampled |
| [data/pr_annotations.csv](data/pr_annotations.csv) | Whether reviewers reported a mismatch in each sampled PR |
| [data/pr_comment_annotations.csv](data/pr_comment_annotations.csv) | Links, human labels, and some saved AI labels for 3,970 discussion units |
| [Gemini answers](data/all_gemini_v0.6.1_gemini-4-hydrogen_raw.jsonl) | Gemini’s label and reasons for each discussion unit |
| [data/accounts_all.csv](data/accounts_all.csv) | Which GitHub accounts belong to people, AI bots, or other bots |
| [data/specmine/](data/specmine/) | Pull requests and project languages |
| [annotation/](annotation/) | Our labelling guide and the prompt we gave Gemini |
| [figures/](figures/) | Charts from the study |
| [ai_use_statement.pdf](ai_use_statement.pdf) | How we used AI |

## How to read the episode file

An episode groups comments about the same possible mismatch in one PR. Each row in `episodes_labels.csv` is one labelled episode. It links to the PR and comments and records what happened.

We counted 77 episodes as mismatches. We marked 72 as **Include** and 5 as **Discuss**. The file also keeps the 3 episodes marked **Exclude** so you can see why we left them out.

## How to run the notebooks

Use Python 3.12. Open a terminal in this folder and run the following commands.

```bash
python -m pip install jupyter pandas pyarrow requests
jupyter notebook
```

Open a notebook in [src/](src/) and run its cells from top to bottom. Each notebook writes its own CSV file in `src/` when run from there.

| Notebook | What it does |
|---|---|
| [sample_all_prs.ipynb](src/sample_all_prs.ipynb) | Gets discussions from GitHub, counts them, and picks a sample of PRs |
| [accounts_all.ipynb](src/accounts_all.ipynb) | Gets review activity from GitHub and groups accounts by type |
| [pr_annotations.ipynb](src/pr_annotations.ipynb) | Marks a PR as `yes` if any of its discussion units has a human label of `yes` |
| [pr_comment_annotations.ipynb](src/pr_comment_annotations.ipynb) | Reads the saved Gemini answers and writes only the `ai_label` column for all 3,970 sampled units |
| [episodes_labels.ipynb](src/episodes_labels.ipynb) | Builds episode IDs and links. It needs a file that is missing from this package. |

**The episode notebook cannot run with the files provided.** It needs `annotation/episode_units.json` to tell it which comments belong to each episode. GitHub does not store those groups. You can read the 80 labelled episodes directly in [episodes_labels.csv](episodes_labels.csv).

For notebooks that use GitHub, enter your GitHub token when asked or set `GITHUB_TOKEN` before starting Jupyter. The notebooks may pause when GitHub limits requests. Comments can change over time, so a new download may give different results.

## Data source

We used [SpecMine v1.0 on Hugging Face](https://huggingface.co/datasets/ShyAgarwal/specmine/tree/ca682c69725fd476cd8a44bf39f1a4ba6969e67c) from July 2026. We collected review discussions through the GitHub REST API.
