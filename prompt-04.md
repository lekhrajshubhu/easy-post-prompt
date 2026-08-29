# Prompt 04 — Package Configuration

## Goal
Create provider-neutral package configuration with EasyPost credentials/settings.

## Create
`config/shipping.php` with default driver, optional API route settings, and `drivers.easypost.api_key` / `drivers.easypost.webhook_secret`.

## Rules
- merge and publish config through service provider,
- call `env()` only in config,
- never commit secrets.

## Verify
Config is readable and publishable; tests pass.

## Stop
Do not execute Prompt 05.
