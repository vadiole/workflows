# workflows

Shared GitHub Actions workflows for my repositories.

## pull-request

Removes generated-by and requested-by lines from a pull request description, then fails when the title, description, branch name or a commit still carries AI attribution, or when a commit's author or committer is not the repository owner.

Add `.github/workflows/pull-request.yml` to a repository:

```yaml
name: pull request

on:
  pull_request:
    types: [opened, edited, reopened, synchronize]

permissions:
  contents: read
  pull-requests: write

jobs:
  hygiene:
    uses: vadiole/workflows/.github/workflows/pull-request.yml@main
```

Inputs:
- `strict` (default `true`): also fail on any mention of the assistant or its maker. Set `false` in repositories that hold agent settings.
- `authors`: extra GitHub logins allowed as commit authors, comma-separated.

