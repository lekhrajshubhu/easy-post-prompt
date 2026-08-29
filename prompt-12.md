# Prompt 12 — EasyPost Client Factory

## Goal
Centralize EasyPost client creation.

## Create
`Drivers/EasyPost/Clients/EasyPostClientFactory.php`.

## Requirements
- read only `config('shipping.drivers.easypost.api_key')`,
- validate missing key,
- construct exact installed SDK client,
- never call env directly,
- no network call in tests.

## Stop
Do not execute Prompt 13.
