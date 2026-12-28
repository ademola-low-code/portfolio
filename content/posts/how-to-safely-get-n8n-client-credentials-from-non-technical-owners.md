---
title: "How to Safely Get n8n Client Credentials from Non-Technical Owners"
description: "Learn how to collect API keys, OAuth tokens, and passwords from non-technical clients for n8n workflows without breaking security or losing access."
date: 2026-12-28
category: "n8n & Integrations"
tags: ["n8n", "security", "onboarding", "credentials", "client management"]
---

Building an n8n workflow for a client usually takes a few hours. Getting their login details and API keys often takes three days, five emails, and a plain-text password sent over WhatsApp.

Non-technical business owners do not know what a Bearer token is. They do not know where to find their Stripe secret key, and if you ask them to set up a Google Cloud Console project to get an OAuth Client ID, they will simply stop replying.

If you handle this badly, you end up with two problems. Either you hold all their secret keys on your own accounts—which makes you a liability—or you spend hours on Zoom walking them through setting screens. 

Here is the exact framework I use to collect, store, and manage client credentials when building production automations in n8n.

## Rule 1: Never accept credentials in plain text

Before looking at how to get credentials, set a strict rule on how *not* to get them. 

Do not let clients email you passwords. Do not accept API keys over Slack, WhatsApp, or Upwork messages. Plain-text channels get indexed, backed up to personal devices, and exposed in data breaches. 

When a client sends a key over chat, immediately delete the message, explain why, and send them a secure link. 

Use a zero-knowledge password tool like Bitwarden Send or Password Pusher. You send the client a link where they paste the secret key. The link expires after one view or 24 hours. The secret never sits in your email inbox or chat logs.

## The Three Access Modes

Every app your client uses will fall into one of three access tiers. You should always try to use Tier 1 first.

```
+-------------------------------------------------------------------+
| ACCESS TIER  | METHOD                 | BEST FOR                  |
+--------------+------------------------+---------------------------+
| Tier 1       | Native Team Invite     | Stripe, Shopify, Airtable |
| Tier 2       | Restricted API Keys    | SendGrid, OpenAI, Twilio  |
| Tier 3       | OAuth / Webhooks Only  | Google Workspace, Meta    |
+-------------------------------------------------------------------+
```

### Tier 1: Native Team Invites (The Gold Standard)
The safest way to build an n8n workflow for a client is to never handle their main password or API key at all. 

Apps like Stripe, Airtable, Shopify, and Make allow account owners to invite team members with specific roles. 

1. Have the client invite your business email as a Developer or Manager.
2. Log into the platform with your own account.
3. Generate the API key or connect the n8n OAuth app directly under your profile.

If the client offboards you later, they simply revoke your email access. They do not need to rotate all their API keys or change their account passwords.

### Tier 2: Restricted API Keys
When team invites are not available, ask for a restricted API key. 

Never ask for a global account API key if the app supports granular permissions. For example, when I built a Twilio MMS-to-email pipeline for an Australian marketing agency, we did not use full account credentials where a key could delete phone numbers. We generated a restricted key scoped strictly to message reading and media fetching.

Provide the client with a 3-step screenshot guide showing:
1. The exact URL to their API settings page.
2. Which button to click ("Create Secret Key").
3. Which exact checkboxes to tick (e.g., `Read: Invoices`, `Write: Customers`).

### Tier 3: OAuth App Sharing
Google Workspace and Meta (WhatsApp Business API) are the hardest platforms for non-technical clients. 

To connect n8n to Google Sheets or Gmail via OAuth, n8n needs a `Client ID` and `Client Secret` from Google Cloud Console. Expecting a business owner to set up a Google Cloud project, configure an OAuth consent screen, and publish an app is unrealistic.

For these services, you have two options:
* **Option A:** Schedule a 15-minute screen-share call. You point, they click. You set up the OAuth project inside their account while they watch.
* **Option B:** Use a centralized n8n OAuth app hosted on your instance, and send them an authorization link. 

For standard apps, Option A is almost always faster than trying to debug why their custom OAuth app is throwing a `redirect_uri_mismatch` error.

## Storing Credentials Safely in n8n

Once you have the credentials, where do they live? It depends on who owns the n8n instance.

### Case A: Client-Hosted n8n Instance
If the client owns the n8n instance (on n8n Cloud or their own server):
1. Log into their instance using a dedicated Developer account they created for you.
2. Enter the keys directly into n8n’s native **Credentials** manager.
3. Never write credentials inside code nodes, HTTP Header parameters, or workflow variables.

n8n encrypts all stored credentials in its database using an encryption key (`N8N_ENCRYPTION_KEY`) set in the environment variables.

### Case B: Agency-Hosted n8n Instance
If you host the n8n instance and run automations for multiple clients on one server:
* Use **Environments/Variables** or **n8n Environments** (on Enterprise) to separate keys.
* Prefix every credential clearly: `CLIENT_NAME_STRIPE_API`, `CLIENT_NAME_TWILIO_SID`.
* Store shared secrets in an external secrets manager like Infisical or AWS Secrets Manager if you manage high-compliance data.

When building ELARA—a WhatsApp spa concierge with live capacity control—and PE-RAS—a clinic system handling patient reminders—keeping credentials strictly separated was vital. Clinic patient data and spa inventory need completely segregated API scopes.

```
# BAD PRACTICE (Inside an n8n Function or HTTP Node)
headers: {
  "Authorization": "Bearer sk_live_998877665544332211" 
}

# GOOD PRACTICE (Using n8n Credential Object)
n8n Credential Name: Stripe Production Account
Auth Type: Header Auth / Bearer Token
Environment Variable Reference:={{ $env.CLIENT_STRIPE_KEY }}
```

## What usually goes wrong

Even simple credential handoffs break in predictable ways. Here are the four issues that cause 90% of failures:

### 1. The key was generated in a Sandbox / Test environment
Clients frequently send test keys instead of live keys. You build the workflow, test it, and everything works. Then you launch, and real customer actions do not trigger the workflow. 
* **The fix:** Stripe keys start with `sk_test_` or `sk_live_`. PayProc keys usually have explicit environment prefixes. Always check the string prefix before pasting it into n8n.

### 2. Password reset revokes the API key
Some legacy platforms (and certain custom CRMs) tie API tokens directly to a user's password session. When the business owner updates their personal password, the API token breaks silently.
* **The fix:** Always ask the client to create a service user account (e.g., `automation@clientdomain.com`) rather than generating keys under their personal login.

### 3. IP Whitelisting blocks n8n execution
Many security-conscious clients turn on IP whitelisting in their systems (like Shopify Plus or private ERPs). They generate the API key, hand it to you, but n8n throws a `403 Forbidden` error on execution.
* **The fix:** Keep a static IP address on your n8n instance (using a VPN or fixed Cloud Elastic IP). Provide this IP address to the client during onboarding so their IT team can whitelist it before you start building.

### 4. Expiring OAuth Refresh Tokens
If you set up a Google or Microsoft OAuth connection while an app is still in "Testing" mode inside the Developer Console, the access token will expire every 7 days. Your workflow will stop running every Sunday night.
* **The fix:** Ensure the GCP OAuth Consent screen status is switched from **Testing** to **In Production**, even if you do not submit it for full verification.

## The Handover Protocol

When the project is finished, clean up your access.

If you built the workflow on your n8n instance and are transferring it to the client:
1. Export the workflow JSON file.
2. Select **"Strip Credentials"** during the export process.
3. Import the JSON into the client's n8n instance.
4. Have the client open each node and select their own stored credentials from the dropdown menu.

Once the system is running in production and verified, ask the client to revoke any temporary developer invites or admin accounts they gave you, unless you are on an ongoing maintenance contract. 

This protects both parties: the client maintains full control of their infrastructure, and you are not responsible if someone else changes a setting six months later.
