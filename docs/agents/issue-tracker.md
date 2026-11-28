# Issue tracker: AI-WORKSPACE

Issues and specs for this repo live as GitHub issues in the private tracker `panopticorp-ai/AI-WORKSPACE`, each with the label `project:gods-eye-view`. GitHub Issues are **disabled** on `linkendr/gods-eye-view` (a public fork of `bilawalsidhu/gods-eye-view`), and nothing upstream is filed. Keep tracker data (issue numbers, titles, private detail) out of this public repository. Use the `gh` CLI for all operations, always with `-R panopticorp-ai/AI-WORKSPACE`.

## Conventions

- **Create an issue**: `gh issue create -R panopticorp-ai/AI-WORKSPACE --label project:gods-eye-view --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> -R panopticorp-ai/AI-WORKSPACE --comments`, filtering comments by `jq` and also fetching labels.
- **List issues**: `gh issue list -R panopticorp-ai/AI-WORKSPACE --label project:gods-eye-view --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Comment on an issue**: `gh issue comment <number> -R panopticorp-ai/AI-WORKSPACE --body "..."`
- **Apply / remove labels**: `gh issue edit <number> -R panopticorp-ai/AI-WORKSPACE --add-label "..."` / `--remove-label "..."`
- **Close**: `gh issue close <number> -R panopticorp-ai/AI-WORKSPACE --comment "..."`

Tracker: `panopticorp-ai/AI-WORKSPACE`, label `project:gods-eye-view`. Code and pull requests: `linkendr/gods-eye-view` (public fork; upstream `bilawalsidhu/gods-eye-view`, which is not ours to file in). `gh` infers the code repository from `git remote -v` inside a clone, so the tracker needs `-R` every time.

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number> --comments` and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh pr list --state open --json number,title,body,labels,author,authorAssociation,comments` then keep only `authorAssociation` of `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR`, or `NONE` (drop `OWNER`/`MEMBER`/`COLLABORATOR`).
- **Comment / label / close**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

Tracker issues and pull requests of this repository are in different repositories, so a bare `#N` is ambiguous: write `panopticorp-ai/AI-WORKSPACE#N` for a tracker issue and resolve a bare number with `gh pr view <number>`.

## When a skill says "publish to the issue tracker"

Create an issue in `panopticorp-ai/AI-WORKSPACE` with the label `project:gods-eye-view`.

## When a skill says "fetch the relevant ticket"

Run `gh issue view <number> -R panopticorp-ai/AI-WORKSPACE --comments`.

## Wayfinding operations

Used by `/wayfinder`. Every `gh issue` and `gh api repos/<owner>/<repo>/...` call below targets `panopticorp-ai/AI-WORKSPACE` (pass `-R panopticorp-ai/AI-WORKSPACE` to every `gh` command), and every issue created below also carries `project:gods-eye-view`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create -R panopticorp-ai/AI-WORKSPACE --label wayfinder:map --label project:gods-eye-view`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (`gh api` on the sub-issues endpoint). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `project:gods-eye-view` and `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). GitHub reports `issue_dependencies_summary.blocked_by` (open blockers only, the live gate). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Frontier query**: list the map's open children (`gh issue list -R panopticorp-ai/AI-WORKSPACE --label project:gods-eye-view --state open`, scoped to the map's sub-issues / task list), drop any with an open blocker (`issue_dependencies_summary.blocked_by > 0`, or an open issue in the `Blocked by` line) or an assignee; first in map order wins.
- **Claim**: `gh issue edit <n> -R panopticorp-ai/AI-WORKSPACE --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> -R panopticorp-ai/AI-WORKSPACE --body "<answer>"`, then `gh issue close <n> -R panopticorp-ai/AI-WORKSPACE`, then append a context pointer (gist + link) to the map's Decisions-so-far.

## Pull requests that reference an issue

A fix for an `incident` or `alert` issue is one pull request whose body says `Refs panopticorp-ai/AI-WORKSPACE#N`, never `Fixes` or `Closes`: GitHub would close the issue at merge, before the ledger sees the check recover. The ledger or the issue's owner closes it. Work under a parent or spec issue says `Refs` for that issue, so one ticket's merge does not close the parent. Always write the full `panopticorp-ai/AI-WORKSPACE#N` form, because the tracker is not this repository.
