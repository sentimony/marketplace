# marketplace

Public plugin marketplace of sentimony: one place to install Sentimony agent skills as Claude
Code and Codex plugins.

Version: `v0.0.29`

## Plugins

| Plugin | Version | Skills |
| --- | --- | --- |
| [cross-agent](https://github.com/sentimony/cross-agent) | 0.0.18 | `cross-agent` |
| [agentic-workflow](https://github.com/sentimony/agentic-workflow) | 0.0.39 | `agentic-workflow`, `resolve-issue`, `resolve-pr`, `resolve-ci`, `resume-task`, `specify`, `plan-craft`, `implement`, `verify`, `cr-request`, `cr-received`, `cross-cr`, `reverse-cross-cr`, `finalize` |
| [skills](https://github.com/sentimony/skills) | 0.0.123 | `scope-triage`, `doc-preview`, `plan-crafting`, `inline-plan-dev`, `subagents-implement`, `worktree-isolation`, `parallel-agents`, `tdd`, `cross-review`, `reverse-cross-review`, `request-review`, `received-review`, `debug`, `verify-gate`, `branch-finish`, `prose-craft`, `dashfix`, `negafix`, `skill-crafting`, `echarts`, `playwright-debug`, `agent-browser-debug`, `commit-all`, `gh-switch`, `frontend-craft`, `vitest`, `typescript`, `maintain-agents-md`, `secret-hygiene`, `session-learnings`, `transfer-context`, `skills-workflow` |

Both Claude Code and Codex entries use a `url` source with a release tag `ref`: the
plugin manifests and `skills/` directory live at the root of each source repository. The plugin names are
`agentflow`, `skills`, and `cross-agent`.

A `git-subdir` source with `path: "."` is not used: Claude Code 2.1.322 installs only the
top-level files of the repository from it (no `skills/`).

Installation from these pins was checked on 2026-12-02 in throwaway configs: Claude Code
2.1.334 and Codex 0.172.0 install all three plugins with their skills (cross-agent 1,
skills 31, agentflow 12). Skill invocation inside the hosts and Antigravity remain
unverified; the host validation matrix is tracked in
[agentic-workflow issue 29](https://github.com/sentimony/agentic-workflow/issues/29).

`cross-agent` is a separate experimental plugin. Install it alongside `agentflow`
when using delegation with the workflow owner adapter. Basic delegation has no
workflow dependency. Installation was checked as above; invocation and provider
resume remain unverified, and the remaining evidence is tracked in
[agentic-workflow issue 31](https://github.com/sentimony/agentic-workflow/issues/31).

## Install

Claude Code:

```sh
claude plugin marketplace add sentimony/marketplace
claude plugin install agentflow@sentimony
claude plugin install skills@sentimony
claude plugin install cross-agent@sentimony
```

Codex:

```sh
codex plugin marketplace add sentimony/marketplace
codex plugin add agentflow@sentimony
codex plugin add skills@sentimony
codex plugin add cross-agent@sentimony
```

Antigravity (`agy` installs from the repository URL; the `/tree/<tag>` form pins the release tag):

```sh
agy plugin install https://github.com/sentimony/agentic-workflow/tree/v0.0.39
agy plugin install https://github.com/sentimony/skills/tree/v0.0.123
agy plugin install https://github.com/sentimony/cross-agent/tree/v0.0.18
```

Since `v0.0.23`, `session-learnings` (formerly in `agentflow`) and `transfer-context`
(formerly in `cross-agent`) ship in the `skills` plugin: update all three plugins together so
that neither skill disappears or is installed twice.

Since `v0.0.8`, `agentflow` replaces `aw`. The catalog contains one workflow entry,
`agentflow`. Update your marketplace catalog, then migrate an existing `aw` installation:

1. Claude Code:

   ```sh
   claude plugin uninstall aw@sentimony
   claude plugin install agentflow@sentimony
   ```

2. Codex:

   ```sh
   codex plugin remove aw@sentimony
   codex plugin add agentflow@sentimony
   ```

Since `v0.0.2`, `skills` holds every skill of sentimony/skills: the former `devflow`,
`writing`, `skill-crafting`, and `echarts` plugins are gone, so uninstall them
(`claude plugin uninstall devflow@sentimony` or
`codex plugin remove devflow@sentimony`, and so on) and install `skills`. To pick up a new
release, update the marketplace (`claude plugin marketplace update sentimony`) and reinstall.

## License

MIT
