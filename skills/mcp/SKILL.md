---
name: clearline-customer-impact
description: See which Jira bugs and work items have the most customers waiting, which SLAs are about to run out, what customers were promised and which promises a release move broke — through the Clearline MCP server for Jira Service Management. Use when a developer asks "which of my bugs has the most customers waiting?", "what did we promise customers about release Fernway 4.12?" or "what can Support tell the customer on ENGS-40?". Read-only.
compatibility: Any MCP client that supports remote HTTP servers with OAuth 2.1 (for example Claude Code, Cursor, VS Code). Needs a Jira Cloud site with Jira Service Management and the Clearline Forge app installed, and an org admin who enabled Clearline's MCP tools.
license: MIT
allowed-tools: customer-impact release-promises customer-safe-status draft-customer-update
metadata:
  app: Clearline
  server: https://mcp.atlassian.com/forge/<clearline-app-id>
  version: "1"
---

# Clearline: customer impact for coding agents

Clearline connects Jira Service Management requests to the engineering work they wait on. Its
MCP server lets a coding agent answer, from inside the editor, **how many customers wait on a
bug, how urgent they are, and what they were promised** — without opening Jira and without
seeing a single customer name or message.

Everything is read-only. Clearline never sends anything to a customer over MCP: customer
updates are approved and sent by Support in Jira.

## 1. Connect (once)

1. **Admin (once per site):** an organisation admin opens admin.atlassian.com → your site’s
   settings → *Connected apps* → **Clearline** → *View app details* → *Tools* → **Enable tools**,
   so external MCP clients may use the Clearline tools. They are off by default.
2. **Add the server** to your client. Claude Code:

   ```bash
   claude mcp add --transport http clearline https://mcp.atlassian.com/forge/<clearline-app-id>
   ```

   Other clients: add a remote MCP server with that URL (transport "streamable HTTP").
3. **Sign in:** in Claude Code run `/mcp`, pick `clearline`, *Authenticate*. A browser opens for
   the Atlassian consent screen; choose the Jira site that has Clearline. Calls run with **your**
   Jira permissions: you only ever see work items and requests you can browse in Jira.

Check: the client lists four Clearline tools. Some clients show them with a prefix (for example
`clearline__customer-impact`) or behind a `discover` tool of the Atlassian server; the names
below are the action keys.

## 2. Tools

| Tool | Ask it | Inputs (all optional unless marked) | Returns |
|---|---|---|---|
| `customer-impact` | "Which of my bugs has the most customers waiting?" | `assignee` ("me" or an account id), `project` (e.g. `PLAT`), `issueKey` (one work item, e.g. `PLAT-33516`), `limit` (1–20, default 5) | ranked `workItems` with `rank`, `key`, `summary` (the title), `status`, `assignee`, `customersWaiting`, `organisations`, `oldestWaitDays`, `slaAtRisk`, `slaBreached`, `promisedDates`, `shipPromise`, `release`, `releaseMoved`, `customerSafe.requests`; plus a one-line `summary` sentence for the whole answer |
| `release-promises` | "What did we promise customers about Fernway 4.12?" | `version` (release name as shown in Jira, e.g. `Fernway 4.12`, or its numeric id; the older `versionId` is still accepted), `issueKey` (uses its fix versions); none = everything at risk | `slips` (date changes of the last 30 days, affected requests), `promises` (ship dates of that release on track, at risk or broken — with no input only at risk or broken — and customer updates due soon or overdue), `alerts` from the hourly promise watch, `scope`, `summary` |
| `customer-safe-status` | "What does the customer see on ENGS-40?" | `requestKey` **required** | `stageLabel`, `shipState`, `shipDate`, `nextUpdateBy`, `stages` — what the customer's own portal page shows |
| `draft-customer-update` | "Draft an update for ENGS-40." | `requestKey` (optional in the schema, where it defaults to the request open in Jira; always pass it from an MCP client) | a customer-safe `draft` and `alternatives`, the `situation`, what was kept internal (`keptInternal`) and `acknowledgeShipDate`, the new ship day the draft confirms after a release moved |

Ranking of `customer-impact`: customers waiting (open service requests linked to the work
item), then SLAs breached or at risk, then the longest wait.

## 3. Recipes

### "Which of my bugs has the most customers waiting?"

1. Call `customer-impact` with `{"assignee": "me"}` (add `"project": "PLAT"` if the user named one).
2. Answer with a short ranked table: key, title, customers waiting, SLA at risk, promised date.
   Lead with the `summary` sentence. If `releaseMoved` is set, say so: customers were promised
   `releaseMoved.customersPromised` (else `releaseMoved.from`), the release now ships
   `releaseMoved.to`, and `releaseMoved.customersAwaitingUpdate` customers still wait for
   Support's update.
3. Suggest the next engineering step for the top item (open it, run the failing test, look at
   the pull request). Do not suggest messaging customers — that is Support's job.

Example (Clearline's demo data, after Fernway 4.12 moved from Thu 17 Dec to Mon 21 Dec):

```text
> which of my bugs has the most customers waiting?
● clearline › customer-impact {"assignee":"me","limit":3}
  PLAT-33516 has the most customers waiting: 4 requests from 3 organisations. Customers were
  promised Thu 17 Dec; the release moved to Mon 21 Dec and 4 customers still need an update
  from Support. Next: PLAT-33517 (1 request).

  #  KEY         TITLE                                          WAITING  SLA RISK  PROMISED
  1  PLAT-33516  Export worker truncates paginated result sets        4  –         Thu 17 Dec → Mon 21 Dec
  2  PLAT-33517  SSO session cookie not rotated on credential…        1  –         –
  3  PLAT-33518  Report renderer ignores tenant time zone             1  –         Thu 17 Dec → Mon 21 Dec

  Start with PLAT-33516. Want me to open the export worker and run an export of more than
  10,000 rows?
```

### "Is Fernway 4.12 going to break promises?"

Call `release-promises` with `{"version": "Fernway 4.12"}` — the release name as shown in Jira
(a bare `4.12` matches no release). Report the latest date change, how many ship-date promises
are on track / at risk / broken, and the `alerts` (SLA at risk, customer updates due or
overdue). Name requests by key only. With the demo data after the simulated slip, the
`summary` starts: "Fernway 4.12 moved Thu 17 Dec → Mon 21 Dec on …, affecting 5 requests."

### "What can Support tell the customer on ENGS-40?"

Call `customer-safe-status`, then `draft-customer-update` if the user wants wording. On the demo
data ENGS-40 has `stageLabel` "Cause found", `shipState` `planned` and `shipDate` `2026-12-17`;
after a release slip (default policy), or once the promised day has ended for the customer
without a release, `shipState` is `being-confirmed` until Support confirms the new day. Show the draft as a quote and say plainly that Support reviews and sends it in
Jira (the request's *Customer context* panel). You cannot send it.

## 4. Rules

- **Internal vs. customer-safe.** Tool results are for licensed Jira users. Work item keys and
  titles, people's names, release names and pull requests are **internal** (for example
  `PLAT-33516` or `Fernway 4.12`). Only these fields may be quoted to a customer:
  `customerSafe.*` of `customer-impact`, the output of `customer-safe-status`, and the `draft`
  (or one of the `alternatives`) of `draft-customer-update` — and only to the customer of that
  same request.
- Never paste internal keys, titles, branch names or release names into anything meant for a
  customer, a public issue tracker or a status page.
- Clearline shows counts, not people: there are no customer or organisation names and no
  messages in any result. Do not try to look them up elsewhere for the user.
- Dates: ship dates are days (`YYYY-MM-DD`, the release day); next-update times are UTC
  timestamps. Say "Thu 17 Dec", not "2026-12-17".
- SLA times come from JSM working time: the `due` of an `sla-at-risk` alert is the time
  Clearline last read the request plus the working time left then. Say "about 6 h of working
  time left", not a wall-clock deadline.

## 5. Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `401` / client says "needs authentication" | Run `/mcp` → *Authenticate* again and pick the right site. |
| No Clearline tools listed | The org admin has not enabled Clearline's tools for external clients (step 1), or the app is not installed on the chosen site. |
| `customer-impact` returns no work items | No open service request is linked to work you can see. Link a request to the work item in Jira (*Link work item*), or drop `assignee`. |
| `{"error": "assignee \"me\" needs a signed-in user…"}` | The call had no user identity; re-authenticate. |
| `release-promises` says it knows no release "that you can see" | Use the release name exactly as in Jira (e.g. `Fernway 4.12`, not `4.12`) or its numeric id. Clearline knows a release name once Jira reported a change to the release or a Jira admin captured the release dates (Clearline admin page → *Engineering* → **Capture dates now**); a numeric id works without that. Either way it shows the release only if you can see a work item with that fix version or a request waiting on it. |

## 6. Privacy and safety

Clearline runs on Atlassian Forge ("Runs on Atlassian"): no data leaves Atlassian, there is no
third-party egress, and every tool checks your Jira browse permission before it reads anything.
The only write action (posting a customer reply) is deliberately **not** exposed over MCP.

## 7. License

This skill is released under the MIT License; see [LICENSE](LICENSE).
