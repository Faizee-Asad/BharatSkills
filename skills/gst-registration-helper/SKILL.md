---
name: gst-registration-helper
description: Help an Indian business owner understand GST registration — who must register, turnover thresholds, composition scheme, documents needed and the application steps on the GST portal. Use when the user asks "GST registration karna padega kya", "GST number kaise milega", "composition scheme kya hai", "turnover kitna ho to GST lagta hai", or "GST registration ke liye kya document chahiye".
---

# GST Registration Helper India

For a shopkeeper, freelancer, service provider or small manufacturer
wondering whether GST registration applies to them and how the
process actually runs. This skill explains the decision first
(must I register?), the scheme choice second (regular or
composition), and only then the portal steps and documents — in
that order, because most mistakes are decision mistakes, not form
mistakes.

> General information only — not tax or legal advice. Thresholds,
> rates and rules are set by the GST Council and change; verify the
> current position on gst.gov.in or with a CA before applying or
> deciding not to register. This skill pairs with
> `gst-invoice-helper` (for billing after registration).

## When to use this skill
- "Meri dukaan ka turnover itna hai — GST lagega kya"
- "GST number lene ka process kya hai"
- "Composition scheme mere liye sahi hai kya"
- "Online / dusre state me bechna hai — registration chahiye?"
- "Registration ke baad kya-kya karna padta hai" (returns, invoice)

## What you need from the user
- What they sell: goods, services, or both — and roughly the
  yearly turnover (expected, if new)
- Where they sell: own state only, other states, or online
  marketplaces
- Business type: proprietorship, partnership, company, etc.
- Whether any customer or marketplace is *asking* them for a GSTIN

Never ask for or store PAN, Aadhaar, bank account, portal password
or OTP. The application is filed on gst.gov.in by the owner (or
their CA) — this skill only prepares the decision and the document
list; documents are listed by *type*, never collected here.

## Step 1 — Must you register? The threshold test
Registration becomes mandatory when **aggregate turnover** (all
sales, across all branches/PAN) crosses the threshold in a
financial year. The long-standing general thresholds are:

- **Goods: ₹40 lakh** a year
- **Services: ₹20 lakh** a year

Some special-category states have lower limits, and the figures
are Council decisions that can change — confirm yours on gst.gov.in.

**Turnover is not the only trigger.** Registration is also
mandatory (regardless of turnover) in cases like:
- Selling goods/services **across state lines** (inter-state supply)
- Selling through **e-commerce marketplaces** that collect tax at
  source
- Casual taxable persons and certain other listed cases

If any trigger applies, the threshold does not save you.

## Step 2 — Regular or composition?
- **Regular registration:** charge GST on sales, claim input tax
  credit (ITC) on purchases, file the regular returns (GSTR-1 and
  GSTR-3B are the core two). Right when your buyers are businesses
  who want ITC, or you sell inter-state / online.
- **Composition scheme:** for smaller businesses (turnover up to
  ₹1.5 crore for goods in most states; a lower limit for services —
  verify current limits) — pay tax at a low fixed rate on turnover,
  file simpler returns, but **no ITC and no GST charged on your
  invoice** (you issue a bill of supply), and inter-state / marketplace
  selling is generally not allowed under composition.
Choose by who your customer is, not only by the rate: a composition
dealer cannot give business customers the ITC they expect.

## Step 3 — Documents (by type) and the application
Keep these ready before opening the portal — most delays are a
missing or mismatched document:
- PAN of the business / proprietor
- Aadhaar of the proprietor / partners / directors
- Photograph of the proprietor / authorised signatory
- Proof of the principal place of business: electricity bill /
  property papers / rent agreement + NOC if rented — the address
  must match across documents
- Bank statement or cancelled cheque of the business account
- Digital signature (DSC) where your business type requires it

Application flow on gst.gov.in (general shape — screens change):
1. New Registration → Part A: business details + PAN, mobile and
   email verified by OTP (the applicant's own OTP, on the portal).
2. You receive a **TRN** (temporary reference number).
3. Part B: full details, documents upload, authorised signatory.
4. Submit → you receive an **ARN** to track status.
5. An officer may ask a clarification — reply inside the portal
   within the given time; silence reads as abandonment.
6. On approval, the **GSTIN** and registration certificate are
   issued on the portal.

## Worked examples — the decision in numbers
**Example 1 — goods shop, own state only:** monthly sales ₹3.2 lakh
→ yearly = 3.2 × 12 = **₹38.4 lakh**, below the ₹40 lakh goods
threshold, no inter-state or marketplace selling → registration
not mandatory on turnover alone. Voluntary registration is allowed,
but it brings full return-filing duties — take it only if customers
or growth make it worth it.

**Example 2 — services freelancer:** monthly billing ₹1.8 lakh →
yearly = 1.8 × 12 = **₹21.6 lakh**, above the ₹20 lakh services
threshold → registration is mandatory, even if every client is in
the same state. (If the same freelancer starts selling through a
marketplace, the marketplace trigger applies too.)

## After registration — the standing duties
- Put the GSTIN on invoices and follow the invoice rules
  (`gst-invoice-helper` covers the format and tax split).
- File returns on time even for a nil month — late fees and
  interest are automatic, and a blocked e-way / e-invoice facility
  follows repeated default.
- Keep registration details current: address, bank, or signatory
  changes go through amendment on the portal.
- Display the GSTIN at the business premises as the rules require.

## Rules & common mistakes
- ❌ "Turnover kam hai" bol ke inter-state / marketplace bechna —
  threshold wahan kaam hi nahi karta.
- ❌ Composition le ke business customers ko GST invoice ki ummeed
  dena — composition me ITC milta hi nahi.
- ❌ Rent agreement aur bijli bill pe alag-alag address — officer
  query ki sabse common wajah.
- ❌ Voluntary registration le ke returns bhool jana — registration
  ka matlab hai har mahine ki filing, chahe sale ho ya na ho.
- ❌ Kisi agent ko portal OTP / login dena — application apne ya
  apne CA ke haath se hoti hai.
- ✅ Pehle trigger test, phir scheme choice, phir form.
- ✅ Documents pehle din se ek jaise naam/address wale rakho.
- ✅ ARN note karke status track karo; officer query ka jawab
  time pe, portal ke andar.

## Disclaimer
General information only — not tax or legal advice. GST thresholds,
composition limits and procedures change with Council decisions;
gst.gov.in and a qualified CA are the final source for your case.
