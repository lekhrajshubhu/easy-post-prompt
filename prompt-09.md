# Prompt 09 — ShippingManager

## Goal
Create provider-neutral `ShippingManager` using DriverRegistry.

## Behavior
- `driver(?string $name = null): ShippingProvider`,
- configured default when name omitted,
- explicit name overrides default,
- no hardcoded provider match statement.

## Service Provider
Register registry and manager as appropriate singletons.

## Tests
Default, explicit, unknown.

## Stop
Do not execute Prompt 10.
