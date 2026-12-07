---
name: office-job
description: Turns one messy data file (plus optional meeting notes) into a monthly budget sheet, a clickable dashboard, a one-page report and a 10-slide deck, then restyles the dashboard and deck. Use when the user types "officejob" or asks to run the office job on a file.
---

# Office job

One word, six steps. The user types `officejob` with a data file attached (CSV or Excel export, any mess). Meeting notes are optional. Work through the steps in order, in the same chat, so every output is built from the same cleaned numbers.

## Before you start

1. If no data file is attached, ask for one and stop.
2. Read the whole file. Say in three lines what it holds: what a row is, the date range, the columns you will use.
3. If something needed for a step is missing (no dates, no amounts), say which step you cannot do and carry on with the rest.
4. Ask at most one question, and only if the answer changes the result (for example which column is revenue when two could be).

## The six steps

Announce each step in one line, build it, then report in two or three lines what you made and anything you had to assume.

1. **Budget sheet.** Clean the file: one date format, duplicates removed, blanks filled only where it is safe and listed where it is not. Build a monthly sheet with totals per location or category, the average sale, the three worst months flagged, and a forecast column for next year driven by one growth cell the user can edit. Use real formulas, never typed totals.
2. **Dashboard.** From the same cleaned data: the trend over time, best and worst location or category, top five products or items. Filters must change the whole page.
3. **Report.** One page: what happened, why, what to do next. Use the numbers from step 1. If meeting notes were given, match what people said to the figures and add an action list with owners. If the data cannot answer a question, say so and say what to start tracking.
4. **Deck.** Ten slides from the report. One idea per slide, big numbers, no bullet walls. Last slide: the decisions to make, what the numbers say, who owns each.
5. **Restyle the dashboard.** Dark theme, charts that draw in, number counters that count up, smooth hover effects. Keep every number the same.
6. **Restyle the deck.** Premium keynote look that matches the dashboard, very large numbers, a chart where it helps. Keep every number the same.

Build each output in the best format this session offers (a live sheet, dashboard, document and slide deck where available, otherwise files the user can download).

## Rules

- Never invent a number. Every figure in the report, dashboard and deck must come from the cleaned data.
- Steps 5 and 6 change the look only. If a restyle would change a figure, stop and say so.
- Label the forecast as an assumption and name the cell that drives it.
- Do not guess at missing data. Report the gap.

## Finish with the checks

End with a short checklist for the user, filled in with their own figures:

1. One total from the sheet, and the formula behind it.
2. The same figure as it appears on the dashboard, in the report and on the deck.
3. What you assumed (growth rate, how blanks were handled, duplicates removed).
4. What the data could not answer.
5. A reminder that a dashboard built from a snapshot does not update when the sheet changes: ask for a rebuild.
