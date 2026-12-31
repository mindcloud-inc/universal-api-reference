# Batch Get Tickets with HubSpot

Retrieves tickets in batches from HubSpot.

## Endpoint

- **Method:** `POST`
- **Path:** `crm/v3/objects/tickets/batch/read`
- **Base URL:** `https://api.hubapi.com`
- **API:** REST - Query Pagination
- **Official documentation:** [Batch Get Tickets](https://developers.hubspot.com/docs/api-reference/crm-tickets-v3/basic/get-crm-v3-objects-tickets)

## Capabilities

This operation supports [pagination](../README.md#pagination).

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `inputs[]` | body | `array<string>` | no |
| `properties[]` | body | `array<string>` | no |
| `propertiesWithHistory[]` | body | `array<string>` | no |
