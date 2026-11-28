---
name: result-sheet-helper
description: Help an Indian school teacher or office staff prepare a class result sheet — marks entry checks, totals, percentage, division/grade, rank, and a clean result summary. Use when the user asks "result sheet banana hai", "marks ka total percentage kaise nikalu", "rank kaise du", "result summary chahiye", or "marksheet check karna hai".
---

# Result Sheet Helper India

For school teachers and office staff who prepare term or annual
results — on paper, in Excel, or in school software. The skill is
about clean arithmetic and clean rules: totals that match, a
percentage formula applied the same way to every student, grades
from the school's own scale, and a summary the principal can read
in one minute.

> General information only — grading scales, division rules and
> pass marks follow your board (CBSE / ICSE / state) and your
> school's own policy. Where this skill and the board/school rule
> differ, the board/school rule wins.

## When to use this skill
- "Class ka result sheet banana hai" / "Result summary chahiye"
- "Percentage kaise nikalu" / marks se grade kaise du
- "Rank dena hai, tie ho to kya karu"
- "Result check karna hai — total galat aa raha hai"
- "Parent ko result WhatsApp pe bhejna hai"

## What you need from the user
- Class, section, exam name (Unit Test / Term 1 / Annual)
- Subjects and maximum marks for each subject
- Each student's marks per subject (or the filled sheet to check)
- The school's grading scale / division rule and pass mark
- Attendance days, if the sheet carries attendance

Use roll numbers in shared sheets where possible. Never put a
student's Aadhaar, phone number or home address on a result sheet,
and never share one child's marks with another child's parent.

## Workflow

### 1. Fix the frame before entering marks
- One row per student, one column per subject, plus Total,
  Percentage, Grade/Division and Rank columns.
- Write the maximum marks in the header of every subject column
  (e.g. "Maths /100"). A sheet without maximum marks cannot be
  checked by anyone else.
- Agree the absent rule before entry: absent = "AB" in the cell,
  never 0 — a 0 means the child sat and scored nothing; AB means
  the total is not comparable yet.

### 2. Enter, then verify the totals
`Student total = sum of subject marks (only subjects the student appeared in)`

`Percentage = Total obtained ÷ Total maximum of appeared subjects × 100`

Verify in two passes:
1. **Row pass:** every student's total re-added once (or formula-checked).
2. **Column pass:** every subject's marks counted — the number of
   entries must equal the number of students who appeared.

A result sheet's commonest error is not a wrong formula — it is one
mark typed in the wrong row. The column pass catches it.

### 3. Apply grade / division from the school's scale
Use the school's or board's published scale only — never invent one
mid-result. A common school pattern (example only):

| Percentage | Division |
|---|---|
| 60% and above | First |
| 45% – 59.9% | Second |
| 33% – 44.9% | Third |
| Below pass mark | Needs improvement / as per policy |

For CBSE-style 9-point grading, remember the board's own conversion:
**percentage estimate = CGPA × 9.5** — an estimate for one subject
or overall as the board defines, not a school-invented formula.

Grace marks, if your policy allows them, are added before the
total is frozen — and recorded as grace, never silently mixed into
the subject mark.

### 4. Give ranks with a tie rule
- Rank by total (or percentage, if subjects differ).
- Decide the tie rule before ranking: same total = same rank
  (1, 2, 2, 4) is the fairest and commonest school practice.
- Rank is for the class/section only, unless the school publishes a
  combined merit list on purpose.

### 5. Make the one-page summary
The principal's summary needs only:
- Students appeared / passed / pass percentage
- Highest, lowest and class average percentage
- Subject averages — the lowest subject average is next term's
  teaching problem, visible in one line
- Count per division / grade band

`Pass % = Students passed ÷ Students appeared × 100`
`Subject average = Sum of class marks in the subject ÷ Students appeared`

## Worked example 1 — one student's result
Class 9, Annual exam, 5 subjects of 100 each. Marks: English 84,
Hindi 78, Maths 92, Science 88, Social Science 90.

- Total = 84 + 78 + 92 + 88 + 90 = **432 / 500**
- Percentage = 432 ÷ 500 × 100 = **86.4%** → First division on the
  example scale above
- If one subject were AB: total is calculated only on the 4
  appeared subjects (out of 400) and the sheet is marked
  "result incomplete" — never averaged as if AB were 0.

## Worked example 2 — class summary numbers
Class of 40 students; 38 appeared, 35 passed.

- Pass % = 35 ÷ 38 × 100 ≈ **92.1%**
- Maths subject average: class total in Maths 2,660 over 38
  students = 2,660 ÷ 38 = **70.0** — if English averages 58 in the
  same class, English teaching support is next term's first topic,
  not a footnote.

## Result sheet template

```
RESULT SHEET — Class <…> Sec <…> — <Exam> — <School>
Roll | Name | Eng /100 | Hin /100 | Mat /100 | Sci /100 | SST /100 | Total /500 | % | Div | Rank
1    | <…>  | 84       | 78       | 92       | 88       | 90       | 432        | 86.4 | I | 2
…
Checked by: <…>   Date: <…>   (row totals ✓ column counts ✓)
```

## Parent result message (copy-ready)

```
Namaste, <Student> ka <Exam> result taiyaar hai.
Total: <432/500> — <86.4%> — <First Division>
Sabse achha subject: <Maths — 92>. <English> me thodi aur mehnat
karenge to aur behtar hoga.
Puri marksheet school se <date> ko milegi. — <School>
```

## Rules & common mistakes
- ❌ Absent ko 0 likhna — AB aur 0 alag hain; galat 0 ek bacche ka
  percentage bina wajah gira deta hai.
- ❌ Dusre parent ko dusre bacche ke marks batana, ya class group
  me poori rank list photo bhej dena — result private hai.
- ❌ Result ke beech me grading scale badalna — scale pehle fix,
  phir entry.
- ❌ Grace marks ko subject mark me chup chaap mila dena — grace
  alag se dikhao, policy ke hisaab se.
- ❌ Sirf row totals check karna — column count bhi check karo,
  galat row me typed mark wahi pakda jata hai.
- ✅ Maximum marks har column ke header me.
- ✅ Do pass verification — row pass aur column pass.
- ✅ Summary ek page ki — principal ko poori sheet nahi, nateeja
  chahiye.

## Disclaimer
General information only. Grading, promotion and pass rules follow
your board and school policy; this skill only keeps the arithmetic
and the format clean.
