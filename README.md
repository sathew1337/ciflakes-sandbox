# ciflakes-sandbox

![flaky CI](flaky.svg)

Test data for [ciflakes](https://github.com/sathew1337/ciflakes). The failures in this repository are intentional.

Every 30 minutes the `Flaky` workflow runs three jobs:

| Job | Behaviour |
|---|---|
| `test (random)` | fails about 30% of the time |
| `test (stable)` | always passes |
| `test (slow)` | sleeps past its 1 minute timeout about 20% of the time |

When a run fails, the `Rerun failed` workflow re-runs the failed jobs once, the way a person would click "Re-run failed jobs". Its condition only allows a re-run of the first attempt, so it can't loop.

All scheduled runs use the same commit, so this repository produces both kinds of flaky results ciflakes looks for: a job that fails and then passes in a later attempt of the same run, and runs on the same commit that disagree.

Try it:

```sh
npx ciflakes sathew1337/ciflakes-sandbox --days 1
```

The badge above was made with `ciflakes sathew1337/ciflakes-sandbox --badge flaky.svg`: the share of job executions in the last 30 days that were flaky failures.

MIT licensed.

A pull request to try the ciflakes note on a random failure.
