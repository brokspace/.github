![Brokspace: your workspace, understood. Local-first search, agents and skills for every developer.](https://raw.githubusercontent.com/brokspace/.github/main/profile/assets/banner.png)

**Your workspace, understood.** Local-first, zero-config, built to be extended.

Brokspace (`brok`) makes a development workspace more productive for individuals and teams. It indexes your code (a single repository, its submodules, or a whole folder of repositories) into a local hybrid search engine, connects it to the LLM you choose (Ollama, LM Studio or a hosted provider), and plugs it into the coding agents you already use. Everything runs on your machine unless you choose a hosted model, and if that one runs out of quota your local model can answer instead.

Working across repositories? A [Meta Workspace](https://github.com/brokspace/brok/blob/main/docs/meta-workspace.md) searches them together and hands the setup to the next engineer, and an [isolated workspace](https://github.com/brokspace/brok/blob/main/docs/memory.md#isolated-workspaces) keeps one client's data apart from the rest.

The platform is built around two ideas:

- **Shards**: small, event-driven programs anyone can write. They react to workspace events (a file changed, a question was asked) on a local, permissioned event bus.
- **Integrations**: built-in skills and an MCP server for Claude Code, Codex, Cursor and GitHub Copilot; OpenAI-compatible local and hosted LLMs; git; S3-compatible storage.

## Quick start

```sh
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/brokspace/brok/main/scripts/install.sh | sh

# Windows (PowerShell)
irm https://raw.githubusercontent.com/brokspace/brok/main/scripts/install.ps1 | iex

# then, inside any repository (or a folder of repositories)
brok init
```

Homebrew, APT and manual installs (managed Windows machines may block the script) are in the
[README](https://github.com/brokspace/brok#install), and a machine without internet access in
[Installing without internet](https://github.com/brokspace/brok/blob/main/docs/offline.md). Prefer your editor? Install
[Brokspace for VS Code](https://marketplace.visualstudio.com/items?itemName=brokspace.brokspace).

`brok init` sets everything up: it detects a local LLM (or tells you how to get one for your hardware), downloads the embedding model, installs the default agent and indexes the workspace. Then:

```sh
brok search "where do we validate tokens"   # hybrid search over your code
brok ask "how does the refresh flow work?"  # answers grounded in your code (starts brok in the background)
brok chat                                   # follow-up questions
brok review                                 # AI review of your uncommitted changes
git add -p && brok commit                   # commit message from the staged diff
brok setup agents                           # skills + MCP for Claude Code, Cursor, VS Code, Codex
```

New to Brokspace? The **[getting started guide](https://github.com/brokspace/brok/blob/main/docs/getting-started.md)** walks you through installation, your first workspace, daily use and configuration.

## Repositories

| Repository | What it is |
|---|---|
| [brok](https://github.com/brokspace/brok) | The CLI and runtime: index, event bus, shard lifecycle, skills and integrations. **Start here.** |
| [vscode](https://github.com/brokspace/vscode) | The extension for VS Code and editors based on it: search, chat, reviews and memory |
| [brok-sdk](https://github.com/brokspace/brok-sdk) | Protocol, `shard.json` schema and Rust client for writing shards |
| [brok-agent](https://github.com/brokspace/brok-agent) | The default system shard: change tracking, pre-indexation review, RAG answers |
| [brok-shard-template](https://github.com/brokspace/brok-shard-template) | A ready-to-fork template for your own shard |
| [brok-obsidian](https://github.com/brokspace/brok-obsidian) | A shard that mirrors a remote Obsidian vault into a read-only copy you can search |
| [brok-fde](https://github.com/brokspace/brok-fde) | Skills for Forward Deployed Engineers: client discovery, contract drift and security review drafts |
| [brok-dock](https://github.com/brokspace/brok-dock) | Skills that map and start the local infrastructure of your repositories |
| [brok-api-watch](https://github.com/brokspace/brok-api-watch) | A shard that warns which repositories an API change may affect |
| [homebrew-brok](https://github.com/brokspace/homebrew-brok) | The Homebrew tap |
| [website](https://github.com/brokspace/website) | brokspace.org and the documentation |
| [example-nestjs](https://github.com/brokspace/example-nestjs) | A NestJS project set up with Brokspace, to try search, ask, review and commit |

## Build on Brokspace

- **Build a shard**: click "Use this template" on [brok-shard-template](https://github.com/brokspace/brok-shard-template), or run `brok shard new my-shard`. The [shard guide](https://github.com/brokspace/brok/blob/main/docs/shards.md) covers the manifest, capabilities and topics.
- **Write a skill**: `brok skill new my-skill` scaffolds an [Agent Skills](https://github.com/brokspace/brok/tree/main/skills) `SKILL.md`. Share it as a skill shard, a repository whose `shard.json` lists its `skills`.

## Contribute

- Read [SCOPE.md](https://github.com/brokspace/brok/blob/main/SCOPE.md) and the [contributing guide](https://github.com/brokspace/brok/blob/main/CONTRIBUTING.md): every change flows issue, triage, spec, tickets, implementation, pull request.
- Look for issues labelled [`good first issue`](https://github.com/search?q=org%3Abrokspace+label%3A%22good+first+issue%22+state%3Aopen&type=issues) or [`ready-for-human`](https://github.com/search?q=org%3Abrokspace+label%3Aready-for-human+state%3Aopen&type=issues).
- Ask questions in [Discussions](https://github.com/brokspace/brok/discussions).
- Report vulnerabilities privately, as described in the [security policy](https://github.com/brokspace/.github/blob/main/SECURITY.md).

Brokspace is licensed under MIT. Releases of `brok` up to v0.26.0 remain available under MIT or Apache-2.0, and a few smaller repositories are still dual-licensed; each repository's `LICENSE` file says which.
