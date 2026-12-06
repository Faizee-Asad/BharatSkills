# BharatSkills 🇮🇳

**India-first AI agent skills for Claude Code, Codex, Cursor and other Agent Skills-compatible tools.**

A drop-in skill bundle that teaches your AI assistant how work actually happens in India — GST invoices, UPI payments, WhatsApp Business conversations, school fees, Hindi typing, Indian exams, PF/ESI payroll, and government paperwork.

> Most agent skill libraries are built for the US: US tax, US payroll, US invoices.
> An audit of ~84,700 community agent skills found **zero native Hindi skills**.
> BharatSkills fills that gap — built in India, for India, open to everyone.

![BharatSkills demo — GST invoice and UPI payment reminder skills in action](demo.gif)

## Why this exists

- Anthropic's official Small Business plugin covers US workflows (US tax prep, US payroll) — it has no GST, no UPI, no WhatsApp Business, no DPDP.
- Global tool/skill collections have no Kruti Dev, no GATE/SSC workflows, no Indian school workflows.
- Indian SMBs, freelancers, teachers, CAs and students deserve AI skills written for *their* reality — in English, Hinglish and Hindi.

## What's inside (v0.1.0)

| Category | Skill | What it does |
|---|---|---|
| Business & Finance | `gst-invoice-helper` | GST invoice structure, CGST/SGST vs IGST logic, HSN/SAC summary, common mistakes |
| Business & Finance | `upi-payment-followup` | Polite-to-firm UPI payment reminders in English / Hinglish / Hindi |
| Business & Finance | `salary-slip-india` | Indian salary slip format — PF/ESI/Professional Tax deductions, paid-days/LOP calculation, worked examples |
| Business & Finance | `loan-emi-helper` | Loan & EMI maths in simple language — reducing vs flat rate, bank vs NBFC total cost, prepayment rules |
| Business & Finance | `shopkeeper-ledger` | Daily sales & udhaar ledger for small shops — cash/UPI/credit columns, closing cash tally, udhaar ageing |
| Business & Finance | `dpdp-basics` | DPDP Act privacy basics for small businesses — consent & notice, retention & deletion, children's data, breach plan |
| Business & Finance | `income-tax-basics-india` | Income tax basics — old vs new regime, 80C/80D, Form 16, AIS/26AS, which ITR form fits |
| Business & Finance | `sip-investment-basics` | Mutual fund SIP basics for first-time investors — compounding illustrations, step-up SIP, common mistakes |
| Business & Finance | `gst-registration-helper` | GST registration explained — who must register, turnover thresholds, composition scheme, documents and portal steps |
| Business & Communication | `whatsapp-business-writer` | WhatsApp replies, offers, order updates and follow-ups the way Indian customers actually chat |
| Business & Communication | `festival-offer-planner` | Festival offers and campaigns for Indian shops — Diwali, Eid, Rakhi, Onam — timeline, honest offers, ready messages |
| Business & Communication | `hinglish-content-writer` | Hinglish ad & social copy for Indian businesses — WhatsApp status, Instagram captions, X posts, Google Business posts |
| Business & Communication | `local-shop-online-helper` | Get a local shop found online — Google Business Profile, WhatsApp catalogue, photos and honest reviews |
| Education | `school-fee-reminder` | Respectful fee reminders for parents — English / Hindi / Marathi templates, receipt follow-ups |
| Education | `school-admission-helper` | Admission enquiries, parent replies, document checklists and follow-ups for schools |
| Education | `exam-planner-india` | GATE/SSC/UPSC study planning — days-and-hours maths, syllabus weight split, mock analysis, revision cycles |
| Education | `school-timetable-helper` | Weekly school timetable building — subject period split, teacher load, lab doubles, daily proxy planning |
| Education | `result-sheet-helper` | Class result sheets — marks checks, totals, percentage, division/grade, rank and a one-page summary |
| Education | `scholarship-finder-india` | Find and apply for scholarships — NSP and state portals, document set, deadline discipline |
| College & Research | `thesis-synopsis-helper` | Write a PhD/MPhil synopsis — standard sections, research gap, objectives, methodology and your university's format |
| College & Research | `thesis-writer-helper` | Structure and finish a thesis — front matter, chapter skeleton, submission path to Shodhganga |
| College & Research | `research-paper-helper` | Write a research paper — IMRaD structure, abstract, IEEE vs APA references, choosing a genuine journal |
| College & Research | `plagiarism-citation-helper` | Plagiarism explained — UGC similarity levels, exclusions, paraphrase and citation done honestly |
| College & Research | `final-year-project-helper` | Final-year project done well — project synopsis, report chapters, testing and viva preparation |
| Education | `hindi-typing-helper` | Kruti Dev ↔ Unicode conversion workflow, font/layout choices, government typing-exam preparation |
| Career & Jobs | `resume-fresher-india` | Fresher resume for Naukri/LinkedIn/Internshala — structure, objective, projects, ATS-friendly format |
| Career & Jobs | `freelancer-proposal-india` | Client proposals & quotations for Indian freelancers — scope, milestones, advance and UPI payment terms |
| Career & Jobs | `epf-uan-helper` | EPF and UAN explained — activation, KYC, passbook, transfer vs withdrawal, claim form routes |
| Everyday India | `marriage-biodata-maker` | Marriage biodata formats — traditional, Muslim and modern short formats in Hindi/English |
| Everyday India | `traffic-challan-helper` | Check, pay or contest a traffic e-challan safely — official Parivahan portal only, fake-SMS scam protection |
| Everyday India | `govt-form-helper` | Fill the right government form the first time — PAN (49A), Aadhaar update, voter ID (6/8), driving licence, passport |
| Everyday India | `wedding-planner-india` | Indian wedding planning — functions, guest counts, budget split, vendor order, countdown checklist |
| Everyday India | `farmer-helper-india` | Farmer planning — mandi prices net of transport, season kharcha, official scheme information |
| Everyday India | `rent-agreement-helper` | Read a house rent agreement — clauses to check, deposit and refund, notice period, stamp basics |
| Everyday India | `train-journey-planner-india` | Plan a train journey — train/class choice, PNR status (WL/RAC/CNF), tatkal, journey-day checklist |

**Coming soon (help wanted — see [CONTRIBUTING.md](CONTRIBUTING.md)):**
`exam-planner-india` · `freelancer-proposal-india` · `dpdp-basics` · `shopkeeper-ledger` · `govt-form-helper` · `hinglish-content-writer` · and 12+ more listed as good-first-issues.

Full searchable catalog → [docs/skills.md](docs/skills.md)

## Install

### Claude Code (plugin marketplace)
```
/plugin marketplace add Faizee-Asad/BharatSkills
```

### Manual (any agent that supports Agent Skills)
Copy any skill folder into your skills directory:

```bash
git clone https://github.com/Faizee-Asad/BharatSkills.git
cp -r BharatSkills/skills/gst-invoice-helper ~/.claude/skills/
cp -r BharatSkills/skills/upi-payment-followup ~/.claude/skills/
```

Then just ask naturally — *"GST invoice banana hai, inter-state sale hai"* or *"client ko UPI payment ka polite reminder bhejo"* — the right skill loads automatically.

## How a skill works

Each skill is one folder with one `SKILL.md` file — plain Markdown, no code required.
That means **anyone can contribute**: a teacher can add a school workflow, a CA can add a GST workflow, a shopkeeper can add a ledger format. If you can write steps in simple language, you can ship a skill.

## Contributing

We *want* your skill. See [CONTRIBUTING.md](CONTRIBUTING.md) for:
- The **HIGH-priority missing skills list** (pick one, it's a ready-made first PR)
- A copy-paste skill template
- Simple rules: no personal data, no fake/incorrect legal or tax claims, mark anything you are unsure about

New contributors: look for issues labelled `good first issue`.

## Principles

1. **India-first, not India-only** — every skill explains the Indian context so any user (or AI) can follow it.
2. **Privacy first** — skills must never ask for or store Aadhaar numbers, PAN, bank passwords, OTPs or any personal identifiers.
3. **Honest limits** — tax/legal skills carry a clear disclaimer: general information only, consult a CA/CS/lawyer for your specific case.
4. **Language is a feature** — English, Hinglish and Hindi examples are welcome. A skill that a Malegaon shopkeeper can use beats one only a Bangalore startup can.

## Contributors ❤️

Thanks to all the amazing people who have contributed to BharatSkills — every skill, fix and translation makes this library better for everyone. 🙏

<a href="https://github.com/Faizee-Asad/BharatSkills/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Faizee-Asad/BharatSkills" alt="BharatSkills contributors" />
</a>

Want to see your photo here? Pick any issue labelled `good first issue` and send a PR — you are welcome here.

## Maintainer

Built and maintained by **Asad Faizee** ([@Faizee-Asad](https://github.com/Faizee-Asad)) — Noor Infotech, Malegaon, Maharashtra.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, ship it.

---

⭐ If this helps you, star the repo — it helps other Indian builders find it.
