# Prompt 11 — Install EasyPost SDK

## Goal
Add EasyPost as the first concrete driver dependency.

## Tasks
- Inspect current official EasyPost PHP SDK requirements.
- Add `easypost/easypost-php` compatible with host PHP.
- Create `src/Drivers/EasyPost/{Clients,Services,Normalizers,Webhooks}`.
- Do not implement API calls yet.

## Verify
Composer succeeds, SDK class autoloads, tests pass.

## Stop
Do not execute Prompt 12.
