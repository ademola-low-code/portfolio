---
title: "How to Sync Inventory Across Two Online Stores Using n8n"
description: "Learn how to sync inventory between WooCommerce and Shopify using n8n webhooks to prevent overselling without paying for extra SaaS apps."
date: 2026-12-07
category: "Business Operations"
tags: ["n8n", "ecommerce", "shopify", "woocommerce", "automation"]
---

You sell a product on Shopify. Ten minutes later, someone buys the last unit of that exact product on WooCommerce. 

You now have to email one of those customers, apologize, issue a refund, and hope they do not leave a bad review. If you run two stores, multi-channel selling works well right up until the moment your stock levels drift out of sync.

The standard advice is to pay £30 to £100 a month for a multi-channel inventory app. But these apps often run on fixed polling schedules, meaning they only check stock every 15 to 30 minutes. That delay is where double-selling happens. 

Building a real-time inventory sync between two stores—for example, Shopify and WooCommerce—takes around an hour in n8n. Here is how to set it up properly so a sale on one platform instantly updates the other.

## The basic architecture: Event-driven sync

Do not use scheduled timers to poll your stores for stock changes. If you check stock every ten minutes, you leave a ten-minute window for overselling.

Instead, use webhooks. When an order is placed on Store A, Store A sends a webhook payload to n8n immediately. n8n extracts the product identifier (SKU), reads the new quantity, and updates the corresponding SKU on Store B.

```
[ Store A (Order Created) ] 
            │ (Webhook)
            ▼
   [ n8n Webhook Node ]
            │
  [ Extract SKU & Qty ]
            │
   [ Find Product ID on Store B ]
            │
 [ Update Inventory on Store B ]
```

For this to work smoothly, you must have identical SKUs across both stores. If `T-SHIRT-BLACK-L` on Shopify is named `TS-BLK-LRG` on WooCommerce, the workflow will fail unless you build a translation table. Keep your SKUs strictly standardized.

## Step 1: Catch the order event

Start by creating a scenario where Shopify is Store A and WooCommerce is Store B.

1. Create a new workflow in n8n and add a **Webhook** node.
2. Set the HTTP Method to `POST`.
3. Copy the Test Webhook URL.
4. Go to your Shopify Admin -> Settings -> Notifications -> Webhooks.
5. Create a webhook for the event **Order creation**. Paste your n8n URL and set the format to JSON.

When an order comes through, Shopify sends a large JSON object. The array you need is `line_items`. Each item in that array contains two critical fields:
* `sku`
* `quantity`

## Step 2: Extract line items and match SKUs

An order might contain three different items. You need to loop through each item and update Store B individually.

Add an **Item Lists** node (or a **Code** node) right after the webhook to split out the `line_items` array into separate items in n8n.

Next, add a HTTP Request node or the native WooCommerce node to look up the matching item on WooCommerce using its SKU. 

If you use the **WooCommerce** node:
* Resource: `Product`
* Operation: `Get All`
* Filter: Set `SKU` to `{{ $json.sku }}`

This returns the internal WooCommerce Product ID and Variation ID needed to update stock.

## Step 3: Calculate and update the new inventory level

Do not simply set Store B's stock to "Shopify Stock minus Order Quantity." Store B might already have had a different stock level if your data was slightly out of sync.

Instead, read the exact remaining stock from Store A after the order was processed, or deduct the ordered quantity from Store B's current live balance.

To update WooCommerce via the WooCommerce node:
1. Select **Product** -> **Update**.
2. Pass the `Product ID` fetched in Step 2.
3. In the fields to update, select `Manage Stock` (set to `true`) and `Stock Quantity`.
4. Calculate the new stock level. If WooCommerce currently has 10 units and Shopify just sold 2, set the new value to `8`.

```javascript
// Example expression inside the WooCommerce update node for Stock Quantity
{{ $json.current_wc_stock - $node["Webhook"].json.line_items[0].quantity }}
```

Now, when an item sells on Shopify, WooCommerce updates within two seconds.

## Step 4: Make it bi-directional

Updating Shopify from WooCommerce requires the exact same structure in reverse:

1. Create a webhook in WooCommerce under **Settings -> Advanced -> Webhooks**. Set the topic to **Order created**.
2. Point it to a second n8n workflow (or a separate branch).
3. Extract the SKU and quantity.
4. Use the **Shopify** node in n8n to search for the `inventory_item_id` by SKU.
5. Use the Shopify node's **Inventory Level -> Set** operation to update the location inventory.

## What usually goes wrong

Building the simple path takes 20 minutes. Handling edge cases takes the rest of the hour. Here are the failure modes that break inventory syncs in production:

### 1. Infinite Sync Loops
This is the most dangerous issue. Store A sends a webhook to n8n. n8n updates Store B. Store B sees its stock change, assumes a manual edit happened, and fires a webhook *back* to n8n to update Store A. Store A updates, fires a webhook to Store B, and your system loops endlessly until API limits are exceeded or stock reaches zero.

**The fix:** Only trigger stock updates on **Order Creation** events, not general **Product Update** events. If you must trigger on product updates, pass a custom tag or use an n8n **Filter** node to ignore changes made by your API user account.

### 2. Missing SKUs
If a store owner creates a product on WooCommerce and forgets to add a SKU, the `Get All Products by SKU` lookup in n8n returns an empty array. The workflow errors out and stops.

**The fix:** Add an **If** node after the lookup step. Check if a matching product ID was returned. If `ID is empty`, route the workflow to a Slack, Email, or WhatsApp alert step telling you: *"Order processed for SKU X, but SKU X does not exist on Store B."*

### 3. Overselling During High-Volume Sales
If you sell 50 items a minute during a flash sale, webhooks can arrive at n8n out of order. Store B might process Order #104 before Order #103, resulting in incorrect final stock counts.

**The fix:** Make Store A the single source of truth for stock counts, or use an n8n queue (such as Redis/RabbitMQ) if you handle hundreds of orders per hour. For normal store volumes (under 500 orders a day), standard execution handling is sufficient.

## Limits and operational costs

This setup runs comfortably on n8n's self-hosted free tier or a standard n8n Cloud starter plan. 

The main constraint is API rate limits:
* **Shopify** limits REST API calls to 2 requests per second (bucket size 40).
* **WooCommerce** host servers vary wildly. A cheap £5/month shared host might block rapid HTTP API calls from your n8n IP address.

If you run WooCommerce on basic hosting, check your host's firewall rules to ensure n8n's IP is not throttled during multi-item order processing.

## Where this goes next

Once you have inventory levels syncing reliably between two stores, you can extend the same n8n logic to handle physical retail POS systems (like Square or Lightspeed) or third-party logistics (3PL) warehouses. 

The structure remains identical: capture the event at the source, match the item by SKU, and update the target system immediately.
