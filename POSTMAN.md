# EasyPost Postman Testing

## Collection

- File: `.agents/tasks/easypost-package/postman/Systha-EasyPost.postman_collection.json`
- Environment: `.agents/tasks/easypost-package/postman/Systha-EasyPost.postman_environment.json`
- Folder: `01 - Address Verification`
- Folder: `02 - Shipment & Rates`
- Folder: `03 - Shipment & Label`
- Folder: `04 - Tracking`
- Folder: `05 - Refund`
- Folder: `06 - Webhooks`
- Base URL variable: `base_url`

## Endpoint

- Method: `POST`
- Path: `/api/v1/shipping/easypost/rates/estimate`
- Full URL example: `{{base_url}}/api/v1/shipping/easypost/rates/estimate`

The route is registered behind the package API prefix from `shipping.api.prefix`, which defaults to `api/v1/shipping`.

## Required Environment

- `EASYPOST_API_KEY`
- `SHIPPING_DEFAULT_DRIVER` if you override the default driver
- `SHIPPING_API_ENABLED` if you disable or enable package routes
- `SHIPPING_API_PREFIX` if you change the route prefix from the default

`EASYPOST_API_KEY` belongs in the Laravel application `.env`, not in the Postman collection.

## Request Body

Use JSON with `from_address`, `to_address`, and `parcel` for shipment/rates requests.

```json
{
  "from_address": {
    "name": "Sender Name",
    "street1": "417 Montgomery St",
    "city": "San Francisco",
    "state": "CA",
    "zip": "94104",
    "country": "US",
    "phone": "4151234567"
  },
  "to_address": {
    "name": "Receiver Name",
    "street1": "55 Water St",
    "city": "New York",
    "state": "NY",
    "zip": "10041",
    "country": "US",
    "phone": "2125551234"
  },
  "parcel": {
    "length": 4,
    "width": 4,
    "height": 4,
    "weight": 1.92
  }
}
```

Parcel units are fixed by the package request object to inches and ounces.

For address verification, send a top-level address payload:

```json
{
  "name": "Jane Doe",
  "street1": "417 Montgomery St",
  "city": "San Francisco",
  "state": "CA",
  "zip": "94104",
  "country": "US",
  "residential": true
}
```

## Manual Flow

1. Verify Address.
2. Estimate Rates.
3. Copy or reuse the saved `shipment_id` and `rate_id` from the Estimate Rates response.
4. Retrieve Shipment.
5. Buy Label.
6. Inspect `selected_rate`, `tracking_code`, `postage_id`, and `label_url`.
7. Refund the purchased shipment.
8. Check the refund `status` and `created_at` timestamp.
9. Retrieve refund status again to confirm the authoritative state.
10. Test the webhook endpoint locally with signed tracker and refund samples.

The `Estimate Rates - Valid` request stores `shipment_id` and `rate_id` as collection variables. The shipment, label, and refund requests reuse those values.

Refund testing uses the purchased shipment created by the label purchase flow. It does not use the standalone EZ test tracker flow from the tracking folder.

## Tracking

- Method: `GET`
- Path: `/api/v1/shipping/easypost/trackers/{trackerId}`
- Method: `POST`
- Path: `/api/v1/shipping/easypost/trackers/test`

`tracker_id` is the EasyPost tracker identifier returned by the API.
`tracking_code` is the EasyPost parcel tracking number used to create a standalone test tracker.
Tracker responses expose event history under `tracking_timeline`, and each item keeps a nested `location` object.

Supported test tracking codes:

- `EZ1000000001` => `pre_transit`
- `EZ2000000002` => `in_transit`
- `EZ3000000003` => `out_for_delivery`
- `EZ4000000004` => `delivered`
- `EZ5000000005` => `return_to_sender`
- `EZ6000000006` => `failure`
- `EZ7000000007` => `unknown`

Use `Create Test Tracker - In Transit`, `Create Test Tracker - Out For Delivery`, or `Create Test Tracker - Delivered` to create a standalone tracker. Then use `Retrieve Tracker` with the saved `tracker_id`.

Standalone test trackers are separate from purchased shipment tracking and cannot be refunded.

## Refund

- Method: `POST`
- Path: `/api/v1/shipping/easypost/shipments/{shipmentId}/refund`
- Method: `GET`
- Path: `/api/v1/shipping/easypost/shipments/{shipmentId}/refund`

The same route path is used for both refund submission and refund-status retrieval. The HTTP method determines the action.

`shipment.status` and `refund_status` are independent:

- `shipment.status` describes the shipment lifecycle.
- `refund_status` describes the EasyPost refund lifecycle.

Refund responses are normalized to the EasyPost refund object shape:

- `id`
- `object`
- `created_at`
- `updated_at`
- `tracking_code`
- `confirmation_number`
- `status`
- `carrier`
- `shipment_id`

Supported refund states are:

- `submitted`
- `refunded`
- `rejected`
- `not_applicable`
- `null` / unknown

Refund processing may be asynchronous:

1. Buy Label.
2. Submit Refund.
3. The first response may return `status = submitted`.
4. EasyPost or the carrier processes the request.
5. A later refund-status request may return `refunded` or `rejected`.

Duplicate refund requests are protected by the package. If a shipment already has a refund state, the package returns the existing authoritative state instead of blindly creating another refund.

## Webhooks

- Method: `POST`
- Path: `/api/v1/shipping/easypost/webhooks`

EasyPost sends `Event` payloads to the webhook endpoint. The package verifies the `X-Hmac-Signature` header against `EASYPOST_WEBHOOK_SECRET` using the raw request body.

Manual webhook testing uses the `06 - Webhooks` folder and the local environment variable:

- `easypost_webhook_secret`

Leave the value empty in the distributed environment file. Fill it locally only when you want Postman to sign webhook requests for manual testing.

The webhook folder contains signed sample requests for:

- `tracker.updated`
- `refund.successful`
- invalid signature
- unsupported but valid event

The webhook endpoint returns `2XX` for valid supported and unsupported events. Invalid signatures are rejected.

## Expected Response Shape

The endpoint returns normalized package DTO data, not raw EasyPost SDK objects.

```json
{
  "data": {
    "provider": "easypost",
    "shipment_id": "shp_123",
    "status": "created",
    "tracking_code": "EZ123",
    "from_address": {
      "provider": "easypost",
      "address_id": "adr_from"
    },
    "to_address": {
      "provider": "easypost",
      "address_id": "adr_to"
    },
    "parcel": {
      "provider": "easypost",
      "parcel_id": "prcl_123"
    },
    "postage_label": {
      "provider": "easypost",
      "postage_id": "pl_123",
      "shipment_id": "shp_123",
      "label_url": "https://example.test/label.png"
    },
    "rates": [
      {
        "provider": "easypost",
        "rate_id": "rate_1",
        "shipment_id": "shp_123",
        "carrier": "UPS",
        "service": "Ground",
        "rate": 10,
        "currency": "USD",
        "delivery_days": 3,
        "delivery_date": "2026-09-01T00:00:00Z",
        "delivery_guaranteed": true
      }
    ],
    "metadata": []
  }
}
```

## Validation Cases

- Missing `from_address` returns `422`
- Missing `to_address` returns `422`
- Invalid parcel dimensions return `422`
- Zero parcel weight returns `422`
- Missing `shipment_id` on label purchase returns `422`
- Missing `rate_id` on label purchase returns `422`
- Invalid `shipment_id` on refund returns `422`

## Running in Postman

1. Import `.agents/tasks/easypost-package/postman/Systha-EasyPost.postman_collection.json`.
2. Set `base_url` to your local Laravel application URL.
3. Make sure the Laravel app has `EASYPOST_API_KEY` in `.env`.
4. Run the `02 - Shipment & Rates` folder.
5. Run the `06 - Webhooks` folder after setting `easypost_webhook_secret` if you want signed webhook tests.

## Notes

- The controller is thin and delegates to the package service/provider layer.
- The route uses the package API middleware configuration, which defaults to `['api']`.
- The response is normalized and does not expose raw EasyPost SDK objects.
- Use the EasyPost TEST API key in the Laravel application `.env` during manual development testing.
- `shipment.status` and `refund_status` are separate concepts.
- Purchased shipment tracking and standalone test tracker flows are separate.
- Webhook listeners in the host application decide how to persist received events.
