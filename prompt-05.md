# Prompt 05 — Shared Contracts

## Goal
Create provider-neutral capability contracts.

## Create
- ShippingProvider
- VerifiesAddresses
- RetrievesRates
- CreatesShipments
- RetrievesShipments
- PurchasesLabels
- TracksShipments
- RefundsLabels
- RetrievesRefundStatus
- HandlesWebhooks

## Rules
- no EasyPost SDK types,
- `ShippingProvider` exposes provider identity,
- signatures must use shared DTOs once Prompt 06 adds them.

## Verify
Interfaces autoload and contain no provider-specific imports.

## Stop
Do not execute Prompt 06.
