# Prompt 07 — Shared Exceptions

## Create
ShippingException, UnsupportedDriverException, UnsupportedCapabilityException, AddressVerificationException, ShipmentException, RateException, LabelPurchaseException, TrackingException, RefundException, WebhookVerificationException.

## Rules
Provider-neutral; preserve previous exception when wrapping provider errors.

## Verify
Autoload and tests pass.

## Stop
Do not execute Prompt 08.
