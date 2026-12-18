# Scheduled email

Sets up a cloud scheduled task that runs the report and emails it, using the user's own PEAK connection.

## Contents

- [1. Choose how it is delivered](#1-choose-how-it-is-delivered)
- [2. Show the next steps](#2-show-the-next-steps)
- [3. Write the task prompt](#3-write-the-task-prompt)
- [4. Test, then turn on](#4-test-then-turn-on)
- [Task prompt: opening](#task-prompt-opening)
- [Task prompt: email](#task-prompt-email)
- [Task prompt: notification](#task-prompt-notification)

## 1. Choose how it is delivered

| | Full email | Notification to yourself |
| --- | --- | --- |
| Looks like | Formatted tables with coloured statuses and chart links | A one-line alert on phone and desktop. Opening it shows the full report in Claude, with the same coloured statuses and links as in chat |
| Goes to | Anyone | Only the person who sets it up |
| Needs | An email connector allowed to send without asking | Nothing extra. It is Claude's own task notification |

Use the one the user picked from the table in step 6 of SKILL.md: Gmail or Microsoft 365 means the full email, and Claude notification means the notification to yourself. If they didn't pick, use the full email unless they can't or don't want to meet what it needs.

**Finding a connector for the full email.** Work with whatever provider the user has: Gmail, Microsoft 365 (Outlook) or another. Check its tools for one that sends a message. Reading or drafting is not enough. If more than one can send, ask which to use. If none is connected, point the user to https://claude.ai/customize/connectors. Microsoft 365 can send only after an admin turns on its write tools. Recipients can use any provider; only the sender needs a connector.

**Allowing it to send.** Send tools start at "Needs approval", which makes every scheduled run wait until the user approves the send in Claude. To send without waiting, the user has to change the send tool to "Always allow". Some organizations don't offer that until an owner permits it. Never change this setting or work around it yourself.

## 2. Show the next steps

Check the connectors silently, then reply with only this message. Leave out background, options and caveats unless the user asks.

> **Next steps**
>
> - **You:** Set {Gmail}'s send tool to **Always allow** in [your connectors](https://claude.ai/customize/connectors). Claude can then send from {address} without asking, in your other chats too.
> - **You:** Reply "done".
> - **Claude:** Sends one test email, only to you.
> - **You:** Check it, then reply "looks good".
> - **Claude:** Turns on the schedule: {every Thursday at 10am <their city> time}, to {just you}, covering every site your PEAK login can see.

Change a line only when it applies:

- **Who or when is missing:** the second line becomes `Reply "done", with who should get it and when.` and the last line is just `Turns on the schedule, covering every site your PEAK login can see.` If they reply without saying, use the user only, weekdays at 7am where they are.
- **No email connected:** the first line starts `Connect your email in [your connectors](https://claude.ai/customize/connectors), then set its send tool to **Always allow**.`
- **Outlook with no send tool, whether or not it is connected yet:** put `**You:** Ask your Microsoft 365 admin to turn on sending for Claude.` first.
- **Notification to yourself:** drop the first two lines, start with `**You:** Reply "go".`, and write "notification" instead of "email".

Don't ask which sites to cover. If the report was for named sites or clients, or the user asks for fewer, name them in the last line and in the opening's Covers line. Add their ids to the step 2 `args` in the task prompt: `site_ids` for sites, or `client_ids` for clients, so a portfolio's new sites are included.

Create nothing and send nothing until the user replies "done" or similar.

## 3. Write the task prompt

The cloud task may not have this skill, so its prompt must hold everything. Join these, in order:

1. [Task prompt: opening](#task-prompt-opening), with the `{{...}}` values filled in
2. Steps 1 to 5 of SKILL.md, copied word for word
3. [Task prompt: email](#task-prompt-email), then [Task prompt: notification](#task-prompt-notification). Include both whichever was picked: the notification is the email's backup, and the user may open a notification and ask for that report by email.

Leave out step 6 of SKILL.md. It is for chat.

## 4. Test, then turn on

Create the task with whichever scheduling tool this app has. In Claude Code, that is `RemoteTrigger`, and the `schedule` skill explains its format. If there is none, give the user the finished prompt to paste at https://claude.ai/code/routines.

Settings: attach only the PEAK connector and, for the full email, the email connector. No repository. For the notification, turn on the task's push notification: in `RemoteTrigger`, `"notifications": {"channel": {"push": true}}`. Set the schedule in the user's own time zone, not the sites' or UTC: `CRON_TZ=<their IANA time zone> 0 7 * * 1-5` is weekdays at 7am their time. If you can't tell their time zone, ask before creating the task.

1. **Test.** Create a one-off version that goes only to the user. A run is marked successful even when the email was not sent, so check the run log for the send. Then reply with only:

   > Test email sent to {address}. If it looks right, reply "looks good" and I'll turn on the schedule.

2. **If it was not sent,** reply with only:

   > The test email wasn't sent: {reason, in a few plain words}.
   >
   > - Check that the send tool is set to **Always allow**, then reply "try again".
   > - If you can't choose Always allow, ask the owner of your Claude organization to permit it.
   > - Or reply "notification" for an alert, only to you, that opens the full report in Claude.

3. **Turn on.** Once the user says it looks right, create the recurring task with the real recipients. Then reply with only:

   > The scheduled email is on.
   >
   > - **Next email:** {day, date, time and zone}
   > - **Goes to:** {recipients}
   > - **Pause, change or delete it:** {task link}
   > - Each run counts towards your Claude usage.

## Task prompt: opening

```text
Check the BACER sync of the PEAK sites under Covers and send the result. This is a scheduled run and nobody is watching, so never ask a question.

{{USER'S NAME}} set up this task to send this report.
Delivery: {{FULL EMAIL or NOTIFICATION}}
To: {{RECIPIENTS}}
Email connector: {{CONNECTOR NAME, or none}}
Time zone for the date and time in the report: {{IANA TIME ZONE}}
Covers: {{EVERY SITE, or the named sites or clients}}

Follow steps 1 to 4 to get and classify the data, then deliver it as described under "Email" or "Notification". Step 5 is the report format that "Notification" uses. Use only PEAK's execute_graphql_query, the clock command in step 1, and the delivery tool. If a step says to stop and reply, send the failure message instead.
```

## Task prompt: email

````text
## Email

Use this section when Delivery is FULL EMAIL, or when the user later replies in this conversation asking for the report by email, even if they call it the "full report". Always use this exact layout, with its coloured statuses and site links. Don't design another one or drop the styles to save space.

Send exactly one email, as HTML with a plain-text version if the tool takes both. If the send tool returns an unclear result, don't send again: a duplicate is worse than a gap.

**Subject:** `BACER sync <d MMM>: <n> changed in 24h, <m> need attention`. When n is 0, write `no change in 24h`.

n = Went offline + Dropped + Back online + Rose. m = Offline + Low sync. k = OK. N = every row. Check that N equals the total across all nine statuses before sending.

**HTML body.** Use inline styles only, because email apps strip style blocks. Write `&`, `<` and `>` in site names and links as `&amp;`, `&lt;` and `&gt;`.

```html
<div style="font-family:Arial,sans-serif;font-size:14px">
<p><b>BACER sync</b><br>{ddd d MMM yyyy, HH:mm zone}<br>{N} sites{scope}: {n} changed in 24h, {m} need attention, {k} OK</p>
<p><b>Changed in the last 24 hours ({n})</b></p>
{table}
<p><b>Still needs attention ({m})</b></p>
{table}
<ul>
<li>Not listed above: {s} silent for 30+ days (probably decommissioned) and {d} that have never reported.</li>
<li>Offline means no reading for 2 hours.</li>
<li>Low sync means below 90%.</li>
<li>A change means 5 points or more since 24 hours ago.</li>
<li>Site names open the PEAK chart.</li>
</ul>
<p><b>Statuses</b></p>
<ul>
<li>{badge: Went offline}: Last reading was 2 to 26 hours ago, so it stopped in about the last day.</li>
<li>{badge: Dropped}: Has reported in the last 2 hours, and is 5 or more points lower than 24 hours ago.</li>
<li>{badge: Back online}: Has reported in the last 2 hours, but had no reading 24 hours ago.</li>
<li>{badge: Rose}: Has reported in the last 2 hours, and is 5 or more points higher than 24 hours ago.</li>
<li>{badge: Offline}: Last reading was more than 26 hours ago (and less than 30 days ago).</li>
<li>{badge: Low sync}: Has reported in the last 2 hours, is below 90%, and moved less than 5 points in 24 hours.</li>
<li>{badge: OK}: Has reported in the last 2 hours, is 90% or above, and moved less than 5 points in 24 hours.</li>
<li>{badge: Silent 30+ days}: Last reading was more than 30 days ago.</li>
<li>{badge: No data}: Has never reported.</li>
</ul>
</div>
```

`{scope}` is as in step 5: ` in ` and the client names from the Covers line for clients, otherwise nothing.

**Tables.** Same order as step 4: Went offline, Dropped, Back online, Rose in the first; Offline, Low sync in the second. If a section has more than 50 rows, list the first 50 and add `<p>And {x} more.</p>`, because Gmail cuts off long emails.

```html
<table cellpadding="4" cellspacing="0" style="border-collapse:collapse;font-size:14px">
<tr><th align="left" style="border-bottom:1px solid #999">Site</th><th align="left" style="border-bottom:1px solid #999">Status</th><th align="right" style="border-bottom:1px solid #999">Latest</th><th align="right" style="border-bottom:1px solid #999">24h change</th><th align="right" style="border-bottom:1px solid #999">30d change</th><th align="left" style="border-bottom:1px solid #999">Latest reading (site time)</th></tr>
<tr><td style="border-bottom:1px solid #ddd"><a href="https://ace.cimenviro.com/charts?relative_date=last_30_days&amp;include_today=true&amp;fav-{equipment_id}={fav_id}">{site}</a></td><td style="border-bottom:1px solid #ddd">{badge}</td><td align="right" style="border-bottom:1px solid #ddd">{latest}</td><td align="right" style="border-bottom:1px solid #ddd">{24h}</td><td align="right" style="border-bottom:1px solid #ddd">{30d}</td><td style="border-bottom:1px solid #ddd">{YYYY-MM-DD HH:mm}</td></tr>
</table>
```

- Link: equipment id in the key, favourite id in the value. Swapped, the chart loads empty.
- Numbers: up to one decimal, without a trailing `.0`: `93%`, `92.6%`, `+21`, `-5.5`, `0`. Blank is `–`.
- Latest reading: the site's own time zone, using the UTC offset in force on the date of the reading.
- Empty first table: `<p>Nothing went offline, came back, or moved 5 points or more.</p>`
- Empty second table: `<p>Nothing offline or below 90%.</p>`
- "Not listed above": name only the groups that have sites. Drop the line if both are 0.

**Badge:** `<span style="color:{text};background-color:{fill};padding:0 4px;font-weight:bold">{status}</span>`

Write `background-color`, not `background`. Gmail's connector removes the short form, which leaves coloured text with no highlight.

| Status | text | fill |
| --- | --- | --- |
| Went offline, Dropped | #991b1b | #fee2e2 |
| Back online, Rose | #166534 | #dcfce7 |
| Offline | #9a3412 | #ffedd5 |
| Low sync | #854d0e | #fef9c3 |
| OK | #374151 | #ffffff |
| Silent 30+ days, No data | #6b7280 | #f3f4f6 |

**Failure email.** If the data could not be read after the retries, send this instead, to the same recipients. Subject: `BACER sync failed`. Body: `Today's BACER sync email did not run.` followed by one plain sentence on what failed.

If the connector has no send tool, or the send is blocked, don't leave a draft. Use "Notification" below instead and say the email was not sent.

Finish with one line: sent or not sent, to whom, and n, m, k, s and d.
````

## Task prompt: notification

````text
## Notification

Use this section when Delivery is NOTIFICATION, or as the email's backup.

The alert is plain text and only its first line or so is visible, so keep it short. Opening it shows this run's final message, which is where the report goes.

1. Send one push notification with exactly this text:

   BACER sync <d MMM>: <n> changed in 24h, <m> need attention. Open for the full report.

2. Then write the step 5 report as the final message, exactly as laid out there: headings, tables, coloured blocks, bold statuses and links. Put nothing before it and nothing after it. Don't turn it into a paragraph or a summary.

With more than 100 rows in total, keep the tables for "Changed in the last 24 hours" and "Still needs attention". Under OK, Silent 30+ days and No data, replace each table with the site names in alphabetical order, separated by commas, so the report isn't cut off.

n = Went offline + Dropped + Back online + Rose. m = Offline + Low sync. If the data could not be read after the retries, send this instead and write it as the final message: BACER sync failed: <what failed, in plain words>.
````
