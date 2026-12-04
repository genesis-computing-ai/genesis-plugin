# Genesis plugins for Claude Code

Work with [Genesis](https://genesiscomputing.com) data agents from Claude Code. This marketplace has two plugins: one sets Genesis up for you, the other connects Claude Code to a Genesis you already have.

## Install

Add the marketplace once, in Claude Code:

```text
/plugin marketplace add genesis-computing-ai/genesis-plugin
```

Then install the plugin that fits:

| You... | Install | What you get |
|---|---|---|
| don't have Genesis yet | `/plugin install genesis@genesis` | Claude walks you through signing up for a free Try Me instance (or installing Genesis Desktop, or Genesis in your Snowflake or Databricks account), then connects itself to it. See [plugins/genesis](plugins/genesis/README.md). |
| already have a Genesis server | `/plugin install genesis-data-agents@genesis` | Claude Code asks for your Genesis server URL and connects to it with browser sign-in. Adds skills for handing work to Genesis agents, Prover and blueprints. See [plugins/genesis-data-agents](plugins/genesis-data-agents/README.md). |

From your shell instead of a session:

```bash
claude plugin marketplace add genesis-computing-ai/genesis-plugin
claude plugin install genesis@genesis               # new to Genesis
claude plugin install genesis-data-agents@genesis   # connect a Genesis you already have
```

### Use one or the other for the same Genesis

The setup flow in `genesis` ends by adding your own Genesis (your Try Me instance, for example) as an MCP server named `genesis`. The `genesis-data-agents` plugin also provides an MCP server named `genesis`. Both point Claude Code at a Genesis server, so for the same Genesis instance use one or the other, not both. If you set up with `genesis` and later want the `genesis-data-agents` skills, remove the server setup added (`claude mcp remove genesis`) before installing `genesis-data-agents`.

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
