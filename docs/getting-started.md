# Clearline — Getting started

**Requirements:** Jira and Jira Service Management (one service project, and one software or business project for engineering work items). Rovo for the Clearline agent. A site or organisation admin to enable the MCP tools.

1. **Install** Clearline with the installation link you received, or from the Atlassian Marketplace once it is listed. Jira settings → Apps → Clearline opens the admin page.
2. **Try it with demo data (optional):** Overview → Create demo data. This creates six demo cases (nine requests), two releases and three "(demo)" organisations; everything is marked as demo data. Overview → All 6 demo cases → "Remove demo data…" deletes them again. The organisations stay, because Jira Service Management does not let apps delete them; remove them in JSM → Customers → Organizations.
3. **Choose what customers see:** Admin → Customer view: switches, then closed rows for promises, names customers read (support and team names, stage names), request fields customers may read and links in customer text, with a live preview (Preview as customer).
4. **Engineering:** Admin → Engineering: engineering projects, Status to stage, and Pull requests and deployments (Teamwork Graph, Preview; off by default).
5. **Use it:** customers see the progress story on their portal request (Show details for more); agents open the request → Customer context (the Clearline icon under the title); engineers open a work item → Customer impact (the Clearline icon under the title, or View app actions → Customer impact).
6. **Rovo:** Rovo chat → Browse agents → Clearline.
7. **MCP (Preview):** admin.atlassian.com → your site’s settings → Connected apps → Clearline → View app details → Tools → Enable tools. The server URL is `https://mcp.atlassian.com/forge/<app-id>`, where `<app-id>` is the id of your installed Clearline app. Use the Clearline Rovo agent once in Rovo chat before you connect an external MCP client. Details: [MCP skill](../skills/mcp/SKILL.md).

**Data and privacy:** see the [privacy policy](../PRIVACY.md).

_Change log: 2026-12-17: MCP switch path (View app details → Tools → Enable tools) and the View app actions fallback for engineers, as Atlassian Administration and Jira show them today. 2026-12-08: steps 2 to 5 follow the calm redesign of the admin page and panels (Overview tab, closed rows in Customer view, "Status to stage", "Pull requests and deployments", the Clearline icon under the title)._
