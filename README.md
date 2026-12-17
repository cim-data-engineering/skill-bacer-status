# bacer-status

A PEAK skill that checks the BACER sync of your sites and reports in chat: what changed in the last 24 hours, what needs attention, and what is OK.

| Claude chat | Email |
| --- | --- |
| [![BACER status report in Claude chat](docs/claude-chat.png)](docs/claude-chat.png) | [![BACER status report as an email](docs/email.png)](docs/email.png) |

Sample readings for PEAK's demo sites.

## Install

1. Connect PEAK to your AI assistant, which the skill needs: [PEAK AI Connector (MCP)](https://support.cim.io/en/articles/14883828-peak-ai-connector-mcp)
2. On this page, click **Code > Download ZIP**
3. Upload that one zip as a skill: Claude **Customize > Skills**, ChatGPT **Plugins > Skills**, Copilot Studio **Build > Skills**

## Use

```
/bacer-status
/bacer-status <site name>
/bacer-status <client name>
```

Without a name, the report covers every site you can access in PEAK. A client name covers the sites of every client that matches it, and the report names those clients. Site names link to the BACER's chart in PEAK.

| Status | Meaning |
| --- | --- |
| 🟥 Went offline | Stopped reporting in about the last day |
| 🟥 Dropped | Sync fell 5 points or more in 24 hours |
| 🟩 Back online | Reporting again, with no reading 24 hours ago |
| 🟩 Rose | Sync rose 5 points or more in 24 hours |
| 🟧 Offline | No reading for more than 26 hours |
| 🟨 Low sync | Reporting, but below 90% |
| OK | Reporting, at 90% or above |
| ⬜ Silent 30+ days | No reading for more than 30 days |
| ⬜ No data | Has never reported |

In Claude, the skill can also send the report on a schedule, by email or as a Claude notification. Reply "yes" when it asks.

## Releases

- **17 Dec 2026**: Client names: `/bacer-status <client name>` reports all of a client's sites in the same layout
- **17 Dec 2026**: First release. BACER sync report in chat, with an optional scheduled email or notification in Claude
