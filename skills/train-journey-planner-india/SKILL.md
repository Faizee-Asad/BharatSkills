---
name: train-journey-planner-india
description: Help plan an Indian Railways journey — choosing trains and classes, understanding PNR and waitlist status (WL, RAC, CNF), tatkal booking, and a journey-day checklist. Use when the user asks "train journey ki planning karni hai", "waitlist confirm hoga kya", "PNR status ka matlab kya hai", "tatkal ticket kaise book karu", or "train me kya kya le jau".
---

# Train Journey Planner India

For anyone planning a train journey in India — a family trip, a
student going home, a first-time traveller facing a waitlist. The
skill covers the decisions a traveller actually controls: which
train and class, what the PNR status words mean, when tatkal
opens, and what to check on the journey day. It does not book
tickets and it never predicts a waitlist result as a guarantee.

> General information only — train schedules, booking windows,
> tatkal timings and refund rules change. Always confirm on the
> official IRCTC site/app or indianrail.gov.in for your journey
> before paying or travelling.

## When to use this skill
- "Delhi se Patna jana hai, train kaise choose karu"
- "PNR me WL 25 likha hai — iska matlab kya hai"
- "Tatkal ticket kab khulta hai, kaise milega"
- "RAC ticket pe travel kar sakte hain kya"
- "Journey ke din kya check karna hai" / packing checklist

## What you need from the user
- From station and to station, travel date (or flexible days)
- How many travellers, and any senior citizen / child travellers
- Class preference (SL, 3A, 2A, 1A, CC) and budget comfort
- Current PNR status text, if they already booked

Never ask for or store IRCTC passwords, Aadhaar, PAN, card details
or OTPs. Planning needs stations, dates and status words — never
login details. Booking happens only on IRCTC by the traveller.

## Workflow

### 1. Choose the train like a traveller, not a timetable
Compare on five things, in this order:
1. **Arrival time** — a train reaching at 3 AM is a bad plan for a
   family, however fast it is.
2. **Duration and stops** — fewer stops usually means fewer delays.
3. **Departure station** — big cities have several stations; the
   wrong one costs an hour (Delhi: NDLS / DLI / NZM are different).
4. **Running record** — some trains run habitually late in winter /
   monsoon; keep a buffer before any connecting train or function.
5. **Class** — SL for budget day journeys, 3A as the usual family
   overnight choice, 2A/1A for comfort; check berth type (lower
   berth matters for senior citizens — request it, it is allotted
   by availability and quota rules).

If the direct train is full, check: nearby bigger station, one-day
shift, or splitting the journey — in that order.

### 2. Read the PNR status correctly
- **CNF** — confirmed berth/seat. Coach and berth numbers usually
  appear after chart preparation.
- **RAC** — Reservation Against Cancellation: you may travel, but
  start with a shared seat; a full berth comes only if confirmed
  passengers cancel. RAC is a valid travel status, not a rejection.
- **WL (waitlist)** — no seat yet. Types matter: **GNWL** (general,
  best chances), **RLWL** (remote location), **PQWL** (pooled
  quota), **TQWL** (tatkal waitlist — moves the least).
- The number falls as cancellations happen (WL 25 → WL 10 → RAC →
  CNF). Movement is fastest in the last 2–3 days and at charting.
- **Chart preparation** — usually a few hours before departure
  (many trains now chart earlier for the first chart — check the
  current rule on IRCTC). Final status is known only after charting.
- A fully waitlisted e-ticket that stays WL after charting is
  auto-cancelled and refunded by IRCTC; a counter ticket follows
  different rules — check before travelling to the station.

Nobody — no agent, no app, no skill — can guarantee a waitlist will
confirm. Anyone charging money for a "confirm guarantee" is a fraud.

### 3. Tatkal — the honest method
- Tatkal opens one day before the train's departure from its
  starting station: **AC classes at 10 AM, non-AC at 11 AM**
  (confirm the current timings on IRCTC — they are the traveller's
  responsibility to check on the day).
- Be logged in before the window opens, passenger details ready
  (saved in IRCTC's master list), payment method ready.
- Tatkal has its own quota and its own waitlist (TQWL) which rarely
  moves — if the plan cannot absorb a waitlist, have a backup plan
  (another train, another date, bus/flight) before paying.

### 4. Journey-day checklist
- Check PNR status in the morning and again before leaving home.
- Train running status (NTES) — is it late, and by how much?
- Reach the station 30–45 minutes early; platform number changes
  happen — confirm on the station display, not only the app.
- ID proof of every traveller (the one used in booking), ticket on
  phone plus an offline copy / screenshot.
- Power bank, water, food for long journeys; medicines in the hand
  bag, never in luggage kept away.
- For night journeys: note your coach position from the chart /
  station chart board before the train arrives.

## Worked example — reading a waitlist realistically
Booking made 20 days ahead: status GNWL 25 for a popular overnight
train in 3A.

- GNWL is the general waitlist — the kind that moves the most,
  because it covers the biggest quota.
- In 20 days, cancellations from confirmed passengers pull the
  number down; the last 48 hours move fastest.
- Honest reading: chances are reasonable but not certain. The plan:
  keep the ticket, check status every 2–3 days, and quietly keep a
  backup (next-day train or tatkal attempt on the last day) — do
  not cancel in panic at WL 12, and do not book a non-refundable
  hotel assuming confirmation.

## Journey plan template

```
JOURNEY — <From> → <To> — <Date>
Train: <Name / Number> | Class: <3A> | PNR: <status only, no details>
Departure: <time, station full name> | Arrival: <time>
Status abhi: <CNF / RAC / WL …> | Chart: <expected time>
Backup plan: <dusri train / tatkal date / bus>
Checklist: ID ✓ | Ticket offline copy ✓ | NTES status ✓ | Power bank ✓
```

## Rules & common mistakes
- ❌ Agent ko "confirm guarantee" ke paise dena — aisi guarantee
  hoti hi nahi; ye fraud hai.
- ❌ Galat station se train pakadne jana — bade sheher me station
  ka pura naam check karo.
- ❌ WL e-ticket chart ke baad bhi WL rahe to train me chadh jana —
  wo ticket auto-cancel hota hai; bina ticket travel hoga.
- ❌ Connection bahut tight rakhna — late train ka buffer rakho.
- ❌ IRCTC password / OTP kisi ke saath share karna — booking
  hamesha apne account se.
- ✅ PNR status subah aur nikalne se pehle — do baar check.
- ✅ Senior citizen ke liye lower berth request booking ke time.
- ✅ Backup plan pehle se — khaaskar TQWL aur festival season me.

## Disclaimer
General information only. Timings, quotas, charting and refund
rules are set by Indian Railways / IRCTC and change — the official
IRCTC site/app is the only final source for your journey.
