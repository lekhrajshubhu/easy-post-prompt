# Prompt 26 — Webhook Endpoint Foundation

## Goal
Add EasyPost webhook entry point without host-app coupling.

## Requirements
- provider-specific handler/service under `src/Drivers/EasyPost/Webhooks`,
- thin package controller under `src/Drivers/EasyPost/Http/Controllers`,
- configurable package route loading,
- consume exact raw request body,
- valid unsupported events return 2XX,
- no DB writes,
- webhook never buys/refunds labels,
- package dispatches Laravel events.

## Stop
Do not execute Prompt 27.
