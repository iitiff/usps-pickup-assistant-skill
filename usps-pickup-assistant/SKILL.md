---
name: usps-pickup-assistant
description: Use when the user asks to schedule, update, or cancel a USPS package pickup, especially a free home pickup using saved USPS login details and standing preferences.
---

# USPS Pickup Assistant

Use this skill when the user wants you to handle a USPS pickup in the browser.

## Default behavior

- Prefer `Google Chrome` so saved USPS credentials/autofill can be used.
- Navigate to `https://tools.usps.com/schedule-pickup-steps.htm`.
- If USPS login is needed, use saved credentials from browser/iCloud autofill when available.
- Never ask the user to paste usernames, passwords, or codes into chat.
- If login requires a password prompt, device approval, or 2FA code that is not already autofillable, pause and hand off that step to the user.

## User profile

Read [references/profile.md](references/profile.md) first for saved defaults and standing preferences.

If the user says something like "schedule USPS pickup for me" and does not provide fresh details, use the saved defaults from the profile.

## Workflow

1. Open the USPS pickup flow.
2. Sign in if needed.
3. Reuse the saved address/contact info already stored in USPS when available.
4. Set pickup location.
5. Choose `Pick up during regular mail delivery` for the free option unless the user explicitly asks for a timed paid pickup.
6. Choose the next available pickup day unless the user gives a different date.
7. Fill package counts and total weight.
8. Set hazardous materials based on the user profile or the current request.
9. Accept USPS terms if the user has already instructed you to complete the pickup flow.
10. Stop immediately before the final `Schedule a Pickup` submission button unless the user explicitly confirms that final action in the current turn.

## Submission rule

The final USPS submission is a real third-party action. Even if everything else is filled out, ask for a brief final confirmation right before clicking the last submit button.

Example:

`Everything is ready. Reply "submit it" and I'll place the USPS pickup request.`

## If details are missing

Only ask for the fields that are not covered by the profile or the current request:

- pickup date, if not using next available day
- package location, if different from saved default
- package type/count, if different from saved default
- total weight, if different from saved default
- hazmat status, if different from saved default

## Common values

- Free pickup: `Pick up during regular mail delivery`
- Common leave locations: `Front Door`, `On the Porch`, `In/At Mailbox`
- Common package categories: `Returns`, `USPS Ground Advantage`, `Priority Mail`

