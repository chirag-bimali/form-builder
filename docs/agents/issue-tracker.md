# Issue Tracker: GitHub

Issues and specs for this repository live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a temporary body file for multiline content when needed.
- **Read an issue**: `gh issue view <number> --comments`, including labels in the result.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate label and state filters.
- **Comment on an issue**: `gh issue comment <number> --body "..."`.
- **Apply or remove labels**: `gh issue edit <number> --add-label "..."` or `gh issue edit <number> --remove-label "..."`.
- **Close an issue**: `gh issue close <number> --comment "..."`.

Infer the repository from `git remote -v`; `gh` does this automatically when run inside a connected clone. Until a GitHub remote is configured, issue publication is blocked.

## Pull Requests As A Triage Surface

**PRs as a request surface: no.** Set this to `yes` if the repository later treats external pull requests as feature requests.

When set to `yes`, pull requests use the same labels and states as issues through the equivalent `gh pr` operations. GitHub shares one number space across issues and pull requests, so resolve an ambiguous `#42` with `gh pr view 42` and fall back to `gh issue view 42`.

## When A Skill Says "Publish To The Issue Tracker"

Create a GitHub issue.

## When A Skill Says "Fetch The Relevant Ticket"

Run `gh issue view <number> --comments`.

## Wayfinding Operations

The map is one GitHub issue and its tickets are child issues.

- **Map**: create one issue labelled `wayfinder:map` containing Notes, Decisions-so-far, and Fog.
- **Child ticket**: link an issue to the map as a GitHub sub-issue. If sub-issues are unavailable, add it to a task list in the map and include `Part of #<map>` in the child.
- **Blocking**: use GitHub issue dependencies. If dependencies are unavailable, include `Blocked by: #<n>, #<n>` in the child.
- **Frontier query**: choose the first open, unassigned child in map order that has no open blocker.
- **Claim**: assign the issue to the current user before making other changes.
- **Resolve**: comment with the decision, close the child, and append a context pointer to the map's Decisions-so-far.
