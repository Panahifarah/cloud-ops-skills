# Contributing

## Add a provider
1. Pick a lowercase file name for the provider, e.g. `exampleprovider.md`.
2. Add `skills/cloud-ops/providers/<provider>.md`: how to connect (MCP server URL, auth header or method, tool prefixes), cost/billing tools, and where the provider's own docs are.
3. For each capability the provider's MCP server covers, add `skills/cloud-ops-<capability>/providers/<provider>.md`: tool names, required arguments, value formats, async behaviour, and which tools are destructive. Skip capabilities it does not cover.
4. Start every guide with "Unofficial guide; checked <date>" and the server version or tool count you checked against.
5. Add a row to the Providers table in `README.md` and an entry in `CHANGELOG.md`.

## Rules
- Generic rules go in `SKILL.md`; anything vendor-specific goes in `providers/`. Never put a provider or brand name in a skill name.
- Describe only tools and arguments you have seen in the server's tool list or official docs. Mark examples you could not verify as illustrative.
- No API keys, account ids, real domains or IPs in examples.
- Keep `SKILL.md` front matter valid: `name` matching the folder, a plain-text `description`.

## Release
Bump `version` in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`, update `CHANGELOG.md`, tag `vX.Y.Z`.
