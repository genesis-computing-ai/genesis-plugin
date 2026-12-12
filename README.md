# Genesis plugins for Claude Code

Work with [Genesis](https://genesiscomputing.com) data agents from Claude Code. This marketplace has two plugins: `genesis`, the hosted front door for everyone, and `genesis-data-agents`, only for a self-hosted Genesis server you already run.

## Install

Add the marketplace once, in Claude Code:

```text
/plugin marketplace add genesis-computing-ai/genesis-plugin
```

Then install the plugin that fits:

| You... | Install | What you get |
|---|---|---|
| use Genesis (most people) | `/plugin install genesis@genesis` | The hosted Genesis server at `https://mcp.genesiscomputing.io/mcp`. Sign in once; if you don't have a Genesis yet, one is set up for you in about a minute. Works on machines with no browser too. See [plugins/genesis](plugins/genesis/README.md). |
| run your own self-hosted Genesis server | `/plugin install genesis-data-agents@genesis` | Claude Code asks for your Genesis server URL and connects to it with browser sign-in. Adds skills for handing work to Genesis agents, Prover and blueprints. See [plugins/genesis-data-agents](plugins/genesis-data-agents/README.md). |

From your shell instead of a session:

```bash
claude plugin marketplace add genesis-computing-ai/genesis-plugin
claude plugin install genesis@genesis               # hosted Genesis (most people)
claude plugin install genesis-data-agents@genesis   # only for a self-hosted Genesis server
```

### Which one

- **`genesis`** is the hosted front door for everyone. It connects to `https://mcp.genesiscomputing.io/mcp`, signs you in, and reaches your Genesis, including one it sets up for you. Use it unless you run your own Genesis server.
- **`genesis-data-agents`** is only for a self-hosted Genesis server you already run, at your own URL (for example `https://genesis.yourcompany.com`).

Install one of them, not both: each adds a Genesis server and a skill that answers the same requests.

### Upgrading `genesis` from 0.2

Before 0.3, the `genesis` plugin had a `genesis-setup` server and a setup flow that created a Try Me and added it as a second server named `genesis` with a token. 0.3 replaces both with the single hosted server. After `claude plugin update genesis@genesis`, remove the server the old setup added (`claude mcp remove genesis -s user`) and delete `~/.config/genesis/tryme.key` if it exists, or ask Claude to clean up old Genesis entries.

The hosted server is also listed for other clients (Codex, Cursor, VS Code, Claude Desktop) at [genesis-computing-ai/genesis-mcp](https://github.com/genesis-computing-ai/genesis-mcp).

## Moved from genesis-claude-plugin

`genesis-data-agents` used to live in the `genesis-computing` marketplace at [genesis-computing-ai/genesis-claude-plugin](https://github.com/genesis-computing-ai/genesis-claude-plugin). To switch:

```bash
claude plugin uninstall genesis-data-agents@genesis-computing
claude plugin marketplace remove genesis-computing
claude plugin marketplace add genesis-computing-ai/genesis-plugin
claude plugin install genesis-data-agents@genesis
```

## Updates

Claude Code does not auto-update third-party marketplaces by default. To turn it on: run `/plugin`, open the **Marketplaces** tab, select **genesis**, and turn on auto-update. To update by hand, run `claude plugin update <plugin>@genesis`.

Maintainers: users receive a new copy of a plugin only when `version` in its `plugins/<plugin>/.claude-plugin/plugin.json` changes, so bump it with every release.

## Support

- Docs: https://docs.genesiscomputing.com
- Email: support@genesiscomputing.ai

## License

Apache-2.0. See [LICENSE](LICENSE).
