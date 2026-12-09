# product-builder-plugin

Create and manage MOSH products, product plans, and coupons from Claude.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Creates, updates, duplicates, reorders, publishes, and deletes products and plans
- Sets up what buyers get after purchase, such as membership site access, thank-you pages and emails, redirects, and review requests
- Sets which membership site folders each plan can view, and for how long
- Issues, enables, disables, and deletes coupons

## Example prompts

- Create a product for my coaching program with a monthly plan of 5,000 yen.
- Let buyers of the premium plan view the Advanced folder of my membership site for 90 days.
- Issue a 20% off coupon for my course that is valid until the end of the month.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install product-builder-plugin@mosh-plugins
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
