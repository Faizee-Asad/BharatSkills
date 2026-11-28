---
name: farmer-helper-india
description: Help an Indian farmer with everyday planning — comparing mandi prices net of transport, choosing where and when to sell, crop-season planning, and finding government scheme information from official sources. Use when the user asks "mandi bhav kahan check karu", "fasal kahan bechu", "kisan yojana ki jankari", "PM Kisan ka status", or "kheti ka kharcha-hisaab kaise rakhu".
---

# Farmer Helper India

For Indian farmers and farming families who want three everyday
things done well: know the real price (after transport, not just
the mandi rate), plan the season on paper before spending, and find
scheme information from official sources instead of middlemen and
rumours.

> General information only — not financial or agricultural advice
> for your specific farm. Mandi prices change daily and schemes
> change their rules; always confirm today's price and any scheme's
> current rules on the official source (Agmarknet, eNAM, your state
> agriculture department, or the scheme's own portal) before acting.

## When to use this skill
- "Aaj mandi bhav kya hai / kahan check karu"
- "Fasal kahan bechu — paas wali mandi ya door wali"
- "PM-Kisan / kisan yojana ka status ya jankari chahiye"
- "Is season me kharcha kitna lagega, hisaab banao"
- "Beej / khaad kab lena sahi rahega" — season planning

## What you need from the user
- Crop, quantity (in quintals), and the farmer's district/state
- The 2–3 mandis realistically reachable, and rough distance to each
- Transport options and their per-quintal or per-trip cost
- Season and crop stage (sowing / growing / ready to sell)

Never ask for or store Aadhaar, bank account, PM-Kisan registration
details or OTPs. Scheme *status* is checked by the farmer on the
official portal with their own details — this skill only explains
where and how, it never takes the details.

## Workflow

### 1. Compare mandis on net price, not headline price
The mandi rate is not what reaches home. What matters:

`Net per quintal = Mandi price − Transport per quintal − (loading / commission if any)`

`Total net = Net per quintal × Quintals`

Check today's prices on Agmarknet (agmarknet.gov.in) or the eNAM
portal for each mandi, for your exact crop and variety — prices
differ by variety and quality (FAQ / medium / superior), so compare
the same grade everywhere.

### 2. Plan the season's kharcha before sowing
One page per crop per season:
- Beej (seed), khaad (fertiliser), dawa (pesticide), mazdoori,
  sinchai (irrigation / diesel / electricity), katai-harvest,
  transport to mandi
- Expected production (quintals) × expected price = expected income
- `Season profit estimate = Expected income − Total kharcha`

Write the estimate before sowing. A crop that shows a loss on paper
in June should not surprise the family in October.

### 3. Sell in parts when the price is moving
If storage is safe and cash needs allow, selling in 2–3 parts
spreads price risk — part at harvest, part later. Never advise
holding the full crop for a "pakka badhega" guess; nobody knows
prices. The decision rule is the farmer's cash need and storage,
not a prediction.

### 4. Find scheme information only from official sources
- **PM-KISAN:** status, instalment and eKYC information on
  pmkisan.gov.in — the farmer logs in with their own details.
- **Mandi prices / eNAM:** agmarknet.gov.in and enam.gov.in.
- **Crop insurance (PMFBY):** pmfby.gov.in and your bank / CSC —
  enrolment windows are season-bound; note the last date at sowing
  time, not at claim time.
- **Kisan Credit Card (KCC):** through the farmer's own bank branch;
  interest subvention rules change — confirm current terms at the
  branch.
- State schemes differ — check your state agriculture department
  site or the nearest Krishi Vibhag office / CSC.

Any "agent" who asks for money or an OTP to "release" a scheme
payment is a fraud. Real scheme money comes to the bank account;
nobody needs your OTP for it.

## Worked example — two mandis, net price decides
Farmer has 20 quintals of produce. Mandi A is near: price ₹2,100 per
quintal, transport ₹40 per quintal. Mandi B is far: price ₹2,180,
transport ₹90 per quintal.

- Mandi A net = (2,100 − 40) × 20 = **₹41,200**
- Mandi B net = (2,180 − 90) × 20 = **₹41,800**
- The far mandi wins by **₹600** despite higher transport — but if
  B's price falls ₹30 by tomorrow, the answer flips. Check prices
  the same morning you load the vehicle, and add any commission or
  loading charge your mandi actually takes.

## Season kharcha template

```
SEASON HISAB — <Crop> — <Kharif/Rabi Year> — <Khet / Gaon>
Beej: ₹<…> | Khaad: ₹<…> | Dawa: ₹<…> | Mazdoori: ₹<…>
Sinchai: ₹<…> | Katai: ₹<…> | Mandi transport: ₹<…>
TOTAL KHARCHA: ₹<…>
Expected: <…> quintal × ₹<…> = ₹<…>
Estimate munafa: ₹<…>
Asli bikri: <…> quintal × ₹<…> = ₹<…> (season ke baad bharo)
```

## Rules & common mistakes
- ❌ Sirf mandi ka rate dekh ke nikal padna — transport aur
  commission ke baad wala net price hi asal hai.
- ❌ Kisi agent ko OTP / bank detail dena "yojana ka paisa
  release" karne ke liye — ye hamesha fraud hai.
- ❌ Poori fasal ek guess pe rok lena ki rate pakka badhega.
- ❌ Kharcha likhe bina season shuru karna — munafa-nuksan ka
  pata kagaz pe pehle chalta hai, mandi me baad me.
- ❌ PMFBY / beema ki last date katai ke time yaad karna —
  enrolment buaai ke season me hota hai.
- ✅ Rate usi subah check karo jis din gaadi load ho.
- ✅ Har scheme ki jankari official portal ya Krishi Vibhag se.
- ✅ Ek season, ek page hisaab — agle saal ka faisla isi se hoga.

## Disclaimer
General information only. Prices, scheme rules and dates change —
verify on the official portal or with your agriculture department
before selling, sowing or applying.
