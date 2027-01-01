# Google Ads by PaidSync.ai, for Cursor and Grok Bot

Ask about your Google Ads in plain words and get the answer from your own account. 17 skills tell the agent how to do the job well: what to read, how to judge it, and what to ask before it changes something.

The plugin connects to your account through PaidSync's hosted Google Ads server, `https://mcp.paidsync.ai/mcp/google-ads`. That server serves Google Ads tools only.

## Install

**Cursor**

1. From the store, once it lists this plugin: open **Customize**, search for **Google Ads by PaidSync.ai** and click **Install**.
2. From this repository: copy it into `~/.cursor/plugins/local/paidsync-google-ads`, then run **Developer: Reload Window**.

```bash
git clone https://github.com/PaidSync/paidsync-google-ads-cursor-plugin ~/.cursor/plugins/local/paidsync-google-ads
```

3. Sign in to PaidSync when Cursor opens the browser, then link your Google Ads on Google's own screen.

**Grok Bot**

1. Open **Connect apps** in the sidebar and search for **Google Ads by PaidSync.ai**, once the store lists it.
2. Until then, ask your Bot to connect the MCP server `https://mcp.paidsync.ai/mcp/google-ads` and sign in. That gives the tools; the skills come with the plugin.

**Only the connection, in any Cursor project:** add this to `.cursor/mcp.json`.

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

PaidSync has a free plan with 30 tasks a month and no card. More: [pricing](https://paidsync.ai/pricing).

## Try asking

```text
Audit my Google Ads account and rank the problems by money at stake.
Which searches should I block, and where?
Why is my ad not showing?
Is Performance Max finding new customers or taking my brand searches?
Build a Google Search campaign for my business.
```

## What is in it

| Part | What |
| --- | --- |
| Connection | `paidsync-google-ads`, one hosted server with Google Ads tools only (`mcp.json`) |
| Skills | 17, listed below |
| Commands | 3: `/google-ads-audit`, `/google-ads-report`, `/google-ads-connect` |
| Agent | 1: `paidsync-google-ads-specialist` |
| Rule | 1: `use-paidsync-google-ads` |
| Hooks, scripts, binaries | None |

Commands, the agent and the rule are parts for Cursor. The connection and the skills are for both.

| Skill | For |
| --- | --- |
| `google-ads` | The place to start: one question, a first look, the one thing to do first |
| `google-ads-account-audit` | Whole account check |
| `google-ads-wasted-spend` | Money without a result |
| `google-ads-search-terms` | Searches to block |
| `google-ads-keyword-research` | Keywords to add |
| `google-ads-launch-campaign` | New Search campaign |
| `google-ads-ad-copy` | New ad text |
| `google-ads-bid-targets` | Target CPA or target ROAS |
| `google-ads-quality-score` | Clicks too dear, ads too low on the page |
| `google-ads-performance-max` | Performance Max, own name or new buyers |
| `google-ads-shopping` | Products in Shopping that lose money |
| `google-ads-not-showing` | Ads do not show |
| `google-ads-disapproved-ads` | Ads were refused |
| `google-ads-recommendations` | Google's recommendations |
| `google-ads-conversion-tracking` | Results counted right |
| `google-ads-reporting` | Weekly or monthly report |
| `google-ads-setup` | Sign in, link the account, help |

## What can change your account

- **Reading comes first.** The skills read, show the numbers and say what they would change.
- **The agent is told to change something only when you ask, to show the old and the new value, and to wait for your yes.** That is an instruction to the agent, not a lock. The lock is your app's own approval step: Cursor asks before it runs a tool unless you let it run tools by itself, and Grok Bot shows an approval card when an action needs your OK. Keep that on for PaidSync.
- **Previews.** Most change tools on this server can run first as a preview that changes nothing. Where one has none, the agent is told to say exactly what will change before it calls it.
- **Pausing, removing and disabling** are refused by PaidSync unless the call carries an extra confirmation, which the agent is told to add only after your yes.
- **New campaigns are created paused unless you ask for them live.**
- **No payments.** PaidSync changes campaign settings, and budgets and bids change what you spend. It never charges a card or pays anyone. Billing stays between you and Google.

## Access and data

- One address: `https://mcp.paidsync.ai/mcp/google-ads`. No local server and no other host.
- You sign in in the browser. Google Ads is linked on Google's own screen. No key, token or password goes into the plugin, your settings or the chat.
- Nothing runs on your machine: skills, commands, the rule and the agent are plain text.
- Disconnect Google Ads in the PaidSync dashboard at any time.

[Security](https://paidsync.ai/security) · [Privacy](https://paidsync.ai/privacy) · [Terms](https://paidsync.ai/terms) · [SECURITY.md](SECURITY.md) · [Test path for reviewers](REVIEW.md)

## Help

- Guides: https://paidsync.ai/docs
- Support: support@paidsync.ai
- All platforms in one plugin: https://github.com/PaidSync/paidsync-skill

PaidSync is an independent product, not made, sponsored or endorsed by Google. Google Ads, Performance Max and Keyword Planner are trademarks of Google LLC. The names are used here only to say what the plugin works with.

## License

MIT. See [LICENSE](LICENSE).
