# Prompt 31 — Operation Guards, Idempotency & Safety Audit

## Goal
Perform a final safety and correctness audit of all implemented EasyPost operations.

Inspect the existing implementation first and only change code where a real gap exists. Do not redesign working architecture unnecessarily.

Audit for:
- duplicate execution
- invalid state
- invalid provider identifiers
- invalid payloads
- provider/API race conditions
- webhook replay
- host-project coupling
- raw SDK object leakage
- tracking/refund state confusion

## Execution Rules
1. Read `.agents/tasks/easypost-package/README.md`.
2. Read `.agents/tasks/easypost-package/STATUS.md`.
3. Confirm Prompt 30 is complete.
4. Confirm Prompt 31 is first unchecked.
5. Inspect before modifying.
6. Keep correct existing guards unchanged.
7. Implement only missing/incomplete guards.
8. Avoid duplicate helpers/validation.
9. Run all required tests.
10. Mark Prompt 31 [x] only on full success.
11. STOP after Prompt 31.

## Locked Architecture

Shared:
`Contracts`, `DTOs`, `Events`, `Exceptions`, `Facades`, `Support`.

EasyPost-specific:
`src/Drivers/EasyPost/` including `Clients`, `Services`, `Normalizers`, `Webhooks`, and `Http/{Controllers,Requests,Resources}`.

Do not introduce host models or package persistence.

## Audit 1 — Address Verification
Verify local structural validation rejects obviously invalid requests before EasyPost calls:
- required fields
- country code
- postal/zip where current contract requires it
- correct nested/string types
Do not over-validate provider-specific postal rules.

## Audit 2 — Shipment Creation
Verify:
- from_address exists
- to_address exists
- parcel exists
- length > 0
- width > 0
- height > 0
- weight > 0
Do not hardcode parcel dimensions.

## Audit 3 — Rate Retrieval
Verify:
- valid shipment request
- authoritative provider shipment/rates
- provider rate IDs remain authoritative
- frontend amount/carrier/service is never treated as authoritative
- no automatic rate selection

## Audit 4 — Label Purchase
Expected flow:

```text
request
→ retrieve authoritative EasyPost Shipment
→ already purchased?
   YES → return existing normalized purchase; do not buy again
   NO  → validate rate_id belongs to shipment
       → buy exactly once
       → normalize response
```

Inspect existing `isPurchased()` or equivalent before adding anything.

Potential provider evidence:
- postage_label
- tracking_code
- selected_rate

Use actual installed SDK behavior as source of truth.

Invalid rate:
- buy must not be called
- return/throw correct package error

Repeated purchase:
- should be idempotent where possible
- existing purchased state should be returned

## Audit 5 — Label Purchase Concurrency
Review the race:

```text
A retrieves → not purchased
B retrieves → not purchased
A buys
B attempts buy
```

Do not add package DB locks.

If EasyPost indicates duplicate/already-purchased state, reconcile by retrieving authoritative shipment and return existing purchase if confirmed.

Do not swallow unrelated provider errors.

Document remaining host-level concurrency risk.

## Audit 6 — Tracker Retrieval
Verify provider tracker ID is distinct from tracking_code.
Validate missing/invalid tracker ID before provider call where appropriate.

## Audit 7 — Test Tracker Creation
Verify:
- only local/testing
- blocked/protected in production
- tracking_code validation
- supported canned codes if current design enforces them

Supported:
- EZ1000000001 pre_transit
- EZ2000000002 in_transit
- EZ3000000003 out_for_delivery
- EZ4000000004 delivered
- EZ5000000005 return_to_sender
- EZ6000000006 failure
- EZ7000000007 unknown

Standalone test trackers must not be treated as refundable purchased shipments.

## Audit 8 — Refund Request
Expected flow:

```text
request
→ retrieve authoritative EasyPost Shipment
→ confirm purchased
→ inspect refund_status
   submitted      → do not resubmit
   refunded       → do not resubmit
   rejected       → return authoritative state
   not_applicable → return authoritative state
   null/no refund → call EasyPost refund
```

Do not derive refund eligibility from tracking status. EasyPost/carrier remains authoritative.

## Audit 9 — Refund Concurrency
Review simultaneous refund requests. Do not add host DB locks.

Safely reconcile provider duplicate/already-submitted state when authoritative state confirms it. Do not classify every exception as duplicate.

## Audit 10 — Refund Status
Use authoritative provider state.

Support safely:
- submitted
- refunded
- rejected
- not_applicable
- null/unknown

Tracking and refund states must remain independent.

## Audit 11 — Webhook HMAC
Verify:
- exact raw body used
- HMAC before processing
- invalid signature rejected
- tampered body rejected
- missing signature handled explicitly
- secrets never logged

Use `$request->getContent()` or equivalent exact raw body handling.

## Audit 12 — Webhook Event Validation
Supported:
- tracker.updated
- refund.successful

Preserve provider event ID.
Valid unsupported events should return 2XX without unrelated dispatch.

## Audit 13 — Webhook Idempotency
Do not add package DB persistence.

At minimum:
- preserve EasyPost event ID
- avoid accidental duplicate dispatch in one handler execution
- document durable host-side deduplication using provider + provider_event_id

## Audit 14 — Event Data Quality
TrackingUpdated should expose useful normalized correlation data:
- provider
- event ID
- tracker ID
- tracking code
- shipment ID if available
- status
- tracking history

RefundCompleted should expose:
- provider
- event ID
- shipment ID
- tracking code where available
- refund status

No raw EasyPost objects.

## Audit 15 — Exception Normalization
Ensure provider exceptions are wrapped appropriately by package exceptions:
- AddressVerificationException
- ShipmentException
- RateException
- LabelPurchaseException
- TrackingException
- RefundException
- WebhookVerificationException

Preserve original exception as previous where appropriate.
Never leak secrets.

## Audit 16 — Raw SDK Object Leakage
Public package boundary should expose shared DTOs/resources/stable arrays, not raw EasyPost resource objects.

## Audit 17 — Host Project Coupling
Search for host-specific references such as:
- App\Models
- Order
- Customer
- Payment
- User
- Invoice
- project-specific domain namespaces

Remove inappropriate coupling.

## Audit 18 — Database Persistence
Confirm no application-specific package migrations/tables were introduced for:
- orders
- shippings
- tracking
- refunds
- webhook events

Host project owns persistence.

## Audit 19 — API Validation Consistency
Review FormRequests:
- required fields
- positive parcel values
- provider IDs as strings
- nested address validation
- standard Laravel 422 JSON errors
- thin controllers

## Audit 20 — Postman Safety Tests
Preserve existing collection and add/verify:

Label:
- first purchase
- repeated purchase
- invalid rate
- missing shipment ID
- missing rate ID

Refund:
- first request
- duplicate while submitted
- refund status
- already refunded where practical

Tracker:
- tracker ID retrieval
- tracker ID vs tracking code distinction
- production-disabled test tracker where practical

Webhook:
- valid signed tracker.updated
- valid signed refund.successful
- invalid signature
- valid unsupported event
- repeated webhook payload

Never export real secrets. `easypost_webhook_secret` must be empty in exported environment.

## Audit 21 — README Safety Matrix
Update package README with an actual operation guard matrix based on implementation:

| Operation | Required guard |
|---|---|
| Address verification | valid structural address data |
| Shipment creation | valid addresses + positive parcel |
| Rate retrieval | authoritative shipment/rates |
| Buy label | not already purchased + valid rate |
| Tracker retrieval | valid tracker ID |
| Test tracker | supported test code + non-production |
| Refund | purchased + not already submitted/refunded |
| Refund status | authoritative provider state |
| Webhook | valid HMAC + valid event |
| Webhook event handling | preserve event ID / host idempotency |

## Required Tests

Ensure coverage for:

Label:
1. new shipment → buy once
2. already purchased → buy not called
3. invalid rate → buy not called
4. race/duplicate reconciliation where supported

Refund:
5. first refund → provider called
6. submitted → provider not called again
7. refunded → provider not called again
8. rejected → authoritative state
9. not_applicable → authoritative state
10. duplicate/race provider state handled safely

Tracker:
11. missing tracker ID
12. correct tracker ID usage
13. test tracker blocked in production

Webhook:
14. valid HMAC
15. invalid HMAC
16. tampered body
17. tracker.updated
18. refund.successful
19. unsupported valid event
20. event ID preserved

Architecture:
21. no host model references
22. no raw EasyPost SDK objects crossing public boundary
23. no package DB persistence

Automated tests must never call EasyPost over the network.

## Full Verification
Run:
- `php artisan route:list`
- package unit tests
- package feature tests
- webhook tests
- architecture tests
- host tests if part of workflow
- `composer validate`
- `composer dump-autoload -o` where appropriate

Do not manually modify composer.lock.

## Final Report

Report:
- existing guards
- gaps found
- changes made
- label purchase safety and concurrency behavior
- refund safety and concurrency behavior
- tracker ID vs tracking code behavior
- webhook HMAC/events/idempotency behavior
- architecture boundary verification
- Postman updates
- test commands/results
- remaining risks requiring host persistence/locking

Only after full success change:

`- [ ] Prompt 31 — Operation Guards, Idempotency & Safety Audit`

to:

`- [x] Prompt 31 — Operation Guards, Idempotency & Safety Audit`

End with:

`Prompt 31 safety audit complete. EasyPost package operations are guarded and ready for host-project integration.`

Then STOP.
