# Prompt 32 — API Message Standardization & Safe Error Reporting

## Goal

Standardize safe, user-friendly messages across the reusable EasyPost shipping package.

This prompt must:

1. Return clear messages for known business states.
2. Return generic safe messages for unknown provider/SDK/transport failures.
3. Log real technical/provider errors internally.
4. Preserve machine-readable status fields.
5. Avoid exposing raw EasyPost error messages to API users.
6. Avoid over-engineering or duplicating existing message helpers.
7. Preserve the current package architecture and response shapes where possible.

Inspect the current implementation before changing anything.

---

## Execution Rules

1. Read:
   - `.agents/tasks/easypost-package/README.md`
   - `.agents/tasks/easypost-package/STATUS.md`
2. Confirm Prompt 31 is complete.
3. Confirm Prompt 32 is the first unchecked prompt.
4. Inspect existing:
   - Controllers
   - FormRequests
   - Resources
   - Services
   - Provider classes
   - DTOs
   - Exceptions
   - Webhook handlers
   - logging
   - tests
   - README
5. Do not immediately create a message class.
6. Reuse existing helpers/constants if they already solve the problem cleanly.
7. Add only missing/inconsistent message handling.
8. Do not change unrelated business logic.
9. Run all required tests.
10. Mark Prompt 32 `[x]` only on full success.
11. STOP after Prompt 32.

---

## Architecture Rule

Shared/provider-neutral recurring API messages may live under:

```text
src/Support/
```

If a centralized catalog is useful, prefer:

```text
src/Support/ShippingMessages.php
```

EasyPost-specific message interpretation should stay under:

```text
src/Drivers/EasyPost/
```

Do not put raw EasyPost SDK error strings into shared code.

Do not create unnecessary abstractions.

---

## Message Categories

Use three categories.

### 1. Success

Example:

```text
Shipping label purchased successfully.
```

### 2. Known Business Condition

Example:

```text
Shipping label has already been purchased for this shipment.
```

### 3. Unknown Technical Failure

Example:

```text
Unable to purchase shipping label.
```

Real technical/provider details belong in logs.

---

## Address Verification Messages

Use appropriate messages such as:

Success:
- `Address verified successfully.`

Known conditions:
- `Address could not be verified.`
- `The address appears to be incomplete.`
- `The address contains invalid information.`
- `The country code is invalid.`
- `The postal code is invalid.`

Generic technical failure:
- `Unable to verify address.`

Do not invent a specific reason unless structured validation/provider data supports it.

---

## Shipment Messages

Success:
- `Shipment created successfully.`
- `Shipment retrieved successfully.`

Known conditions:
- `The sender address is required.`
- `The recipient address is required.`
- `Parcel information is required.`
- `Parcel weight must be greater than zero.`
- `Parcel dimensions must be greater than zero.`
- `Shipment not found.`
- `The shipment ID is invalid.`

Generic failures:
- `Unable to create shipment.`
- `Unable to retrieve shipment.`

---

## Rate Messages

Success:
- `Shipping rates retrieved successfully.`

Known conditions:
- `No shipping rates are currently available for this shipment.`
- `The selected shipping rate is invalid.`
- `The selected shipping rate does not belong to this shipment.`
- `The selected shipping rate is no longer available.`
- `A valid shipment is required before retrieving rates.`

Generic failure:
- `Unable to retrieve shipping rates.`

---

## Label Purchase Messages

Success:
- `Shipping label purchased successfully.`

Known conditions:
- `Shipping label has already been purchased for this shipment.`
- `This shipment already has a shipping label.`
- `The selected shipping rate is invalid for this shipment.`
- `The selected shipping rate is no longer available.`
- `A shipping rate must be selected before purchasing a label.`
- `The shipment is not ready for label purchase.`
- `The shipping label could not be generated.`
- `Tracking information was not returned after label purchase.`

Generic failure:
- `Unable to purchase shipping label.`

Already-purchased state is not a technical error.

Prefer:

```text
same shipment
→ return existing normalized label
→ message: Shipping label has already been purchased for this shipment.
```

---

## Tracking Messages

Success:
- `Tracking information retrieved successfully.`

Known conditions:
- `Tracking information is not available yet.`
- `Tracking information could not be found.`
- `The tracker ID is invalid.`
- `The tracking code is invalid.`

Status mapping:

```text
pre_transit
→ Shipment is awaiting carrier pickup.

in_transit
→ Shipment is in transit.

out_for_delivery
→ Shipment is out for delivery.

delivered
→ Shipment has been delivered.

return_to_sender
→ Shipment is being returned to sender.

failure
→ Shipment encountered a delivery problem.

unknown
→ Current shipment status is unknown.
```

If the current EasyPost integration supports additional statuses, map them safely and consistently.

Do not use tracking messages to determine refund eligibility.

Generic failure:
- `Unable to retrieve tracking information.`

---

## Test Tracker Messages

Success:
- `Test tracker created successfully.`

Known conditions:
- `The test tracking code is invalid.`
- `The selected tracking code is not supported for testing.`
- `Test tracker creation is not available in this environment.`
- `Test trackers are available only in local or testing environments.`

Generic failure:
- `Unable to create test tracker.`

---

## Refund Messages

Tracking and refund lifecycles remain independent.

Recommended state mapping:

```text
refund_status = null
→ Refund has not been requested.

submitted
→ Refund request is pending.

refunded
→ Refund completed successfully.

rejected
→ Refund request was rejected.

not_applicable
→ This shipment is not eligible for a refund.
```

Known conditions:
- `A refund request is already pending for this shipment.`
- `This shipment has already been refunded.`
- `A shipping label must be purchased before requesting a refund.`
- `This shipment does not have a purchased shipping label.`
- `The refund request could not be processed.`

Generic failures:
- `Unable to refund shipment.`
- `Unable to retrieve refund status.`

Where appropriate expose:

```json
{
  "refund_requested": false,
  "refund_status": null,
  "message": "Refund has not been requested."
}
```

Do not turn normal provider states like:

- submitted
- refunded
- rejected
- not_applicable

into generic technical exceptions when they are valid authoritative states.

---

## Webhook Messages

Developer/API-facing messages may include:

- `Webhook processed successfully.`
- `Webhook event ignored.`
- `Unsupported webhook event received.`
- `Webhook signature verification failed.`
- `Invalid webhook signature.`
- `Webhook payload is invalid.`
- `Unable to process webhook.`
- `Webhook event has already been processed.`

Valid unsupported events should remain successful 2XX responses according to the existing webhook contract.

---

## Validation Messages

Review existing FormRequests.

Use standard Laravel validation where already clear.

Where customization improves consistency, use messages such as:

- `The shipment ID is required.`
- `The shipment ID is invalid.`
- `The rate ID is required.`
- `The rate ID is invalid.`
- `The tracker ID is required.`
- `The tracker ID is invalid.`
- `The tracking code is required.`
- `The tracking code is invalid.`
- `The sender address is required.`
- `The recipient address is required.`
- `Parcel length must be greater than zero.`
- `Parcel width must be greater than zero.`
- `Parcel height must be greater than zero.`
- `Parcel weight must be greater than zero.`

Do not duplicate Laravel defaults unnecessarily.

---

## Centralized Message Catalog

If recurring public messages are currently duplicated, create a small centralized provider-neutral catalog.

Preferred:

```text
src/Support/ShippingMessages.php
```

Conceptual example:

```php
final class ShippingMessages
{
    public const LABEL_PURCHASED =
        'Shipping label purchased successfully.';

    public const LABEL_ALREADY_PURCHASED =
        'Shipping label has already been purchased for this shipment.';

    public const LABEL_PURCHASE_FAILED =
        'Unable to purchase shipping label.';

    public const REFUND_NOT_REQUESTED =
        'Refund has not been requested.';

    public const REFUND_PENDING =
        'Refund request is pending.';

    public const REFUND_COMPLETED =
        'Refund completed successfully.';

    public const REFUND_REJECTED =
        'Refund request was rejected.';

    public const REFUND_NOT_APPLICABLE =
        'This shipment is not eligible for a refund.';
}
```

Do not create hundreds of constants.

Centralize recurring/public-contract messages only.

Keep internal log messages close to their operation.

---

## Status-to-Message Resolution

Where useful, provide clean shared mapping methods such as:

```text
ShippingMessages::trackingStatus(...)
ShippingMessages::refundStatus(...)
```

or an equivalent existing pattern.

Do not hide the underlying machine-readable status.

---

## API Response Rule

Messages are for humans.

Statuses and IDs are for application logic.

Good:

```json
{
  "shipment_id": "shp_xxx",
  "refund_requested": true,
  "refund_status": "submitted",
  "message": "Refund request is pending."
}
```

Bad:

```json
{
  "message": "Refund request is pending."
}
```

The frontend must never need to parse English messages to determine state.

---

## Known Condition Resolution Order

Prefer:

1. structured provider state/status
2. known package business state
3. provider structured error code
4. narrow provider-specific message matching only if unavoidable
5. generic safe failure message

Do not expose arbitrary raw exception strings.

---

## Internal Error Logging

For unexpected provider/API failures:

- log the real error internally
- return/throw a safe message
- preserve the original exception as `previous`

Conceptual example:

```php
Log::error('EasyPost refund failed.', [
    'provider' => 'easypost',
    'shipment_id' => $shipmentId,
    'exception' => $throwable,
]);

throw new RefundException(
    ShippingMessages::REFUND_FAILED,
    0,
    $throwable
);
```

Never log:
- EASYPOST_API_KEY
- webhook secret
- Authorization headers
- credential/config arrays

Known business states should normally not be logged as errors.

---

## Avoid Double Logging

Inspect call stacks.

Do not log the same provider exception at:

- service
- provider
- controller

all at once.

Prefer a single clear provider/service boundary where the real provider failure is logged and converted to a package exception.

Controllers should remain thin.

---

## HTTP Response Safety

Ensure production-safe package exceptions do not expose:

- stack traces
- file paths
- raw EasyPost SDK messages
- secrets
- credential-bearing URLs
- internal class details

Do not change global Laravel debug configuration unnecessarily.

---

## Tests

Inspect existing tests first.

Add/update tests to verify:

1. Address success/failure messages.
2. Shipment success/failure messages.
3. Rate unavailable/invalid messages.
4. Label purchase success message.
5. Already-purchased label message.
6. Invalid rate message.
7. Tracker status mappings.
8. Test tracker production-disabled message.
9. Refund not requested:
   - `refund_requested = false`
   - `refund_status = null`
   - correct message
10. Refund submitted message.
11. Refund completed message.
12. Refund rejected message.
13. Refund not_applicable message.
14. Generic refund technical failure message.
15. Webhook invalid signature safe message.
16. Unsupported webhook event behavior.
17. Machine-readable status fields remain present.
18. Tests do not rely on parsing messages as state.
19. Raw EasyPost messages are not exposed.
20. Original Throwable is preserved as previous where appropriate.
21. Laravel logging contains useful provider/operation context.
22. API key and webhook secret are not present in log context.
23. No real EasyPost network calls.

---

## Postman

Update existing Postman assertions where necessary.

Preserve all folders.

Primary assertions should target:

- HTTP status
- machine-readable statuses
- IDs
- response structures

Message assertions may be secondary UX-contract checks.

Example:

```text
refund_status === submitted
```

and optionally:

```text
message === Refund request is pending.
```

Do not put secrets into exported Postman files.

---

## README

Add an `API Messages` / `Error Handling` section documenting:

- known business states receive clear messages
- unknown EasyPost failures receive generic safe messages
- real provider failures are logged internally
- original exception is preserved internally where appropriate
- machine-readable fields remain authoritative
- applications must not parse English messages for logic
- secrets are never intentionally logged

Include examples for:
- already-purchased label
- refund not requested
- refund pending
- refund rejected
- delivered tracking state

---

## Full Verification

Run:

- package unit tests
- feature tests
- webhook tests
- architecture tests
- host Laravel tests if part of workflow
- Composer/autoload verification

Search the source for unsafe patterns such as:

```text
$throwable->getMessage()
```

being appended directly to public exception messages.

Correct unsafe cases unless explicitly justified.

Do not refactor unrelated business logic.

---

## Final Report

Report:

1. Existing message handling found.
2. Whether a centralized message catalog was created.
3. Exact catalog path.
4. Messages centralized.
5. Status-to-message mappings added.
6. Controllers/resources/services updated.
7. Technical error logging strategy.
8. How double logging was avoided.
9. How secrets are protected.
10. Raw provider messages removed from public responses.
11. Known business conditions kept user-readable.
12. Tests added/modified.
13. Postman updates.
14. README updates.
15. Commands executed.
16. Test results.
17. Any intentionally non-centralized messages and why.

Only after everything succeeds update:

```text
- [ ] Prompt 32 — API Message Standardization & Safe Error Reporting
```

to:

```text
- [x] Prompt 32 — API Message Standardization & Safe Error Reporting
```

End with:

`Prompt 32 complete. EasyPost package API messages and provider error reporting are standardized and safe.`

Then STOP.
