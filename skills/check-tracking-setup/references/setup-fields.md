# Reading `get_workspace_setup`

What each part of the result means, the name the app uses for it, and where the user changes it. Field names are for you; use the app's names in the answer.

## Contents

- [Plan and team](#plan-and-team)
- [Tracking script](#tracking-script)
- [Forms](#forms)
- [Integrations](#integrations)
- [Conversions and attribution](#conversions-and-attribution)
- [Lead updates and lead settings](#lead-updates-and-lead-settings)
- [Call tracking](#call-tracking)
- [Workspace structure and health](#workspace-structure-and-health)
- [Where things are in the app](#where-things-are-in-the-app)

## Plan and team

- `plan`: `starter`, `professional`, `advanced`, a custom plan, or `none` when there is no subscription. Some integrations and features need a higher plan; the documentation says which.
- `onboardingCompleted`: false means the workspace is still in the setup wizard.
- `team`: number of members per role.

## Tracking script

- `receivingPageViews`: whether the Octanist pixel has ever sent a page view. False means the script was never installed or never fired. It does not turn false again when tracking stops. App: Settings → Pixel Setup.
- `lastPageView`: date of the most recent page view. A date days in the past on a live website means tracking stopped then.
- `trackingDomains`: first-party tracking domains with their `status`. App: Settings → DNS Setup.
- `allowedWebsites` / `blockedWebsites`: sites whose leads are accepted or refused. Empty lists mean no restriction. App: Settings → Lead Filtering.

## Forms

- `mapped`: forms whose fields are mapped to lead fields.
- `waitingForMapping`: forms Octanist has seen but that are not mapped yet.
- `withNewFieldsToReview`: mapped forms that gained fields.
- `ignored`: forms set to be ignored; they create no leads.
- `ignoreShopCheckoutForms`: checkout forms of web shops are ignored automatically.

App: Settings → Forms.

## Integrations

Each entry has `platform`, `name`, `status`, `problem` (null when active) and `connectedOn`. `fromParentWorkspace: true` means a client workspace uses its parent workspace's integration.

- Ad platforms (Google Ads, Meta, Microsoft Ads, LinkedIn, TikTok, Snapchat and others) receive conversions and send ad spend.
- Google Analytics 4, BigQuery and server-side Google Tag Manager receive lead data.
- CRMs and Zapier update lead statuses from the CRM.

An integration that is not active is not doing its work. `problem` is filled when the integration needs a new sign-in or has an error, and says what is wrong. A status of pending or authenticated without a problem means the connection was started but its setup was not finished. Reconnecting and finishing setup are done on the Integrations page.

## Conversions and attribution

- `attributionModel`: how leads are credited to channels (Settings → Attribution).
- `conversionUploadMode`: how conversions are uploaded to the ad platforms.
- `sendExternalAttributionCreditToGoogleAds`: whether Google Ads receives credit information for journeys that include other channels.
- `conversionForEveryNewFormLead` / `conversionForEveryNewCallLead`: whether a conversion is sent as soon as a form or call lead comes in, in addition to qualified and won.
- `wonLeadsAreQualifiedToo`: a won lead also counts and is sent as qualified.
- `allowUpdatingWonValue`: whether the value of a won lead may be changed afterwards.

App: Settings → Conversions. Read the documentation before explaining a mode in detail.

## Lead updates and lead settings

- `leadUpdates.whenSeveralLeadsMatch`: what happens when an update from a CRM, a file or the API matches more than one lead.
- `leadUpdates.matchByEmailDomain`: updates may match leads on the email domain.
- `leads.leadFilteringEnabled`: spam and bot filtering.
- `leads.labelsEnabled`, `leads.lostReasonsEnabled`: whether labels and lost reasons are in use.
- `leads.defaultPhoneCountry`, `leads.detectPhoneCountryFromVisitorIp`: how phone numbers without a country code are read.

App: Settings → Lead Updates, Lead Filtering, Labels, Lost Reasons.

## Call tracking

- `enabled`: whether call tracking is on.
- `activeNumbers`: active tracking numbers per kind (static numbers per source, dynamic numbers per visitor).

App: Call Tracking.

## Workspace structure and health

- `isClientOfParentWorkspace`, `usesParentIntegrations`: the workspace belongs to a parent workspace and may use its integrations and forms.
- `managedByAgencyPartner`: an agency partner manages this workspace.
- `health`: account health as shown to the managing agency, with a status and a reason, or null.

## Where things are in the app

- Dashboard: Performance, Acquisition and Journeys tabs; Google Ads dashboard.
- Leads: every lead with status, source and journey.
- Call Tracking: tracking numbers and calls.
- Integrations: connect and reconnect ad platforms, analytics, CRMs and Zapier.
- Settings tabs: Organization, Team, Billing, Notifications, Labels, Conversions, Lost Reasons, Lead Filtering, Pixel Setup, DNS Setup, Forms, Health, Attribution, Lead Updates, Ad Spend Exclusions, Extra costs, Import Leads, Update Leads, Export Leads, API / MCP.
