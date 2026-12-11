# Contributing to Brokspace

Thanks for your interest! This file is the default contributing guide for every repository in the [brokspace](https://github.com/brokspace) organization that does not have its own.

The full guide, including the polyrepo development setup, lives in [brok/CONTRIBUTING.md](https://github.com/brokspace/brok/blob/main/CONTRIBUTING.md). The short version:

1. **Check the scope.** Brokspace stays simple, local-first and zero-config. Domain-specific behaviour belongs in a shard or a skill. Read [SCOPE.md](https://github.com/brokspace/brok/blob/main/SCOPE.md) and [`.out-of-scope/`](https://github.com/brokspace/brok/tree/main/.out-of-scope) before proposing something new.
2. **Open an issue** with the bug or idea form. It is labelled `needs-triage` and goes through the triage flow described in [triage-labels.md](https://github.com/brokspace/brok/blob/main/docs/agents/triage-labels.md). Issues labelled `ready-for-human`, `ready-for-agent`, `help wanted` or `good first issue` are ready to pick up.
3. **Agree on the approach** in the issue for anything non-trivial. Big changes get a spec and are split into small tickets.
4. **Open a pull request against `staging`** using the template: what and why, evidence it works, and the risk (one-way or two-way door). Titles follow [Conventional Commits](https://www.conventionalcommits.org/). CI must be green. Link the approved issue in the description (`Closes #123`).

## Pull requests start with an issue

Every change flows issue, triage, spec, tickets, implementation, pull request. A pull request from a fork needs a linked issue that a maintainer has approved:

- The PR description says `Closes #123` (or `Fixes #123`, `Refs #123`).
- The issue is out of `needs-triage` and carries `ready-for-agent`, `ready-for-human`, `help wanted` or `good first issue`. Not sure? Comment on the issue and ask before you write code.
- The change stays within [SCOPE.md](https://github.com/brokspace/brok/blob/main/SCOPE.md).

The **Issue first** check looks for the link and the approval. A pull request without an approved issue fails it, gets the `needs-issue` label and one comment (both go away once the issue is approved and the description is edited or the check is re-run), and may be closed without review. Nothing is lost: open the issue, link it, and reopen or resubmit. Typos, broken links and tiny doc fixes can skip the issue. Maintainers, Dependabot and the release bots are not affected.

Propose a feature or a fix by opening an issue with the bug or idea form of the repository. Small, well scoped starters carry `good first issue`.

## Check locally before you push

Run the same checks CI runs before you push. If a repository documents something different, its own guide and `AGENTS.md` win.

- Rust repositories (brok, brok-sdk, brok-agent, brok-shard-template, brok-api-watch, brok-obsidian):

  ```sh
  cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test
  ```

- VS Code extension: `npm ci && npm run lint && npm run typecheck && npm run l10n:check && npm test`.
- Website: `pnpm install --frozen-lockfile && pnpm lint && pnpm types:check && pnpm build`.
- NestJS example: `pnpm install --frozen-lockfile && pnpm exec eslint "{src,apps,libs,test}/**/*.ts" && pnpm build && pnpm test`.
- Skill repositories (brok-fde, brok-dock): `scripts/check.sh` with `brok` on your `PATH`.
- Homebrew tap: see its CONTRIBUTING.

## Branches and pull requests

```text
feature branch --PR, squash--> staging --release PR, merge commit--> main --> tag vX.Y.Z
```

- **`staging`** is the default branch and the integration branch. Nobody pushes to it directly, maintainers included: every change arrives as a pull request.
- **`main`** is the release branch. It only takes the release PR from `staging`, opened and kept up to date by the Promote workflow. Releases and tags are cut from `main`.

A pull request into `staging` merges when:

- the CI checks of the repository pass;
- the title follows Conventional Commits (the `policy / title` check): it becomes the squash commit message;
- review conversations are resolved.

No approval is required, so nothing waits on a person: turn on auto-merge (`gh pr merge --auto --squash`) and the PR merges itself once green. Reviews are welcome and any open conversation blocks the merge until it is resolved. The human checkpoint is the release PR into `main`.

Pull requests written by coding agents follow the same rules. They carry a `Co-Authored-By:` trailer naming the agent and get the `ai-agent` label automatically. The "Git workflow" section of each repository's `AGENTS.md` spells the flow out for agents.

Coding agents: every repository has an `AGENTS.md` with its conventions and commands. Brokspace's built-in skills (`brok skill export`) encode the same workflow.

## Licensing of contributions

Each repository states its license in its `LICENSE` file. `brok`, `brok-agent`, `brok-api-watch`, `brok-shard-check`, `brok-sdk` and `website` are licensed under `MIT` only (since 2026-12-11; earlier releases remain available under `MIT OR Apache-2.0`), and so is the VS Code extension. Other repositories can still be `MIT OR Apache-2.0` until they are changed; read the `LICENSE` file of the repository you contribute to. Unless you state otherwise, a contribution you submit is licensed under the license of that repository, without additional terms or conditions (inbound = outbound). We do not require a CLA or a sign-off. Only contribute work you have the right to license this way, and keep the copyright and license notices of any code you copy, which must be compatible with these terms.

## Name and logo

The code license does not cover the Brokspace name or logo; see [TRADEMARKS.md](TRADEMARKS.md).

Questions go to [Discussions](https://github.com/brokspace/brok/discussions). Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md).
