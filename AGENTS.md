# Repository instructions

The Quotalogic plugin for Claude, Codex and ChatGPT contains workflows in `skills/`, the Hugin MCP connection in `.mcp.json`, and setup guides in `docs/connect/`.

## Version

For every change, bump the patch version in `.claude-plugin/plugin.json` and `.codex-plugin/plugin.json`. Both values must match.

## Guides and skills

Keep setup guides, skills, references and manifests in English. Use Quotalogic for product-facing text. Keep shared skills and references free of product names.

## Verification

Run `claude plugin validate .` and run the skill compatibility test in the Hugin repository. Keep the shared workflows in sync with the other distribution and the server rules.
