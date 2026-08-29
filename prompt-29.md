# Prompt 29 — refund.successful Webhook Handling

## Goal
Handle asynchronous successful refund completion.

## Requirements
- verify current documented event name,
- support documented `refund.successful`,
- do not invent `refund.failed`/`refund.rejected`,
- normalize authoritative result,
- dispatch RefundCompleted package event,
- host app decides persistence,
- retain refund-status retrieval for rejection reconciliation.

## Tests
Success, duplicate, unsupported event.

## Stop
Do not execute Prompt 30.
