# Prompt 23 — Test Tracker Support

## Goal
Support EasyPost canned tracking codes safely for development/testing.

## Codes
EZ1000000001 pre_transit; EZ2000000002 in_transit; EZ3000000003 out_for_delivery; EZ4000000004 delivered; EZ5000000005 return_to_sender; EZ6000000006 failure; EZ7000000007 unknown.

## Requirements
- create standalone test Tracker using documented SDK method,
- never confuse test tracking codes with tracker IDs,
- document that standalone trackers are not purchased shipments and cannot test label refunds,
- guard HTTP exposure behind local/testing/config.

## Stop
Do not execute Prompt 24.
