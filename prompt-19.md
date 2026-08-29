# Prompt 19 — Buy Shipping Label

## Goal
Purchase postage using shipment ID + selected rate ID.

## Requirements
- use authoritative provider data; never trust frontend amount,
- call documented installed SDK buy method,
- return normalized label/shipment result,
- include tracking code, selected rate, label URLs,
- no order/payment logic.

## Tests
Success, invalid rate/provider error, missing label response.

## Stop
Do not execute Prompt 20.
