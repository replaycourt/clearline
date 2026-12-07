# Clearline — Getting started

**Requirements:** Jira and Jira Service Management (one service project, and one software or business project for engineering work items). Rovo for the Clearline agent. A site or organisation admin to enable the MCP tools.

1. **Install** Clearline with the installation link you received, or from the Atlassian Marketplace once it is listed. Jira settings → Apps → Clearline opens the admin page.
2. **Try it with demo data (optional):** Get started → Create demo data. This creates six demo cases (nine requests), two releases and three "(demo)" organisations; everything is marked as demo data. "Remove demo data" deletes them again. The organisations stay, because Jira Service Management does not let apps delete them; remove them in JSM → Customers → Organizations.
3. **Choose what customers see:** Admin → Customer view (toggles, team and support names, stage names, read-only fields, links customers may see), with a live preview.
4. **Engineering:** Admin → Engineering: engineering projects, status → customer stage mapping, optional Teamwork Graph (Preview).
5. **Use it:** customers see the progress story on their portal request; agents open the request → Apps → Customer context; engineers open a work item → Apps → Customer impact.
6. **Rovo:** Rovo chat → Browse agents → Clearline.
7. **MCP (Preview):** admin.atlassian.com → Apps → Sites → your site → Connected apps → Clearline → Tools → enable the four tools. The server URL is `https://mcp.atlassian.com/forge/<app-id>`, where `<app-id>` is the id of your installed Clearline app. Use the Clearline Rovo agent once in Rovo chat before you connect an external MCP client. Details: [MCP skill](../skills/mcp/SKILL.md).

**Data and privacy:** see the [privacy policy](../PRIVACY.md).
