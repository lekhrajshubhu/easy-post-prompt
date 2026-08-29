# Prompt 08 — DriverRegistry

## Goal
Create `src/Support/DriverRegistry.php`.

## Behavior
- register resolver by driver name,
- resolve registered driver,
- reject blank/unknown names,
- ensure resolved value implements ShippingProvider,
- allow future providers without modifying manager core.

## Tests
Registration, resolution, unknown driver, invalid resolver output.

## Stop
Do not execute Prompt 09.
