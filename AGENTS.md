# AGENTS.md

## Layout

- `.claude-plugin/marketplace.json` - Claude Code marketplace `sentimony`.
- `.agents/plugins/marketplace.json` - Codex marketplace `sentimony`.
- `.github/workflows/ci.yml` - validation: both files parse, list the same plugins with the
  same `source`, every `ref` exists as a tag in its source repository, and each Claude Code
  `version` equals its `ref` without `v`.
- `.github/workflows/auto-reviewer.yaml` - Auto Reviewer caller of
  `sentimony/github-workflows` `shared-auto-reviewer.yaml`, pinned to the full SHA of a commit in
  `main` of that repository with the version in a comment (`@<sha> # vX.Y.Z`; the pin lives
  only in the caller's `uses:` line); it waits for the `validate` job of `CI` and reviews the
  PR as yngwald.

## Plugins

Every entry is a `url` source pinned to a release tag of its source repository:

| Plugin | Repository | Path | Ref |
| --- | --- | --- | --- |
| `agentflow` | `sentimony/agentic-workflow` | `.` | `v0.0.43` |
| `skills` | `sentimony/skills` | `.` | `v0.0.127` |
| `cross-agent` | `sentimony/cross-agent` | `.` | `v0.0.25` |

## Rules

- The marketplace holds no plugin code: an entry only points at a tag of its source.
- Both marketplace files carry the same entries in the same order with the same `url` and
  `ref`. Both files use `{"source": "url", "url", "ref"}` without `path`: the plugins live at the
  repository root. A `git-subdir` source with `path: "."` is not used: Codex 0.166.0 does not list
  such entries, and Claude Code 2.1.322 installs only the top-level files of the repository from
  it (no `skills/`). Claude Code entries also carry
  `description`, `category`, and `keywords` from the source plugin, and `version`, equal to `ref`
  without `v` (bump it together with `ref`); Codex entries carry
  `policy` and `category`.
- After a release tag in a source repository, bump the `ref` of its entries in both files,
  the Claude Code `version`, the table above, the `README.md` plugin table, and the tags in the
  README Antigravity `agy plugin install` commands with a patch release of this repository;
  that release also moves the README `Version:` line to its own new tag.
  A `ref` always names an existing tag, never a branch.
- Before merging, install the changed plugins from the branch in a throwaway config:
  `CLAUDE_CONFIG_DIR=<tmp> claude plugin marketplace add <checkout>` and
  `claude plugin install <plugin>@sentimony`; `CODEX_HOME=<tmp> codex plugin marketplace add
  <checkout>` and `codex plugin add <plugin>@sentimony`. Create `<tmp>` first (`mktemp -d`):
  Codex refuses a missing `CODEX_HOME` ("that path does not exist").
- Tags: annotated `v0.0.x`, patch bumps only, on the squash commit in `main`; the message lists
  every entry and its `ref`. A published tag is never moved or recreated.
- Branches are squash-merged into `main` via PR; the branch is deleted after merge. `main` accepts
  no direct pushes.
- The signs §1-§9 are permanent identifiers of the rules, not their order in this document. §4 covers
  only the local checkout and branch: the limits on commits, pushes and tags hold after a squash too.
- §2 In replies to the user, give every mention of an issue, pull request or merge request as a
  Markdown link to it (`[#247](https://github.com/<owner>/<repo>/pull/247)`, from another
  repository `[<owner>/<repo>#66](...)`), in lists and tables too: the Claude Code terminal
  makes a link clickable, and a bare number is not.
- §3 One task, one worktree: make a new branch only together with its worktree from the fresh
  `origin/main` (`git fetch origin`, then
  `git worktree add --no-track -b <branch> <path> refs/remotes/origin/main`). The main checkout (the
  first path of `git worktree list`) always stays on the fresh `main`: make no branch and do no task
  in it. Update it (`git merge --ff-only refs/remotes/origin/main`) only when it has no uncommitted
  changes. Do not switch a worktree to `main`: a branch checked out in a worktree blocks
  `git switch main` in the main checkout.
- §4 After a squash merge bring the main checkout to the fresh `main` (`git fetch origin`, on another
  branch also `git switch main`, then `git merge --ff-only refs/remotes/origin/main`), remove the
  worktree of the merged branch (`git worktree remove <path>`; it deletes the ignored files in it
  without a message: first copy to the main checkout those whose content no command can bring back (a
  filled `.env/` file, say), overwrite nothing there, and when a file there differs or a copy fails,
  keep the worktree and report it) and delete the merged local branch with `git branch -D <branch>`: Git
  does not see a squashed branch as merged, so `git branch -d` may refuse it. Leave a main checkout with
  uncommitted changes, or on the branch of another open PR, as it is and report it. Remove the worktree
  and the branch only when both checks hold: `git rev-parse --verify refs/heads/<branch>` prints the
  merged head of the PR (`gh pr view <n> --json headRefOid`), and merging the branch into `origin/main`
  would change nothing: `git merge-tree --write-tree refs/remotes/origin/main refs/heads/<branch>`
  succeeds and prints the same tree as `git rev-parse --verify "refs/remotes/origin/main^{tree}"`. On an
  error or a difference keep both and tell the user which check failed.
- §6 Name a new branch `YYMMDDtHHMM-dev-session` by the current local date and time (a lowercase `t`,
  `date +%y%m%dt%H%M`), without a topic or a version number.
- §7 Uncommitted changes you did not make (the user's or another session's) are valid: work on top of
  them, do not revert them, and do not include them in your commits unless asked.
- §8 The user's personal preferences are in the gitignored `AGENTS.local.md` beside this file: when it
  exists, read it before the first reply. In a worktree without it, read the one in the main checkout
  (the first path of `git worktree list`). Where the two files disagree, this one wins.
  @AGENTS.local.md
- §9 Before a commit, merge or PR open the skill `git-gotchas`; before a shell script or a scripted text
  edit, `shell-gotchas`; before running a subagent or an agent CLI, and before writing a brief for one,
  `agent-cli-gotchas`; before editing a workflow, `actions-gotchas`. When the one you need is not
  installed, name it in one line of the final reply and go on without it.
- License: MIT, Ihor Orlovskyi.
- English only, plain hyphen.
