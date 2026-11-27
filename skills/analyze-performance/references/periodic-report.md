# Weekly or monthly report

For "give me the weekly report", "monthly update for the client", "how was November".

## Reports to run

Use the period the user names. Without one, use `lastWeek` for a weekly and `lastMonth` for a monthly report, each compared with the period before. Label the comparison with the `previous.startDate` and `previous.endDate` of the result. `previous_period` is the same number of days directly before, which for a calendar month is not exactly the month before; when the user wants full calendar months side by side, run the earlier month as a second report with explicit dates.

1. Headline results: `run_lead_report` with `["total_leads", "qualified_leads", "won_leads", "value_won"]`, `breakdown: "none"`, `compareTo: "previous_period"`.
2. Headline cost: the same with `["total_spend", "cpl", "cpql", "roas"]`.
3. By channel: `["total_leads", "qualified_leads", "cpl", "roas"]`, `breakdown: "channel"`, same comparison.
4. Only when something moved by more than roughly a fifth, or the user asks: one deeper report on what moved (`ad_campaign` for a paid channel, `landing_path` or `form` for a drop in leads).

Skip cost reports when `get_report_options` shows no ad platforms with spend.

## Structure

Keep it to one screen. Use this shape:

```
# [Organization] – [period, with dates]

**In short:** one or two sentences with the main result and the main change.

## Results
| | This period | Previous | Change |
| Leads | | | |
| Qualified | | | |
| Won | | | |
| Won value | | | |
| Ad spend | | | |
| Cost per lead | | | |

## By channel
The three to five channels that matter, with leads, qualified leads and cost per lead, and what changed.

## What stood out
Two or three findings, each with its number and the likely reason.

## Next step
One recommendation the numbers support.
```

## Getting it right

- Give changes as both absolute and percent when the base is small ("3 to 6 leads" reads very differently from "+100%").
- Do not call a change a trend on small numbers. Under about ten leads per period, describe it as a small sample.
- Qualified, won and won value count the leads that came in during the period. A recent period looks weaker on these than an older one because its leads had less time to close; say so instead of reporting a drop in sales.
- When the report is for a client, write it so it can be forwarded as is: no tool names, no metric ids, no internal jargon.
