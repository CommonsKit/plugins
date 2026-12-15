# Commons Kit

Commons Kit is a website platform for towns, cities, counties and villages. This plugin connects your AI assistant to your Commons Kit site so it can work on the site for you: draft and publish news posts and events, post emergency alerts, build pages from blocks, upload media, update navigation, departments and staff, and run the launch checklist.

## What it contains

- **The `commons-kit-admin` skill**: instructions and reference material (tool reference, recipes, page-building guide, troubleshooting) that teach the assistant how a Commons Kit site is organized and how to use the tools safely.
- **The Commons Kit MCP server**, a remote server at `https://app.commonskit.com/api/mcp`. Nothing runs on your computer.

## What it sends and where

The assistant calls the Commons Kit MCP server over HTTPS. Each call carries the request the assistant makes (for example the text of a post you asked it to draft) and an OAuth access token. No other service is contacted. The plugin contains no scripts, hooks or binaries.

## Install

- **Claude Code**: `/plugin install commons-kit --marketplace CommonsKit/plugins` (or `claude plugin marketplace add CommonsKit/plugins`, then `claude plugin install commons-kit@commons-kit`).
- **Claude and ChatGPT apps**: add Commons Kit from the connector or plugin directory, or add `https://app.commonskit.com/api/mcp` as a custom connector.

## Connecting

1. A Tenant Admin turns on **MCP access** in **Settings > Connected apps** in the Commons Kit admin.
2. Connect the Commons Kit connector in your assistant. A Commons Kit sign-in page opens; sign in with your normal admin account (SSO and MFA apply) and approve the permissions you want to grant.

The assistant always acts as you, never with more than your role allows, and every action is recorded in your site's audit log. Delete tools only preview until you confirm, and sending newsletters or SMS to residents needs a permission that is never ticked by default. You can disconnect at any time from **Settings > Connected apps**.

Full guide: https://www.commonskit.com/docs/developers/connecting-an-ai-assistant

## Support

https://www.commonskit.com/docs/getting-help/help-center-and-support or hello@commonskit.com
