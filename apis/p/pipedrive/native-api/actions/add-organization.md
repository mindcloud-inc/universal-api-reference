# Add Organization with Pipedrive

Creates a new organization in Pipedrive.

## Endpoint

- **Method:** `POST`
- **Path:** `v2/organizations`
- **Base URL:** `{api_domain}/api`
- **Official documentation:** [Add Organization](https://developers.pipedrive.com/docs/api/v1/Organizations#addOrganization)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `name` | body | `string` | yes | Name of the organization. |
| `owner_id` | body | `number` | no | Owner user ID for the organization. |
| `address` | body | `object` | no | Address object for the organization. |
| `label_ids` | body | `list<number>` | no | Label IDs to assign to the organization. |
| `visible_to` | body | `string` | no | Visibility setting for the organization record. |
| `custom_fields` | body | `object` | no | Object of custom field values keyed by the 40-character Pipedrive field key, e.g. {"c7dc041cb8b6f225b9bfc058efb9bf58cfaed806": "123"}. Use it when the field keys come from data (they differ per Pipedrive account). Custom arguments with the same key take precedence. |
