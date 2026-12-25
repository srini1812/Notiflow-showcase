# Notiflow

**Every message, understood.** A privacy-first Android app that makes sense of your SMS and notifications.

**🔗 [Visit the website: notiflow-web.vercel.app](https://notiflow-web.vercel.app/)**

![Notiflow](screenshots/cover.png)

## The problem
Bank alerts, bills, bookings and scam messages pile up together, and important ones get missed.

## Highlights
- **Safe to spend:** what you can spend today without missing a bill before salary day
- **Balance forecast** up to payday
- **Upcoming debits:** UPI AutoPay, EMIs, card bills and subscriptions in date order
- **Credit cards:** bill, minimum due, due date and limit used
- **Lent and owed:** tracks UPI money to friends until it is paid back

## What it does
- **Sorts messages** into categories on the phone
- **Tracks money** in and out, with budgets and subscriptions
- **Flags suspicious messages** for you to review
- **Reminds you** about bills, renewals and refunds
- **Creates daily and weekly Excel reports** that you share on WhatsApp
- **Learns** from your corrections

## Everyday tools
- Scam check that explains why a message looks risky
- Morning brief with what is due
- Monthly dues such as rent or school fees, with reminders
- Ask about your spending, answered on the phone
- App lock, quiet hours and light or dark themes

## How it works
```mermaid
flowchart LR
    A[SMS and allowed notifications] --> B[Sorted on your phone] --> C[Money, bills and alerts] --> D[Reports you choose to share]
```

## Privacy
- Message analysis happens on your phone
- Message text is not uploaded for processing
- Sensitive numbers are masked and stored data is encrypted
- Optional backups are encrypted on the phone first

## Tech stack
Kotlin, Jetpack Compose, React, Vite, Supabase, Clerk, GitHub Actions

## Status
Latest version: **v0.11.0**, distributed as an Android APK (not yet on Google Play). An account is optional.

**Next:** automatic WhatsApp summaries, a Google Play build, a family beta and v1.0.

---
The source code is private. © 2026 Srinivas K M. All rights reserved.
