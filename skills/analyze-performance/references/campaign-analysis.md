# Campaign and budget analysis

For "which campaigns work", "where is budget wasted", "where should I move budget", "is Meta worth it".

## Approach

1. **Start per channel**, where cost per lead is reliable for every platform: `run_lead_report`, `breakdown: "channel"`, metrics `["total_leads", "qualified_leads", "cpql", "roas"]`. Use at least 30 days, preferably 90, so won leads have had time to close.
2. **Then per campaign:** `breakdown: "ad_campaign"`, metrics `["total_leads", "qualified_leads", "total_spend", "cpql"]`, `limit: 25`. Read the `notes` first. If much spend sits on campaigns without a matched lead, or rows end in "(no spend synced)", lean on the per-channel numbers for platforms other than Google Ads and say why.
3. **Add what the platform reports** when clicks or CPC explain a difference: `run_ads_report`, `breakdown: "campaign"`, metrics `["ad_spend", "ad_clicks", "ad_cpc", "ad_ctr"]`, filtered to the platform in question.
4. **Check quality with examples** when a campaign's numbers surprise: `find_leads` for the period, then pick the leads of that campaign. For Google Ads read `traffic.googleAdsCampaign` on each lead; for other platforms a condition on `utm_campaign` works.

## Judging a campaign

Judge on the outcome furthest down the funnel that has enough volume:

- Enough won leads: cost per won lead (`cpwl`) and ROAS.
- Few won but enough qualified leads: cost per qualified lead (`cpql`) and qualify rate.
- Few of either: cost per lead, and say that quality cannot be judged yet.

A campaign with a low cost per lead and a low qualify rate is usually worse than one with a higher cost per lead whose leads become customers. Say this explicitly, because the ad platform's own reporting hides it.

## Things to flag

- Spend with no qualified leads over a long enough period (Google Ads campaigns, or channels as a whole).
- Campaigns that produce many leads that end up lost; check the lost reasons with `breakdown: "lost_reason"` and a `channels` filter.
- Channels with a strong qualify rate and little spend: candidates for more budget.
- Spend on non-Google campaigns shown without leads: most often a UTM tagging problem, not a failing campaign. Recommend fixing the tagging before cutting budget.

## Recommending budget changes

- Recommend a direction and a reason ("shift budget from campaign A to B: B's cost per qualified lead is a third of A's over 90 days"), not exact amounts, unless the user asks.
- Name the uncertainty: sample size, unmatched spend, deals still open.
- You cannot change budgets or campaigns. The user does that in the ad platform.
