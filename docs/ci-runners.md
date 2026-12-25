# Linux CI runners

This repository is public, so CI runs on GitHub-hosted `ubuntu-latest`, written literally in
`.github/workflows/ci.yml`. No repository variable selects the runner.

Repository branches and main pushes run typechecking and the dependency audit. A fork pull request
fails before checkout with instructions to ask a maintainer to review the patch and open a pull
request from a branch in this repository.
