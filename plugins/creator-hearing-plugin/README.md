# creator-hearing-plugin

Confirm what you want to build with MOSH in a single round trip, using a hearing sheet that Claude fills in from your account in advance.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Pre-fills a hearing sheet about your offer, target customer, and call to action from your MOSH account
- Shows the whole sheet at once so you only confirm or correct it
- Saves the confirmed answers as a hearing file that other skills, such as the landing page builder, read

## Example prompts

- Start a hearing for a new landing page for my yoga course.
- Pre-fill the hearing sheet from my MOSH account so I can confirm it.
- Update my last hearing file with a new target customer.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- It saves the result as a Markdown file (`hearing_<date>.md`) in your current directory, or at the path you give, and reads earlier hearing files from the same place.
- It only reads data from your account and does not change it.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install creator-hearing-plugin@mosh-plugins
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
