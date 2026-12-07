# Clearline

**Customers see what engineering is doing on their Jira Service Management request: progress in plain words, a ship date and a dated promise for the next update, and nothing internal.**

Clearline is a Forge app for Jira and Jira Service Management. It connects a service request to the engineering work it waits on and shows the customer a plain-language progress story on the portal. Work item keys and titles, engineers' names, release names and internal notes stay internal.

- **Customers:** a progress story, a banner and an "At a glance" panel on their portal request, in their own time zone.
- **Support:** a "Customer context" panel with the linked work, the exact view the customer gets, drafted updates with a live leak check, and the promises made to the customer.
- **Engineers:** a "Customer impact" panel with the customers and organisations waiting, SLA risk and release-slip alerts.
- **Rovo:** a Clearline agent and a reusable skill. **MCP (Preview):** four read-only tools for AI coding agents.
- **Admins:** choose what customers may see, with a live preview; one click creates demo data.

No update text reaches a customer without a person's approval. Clearline runs on Atlassian Forge and uses no external services; its data stays in your site's Forge storage.

This repository contains Clearline's public documentation. It does not contain the app's source code.

| Document | |
|---|---|
| [Getting started](docs/getting-started.md) | Installation, demo data, settings, Rovo and MCP |
| [Privacy policy](PRIVACY.md) | Which data the app reads, stores and writes |
| [Terms of use](TERMS.md) | |
| [MCP skill](skills/mcp/SKILL.md) | For AI coding agents that connect to the Clearline MCP server (MIT licence) |
| [Customer-updates skill](skills/customer-updates/SKILL.md) | The Rovo skill's instructions (MIT licence) |

## Support

Please [open an issue](https://github.com/replaycourt/clearline/issues) in this repository. Do not post customer data, request contents or other personal data in an issue.

Clearline was built for Atlassian Codegeist 2026.
