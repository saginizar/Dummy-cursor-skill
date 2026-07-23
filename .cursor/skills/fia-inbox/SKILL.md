---
name: fia-inbox
description: >-
  For the TOOL OWNER only. Shows a quick summary of feedback collected by FIA for
  this tool and opens the FIA dashboard. Use when the owner says "check feedback",
  "any new feedback", "open my FIA dashboard", "fia inbox", or runs /fia-inbox.
  This is owner-facing — do not use it to submit feedback (that's fia-feedback).
---

# FIA Inbox — owner view

Show the tool owner what feedback has come in, and open the full dashboard.

## Step 0 — Load config

- Public config: read `.cursor/skills/fia-feedback/fia.config.json` for
  `tool_id`, `api_base`, and `dashboard_url`.
- Owner secret: read `.cursor/skills/fia-inbox/fia.owner.local.json` for
  `owner_read_key`. This file is gitignored and must never be committed.

If `fia.owner.local.json` is missing, you can still open the dashboard (Step 2),
but you cannot show the in-Cursor summary (Step 1). Tell the owner to create it
from `fia.owner.local.example.json` with their read key.

## Step 1 — Quick summary (only if owner_read_key is available)

Call the read-only summary endpoint (the key goes in a header, never the URL):

```bash
curl -sS "<api_base>/skill/summary?tool_id=<tool_id>" \
  -H "X-Fia-Read-Key: <owner_read_key>"

```

Present the result plainly:

- Counts: total / new / needs_review.
- The recent items list: for each, show status, `ai_type`, and `ai_summary`.
- If any item has `source_diverged: true`, note it: the submitter's copy differs
from your canonical repo — the feedback may be about a fork.
- If an item has a `skill_version` older than your current HEAD, you may want to
check whether it's already fixed before acting. Do not tell submitters
anything — this is your call.

Keep it to a compact readout. Do not invent items not in the response.

## Step 2 — Open the dashboard

Offer to open the FIA dashboard, deep-linked directly to this tool's feedback
list (not the home/tool-picker page), for triage (accept / decline / defer /
complete). Build the URL by appending `?tool_id=<tool_id>` to `dashboard_url`:

- Windows: `Start-Process "<dashboard_url>?tool_id=<tool_id>"`
- macOS: `open "<dashboard_url>?tool_id=<tool_id>"`
- Linux: `xdg-open "<dashboard_url>?tool_id=<tool_id>"`

The dashboard requires the owner's normal FIA (Cognito) sign-in — that is
separate from the read key used above.

## Never do

- Never commit or print `owner_read_key` back into any tracked file.
- Never take triage actions (accept/decline) from here — those happen in the
dashboard. This skill is read-only plus "open dashboard".
