# contact-list-manager-plugin

Search and manage your MOSH contacts (LINE friends and email subscribers) and their contact tags from Claude.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Searches and counts contacts, and shows one contact's details
- Deletes contacts
- Creates and renames contact tags, and adds or removes them by name or by search condition
- Organizes contact tags into tag groups: lists, creates and renames groups, and moves tags between them
- Starts a CSV import of email addresses

## Example prompts

- How many email subscribers do I have?
- Add the tag "Seminar attendee" to the LINE friends who joined in October.
- Put my seminar tags into a tag group called "Seminars".
- Import the email addresses in contacts.csv.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- When you ask it to use a CSV file on your computer, Claude uploads the file with `curl` to a one-time upload URL that the MOSH server issues. The file goes only to MOSH's cloud storage.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install contact-list-manager-plugin@mosh-plugins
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
