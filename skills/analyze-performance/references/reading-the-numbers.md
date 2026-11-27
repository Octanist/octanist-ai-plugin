# Reading Octanist numbers

Background for explaining a result, or for when the user asks why Octanist shows something different from an ad platform.

## How a lead gets its channel

- The Octanist pixel records each visit with its UTM tags, referrer and ad click ids. The visits of one visitor form the lead's journey.
- An ad click id or the UTM tags of an ad give the ad platform as the channel. Other paid traffic is "Other paid traffic". Everything else is "Organic / Direct". Leads added by hand show as "Manual". Phone calls are not a channel of their own: a call from a visitor counts for the channel of that visit, and a call to a fixed tracking number counts for the source that number is set up for. To see call leads as a group, use the `created_via` breakdown or condition.
- Which visits get the credit depends on the organization's attribution model, shown by `get_report_options`:

| Model | Who gets the lead |
| --- | --- |
| `all` | Every channel in the journey gets the whole lead, so channel rows can add up to more than the total |
| `last_click` | The last visit before converting |
| `first_click` | The first visit in the journey |
| `linear` | Split equally over the visits |
| `position_based` | Mostly the first and the last visit, the rest to the visits in between |
| `time_decay` | Visits closer to the conversion get more |

With a model that splits leads, a channel can show a fractional number of leads. That is correct, not a rounding problem.

## Lead statuses

- A lead is open, won or lost. Lost leads have a lost reason.
- Qualified is a milestone on an open lead. A qualified lead still counts as open until it is won or lost.
- Open leads, qualified or not, expire 90 days after they came in unless they are won or lost. They keep the status open in `find_leads` and in the `status` breakdown, but the `open_leads` metric leaves them out, so total leads can be more than open plus won plus lost.
- Reports count leads by the day they came in. Qualified and won numbers are the leads created in the period that have reached that stage since, whenever that happened.
- Qualifying or winning a lead sends a conversion to the connected ad platforms so they can optimize for real customers. That is why keeping statuses up to date matters for campaign performance, not only for reporting.

## Spend and cost metrics

- Ad spend arrives per day and per campaign from the connected ad platforms.
- Extra costs (agency fees, other paid traffic) are entered by hand in Octanist. When present, `total_cost` is ad spend plus extra costs, and the result has `hasExtraCosts: true`.
- Cost per lead (`cpl`), per qualified lead (`cpql`) and per won lead (`cpwl`) divide cost by leads; ROAS is won value divided by cost. Cost is ad spend, or ad spend plus extra costs when the organization has extra costs. So ask for `cpl` instead of dividing `total_spend` by leads yourself.
- Spend can be split by date, channel and ad campaign only. Any other breakdown shows leads without cost.

## Linking leads to ad campaigns

- **Google Ads:** every ad click is looked up and its campaign is stored on the visit. Cost per lead per Google Ads campaign is reliable.
- **Meta, Microsoft, LinkedIn, TikTok and the others:** a lead is linked to a campaign only when the visit's `utm_campaign` is the campaign's id, or its name (ignoring case, spaces and punctuation). Hand-written UTM names or a missing `utm_campaign` leave the lead unlinked, and the campaign's spend then shows without leads.
- So per channel (Meta Ads as a whole) cost per lead is reliable for every platform. Per campaign it is only as good as the UTM tagging outside Google Ads.
- When an `ad_campaign` report shows much spend on campaigns without leads, or rows ending in "(no spend synced)": say so plainly, give the per-channel numbers as the answer, and suggest using the platform's URL parameters for campaign name or id in the ad links.

## Why Octanist differs from the ad platform

Common, legitimate reasons, worth naming instead of treating either number as wrong:

- The platform counts conversions it attributes to itself (including view-through and cross-device); Octanist counts leads it recorded and credits them with the organization's attribution model.
- Ad platforms usually date a conversion to the click or impression; Octanist reports a lead on the day it came in.
- Octanist can filter spam and bot leads and merges repeat submissions from the same person, so it may count fewer leads than the platform counts conversions.
- A lead can be credited to several channels under the `all` model, so platform totals and Octanist channel rows are not comparable one to one.

Use `run_ads_report` for what the platform says and `run_lead_report` for what Octanist recorded, and present them side by side when the user asks about the gap.
