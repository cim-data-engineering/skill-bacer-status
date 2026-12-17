---
name: bacer-status
description: Daily BACER sync check across every PEAK site the user can access, or just the sites or clients they name. Compares each site's BACER-SYNC percentage now with 24 hours and 30 days ago, then shows what changed since yesterday (went offline, came back online, or moved 5 or more points), what still needs attention (offline or below 90%) and everything else, in one fixed-format report. Can also set the report up as a scheduled email. Use when the user runs /bacer-status or asks for the daily BACER status, the BACER status of a client or portfolio (for example "bacer status for the Acme portfolio"), what changed with BACERs or BACER sync since yesterday or overnight, every site's BACER sync percentage, or a daily or scheduled BACER email. Not for open BACER alert tickets, one person's assigned sites, posting to Slack, ranking sites by month-over-month decline, or charting one site's BACER history.
compatibility: Requires the PEAK MCP server. The formatted scheduled email also needs an email connector that can send, such as Gmail or Microsoft 365. Python 3 is optional.
---

# BACER status

A BACER is the on-site collector that feeds PEAK. Its BACER-SYNC point (0 to 100%) normally reports about every 15 minutes, so two hours of silence means it is offline.

Work silently: the report is the first text the user sees, so write nothing between calls and don't repeat tool output. Classify the readings directly rather than pasting them into code, which would double the tokens.

If the user asks only to set up the email, go straight to step 6.

For the report, use only `PEAK:execute_graphql_query` (if more than one PEAK server is connected, use the one named PEAK), plus step 1's clock and, when the user names a client, one `PEAK:search_clients` call. The query shapes below are verified, so skip `who_am_i`, the other `search_*` tools, `list_graphql_queries` and `describe_*`, even where a tool description says to call them first.

## 1. Get the times

Run this as written. It prints the age cutoffs and the start and end of every window used below.

```bash
python3 - <<'EOF'
from datetime import datetime, timedelta, timezone
now = datetime.now(timezone.utc)
z = lambda t: t.strftime("%Y-%m-%dT%H:%M:%SZ")
print("NOW", z(now), "| this computer's time:", now.astimezone().strftime("%a %d %b %Y, %H:%M %Z"))
print("cutoffs: 2h", z(now - timedelta(hours=2)), "| 26h", z(now - timedelta(hours=26)), "| 30d", z(now - timedelta(days=30)))
for name, days in (("T24", 1), ("T30", 30)):
    t = now - timedelta(days=days)
    for m in (15, 45):
        print(f"{name} {z(t)} +/-{m} min: start {z(t - timedelta(minutes=m))} end {z(t + timedelta(minutes=m))}")
EOF
```

Without Python, take the current UTC time from any clock tool, or failing that the newest `ts` in step 2. Then work out: T24 = now - 24h, T30 = now - 30d, cutoffs at now - 2h, - 26h and - 30d.

## 2. Get the latest readings

`query_name`: `platform.sites`
`args`: `{"limit": 80}`
`fields`:

```json
["site_id", "site_name", "timezone", {"path": "favourites", "args": {"metadata_codes": ["BACER-SYNC"]}, "sub_fields": ["fav_id", "equipment_id", {"path": "history", "args": {"latest": true}, "sub_fields": ["ts", "data"]}]}]
```

**Named sites or clients.** If the user names sites or clients, report only those:

- **Client or portfolio** (for example "Acme portfolio" or "Acme sites"): call `PEAK:search_clients` with `"client_name": "%<name>%"`. Use every client it returns, because one portfolio is often split across several clients, such as Acme, Acme Office and Acme Retail. Make one call with all their ids added to `args` as `"client_ids": [...]`. A site shared by several of those clients comes back once.
- **Site:** make one call per name with `"site_name": "%<name>%"` added to `args`. If a name matches more than one site, ask which site they mean before going on.
- **No match:** if a site name matches no site, try it as a client before asking. If it matches neither, ask what they meant.

While `pagination.has_more` is true, repeat with `start_index` set to `next_offset`.

Each favourite is one row. Skip sites with no favourites. If a site has two, name the rows "Name (1)" and "Name (2)". `latest` returns the last reading however old it is, so always check `ts`. A row is **fresh** when its latest `ts` is at or after the 2h cutoff.

## 3. Get the past readings

Make two calls in parallel, one for the T24 window and one for the T30 window, covering only sites with a fresh row. With more than 80 such sites, split `site_ids` into batches of 80.

`query_name`: `platform.sites`
`args`: `{"limit": 80, "site_ids": [...]}`
`fields`:

```json
["site_id", {"path": "favourites", "args": {"metadata_codes": ["BACER-SYNC"]}, "sub_fields": ["fav_id", {"path": "history", "args": {"start": "<window start>", "end": "<window end>"}, "sub_fields": ["ts", "data"]}]}]
```

Use the ±15 min window first and keep the reading nearest T. If a fresh row comes back empty, retry only those sites with the ±45 min window. If it is still empty, there is no past reading: leave it blank, because a filled-in or carried-forward value would invent a change.

**Failed calls.** On a timeout or 5xx, halve `site_ids` (or `limit` in step 2) and retry. A failed call is not an empty window; treating it as one would report healthy sites as "Back online". If a call still fails at one site, stop and reply only with `BACER report not produced: <which step failed and why>`.

## 4. Set each row's status

Take the first match, top to bottom:

| Status | Test |
| --- | --- |
| No data | no latest reading |
| Silent 30+ days | latest older than 30d |
| Offline | latest older than 26h |
| Went offline | latest older than 2h |
| Back online | fresh, no T24 reading |
| Dropped | 24h change of -5 or lower |
| Rose | 24h change of +5 or higher |
| Low sync | latest below 90 |
| OK | everything else |

24h and 30d change = latest minus past reading, in percentage points. Only fresh rows get changes.

Within each status, sort by 24h change ascending (blanks last), then latest ascending, then oldest `ts` first, then site name.

## 5. Write the report

Use this exact template, with nothing before it and only step 6's question and table after it. List every row, however many there are. `<d MMM>` is today's date where the user is.

```markdown
**BACER sync <d MMM>: <n> changed in 24h, <m> need attention**

<N> sites<scope>: <n> changed in 24h, <m> need attention, <k> OK.

### Changed in the last 24 hours (<n>)
<table: Went offline, then Dropped, Back online, Rose>

### Still needs attention (<m>)
<table: Offline, then Low sync>

### OK (<k>)
<table: OK>

### Silent 30+ days (<s>)
<table: Silent 30+ days>

### No data (<d>)
<table: No data>
```

Every table has the same columns. Example rows:

```markdown
| Site | Status | Latest | 24h | 30d | Last reading (site time) |
| --- | --- | --- | --- | --- | --- |
| [Example Tower](https://ace.cimenviro.com/charts?relative_date=last_30_days&include_today=true&fav-1001=1003) | 🟥 **Dropped** | 82.6% | -7.4 | +3.0 | 2026-03-10 09:15 |
| [Example Mall](https://ace.cimenviro.com/charts?relative_date=last_30_days&include_today=true&fav-2001=2003) | 🟧 **Offline** | 97.0% | – | – | 2026-03-07 18:29 |
| [Example School](https://ace.cimenviro.com/charts?relative_date=last_30_days&include_today=true&fav-3001=3003) | ⬜ **No data** | – | – | – | – |
```

- **Scope:** for a client report, `<scope>` is ` in ` and the client names, so the user can see what was included and narrow it, for example `29 sites in Acme, Acme Office and Acme Retail: ...`. Otherwise leave it out.
- **Link:** `fav-<equipment_id>=<fav_id>`. Swapping the two ids loads an empty chart with no error.
- **Status:** a coloured block, then the status in bold. Chat can't show the email's highlighting, so the block carries the same colour:
  - 🟥 Went offline, Dropped
  - 🟧 Offline
  - 🟨 Low sync
  - 🟩 Back online, Rose
  - ⬜ Silent 30+ days, No data
  - OK: plain text, no block
- **Numbers:** one decimal place. Changes carry a sign, except `0.0`. Blanks are `–`.
- **Time:** `YYYY-MM-DD HH:mm` in the site's `timezone`, using the UTC offset in force on the date of the reading (daylight saving may differ from today).
- **Empty section:** keep the heading with `(0)` and replace the table with its line:
  - Changed: `Nothing went offline, came back, or moved 5 points or more.`
  - Attention: `Nothing offline or below 90%.`
  - OK: `No sites OK.`
  - Silent: `No sites silent 30+ days.`
  - No data: `No sites without readings.`

Before sending, check that N = n + m + k + s + d, that N equals the number of rows from step 2, and that each heading's count matches its table. Fix any mismatch first.

## 6. Offer the scheduled email

After the report, end with this question and table, word for word:

```markdown
Would you like this as a scheduled email? If so, tell me who should get it and when, for example weekdays at 7am Chicago time.

| Send it with | Your next step |
| --- | --- |
| **Gmail** | In [your connectors](https://claude.ai/customize/connectors), connect Gmail and set its send tool to **Always allow**. |
| **Microsoft 365 (Outlook)** | Ask your Microsoft 365 admin to turn on sending for Claude. Then connect it in [your connectors](https://claude.ai/customize/connectors) and set its send tool to **Always allow**. |
| **Claude notification** (opens this report in Claude, only for you) | Nothing to connect. Once I've set it up, open it in [your scheduled tasks](https://claude.ai/code/routines) and check that **Push** is on under **Edit > Advanced settings > Notifications**. |
```

Leave both out if the user has already answered it in this conversation, if this is a scheduled run with nobody there to reply, or if you are not Claude, because the email runs as a Claude scheduled task.

If they say yes or pick a row, follow [references/scheduled-email.md](references/scheduled-email.md). Reply with its short "Next steps" list and nothing else.

If they ask to email this report once, now, send it in the exact layout under "Task prompt: email" in that file, with its coloured statuses and site links. Don't design another layout, even if they ask for the "full report".
