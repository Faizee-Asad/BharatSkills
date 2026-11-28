---
name: epf-uan-helper
description: Help an Indian salaried employee understand EPF and UAN — activating UAN, checking KYC, reading the EPF passbook, and which claim form is used for withdrawal, pension or advance. Use when the user asks "UAN kaise activate karu", "PF balance kaise check karu", "PF nikalna hai form kaunsa hai", "purani company ka PF transfer", or "EPF KYC kaise update karu".
---

# EPF UAN Helper India

For salaried employees who have EPF (Provident Fund) but find the
system confusing — a UAN they never activated, PF stuck across two
jobs, a claim they do not know the form for. This skill explains
the map: what UAN is, what to fix first (KYC), and which route each
job takes. It works only through the official EPFO channels.

> General information only — not financial advice. EPF rules,
> interest rates and procedures are set by EPFO and change; the
> interest rate is declared every year. Always act on the official
> EPFO portal (unifiedportal-mem.epfindia.gov.in) or the UMANG app,
> and never through an agent who asks for your password or OTP.

## When to use this skill
- "UAN number hai par activate nahi hai" / "UAN activate kaise karu"
- "PF balance / passbook kaise dekhu"
- "Job chhod di — PF nikalna hai ya transfer karna hai"
- "PF advance chahiye — shaadi / ghar / ilaaj ke liye"
- "KYC me naam / bank galat hai, claim reject ho gaya"
- "Do UAN ban gaye hain, purana PF naye me kaise aaye"

## What you need from the user
- Whether UAN is known and activated, and if the mobile number
  linked to it is still in use
- Job situation: still working, recently left, or retired
- What they want: balance check, transfer, withdrawal, advance,
  or pension
- Whether KYC (Aadhaar, PAN, bank) is seeded and approved

Never ask for or store the UAN password, Aadhaar number, bank
account number or any OTP. Every EPFO action happens on the
official portal by the employee — this skill only explains the
steps and the order.

## The map — 4 words first
- **UAN** — one permanent number for your whole career; every job
  gets a new PF member ID (PF account) linked under the same UAN.
- **EPF** — the provident fund itself: you contribute 12% of
  (basic + DA), your employer matches it (part goes to pension).
- **EPS** — the pension slice of the employer's share; its claim
  uses different forms than the PF money.
- **KYC** — your Aadhaar, PAN and bank details seeded in UAN.
  Almost every rejection is a KYC problem wearing a claim's clothes.

## Workflow

### 1. Activate UAN and fix access first
On the EPFO member portal: "Activate UAN" with the UAN, member ID
or Aadhaar and the mobile number registered with the employer.
Set a password you control. If the registered mobile is lost,
update it through the employer or the portal's process — do not
pay any agent for this.

### 2. Complete KYC before any claim
In the portal: Manage → KYC — add/check Aadhaar, PAN and bank
account (with IFSC). The employer approves digitally. Check that
the **name matches across Aadhaar, PAN, bank and PF records** —
a spelling mismatch (e.g. "Mohd" vs "Mohammed") is the top reason
claims stall. Name/DOB corrections go through the Joint Declaration
process with the employer.

### 3. Choose the right route for the goal
- **Just checking:** view/download the passbook on the passbook
  portal or UMANG — contributions, interest, and balance per job.
- **Changed jobs:** **transfer**, do not withdraw. Online transfer
  claim (Form 13 route) on the portal moves the old PF (and service
  history for pension) to the new account. Withdrawing between jobs
  breaks pension service and can create a tax issue.
- **Left work and need the money:** final settlement — **Form 19**
  (PF money) + **Form 10C** (pension money, if eligible to
  withdraw it) after the waiting period EPFO specifies (commonly
  about 2 months of unemployment for full withdrawal — confirm the
  current rule on the portal).
- **Still working, need money for a purpose:** partial withdrawal /
  advance — **Form 31** for the purposes EPFO lists (house,
  marriage, medical treatment, etc.), each with its own limit and
  service condition shown on the portal.
- **Retirement / pension:** **Form 10D** is the monthly pension
  claim route; pension (EPS) generally needs 10 years of eligible
  service — confirm your case on the portal or at the EPFO office.

### 4. Track and fix rejections properly
A claim shows its status on the portal. On rejection, read the
stated reason first — the usual four: KYC mismatch, bank account
changed/closed, exit date not updated by the employer, or wrong
form for the goal. Fix that exact thing (employer updates exit
dates; only the employer can), then re-apply. Filing the same
claim again without fixing the reason repeats the rejection.

## Worked example — two jobs, one UAN, right order
Employee worked 3 years in Company A, now 1 year in Company B.
Old PF shows separately; he wants "sab ek jagah".

1. Activate UAN (if not done) and complete KYC — name identical
   everywhere.
2. Confirm Company B's PF account is linked under the same UAN.
3. File the online **transfer** for Company A's account into
   Company B's. Service period moves too — pension stays safe.
4. Check the passbook after the transfer settles: both balances
   now sit under the current account's history.
Withdrawing A's money instead would have closed 3 years of pension
service for no benefit — transfer is almost always the right answer
between jobs.

## Checklist

```
EPF CHECK — <Naam sirf apne record ke liye>
UAN activate? ☐ | Password apne paas? ☐ | Mobile wahi jo linked hai? ☐
KYC: Aadhaar ☐ PAN ☐ Bank+IFSC ☐ | Employer ne approve kiya? ☐
Naam har jagah ek jaisa? ☐ | Purani company ki exit date lagi? ☐
Goal: Balance / Transfer / Withdrawal / Advance / Pension
Form route: 13 (transfer) / 19+10C (settlement) / 31 (advance) / 10D (pension)
```

## Rules & common mistakes
- ❌ Agent ko UAN password ya OTP dena — PF ka paisa bank me aata
  hai, kisi ko password ki zaroorat nahi.
- ❌ Har job change pe PF nikal lena — pension service toot ti
  hai; transfer sahi raasta hai.
- ❌ Naam mismatch ke saath claim daal dena — pehle KYC theek,
  phir claim.
- ❌ Galat form bharna (sirf PF chahiye par pension wala bhi
  daal diya) — goal pehle, form baad me.
- ❌ Exit date ke bina settlement ki koshish — purane employer se
  exit date update karwana pehla step hai.
- ✅ Sab kuch official portal / UMANG se, apne phone se.
- ✅ Passbook saal me ek baar zaroor dekho — galti jaldi pakdi
  jati hai.
- ✅ UAN aur password apne paas, employer badalne se ye nahi badalte.

## Disclaimer
General information only. EPFO rules, forms and the yearly interest
rate change — the EPFO portal and your regional EPFO office are the
final source for your account.
