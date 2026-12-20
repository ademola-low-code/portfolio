---
title: "How to Generate and Send Branded Invoices Automatically"
description: "Learn how to generate branded PDF invoices from spreadsheets or CRMs and send them automatically using free tools and n8n."
date: 2026-12-20
category: "Business Operations"
tags: ["n8n", "invoice automation", "workflow automation", "pdf generation", "business operations"]
---

Manually creating invoices takes time, but the real cost is delayed payment. You finish a job, forget to draft the invoice until Friday, wait for your client's accounts team to process it, and suddenly a 14-day payment term becomes 30 days.

Most small business owners try to fix this by using paid accounting software with built-in invoicing. That works well until you want a custom layout, custom line items pulled from a CRM, or automated multi-channel delivery. Paying £30 a month just to send five custom PDFs is unnecessary.

You can build your own automated invoicing engine using a spreadsheet or CRM trigger, an HTML template, and n8n. It generates branded PDF invoices automatically and sends them to the client the moment a deal closes or a project marks complete.

## How the system fits together

The architecture is simple:

1. **Trigger:** A new row in Google Sheets, a tag change in your CRM (like HubSpot or Pipedrive), or a webhook from your store.
2. **Data Fetching:** Pulling line items, client tax details, and terms.
3. **PDF Generation:** Populating an HTML template with dynamic data and rendering it to PDF.
4. **Delivery:** Emailing the PDF as an attachment via Gmail or SMTP, and optionally sending a copy to a Slack channel or cloud folder.

I built a system like this for an agency client dealing with late payments. By automating the creation and delivery of branded PDFs alongside scheduled payment reminders, we brought their late invoices down to zero over a five-month period.

## Step 1: Create your HTML invoice template

Do not try to build invoice PDFs from scratch using heavy code libraries. The cleanest method is standard HTML and CSS. You can design exact layouts, insert your logo image via a URL, and handle multi-page documents easily.

Create your invoice template as an HTML file. Use simple CSS (flexbox and fixed tables work best). Mark dynamic fields with double curly braces:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    body { font-family: Arial, sans-serif; color: #333; margin: 40px; }
    .header { display: flex; justify-content: space-between; border-bottom: 2px solid #eee; padding-bottom: 20px; }
    .logo { max-width: 150px; }
    table { width: 100%; border-collapse: collapse; margin-top: 30px; }
    th, td { padding: 10px; text-align: left; border-bottom: 1px solid #ddd; }
    .total { font-weight: bold; text-align: right; }
  </style>
</head>
<body>
  <div class="header">
    <img src="https://yourdomain.com/logo.png" class="logo" alt="Company Logo" />
    <div>
      <h2>INVOICE</h2>
      <p>Invoice #: {{invoice_number}}</p>
      <p>Date: {{date}}</p>
    </div>
  </div>
  
  <div style="margin-top: 20px;">
    <strong>Billed To:</strong><br />
    {{client_name}}<br />
    {{client_email}}
  </div>

  <table>
    <thead>
      <tr>
        <th>Description</th>
        <th>Qty</th>
        <th>Price</th>
        <th>Amount</th>
      </tr>
    </thead>
    <tbody>
      {{#items}}
      <tr>
        <td>{{description}}</td>
        <td>{{quantity}}</td>
        <td>£{{unit_price}}</td>
        <td>£{{total_price}}</td>
      </tr>
      {{/items}}
    </tbody>
  </table>

  <h3 class="total">Total Due: £{{grand_total}}</h3>
</body>
</html>
```

Save this HTML code. You will paste it directly into your n8n workflow.

## Step 2: Set up the n8n workflow

Here is how to set up the n8n nodes to process the invoice data and output a file.

### 1. Trigger Node
Use the **Google Sheets Trigger** set to "Row Added" or a **Webhook** node coming from your CRM. The payload must contain the client's email, name, item details, and total amount.

### 2. Code Node (Format the Data)
Before injecting data into the HTML, ensure currency values have two decimal places (e.g., `150.00` instead of `150`) and formatted dates.

```javascript
const item = $json;

return {
  invoice_number: item.invoice_id || 'INV-' + Math.floor(1000 + Math.random() * 9000),
  date: new Date().toLocaleDateString('en-GB'),
  client_name: item.client_name,
  client_email: item.client_email,
  description: item.service_rendered,
  quantity: 1,
  unit_price: Number(item.amount).toFixed(2),
  grand_total: Number(item.amount).toFixed(2)
};
```

### 3. Generate HTML
Pass the output of the Code node into a **Code** or **Set** node that reads your HTML template and replaces placeholders with values from the previous step. If you use Mustache syntax for arrays (like multiple line items), you can run a simple `.replace()` script or use the Handlebars library inside n8n.

### 4. Convert HTML to PDF
To turn HTML into a binary PDF file without paying for external rendering APIs, use one of two methods:
* **Gotenberg / Puppeteer Instance:** If self-hosting n8n on Docker, spin up a companion container running Gotenberg. It takes raw HTML via an HTTP Request node and returns a binary PDF file in milliseconds.
* **HTML-to-PDF APIs:** If using n8n Cloud, use standard services like APITemplate.io or HTML2PDF via an HTTP Request node.

### 5. Send Email with Attachment
Add the **Gmail** or **Email Read Write (SMTP)** node:
* Set **Resource** to Message and **Operation** to Send.
* Set **To Email** to `={{ $json.client_email }}`.
* Set **Subject** to `Invoice {{ $json.invoice_number }} from [Your Company]`.
* Under **Attachments**, select the binary property created by the PDF step (usually named `data`).

## What usually goes wrong

Setting up the initial workflow is fast, but real-world edge cases can quietly break your pipeline.

### Broken images in the PDF
If your logo is linked via a relative path or an unauthenticated HTTP link, the PDF renderer will fail or output a broken image icon. Always host your logo on a permanent, public HTTPS link, or embed it directly into the HTML template as a base64 string:

```html
<img src="data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAA..." />
```

### Floating-point calculation errors
Javascript handles numbers awkwardly. `0.1 + 0.2` becomes `0.30000000000000004`. If you calculate tax or totals directly inside your workflow nodes, always format explicit totals with `.toFixed(2)` before passing them into the HTML document. Otherwise, your client gets an invoice for £150.000000002.

### Missing client details
If a sales rep leaves the client's billing email empty in your CRM, the execution will crash at the email node. Add an **If** node after your trigger to check that `client_email` contains a valid `@` symbol. If it fails, send a notification to a internal Slack or Teams channel asking someone to update the CRM record.

### Deliverability failures
Sending automated invoice PDFs from a raw SMTP setup without proper SPF and DKIM records will land your emails straight in spam folders. Ensure your domain authentication is correct, or send emails through official Google Workspace / Microsoft 365 OAuth credentials in n8n.

## Where this goes next

Generating and sending the invoice is only the first half of the process. Once you have this core workflow running cleanly, you can extend it:

1. **Automatic Storage:** Add a **Google Drive** or **Dropbox** node right after the PDF step to archive every generated invoice into a shared folder organised by year and month.
2. **Reconciliation:** Record the invoice details in a master accounting Google Sheet or database with a status marked as `UNPAID`.
3. **Automated Reminders:** Create a secondary workflow that runs every morning, checks your sheet for invoices past their due date, and sends polite reminder emails automatically.
