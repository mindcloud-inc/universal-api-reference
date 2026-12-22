# Harvestr.io: List Discoveries



```
POST https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-discoveries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harvestr.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-discoveries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harvestr/actions/list-discoveries/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `createdBefore` | date | no | Filter items created before this date (ISO 8601 format) |
| `createdAfter` | date | no | Filter items created after this date (ISO 8601 format) |
| `updatedBefore` | date | no | Filter items updated before this date (ISO 8601 format) |
| `updatedAfter` | date | no | Filter items updated after this date (ISO 8601 format) |
| `parentId` | string | no | Filter discoveries by parent discovery ID |
| `select` | string | no | Comma-separated list of additional relations to include in response. Available: 'discoveryfields' |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assigneeId": "string",
      "clientId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "discoveryStateId": "string",
      "fieldsValues": {
        "field": {
          "clientId": "string",
          "id": "string",
          "name": "Ava Chen"
        },
        "value": "string"
      },
      "id": "string",
      "lastDiscoverystateUpdatedAt": "2026-05-07T12:00:00.000Z",
      "lastFeedback": "2026-05-07T12:00:00.000Z",
      "parentId": "string",
      "parentType": "string",
      "tags": [
        "string"
      ],
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assigneeId` | string | Identifier of the assignee |
| `clientId` | string | Client identifier |
| `createdAt` | date | Creation date of the discovery |
| `description` | string | Description of the discovery |
| `discoveryStateId` | string | Identifier of the discovery state |
| `fieldsValues` | array<object> | Field values for this discovery. Only included when select=discoveryfields is specified in query parameters. |
| `fieldsValues.field` | object | The discovery field definition |
| `fieldsValues.field.clientId` | string | Client identifier |
| `fieldsValues.field.id` | string | Unique identifier of the discovery field |
| `fieldsValues.field.name` | string | Name of the discovery field |
| `fieldsValues.value` | string | Value of the field |
| `id` | string | Unique identifier of the discovery |
| `lastDiscoverystateUpdatedAt` | date | Date when the discovery state was last updated |
| `lastFeedback` | date | Date of the last feedback |
| `parentId` | string | Identifier of the parent (component or discovery) |
| `parentType` | string | Type of the parent entity |
| `tags` | array<string> | Tags associated with this discovery |
| `title` | string | Title of the discovery |
| `updatedAt` | date | Last update date of the discovery |

## Native endpoint

Through the native Harvestr.io API, this operation is `GET /discovery` (base URL `https://rest.harvestr.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-discoveries.md) for the provider-specific parameters and requirements.

