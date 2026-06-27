# Recommendation Routine

Standing context for the cultural recommendation routine. Two scheduled tasks run against the files in this folder.

## Files
- `taste-profile.md` — taste across music, films, books. Read every run.
- `rec-log.md` — everything already recommended. Read it, exclude contents, append each run.

## Output destination
Append the batch to Notion page: **https://app.notion.com/p/Cultural-Recs-by-Claude-38c6555350c6800c80fad3c5249073fb**

---

## Standing Prompt — Weekly (music + films)
Schedule: Mondays 08:00 — cron `0 8 * * 1`

> Read `taste-profile.md` and `rec-log.md`. Recommend **3 music albums** and **2 films**, respecting 70/30 adjacent/stretch ratio and no-go lists.
> - Music: deepen the canon — older/catalog, album-first, not current releases. Pull from both lanes over time.
> - Films: cool/craft/moral-weight, no bleakness.
> For each pick: title, year, one-sentence teaser, two sentences on why it fits profile, which anchor connects, [adjacent] or [stretch] tag.
> Exclude anything in `rec-log.md`. Web-search only to verify fact, not source picks.
> Append batch to `rec-log.md` under today's date, and write to Notion page.

---

## Standing Prompt — Monthly (books)
Schedule: 1st of month 08:00 — cron `0 8 1 * *`

> Read `taste-profile.md` and `rec-log.md`. Recommend **2 books**, respecting 70/30 ratio.
> Focus: fiction or philosophy that teaches and shifts perspective. English preferred.
> For each: title, author, year, one-sentence teaser, two sentences on why it fits profile, anchor it connects to, [adjacent] or [stretch] tag.
> Exclude anything in `rec-log.md`. Append to `rec-log.md` under today's date, and write to Notion page.

---

## The feedback loop
After each batch, add verdict next to picks in `rec-log.md`: `loved` / `fine` / `no`. Next run reads and adjusts. Without verdicts it's a random generator; with them it learns edges.

## Permissions reminder
Scheduled tasks run unattended. When creating task, pre-approve: file read/write this folder, Notion MCP, web search. Otherwise run stalls on approval prompt.
