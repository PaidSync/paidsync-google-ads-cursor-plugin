# Google Ads by PaidSync.ai for Cursor

Campaign management, keyword research, search terms, negative keywords, ad copy, bidding and budgets for Google Ads: Search, Performance Max and Shopping campaigns, PPC audits and ROAS reporting, from Cursor.

This plugin connects Cursor to your own Google Ads account through PaidSync's hosted Google Ads MCP server, `https://mcp.paidsync.ai/mcp/google-ads`. Every change waits for your approval.

## Install in Cursor

1. Open **Customize** in the Cursor sidebar, search for **Google Ads by PaidSync.ai** and click **Install**. Until the listing is live, use the setup without the marketplace below.
2. Cursor opens PaidSync's sign-in in your browser. Sign in, or create an account (the free plan needs no card), then connect your Google Ads account.
3. Ask something like "Audit my Google Ads account and rank the problems by money at stake."

**Without the marketplace.** Add the server to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for every project, then open Cursor Settings, MCP, and sign in when Cursor asks:

```json
{
  "mcpServers": {
    "paidsync-google-ads": {
      "type": "http",
      "url": "https://mcp.paidsync.ai/mcp/google-ads"
    }
  }
}
```

This gives you the Google Ads tools. The skills, commands, rule and agent below come with the plugin.

## Try asking

```text
Audit my Google Ads account and rank the problems by money at stake.
Show search terms from the last 30 days that spent money with zero conversions.
Research keywords for a new search campaign for running shoes in the UK.
Write 15 responsive search ad headlines based on my best ads.
How is my Performance Max campaign doing, and what controls can I set?
```

## What the plugin adds

| Component | What ships |
| --- | --- |
| MCP server | 1: `paidsync-google-ads`, `https://mcp.paidsync.ai/mcp/google-ads` (see `mcp.json`), Google Ads tools only |
| Skills | 13, listed below |
| Commands | 3: `/google-ads-audit`, `/google-ads-report`, `/google-ads-connect` |
| Agent | 1: `paidsync-google-ads-specialist` |
| Rule | 1: `use-paidsync-google-ads` (pick the account, read before writing, approval for every change) |
| Hooks, scripts, binaries | None |

**Skills:**
- `google-ads`: Google Ads campaign management
- `google-ads-account-audit`: Google Ads audit
- `google-ads-wasted-spend`: Find Google Ads wasted spend
- `google-ads-search-terms`: Google Ads search term report triage
- `google-ads-keyword-research`: Google Ads keyword research
- `google-ads-ad-copy`: Write Google Ads ad copy
- `google-ads-launch-campaign`: Launch a Google Ads campaign
- `google-ads-bidding-budgets`: Google Ads bidding and budget optimization
- `google-ads-performance-max`: Google Ads Performance Max (PMax) management
- `google-ads-shopping`: Google Shopping ads
- `google-ads-conversion-tracking`: Google Ads conversion tracking
- `google-ads-reporting`: Google Ads reporting
- `google-ads-setup`: Connect Google Ads to Cursor

## Approval model

- Reads come first. Every change to a Google Ads account is drafted, previewed with a dry run where the tool offers one, and applies only after you say yes.
- Pausing, removing or disabling needs an explicit confirmation for that exact change.
- Cursor also asks before it runs each tool unless you turn on auto-run.
- PaidSync changes campaign settings only. It never moves money or processes payments; billing stays between you and Google.

## Network and execution surface

- **One network endpoint**: `https://mcp.paidsync.ai/mcp/google-ads`. No local server, no other host.
- **OAuth in the browser, no keys.** You sign in to PaidSync, then connect Google Ads on Google's own OAuth screen. No API key or token goes in the plugin, your config or the chat.
- **Nothing runs on your machine.** Skills, commands, the rule and the agent are plain Markdown.

Details: [Security](https://paidsync.ai/security) · [Privacy](https://paidsync.ai/privacy) · [Terms](https://paidsync.ai/terms) · [SECURITY.md](SECURITY.md)

## Links and support

- Product: https://paidsync.ai
- Documentation: https://paidsync.ai/docs
- Support: support@paidsync.ai
- All platforms in one plugin: https://github.com/PaidSync/paidsync-skill

PaidSync is an independent product. It is not affiliated with, endorsed by or sponsored by Google. Google Ads is a trademark of its owner, used here only to describe compatibility.

## License

MIT. See [LICENSE](LICENSE).
