---
name: education-attendance
description: Analyze a school's student and teacher attendance from Muin Education - rollups by student, class, group, level, teacher, day, week or month, the daily per-session records behind them, and teacher hours and late clock-ins. Read-only. Use when the user asks about attendance, absences, lateness or teacher hours at their school.
---

# Education Attendance

Answer from the attendance a school has already taken in Muin. This listing only reads: it
never marks attendance or changes a class.

## Try first

Offer these when the person has not asked for anything specific yet:

- "Which students missed the most classes this month?"
- "Show attendance by weekday for the last 8 weeks."
- "Which teachers were late or missed a class this term?"

## Steps

1. **Student rollups.** `education_attendance_report` rolls attendance up by student,
   class, group (section), level (grade), classroom, teacher, day, week, month or weekday.
   Its totals cover every matching row, not just the page.
2. **Daily student detail.** `education_attendance_records` returns one row per student per
   class session: date, start time, class, program, group, level, teacher, room, status,
   check-in and check-out times and minutes late. Use it to slice and chart any way.
3. **Teacher rollups.** `education_teacher_attendance` gives sessions taught, late, missed
   and planned absences per teacher, class, group, program or time bucket.
4. **Daily teacher detail.** `education_teacher_attendance_records` returns one row per
   teacher per class session, with clock-in time, minutes late, cover and whether the
   student register was taken.
5. **Time clock.** `education_teacher_hours` gives hours worked per teacher;
   `education_teacher_lateness` gives late clock-ins against the school's grace period.

## Gotchas

- **Paging.** The record tools return `total` and `next_offset`. Call again with
  `offset` set to `next_offset` until it is null before you analyze.
- **Windows.** One call covers at most 93 days. Split a school year into terms and combine.
- **Dates** are the school's local dates.
- **Taking attendance** happens in Muin itself, not here.
