# profile-link-builder-plugin

View and edit your MOSH profile link, the public profile page for creators, from Claude.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Edits your profile name, catchphrase, introduction, and icon
- Edits the header design, background, and social icons, and the page theme
- Edits the gallery on the media tab and the headings, images, links, maps, social links, and videos on the link tab
- Shows, hides, and reorders your services and reviews

## Example prompts

- Rewrite the introduction on my profile link to mention my new course.
- Add my latest YouTube video to the link tab.
- Hide my old services and move the new course to the top.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- When you ask it to use an image on your computer, Claude uploads the file with `curl` to a one-time upload URL that the MOSH server issues. The file goes only to MOSH's cloud storage.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install profile-link-builder-plugin@mosh-plugins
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
