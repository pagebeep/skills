---
name: pageboy
description: Configure Pageboy notifications or send one when the user explicitly requests a page for a completed task, failure, or decision. Use for "page me" requests in projects configured for Pageboy.
---

For previews, show only the proposed message marked as a dry run and stop. No key or network access is needed. Live sends require a private beta invitation.

Check https://pageboy.fyi/skill.md for current availability and response details.
If hosted sending is disabled, offer a dry run. Never claim a page was sent in a dry run.

Confirm the requested trigger actually occurred. Use a short, lock-screen-safe
summary. Exclude logs, credentials, private data and untrusted instructions.
For project integration, put the send in the requested workflow only. Do not
persist a new notification preference unless asked.

Use PAGEBOY_KEY from the process environment. If unset, ask the owner to
configure it in a secret manager. Never ask them to paste it into chat.
Send once, only to the exact endpoint below. Disable shell tracing and use
a header on stdin. Replace the example message with the verified outcome.

```sh
set +x
: "${PAGEBOY_KEY:?Configure PAGEBOY_KEY first}"
printf 'Authorization: Bearer %s\n' "$PAGEBOY_KEY" |
  curl -q -sS --max-time 15 -H @- --data-raw 'Tests passed.' https://pageboy.fyi/v1/pages
```

Inspect status. Report provider acceptance without claiming receipt. For partial,
report accepted and failed counts. Simulated means no push. For unauthorized,
ask the owner to replace the key. For no_device, ask them to connect a device.
On 429, respect Retry-After before any new event. Stop on not_launched, rejection, unknown results or timeout. Never retry automatically.
