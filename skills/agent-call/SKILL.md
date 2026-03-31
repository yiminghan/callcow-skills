---
name: callcow-agent-calling
description: Make AI phone calls via CallCow. Provide a prompt and a phone number, and CallCow generates a workflow, places the call, and returns results.
tags: ai, phone-calls, voice, automation, api
---

# CallCow Agent Calling Skill

Use this skill to make AI phone calls via CallCow. You provide a short prompt describing what the call should do, and CallCow handles the rest -- generating a workflow, making the call, and returning results.

## Setup

1. Create a CallCow account at https://www.callcow.ai
2. Go to **Settings > API Keys** and create an API key
3. Copy the key (starts with `ck_live_`). It is only shown once.
4. You need at least one phone number connected. Go to **Settings > Phone Numbers** to add one.

## Making a Call

Send a POST request to `https://www.callcow.ai/api/call-prompt`:

```bash
curl -X POST https://www.callcow.ai/api/call-prompt \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "prompt": "Call to book a dinner reservation for Friday at 7pm, party of 2, under the name Josh",
    "recipient_phone": "+14155551234"
  }'
```

### Request fields

| Field             | Required | Description                                                            |
| ----------------- | -------- | ---------------------------------------------------------------------- |
| `prompt`          | Yes      | What the call should do. Be specific -- include names, times, details. |
| `recipient_phone` | Yes      | Phone number in E.164 format (e.g. `+14155551234`)                     |
| `callback_url`    | No       | HTTPS URL to receive call results when done                            |
| `callback_secret` | No       | Bearer token sent in callback Authorization header                     |
| `idempotency_key` | No       | Prevents duplicate calls on retries (5-min TTL)                        |

### Response

```json
{
  "success": true,
  "workflow_id": "abc-123",
  "call_id": "def-456"
}
```

### Getting results

If you provide a `callback_url`, CallCow will POST results there when the call ends (or fails):

```json
{
  "call_id": "def-456",
  "workflow_id": "abc-123",
  "call_status": "success",
  "provider_status": "completed",
  "call_summary": "Successfully booked a reservation for Friday 7pm, party of 2.",
  "messages": [],
  "form_fills": [],
  "created_at": "2026-03-30T12:00:00.000Z"
}
```

The callback fires for all outcomes -- completed calls, not picked up, busy, voicemail, and failed.

## Prompt Guidelines

Write prompts like you're briefing a human assistant:

**Good prompts:**

- "Call to book a dinner reservation at Olive Garden for Friday at 7pm, party of 2, under Josh Miller"
- "Call to confirm the appointment for Sarah Johnson at 3pm tomorrow at Dr. Smith's office"
- "Call to ask about store hours and whether they have size 10 Nike Air Max in stock"

**Bad prompts:**

- "Make a call" (too vague)
- "Book something" (missing all details)

Include: who, what, when, where, and any specific details the agent needs.

## Error codes

| Code | Meaning                                                                |
| ---- | ---------------------------------------------------------------------- |
| 200  | Call triggered successfully                                            |
| 400  | Bad input (invalid phone, missing prompt)                              |
| 401  | Bad or missing API key                                                 |
| 422  | Could not generate a workflow from the prompt                          |
| 429  | Rate limited (60 req/min). Retry after the `Retry-After` header value. |
