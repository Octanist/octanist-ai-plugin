---
name: check-tracking-setup
description: Check and troubleshoot an Octanist setup - whether the tracking script receives page views, forms are mapped, ad platforms and CRMs are connected and healthy, conversions are being sent, and what is still missing. Use this whenever the user asks why they see no leads, why conversions are missing in Google Ads or Meta, why sources or campaigns look wrong or unmatched, whether everything is set up correctly, wants an onboarding or health check of a workspace, or asks how to set something up or how a feature works in Octanist.
---

# Check and troubleshoot an Octanist setup

Octanist only works when a chain holds: the tracking script records visits, forms and calls become leads, leads keep their source, statuses get updated, and conversions flow back to the ad platforms. When numbers look wrong, one link in that chain is usually broken. This skill finds which one, and tells the user exactly where to fix it.

Answer from what the workspace actually has and from the documentation, never from memory. Octanist changes often, and a confident wrong setup instruction costs the user more time than "I am not sure".

## Workflow

1. **Organization.** With several organizations, find the right one with `list_organizations` and pass its id as `organization`.
2. **Read the setup:** `get_workspace_setup`. It returns the plan, tracking script status, tracking domains, form counts, integrations with their status and problem, conversion and attribution settings, lead settings, call tracking and account health. How to read each part is in [references/setup-fields.md](references/setup-fields.md).
3. **Confirm with data** when the question is about missing numbers: a `run_traffic_report` for `sessions` and a `run_lead_report` for `total_leads`, both with `breakdown: "date"` over the last 14 or 30 days, show whether and when the flow stopped.
4. **Read the documentation** for the exact steps: call `read_docs_page` without a path for the list of pages, then with the path of the page that fits. Read at most three pages per question.
5. **Answer for this workspace:** what is working, what is broken or missing, and the next step with where to do it.

For a general "is everything set up correctly" check, walk the chain below from top to bottom and report each link as fine, needs attention or not set up.

## The chain, and what breaks it

| Link | Check in `get_workspace_setup` | When it is broken |
| --- | --- | --- |
| Visits are recorded | `trackingScript.receivingPageViews`, `lastPageView` | `receivingPageViews` false means no page view was ever recorded: the script is not installed. It stays true once tracking has worked, so for "did it stop" compare `lastPageView` with today: a date days in the past on a live site means the script was removed or is blocked. Nothing downstream can work without it. |
| First-party tracking | `trackingScript.trackingDomains` and their status | A domain whose status is not active is not finished: the DNS records still need to be set or verified under Settings → DNS Setup. |
| The right sites count | `allowedWebsites`, `blockedWebsites` | Leads from a site that is not allowed, or that is blocked, are dropped. |
| Forms become leads | `forms.waitingForMapping`, `withNewFieldsToReview`, `ignored` | Forms waiting for mapping or review need a look under Settings → Forms. An ignored form produces no leads by design. |
| Leads keep their source | Traffic and lead reports by `channel` | Everything "Organic / Direct" usually means missing UTM tags or click ids on the ad links. |
| Ad platforms are connected | `integrations[].status` and `problem` | An integration that is not active is not doing its work. When it needs a new sign-in or has an error, `problem` says why. A status of pending or authenticated without a problem means the connection was started but its setup was never finished. |
| Conversions go back | `conversions.*` and lead statuses | No conversions in the ad platform when no leads are being qualified or won (and no new-lead conversion setting is on), or when the integration is not active. |
| Calls | `callTracking.enabled`, `activeNumbers` | No active numbers means no call leads. |

## Symptom guide

**"I see no leads."** Check the date of the last page view first, then allowed and blocked websites, then forms. Confirm with the two date reports from step 3: sessions without leads points at forms or filtering; no sessions points at the script.

**"Conversions are missing in Google Ads / Meta."** Check that the integration is active and has no problem, then whether leads are being qualified or won at all (`run_lead_report` with `qualified_leads` and `won_leads`). Use a long range such as `last90days`: reports count leads by the day they came in, so a lead qualified last week but created two months ago does not show in a short range. Conversions are sent when a lead is qualified or won, so leads that stay open send nothing unless a new-lead conversion setting is on. Read the conversion settings and the documentation page for that platform for which events are sent.

**"Spend shows but the campaigns have no leads."** For Google Ads the link is by ad click and is reliable. For other platforms a lead is linked to a campaign only when the visit's `utm_campaign` is the campaign's id or its name. Hand-written UTM names break the link, and show in a campaign report as rows ending in "(no spend synced)"; the fix is the platform's URL parameters for campaign name or id in the ad links. Per channel the numbers are still right.

**"Octanist shows different numbers than the ad platform."** Usually expected: the platform counts its own attributed conversions, Octanist counts recorded leads with the workspace's attribution model. Check `conversions.attributionModel` and explain the difference rather than calling either wrong.

**"How do I set up X?" / "Can Octanist do Y?"** Read the setup to see what is already there, read the matching documentation page, and answer with the steps for this workspace. When there are several ways to reach the goal (pixel, Google Tag Manager, WordPress plugin or API for capturing leads; a CRM integration, Zapier, a file or the API for updating statuses), name them briefly and recommend one.

## Writing the answer

- Start with the verdict: what is the most likely cause, or "the setup looks complete".
- Then a short checklist of the links, each marked fine, needs attention or not set up, with the evidence (a date, a count, a status).
- Give each fix as a concrete step with its place in the app, using the names from [references/setup-fields.md](references/setup-fields.md) ("Settings → Forms"), and link the documentation page as https://octanist.com/docs/ followed by its path.
- `get_workspace_setup` returns internal field names. Never show them to the user; use the names the app uses.
- You cannot change settings or connect integrations. Say where the user does it.
- If neither the setup nor the documentation covers the question, say you are not sure and point to Octanist support at https://octanist.com/contact/.
