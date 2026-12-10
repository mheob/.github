# Contributing

Thank you for helping. This is the default guide for all repositories of [mheob](https://github.com/mheob) that have no `CONTRIBUTING.md` of their own. If a repository has one, that one wins.

## Before you start

- Look through open and closed issues first; the topic may already be covered.
- Open an issue (in English) before you write code, so the idea can be discussed. Use the bug or feature template.
- Report security problems privately, never in a public issue. See [SECURITY.md](SECURITY.md).

## Pull requests

- Branch from the default branch and keep the change focused on one issue.
- The PR title follows [Conventional Commits](https://www.conventionalcommits.org), for example `fix(parser): handle empty input`. Pull requests are squash-merged and the title and description become the commit message.
- Fill in the PR template and put a closing keyword such as `Closes #123` in the description.
- Run the checks of the repository (format, lint, types, tests) before you push. CI must be green.
- A code owner (see `CODEOWNERS`) must approve.

## Dependency updates

Renovate opens the updates and Kodiak merges them once the checks pass. Major updates carry a `major ⚠️` label, which stops Kodiak from merging them; they are reviewed and merged by hand.

## Conduct

By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).
