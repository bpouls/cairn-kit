---
name: bid-awards
description: >-
  How to read, extract, and summarize construction bid award notices. Use when
  evaluating awarded construction projects as sales leads, or when asked who won
  a bid and whether it's worth pursuing.
---

# Bid Awards Skill

Turn construction bid award notices into a ranked, actionable lead list.

## 1. Capture these fields

For each award, extract:

| Field | Notes |
|---|---|
| Project name | As written in the notice |
| Awarding agency / owner | City, county, state agency, school district, private owner |
| Awarded contractor (GC) | The winning general contractor — not the owner, developer, or architect |
| Award value | In dollars. Write "unknown" if not listed — never guess |
| Location | City and county |
| Project type | New build, renovation, site work, road/bridge, utility, institutional, etc. |
| Expected start date | Or "unknown" |
| Source | URL or document reference |

If a field is missing, write "unknown" and keep the row. Never drop an award for missing data.

Distinguish clearly between: apparent low bid, intent to award, and executed contract. Label each row accordingly.

## 2. Filter

Include an award only if it meets **all** of the following:

- **Geography:** within `[SERVICE_AREA]` (e.g., a defined metro region or set of counties)
- **Minimum value:** ≥ `[MIN_VALUE]` (e.g., $1,000,000). Mark anything below as excluded.
- **Named GC:** a specific general contractor is identified, or a credible imminent award is noted

Anything outside the geography filter goes in an "Out of area" note, not the main table.

## 3. Watchlist firms

Surface any mention of the following firms **even without a dollar value attached** — flag them in a separate section at the end:

- Ridgeline Construction
- Summit Commercial Builders
- Lowland Civil Group
- Harmon & Associates
- Pacific Crest Contractors

*(Replace with your actual target GC list. These are placeholder names.)*

This is not a filter — include all GCs in the main table regardless of whether they appear on this list.

## 4. Output format

Return four sections:

### Main table
Sorted by award value, descending. Use "unknown" to sort last.

| # | Project | GC | Value | Location | Type | Status | Source |
|---|---|---|---|---|---|---|---|

### Excluded / withdrawn
Brief note on anything that looked qualifying but was withdrawn, out of area, or below the minimum.

### Upcoming bid pipeline *(if source available)*
Forward-looking bids where no GC is named yet. Columns: Bid Date | Project | Location.

### Watchlist firm mentions
Any appearance of the watchlist firms in the window, with a one-line note, even without a contract value.

### Sources not checked
List any sources that failed to load or returned no results, so the reader knows what was and wasn't covered.

---

See `references/example-output.md` for a filled-in example.

## Ground rules

- Never invent values, dates, or contractor names.
- Note duplicate awards (same project appearing in two sources) once, with both sources cited.
- If a week is genuinely quiet, say so in one line. Do not pad thin results.
