---
title: "How to Track Formula Dispenser Restocks and Price Drops in n8n"
description: "Build an automated n8n workflow to track formula inventory, calculate restock dates, and monitor web prices for discounts without paying for SaaS tools."
date: 2026-12-27
category: "Business Operations"
tags: ["n8n", "ecommerce", "web scraping", "inventory management", "automation"]
---

If you run a baby store, a daycare network, or sell formula dispensers online, tracking stock levels and supplier pricing is a constant headache. Baby formula has strict shelf lives, supply chains break quickly, and suppliers change wholesale or retail prices without warning.

Most business owners end up doing this manually. Someone opens five supplier tabs every morning, checks the price of European infant formula, and writes it in a spreadsheet. Then they check the current dispenser inventory, guess when it will run out based on last week's sales, and hope they do not get caught short.

You can automate both jobs inside n8n for zero extra software cost. One workflow monitors web pages for price drops on formula or dispensers. The other calculates your inventory burn rate and alerts you before you run out of stock.

Here is how to set up both pipelines step by step.

## Pipeline 1: Tracking price drops on formula and dispensers

To catch a price drop, you do not need an expensive web scraping service. You need three nodes in n8n: an HTTP Request node to fetch the webpage, an HTML node to extract the price, and a Code node to compare today's price against yesterday's record.

### Step 1: Fetching the supplier page

Add an **HTTP Request** node. Set the method to `GET` and paste the URL of the product page you want to track. 

Set the response format to `Text` (or `HTML`). If the supplier blocks basic web scrapers, add a simple `User-Agent` header so your request looks like a standard web browser:

```text
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
```

### Step 2: Extracting the price value

Add an **HTML** node immediately after the HTTP Request. Set the Extraction Values operation to `Extract Element`.

You need the CSS selector for the price on that site. Right-click the price on the supplier's product page in Chrome or Firefox, click **Inspect**, and find the class or ID wrapping the price. 

For example, if the page HTML looks like this:
`<span class="product-price">$49.99</span>`

Your CSS selector inside n8n will be `.product-price`. The HTML node will output `$49.99`.

### Step 3: Cleaning the string and comparing prices

Websites output prices as strings containing currency symbols, commas, or spaces. You must clean that string into a raw number before you can do math on it.

Pass the HTML node output into a **Code** node (JavaScript):

```javascript
// Clean the incoming price string
const rawPrice = $json.extractedPrice; // e.g., "$49.99"
const currentPrice = parseFloat(rawPrice.replace(/[^0-9.]/g, ''));

// Fetch the last recorded price from your database or previous node
const previousPrice = $json.lastPrice || currentPrice;

const priceDropped = currentPrice < previousPrice;
const dropAmount = previousPrice - currentPrice;

return {
  json: {
    product: $json.productName,
    currentPrice,
    previousPrice,
    priceDropped,
    dropAmount
  }
};
```

If `priceDropped` is `true`, route the execution to a **Slack**, **Email**, or **WhatsApp** node to alert your purchasing team instantly.

## Pipeline 2: Calculating dispenser restock dates

Tracking physical inventory—like formula dispensers, water filters, or replacement parts—requires looking at your sales velocity rather than just your current stock count. 

Knowing you have 15 units left is useless. Knowing you sell 3 units a day means you have 5 days before an out-of-stock emergency.

### Step 1: Pulling sales and inventory data

Connect your inventory source (Google Sheets, Airtable, or your ERP) to n8n. You need two numbers:
1. `current_stock` (units on hand)
2. `sales_last_7_days` (total units sold over the past week)

### Step 2: Calculating days until stockout

Add a **Code** node to calculate your daily burn rate and estimated restock date:

```javascript
const stock = $json.current_stock;
const sales7Days = $json.sales_last_7_days;
const leadTimeDays = 5; // Days it takes supplier to deliver

const dailyBurnRate = sales7Days / 7;
const daysRemaining = dailyBurnRate > 0 ? stock / dailyBurnRate : 999;

const reorderNeeded = daysRemaining <= leadTimeDays;

return {
  json: {
    sku: $json.sku,
    stock,
    dailyBurnRate: dailyBurnRate.toFixed(2),
    daysRemaining: Math.floor(daysRemaining),
    reorderNeeded
  }
};
```

When building custom inventory tools, keeping data models minimal saves time. For instance, when I built StayEase—a hotel guest-request system—I ran the entire logic on six n8n workflows connected to a single Google Sheet. You do not need a complex database to track fast-moving stock; a clean sheet and accurate burn-rate math are enough.

### Step 3: Triggering automated supplier purchase orders

Add an **If** node checking if `reorderNeeded` is `true`. 

If it is, n8n can generate a draft purchase order email to your supplier or send an alert to a manager's WhatsApp with quick-reply buttons to approve the reorder.

## What usually goes wrong

When building web monitors and inventory trackers in n8n, these four points break workflows most often:

### 1. JavaScript-rendered pages (React / Vue)
The HTTP Request node only fetches raw HTML. If the supplier's site uses React, Next.js, or Client-Side Rendering to render prices dynamically, the HTTP node returns a blank page or an empty price tag.
* **The fix:** Check if the supplier provides a hidden internal API (open Chrome DevTools -> Network tab -> Fetch/XHR while loading the page). If they do, query that API endpoint directly instead of scraping the HTML. If not, you will need a headless browser tool like Puppeteer or Browserless connected to n8n.

### 2. Uncleaned currency formatting
If a price changes from `$999.00` to `$1,050.00`, a basic `parseFloat()` without regex striping will parse `$1,050.00` as `1` because it stops at the comma. 
* **The fix:** Always strip every character except numbers and decimals using `.replace(/[^0-9.]/g, '')` before doing numerical comparisons.

### 3. Missing lead time margins
A common mistake is setting alerts to trigger when `current_stock == 0` or when you hit a static minimum number (e.g., "alert when stock is under 10"). If your supplier takes 4 days to ship, and you sell 5 dispensers a day, setting an alert at 10 units means you will be out of stock for 2 days before the delivery arrives.
* **The fix:** Always calculate `daysRemaining` against dynamically moving 7-day or 14-day average sales, combined with your supplier's guaranteed lead time.

### 4. Silent HTML structure updates
Suppliers redesign their websites. If they change `<span class="price">` to `<div id="target-price">`, your selector breaks silently. The HTML node outputs `null`, and your code node fails.
* **The fix:** Place an **If** node right after the HTML node to verify that the extracted price is not empty. If it is empty, trigger a notification alerting you that the scraper selector needs updating.

## Limits and running costs

Running this setup inside n8n is lightweight:

* **Execution costs:** Running a price check once every 6 hours takes 4 executions per day per product. On n8n Cloud or self-hosted instances, this footprint is negligible.
* **Proxy requirements:** If you monitor 50+ e-commerce sites from a single IP, some stores will temporarily block your n8n server's IP address. For high-frequency scraping, route your HTTP Request nodes through a residential proxy service.
* **API Limits:** If pulling sales data from Shopify, WooCommerce, or inventory databases, make sure your poll interval does not exceed your platform's API rate limits. Polling once an hour is usually more than enough for physical dispenser restocks.
