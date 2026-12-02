# Changelog

All notable changes to this project are listed here. Data refreshes from the ONS aren't listed one by one; each
arrives as its own pull request from the Refresh data workflow.

Versions are dated by month, like `v2026.11`.

## Unreleased

- bezel-charts is now pinned to exactly 1.12.0 instead of a minimum version. The checks redraw every chart
  and compare it byte for byte, so a new Bezel Charts release could fail them on unrelated pull requests.
  Future upgrades come as a Dependabot pull request, with the charts redrawn on that branch before merging
- Social preview image in `assets/social-preview.png`, drawn from the real AI use figures, so shared links show a
  proper card
- New Redraw charts workflow: on Dependabot's pull requests it redraws the charts, commits them to the same
  pull request and runs the checks again. It stops without committing if anything other than the charts
  changes. It uses the shared workflow from Bezel Charts 1.12.1, so a fix there reaches every project
- Dependabot now gives bezel-charts a pull request of its own, checked monthly, and groups the other packages
  and the GitHub Actions
- The checks can be run by hand from the Actions tab
- Removed the fixed random seed from the chart scripts. Bezel Charts has drawn the same SVG every time since
  1.11.0, so it was no longer needed. The charts are unchanged
- Each chart now has a data snapshot next to it (`charts/<name>.spec.json`, from Bezel Charts 1.13.0): the
  exact data and options it was drawn from. If a future Bezel Charts release changes what a chart says, not
  just how it looks, the Redraw charts workflow stops and asks for a look instead of committing. Bezel Charts
  is now 1.13.0, which draws every chart exactly as before

## v2026.11 · November 2026

The launch.

- **State of AI in UK business** report with five findings and a section on jobs, every number worked out from the
  data and redrawn when ONS publishes new figures
- Five charts and three headline tiles, all drawn with [bezel-charts](https://pypi.org/project/bezel-charts/)
- `data/fetch.py` downloads AI use, plans, barriers, depth of use, how AI was adopted, headcount and regional
  figures from the ONS Business Insights and Conditions Survey, back to September 2023
- First monthly challenge, January 2027: The small-business gap
- Checks on every pull request, a weekly data refresh that opens a pull request when a new AI wave is out,
  Dependabot, and contributing, submission and security guides
