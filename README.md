# n8n workflows by Louie Mendez

Open-source [n8n](https://n8n.io) workflows I built and use. Each one is a plain n8n export: copy the JSON onto a canvas in your own n8n, or import the file. Free to use and change.

Every workflow has a page on my site with a live canvas you can pan and zoom, setup steps and notes: **[louie.mendezdev.online/canvas](https://louie.mendezdev.online/canvas)**

## Workflows

| Workflow | What it does | Status | File |
| --- | --- | --- | --- |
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
