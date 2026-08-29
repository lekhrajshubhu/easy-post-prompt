# Prompt 20 — Purchased Shipment and Label Normalization

## Goal
Normalize purchased shipment and postage label.

## Include
shipment ID, provider, mode if useful, shipment status, refund status, selected rate, tracking code, tracker ID if available, label URLs/formats, stable timestamps.

## Rule
No raw SDK object may cross the package public boundary.

## Stop
Do not execute Prompt 21.
