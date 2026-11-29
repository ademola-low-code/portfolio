---
title: "How to Build a WhatsApp Hotel Booking Agent with n8n and AI"
description: "Build a working WhatsApp hotel booking agent using n8n, OpenAI, and Google Sheets, complete with live availability checks and deposit collection."
date: 2026-11-29
category: "Hospitality"
tags: ["n8n", "whatsapp", "hospitality", "ai agents", "google sheets"]
---

A guest messages your hotel WhatsApp at 11:00 PM asking if you have a double room open for next Friday. By the time your front desk sees it at 7:00 AM, the guest has already booked somewhere else.

Most small hotels lose direct bookings not because their rooms are bad, but because their response time is slow. A guest who asks for availability on WhatsApp wants an answer in thirty seconds, not eight hours.

You can fix this with a basic n8n workflow, an OpenAI Assistant, and a Google Sheet for your inventory. When Cortexa, a tech agency in Greece, needed a WhatsApp booking system for a boutique hotel, we built a multilingual AI agent across WhatsApp, Viber, and Telegram that handled the full conversation and verified payment receipts using Vision AI. 

You do not need an enterprise property management system to get started. Here is how to build a clean, reliable WhatsApp booking agent yourself.

## The basic architecture

The system relies on four parts:

1. **Meta WhatsApp Business Cloud API**: Receives incoming messages and sends replies.
2. **n8n Webhook & Router**: Receives the payload from Meta, tracks the user's session state, and passes data between nodes.
3. **OpenAI API (GPT-4o)**: Reads the conversation, extracts key details (check-in date, check-out date, room type, guest count), and formats answers.
4. **Google Sheets (or Database)**: Acts as your lightweight Property Management System (PMS) to store room inventory and direct reservations.

```
Guest (WhatsApp) ──> Meta API ──> n8n Webhook ──> OpenAI Agent ──> Google Sheets (Check Availability)
                                                                │
Guest <── Meta API <── n8n Send Message <── Formats Reply <─────┘
```

## Step 1: Catching the incoming WhatsApp payload

Set up a Webhook node in n8n set to `POST`. Map this webhook URL to your Meta Developer Console under WhatsApp product settings. 

When a user messages your business number, Meta sends a nested JSON payload. The two values you need immediately are the sender's phone number (`from`) and the message body (`text.body`).

Use a Set node in n8n to clean the data:

```json
{
  "guest_phone": "={{ $json.body.entry[0].changes[0].value.messages[0].from }}",
  "message_text": "={{ $json.body.entry[0].changes[0].value.messages[0].text.body }}",
  "guest_name": "={{ $json.body.entry[0].changes[0].value.contacts[0].profile.name }}"
}
```

Store incoming messages in a simple database or n8n's data store using the `guest_phone` as the primary key. If you do not track conversation context, the AI will ask for the check-in date twice.

## Step 2: Structuring the AI Agent with tool calling

Do not let an LLM write freely without tools. If a guest asks, "Do you have a room next Tuesday?", the AI must not guess availability. It must call a tool that reads your actual calendar.

In n8n, use the **AI Agent** node connected to an **OpenAI Chat Model** (GPT-4o). Give the agent a strict system prompt:

> You are the front desk concierge for SeaBreeze Boutique Hotel. 
> Your goal is to help guests check availability and book a stay.
> You must ALWAYS use the `check_availability` tool before confirming a room is free.
> Never guess prices or availability.
> Keep answers under three sentences. Be clear, polite, and helpful.

Attach two custom tools to the AI Agent node using n8n Sub-workflows or Function Nodes:

1. `check_availability`: Takes `check_in_date`, `check_out_date`, and `room_type`. Returns available rooms and total price.
2. `create_hold_booking`: Takes `guest_name`, `guest_phone`, `check_in_date`, `check_out_date`, and `room_type`. Creates a pending booking row in Google Sheets.

## Step 3: Checking real availability in Google Sheets

Your `check_availability` tool queries your inventory sheet. A simple tab structure works fine for small properties:

| Room_ID | Room_Type | Status | Price_Per_Night |
| :--- | :--- | :--- | :--- |
| 101 | Deluxe Double | Available | 120 |
| 102 | Deluxe Double | Booked | 120 |
| 103 | Sea View Suite | Available | 200 |

Create another tab called `Bookings`:

| Booking_ID | Guest_Name | Guest_Phone | Room_ID | Check_In | Check_Out | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| BK-904 | John Doe | 447123456789 | 102 | 2026-06-10 | 2026-06-15 | Confirmed |

The n8n sub-workflow runs a lookup on the `Bookings` tab. If the requested dates overlap with an existing row for that `Room_ID` where `Status` is 'Confirmed' or 'Pending', return `unavailable`. 

If the room is free, return the calculated price (Nights × Rate).

## Step 4: Collecting the deposit and confirming the booking

Never let an AI automatically set a booking status to "Confirmed" without money changing hands. The biggest mistake small hotels make with bots is taking unverified reservations, leading to no-shows.

Use a two-stage status system:

1. The bot creates a row with `Status = Pending`.
2. The bot sends a reply: *"Deluxe Double is available for £240 total. To hold this room, please pay a £50 deposit using this payment link: [Stripe Link]."*
3. Pass the `Booking_ID` inside the Stripe Payment Link metadata.

When Stripe fires a `charge.succeeded` webhook to n8n, an n8n workflow reads the metadata, updates the Google Sheet row to `Confirmed`, and sends a WhatsApp confirmation message back to the guest with their booking reference.

When we built ELARA, a WhatsApp spa concierge system, we implemented live capacity checks precisely to handle this handoff safely without allowing overbookings.

## What usually goes wrong

Building a basic text bot takes an hour. Making it reliable for a real business requires handling the edge cases that break conversation flows.

### 1. Date format confusion
Guests write dates in hundreds of ways: "next Friday", "12/05", "May 12th", or "5th of Dec". If your bot passes "next Friday" directly into a Google Sheets lookup, the workflow fails. Force the AI agent tool to extract dates strictly in ISO format (`YYYY-MM-DD`) before passing them to the sub-workflow.

### 2. Multi-message bursts
Guests rarely send one complete message. They send three in five seconds:
- *Message 1:* "Hi"
- *Message 2:* "Do you have rooms for tomorrow?"
- *Message 3:* "For 2 adults"

If your n8n workflow triggers immediately on Message 1, it will run three separate parallel executions. The bot will reply three times, getting confused by its own state. 

Fix this by setting up a 10-second delay buffer or using a Redis queue node in n8n to group incoming messages from the same phone number before passing them to the AI agent.

### 3. Infinite conversation loops
If a guest replies with an image, a voice note, or a thumbs-up emoji, the AI might get confused and re-trigger an old prompt. Always add a fallback Code node in n8n checking the message type. If `message_type != text`, branch to a node that gracefully asks for text or routes the chat to your human front desk team.

## Limitations and reality check

Google Sheets works fine as a database if you have fewer than 15 rooms and low transaction volume. If you manage 30+ rooms or list your property across Booking.com and Airbnb simultaneously, using a raw spreadsheet for inventory will eventually cause race conditions where two people book the same room at the exact same second.

In those cases, use n8n to connect your WhatsApp bot directly to a channel manager API (like Beds24 or Cloudbeds) rather than a spreadsheet. The n8n logic stays almost identical, but the API handles the underlying calendar locks safely.
