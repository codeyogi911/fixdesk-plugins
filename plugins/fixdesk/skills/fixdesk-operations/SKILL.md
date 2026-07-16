---
name: fixdesk-operations
description: Operate Fix Coffee's help desk, CRM, live chat, and support knowledge through Fixdesk MCP. Use when triaging or replying to tickets, handling chats, managing contacts or deals, checking delivery health, or maintaining knowledge articles.
---

# Fixdesk operations

Use the available `fixdesk_*` MCP tools as the operating plane. Treat the web
dashboard as a recovery and visibility surface.

## Start a work session

1. Call `fixdesk_whoami` to confirm the signed-in teammate and role.
2. Call `fixdesk_health`; surface any readiness problem before sending externally.
3. Call `fixdesk_work_queue` to establish the current ticket and chat queue.

## Work a ticket

1. Read the ticket with `fixdesk_ticket`. Pass the numeric part of `FC-<id>`.
2. Read the customer with `fixdesk_contact` and recent orders with
   `fixdesk_orders` when Shopify is configured.
3. Search `fixdesk_kb_search` before answering product, policy, or process questions.
4. Draft a concise, factual reply. Before an external send, show the draft and
   get confirmation unless the user's request already explicitly authorizes sending.
5. Call `fixdesk_ticket_reply` with the latest `expected_version` and a stable
   `idempotency_key`. Reuse that key only when retrying the exact same intent.
6. Report stored ticket state separately from `delivery.status`. A stored reply
   with `queued`, `blocked`, or `failed` delivery is not a sent email.

Use `pending` when waiting on the customer, `on_hold` for an internal blocker,
and `resolved` only when the customer's issue is actually handled.

## Work live chat

Read the conversation with `fixdesk_chat` before posting. Use `fixdesk_chat_post`
for an open chat. Before a customer-visible post, show the draft and get
confirmation unless the user's request already explicitly authorizes sending.
Convert durable follow-up into a ticket with
`fixdesk_chat_to_ticket`; do not duplicate a ticket if a retry returns the
existing conversion.

## Work CRM

Search before creating contacts or deals. Read the latest record immediately
before any update and pass its `expected_version`. Use
`fixdesk_ticket_convert_to_deal` for a sales enquiry already represented by a
ticket so the provenance stays linked.

Deal stages are `new`, `qualified`, `quoted`, `negotiation`, `won`, and `lost`.
Do not mark a deal won without explicit evidence.

## Mutation safety

- Use a deterministic idempotency key for create, reply, send, convert, and KB
  upsert operations. Never generate a new key merely because a response timed out.
- On a version conflict, read the record again, reconcile changes, and then retry.
- On an uncertain outcome, inspect current state and `fixdesk_audit_events` before
  deciding whether any retry is safe.
- Never expose customer ticket bearer tokens. Access attachments only through
  authenticated `fixdesk://attachments/{id}` resources.
- Respect role authorization. Knowledge publication is admin-only. Direct deal
  create/update requires an admin or sales role; agents may use
  `fixdesk_ticket_convert_to_deal` only for the restricted new, unowned sales handoff.
