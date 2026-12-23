# agent-rules-workspace

Workspace collaboration rules: batch operations and sub-agent concurrency.

## Install

```bash
git submodule add git@github.com:UiloOrg/agent-rules-workspace.git docs/agents/workspace
```

Use the public parent repository `UiloOrg/agent-rules` to mount all themes at once.
Rules are discovered by their frontmatter `description`; validation is run by the parent workspace.

## Contributing

- Keep rule files focused and each file below 25 KB.
- Every rule requires Skill frontmatter: `name` and `description`.
- Do not include credentials, internal infrastructure, private quotas or unreleased product parameters.
