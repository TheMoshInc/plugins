# applicant-reporter-plugin

Look up the applicants and subscribers of your MOSH products from Claude, with care for their personal information.

MOSH is a Japanese platform where creators sell courses, memberships, and services.

## What it does

- Finds the product and plan you mean, then lists its applicants or subscribers
- Filters by status, such as active subscribers, cancellations, pending bank transfers, or failed installment payments
- Shows one applicant's payment status, survey answers, coupons used, and next installment date

## Example prompts

- List the active subscribers of my monthly coaching plan.
- Who still has a pending bank transfer for my online course?
- Show the payment status and survey answers of the latest applicant to my seminar.

## Requirements

- A MOSH creator account (https://mosh.jp)
- The first time Claude calls a MOSH tool, it asks you to sign in to MOSH in your browser. The plugin does not store any API key or password.

## How it works and what it connects to

This plugin contains only skill instructions and reference files. It does not run scripts, install packages, or start a local server.

- It uses the MOSH MCP server at `https://mcp.api.mosh.jp/`, which reads and changes data in your MOSH account only after you sign in.
- It only reads data from your account and does not change it.

## Installation

```shell
/plugin marketplace add TheMoshInc/plugins
/plugin install applicant-reporter-plugin@mosh-plugins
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
