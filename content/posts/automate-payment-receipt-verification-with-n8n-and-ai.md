---
title: "Automate Payment Receipt Verification with n8n and AI"
description: "Learn how to build an n8n workflow that uses Vision AI to check payment receipts, match amounts, and update your spreadsheet automatically."
date: 2026-12-03
category: "n8n & Integrations"
tags: ["n8n", "ai", "automation", "payments", "vision"]
---

You sent an invoice. The client says they paid. Now you are staring at a screenshot of a bank transfer on your phone, trying to match the reference number, the date, and the amount against your open ledger. 

Multiply that by twenty transactions a day. It is slow, boring work, and it is remarkably easy to miss a forged PDF or a short payment when you are rushing through your inbox at 5:00 PM. 

When I built a multilingual booking agent for Cortexa in Greece, manual receipt checks were the main bottleneck. Guests sent payment proofs over WhatsApp, Viber, and Telegram at all hours. We had to solve this by passing those incoming images directly to a Vision AI model, cross-checking the extracted data against our database, and updating the booking status without a human touching a spreadsheet. Here is how you can set up that exact same verification pipeline using n8n.

## What you need before you start

You do not need a complex custom application for this. You just need three things:
1. **n8n** (Self-hosted or cloud) to handle the logic and HTTP requests.
2. **An incoming trigger**: An email reader node, a webhook from a form, or a WhatsApp node (like Evolution API or Meta Cloud) where clients send their payment screenshots.
3. **An LLM with Vision capabilities**: OpenAI's GPT-4o or Anthropic's Claude 3.5 Sonnet work well. They can read messy images, crop artifacts, and local bank fonts surprisingly well.

## Step 1: Capture and normalise the image

Your first hurdle is file formats. Clients will send JPEGs, PNGs, HEIC files from iPhones, and occasionally multi-page PDFs disguised as receipts. 

Set up your trigger node to catch the file. If you are using an email trigger, use the **Extract From File** node to pull attachments. Make sure your workflow saves the binary file into n8n's internal memory with a clean MIME type. 

If the image is too large, the API call to your AI model will fail or time out. Add a basic image resizing step if your trigger accepts raw camera uploads that exceed 5MB.

## Step 2: Send the image to the Vision AI node

Add an **OpenAI** or **Advanced AI** node to your canvas. Set the model to `gpt-4o`. 

In the prompt, do not just ask "Is this real?" AI is too agreeable and will often say yes to a blurry grey box. Instead, instruct the model to act as a strict accounts receivable clerk and return a structured JSON object. 

Here is the system prompt structure I use in production:

```json
{
  "role": "system",
  "content": "Extract payment details from this receipt image. Return ONLY valid JSON with these exact keys: 'amount' (number or null), 'currency' (string or null), 'reference_number' (string or null), 'recipient_name' (string or null), 'date' (YYYY-MM-DD or null), 'is_legible' (boolean). Do not guess missing values."
}
```

Passing the image as a binary property directly into the message array allows the model to read the text natively using OCR and visual layout understanding combined.

## Step 3: Match the extracted data against your records

Once the AI returns your JSON payload, you need code to verify it. Add a **Code** node in JavaScript to run your validation checks. 

You want to compare three things:
1. Is `is_legible` set to `true`?
2. Does the extracted `amount` match the invoice total in your database (allowing for exact matches only)?
3. Does the `reference_number` or client name match an open invoice in your Google Sheet or SQL database?

```javascript
const item = $input.item.json;
const invoiceAmount = 150.00; // pulled from your database lookup
const invoiceRef = "INV-2024-089";

let status = "rejected";
let reason = "";

if (!item.is_legible) {
  reason = "Receipt image is too blurry or unreadable.";
} else if (item.amount !== invoiceAmount) {
  reason = `Amount mismatch. Expected ${invoiceAmount}, got ${item.amount}.`;
} else if (item.reference_number && !item.reference_number.includes(invoiceRef)) {
  reason = `Reference number ${item.reference_number} does not match invoice ${invoiceRef}.`;
} else {
  status = "verified";
}

return { json: { status, reason, extracted: item } };
```

## Step 4: Route the result

Branch your workflow using an **If** node based on that `status` output.

- **If Verified:** Update your Google Sheet or accounting software to mark the invoice as Paid. Send an automated thank-you message to the client via email or WhatsApp confirming their booking or order is now active.
- **If Rejected:** Route the transaction to a "Manual Review" folder in your dashboard, and send an internal notification to your team with the specific failure reason (e.g., "Amount mismatch: sent $100 instead of $150"). 

## What usually goes wrong

Even with a well-tuned model, automated receipt checking breaks in specific, predictable ways.

**1. The compression trap:** Mobile apps compress images heavily before sending them. If a client uploads a screenshot of a banking app with dark mode enabled and low screen brightness, the text turns into a pixelated smudge. The AI will either hallucinate numbers or return `is_legible: false`. Your workflow must have a fallback that politely asks the client for a clearer screenshot or a PDF export from their bank.

**2. Date formatting chaos:** International clients use different date formats. A receipt from the UK might read 04/05/2024 (4th of May), while an American client reads it as April 5th. Always enforce ISO formatting (`YYYY-MM-DD`) in your AI prompt instructions, and validate the output format in your Code node before writing it to a database.

**3. Multi-currency confusion:** If you deal with international transfers, clients will occasionally send receipts in their local currency while your invoice is in USD or Euros. The AI will pull the number correctly, but if it misses the currency symbol (e.g., catching 5000 for 5000 Japanese Yen instead of 35 USD), your reconciliation breaks. Always validate the currency string returned by the model against the expected invoice currency.

## Where this goes next

Automating receipt verification takes away the most tedious part of manual bookkeeping. It won't catch every edge case—smart fraudsters can still manipulate PDFs, and terrible lighting will always ruin a photo of an ATM slip. 

For 90% of legitimate customer payments, however, combining an incoming webhook with a Vision AI node and a simple validation script means your ledger updates in seconds while you sleep, and your clients get instant confirmation without waiting for office hours.
