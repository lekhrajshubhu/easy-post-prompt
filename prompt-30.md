# Prompt 30 — Final Integration Tests and Documentation

## Goal
Finish the first reusable EasyPost package release.

## HTTP API
When package API routes are enabled, expose coherent endpoints for address verification, rate/shipment creation, shipment retrieval where useful, label purchase, tracker retrieval, safely guarded test tracker creation, shipment refund, refund status, and the EasyPost webhook through controllers under `Systha\Shipping\Drivers\EasyPost\Http\Controllers`.

## Documentation
Complete package README with installation, Composer setup, config publishing, env keys, facade/service usage, DTO examples, rate flow, label flow, tracking flow, refund flow, webhook registration, test-mode notes, canned tracker notes, and host-app event listener examples.

## Quality Audit
Confirm no real EasyPost calls in automated tests, no host model references, no package migrations, no secrets, no raw SDK objects in public results, EasyPost code stays under Drivers/EasyPost, and shared core remains provider-neutral.

## Verify
Run package unit/feature/webhook tests, host tests, and Composer validation.

## Final Report
Mention intentionally deferred features such as returns, insurance, customs, batch, pickup, SmartRate, and additional providers.

Then STOP.
