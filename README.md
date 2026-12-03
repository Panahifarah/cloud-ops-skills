<p align="center">
  <img src=".claude-plugin/icon.png" alt="Cloud Ops Skills logo" width="160" height="160">
</p>

# Cloud Ops Skills

Agent skills that let coding agents (Claude Code, Codex, Cursor and other clients that read `SKILL.md`) manage cloud infrastructure
through a provider's MCP server **safely**: approval before every change, no invented identifiers, verification afterwards, cost checks.

Skills are organised by **capability**, not by vendor. Each skill has a generic workflow plus one guide per provider in `providers/`,
loaded only when that provider is in use. Adding a provider means adding files, not new skills.

| Skill | Capability |
|---|---|
| `cloud-ops` | shared rules for any provider: production safety, identifiers, verification, secrets, cost. Load first |
| `cloud-ops-cdn` | CDN, cloud DNS, nameserver/DNSSEC setup, WAF rules, DDoS protection |
| `cloud-ops-compute` | servers, plans, images, networks, volumes, security groups |
| `cloud-ops-storage` | S3-compatible object storage: buckets, policies, CORS, lifecycle, versioning, lock, replication |
| `cloud-ops-database` | managed databases: clusters, backups, resize, users, IP allow lists |
| `cloud-ops-logging` | log spaces, routing rules, forwarders |

## Providers

| Provider | Guides | MCP server | Checked |
|---|---|---|---|
| ArvanCloud (unofficial) | all six skills | hosted, `https://mcp.arvancloud.ir` | 2026-12-03, 205 tools |

Provider guides are unofficial and community-maintained. This project is not affiliated with, sponsored or endorsed by any provider listed;
provider names are used only to say which service a guide works with and are trademarks of their owners.

## Install

### Skills
Pick one, then restart the agent; skills load automatically from their descriptions.

**Claude Code plugin:**
```
/plugin marketplace add Panahifarah/cloud-ops-skills
/plugin install cloud-ops-skills@cloud-ops-skills
```

**Any agent** with the [`skills`](https://www.npmjs.com/package/skills) CLI:
```sh
npx skills add Panahifarah/cloud-ops-skills --skill '*' --global
```

**By hand** (pin a release tag):
```sh
git clone --branch v0.1.0 https://github.com/Panahifarah/cloud-ops-skills.git
mkdir -p ~/.claude/skills && cp -r cloud-ops-skills/skills/* ~/.claude/skills/
```

### Provider MCP server
Connect your provider's MCP server to the agent with a key that has only the permissions you need (read-only unless you want changes).

ArvanCloud with Claude Code, key from an environment variable:
```sh
claude mcp add arvancloud --scope user --transport http https://mcp.arvancloud.ir \
  --header "Arvancloud-Api-Key: apikey ${ARVANCLOUD_API_KEY}"
```
This stores the expanded key in `~/.claude.json`. To keep it out of config files, use a `headersHelper` that reads the key
from a secret store at connect time:
```sh
secret-tool store --label='ArvanCloud API key' service arvancloud account machine-user   # paste key at the prompt
cat > ~/.local/bin/arvancloud-mcp-headers <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
printf '{"Arvancloud-Api-Key":"apikey %s"}\n' "$(secret-tool lookup service arvancloud account machine-user)"
EOF
chmod 700 ~/.local/bin/arvancloud-mcp-headers
claude mcp add-json --scope user arvancloud \
  '{"type":"http","url":"https://mcp.arvancloud.ir","headersHelper":"'"$HOME"'/.local/bin/arvancloud-mcp-headers"}'
```

## Privacy
The skills are instructions only. They collect nothing and send nothing; the agent talks only to the MCP servers you configure.

## Contributing
New providers and fixes are welcome: see [CONTRIBUTING.md](CONTRIBUTING.md). Changes: [CHANGELOG.md](CHANGELOG.md).
Mirrors: [GitHub](https://github.com/Panahifarah/cloud-ops-skills), [Gitea](https://src.panahifar.ir/ahp/cloud-ops-skills).

## License
[CC BY 4.0](LICENSE). © 2026 Amir Husayn Panahifar.
