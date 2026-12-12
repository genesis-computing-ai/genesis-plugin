# Genesis plugin for Claude Code

[Genesis](https://genesiscomputing.com) by Genesis Computing runs enterprise-ready AI data agents that work on your own data. They run SQL across Snowflake, Databricks, Postgres and more, and build data pipelines, dashboards, apps, migrations and scheduled Missions.

This plugin is the hosted front door to Genesis. It adds two things to Claude Code:

| Component | What it does |
|---|---|
| `genesis` MCP server | The hosted Genesis server at `https://mcp.genesiscomputing.io/mcp` (streamable HTTP with OAuth sign-in). No API key, header or token to copy. In `/mcp` it shows as `plugin:genesis:genesis`. |
| `genesis` skill | Tells Claude which Genesis tool fits a request (list agents, ask an agent, find and describe tables, lineage, SQL) and how to sign you in, including on machines with no browser. Run it directly as `/genesis:genesis`. |

## Install

In Claude Code:

```text
/plugin marketplace add genesis-computing-ai/genesis-plugin
/plugin install genesis@genesis
```

Or from your shell:

```bash
claude plugin marketplace add genesis-computing-ai/genesis-plugin
claude plugin install genesis@genesis
```

If you installed from your shell while a session was running, type `/reload-plugins` in that session, or start a new one.

## Sign in

Sign in once. If you don't have a Genesis yet, one is set up for you in about a minute (a free Genesis in the cloud), with nothing to answer and no code to type.

- **With a browser:** type `/mcp`, choose `plugin:genesis:genesis` and sign in with your Genesis account.
- **With no browser** (SSH session, container, CI): ask Claude to sign you in to Genesis. It calls the `sign_in` tool and gives you one short link to open on any device, such as your phone or laptop.

To run Genesis another way, ask Claude about Genesis Desktop, Snowflake Marketplace or Databricks Marketplace. Nothing is installed on your computer or in your cloud account without your OK.

Already run your own self-hosted Genesis server? Use the `genesis-data-agents` plugin from this marketplace instead.

## Upgrading from 0.2

Version 0.2 had a `genesis-setup` server and a setup flow that added your Try Me as a second server named `genesis` with a token. Version 0.3 replaces both with the single hosted `genesis` server. After you update, remove the server the old setup added, if you have it:

```bash
claude mcp remove genesis -s user
rm -f ~/.config/genesis/tryme.key
```

Or ask Claude to clean up old Genesis entries; it asks you first.

## Updates

Claude Code does not auto-update third-party marketplaces by default. To turn it on: run `/plugin`, open the **Marketplaces** tab, select **genesis**, and turn on auto-update. To update by hand, run `claude plugin update genesis@genesis`.

## What it sends where

The plugin runs no local code. Claude Code connects to `https://mcp.genesiscomputing.io/mcp`, and the requests you make through Genesis tools go to that server and to your own Genesis. See the [privacy policy](https://genesiscomputing.com/privacy) and [terms of use](https://genesiscomputing.com/termsofuse).

## Support

- Docs: https://docs.genesiscomputing.com
- Other clients and the tool list: https://github.com/genesis-computing-ai/genesis-mcp
- Email: support@genesiscomputing.ai

## License

Apache-2.0. See [LICENSE](LICENSE).
