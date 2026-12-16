---
title: "Health Page"
weight: 25
icon: "activity"
---

<!-- # Health Page -->
<img src="/splunk-show-docs/images/health_tab.png" alt="Health tab in the Splunk Show menu bar" style="width: 45%; height: auto; display: block; margin: 0;">

The Health page shows a summary of the current and historical health of the Splunk Show platform. Open it from the **Health** tab in the top menu bar, or go straight to [show.splunk.com/health](https://show.splunk.com/health/).

<figure style="max-width: 100%; margin: 0 0 1rem 0;">
  <img src="/splunk-show-docs/images/health_page.png" alt="The Splunk Show Health page" style="width: 100%; height: auto; display: block; margin: 0;">
  <figcaption style="text-align: center; font-size: 0.9em; color: var(--MENU-SECTIONS-LINK-color); margin-top: 0.5rem; font-style: italic;">
    The Health page shows provisioning stats for the last hour and the last 30 days
  </figcaption>
</figure>

{{% notice style="info" title="Who can see the Health page?" %}}
The Health page is available to logged in Splunker and Partner users. Public users (for example, workshop attendees) don't see the **Health** tab.
{{% /notice %}}

## Why use the Health page?

Show users oftem hear about failures, but you rarely see how many stack requests went through successfully — which is the vast majority.

The Health page shows recent provisioning stats across the platform, so you can understand overall Splunk Show health at a glance and put a reported issue in context.

## What the Health page shows

| Panel | What it tells you |
|---|---|
| **Current provisioning success rate** (last hour), split by Cloud and On-prem | How healthy Splunk Show is right now in terms of stack provisioning |
| **Total stacks** (last 30 days), split by Successful and Errored | How healthy Splunk Show has been over the last 30 days |
| **Stacks distribution** (last 30 days) | How the last 30 days of requests split across demos, workshops, and POV requests |
| **Provisioning success trend** (last 30 days), with a tab for each infrastructure type | Daily results, so you can spot any days where we had issues (and the days when we didn't!) |
| **Most popular templates** (last 30 days), with a tab for demos, workshops, and click-throughs | Which templates are the most popular and how healthy they were, by provisioning success rate |

The date and time at the top right of the page show when the 30-day stats were last updated.

{{% notice style="tip" title="Hover for definitions" %}}
Hover over the **ⓘ** icon next to any panel title to see exactly what that panel counts.

<img src="/splunk-show-docs/images/health_tooltip.png" alt="Tooltip on the Total stacks panel" style="max-width: 40%; height: auto; display: block; margin: 0.5rem 0 0 0;">
{{% /notice %}}

### Current provisioning success rate

<img src="/splunk-show-docs/images/health_current_rate.png" alt="Current provisioning success rate panel" style="max-width: 40%; height: auto; display: block; margin: 0 0 1rem 0;">

* **Success rate** - the share of stacks that finished starting in the last hour (whether they ended up running or failed), whenever they were requested
* **Cloud** and **On-prem** - the same success rate, split by infrastructure type
* **Updated** - how long ago the panel was last refreshed

{{% notice style="info" title="Why aren't my new stacks counted?" %}}
Most failures are reported hours after the request, so this panel doesn't count stacks requested in the last hour that are still starting.
{{% /notice %}}

### Total stacks

<img src="/splunk-show-docs/images/health_total_stacks.png" alt="Total stacks panel" style="max-width: 40%; height: auto; display: block; margin: 0 0 1rem 0;">

The total number of demo, workshop, and event stacks requested in the last 30 days, split by:

* **Successful** - the stack reached the **RUNNING** state in Splunk Show
* **Errored** - the stack failed to start at least once (almost always when it was first spun up), even if a restart fixed it later

POV requests and click-throughs aren't stacks, so they aren't included.

### Stacks distribution

<img src="/splunk-show-docs/images/health_stacks_distribution.png" alt="Stacks distribution panel" style="max-width: 40%; height: auto; display: block; margin: 0 0 1rem 0;">

The number of requests in the last 30 days for each content type:

* **Demos**
* **Workshops** - includes events
* **POV Requests** - these aren't stacks, so they aren't included in **Total stacks**

### Provisioning success trend

<img src="/splunk-show-docs/images/health_trend.png" alt="Provisioning success trend panel" style="max-width: 100%; height: auto; display: block; margin: 0 0 1rem 0;">

Daily provisioning results for the last 30 days. Use the **All**, **Cloud**, **On-prem**, and **Hybrid** tabs to filter by infrastructure type.

* **Summary** - the overall success rate and the number of errored stacks for the selected tab
* **Bars** - the stacks requested each day, split by Successful and Errored
* **Line** - the share of each day's stacks that didn't error

{{% notice style="tip" title="Check the bars before the line" %}}
A day with only a few stacks can make the success rate line jump. Check that day's bars to see how many stacks it covers.
{{% /notice %}}

### Most popular templates

<img src="/splunk-show-docs/images/health_popular_templates.png" alt="Most popular templates panel" style="max-width: 100%; height: auto; display: block; margin: 0 0 1rem 0;">

The most requested templates in the last 30 days. Use the **Demos**, **Workshops**, and **Click-through** tabs to switch between content types.

* **Template Name** - the demo, workshop, or click-through template
* **Requests** - how many times the template was requested
* **Health %** - the share of the template's stacks that didn't error. Click-throughs aren't stacks, so they have no Health %.