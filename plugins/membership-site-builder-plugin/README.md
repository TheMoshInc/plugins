# membership-site-builder-plugin

Build, edit, and publish MOSH membership sites from Claude.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Shows the folders and contents of a membership site
- Creates folders and lessons, and edits their content
- Formats lesson text with tables, text colors, and centered text, using the same options as the MOSH editor
- Uploads videos, audio, and thumbnails from your computer
- Publishes content after reviewing it with you

## Example prompts

- Show the folders and lessons of my membership site.
- Add a lesson to the Beginner folder and upload lesson1.mp4 from my Videos folder.
- Publish the new lessons in the Beginner folder.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- When you ask it to use a video, audio, or image file on your computer, Claude uploads the file with `curl` to a one-time upload URL that the MOSH server issues. The file goes only to MOSH's cloud storage or the video hosting service MOSH uses.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install membership-site-builder-plugin@mosh-plugins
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
