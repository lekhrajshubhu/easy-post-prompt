# Prompt 25 — Refund Status Retrieval

## Goal
Retrieve authoritative current refund status from EasyPost Shipment.

## Support
submitted, refunded, rejected, not_applicable, null/unknown safely.

## Rule
Never derive refund outcome from tracker status.

## Tests
All known states.

## Stop
Do not execute Prompt 26.
