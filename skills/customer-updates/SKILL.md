---
name: customer-updates
description: Keep Jira Service Management customers informed about their request without leaking internal details. Reads what the customer sees, drafts a customer-safe update (also after a release date moved) and checks the approved text with the Clearline leak guard. Posting happens in the request's Customer context panel (Approve & post) or through the Clearline agent.
compatibility: Jira Service Management with the Clearline app installed. Works on service requests that the user can view.
license: MIT
allowed-tools: get-customer-context customer-safe-status draft-customer-update prepare-customer-update
metadata:
  app: Clearline
  version: "1"
---

# Customer updates

Use this skill when someone asks what a customer sees on a service request, wants to tell a
customer about progress, or needs to answer "Any update?" — including after a release moved.

## What is customer-safe

Customers get plain-language progress: the stage (Received, Cause found, Fix in review,
Ships <day>, Resolved), a planned ship **day**, the next update time and approved updates.
Never put any of these into customer text: internal work item keys or titles, pull requests or
commits, release or version names, names of engineers, internal notes, links to internal tools.
Clearline's leak guard enforces this and blocks the text otherwise.

## Steps

1. **Look first.** Call `get-customer-context` (or `customer-safe-status` for a short answer).
   Report what the customer sees and what is kept internal.
2. **Draft.** Call `draft-customer-update`. It returns a deterministic draft built only from
   what the customer may see, the `situation`, `alternatives` and an `acknowledgeShipDate`.
   You may improve the wording and tone, but keep every date and fact, and add nothing from
   the kept-internal list. Show the draft and ask the user to approve or edit it.
3. **Prepare.** Only after the user approved a final text, call `prepare-customer-update` with
   the `requestKey` and the exact text as `message` (and `acknowledgeShipDate` when the draft
   returned one). If it returns `problems`, explain them, rewrite without those details and
   prepare again.
4. **Hand over for posting.** Show the returned `preview` word for word. This skill does not
   post. Tell the user to post it from the request's **Customer context** panel with
   **Approve & post** (the primary path, a human click), or to ask the Clearline agent, which
   asks for confirmation before it posts. Never change the text after prepare.

## Release moved

When `draft-customer-update` reports that the release moved, the customer was promised a day
that no longer holds, and (with the default policy) the portal shows "New date being
confirmed". When the release has a new day, the first draft confirms it and carries
`acknowledgeShipDate`; posting it lifts the hold. If the team cannot commit to the new day yet,
use the "Date still open" alternative instead (with no new day yet, it is the only draft). If
the portal already shows the new day (policy "Show the new date at once"), the alternative is
"Progress only".

The same hold applies when the promised day **passed without a release** and the date was not
moved (`releaseMoved.reason` is `day-passed`, the situation says so): there is no new day to
confirm, so the only draft is "Date still open". Never confirm the day that passed.

Example (demo data): after the release of ENGS-40 moved from Thursday, 17 December to Monday,
21 December, the draft returns `acknowledgeShipDate` `2026-12-21`. The customer text names only
the day, never the release (`Fernway 4.12`) or the work item (`PLAT-33516`).

## Never

- Never claim that something was posted: this skill cannot post.
- Never hand over text the user has not seen word for word.
- Never retry a failed check silently; say what failed and stop.

## License

This skill is released under the MIT License; see [LICENSE](LICENSE).
