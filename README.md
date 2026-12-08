# Octanist plugin for Claude and ChatGPT

[Octanist](https://octanist.com) records where your leads come from, follows them to qualified and won, and sends those outcomes back to your ad platforms. This plugin connects Claude and ChatGPT to your Octanist account and teaches them how to work with it.

You need an Octanist account. Signing in uses OAuth on octanist.com; no API key is stored in this plugin.

## What you can ask

- "How did our leads and cost per lead develop over the last 30 days?"
- "Which campaigns brought the most qualified leads last quarter, and where is budget wasted?"
- "Go through this week's open leads and tell me which are worth a call."
- "Give me an overview of all my clients: who needs attention?"
- "Why are my conversions not showing up in Google Ads?"

## What is in the plugin

**Skills** (instructions only, no code runs on your machine):

| Skill | Use it for |
| --- | --- |
| `analyze-performance` | Reports and analysis: leads, value, ad spend, cost per lead, ROAS, traffic and calls |
| `review-leads` | Reviewing leads against your criteria and marking them qualified, won or lost |
| `review-client-portfolio` | An overview across all client workspaces, for agencies |
| `check-tracking-setup` | Checking and troubleshooting tracking, forms, integrations and conversions |

**A connection to the Octanist MCP server** at `https://octanist.com/api/mcp`, hosted by Octanist. Its tools:

| Tool | What it does | Changes data |
| --- | --- | --- |
| `list_organizations` | The organizations you can use | No |
| `get_report_options` | Metric meanings, channels, labels, forms and custom fields of an organization | No |
| `run_lead_report` | Leads, value, spend, cost per lead and ROAS | No |
| `run_traffic_report` | Website visits and conversion rate | No |
| `run_ads_report` | Spend, clicks and CPC as the ad platforms report them | No |
| `run_call_report` | Phone calls from call tracking | No |
| `find_leads` | Look up leads in a compact form | No |
| `list_leads`, `get_lead` | Full lead records | No |
| `get_stats`, `get_ad_spend` | Plan usage and raw ad spend | No |
| `get_workspace_setup` | What the organization has set up | No |
| `read_docs_page` | The Octanist documentation | No |
| `check_api` | Verify the connection | No |
| `create_lead` | Add a lead | Yes |
| `update_lead` | Mark a lead qualified, won or lost, set a value or add a note | Yes |

Marking a lead qualified or won sends a conversion to your connected ad platforms. The skills ask for your confirmation before changing leads.

## Access and data

- When you connect, Octanist asks what the connection may reach: one organization, or all organizations you are a member of. Agencies choose all organizations to work across client workspaces. Access to an organization ends when you leave it.
- The plugin sends nothing anywhere by itself. When you ask a question, your AI client calls the Octanist MCP server, and the answer (which can include lead names, email addresses and phone numbers) is returned to that AI client and handled under its terms.
- Nothing is sent to third parties other than Octanist and the AI client you use.
- [Privacy policy](https://octanist.com/legal/privacy-policy/) · [Terms of service](https://octanist.com/legal/terms-of-service/)

## Install

**Claude:** add Octanist from the plugin directory and sign in with your Octanist account when Claude asks for it.

**Claude Code:** add this repository as a marketplace and install the plugin, then run `/mcp`, choose Octanist and sign in:

```
/plugin marketplace add Octanist/octanist-ai-plugin
/plugin install octanist@octanist
```

**ChatGPT:** add Octanist from the plugin directory and sign in with your Octanist account.

Without the plugin you can still connect the MCP server by hand; see the [MCP documentation](https://octanist.com/docs/api-reference/mcp).

## Building the ChatGPT bundle

The ChatGPT plugin uses the root `plugin.json` and an `mcp.json` that says to sign in with OAuth. The Claude directory doesn't accept another tool's server list with OAuth settings, or images, in the repository, so both are added only when building the ZIP. This is `mcp.json`:

```json
{
  "$schema": "https://agent-plugins.org/schemas/1.0.0/mcp.schema.json",
  "mcpServers": {
    "octanist": {
      "type": "streamable-http",
      "url": "https://octanist.com/api/mcp",
      "extensions": {
        "com.openai": {
          "auth": {
            "type": "oauth",
            "client": {
              "mode": "dcr"
            }
          }
        }
      }
    }
  }
}
```

Save it as `mcp.json` next to `plugin.json`, put the Octanist logo (a 500×500 PNG) in an `assets` folder under the name `plugin.json` gives it, build the ZIP, and delete both again so they aren't committed:

```bash
zip -r octanist-openai-plugin.zip plugin.json mcp.json skills assets README.md LICENSE.md
```

## Support

[octanist.com/contact](https://octanist.com/contact/)

## License

MIT, see [LICENSE.md](LICENSE.md).
