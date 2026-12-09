# line-rich-menu-plugin

Create and manage the LINE rich menus of your MOSH LINE account from Claude.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Creates rich menus, including tabbed menus that switch between pages
- Shows and edits menus, button links, and menu bar text
- Replaces background images and sets the default menu
- Deletes menus

## Example prompts

- Create a rich menu with three buttons: Course info, Book a session, and Contact.
- Create a tabbed rich menu with two pages.
- Make the spring campaign menu the default menu.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- When you ask it to use a background image on your computer, Claude uploads the file with `curl` to a one-time upload URL that the MOSH server issues. The file goes only to MOSH's cloud storage.
- It may also download a background image from a MOSH media URL to check its size before using it.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install line-rich-menu-plugin@mosh-plugins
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
