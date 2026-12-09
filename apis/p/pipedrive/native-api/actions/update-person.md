# Update Person with Pipedrive

Updates an existing person in Pipedrive.

## Endpoint

- **Method:** `PATCH`
- **Path:** `v2/persons/:id`
- **Base URL:** `{api_domain}/api`
- **Official documentation:** [Update Person](https://developers.pipedrive.com/docs/api/v1/Persons#updatePerson)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `id` | path | `number` | yes | Unique ID of the person to update. |
| `name` | body | `string` | no | Updated full name of the person. |
| `owner_id` | body | `number` | no | Updated owner user ID. |
| `org_id` | body | `number` | no | Updated organization ID. |
| `label_ids` | body | `list<number>` | no | Updated label IDs for the person. |
| `emails` | body | `list<object>` | no | Updated email array for the person. |
| `phones` | body | `list<object>` | no | Updated phone array for the person. |
| `visible_to` | body | `string` | no | Updated visibility setting. |
| `custom_fields` | body | `object` | no | Object of custom field values keyed by the 40-character Pipedrive field key, e.g. {"7968de4ea3ce6ed7edd33ec8002f782f402453c1": 123}. Use it when the field keys come from data (they differ per Pipedrive account). Custom arguments with the same key take precedence. |
