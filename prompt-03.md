# Prompt 03 — ShippingServiceProvider

## Goal
Create and register `Systha\Shipping\ShippingServiceProvider`.

## Tasks
- Create `src/ShippingServiceProvider.php` with strict types.
- Add Laravel package discovery in package `composer.json` when compatible with the host version.
- Register package services only; no EasyPost implementation yet.

## Verify
- provider is discovered/loaded,
- application boots,
- tests pass.

## Stop
Do not execute Prompt 04.
