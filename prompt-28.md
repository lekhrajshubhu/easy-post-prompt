# Prompt 28 — tracker.updated Webhook Handling

## Goal
Handle documented tracking update events.

## Requirements
- verify current EasyPost event naming instead of guessing,
- normalize result to TrackerData,
- dispatch shared TrackingUpdated Laravel event containing provider identity/external IDs,
- no host DB update,
- support idempotency strategy using EasyPost event ID without adding migrations.

## Tests
Supported event, duplicate strategy, unsupported valid event 2XX.

## Stop
Do not execute Prompt 29.
