# Repository instructions

The Quotalogic plugin for Claude, Codex and ChatGPT contains workflows in `skills/`, the Hugin MCP connection in `.mcp.json`, and setup guides in `docs/connect/`.

## Version

Set both plugin manifest versions to the selected published staging tag during promotion. Include product-specific changes in the next promoted release.

## Guides and skills

Keep setup guides, skills, references and manifests in English. Use Quotalogic for product-facing text. Keep shared skills and references free of product names.

## Cross-repository changes

Develop all shared skills and references in `intergalactic-planb/plugins` (local checkout `hugin-plugins/staging/plugins`), including changes required by Hugin. Additions, edits, renames and deletions under `skills/` go to staging first. Test them with Hugin there. Each staging version has its own release.

When the team chooses a published staging tag for distribution, run `python3 scripts/promote-skills.py <staging-tag>` from the staging checkout. This opens a release PR in each product repository with the tagged skills and references. Review and merge each PR to publish that product's release. Both product manifests use the selected published staging version. Products may stay on an older release until their promotion PRs merge. Brand settings, locales, MCP endpoints and packaging stay in their respective repositories.

Keep the integrations identified as exclusive in the Quotcat repository instructions, along with their documentation, assets, build scripts and release steps, in that repository only.

## Verification

Run `claude plugin validate .` and run the skill compatibility test in the Hugin repository. For a promotion, compare the shared skills with the selected staging tag.
