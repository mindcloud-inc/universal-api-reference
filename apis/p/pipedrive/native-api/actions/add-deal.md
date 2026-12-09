# Add Deal with Pipedrive

Creates a new deal in Pipedrive.

## Endpoint

- **Method:** `POST`
- **Path:** `v2/deals`
- **Base URL:** `{api_domain}/api`
- **Official documentation:** [Add Deal](https://developers.pipedrive.com/docs/api/v1/Deals#addDeal)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `currency` | body | `string` | no | Currency code, e.g. USD. |
| `expected_close_date` | body | `string` | no | Expected close date (YYYY-MM-DD). |
| `lost_reason` | body | `string` | no | Lost reason text. |
| `status` | body | `string` | no | Deal status. |
| `title` | body | `string` | yes | Deal title. |
| `owner_id` | body | `number` | no | Owner user ID. |
| `person_id` | body | `number` | no | Person ID linked to deal. |
| `org_id` | body | `number` | no | Organization ID linked to deal. |
| `pipeline_id` | body | `number` | no | Pipeline ID. |
| `stage_id` | body | `number` | no | Stage ID. |
| `value` | body | `number` | no | Deal value. |
| `probability` | body | `number` | no | Win probability percentage. |
| `custom_fields` | body | `object` | no | Object of custom field values keyed by the 40-character Pipedrive field key, e.g. {"1ebfcbeab9cccd04a04b4340d5fb5a83a256792a": "123"}. Use it when the field keys come from data (they differ per Pipedrive account). Custom arguments with the same key take precedence. |
