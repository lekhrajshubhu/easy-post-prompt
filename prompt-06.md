# Prompt 06 — Shared DTOs

## Goal
Create immutable provider-neutral DTOs.

## Create
AddressData, ParcelData, ShipmentRequestData, ShipmentData, RateData, LabelData, TrackerData, TrackingEventData, RefundData.

## Requirements
- strict types,
- readonly/final where compatible,
- stable public field names,
- provider name and external IDs where necessary,
- array conversion where useful,
- update Prompt 05 contract signatures to use DTOs.

## Tests
Focused DTO unit tests.

## Stop
Do not execute Prompt 07.
