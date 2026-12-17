# Clearline — Privacy Policy

Last updated: 7 December 2026

Clearline ("the app") is a Forge app for Jira and Jira Service Management, published by replaycourt ("we"). This policy explains which data the app processes when it is installed on your Atlassian site.

## Summary
- Clearline runs entirely on Atlassian's Forge platform. It sends no data to any service outside Atlassian, and we run no servers of our own.
- The app stores its data in Forge hosted storage that belongs to your site's installation. We cannot open this storage directly; the app's code reads it only to serve your site.
- Clearline uses no external AI service. Its AI features run in Atlassian Rovo.
- We do not sell or share your data, and we use it for nothing but running the app on your site.

## What the app reads
Through Atlassian's APIs, when users open the app and when Jira reports a change:
- service requests: key, summary, status, created and resolution dates, reporter and assignee (Atlassian account id, display name, time zone), organisations, SLA state, the number and time of comments, and the values of the request fields an admin allowed;
- linked work items: key, summary, type, status, assignee and fix versions;
- releases: name, dates and released state;
- other requests linked to the same work: key, organisations and reporter;
- only if an admin turns on the Teamwork Graph option: pull requests and deployments of linked work items (title, state, link).

The app does not store e-mail addresses.

## What the app stores, and where
In Forge hosted storage of your installation:
- the settings your admins make;
- per request: a customer-safe summary (stage, dates, promises, the last update your team approved, counts, allowed field values and, if an admin enabled it, the support contact's name) and an internal context for your agents and engineers (the linked work items, releases and people listed above);
- promises made to customers (at most 30 per request) and approved updates with the approving user's account id and name (at most 10 per request);
- release dates and release-date changes, links between requests, work items and releases, a short-lived cache of Teamwork Graph answers, and one-time confirmation codes for posting (valid 15 minutes);
- if an admin creates demo data: a record of the demo items created.

Forge hosted storage is encrypted at rest, kept separate per installation and stored in the location of your Atlassian site's data (data residency follows your site). All of the data above is in scope for data residency.

## What the app writes to your site
- A public reply on a request, only after a signed-in agent approves the exact text. It is posted as that agent.
- Demo data (requests, work items, links, releases and organisations, marked as demo data), only when a Jira admin clicks "Create demo data". "Try a release slip" moves the date of a demo release; "Restore original date" moves it back. "Remove demo data" deletes the demo data again, except the demo organisations, which Jira Service Management does not let the app delete.

## Who can see what
Customers see only the customer-safe summary of requests they may read in the portal. Agents, engineers, the Rovo agent and the MCP tools return internal details only after checking the caller's own Jira permissions. Other customers' organisations appear only as a count.

## Logs
The Forge platform keeps the app's logs. Clearline's logs contain request and work item keys, technical ids, counts, states, HTTP status codes, timings and error messages; they are designed not to contain customer text, titles or names. We can read the logs of your site only while your site shares app logs with developers. A site admin can turn this off at admin.atlassian.com → your site’s settings → Connected apps → Clearline → View app details.

## Retention and deletion
Data is kept while the app is installed and is replaced as requests change; promises and approved updates are capped per request. The app reports the accounts it stores data about to Atlassian every week; when Atlassian reports an account as closed, the app removes that person's account id, name and time zone from its stored data. When you uninstall the app, Atlassian deletes its stored data under the Forge data lifecycle; Atlassian states that Forge hosted storage is retained for 28 days after uninstallation. Replies and demo data written to Jira stay in Jira under your control.

## Contact
Questions about this policy or about personal data: open an issue at https://github.com/replaycourt/clearline/issues (do not include personal data in the issue). Because the data lives in your site, requests to see or delete personal data are usually fastest through your site admin.

## Changes
We publish changes on this page and update the date above.
