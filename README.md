![oss-tracker](banner.svg)

# oss-tracker

**Which open issue can I solve today?** This program looks every morning, so that we don't have to. It goes through about a hundred open-source projects in neuroscience, AI and data science, and keeps one list of issues that suit a newcomer.

**Today's list: [ISSUES.md](ISSUES.md)**

## Why does it exist?

Many issues with the label "good first issue" are already taken, or somebody is working on them without saying so in the label. You only notice it after reading the whole thread. So the program reads the thread for us and marks such issues before we spend an evening on them.

## How does it work?

| Step | What happens |
|---|---|
| 1. Check the old list | Issues that were closed, given to somebody, or already have an open pull request leave the list. If somebody asked "can I work on this?", the issue gets a ⚠️. |
| 2. Look for new ones | It searches the projects in `config.json` for beginner labels. On Mondays it also looks for new projects by topic. |
| 3. Give points | Neuroscience counts more than AI, and AI more than general tools. Fresh and quiet issues get extra points. |
| 4. Write the list | The best ones stand at the top of `ISSUES.md`. Issues that are ours have a ⭐. |

It runs on GitHub Actions once a day, and it uses no language model. The points are simple rules that you can read in `score()` in [scan.py](scan.py).

## Make it your own

1. Copy the repository and write your user name into `github_user` in `config.json`.
2. Open **Actions**, choose **daily-oss-scan**, and press **Run workflow**.

| You'd like | Change in `config.json` |
|---|---|
| other projects | `repos`: group 3 counts most, group 1 least |
| a longer or shorter list | `limits`: `max_active`, `max_new_per_run`, `max_per_repo` |
| other research areas | `discovery`: `topics` |
| other labels to count more | `labels` |

To test it without the internet: `python tests/test_scan.py`. You only need Python, no extra packages.

## What can't it do?

- **It doesn't know how hard an issue is.** It only sees the label, the age and the comments. So read the thread before you start.
- **It can miss a claim.** It looks for typical phrases, and people are creative.

---

*Part of [syllabus.exe](https://github.com/PManiAwasthi): I take AI apart to see how it really works.*
