<!-- Target branch: staging. main only takes the release PR from staging. -->

## What and why

Closes #<issue-number>

<!-- What does this change and which problem does it solve? A pull request from a fork needs a linked, approved issue (see CONTRIBUTING.md). -->

## Evidence it works

<!-- Commands run, new tests, before/after output, screenshots. -->

## Risk

<!-- Two-way door (easy to revert) or one-way (public API, formats, config)? Who or what breaks if this is wrong? -->

## Checklist

- [ ] The linked issue is approved (`ready-for-agent`, `ready-for-human`, `help wanted` or `good first issue`) and this change stays within [SCOPE.md](https://github.com/brokspace/brok/blob/main/SCOPE.md)
- [ ] Targets `staging`, title follows Conventional Commits (`feat(scope): ...`, `fix: ...`)
- [ ] Lint, build and tests pass locally
- [ ] Docs updated for user-visible changes
- [ ] Written with a coding agent? Its commits carry a `Co-Authored-By:` trailer, and a human read the diff
