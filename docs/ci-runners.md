# Linux CI runners

Linux CI uses the reviewed per-job RunsOn label
`runs-on=trackly-fallback/runner=2cpu-linux-x64`. Repository branches and main
pushes run typechecking and the dependency audit. A fork pull request fails
before checkout with instructions to ask a maintainer to review the patch and
open a pull request from a branch in this repository.

Runner selection is a literal in the workflow. At the start of each month,
verify the repository's `CI_RUNNER_LINUX` setting points to RunsOn. If GitHub
reports a payments or spending-limit refusal, find and fix the hosted route.

The RunsOn GitHub App needs access to this repository. After merging a routing
change, check the completed job and its assigned runner.
