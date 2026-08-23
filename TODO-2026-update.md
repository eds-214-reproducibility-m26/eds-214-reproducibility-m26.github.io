# To-do: update site from 2025 → 2026

## Confirmed 2026 dates
Course runs Mon–Fri: **Aug 24–28, 2026** (was Aug 25–29, 2025).

## Course day pages — `description:` front matter
Update the date in the YAML front matter (line 4 of each):
- [ ] [course-materials/day1.qmd](course-materials/day1.qmd#L4) — "Monday August 25^th^, 2025" → "Monday August 24^th^, 2026"
- [ ] [course-materials/day2.qmd](course-materials/day2.qmd#L4) — "Tuesday August 26^th^, 2025" → "Tuesday August 25^th^, 2026"
- [ ] [course-materials/day3.qmd](course-materials/day3.qmd#L4) — "Wednesday August 27^th^, 2025" → "Wednesday August 26^th^, 2026"
- [ ] [course-materials/day4.qmd](course-materials/day4.qmd#L4) — "Thursday August 28^th^, 2025" → "Thursday August 27^th^, 2026"
- [ ] [course-materials/day5.qmd](course-materials/day5.qmd#L4) — "Friday August 29^th^, 2025" → "Friday August 28^th^, 2026"

## Interactive session pages — `description:` front matter
- [ ] [course-materials/interactive/interactive-day1am.qmd](course-materials/interactive/interactive-day1am.qmd#L4) — → "Monday August 24^th^, 2026"
- [ ] [course-materials/interactive/interactive-day1pm.qmd](course-materials/interactive/interactive-day1pm.qmd#L4) — → "Monday August 24^th^, 2026"
- [ ] [course-materials/interactive/interactive-day2am.qmd](course-materials/interactive/interactive-day2am.qmd#L4) — → "Tuesday August 25^th^, 2026"
- [ ] [course-materials/interactive/interactive-day2pm.qmd](course-materials/interactive/interactive-day2pm.qmd#L4) — → "Tuesday August 25^th^, 2026"
- [ ] [course-materials/interactive/interactive-day3am.qmd](course-materials/interactive/interactive-day3am.qmd#L4) — → "Wednesday August 26^th^, 2026"
- [ ] [course-materials/interactive/interactive-day3pm.qmd](course-materials/interactive/interactive-day3pm.qmd#L4) — → "Wednesday August 26^th^, 2026"
- [ ] [course-materials/interactive/interactive-day4am.qmd](course-materials/interactive/interactive-day4am.qmd#L4) — → "Thursday August 27^th^, 2026"

## Lecture slides — subtitle date on slide 1
- [ ] [course-materials/lecture-slides/lecture-day1am-slides.qmd:20](course-materials/lecture-slides/lecture-day1am-slides.qmd#L20) — → "Day 1 Morning \| August 24^th^, 2026"
- [ ] [course-materials/lecture-slides/lecture-day1pm-slides.qmd:20](course-materials/lecture-slides/lecture-day1pm-slides.qmd#L20) — → "Day 1 Afternoon \| August 24^th^, 2026"
- [ ] [course-materials/lecture-slides/lecture-day2am-slides.qmd:20](course-materials/lecture-slides/lecture-day2am-slides.qmd#L20) — → "Day 2 Morning \| August 25^th^, 2026"
- [ ] [course-materials/lecture-slides/lecture-day2pm-slides.qmd:20](course-materials/lecture-slides/lecture-day2pm-slides.qmd#L20) — → "Day 2 Afternoon \| August 25^th^, 2026"
- [ ] [course-materials/lecture-slides/lecture-day3am-slides.qmd:21](course-materials/lecture-slides/lecture-day3am-slides.qmd#L21) — → "Day 3 Morning \| August 26^th^, 2026"
- [ ] [course-materials/lecture-slides/lecture-day3am-problemsolving-slides.qmd:21](course-materials/lecture-slides/lecture-day3am-problemsolving-slides.qmd#L21) — → "Day 3 Morning \| August 26^th^, 2026"
- [ ] [course-materials/lecture-slides/lecture-day3pm-slides.qmd:20](course-materials/lecture-slides/lecture-day3pm-slides.qmd#L20) — → "Day 3 Afternoon \| August 26^th^, 2026"
- [ ] [course-materials/lecture-slides/lecture-slides-template.qmd:20](course-materials/lecture-slides/lecture-slides-template.qmd#L20) — says "Week 1 | January 6th, 2025"; this is the boilerplate template new slides get copied from, so update it too (and double-check "January" is even the right month for this course)

## Homepage
- [ ] [index.qmd:4](index.qmd#L4) — `description: "Summer 2025"` → `"Summer 2026"`

## Lab front matter
- [ ] [course-materials/labs/lab1.1.qmd:5](course-materials/labs/lab1.1.qmd#L5) — `date: 2025-01-06`. Confirm whether this should become the actual 2026 posting date or is a placeholder date pattern that's supposed to stay as-is.

## Navbar day labels (`_quarto.yml`)
- [ ] [_quarto.yml](_quarto.yml) — "day 1 (8/25)" → "day 1 (8/24)", "day 2 (8/26)" → "day 2 (8/25)", "day 3 (8/27)" → "day 3 (8/26)", "day 4 (8/28)" → "day 4 (8/27)", "day 5 (8/29)" → "day 5 (8/28)" under `website.navbar.right` course-materials menu.

## Not changing
- [ ] [course-materials/references.bib:86](course-materials/references.bib#L86) — `urldate = {2025-07-24}` is a citation access-date record, not a course date. Leave as-is.
- [ ] `docs/**` (rendered HTML, `search.json`) — build output. Don't hand-edit; regenerate with `quarto render` after the `.qmd`/`_quarto.yml` source edits above are done.
- [ ] Syllabus (Google Doc, linked from `_quarto.yml`) and Bren course page — external, update separately if needed.

## Last step
- [ ] Re-render the site (`quarto render`) so `docs/` picks up all the above changes, then commit.

---

## GitHub issue

Title: `Update site content from 2025 → 2026`

```markdown
## Summary
The site still has 2025 dates hardcoded throughout course pages, interactive sessions, lecture slides, and the homepage. These need to be updated for the 2026 offering of the course.

## Course day pages — `description:` front matter
Update the date in the YAML front matter (line 4 of each):
- [ ] `course-materials/day1.qmd` — "Monday August 25th, 2025" → "Monday August 24th, 2026"
- [ ] `course-materials/day2.qmd` — "Tuesday August 26th, 2025" → "Tuesday August 25th, 2026"
- [ ] `course-materials/day3.qmd` — "Wednesday August 27th, 2025" → "Wednesday August 26th, 2026"
- [ ] `course-materials/day4.qmd` — "Thursday August 28th, 2025" → "Thursday August 27th, 2026"
- [ ] `course-materials/day5.qmd` — "Friday August 29th, 2025" → "Friday August 28th, 2026"

## Interactive session pages — `description:` front matter
- [ ] `course-materials/interactive/interactive-day1am.qmd` — → "Monday August 24th, 2026"
- [ ] `course-materials/interactive/interactive-day1pm.qmd` — → "Monday August 24th, 2026"
- [ ] `course-materials/interactive/interactive-day2am.qmd` — → "Tuesday August 25th, 2026"
- [ ] `course-materials/interactive/interactive-day2pm.qmd` — → "Tuesday August 25th, 2026"
- [ ] `course-materials/interactive/interactive-day3am.qmd` — → "Wednesday August 26th, 2026"
- [ ] `course-materials/interactive/interactive-day3pm.qmd` — → "Wednesday August 26th, 2026"
- [ ] `course-materials/interactive/interactive-day4am.qmd` — → "Thursday August 27th, 2026"

## Lecture slides — subtitle date on slide 1
- [ ] `course-materials/lecture-slides/lecture-day1am-slides.qmd` (line 20) — → "Day 1 Morning | August 24th, 2026"
- [ ] `course-materials/lecture-slides/lecture-day1pm-slides.qmd` (line 20) — → "Day 1 Afternoon | August 24th, 2026"
- [ ] `course-materials/lecture-slides/lecture-day2am-slides.qmd` (line 20) — → "Day 2 Morning | August 25th, 2026"
- [ ] `course-materials/lecture-slides/lecture-day2pm-slides.qmd` (line 20) — → "Day 2 Afternoon | August 25th, 2026"
- [ ] `course-materials/lecture-slides/lecture-day3am-slides.qmd` (line 21) — → "Day 3 Morning | August 26th, 2026"
- [ ] `course-materials/lecture-slides/lecture-day3am-problemsolving-slides.qmd` (line 21) — → "Day 3 Morning | August 26th, 2026"
- [ ] `course-materials/lecture-slides/lecture-day3pm-slides.qmd` (line 20) — → "Day 3 Afternoon | August 26th, 2026"
- [ ] `course-materials/lecture-slides/lecture-slides-template.qmd` (line 20) — says "Week 1 | January 6th, 2025"; this is the boilerplate template new slides get copied from, so update it too (and double-check "January" is even the right month for this course)

## Homepage
- [ ] `index.qmd` (line 4) — `description: "Summer 2025"` → `"Summer 2026"`

## Lab front matter
- [ ] `course-materials/labs/lab1.1.qmd` (line 5) — `date: 2025-01-06`. Confirm whether this should become the actual 2026 posting date or is a placeholder date pattern that's supposed to stay as-is.

## Navbar day labels (`_quarto.yml`)
- [ ] `_quarto.yml` — "day 1 (8/25)" → "day 1 (8/24)", "day 2 (8/26)" → "day 2 (8/25)", "day 3 (8/27)" → "day 3 (8/26)", "day 4 (8/28)" → "day 4 (8/27)", "day 5 (8/29)" → "day 5 (8/28)" under `website.navbar.right` course-materials menu.

## Not changing
- [ ] `course-materials/references.bib` (line 86) — `urldate = {2025-07-24}` is a citation access-date record, not a course date. Leave as-is.
- [ ] `docs/**` (rendered HTML, `search.json`) — build output. Don't hand-edit; regenerate with `quarto render` after the `.qmd`/`_quarto.yml` source edits above are done.
- [ ] Syllabus (Google Doc, linked from `_quarto.yml`) and Bren course page — external, update separately if needed.

## Last step
- [ ] Re-render the site (`quarto render`) so `docs/` picks up all the above changes, then commit.
```
