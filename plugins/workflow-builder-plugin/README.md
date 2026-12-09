# workflow-builder-plugin

Build, review, and run MOSH workflows (automated step messages) from Claude.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Creates workflows step by step, with triggers, actions, and branches, and publishes them after your approval
- Manages entry routes and tracking consent, and duplicates workflows
- Reviews an existing workflow, draft or published, for configuration mistakes, and checks how a published one has actually run

## Example prompts

- Build a workflow that sends three step messages to new LINE friends.
- Review my welcome workflow for configuration mistakes.
- Check how my published onboarding workflow has run.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- When you ask it to use a video on your computer, Claude uploads the file with `curl` to a one-time upload URL that the MOSH server issues. The file goes only to MOSH's cloud storage, or Mux, the video hosting service MOSH uses for videos.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install workflow-builder-plugin@mosh-plugins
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
