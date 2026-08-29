# EasyPost Shipping Package Build Instructions

## Purpose
Build and harden a reusable Laravel shipping package at `vendor/systha/shipping`.

EasyPost is the only implemented provider for now. The shared package core remains provider-neutral.

## Workflow
1. Read `README.md`.
2. Read `STATUS.md`.
3. Find the first unchecked prompt.
4. Execute only that prompt.
5. Run all required verification/tests.
6. Mark `[x]` only on success.
7. If anything fails, leave it unchecked.
8. Report files changed, commands, tests, results, and blockers.
9. STOP.

## Locked Architecture

Shared/core:

```text
src/
├── Contracts/
├── DTOs/
├── Events/
├── Exceptions/
├── Facades/
└── Support/
```

EasyPost-specific:

```text
src/Drivers/EasyPost/
├── EasyPostProvider.php
├── Clients/
├── Services/
├── Normalizers/
├── Webhooks/
└── Http/
    ├── Controllers/
    ├── Requests/
    └── Resources/
```

Provider-specific HTTP code must stay under the provider driver directory.

## Package Boundary

Package owns:
- provider integration
- addresses
- parcels
- shipments
- rates
- labels
- trackers
- refunds
- webhooks
- DTOs/events/normalization
- safe user-facing package/API messages

Host project owns:
- persistence
- Order/Customer/Payment models
- business rules
- durable webhook idempotency
- host-level concurrency locking
- host UI wording overrides if desired

## Side-effect Safety

Label purchase:
- retrieve authoritative shipment
- detect already-purchased state
- validate rate belongs to shipment
- never intentionally buy twice

Refund:
- confirm shipment was purchased
- inspect refund_status
- avoid duplicate submitted/refunded requests
- never derive refund eligibility purely from tracker status

Webhooks:
- verify HMAC using exact raw body
- preserve provider event ID
- supported events: tracker.updated and refund.successful
- valid unsupported events return 2XX

Tracking and refund lifecycles remain independent.

## Error & Message Policy

Known business state:
- return a clear, safe, user-friendly message
- preserve machine-readable status fields

Unknown EasyPost/provider failure:
- log the real technical error internally
- return a generic safe package message
- preserve the original Throwable as the previous exception when appropriate

Never expose or log:
- EasyPost API key
- webhook secret
- Authorization headers
- credential config arrays

Applications should use machine-readable fields such as:
- `tracking_status`
- `refund_status`
- `shipment_id`
- `tracker_id`

and must not parse English message strings to determine state.

## Testing
- automated tests never make real EasyPost API calls
- use mocks/fakes
- no secrets committed
- exported Postman secret values remain empty

## Prompt 31
Prompt 31 performs the operation guards, idempotency, concurrency, architecture, webhook, and Postman safety audit.

## Prompt 32
Prompt 32 standardizes user-facing API messages and safe internal provider-error reporting after operational correctness is already established.
