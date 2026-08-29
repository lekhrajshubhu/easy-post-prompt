# Prompt 22 — Tracking Normalization

## Goal
Normalize tracking history into TrackingEventData.

## Fields
message/description, status, status detail, datetime, source/carrier code if available, location.

## Rules
- sort tracking details descending by datetime,
- reset indexes after sorting,
- normalize signed_by, weight, ETA and carrier details where useful.

## Tests
Ordering and null safety.

## Stop
Do not execute Prompt 23.
