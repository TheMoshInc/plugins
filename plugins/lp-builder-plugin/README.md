# lp-builder-plugin

Build, edit, and publish MOSH landing pages from Claude through a guided conversation.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Confirms your requirements on one screen pre-filled from your MOSH account, with at most two questions
- Works for sales pages and for pages that do not sell, such as LINE sign-ups, free gifts, and info sessions
- Suggests three design directions, a page structure, and the copy for your approval
- Designs the page as HTML and shows it to you before building it in MOSH
- Builds the page section by section, saves it as a draft, and reviews it with you
- Edits a saved page one element at a time, and publishes it after your approval

## Example prompts

- Build a landing page for my online coaching course.
- Make a LINE sign-up page for my free mini course.
- Change the headline of my seminar landing page.
- Publish the landing page draft we made yesterday.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- When you ask it to use an image on your computer, Claude uploads the file with `curl` to a one-time upload URL that the MOSH server issues. The file goes only to MOSH's cloud storage.
- For background and location photos only, it can search Wikimedia Commons (`https://commons.wikimedia.org/`) for CC0 or public domain photos. It downloads a photo and uploads it to MOSH only after you approve it.
- To use an image from your MOSH file library on a landing page, Claude downloads it to a temporary file and uploads a copy to MOSH as a public image, only after you approve it. The original file stays private.
- Where Claude can write files, it saves the hearing result as a Markdown file (`hearing_<date>.md`) in your current directory and reads earlier hearing files from the same place, including those from `creator-hearing-plugin`. In Claude Code, it also writes the HTML design to a file so you can open it in your browser.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install lp-builder-plugin@mosh-plugins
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
