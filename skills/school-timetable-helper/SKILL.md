---
name: school-timetable-helper
description: Help an Indian school build a weekly class timetable — periods per subject, teacher load, lab double-periods, and daily substitution (proxy) planning when teachers are absent. Use when the user asks "school ka timetable banana hai", "periods kaise baantu", "teacher load zyada hai", "proxy period kaun lega", "class timetable banao", or "timetable me clash aa raha hai".
---

# School Timetable Helper India

For Indian school principals, timetable in-charges and class teachers
who build the weekly timetable on paper, in Excel, or in school
software — and then rebuild half of it every morning when teachers
are absent. The method works for primary, secondary and higher
secondary classes, CBSE / ICSE / state board alike: count the periods
first, give every subject its share, respect the hard rules, then
fill the grid.

> General information only — board and state rules on periods,
> subjects and school hours change; follow your board / state
> education department's current norms where they exist, and your
> school management's rules for teacher load.

## When to use this skill
- "Naye session ka timetable banana hai" / "Class 8 ka timetable banao"
- "Subjects ko periods kaise baantu" — weekly period allocation
- "Ek teacher ke periods zyada ho gaye" — teacher load balancing
- "Lab ke liye double period kaise set karu"
- "Aaj 3 teacher absent hain, proxy kaun lega" — daily substitution
- "Do class me ek hi teacher ek hi period me aa gaya" — clash fixing

## What you need from the user
- Classes and sections (e.g. Class 6–10, 2 sections each)
- School days per week (5 or 6) and periods per day (usually 7–9),
  plus period duration and break timings
- Subjects per class and any fixed slots (assembly, lunch, zero period)
- Teacher list: who teaches what, to which classes
- Shared rooms: science lab, computer lab, library, ground — and how
  many classes need them

Never ask for or store students' personal data, Aadhaar, or marks.
A timetable needs classes, subjects, teachers and rooms — nothing
personal.

## Workflow

### 1. Count the periods first
Do the maths before drawing any grid:

`Periods per week (one class) = Days per week × Periods per day`

Example: 6 days × 8 periods = **48 periods a week** for one class.
Every subject's weekly periods must add up to exactly this number —
not 47, not 49. If the sum is short, the grid will have holes; if it
is over, something will clash every single week.

### 2. Give every subject its weekly share
Daily subjects (Maths, languages, Science, Social Science) get the
biggest share; weekly subjects (Art, Library, Value Education) get
1–3. A working split for 48 periods is in Worked Example 1 — adjust
it to your board's norms, but keep the total at 48.

Rules while splitting:
- **Heavy subjects early:** Maths and Science sit best in periods
  2–4, when students are fresh — not in the last period every day.
- **No heavy pair back-to-back daily:** Maths right after Science
  every day tires the class; alternate heavy with lighter subjects.
- **Same subject, different slot:** do not put Maths in period 1 on
  all 6 days. Rotate slots so no subject always gets the sleepy
  first period or the tired last one.
- **After lunch, light first:** the period right after lunch suits
  Art, Library, reading, or a lighter subject — not a Maths test.

### 3. Place the fixed and double periods
- **Lab periods are double:** Science and Computer labs need 2
  continuous periods. Fix the lab doubles first — they are the
  hardest to move later.
- **One class in the lab at a time:** if 10 classes share 1 computer
  lab, the lab itself has only 48 slots a week. Lab doubles for all
  classes must fit inside that — count lab capacity like a teacher's
  load.
- **Games / PE:** not in the period right after lunch, and not in the
  last period on a day when students leave straight after (they will
  skip changing back). Morning or pre-lunch suits most schools.
- **Assembly / zero period / class-teacher period:** fix these on
  the grid before filling subjects, not after.

### 4. Check every teacher's load
For each teacher, add up their periods across all classes:

`Teacher load = periods in Class A + Class B + … (+ lab / remedial duties)`

- Compare every teacher with the school's own cap (many schools keep
  it around 30–36 periods a week — use your management's number, not
  a guessed one).
- One teacher cannot be in two classes in the same period — check
  the grid column by column for every period of the week.
- Keep 2–4 genuinely free periods per teacher per week if possible:
  those free periods are tomorrow's substitution pool.
- A teacher who teaches two sections of the same class is a gift:
  swap their periods between sections to break most clashes.

### 5. Fill the grid, then test it
Fill in this order: fixed slots → lab doubles → heavy subjects →
daily subjects → weekly subjects → free periods. Then test the
finished grid three ways:
1. **Row test:** every class row adds up to 48 with no blank period.
2. **Column test:** in every period, no teacher and no lab/room
   appears twice.
3. **Human test:** no class gets 3 heavy subjects in a row; no
   teacher gets 6 periods in a row without a break.

### 6. Daily substitution (proxy) — the morning job
When teachers are absent:
1. List the absent teachers and their periods for the day —
   e.g. 3 teachers × 5 periods = **15 periods to cover**.
2. First pool: teachers who are free in that exact period (from the
   master grid). Never pull a teacher out of their own class.
3. Second pool: split a double period, use library / supervised
   study, or let the class teacher take their own class.
4. Fairness rule: keep a simple weekly proxy count per teacher, so
   the same 2 teachers do not take every proxy. Rotate.
5. Write the day's substitution on one slip / one message before the
   first bell — a proxy decided in the corridor reaches nobody.

## Worked example 1 — Class 8 weekly split (48 periods)
6 days × 8 periods = 48. One working split:

| Subject | Periods/week |
|---|---|
| Maths | 8 |
| English | 7 |
| Science | 7 |
| Hindi | 6 |
| Social Science | 6 |
| Sanskrit / third language | 4 |
| Games / PE | 3 |
| Computer | 2 |
| Art | 2 |
| Library | 1 |
| Value Education | 1 |
| Club / remedial | 1 |
| **Total** | **48** ✓ |

Computer 2 = one double lab period. Science 7 includes one double
lab period (2) + 5 theory periods.

## Worked example 2 — one Maths teacher's load
Teacher teaches Maths to Class 8 (8 periods), Class 9 (8) and
Class 10 (8), plus 2 remedial periods:

- Load = 8 + 8 + 8 + 2 = **26 periods a week**
- If the school's cap is 30, she has 4 periods of headroom — she is
  first in the proxy pool on days a Maths colleague is absent.
- If a fourth class is added (8 more), load becomes 34 — over the
  cap. The fix is not "adjust karo": it is one class to another
  teacher, or fewer remedial periods.

## Worked example 3 — lab capacity check
One computer lab, 10 classes (Class 6–10 × 2 sections), each class
needs one double (2 periods) a week:

- Lab periods needed = 10 classes × 2 = **20 periods a week**
- Lab capacity = 48 periods a week → 20 of 48 used, fits easily ✓
- But if every class needed **two** doubles (4 periods): 10 × 4 = 40
  of 48 — still fits, yet leaves almost no room for extra practicals
  or exam-week use. That is the moment to timetable the lab
  separately and strictly, not first-come-first-served.

## Weekly grid template

```
CLASS <…> — SECTION <…> — Class Teacher: <…>
Period:    1      2      3      4    | LUNCH |   5      6      7      8
Monday:  <Sub>  <Sub>  <Sub>  <Sub>  |       | <Sub>  <Sub>  <Sub>  <Sub>
Tuesday:   …      …      …      …    |       |   …      …      …      …
… (one row per school day)
Weekly check: Maths <…> ✓ | English <…> ✓ | Lab doubles placed ✓ | Total 48 ✓
```

## Daily substitution slip template

```
SUBSTITUTION — <Date> — Absent: <Teacher 1>, <Teacher 2>, <Teacher 3>
Period | Class | Subject | Proxy teacher
1      | 8-B   | Maths   | <Name — free in P1>
3      | 9-A   | Science | <Name — free in P3>
…
Proxy count this week: <Name — 2>, <Name — 1>, <Name — 3> (rotate fairly)
```

## Rules & common mistakes
- ❌ Filling the grid before counting periods — a split that adds
  to 47 or 49 clashes all year.
- ❌ Maths / Science in the last period every day — the class is
  tired, the subject suffers, the teacher knows it.
- ❌ Forgetting the lab is a shared room — 10 classes cannot all
  have Computer in period 3.
- ❌ One teacher in two classes in the same period — check column
  by column, not class by class.
- ❌ The same 2 teachers taking every proxy — keep a weekly proxy
  count and rotate, or the timetable in-charge gets daily complaints.
- ❌ No free periods kept for anyone — then every absence becomes a
  crisis instead of a 10-minute job.
- ✅ Fixed slots and lab doubles first, subjects after.
- ✅ Rotate subject slots across the week — no subject owns the
  first or last period forever.
- ✅ Test the finished grid three ways: row total, column clash,
  human fatigue.
- ✅ Keep last year's grid as the starting point — change what did
  not work instead of rebuilding from zero.

## Disclaimer
General information only. Period norms, subject requirements and
school-hour rules follow your board (CBSE / ICSE / state) and state
education department — where this skill and an official norm differ,
the official norm wins.
