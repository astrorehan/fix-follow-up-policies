# Fix Follow-up privacy notice

Effective 19 December 2026 · Evaluation release 2.0.0

Published by **astrorehan**. For privacy questions or requests to access, correct or remove information, contact the publisher through [GitHub Issues](https://github.com/astrorehan/fix-follow-up-policies/issues).

## What the app does

Fix Follow-up helps support teams find requests related to a Jira fix, review public replies and check whether customers tried a release. Use a test site with fictional records for evaluation.

## What the app reads and shares

- In the Jira workspace, the app uses your permissions to read product issues, releases, related work items, service requests, reporter and participant information, and public comments. It uses Teamwork Graph to check relationships. It excludes internal JSM notes from the public history.
- A live public comment is posted under the approving agent’s account. People with access to the request may see it or receive a notification. The original comment stays in Jira Service Management under the site’s retention settings.
- If a team enables a watch, a background process uses the app’s permissions to identify candidate requests. The app checks the viewer’s access again before displaying them. A watch cannot send a comment.
- Copying a reproduction plan puts issue keys and test instructions on the clipboard. Keep it within an authorized team. The plan omits names and customer messages.

## Where information is kept

The app uses Atlassian Forge storage. It stores issue and version identifiers, decisions, timestamps, content fingerprints and hashed account references. These references may still relate to an individual. The app does not save full live request descriptions, names or comment bodies in its own Forge key-value store.

Workspace preferences last up to 30 days. Most case reviews expire after 180 days, and declined reviews after 30 days. Watches last 90 days and recent event signals last 14 days. Preview approvals expire after five minutes. The app keeps publication records without a scheduled expiry to prevent duplicate updates. Atlassian manages storage after uninstall under its [Forge storage lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

The sample uses fictional requests. Sample edits and the theme can be saved in your browser. Choose **Sample data → Reset sample data** to reset the example, or clear local site data. Keep real customer information out of the example.

## Optional tools

The ordinary workflow uses rules and templates. If you request a comparison, the app sends up to 1,300 characters each from the issue and the request to Claude Haiku through Forge LLMs. Those excerpts can contain personal information. Use this feature only when authorized.

Rovo and authorized MCP clients can request summaries with issue keys, release details and outcomes. External MCP access requires administrator enablement. A connected client may process returned information under its own policies. Ask your administrator before connecting a client.

## Your choices

You can use the fictional sample, skip model comparisons, stop a watch or leave a reply unsent. For changes to records in Jira or JSM, contact your site administrator. For app-specific requests, use the publisher contact above and request a private follow-up. GitHub Issues is public. Keep personal information, site and issue identifiers, passwords, tokens and customer messages out of public posts.
