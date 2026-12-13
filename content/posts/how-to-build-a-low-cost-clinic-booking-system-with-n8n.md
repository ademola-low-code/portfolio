---
title: "How to Build a Low-Cost Clinic Booking System with n8n"
description: "Build an automated, double-booking-proof clinic appointment system using n8n, Google Calendar, and forms without recurring software subscriptions."
date: 2026-12-13
category: "Healthcare"
tags: ["clinic booking", "n8n", "google calendar", "appointment scheduling", "healthcare automation"]
---

Most clinic software packages charge between £40 and £120 per practitioner every month. If you run a small practice with two physios, a receptionist, and an acupuncturist, you are easily spending over £150 a month just to let patients pick a time on a screen.

Worse, these platforms tend to be rigid. They lock your patient records inside their proprietary dashboards, charge extra for SMS notifications, and make it awkward to export your own schedule if you decide to leave.

You do not need dedicated clinic management software to take bookings online. If you already use Google Workspace, you can build a reliable, self-hosted booking engine using n8n, Google Calendar, and a basic web form. It costs virtually nothing to run, keeps full ownership of your schedule, and stops double-bookings before they happen.

## The core architecture

A stable booking flow relies on three distinct layers:

1. **The intake form:** A patient-facing form embedded on your site (Tally or Typeform work best because they handle hidden fields and redirects smoothly).
2. **The logic engine:** An n8n workflow that validates the requested time, checks existing commitments, and creates the calendar events.
3. **The database and calendar:** A secondary Google Calendar dedicated strictly to "Pending Holds" alongside your primary clinical calendar.

Many people try to check availability by reading free/busy times directly inside the form using client-side plugins. That fails the moment two people open the form at the same time. The validation must happen server-side inside your workflow at the exact second the submit button is pressed.

```
[Patient Submits Form]
         │
         ▼
[n8n Webhook Trigger]
         │
         ▼
[Check Google Calendar for Collisions]
   ├── Conflict Found? ──► [Send "Slot Taken" Email + Reset Link]
   │
   └── Slot Open?
         │
         ▼
   [Create Google Calendar Event (Status: Confirmed)]
         │
         ▼
   [Append Row to Patient Log in Google Sheets]
         │
         ▼
   [Send Confirmation Email to Patient & Clinic]
```

## Step 1: Set up your booking rules in n8n

When an appointment form is submitted, your webhook receives a payload containing the patient's name, email, phone number, the practitioner requested, and the desired date and start time.

Before you write anything to your primary calendar, your workflow must inspect the practitioner's diary for conflicts. 

In n8n, add a **Google Calendar** node:
- **Resource:** Event
- **Operation:** Get All
- **Calendar:** Select the practitioner's calendar ID.
- **Time Min:** Set to the patient's requested start time minus your turnaround buffer (e.g., 10 minutes prior).
- **Time Max:** Set to the requested end time plus your cleanup buffer.

If this node returns any events that are not marked as "Free" or "Cancelled", the requested slot is no longer available.

## Step 2: Handling race conditions with slot verification

The biggest risk in home-grown booking systems is the race condition: Patient A and Patient B both select 10:00 AM on Tuesday. Patient A submits at 09:14:02. Patient B submits at 09:14:04.

To prevent both from being booked, your workflow needs an atomic check. Here is the JavaScript you place inside a **Code Node** directly after your Google Calendar search node:

```javascript
const events = $input.all();
const requestedStart = new Date($json.body.appointment_start).getTime();
const requestedEnd = new Date($json.body.appointment_end).getTime();

// Check if any returned event overlaps with the requested window
const hasConflict = events.some(item => {
  if (!item.json.start) return false;
  
  const eventStart = new Date(item.json.start.dateTime || item.json.start.date).getTime();
  const eventEnd = new Date(item.json.end.dateTime || item.json.end.date).getTime();

  return (requestedStart < eventEnd && requestedEnd > eventStart);
});

return [{
  json: {
    slotAvailable: !hasConflict,
    patientEmail: $json.body.email,
    patientName: $json.body.name,
    start: $json.body.appointment_start,
    end: $json.body.appointment_end
  }
}];
```

Route the output into an **If Node** checking `{{ $json.slotAvailable }} === true`. 

If `false`, route directly to an email node that immediately notifies the patient: *"Sorry, that slot was just taken. Click here to pick another time."* 

If `true`, proceed immediately to create the event. Because n8n processes incoming executions sequentially per worker, the first execution creates the event in Google Calendar, which causes the second execution (two seconds later) to detect the conflict and decline the second patient.

## Step 3: Write to Calendar and capture the booking

Once the slot is cleared, configure a **Google Calendar** node to create the event:
- **Summary:** `[Appt] {{ $json.patientName }} - Initial Consultation`
- **Description:** Include the patient's phone number, reason for visit, and intake notes.
- **Start Time:** `{{ $json.start }}`
- **End Time:** `{{ $json.end }}`
- **Attendees:** Include the patient's email address. Google Calendar will automatically generate an invite with an `.ics` file so the booking lands on their phone's native calendar.

Next, append the transaction to a master Google Sheet or your internal CRM. When I built the PE-RAS clinic booking system, having this structured record outside the calendar was essential. It served as the central source of truth for downstream actions—triggering automated reminder sequences 24 hours and 2 hours before the appointment via email and WhatsApp.

## What usually goes wrong

When clinics build this themselves, the system usually works for three days and then drops a booking. Here are the failure modes that cause that.

### 1. Timezone offset mismatches
This is the most common bug. A patient books 14:00. The web form submits an ISO string in UTC (`14:00:00Z`). Your clinic is in London during British Summer Time (BST), which is UTC+1. 

If n8n does not explicitly convert the time into the clinic's local timezone before querying Google Calendar, the system checks 14:00 UTC (15:00 local time). The calendar appears clear, the slot is confirmed, and the patient turns up an hour before the practitioner is expecting them. 

*Fix:* Force all dates through a **Date & Time** node in n8n. Explicitly set both the input format and the target timezone (e.g., `Europe/London`) before passing timestamps to the Google Calendar node.

### 2. Not accounting for buffer times
A 30-minute consultation is never just 30 minutes. The patient takes three minutes to put their coat on, and the practitioner needs five minutes to sanitize the bed and write clinical notes.

If an appointment ends at 11:30 and your workflow allows the next patient to book at 11:30, your clinic will run 40 minutes late by lunchtime. Add your buffer directly into the calculation inside n8n: calculate the slot end time as `requested_duration + 15 minutes` when blocking out the clinician's calendar.

### 3. All-day calendar entries breaking the conflict check
Clinicians often block out time off by creating an "All-day" event in Google Calendar called "Annual Leave" or "Training". 

Google stores all-day events using date strings (`2024-11-14`) rather than ISO timestamp strings (`2024-11-14T09:00:00Z`). If your conflict logic expects a `dateTime` property, it will return `undefined`, skip the entry, and allow a patient to book right in the middle of the practitioner's holiday. 

Ensure your validation script checks both `item.json.start.dateTime` and `item.json.start.date`.

## Where this hits its limits

This setup is ideal for independent practitioners, physiotherapists, therapists, and micro-clinics doing up to 40 bookings a day. It costs only the price of your n8n hosting (which can be as low as £5 a month on a basic VPS, or free on your own office hardware).

However, it has hard boundaries:
- **Complex practitioner swaps:** If you have 10 practitioners who rotate across three physical treatment rooms, managing room conflicts alongside staff calendars in n8n requires a relational database (like Supabase or PostgreSQL) rather than simple Google Calendar checks.
- **Card-on-file cancellation fees:** If you need to authorise and hold credit card details without charging them immediately (to charge late fees), you will need to add Stripe Elements and a webhook handler to manage Stripe Customers and SetupIntents.

If your clinic simply needs reliable online booking without giving 5% of its turnover to a software vendor, start with this. You own the workflow, you own the patient list, and you can change the rules whenever you like.
