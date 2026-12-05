# Troubleshooting

## The server shows as unhealthy in a directory

Some directories test remote MCP servers without credentials. Kanani Ads requires sign-in, so those probes can show it as unhealthy while it's working normally.

## I can't connect my AI client

Check that:

- you're using `https://ads.kanani.uk/mcp` (the old `paidads-mcp.connectedpaths.com` address is retired)
- you completed the Kanani sign-in when your client asked
- your subscription or trial is active at `https://account.kanani.uk`
- your Google Ads and/or LinkedIn Ads accounts are connected there

## I connected, but tools are unavailable or return no data

Possible causes:

- no active subscription or trial
- an ad-platform connection has expired: reconnect it at `https://account.kanani.uk`
- the client isn't using Streamable HTTP

## Support

- `hello@kanani.uk`
