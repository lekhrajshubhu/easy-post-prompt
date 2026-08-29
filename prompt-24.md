# Prompt 24 — Shipment Refund

## Goal
Implement refund/cancel request for a purchased EasyPost label.

## Requirements
- input purchased shipment ID,
- retrieve shipment first,
- confirm postage label exists,
- inspect refund_status,
- duplicate protection for submitted/refunded,
- handle rejected/not_applicable sensibly,
- call documented SDK shipment refund method,
- normalize RefundData,
- keep tracking status and refund status separate,
- do not reject solely because canned test tracking says delivered,
- no order/payment refund logic.

## Tests
First refund, duplicate submitted, already refunded, rejected/not applicable, provider exception. No real calls.

## Stop
Do not execute Prompt 25.
