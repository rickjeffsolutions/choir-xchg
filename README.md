# ChoirBooks
> QuickBooks for church choirs — because your accompanist deserves to get paid on time.

ChoirBooks is the only financial and operations platform built specifically for church and community choirs. It handles everything from dues collection and ASCAP/BMI licensing compliance to 1099 filing and rehearsal room bookings — all in one place, with zero spreadsheets. Your music director has been lying about having a system. Now they actually have one.

## Features
- Automated dues collection with grace period logic and late fee escalation
- ASCAP/BMI sheet music royalty tracking across 14 distinct licensing categories
- Rehearsal room booking with conflict resolution and AV equipment reservations
- 1099-NEC generation and e-file submission for section leaders and soloists
- Native sync with Planning Center and Breeze ChMS — bidirectional, real-time

## Supported Integrations
Planning Center, Breeze ChMS, Stripe, Plaid, QuickBooks Online, ASCAP License Central, BMI Licensing Portal, DocuSign, Twilio, Google Calendar, ChurchTrac, HarvestLedger

## Architecture
ChoirBooks is built on a microservices architecture with each domain — payments, licensing, scheduling, tax — running as an independently deployable service behind a shared API gateway. The core financial ledger runs on MongoDB for maximum write throughput and document flexibility across variable royalty structures. Redis handles all canonical member records and long-term roster state. The frontend is a Next.js app that talks exclusively to the internal API layer — no client ever touches a service directly.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.