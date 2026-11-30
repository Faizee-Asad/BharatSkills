---
name: final-year-project-helper
description: Help an engineering, BCA or MCA student in India with a final-year project — project synopsis, report chapters, diagrams, testing and viva preparation. Use when the user asks "final year project ka synopsis banana hai", "project report ka format kya hai", "project ke chapters kya hote hain", "viva me kya puchte hain", or "mini project report kaise likhu".
---

# Final Year Project Helper India

For BE/BTech, BCA, MCA and diploma students whose project is
judged by three things: a synopsis that gets approved, a report
that follows the department's format, and a viva where they can
explain what they built. This skill covers all three — the common
Indian format, what each chapter must actually contain, and how
to prepare for the questions examiners really ask.

> General information only. Your department's project format,
> page limits and deadlines override this skill — many departments
> issue their own template (some universities specify everything
> down to fonts and margins). Get that template first; use this
> skill for the content inside it.

## When to use this skill
- "Project ka topic / synopsis approve karwana hai"
- "Report ke chapters aur unme kya likhte hain"
- "Literature survey kaise likhte hain project me"
- "DFD / UML diagram kahan aata hai"
- "Viva me kya puchega, taiyari kaise karu"
- "Mini project aur major project me farak kya hai"

## What you need from the user
- Course (BE/BTech/BCA/MCA), branch, and the department's format
  or template if issued
- Project title, team size, and the guide's specific instructions
- What is being built: the problem, the modules, the tech stack
- Stage: synopsis, mid-review, report writing, or viva week

Never ask for or store college portal passwords, enrolment
credentials or OTPs. Planning needs the project details, never
logins.

## Part 1 — The project synopsis (before you build)
Most departments want a short synopsis (commonly 2–5 pages)
approved before work begins. It contains:
- **Title** — what the system is and for whom, in one line.
- **Problem statement** — the current pain, in 4–6 lines. Not
  "there is no system" — what exactly goes wrong today.
- **Objectives** — 3–5, measurable ("reduce X", "automate Y").
- **Existing system vs proposed system** — a short honest
  comparison; the gap between them is your project's reason.
- **Modules** — the system broken into named parts (login,
  dashboard, reports…), one line each.
- **Tech stack and requirements** — languages, framework,
  database, hardware/software needs.
- **Timeline** — phases by month/week (analysis, design, coding,
  testing, documentation). A small Gantt-style table works.
Your synopsis becomes the raw material of report Chapters 1–2 —
write it like you will reuse it, because you will.

## Part 2 — The report (the common chapter pattern)
Reports typically run about 50–100 pages for a major project
(30–50 for a mini project), front matter in roman numerals:
title page, certificate, candidate's declaration, abstract,
acknowledgements, table of contents, list of figures/tables.
1. **Introduction** — background, problem statement, objectives,
   scope, and how the report is organised.
2. **Literature survey / system study** — existing systems and
   papers, compared in a table (feature / limitation), ending at
   the gap your project fills.
3. **System analysis & design** — requirements (functional and
   non-functional), feasibility, and the diagrams: architecture,
   DFD levels, ER diagram, UML where your department expects it.
   Every diagram gets a paragraph explaining it.
4. **Implementation** — module by module: what it does, key
   logic/algorithms, important code *snippets* (not the whole
   codebase — full code belongs in the appendix or repository),
   and screenshots of the working system.
5. **Testing** — test plan and test cases in a table (input,
   expected output, actual result, pass/fail): unit, integration
   and validation cases, including the ones that failed first.
6. **Results & discussion** — what the system achieves against
   the objectives, with honest limitations.
7. **Conclusion & future scope** — objectives closed one by one;
   future scope that is real (not "AI will be added" filler).
Then **References** (IEEE format is the common choice in CS/IT
departments; some departments use APA — follow yours) and
**Appendices**.
**Abstract:** 150–300 words — problem, what you built, how, and
the result. Written *last*, like every abstract everywhere.

Write chapters as you build: design chapter right after design,
implementation while coding, testing as you test. Students who
write the report in the final week produce a report about a
project that exists mostly in the report.

## Part 3 — The viva (where marks are actually decided)
Examiners test ownership, not memory. Prepare for:
- "Apne project ko 2 minute me samjhao" — problem, solution,
  your role, one result. Practise this aloud, timed.
- Why this tech stack? Why this database/table design? — every
  choice in the report needs a one-line reason.
- "Ye module tumne banaya — iska code/flow samjhao" — walk any
  module from input to output without the report open.
- Limitations and future scope — answer honestly; examiners
  reward a student who knows the edges of their own system.
- Demo discipline: keep the system running and ready *before*
  the viva starts, with test data loaded and a backup (screenshots
  / a recorded run) if the live demo fails.
Team projects: every member must be able to explain the *whole*
system at overview level, not only "their" module.

## Worked example — literature survey table that earns its pages
| System / Paper | What it does | Limitation |
|---|---|---|
| Existing portal A | Online fee payment | No receipts on WhatsApp; parents visit office |
| Paper B (2023) | SMS-based reminders | SMS cost per message; no payment link |
| **Proposed system** | Fee payment + WhatsApp receipt + reminder with link | — (fills both gaps) |
Three honest rows teach the examiner your gap faster than six
pages of summaries — and your introduction can point straight at
the last row.

## Rules & common mistakes
- ❌ Report aakhri hafte me shuru karna — chapter build ke saath
  bante hain.
- ❌ Pura code chapter 4 me chipka dena — snippets report me,
  pura code appendix/repo me.
- ❌ Diagram bana ke samjhana hi nahi — har diagram ke neeche
  uski kahani ek paragraph me.
- ❌ Ready-made project kharid ke viva me fasna — examiner pehla
  sawal hi ownership pe puchta hai.
- ❌ Abstract pehle likhna aur objectives se match na hona.
- ✅ Department ka template pehle din le lo.
- ✅ Test cases me failed wale bhi dikhao — asal testing wahi hai.
- ✅ Viva se pehle 2-minute wali pitch zor se bol ke practice.

## Disclaimer
General information only. Formats, page limits and evaluation
schemes are set by your university and department — their template
and your guide's instructions are final.
