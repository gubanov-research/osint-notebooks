# osint-notebooks — rules for Claude Code

This repository is **public** (GitHub). These rules add to the `CLAUDE.md` of the parent working folder.

- Code and methodology only. Never add `data/`, `private/`, `.env`, datasets (`*.csv`, `*.tif`, `*.zip`, `*.parquet`), anything about people (victims, workers, sources) or credentials.
- README, notebook text and code comments are in English.
- No absolute paths (Windows user folders, user names) in notebook outputs or code. Silence warnings that print local paths; check outputs before saving.
- API keys and tokens come from environment variables only.
- Before every commit: show the list of files and the changes (`git status`, `git diff --cached --stat`, and the diff of anything non-trivial) and wait for the user's approval. Commit and push only when the user asks.
- Before committing a notebook, strip run noise: `metadata.widgets` and per-cell `metadata.execution`; keep outputs that document results.
- After a notebook is final and cleaned, rebuild its reading page with the personal tool `nb_pages.py` (`docs/<notebook>.html` and `docs/index.html`) and commit it together with the notebook. Interactive maps go on these pages; GitHub does not render them in notebooks. The first markdown cell of each notebook ends with a "Reading version" link to its page.
- A pre-commit hook (`.git/hooks/pre-commit`; its source is kept outside this repository, in the personal tools folder) blocks `.env`, `data/`, `private/`, token-like strings and local user paths. Never bypass it (`--no-verify`); fix the cause instead.
