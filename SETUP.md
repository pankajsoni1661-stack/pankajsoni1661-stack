# Setup

1. Create a public repo named exactly like your GitHub username and copy everything here into it, including `.github`.
2. Open `data.json` and replace `YOUR-GITHUB-USERNAME`, `YOUR-REPO` and `YOUR-LINKEDIN-ID`. Point each project `url` at its real repo.
3. Run `python generate_terminal.py` to rebuild `README.md`, `terminal.svg` and `assets/`. Commit and push.
4. In GitHub Settings > Actions > General > Workflow permissions, allow read and write. On the Actions tab run **Refresh profile activity** once to fill the GitHub Signal section. It then refreshes on schedule.

## Files
- `data.json`: all your text, roles, stack and projects.
- `generate_terminal.py`, `section_art.py`: generate the animated SVG panels and the README.
- `terminal.template.svg`: the animated header.
- `scripts/update_analytics.py` and `.github/workflows/`: the live GitHub activity block.

The candlestick chart is illustrative, not real prices.

The Codeforces rating (1503) is typed into `data.json` under `focus`. Update it by hand when it changes.
