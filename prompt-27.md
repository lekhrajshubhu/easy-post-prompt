# Prompt 27 — Webhook HMAC Verification

## Goal
Secure EasyPost webhook requests.

## Requirements
- inspect current EasyPost webhook security docs and installed SDK helpers,
- use `config('shipping.drivers.easypost.webhook_secret')`,
- verify signature against exact raw body,
- use official helper or constant-time comparison as appropriate,
- reject tampered/invalid signatures,
- define/document missing-secret behavior,
- never log secrets.

## Tests
Valid, invalid, tampered body, missing signature.

## Stop
Do not execute Prompt 28.
