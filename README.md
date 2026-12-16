# n8n workflows by Louie Mendez

Open-source [n8n](https://n8n.io) workflows I built and use. Each one is a plain n8n export: copy the JSON onto a canvas in your own n8n, or import the file. Free to use and change.

Every workflow has a page on my site with a live canvas you can pan and zoom, setup steps and notes: **[louie.mendezdev.online/canvas](https://louie.mendezdev.online/canvas)**

## Workflows

| Workflow | What it does | Status | File |
| --- | --- | --- | --- |
| [Morning briefing](https://louie.mendezdev.online/canvas/morning-briefing) | Sends one Slack message every morning with today's meetings, the weather and the unread emails from the people who matter most. | Ready to use | [`morning-briefing.n8n.json`](workflows/morning-briefing.n8n.json) |
| [Meeting prep](https://louie.mendezdev.online/canvas/meeting-prep) | A few minutes before each meeting, sends who is coming, the agenda, the link to join and your last email with those people. | Ready to use | [`meeting-prep.n8n.json`](workflows/meeting-prep.n8n.json) |
| [Inbox digest](https://louie.mendezdev.online/canvas/inbox-digest) | Twice a day, sorts your unread email with AI into needs a reply, for your information and can wait. | Ready to use | [`inbox-digest.n8n.json`](workflows/inbox-digest.n8n.json) |
| [Follow-up reminder](https://louie.mendezdev.online/canvas/follow-up-reminder) | Every weekday morning, lists the emails you sent that nobody answered, oldest first. | Ready to use | [`follow-up-reminder.n8n.json`](workflows/follow-up-reminder.n8n.json) |
| [Receipt and invoice collector](https://louie.mendezdev.online/canvas/receipt-collector) | Saves receipt and invoice attachments from Gmail to a Drive folder and logs the date, sender and amount in a Google Sheet. | Ready to use | [`receipt-collector.n8n.json`](workflows/receipt-collector.n8n.json) |
| [Weekly business snapshot](https://louie.mendezdev.online/canvas/weekly-business-snapshot) | Every Monday, compares this week's numbers in a Google Sheet with last week's and sends the changes to Slack. | Ready to use | [`weekly-business-snapshot.n8n.json`](workflows/weekly-business-snapshot.n8n.json) |
| [Website uptime monitor](https://louie.mendezdev.online/canvas/uptime-monitor) | Checks a website every five minutes and posts to Slack when the site stops answering. No credentials to set up. | Ready to use | [`uptime-monitor.n8n.json`](workflows/uptime-monitor.n8n.json) |
| [Daily AI news digest](https://louie.mendezdev.online/canvas/ai-news-digest) | Reads the blogs of the AI companies you follow every morning and sends the new posts to Slack as one message, grouped by site. | Ready to use | [`ai-news-digest.n8n.json`](workflows/ai-news-digest.n8n.json) |
| [Mail merge from Google Sheets to Gmail](https://louie.mendezdev.online/canvas/gmail-mail-merge) | Sends one personal email for each row of a Google Sheet, from your own Gmail, then marks the row Sent or Failed. | Ready to use | [`gmail-mail-merge.n8n.json`](workflows/gmail-mail-merge.n8n.json) |
| [Employee offboarding](https://louie.mendezdev.online/canvas/offboarding) | Starts when Okta deactivates someone. Ends their sessions, cleans up Google Workspace, reclaims paid seats, logs the run and tells the team. | Sample | [`offboarding.n8n.json`](workflows/offboarding.n8n.json) |

"Ready to use" runs as it is once you fill in its settings. "Sample" shows a real build with placeholder accounts, so point it at your own before running it.

## How to use one

1. Open the workflow's file above and copy its contents, or download it.
2. In n8n, create a new workflow and paste the JSON onto the canvas, or use **Import from file**.
3. Follow the setup steps on the workflow's page. Most need only a Settings node filled in.

No file contains credentials. Where an account or a webhook address is needed, the file has a placeholder.

## About

I'm Louie Mendez, a Senior IT Administrator and Automation Developer in Cebu, Philippines. I work on IT operations, identity (Okta, SSO, SCIM) and workflow automation.

- Website: [louie.mendezdev.online](https://louie.mendezdev.online/)
- GitHub: [SimplyLouie](https://github.com/SimplyLouie)
- LinkedIn: [louie-mendez](https://www.linkedin.com/in/louie-mendez/)

## License

[MIT](LICENSE). Use them, change them, ship them.
