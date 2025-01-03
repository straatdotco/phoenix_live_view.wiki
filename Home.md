## Create new branch with heex warning disabled

1. New branch from tag `git checkout -b v1.0.1--heex-warning-disabled v1.0.1`
2. Disable heex warning `git cherry-pick e830db82` https://github.com/straatdotco/phoenix_live_view/commit/e830db82
3. `git push -u origin v1.0.1--heex-warning-disabled`

Then update the LiveView `branch:` in `mix.exs`