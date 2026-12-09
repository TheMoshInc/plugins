# creator-context-plugin

Collect a snapshot of your MOSH account in one pass, as a starting point for other work such as building landing pages or analyzing sales.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Reads your products, plans, landing pages, workflows, LINE account, twelve months of sales, customer and contact counts, membership sites, and social accounts
- Saves the result as a Markdown snapshot without personal information about your customers
- Returns a short summary of the snapshot

## Example prompts

- Collect a snapshot of my MOSH account.
- Save a snapshot of my MOSH account to the notes folder.
- Summarize my MOSH products, sales, and contacts before we plan a new landing page.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- It saves the snapshot as a Markdown file (`creator_context_<environment>_<date>.md`) in your current directory, or at the path you give.
- It only reads data from your account and does not change it.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install creator-context-plugin@mosh-plugins
```

## Troubleshooting

- **Claude says it cannot reach MOSH, or asks you to sign in again:** run `/mcp`, select the MOSH server, and sign in again in your browser.
- **A tool returns a permission or "not found" error:** check that you signed in with the MOSH account that owns the data.
- **Nothing happens when you ask:** check that the plugin is enabled with `/plugin`, and mention MOSH in your request.

## Support

- Help center: https://help.mosh.jp
- Product questions and bug reports: https://mosh.channel.io/home

## Terms

Use of this plugin is subject to the MOSH Terms of Service (https://mosh.jp/terms), the MOSH Privacy Policy (https://mosh.jp/privacy-policy), and the MOSH MCP usage rules (https://moshjp.notion.site/MOSH-MCP-366647fa6ef6806dabfbd279a8956a17). See [LICENSE](LICENSE).
