# Prompt 02 — Composer Integration

## Goal
Connect the local package to the host Laravel project through Composer.

## Tasks
- Inspect root `composer.json`.
- Add a Composer path repository for `vendor/systha/shipping`.
- Require `systha/shipping` with a development-safe local constraint.
- Use Composer commands; never manually edit `composer.lock`.
- Verify package PSR-4 autoloading.

## Verify
- root and package `composer validate`,
- package resolves,
- autoload succeeds,
- Laravel boots,
- existing tests pass.

## Stop
Do not execute Prompt 03.
