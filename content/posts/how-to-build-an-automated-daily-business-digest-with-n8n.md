---
title: "How to Build an Automated Daily Business Digest with n8n"
description: "Learn how to pull sales, pipeline metrics, and support tickets into a single daily email digest every morning using n8n and simple webhooks."
date: 2026-12-09
category: "Business Operations"
tags: ["n8n", "automation", "email reporting", "business operations", "dashboards"]
---

Most founders and managers start their day by opening four browser tabs: Stripe to check yesterday's revenue, your CRM to see what deals progressed, Zendesk or your support inbox to check unread tickets, and your bank or operational tool to see cash out.

You spend twenty minutes hunting for numbers across four different dashboards before you answer your first message. Half the time, the dashboards do not match because one reports in UTC and another in your local timezone. 

A daily digest solves this properly. At 07:30 every morning, an automation can query your tools, aggregate yesterday's key figures into five clean bullet points, format an email, and drop it into your inbox before you make coffee. You read it in sixty seconds on your phone.

Here is how to build that system using a single n8n workflow.

## The basic architecture

We will build an n8n workflow triggered on a schedule that queries three primary sources:
1. **Stripe** (or your payment gateway) for gross revenue, net revenue, and refunded amounts from yesterday.
2. **HubSpot** (or your CRM) for new leads added and deals won yesterday.
3. **Your helpdesk or email inbox** (Zendesk, Help Scout, or Gmail) for open, unresolved tickets.

The workflow takes those three outputs, normalises the dates, combines the data in an HTML template, and sends an email via your provider (Gmail, Outlook, or Amazon SES).

```
[Schedule Trigger (07:30 Daily)]
         │
         ├──> [Stripe: Get Charges Yesterday]
         │
         ├──> [HubSpot: Get Leads & Deals Won]
         │
         └──> [Helpdesk: Get Open Ticket Count]
         │
         ▼
     [Merge Node (Wait for All)]
         │
         ▼
     [Code Node: Format & Aggregate]
         │
         ▼
     [Send Email Node (HTML)]
```

## Step 1: Set up the Schedule Trigger and calculate dates

Add a **Schedule Trigger** node set to run daily at 07:30. 

The most common trap in daily digests is querying the wrong 24-hour block. If your workflow runs on Tuesday morning, you do not want data from "the last 24 hours" (which would be Monday 07:30 to Tuesday 07:30). You want Monday 00:00:00 to Monday 23:59:59 in your local timezone.

Place an **Edit Fields (Set)** node right after the trigger to calculate these boundaries using Luxon, which is built into n8n:

```javascript
// Start of yesterday (local time)
{{ $now.setZone('Europe/London').minus({ days: 1 }).startOf('day').toUnixInteger() }}

// End of yesterday (local time)
{{ $now.setZone('Europe/London').minus({ days: 1 }).endOf('day').toUnixInteger() }}
```

Stripe expects Unix timestamps in seconds. Most CRMs (like HubSpot) expect ISO-8601 strings or Unix milliseconds. Having these two boundary variables clearly defined makes every API query reliable.

## Step 2: Fetch yesterday's sales data

Add a **Stripe** node (or an **HTTP Request** node if you use a payment gateway without a native n8n node).

- **Resource**: Charge
- **Operation**: Get Many
- **Return All**: true
- **Filters**: 
  - `Created`: Greater than or equal to `{{ $('Set Dates').item.json.yesterdayStartUnix }}`
  - `Created`: Less than or equal to `{{ $('Set Dates').item.json.yesterdayEndUnix }}`

If you have a high transaction volume, pass these charges into a **Code** node to compute:
- Total revenue
- Number of successful charges
- Refunded count and total refunded value

Keep the logic minimal:

```javascript
const charges = $input.all();
let totalGross = 0;
let refunded = 0;
let successCount = 0;

for (const item of charges) {
  const charge = item.json;
  if (charge.paid && !charge.refunded) {
    totalGross += charge.amount / 100;
    successCount++;
  } else if (charge.refunded) {
    refunded += charge.amount_refunded / 100;
  }
}

return {
  totalGross: totalGross.toFixed(2),
  successCount,
  refunded: refunded.toFixed(2),
  currency: charges[0]?.json.currency?.toUpperCase() || 'GBP'
};
```

## Step 3: Fetch CRM and pipeline movement

Next, add your CRM node. For **HubSpot**:
1. Query deals moved to `Closed Won` with a close date matching yesterday.
2. Query new contacts created yesterday.

If you use a lightweight system like Google Sheets or Airtable for leads, query rows filtered by `Created Date = Yesterday`. When I built StayEase—a hotel guest-request system using six n8n workflows and a single Google Sheet—we pulled pending maintenance logs into a similar daily rundown for the head of housekeeping using straightforward sheet filters.

Return an object containing:
- `newLeads`: count
- `dealsWon`: count
- `dealValue`: total sum of deals closed

## Step 4: Fetch your unresolved support queue

For operational health, you do not just want historical stats from yesterday; you want to know what fires you are walking into this morning.

Query your ticketing tool (or use the **Gmail** / **IMAP** node) to count tickets that have:
- Status = `Open` or `Pending`
- Created date older than 24 hours (your backlog)

This prevents surprises. You see revenue first, but you also see if your team is carrying twelve unresolved complaints into the morning standup.

## Step 5: Merge and format the email

Use a **Merge** node set to "Combine" to wait until Stripe, HubSpot, and your support queue have all finished executing.

Pass that merged data into a final **Send Email** node. Avoid building dense, over-styled HTML templates. Plain HTML with simple inline CSS renders reliably on mobile devices and loads instantly.

Use a structured format:

```html
<h3>Daily Business Digest: {{ $now.setZone('Europe/London').minus({ days: 1 }).toFormat('dd LLL yyyy') }}</h3>

<p><strong>Revenue & Sales</strong></p>
<ul>
  <li>Gross Revenue: £{{ $json.totalGross }} ({{ $json.successCount }} transactions)</li>
  <li>Refunds: £{{ $json.refunded }}</li>
  <li>New Deals Won: {{ $json.dealsWon }} (£{{ $json.dealValue }})</li>
</ul>

<p><strong>Pipeline & Leads</strong></p>
<ul>
  <li>New Inbound Leads: {{ $json.newLeads }}</li>
</ul>

<p><strong>Operations & Support</strong></p>
<ul>
  <li>Open Support Tickets: {{ $json.openTickets }}</li>
  <li>Tickets > 24h Old: {{ $json.staleTickets }}</li>
</ul>
```

Set the recipient to your personal address, or your leadership team's internal Slack or Google Group.

## What usually goes wrong

### 1. Timezone mismatches between APIs
This is the single most common failure mode. n8n runs on the timezone of the server hosting it (often UTC by default in Docker containers). If your server is on UTC, your business operates in London (GMT/BST), and Stripe filters on raw UTC timestamps, your numbers will drift by an hour during daylight savings. Always set the explicit timezone directly inside the Luxon expressions (`.setZone('Europe/London')`) instead of relying on `$now` defaults.

### 2. The workflow fails when there are zero sales
If you have a quiet day (or a Sunday) where Stripe returns zero charges, the Stripe node does not output an error; it outputs an empty list (`[]`). A downstream Code node that assumes `charges[0].json.amount` exists will throw a `TypeError: Cannot read property of undefined` and crash the execution. Your morning email will not arrive. Always use defensive checks (such as optional chaining `?.` and fallback values) in your code nodes so empty days still produce a clean "Gross Revenue: £0.00" email.

### 3. Rate limiting on bulk queries
If you pull raw lists of contacts, orders, and tickets every morning, you can hit API rate limits if your database has tens of thousands of records. Never fetch all historical records and filter them in n8n. Use the source API's native query parameters (such as `created_at_min` and `created_at_max`) to ensure you only ever retrieve the records generated within that 24-hour window.

## Where to take it next

Once this runs cleanly, avoid the urge to add thirty metrics. A daily digest works because it is short enough to digest before you sit at your desk.

If you want to expand it, add a conditional alert rule: if open tickets exceed ten, or if yesterday's revenue is 50% below your 7-day average, turn that bullet point red or post a notification to a priority Slack channel. Keep the core email simple, predictable, and quiet.
