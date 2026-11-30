# Repository instructions

This repository distributes skills under `plugins/<plugin>/skills/<skill>/`.
Start with [CONTRIBUTING.md](CONTRIBUTING.md).

- `typescript-project-setup`, `typescript-build-references`, `typescript-strict`,
  `typescript-update`, and `typescript-publish-types` are implemented. Keep unfinished skills' automatic
  invocation disabled and their not-implemented behavior explicit unless
  implementing and evaluating them.
- Keep plugin metadata synchronized across root, Claude, and Codex manifests,
  and keep all four marketplace manifests in sync.
- Benchmark fixtures and evaluation tooling are maintained separately from the
  distributed skills. Include evaluation evidence in PRs; do not invent results.
- Run `npm run validate` after changing skills, manifests, or repository tooling.
  These checks are structural, not agent evaluations.
- Plugin versions are maintained manually.

## References and evidence

Unless a human explicitly authorizes the specific reference:

- Do not link to private GitHub repositories or their contents.
- Do not refer to Azure DevOps (AzDO) pipeline run IDs, including in URLs.
- Do not refer to commit hashes from Azure DevOps repositories, including
  abbreviated hashes and hashes embedded in URLs.

Apply these restrictions to repository files, commit messages, pull requests,
issues, and agent responses. Existing references are not authorization to repeat
them. Use public sources or describe the relevant evidence without the restricted
links or identifiers.
