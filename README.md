# Justworks MCP Marketplace

The [Justworks MCP server](https://mcp.justworks.com/) connects your AI agent
to your Justworks account. This repository is the plugin marketplace for it:
install the `justworks` plugin to get the MCP server set up in Claude Code,
Codex, or Grok Build.

## Justworks MCP server

| **Server** | **URL** | **Purpose** |
| --- | --- | --- |
| `justworks` | `https://mcp.justworks.com/` | Read and update payroll, pay stubs, employee records, benefits, deductions, and time-off information. |

Your agent can read:

- Company details, and member and employment details.
- Payroll and pay stubs.
- Benefits, deductions, and time off.
- Subscriptions and state unemployment insurance information.

Your agent can also make changes in your Justworks account:

- **Time off:** create, update, review, and cancel time-off requests, and
  manage time-off policies and balances.
- **Deductions:** create, update, and cancel deductions.
- **Members:** invite members and update member details.

These changes take effect in your live Justworks account. Review each change
before you let your agent make it.

- **Authentication:** sign in with your Justworks account when your agent
  first connects to the server.
- **Permissions:** your agent can only read and change what your Justworks
  account is allowed to.

## Skills

The plugin also bundles [Agent Skills](https://agentskills.io/): workflows
that build on the MCP server. Skills run automatically when your request
matches what they do, and you can also invoke one by name. In Claude Code,
for example, run `/justworks:payroll-variance`.

| **Skill** | **Useful for** |
| --- | --- |
| [`fully-loaded-cost`](plugins/justworks/skills/fully-loaded-cost/SKILL.md) | Finding what an employee, team, or the whole company really costs, including wages, employer taxes, Justworks fees, workers' comp, and the employer share of benefits. |
| [`payroll-variance`](plugins/justworks/skills/payroll-variance/SKILL.md) | Finding out why a payroll looks higher or lower than usual, or scanning recent payrolls for anything unusual. |
| [`time-off-request-triage`](plugins/justworks/skills/time-off-request-triage/SKILL.md) | Reviewing pending time-off requests against balances and team overlaps, and approving or declining the ones you choose. |
| [`widget-whos-out`](plugins/justworks/skills/widget-whos-out/SKILL.md) | Building a "Who's Out" phone Home Screen widget showing who's out today and tomorrow, and how many time-off requests are waiting for approval. |

### Skill structure

Each skill has its own folder under
[`plugins/justworks/skills/`](plugins/justworks/skills/) and follows the
[Agent Skills specification](https://agentskills.io/specification).

- `SKILL.md` (required) starts with YAML frontmatter followed by Markdown
  instructions. The frontmatter must include `name`, which matches the skill
  folder name, and `description`, which explains what the skill does and when
  to use it. Other fields, such as `metadata`, are optional.
- `scripts/` (optional) contains executable code the agent can run.
- `references/` (optional) contains documentation the agent can read as needed.
- `assets/` (optional) contains static resources such as templates and images.

## Installation

Install the `justworks` plugin to get the MCP server and skills together.

### Claude Code

Add the Justworks marketplace and install the plugin from your terminal.

```sh
claude plugin marketplace add justworkshr/mcp-marketplace
claude plugin install justworks@justworks
```

Start a new Claude Code session after installation. See the
[Claude Code marketplace documentation](https://code.claude.com/docs/en/plugins/install#add-a-marketplace)
for details.

### Codex

Add the Justworks marketplace and install the plugin from your terminal.

```sh
codex plugin marketplace add justworkshr/mcp-marketplace
codex plugin add justworks@justworks
```

Start a new Codex session after installation.

### Grok Build

On a Teams or Enterprise plan, import
`https://github.com/justworkshr/mcp-marketplace` as a team marketplace from
**Dashboard** → **Plugins & MCPs**. Once it’s available to your team, open
**Customize** in Grok Build and install **Justworks**.

To install locally, clone this repository and copy the plugin folder into
Grok Build’s local plugins directory, then restart Grok Build.

```sh
git clone https://github.com/justworkshr/mcp-marketplace.git
mkdir -p ~/.cursor/plugins/local
cp -R mcp-marketplace/plugins/justworks ~/.cursor/plugins/local/justworks
```

Open **Customize** to find the Justworks skills and the `justworks` MCP server.
See the [Grok Build plugin documentation](https://docs.grok.com/build/agents-window/plugins)
for local import settings and team marketplace setup.

### npx skills

Use the [`npx skills`](https://skills.sh/) CLI to choose skills from this
repository. This installs skills only; connect the MCP server separately as
described below.

```sh
npx skills add https://github.com/justworkshr/mcp-marketplace
```

## Connect to the MCP server directly

To use the MCP server without the plugin, add `https://mcp.justworks.com/` as a
remote (streamable HTTP) MCP server in your client.

```sh
# Claude Code
claude mcp add --transport http justworks https://mcp.justworks.com/

# Codex
codex mcp add justworks --url https://mcp.justworks.com/
codex mcp login justworks
```

In other MCP clients, add a remote server with the same URL. Check your
client's documentation for the configuration format.

## License

Licensed under the [Apache License, Version 2.0](LICENSE). See [NOTICE](NOTICE)
for copyright information.
