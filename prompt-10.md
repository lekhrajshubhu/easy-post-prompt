# Prompt 10 — Facade and Architecture Tests

## Goal
Expose ShippingManager through `Systha\Shipping\Facades\Shipping` and establish package testing bootstrap.

## Tests
- facade resolves manager,
- shared layer does not import EasyPost namespaces,
- package does not reference host models,
- package and host tests pass.

## Stop
Do not execute Prompt 11.
