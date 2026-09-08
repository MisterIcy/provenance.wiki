# Skills

Detailed descriptions of every skill shipped by the `provenance` plugin. For a quick overview, see the [README](https://github.com/MisterIcy/provenance#whats-included).

## git-committer

Turns your working tree into one or more clean, well-scoped commits. It:

1. Inspects `git status`/`git diff` and groups the pending changes into logically separate commits (splitting a single file into hunks when it mixes unrelated edits).
2. Writes a Conventional Commits-formatted message for each group, in a plain, developer-readable voice.
3. Shows you the full plan — files and exact commit messages — before touching git, so you approve (or adjust) it first.
4. Commits each group only after approval.

Trigger it explicitly ("commit these changes", "split this into commits") or just by wrapping up a work session with uncommitted changes. Whether committing and pushing require approval first is controlled by the `git_committer_auto_commit` / `git_committer_auto_push` plugin options.

## git-committer-setup

One-time (or refresh) setup that samples your recent commit history and writes a personalized style profile (`.claude/git-committer-style.md`) so `git-committer` matches your actual voice instead of a generic default. Run it explicitly, e.g. "learn my commit style" or `/provenance:git-committer-setup`.

## pr-description-sync

Checks whether the current branch's open GitHub PR title/description still accurately reflects its actual diff and commit history, and updates it via `gh pr edit` if it has drifted (e.g. review feedback changed the approach but the description still describes the old one). Triggers on an explicit request to sync/refresh a PR description, and automatically after a `git push` when the `pr_sync_enabled` plugin option is on and the branch has an open PR.

## skill-creator

A meta-skill for scaffolding and validating new Agent Skills — following the open [agentskills.io](https://agents.md/) standard, with extra guidance for Claude Code-specific frontmatter. Use it when you want to create a new `SKILL.md` or review/fix an existing one.

## subagent-creator

A meta-skill for scaffolding and reviewing Claude Code subagents — Markdown files with YAML frontmatter under an `agents/` directory. Use it when you want to create a new subagent, split a task into delegatable specialist agents, or review/fix an existing subagent's frontmatter, tool scoping, or description.

## mariadb-sql

Reference knowledge for reviewing, writing, or tuning SQL against MariaDB: correctness pitfalls, performance and optimizer internals, query profiling, safety, feature availability by version, and version-gated modernization rewrites. Loaded automatically when SQL work implies a MariaDB target (explicit mention, `my.cnf`, storage-engine names, a `10.x`/`11.x`/`12.x` version string).

## phpunit

Reference knowledge for writing, running, debugging, and improving PHPUnit tests — CLI runner, fixtures, test doubles, coverage, assertions, attributes/annotations, XML configuration, and the event system, version-gated across PHPUnit 9 through 13.
