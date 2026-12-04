# forge metrics

Cost of pull requests built with forge, grouped by forge version: tokens,
active time, review rounds and size per PR. Below that, bench campaigns:
fixed sandbox tasks comparing forge versions and agent-utility A/B runs
with their keep / not-kept verdicts.

Written by `forge-metrics publish`. It holds no repo, PR or branch names and
no dates: repos appear only as random ids, and PRs are scrambled within each
forge version. The commit history shows roughly when rows were added.
`index.html` is the page, `metrics.json` the same rows as data.
