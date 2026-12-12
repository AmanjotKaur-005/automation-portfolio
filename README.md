# Free n8n workflows

Workflows I've built with n8n, shared free. Built-in nodes only, no community nodes.

## 6-error-alert.json

Emails you within a minute when any workflow fails, with the workflow, the node, what broke and a likely fix (Google login, Sheet columns or rate limit).

**Setup**
1. Import the file into n8n.
2. Open the Business Settings node and add your email and timezone.
3. Connect your Gmail credential in the Send Alert node.
4. In each workflow you want watched, open Settings > Error workflow and pick this one.

It only fires on active runs, not on manual test runs.

## Want the full set?

This alert is the bonus from **Local Business Autopilot**, a pack of 5 more workflows: instant lead replies, follow-ups, appointment reminders, review requests and a weekly owner report, with a Google Sheets CRM and a setup guide.

Get it here: https://princely047.gumroad.com/l/kcckd
