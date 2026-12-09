# contact-broadcast-plugin

Create and manage broadcasts to your MOSH contact list (email subscribers and LINE friends) from Claude.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Drafts, schedules, edits, unschedules, and deletes email and LINE broadcasts
- Searches past and scheduled broadcasts
- Checks how many LINE messages you can still send this month
- Applies MOSH's sending rules, such as no immediate sending, tracking consent, and attachment limits

## Example prompts

- Draft an email broadcast announcing my new course and schedule it for next Monday at 9 a.m.
- Show my scheduled LINE broadcasts.
- How many LINE messages can I still send this month?

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- When you ask it to use a file on your computer, Claude uploads the file with `curl` to a one-time upload URL that the MOSH server issues. The file goes only to MOSH's cloud storage, or Mux, the video hosting service MOSH uses for videos.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install contact-broadcast-plugin@mosh-plugins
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
