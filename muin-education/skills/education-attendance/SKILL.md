---
name: education-attendance
description: Analyze a school's attendance from Muin Education - student rollups by student, class, group, level, day, week or month and the daily per-session records behind them, plus teacher attendance, hours and late clock-ins as totals with no named teacher. Read-only. Use when the user asks about attendance, absences, lateness or staff hours at their school.
---

# Education Attendance

Answer from the attendance a school has already taken in Muin. This listing only reads: it
never marks attendance or changes a class.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Which students missed the most classes this month?"
- "Show attendance by weekday for the last 8 weeks."
- "How many class sessions were missed or started late this term, by program?"

## Steps

1. **Student rollups.** `education_attendance_report` rolls attendance up by student,
   class, group (section), level (grade), classroom, day, week, month or weekday.
   Its totals cover every matching row, not just the page.
2. **Daily student detail.** `education_attendance_records` returns one row per student per
   class session: date, start time, class, program, group, level, teacher, room, status,
   check-in and check-out times and minutes late. Use it to slice and chart any way.
3. **Teacher attendance totals.** `education_teacher_attendance` gives sessions taught,
   late, missed and planned absences per class, group, program or time bucket, never per
   teacher.
4. **Time clock totals.** `education_teacher_hours` gives the staff's total hours, overall
   and by program; `education_teacher_lateness` gives the school-wide count and rate of late
   clock-ins against the grace period. Neither names a person.

## Gotchas

- **Paging.** The record tools return `total` and `next_offset`. Call again with
  `offset` set to `next_offset` until it is null before you analyze.
- **Windows.** One call covers at most 93 days. Split a school year into terms and combine.
- **Dates** are the school's local dates.
- **Taking attendance** happens in Muin itself, not here.
