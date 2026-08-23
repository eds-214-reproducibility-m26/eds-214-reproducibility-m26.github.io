# To-do: update site from 2025 → 2026

## ⚠️ Confirm first
Course was Mon Aug 25 – Fri Aug 29 in **2025**. In **2026**, Aug 25–29 falls Tue–Sat (not Mon–Fri) — [confirmed via `date`]. Need the instructor-confirmed 2026 course dates before doing a find/replace. Likely candidate: **Mon Aug 24 – Fri Aug 28, 2026**, but confirm against the actual syllabus/schedule before editing.

## Course day pages — `description:` front matter
Update the date in the YAML front matter (line 4 of each):
- [ ] [course-materials/day1.qmd](course-materials/day1.qmd#L4) — "Monday August 25^th^, 2025"
- [ ] [course-materials/day2.qmd](course-materials/day2.qmd#L4) — "Tuesday August 26^th^, 2025"
- [ ] [course-materials/day3.qmd](course-materials/day3.qmd#L4) — "Wednesday August 27^th^, 2025"
- [ ] [course-materials/day4.qmd](course-materials/day4.qmd#L4) — "Thursday August 28^th^, 2025"
- [ ] [course-materials/day5.qmd](course-materials/day5.qmd#L4) — "Friday August 29^th^, 2025"

## Interactive session pages — `description:` front matter
- [ ] [course-materials/interactive/interactive-day1am.qmd](course-materials/interactive/interactive-day1am.qmd#L4)
- [ ] [course-materials/interactive/interactive-day1pm.qmd](course-materials/interactive/interactive-day1pm.qmd#L4)
- [ ] [course-materials/interactive/interactive-day2am.qmd](course-materials/interactive/interactive-day2am.qmd#L4)
- [ ] [course-materials/interactive/interactive-day2pm.qmd](course-materials/interactive/interactive-day2pm.qmd#L4)
- [ ] [course-materials/interactive/interactive-day3am.qmd](course-materials/interactive/interactive-day3am.qmd#L4)
- [ ] [course-materials/interactive/interactive-day3pm.qmd](course-materials/interactive/interactive-day3pm.qmd#L4)
- [ ] [course-materials/interactive/interactive-day4am.qmd](course-materials/interactive/interactive-day4am.qmd#L4)

## Lecture slides — subtitle date on slide 1
- [ ] [course-materials/lecture-slides/lecture-day1am-slides.qmd:20](course-materials/lecture-slides/lecture-day1am-slides.qmd#L20)
- [ ] [course-materials/lecture-slides/lecture-day1pm-slides.qmd:20](course-materials/lecture-slides/lecture-day1pm-slides.qmd#L20)
- [ ] [course-materials/lecture-slides/lecture-day2am-slides.qmd:20](course-materials/lecture-slides/lecture-day2am-slides.qmd#L20)
- [ ] [course-materials/lecture-slides/lecture-day2pm-slides.qmd:20](course-materials/lecture-slides/lecture-day2pm-slides.qmd#L20)
- [ ] [course-materials/lecture-slides/lecture-day3am-slides.qmd:21](course-materials/lecture-slides/lecture-day3am-slides.qmd#L21)
- [ ] [course-materials/lecture-slides/lecture-day3am-problemsolving-slides.qmd:21](course-materials/lecture-slides/lecture-day3am-problemsolving-slides.qmd#L21)
- [ ] [course-materials/lecture-slides/lecture-day3pm-slides.qmd:20](course-materials/lecture-slides/lecture-day3pm-slides.qmd#L20)
- [ ] [course-materials/lecture-slides/lecture-slides-template.qmd:20](course-materials/lecture-slides/lecture-slides-template.qmd#L20) — says "Week 1 | January 6th, 2025"; this is the boilerplate template new slides get copied from, so update it too (and double-check "January" is even the right month for this course)

## Homepage
- [ ] [index.qmd:4](index.qmd#L4) — `description: "Summer 2025"` → `"Summer 2026"`

## Lab front matter
- [ ] [course-materials/labs/lab1.1.qmd:5](course-materials/labs/lab1.1.qmd#L5) — `date: 2025-01-06`. Confirm whether this should become the actual 2026 posting date or is a placeholder date pattern that's supposed to stay as-is.

## Navbar day labels (`_quarto.yml`)
- [ ] [_quarto.yml](_quarto.yml) — "day 1 (8/25)" through "day 5 (8/29)" under `website.navbar.right` course-materials menu use hardcoded month/day. Update once 2026 dates are confirmed (see note at top).

## Not changing
- [ ] [course-materials/references.bib:86](course-materials/references.bib#L86) — `urldate = {2025-07-24}` is a citation access-date record, not a course date. Leave as-is.
- [ ] `docs/**` (rendered HTML, `search.json`) — build output. Don't hand-edit; regenerate with `quarto render` after the `.qmd`/`_quarto.yml` source edits above are done.
- [ ] Syllabus (Google Doc, linked from `_quarto.yml`) and Bren course page — external, update separately if needed.

## Last step
- [ ] Re-render the site (`quarto render`) so `docs/` picks up all the above changes, then commit.
