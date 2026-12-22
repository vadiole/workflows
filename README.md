# workflows

Shared GitHub Actions workflows.

## attribution-cleanup

Keeps AI attribution out of pull requests. Coding agents such as Claude Code add "Generated with Claude Code" footers, session links and co-author trailers; this workflow removes what can be removed and fails the check on the rest.

On every pull request, and again on every edit of it:

- Removes from the description: "Generated with/by Claude Code" lines, `claude.ai/code` session links, "Requested by" lines that link to a session, and Claude co-author lines.
- Fails when the title, the description, the branch name or a commit message still carries such attribution.
- Fails when a commit's author or committer is not the repository owner.

A workflow cannot rewrite commits or rename a branch, so those are reported, not fixed. Pull requests from forks are skipped.

### Use

Add `.github/workflows/attribution-cleanup.yml` to a repository:

```yaml
name: attribution cleanup

on:
  pull_request:
    types: [opened, edited, reopened, synchronize]

permissions:
  contents: read
  pull-requests: write

jobs:
  cleanup:
    uses: vadiole/workflows/.github/workflows/attribution-cleanup.yml@main
```

### Inputs

- `strict` (default `true`): also fail on any mention of Claude or Anthropic. Set it to `false` in a repository that legitimately names them, such as one holding agent settings.
- `authors`: extra GitHub logins allowed as commit authors, comma-separated.
