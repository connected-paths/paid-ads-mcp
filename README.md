<img src="assets/kanani_logo.png" alt="Kanani" width="240" />

# Kanani Ads

Kanani Ads (formerly Paid Ads MCP) is a hosted, read-only MCP server for Google Ads and LinkedIn Ads. It lets marketers use Claude, ChatGPT and other MCP clients to review paid media performance, get a short briefing on what needs attention, and pull report data into their own templates, without exporting spreadsheets or switching between ad platforms.

## What it does

- Briefings: a short read of performance, what needs attention and the next step, with supporting evidence on request
- Report data: one call returns normalised Google Ads and LinkedIn Ads data at account, group, campaign and creative level, for any mix of periods, ready to drop into your own report template
- Google Ads: account and campaign analysis, search terms, recommendations, keyword ideas and forecasts
- LinkedIn Ads: campaign analysis, creative comparison, demographics, targeting audits, and video and Document Ad metrics
- Comparisons only when you ask for them, with the comparison dates stated

It is read-only: it never changes campaigns, budgets or bids.

## MCP endpoint

- Endpoint: `https://ads.kanani.uk/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth through your Kanani account

## Supported platforms

- Google Ads
- LinkedIn Ads

## Authentication and access

Kanani Ads is a hosted, authenticated server.

- Sign in and manage your account at `https://account.kanani.uk`
- Connect your Google Ads and LinkedIn Ads accounts there
- Access needs an active subscription or trial, managed through the same account

More detail:

- [Authentication](./docs/authentication.md)
- [Billing](./docs/billing.md)
- [Supported tools](./docs/supported-tools.md)
- [Troubleshooting](./docs/troubleshooting.md)

## Product website

- `https://kanani.uk/ads/`

## Support

- `hello@kanani.uk`

## Repository purpose

This repository is the public docs and manifest for the hosted Kanani Ads server: metadata, setup guidance and support information for MCP registries, customers and evaluators. The server's source is private.
