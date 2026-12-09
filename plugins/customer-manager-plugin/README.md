# customer-manager-plugin

Search your MOSH customers (people who purchased your services), manage customer tags, and send them broadcast messages from Claude.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Searches and counts customers, and shows one customer's profile, tags, and reservation history
- Creates customer tags and adds or removes them
- Creates, edits, and deletes scheduled broadcast messages to customers, after checking how many people will receive them

## Example prompts

- Show the profile and reservation history of the customer named Tanaka.
- Create a customer tag "VIP" and add it to Tanaka.
- Schedule a message to all customers with the VIP tag for tomorrow at 10 a.m.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install customer-manager-plugin@mosh-plugins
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
