# Prompt 01 — Package Foundation

## Goal
Create the empty reusable package foundation at `vendor/systha/shipping`.

## Tasks
- Read task README and STATUS first.
- Inspect the root Laravel application's `composer.json` before choosing PHP compatibility.
- Create package directories for `config`, `routes`, `src/Contracts`, `src/DTOs`, `src/Events`, `src/Exceptions`, `src/Facades`, `src/Http/{Controllers,Requests,Resources}`, `src/Support`, `src/Drivers`, and `tests/{Feature,Unit}`.
- Create package `composer.json` with name `systha/shipping`, type `library`, PSR-4 `Systha\Shipping\ => src/`, and dev PSR-4 `Systha\Shipping\Tests\ => tests/`.
- Create a short package README describing the reusable shipping package and EasyPost as the first future driver.

## Do Not
- install EasyPost,
- create service provider,
- create routes,
- create migrations,
- reference host models.

## Verify
- structure exists,
- package composer validates,
- no provider implementation exists,
- host app tests still pass.

## STATUS
Mark Prompt 01 complete only after all checks pass.

## Stop
Do not execute Prompt 02.
